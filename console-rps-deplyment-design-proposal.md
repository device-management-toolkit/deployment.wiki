# Console + RPS Cloud Deployment Design

Proposal for deploying Console with existing RPS infrastructure
([deployment#614](https://github.com/device-management-toolkit/deployment/issues/614)).

## Contents

- [Abstract](#abstract)
- [High-Level Design Decisions](#high-level-design-decisions)
- [Detailed design by decision](#detailed-design-by-decision)
  - [1 Remote mode provisioning stays in RPS](#1-remote-mode-provisioning-stays-in-rps)
  - [2 Separate databases, shared Vault](#2-separate-databases-shared-vault)
  - [3 Device API compatibility](#3-device-api-compatibility)
  - [4 Device secrets come from Vault](#4-device-secrets-come-from-vault)
  - [5 Deployment topology](#5-deployment-topology)
  - [6 Trust boundary](#6-trust-boundary)
  - [7 Failure behaviour](#7-failure-behaviour)
  - [8 Migration from Cloud 2.x](#8-migration-from-cloud-2x)
  - [9 Version compatibility](#9-version-compatibility)

## Abstract

DMT v3.0 replaces MPS with Console. RPS stays the provisioning orchestrator, so a cloud deployment
runs both services side by side, with Console taking the MPS role in the RPS activation flow.

This proposes how that pair is deployed: what each service owns, what Console has to change to serve
the device API RPS calls, how databases and Vault are split, the trust boundary between the two
services, and failure and migration behaviour.

## High-Level Design Decisions

1. **Remote mode provisioning stays in RPS, and RPS owns profiles.** RPS keeps the activation, deactivation and maintenance state machines, and Console takes the MPS role and serves the device lifecycle APIs.
   
   RPS is the source of truth for profiles, CIRA, wireless, 802.1x, domain and proxy configs;
   
   Console owns devices, AMT operations and login.
   
   Console's own profile APIs are turned off by configuration. See
   [1](#1-remote-mode-provisioning-stays-in-rps).

2. **Separate databases, one shared Vault.** Console and RPS each keep their own database, because the
   two schemas are not compatible. They share one Vault, because RPS already writes the device secrets
   Console has to read. See [2](#2-separate-databases-shared-vault).

3. **Console must match the MPS device API, including upsert on POST.** RPS registers the same device
   more than once per activation. Without upsert, CIRA provisioning fails. See
   [3](#3-device-api-compatibility).

4. **Console reads device secrets from Vault, not from the device API.** RPS writes the AMT and MPS
   passwords to `devices/{guid}` and never sends them over HTTP. Console reads the same path. See
   [4](#4-device-secrets-come-from-vault).

5. **One Compose file per service, joined by an external network.** Under Docker each service keeps
   its own project. The cloud stack stays one project behind Kong, and builds Console and RPS from the
   submodules it pins. See [5](#5-deployment-topology).

6. **The trust boundary is the network, not the device API.** As in Cloud 2.x, auth is enforced at the
   gateway and the service APIs behind it are not, so Console runs with auth disabled and `8181`
   reachable only from Kong and RPS. See [6](#6-trust-boundary).

7. **Each service fails on its own.** No queueing and no cross-service health dependency. Provisioning
   stops while Console is down; device management continues while RPS is down. See
   [7](#7-failure-behaviour).

8. **Devices activated against Cloud 2.x are re-provisioned; `rpsdb` carries over, `mpsdb` does not.**
   Devices hold MPS's root certificate, so CIRA cannot move to Console in place. See
   [8](#8-migration-from-cloud-2x).

9. **No version support matrix.** rpc-go, RPS and Console release independently; the deployment guide
   records the versions validated together. See [9](#9-version-compatibility).

## Detailed design by decision

### 1 Remote mode provisioning stays in RPS

RPS keeps activation, deactivation and maintenance. Console takes the MPS role and serves the device
lifecycle APIs. No change to the RPS state machines. In Docker, `mps_server` is set as
`RPS_MPS_SERVER=http://app:8181`.

Console standalone with rpc-go keeps its own profile handling.

**Ownership split**

| Concern | Owner |
| --- | --- |
| Profiles, CIRA / wireless / 802.1x configs, domains, proxy configs | RPS |
| Provisioning orchestration, activation and deactivation | RPS |
| Devices, AMT operations, KVM/SOL, login | Console |


RPS is the only reader of a profile, at activation, and already holds the whole model including proxy
configs. Console-owned profiles would keep the two services joined at a schema, or need RPS to read
profiles over HTTP. One flow still crosses services: a CIRA config is created in RPS, but its
`mpsRootCertificate` comes from Console's `/api/v1/ciracert`.

Console still exposes profile CRUD on its own tables, so it must be turned off.

**Proposal:** add `app.provisioning_owner`, `rps` by default, `console` for Console standalone.

| Endpoint | `console` | `rps` |
| --- | --- | --- |
| `GET`, `POST`, `PATCH`, `DELETE` on profiles, CIRA, wireless, 802.1x, domain configs | as today | 403 |
| Devices, AMT operations, login | as today | as today |
| `GET /api/v1/server/features` | `provisioningOwner: console` | `provisioningOwner: rps` |

### 2 Separate databases, shared Vault

Console and RPS must not share a database. Both ship independent schemas for the same table names
(`profiles`, `ciraconfigs`, `domains`, `wirelessconfigs`, `ieee8021xconfigs`), with diverging column
types, and neither is a superset of the other. Whichever service initialises the database first breaks
the other: RPS's `init.sql` no-ops against Console's `CREATE TABLE IF NOT EXISTS`, and a later Console
migration fails on a duplicate column; Console's migrations never create `profiles_proxyconfigs`, which
RPS joins on every profile read.

Vault is already shared between MPS and RPS, and the namespaces don't collide. The only key Console
needs is `devices/{guid}`, which RPS writes at activation. `MPSCerts` has no producer once MPS is gone,
and RPS's TLS activation path reads `MPSCerts.root_key`.

**Requirements:**

| # | Requirement | Why |
| --- | --- | --- |
| 1 | `rpsdb` for RPS, `consoledb` for Console | the schemas conflict either way round |
| 2 | Console's Compose file stops defaulting to `rpsdb` | that is the RPS name |
| 3 | `consoledb` created at initdb | the stack's Postgres creates `rpsdb` only |
| 4 | `SECRETS_PATH=secret/data` on Console, no trailing slash | Console joins base path and key with `/`; a trailing slash makes every read miss |
| 5 | One-shot seed of `MPSCerts` from Console's `certs/root` | RPS's TLS activation path reads it and nothing writes it now |
| 6 | Console's Vault token needs read on `devices/{guid}` only | it shares RPS's token today, which is the root token |

### 3 Device API compatibility

Console must serve the endpoints RPS calls, and persist `status`, `activatedAt` and
`lastProvisionedAt` in `deviceInfo`:

- `GET /api/v1/devices/{guid}?tenantId=...`
- `POST /api/v1/devices`
- `PATCH /api/v1/devices`
- `DELETE /api/v1/devices/{guid}?tenantId=...`
- `DELETE /api/v1/devices/refresh/{guid}`

The contract change is upsert: a `POST` for a GUID that already exists must update that row instead of
failing. MPS behaves this way; Console returns 409. RPS posts the same device more than once per
activation — registration, provisioning status, and CIRA registration with `mpsusername` — so a 409 on
any of these blocks provisioning: the state machine goes to `FAILURE`, `mpsusername` is never set, and
Console never knows to use the tunnel.

**Proposal:** on GUID conflict, `POST` merges the supplied fields the same way `PATCH` does. 201 stays
"created", 200 means "merged". A caller could now overwrite `mpsusername`, `hostname` or tags on an
existing device; the real control against that is the trust boundary in
[6](#6-trust-boundary).

`DELETE /api/v1/devices/refresh/{guid}` is called after an AMT password change. Console caches a WSMAN
connection per GUID; without this route the cached connection keeps using the old password. Adding the
route drops the cached connection so the next call rebuilds it with the password now in Vault.

### 4 Device secrets come from Vault

RPS never sends AMT or MPS credentials over the device API — it writes them to Vault at
`devices/{guid}`. Console has no equivalent read path today, so it authenticates with empty strings:
every CIRA tunnel connection is rejected, and every AMT call gets a 401.

**Proposal:** add `app.device_secrets_source`, `vault` by default, `db` for Console standalone. When it
is `vault`, Console reads both credentials from `devices/{guid}` and ignores the DB columns. An implicit
fallback (DB column first, Vault only when empty) was rejected — it makes a misconfigured Vault look
like an authentication failure instead of a configuration error. Adding the MPS password to the device
API instead was also rejected — it puts an AMT password in plaintext on an unauthenticated internal
call.


### 5 Deployment topology

Two topologies are covered: a local Docker pair (Console and RPS as separate Compose projects on an
external network), and the cloud reference stack (one Compose project behind Kong).

**Docker pair.** Each service keeps its own Compose file. Console selects its mode with
`COMPOSE_PROFILES`: `standalone` uses Console's own Vault; `rps` joins RPS's network and Vault instead.
On the RPS side this is Compose configuration only — `RPS_MPS_SERVER` defaults to `http://app:8181`,
and `8080` (the activation WebSocket) is published, since there is no gateway in this topology.

**Cloud reference stack.** `console`, `rps`, `db`, `vault`, `kong` and `webui` in one project, with
`RPS_MPS_SERVER=http://console:8181`. Kong fronts `443` and takes the CIRA stream on `4433`. Console,
RPS and the UI are git submodules under `services/`, built rather than pulled. This is where decisions
[1](#1-remote-mode-provisioning-stays-in-rps), [2](#2-separate-databases-shared-vault),
[3](#3-device-api-compatibility) and [4](#4-device-secrets-come-from-vault) land: the `/rps` Kong
route, `consoledb`, the UI's separate `RPS_SERVER` URL, and `AUTH_DISABLED=true`.

Out of scope: real Vault storage and per-service tokens, Postgres TLS, secrets out of `.env`, an
RPS→Console service token or mTLS, multi-instance Console, Kubernetes and the Helm charts.

### 6 Trust boundary

The proposal keeps the Cloud 2.x trust model: auth is enforced at the gateway, not on the service APIs
behind it. MPS mounts `/api/v1` with no JWT middleware and RPS→MPS calls carry no credentials, so
Console runs `AUTH_DISABLED=true` here too. Login still works, since `/api/v1/authorize` sits outside
the JWT-protected group.

This rests on one invariant: **`8181` is reachable only from Kong and RPS.** If it were published to an
untrusted network, an unauthenticated caller would get the full device API — merge, delete and AMT
operations.

Known gaps, both inherited from Cloud 2.x and bounded by that invariant:

- **RPS→Console is unauthenticated.** Any caller on the internal network can register, merge or delete
  a device, or drive AMT operations, indistinguishably from RPS. Closing this needs a service token or
  mTLS between RPS and Console — an RPS change, out of scope for v3.0.
- **The relay loses Console's own token check.** MPS verifies the JWT on every relay upgrade
  independently of auth mode; Console's check is wrapped in `if !auth.disabled`, so with auth disabled
  KVM/SOL relay is guarded by Kong alone. **Proposal:** make Console's relay check independent of
  `auth.disabled`, since that token is device-scoped, not an API session.

### 7 Failure behaviour

Calls only go one way, RPS to Console, so the two failures are not symmetric:

| Down | Effect |
| --- | --- |
| RPS | Activation and deactivation stop. Existing devices, CIRA tunnels and AMT operations are unaffected |
| Console | Activation fails. CIRA tunnels terminate at Console, so remote access to activated devices is also down |

**Proposal:** no queueing or cross-service health dependency. Restart the failed service and re-run
activation for the devices that failed.

### 8 Migration from Cloud 2.x

This is an upgrade of an existing 2.x deployment, not a switch between two topologies. Cloud 2.x runs
`rpsdb` and `mpsdb` on one Postgres.

| 2.x | 3.x | Migration |
| --- | --- | --- |
| `rpsdb` | `rpsdb`, unchanged | none needed — profiles, CIRA configs and domains carry over |
| `mpsdb` | `consoledb`, new | not supported, and none is proposed |

`mpsdb` is not migrated because every device is re-provisioned anyway: devices hold MPS's root
certificate and CIRA configuration, so they cannot connect to Console's CIRA listener. What is lost is
MPS-side device metadata only — tags, friendly names, DNS suffix and connection history. Migration is:
deploy 3.x against the existing `rpsdb`, add `consoledb`, then deactivate and re-activate each device.

### 9 Version compatibility

rpc-go, RPS and Console release independently. No support matrix is maintained — the stack's submodule
pins are the record of the versions validated together.
