# Console + RPS Cloud Deployment ADR

Proposal for deploying Console with existing RPS infrastructure
([deployment#614](https://github.com/device-management-toolkit/deployment/issues/614)).

## Contents

- [Abstract](#abstract)
- [Console + RPS observations](#console--rps-observations)
  - [Local activation](#local-activation)
  - [Remote activation](#remote-activation)
- [High-Level Design Decisions](#high-level-design-decisions)
- [Detailed design by decision](#detailed-design-by-decision)
  - [1 Console owns profiles, RPS orchestrates provisioning](#1-console-owns-profiles-rps-orchestrates-provisioning)
  - [2 RPS supports both deployments](#2-rps-supports-both-deployments)
  - [3 One database, shared Vault](#3-one-database-shared-vault)
  - [4 Device API compatibility](#4-device-api-compatibility)
  - [5 Trust boundary](#5-trust-boundary)

## Abstract

A cloud deployment of Console and RPS runs both services side by side, with Console in place of MPS. RPS stays the provisioning orchestrator, and Console supports the RPS activation flow by serving device lifecycle APIs and managing devices once provisioned.
This ADR proposes that Console owns profiles and the only database, RPS reads the configuration it needs
from Console at activation with its own REST APIs turned off, Console upserts devices and auth stays at
the gateway. RPS supports both deployments, MPS + RPS as it works today and Console + RPS.

## Console + RPS observations

Observations and what breaks when Console and RPS run together, without the decisions in this ADR.

### Local activation

Deployed the stack with make up, which brings up console, rps, db, vault, kong and webui. Local activation with Console works.

### Remote activation

Remote mode, orchestrated by RPS. Every problem below is in this path.

Note: All fixes and workarounds are temporary, done only to reach the next blocker.

| # | Problem | Effect | Decision |
| --- | --- | --- | --- |
| 1 | A profile created through Console's API is in the Sample Web UI, created through RPS's API is not listed | The UI is built "enterprise", which points to "rpsServer" at Console, so the profile list only ever reads Console's tables. Kong has no route to RPS's REST API. | [1](#1-console-owns-profiles-rps-orchestrates-provisioning) |
| 2 | Activation from the edge node fails with "ccm_profile_cira does not match list of available AMT profiles" | The profile row is there in the shared database's profiles table. RPS joins profiles_proxyconfigs on every profile read, and Console's migrations never create that table, so the query fails with "relation profiles_proxyconfigs does not exist". RPS swallows the error and returns no profile. | [3](#3-one-database-shared-vault) |
| 3 | Problem 2 fixed by creating the two missing tables at database init, activation fails with "Unknown error has occured" | RPS reads the AMT password from Vault at profiles/<name>, and only RPS's own create writes it. The profile was created on Console, which encrypts the password into its own table, so the read 404s and RPS logs "password cannot be blank". The device is only told "Unknown error has occured". | [1](#1-console-owns-profiles-rps-orchestrates-provisioning) |
| 4 | Problem 3 worked around by seeding the Vault key, activation reports success but the device is not in the Sample Web UI | Console runs with AUTH_DISABLED=false and RPS sends no credentials, so all three POSTs to /api/v1/devices on the CIRA path — registration, CIRA registration and provisioning status — are 401 and no device row is ever created. Activation itself succeeds, and the only sign on the device is one line, "CIRA: Failed to save device to mps", followed by "Device activated successfully". | [5](#5-trust-boundary) |
| 5 | Problem 4 fixed by setting AUTH_DISABLED=true, the same three POSTs now return 400 and the device is still not registered | RPS puts the profile's tags straight into the device payload. Its own schema declares tags as text[], but Console's migrations created the shared profiles.tags column as text, so RPS reads back the string "rps-owned, cira" and Console's DTO expects an array. The body fails to bind before the insert is reached. Console logs the 400 with no reason. | [3](#3-one-database-shared-vault) |

## High-Level Design Decisions

These are proposals for review, not settled decisions.

1. **Console owns profiles, RPS orchestrates provisioning.** RPS keeps the activation, deactivation and
   maintenance state machines, and reads the configuration it needs from Console at activation.

   Console is the source of truth for profiles, CIRA, wireless, 802.1x, domain and proxy configs;

   Console owns devices, AMT operations and login.

   RPS's own REST APIs are turned off by configuration. See
   [1](#1-console-owns-profiles-rps-orchestrates-provisioning).

2. **RPS supports both deployments.** MPS + RPS as it works today, and Console + RPS. One env setting
   selects which. See [2](#2-rps-supports-both-deployments).

3. **One database, one shared Vault.** Console owns the only database, and RPS needs none in this
   deployment because all of its tables are configuration. They share one Vault, because RPS writes the
   device secrets Console has to read. See [3](#3-one-database-shared-vault).

4. **Console must match the MPS device API, including upsert on POST.** RPS registers the same device
   more than once per activation. Without upsert, CIRA provisioning fails. See
   [4](#4-device-api-compatibility).

5. **The trust boundary is the network, not the device API.** As in Cloud 2.x, auth is enforced at the
   gateway and the service APIs behind it are not, so Console runs with auth disabled and `8181`
   reachable only from Kong and RPS. See [5](#5-trust-boundary).

## Detailed design by decision

### 1 Console owns profiles, RPS orchestrates provisioning

RPS keeps activation, deactivation and maintenance. No change to the RPS state machines. In
Docker, `mps_server` is set as `RPS_MPS_SERVER=http://console:8181`.

**Ownership split**

| Concern | Owner |
| --- | --- |
| Profiles, CIRA / wireless / 802.1x configs, domains, proxy configs | Console |
| Provisioning orchestration, activation and deactivation | RPS |
| Devices, AMT operations, KVM/SOL, login | Console |

Configuration is created and read in one place, so there is one CRUD surface and one UI, and RPS holds
no configuration of its own. The CIRA config's mpsRootCertificate already comes from Console's
/api/v1/ciracert, so CIRA configs no longer cross services.

RPS still exposes the same CRUD on its own tables, so it must be turned off.

**Proposal:** add RPS_API_DISABLED, false by default, true in this deployment. It gates the routes
under /api/v1 and the database wait, which today blocks app.listen and both WebSocket listeners in
src/Index.ts.

**Reads from Console**

RPS's configuration reads move to Console's API, behind the existing IDB read methods so the state
machines are unchanged. Each read is tenant scoped.

| Config | RPS read site | Console endpoint |
| --- | --- | --- |
| Profile, with AMT and MEBx settings | ProfileManager.getAmtProfile | GET /api/v1/admin/profiles/{name} |
| CIRA config | profiles.getByName, ciraConfigObject | GET /api/v1/admin/ciraconfigs/{name} |
| Wireless and 802.1x | wifiNetworkConfiguration | GET /api/v1/admin/wirelessconfigs/{name}, /api/v1/admin/ieee8021xconfigs/{name} |
| Domain, ACM provisioning cert | DomainCredentialManager.getProvisioningCert, by domain suffix | none today |
| Proxy configs | profiles.getByName, the proxyConfigs join | none today |

Four gaps in that read path:

| Gap | Resolution |
| --- | --- |
| RPS reads profile secrets from Vault at profiles/{name} and TLS/{name}, and Console writes neither | Console writes the same paths and keys, or the profile read returns the secrets. Open |
| RPS looks a domain up by domain suffix, not by name. Console has GetDomainByDomainSuffix in the domains usecase but no route for it | Console exposes it, or RPS filters the full domain list |
| Console has no proxy config entity. Proxy is a proxydetails column on ciraconfigs, not RPS's proxyconfigs and profiles_proxyconfigs model | Console adds the entity and API, or proxy configs drop out of this deployment. Open |
| RPS puts the profile's tags straight into the device payload | the profile read must return tags as an array |

RPS does not cache, so a profile edited in Console applies at the next activation.

### 2 RPS supports both deployments

| Deployment | RPS REST APIs | RPS database | Configuration read from |
| --- | --- | --- | --- |
| MPS + RPS | on | rpsdb | its own tables |
| Console + RPS | off | none | Console |

RPS_API_DISABLED selects it, and MPS + RPS stays the default so existing deployments are unchanged.

### 3 One database, shared Vault

Console owns the only database. RPS needs none in this deployment: all of its tables are configuration
(profiles, ciraconfigs, domains, wirelessconfigs, ieee8021xconfigs, proxyconfigs,
profiles_proxyconfigs) and it keeps no device or runtime state. The stack creates one database today,
rpsdb, which Console, RPS and the healthcheck all point at. In this deployment the only database is
Console's, named consoledb, with RPS's connection string dropped and nothing creating rpsdb.

Console and RPS must not share one database either. Both ship independent schemas for the same table
names, with diverging column types, and neither is a superset of the other. Console's `DB_URL` defaults
to `rpsdb` today, so both already migrate against the same database, and it breaks in three layers:
RPS's `init.sql` no-ops against Console's `CREATE TABLE IF NOT EXISTS` and a later Console migration
fails on a duplicate column; Console's migrations never create `profiles_proxyconfigs`, which RPS joins
on every profile read; and RPS writes NULL where Console scans into non-nullable types. RPS therefore
reads configuration over Console's API, not out of Console's tables.

RPS and MPS already share one Vault, and the namespaces don't collide. The keys Console needs are
`devices/{guid}`, which RPS writes at activation, and the profile secrets if it owns them per
[1](#1-console-owns-profiles-rps-orchestrates-provisioning). With MPS replaced, `MPSCerts` has no
producer, and RPS's TLS activation path reads `MPSCerts.root_key`.

**Requirements:**

| # | Requirement | Why |
| --- | --- | --- |
| 1 | `consoledb` for Console, created at initdb | the stack creates `rpsdb` only, and Console's `DB_URL` defaults to it |
| 2 | Drop `RPS_CONNECTION_STRING` | RPS has no database in this deployment |
| 3 | RPS starts and serves activation with no database | `waitForDB` gates `app.listen` and both WebSocket listeners today |
| 4 | `SECRETS_PATH=secret/data` on Console, no trailing slash | Console joins base path and key with `/`; a trailing slash makes every read miss |
| 5 | One-shot seed of `MPSCerts` from Console's `certs/root` | RPS's TLS activation path reads it and nothing writes it now |
| 6 | Console's Vault token needs read on `devices/{guid}`, and write on the profile secret paths if it owns them | it shares RPS's token today, which is the root token |

The stack's `init` container only generates TLS certs and templates Kong config; #5 needs new logic
there, not just a config change.

### 4 Device API compatibility

Console must serve the endpoints RPS calls, and persist `status`, `activatedAt` and
`lastProvisionedAt` in `deviceInfo`:

- `GET /api/v1/devices/{guid}?tenantId=...`
- `POST /api/v1/devices`
- `PATCH /api/v1/devices`
- `DELETE /api/v1/devices/{guid}?tenantId=...`
- `DELETE /api/v1/devices/refresh/{guid}`

The contract change is upsert: a `POST` for a GUID that already exists must update that row instead of
failing. MPS behaves this way; Console returns 409. RPS posts the same device more than once per
activation — registration and provisioning status always, plus CIRA registration with `mpsusername` on
the CIRA path — so a 409 on any of these blocks provisioning: the state machine goes to `FAILURE`,
`mpsusername` is never set, and Console never knows to use the tunnel.

**Proposal:** on GUID conflict, `POST` merges the supplied fields the same way `PATCH` does. 201 stays
"created", 200 means "merged". A caller could now overwrite `mpsusername`, `hostname` or tags on an
existing device; the real control against that is the trust boundary in
[5](#5-trust-boundary).

`DELETE /api/v1/devices/refresh/{guid}` is called after an AMT password change. Console caches a WSMAN
connection per GUID; without this route the cached connection keeps using the old password. Adding the
route drops the cached connection so the next call rebuilds it with the password now in Vault.

### 5 Trust boundary

The proposal keeps the Cloud 2.x trust model: auth is enforced at the gateway, not on the service APIs
behind it. MPS mounts `/api/v1` with no JWT middleware and RPS→MPS calls carry no credentials, so
Console runs `AUTH_DISABLED=true` here too. Login still works, since `/api/v1/authorize` sits outside
the JWT-protected group.

This rests on one invariant: **`8181` is only on the internal Compose network, never published to the
host.** If it were published to an untrusted network, an unauthenticated caller would get the full
device API — merge, delete and AMT operations — and the configuration API with it.

Known gaps, bounded by that invariant:

- **RPS→Console is unauthenticated.** Any caller on the internal network can register, merge or delete
  a device, or drive AMT operations, indistinguishably from RPS. Closing this needs a service token or
  mTLS between RPS and Console — an RPS change, out of scope for v3.0.
- **The configuration reads run on the same path.** Per
  [1](#1-console-owns-profiles-rps-orchestrates-provisioning) RPS reads profiles, wireless, 802.1x and
  domain configs over that same unauthenticated API, so if the profile read carries secrets they are on
  it too. That is the stronger argument for the service token above.
- **The relay loses Console's own token check.** MPS verifies the JWT on every relay upgrade
  independently of auth mode; Console's check is wrapped in `if !auth.disabled`, so with auth disabled
  KVM/SOL relay is guarded by Kong alone. **Proposal:** make Console's relay check independent of
  `auth.disabled`, since that token is device-scoped, not an API session.
