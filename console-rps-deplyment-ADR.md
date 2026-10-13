# Console + RPS Cloud Deployment ADR

Proposal for deploying Console with existing RPS infrastructure
([deployment#614](https://github.com/device-management-toolkit/deployment/issues/614)).

## Contents

- [Abstract](#abstract)
- [Console + RPS observations](#console--rps-observations)
  - [Local activation](#local-activation)
  - [Remote activation](#remote-activation)
- [Reference flows](#reference-flows)
- [High-Level Design Decisions](#high-level-design-decisions)
- [Detailed design by decision](#detailed-design-by-decision)
  - [1 Console owns profiles, RPS orchestrates provisioning](#1-console-owns-profiles-rps-orchestrates-provisioning)
    - [Option 1 RPS reads from Console's API](#option-1-rps-reads-from-consoles-api)
    - [Option 2 RPS reads Console's database](#option-2-rps-reads-consoles-database)
  - [2 RPS supports both deployments](#2-rps-supports-both-deployments)
  - [3 One database, shared Vault](#3-one-database-shared-vault)
  - [4 Device API compatibility](#4-device-api-compatibility)
  - [5 Trust boundary](#5-trust-boundary)
  - [6 Migration from MPS + RPS](#6-migration-from-mps--rps)

## Abstract

A cloud deployment of Console and RPS runs both services side by side, with Console in place of MPS. RPS stays the provisioning orchestrator, and Console supports the RPS activation flow by serving device lifecycle APIs and managing devices once provisioned.
This ADR proposes that Console owns profiles and the only database, the two share one Vault, RPS reads
the configuration it needs at activation with its own REST APIs turned off, Console upserts
devices and auth stays at the gateway. RPS supports both deployments, MPS + RPS as it works today and Console + RPS.

Two options are open for how RPS reads that configuration: over Console's API, or from Console's
database. They are set out under [decision 1](#1-console-owns-profiles-rps-orchestrates-provisioning)
and are the open question for review.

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
| 2 | Activation from the edge node fails with "profile does not match list of available AMT profiles" | The profile row is there in the shared database's profiles table. RPS joins profiles_proxyconfigs on every profile read, and Console's migrations never create that table, so the query fails with "relation profiles_proxyconfigs does not exist". RPS swallows the error and returns no profile. | [3](#3-one-database-shared-vault) |
| 3 | Problem 2 fixed by creating the two missing tables at database init, activation fails with "Unknown error has occured" | RPS reads the AMT password from Vault at profiles/<name>, and only RPS's own create writes it. The profile was created on Console, which encrypts the password into its own table, so the read 404s and RPS logs "password cannot be blank". The device is only told "Unknown error has occured". | [1](#1-console-owns-profiles-rps-orchestrates-provisioning) |
| 4 | Problem 3 worked around by seeding the Vault key, activation reports success but the device is not in the Sample Web UI | Console runs with AUTH_DISABLED=false and RPS sends no credentials, so all three POSTs to /api/v1/devices on the CIRA path — registration, CIRA registration and provisioning status — are 401 and no device row is ever created. Activation itself succeeds, and the only sign on the device is one line, "CIRA: Failed to save device to mps", followed by "Device activated successfully". | [5](#5-trust-boundary) |
| 5 | Problem 4 fixed by turning off Console's own API JWT check, the same three POSTs now return 400 and the device is still not registered | RPS puts the profile's tags straight into the device payload. Its own schema declares tags as text[], but Console's migrations created the shared profiles.tags column as text, so RPS reads back the string "rps-owned, cira" and Console's DTO expects an array. The body fails to bind before the insert is reached. Console logs the 400 with no reason. | [1](#1-console-owns-profiles-rps-orchestrates-provisioning), [3](#3-one-database-shared-vault) |

## Reference flows

Baseline Cloud v2 (MPS + RPS) is unchanged; refer to the architecture reference: [cloud deployment](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive#12-cloud-deployment-v2--current), [component map](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive#21-component-map), [inter-service communication](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive#22-inter-service-communication), [database layout](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive#23-database-layout), [service roles](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive#3-microservice-roles--responsibilities), and [activation phases](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive#63-step-by-step-what-happens-behind-each-phase). The Console + RPS proposal diagrams under the design decisions adapt these references, with Console in place of MPS and MPS Router.

## High-Level Design Decisions

These are proposals for review, not settled decisions.

1. **Console owns profiles, RPS orchestrates provisioning.** RPS keeps the activation, deactivation and
   maintenance state machines, and reads the configuration it needs at activation.

   Console is the source of truth for profiles, CIRA, wireless, 802.1x, domain and proxy configs;

   Console owns devices, AMT operations and login.

   RPS configuration CRUD routes are turned off by RPS_MODE; the health route remains. Where RPS
   reads configuration is open: Console's API (option 1) or Console's database (option 2). See
   [1](#1-console-owns-profiles-rps-orchestrates-provisioning).

2. **RPS supports both deployments.** MPS + RPS as it works today, and Console + RPS. One env setting
   selects which. See [2](#2-rps-supports-both-deployments).

3. **One database, one shared Vault.** Console owns the only database, and RPS needs none in this
   deployment because all of its tables are configuration. They share one Vault: RPS writes
   device credentials, including MPS_PASSWORD, to devices/{guid}; Console reads MPS_PASSWORD there
   for APF authentication, and writes profile secrets to profiles/{name} for RPS to read. See
   [3](#3-one-database-shared-vault).

4. **Console must match the MPS device API, including upsert on POST.** RPS registers the same device
   more than once per activation. Without upsert, CIRA provisioning fails. See
   [4](#4-device-api-compatibility).

5. **The trust boundary is the network, not the device API.** As in Cloud 2.x, auth is enforced at the
   gateway and the service APIs behind it are not. With Console + RPS, we propose gateway-enforced
   auth (`AUTH_GATEWAY_ENFORCED=true`, `AUTH_DISABLED=false`) and `8181` internal-only, never
   published to the host. See [5](#5-trust-boundary).

6. **Migration from MPS + RPS to Console + RPS must be planned.** Propose an explicit, repeatable migration for device inventory, configuration, and Vault secrets, with verification and rollback. See [6](#6-migration-from-mps--rps).

These diagrams adapt the architecture reference to the Console + RPS proposal, with Console in place of MPS and MPS Router. They are proposals; the option 1/option 2 configuration read path remains open.

### Cloud deployment

```mermaid
flowchart TB
   Cloud["Console + RPS cloud deployment (proposal)"]
   Cloud --> Console["Console"]
   Cloud --> RPS["RPS"]
   Cloud --> RPC["RPC-Go"]
   Cloud --> SWUI["Sample Web UI"]
   Cloud --> EA["Enterprise Assistant"]
   SWUI --> UITAngular["UI Toolkit Angular"]
   UITAngular --> UIT["UI Toolkit"]
   Console --> GoWSMAN["Go-WSMAN-Messages"]
   RPS --> WSMAN["WSMAN-Messages"]
   RPC --> GoWSMAN
```

### Component map

```mermaid
graph TB
   subgraph External["External Network"]
      Client[API Client / Browser]
   end
   subgraph Device["Client Machine (vPro/ISM)"]
      RPC["RPC-Go<br/>(OS Layer)"]
      AMT["Intel AMT<br/>(Firmware Layer)"]
   end
   subgraph Cloud["Cloud Services"]
      Kong["Kong API Gateway<br/>:443 HTTPS<br/>JWT · CORS · TLS termination"]
      subgraph Core["Core Services"]
         Console["Console<br/>:8181 REST API + WS Relay<br/>:4433 CIRA (TLS+APF)"]
         RPS["RPS<br/>:8080 WebSocket (activation)<br/>config API off (RPS_MODE=console)"]
      end
      subgraph Backing["Backing Services (3rd Party)"]
         DB["Console database :5432"]
         Vault["Vault :8200<br/>Secrets & Certs"]
      end
      WebUI["Sample Web UI<br/>nginx :80"]
   end
   RPC -->|"LMS (APF) :16992/16993"| AMT
   Client -->|HTTPS :443| Kong
   RPC -->|"WSS :443 /activate"| Kong
   AMT -->|"TLS :4433 (CIRA)"| Kong
   Kong -->|"/api, /api/v1/authorize, /relay"| Console
   Kong -->|"/activate, /deactivate, /maintenance"| RPS
   Kong -->|/| WebUI
   Kong -->|":4433 TCP passthrough"| Console
   RPS -->|"POST /api/v1/devices"| Console
   RPS -. "option 1, configuration API" .-> Console
   RPS -. "option 2, direct DB and schema compatibility required" .-> DB
   Console --> DB
   Console --> Vault
   RPS --> Vault

   style Console fill:#1565C0,color:#fff
   style RPS fill:#1976D2,color:#fff
   style WebUI fill:#2196F3,color:#fff
   style RPC fill:#42A5F5,color:#fff
   style Kong fill:#616161,color:#fff
   style DB fill:#616161,color:#fff
   style Vault fill:#616161,color:#fff
   style Client fill:#616161,color:#fff
   style AMT fill:#616161,color:#fff
   style Device fill:#EEEEEE,color:#000
   style Cloud fill:#ffffff,color:#000,stroke:#1565C0
   style Core fill:#E3F2FD,color:#000
   style Backing fill:#FAFAFA,color:#000
   style External fill:#FAFAFA,color:#000
```

### Inter-service communication

```mermaid
graph LR
   Client[Client / Browser] -->|":443 HTTPS"| Kong
   RPC[RPC-Go] -.->|":443 WSS /activate"| Kong
   AMT[Intel AMT] ==>|":4433 TLS (CIRA)"| Kong

   Kong -->|":8181 HTTP auth / API / WS relay"| Console
   Kong -->|":8080 WS /activate, /deactivate, /maintenance"| RPS
   Kong -->|":80 HTTP"| WebUI[Sample Web UI]
   Kong ==>|":4433 TCP passthrough"| Console
   RPS -. option 1, configuration API :8181 .-> Console
   RPS -. option 2, direct DB and schema compatibility required .-> CDB
   Console --> CDB[(Console database)]
   RPS --> Vault[Vault :8200]
   Console --> Vault

   style Console fill:#1565C0,color:#fff
   style RPS fill:#1976D2,color:#fff
   style WebUI fill:#2196F3,color:#fff
   style RPC fill:#42A5F5,color:#fff
   style Kong fill:#616161,color:#fff
   style CDB fill:#616161,color:#fff
   style Vault fill:#616161,color:#fff
   style Client fill:#616161,color:#fff
   style AMT fill:#616161,color:#fff
```

With option 1, RPS reads configuration through Console's API and does not connect to a database. Option 2 would connect RPS to Console's database and requires the schema compatibility work in [decision 1](#option-2-rps-reads-consoles-database). Neither read option is selected by these diagrams.

### Database layouts

MPS + RPS and Console + RPS are two separate deployment modes, not run together; RPS_MODE selects one at a time per [decision 2](#2-rps-supports-both-deployments).

```mermaid
flowchart LR
   subgraph Proposed[Console + RPS proposal]
      Console[Console] --> CDB[(Console database: devices and configuration)]
      RPS[RPS] -. option 1, configuration API .-> Console
      RPS -. option 2, direct DB and schema compatibility required .-> CDB
      Vault2[(Vault)] --- Console
      Vault2 --- RPS
   end
```

With either Console + RPS option, propose migrating device inventory from mpsdb and RPS-owned configuration from rpsdb into Console-owned storage. Do not treat the legacy database schemas as interchangeable or mount both services on one unconverted schema.

### Microservice roles and responsibilities

| Component | Proposed responsibility |
| --- | --- |
| Console | Device inventory, AMT operations, CIRA/APF listener, Console-owned profiles and configuration APIs |
| RPS | Activation/deactivation state machines, profile application, device credential writes to Vault |
| Kong | External TLS/JWT boundary and WebSocket/TCP routing |
| Vault | Shared device and configuration secrets |
| Sample Web UI | Console device workflows and Console-owned configuration |

```mermaid
graph LR
   RPS["RPS<br/>activation · deactivation · maintenance<br/>profile application · device registration"]
   Console["Console<br/>devices · AMT operations · CIRA/APF listener<br/>profiles and all configuration · login"]
   RPS -->|"POST /api/v1/devices"| Console
   RPS -. "config read (option 1 API / option 2 DB)" .-> Console
   style RPS fill:#1976D2,color:#fff
   style Console fill:#1565C0,color:#fff
```

### Activation flow

```mermaid
sequenceDiagram
   participant Admin
   participant UI as Sample Web UI
   participant Kong
   participant Console
   participant DB as Console database
   participant RPS
   participant Vault
   participant RPC as RPC-Go
   participant AMT

   Admin->>UI: Create profile and related configuration
   UI->>Kong: Authenticated Console API request
   Kong->>Console: Profile/configuration write
   Console->>DB: Store profile/configuration
   Console->>Vault: Store AMT_PASSWORD, MEBX_PASSWORD at profiles/{name}
   RPC->>Kong: WSS /activate
   Kong->>RPS: Activation request
   RPS->>Console: Read profile/configuration (option 1 API, option 2 reads Console's database)
   RPS->>Vault: Read profile secrets
   RPS->>RPC: Send WSMAN request
   RPC->>AMT: Forward via LMS/MEI
   AMT-->>RPC: WSMAN response
   RPC-->>RPS: Relay response
   RPS->>Vault: Write device credentials at devices/{guid}
   RPS->>Console: Register/update device metadata
   Console->>DB: Store device record
   AMT->>Kong: Outbound CIRA TLS + APF connection
   Kong->>Console: TCP passthrough to CIRA listener
   Console->>DB: Read device record for MPSUsername
   Console->>Vault: Read MPS_PASSWORD for APF authentication
```

RPS remains the activation orchestrator. Console owns the device record and CIRA/APF endpoint in this proposal. RPS writes device credentials to Vault; Console reads MPS_PASSWORD for APF authentication, while Console writes profile secrets for RPS to read.

## Detailed design by decision

### 1 Console owns profiles, RPS orchestrates provisioning

RPS keeps activation, deactivation and maintenance. No change to the RPS state machines. In
Docker, mps_server is set as RPS_MPS_SERVER=http://console:8181.

**Ownership split**

| Concern | Owner |
| --- | --- |
| Profiles, CIRA / wireless / 802.1x configs, domains, proxy configs | Console |
| Provisioning orchestration, activation and deactivation | RPS |
| Devices, AMT operations, KVM/SOL, login | Console |

RPS still exposes the same CRUD on its own API, so it must be turned off.

**Proposal:** add RPS_MODE, mps by default, console in this deployment. **This is a change in RPS
source and ships in an RPS release.** No deployment configuration substitutes for it: RPS mounts
its routes in its own code, so the setting has to exist there. The config key is `mode` — rc strips
the `rps_` prefix off env vars, the same way RPS_MPS_SERVER sets `mps_server`.

**Two options for the read path**

Ownership is the same in both, and in both RPS configuration CRUD routes under /api/v1 are turned
off when RPS_MODE=console; the health route remains. They differ in where RPS reads the configuration Console owns, in which repo
pays, and in what the two services are coupled through.

| | Option 1, Console's API | Option 2, Console's database |
| --- | --- | --- |
| What RPS_MODE does beyond the route skip | selects the Console API provider; startup probes Console `/healthz` | nothing |
| RPS database connection | none | to Console's database |
| Coupled through | Console's /api/v1/admin, published and versioned | RPS's SQL, private and unversioned |
| `proxyconfigs`, `profiles_proxyconfigs` in Console | not needed | needed, empty |
| `profiles.tags` | no change, Console's DTO is already `[]string` | must become `text[]` |
| `wirelessconfigs.link_policy` | no change, the DTO is already `[]int` | must become `int[]` |
| Domain lookup by suffix | new Console route, gap 2 below | free, RPS queries the table |
| Profile secrets in Vault | needed | needed |
| RPS source change | a data provider and its tables, plus the mode plumbing | the route skip only |

**Recommendation: option 1.** Neither is clearly cheaper, so the decision is what the two services
are coupled through. Option 1 couples them through Console's published API. Option 2 couples them
through RPS's schema, which is internal and unversioned.

#### Option 1 RPS reads from Console's API

With option 1, we need `RPS_MODE=console` to disable RPS configuration CRUD, select the Console API
provider, and remove the RPS database connection. We propose retaining RPS's health route and
probing Console `/healthz` at startup. The choice between options 1 and 2 remains open.

**Reads from Console**

RPS's configuration reads move to Console's API, behind the existing IDB read methods so the state
machines are unchanged. Each read is tenant scoped.

| Config | RPS read site | Console endpoint |
| --- | --- | --- |
| Profile, with AMT and MEBx settings | ProfileManager.getAmtProfile | GET /api/v1/admin/profiles/{name} |
| CIRA config | profiles.getByName, ciraConfigObject | GET /api/v1/admin/ciraconfigs/{name} |
| Wireless and 802.1x | wifiNetworkConfiguration | GET /api/v1/admin/wirelessconfigs/{name}, /api/v1/admin/ieee8021xconfigs/{name} |
| Domain, ACM provisioning cert | DomainCredentialManager.getProvisioningCert, by domain suffix | none today, gap 2 |
| Proxy configs | profiles.getByName, the proxyConfigs join | none today, gap 3 |

Four gaps in that read path:

| # | Gap | Proposal |
| --- | --- | --- |
| 1 | RPS reads `profiles/{name}`, `CIRAConfigs/{configName}`, `Wireless/{profileName}` and `certs/{profileName}`. Console's domain cert path is `certs/domains/{tenantID}/{profileName}`; RPS's TLS path `TLS/{name}` is written by RPS. | With option 1, we need Console to write the profile, CIRA and wireless secrets at RPS's expected paths and align the domain-cert path or adapt the RPS read. |
| 2 | RPS looks a domain up by domain suffix, not by name. Console has GetDomainByDomainSuffix in the domains usecase but no route for it | Console to expose it as a route |
| 3 | Console has no proxy config entity. Proxy is a proxydetails column on ciraconfigs, not RPS's proxyconfigs and profiles_proxyconfigs model | Console to add a proxyconfigs entity, CRUD at /api/v1/admin/proxyconfigs and a profile link table, and return proxyConfigs in the profile read. Until then RPS skips proxy configuration |
| 4 | RPS puts the profile's tags straight into the device payload, so the profile read must return tags as an array | already satisfied — `dto.Profile.Tags` is `[]string`. The `text` column is Console's storage, not its response, so it does not surface on this path |

#### Option 2 RPS reads Console's database

RPS keeps its Postgres provider and its connection string, pointed at Console's database. RPS_MODE
only turns off the routes, which makes Console the sole writer of the shared schema. Reading, RPS
is unchanged.

That sole-writer property settles two of the observations above on its own: the mutually exclusive
creation paths, and the NULL columns Console cannot scan, both of which came from RPS writing rows.

**Requirements:**

| # | Requirement | Why |
| --- | --- | --- |
| 1 | Console creates `proxyconfigs` and `profiles_proxyconfigs`, empty | RPS's profile read joins `profiles_proxyconfigs`. Postgres resolves relation names at parse time, so only the relation is needed. Rows are not wanted: a populated table wakes the proxy state machine, which needs RPS's five-field proxy model that Console does not have |
| 2 | `profiles.tags` becomes `text[]` | RPS puts the profile's tags straight into the device payload. As `text` it reads back as one string and device registration 400s, observation 5 |
| 3 | `wirelessconfigs.link_policy` becomes `int[]` | wireless configuration, if in scope |
| 4 | Console's migrations track RPS's column names and types | RPS's SQL is the contract, and it has no version |
| 5 | Console remains the only writer | RPS's REST APIs off is what guarantees it |

**The risk.** RPS's schema is internal and unversioned. `profiles_proxyconfigs` was an ordinary
additive change on RPS's side and it broke this stack, because additive-for-RPS means a relation
the schema owner must also create, and here the schema owner is Console. The failure surfaces
badly: `ProfileManager.getAmtProfile` swallows the exception, so a missing relation is reported to
the device as profile-not-found. Structurally, Console owns the data while RPS controls its shape.

**Guardrail** if this option is taken: a CI job running RPS's profile, wireless and domain queries
against Console's migrated schema, so a submodule bump fails the build rather than activation.

**Reversible.** The two tables are empty with no Console entity or routes behind them, so moving to
option 1 later costs one down-migration.

### 2 RPS supports both deployments

| Deployment | RPS_MODE | RPS config CRUD | RPS database | Configuration read from |
| --- | --- | --- | --- | --- |
| MPS + RPS | mps | on | rpsdb | its own tables |
| Console + RPS, option 1 | console | off (health on) | none | Console's API |
| Console + RPS, option 2 | console | off (health on) | Console's | Console's tables |

mps stays the default, so existing deployments are unchanged.

### 3 One database, shared Vault

With option 1, we need one Console-owned database and no RPS database connection. We propose
`consoledb` as its name; renaming the existing `rpsdb` is a separate migration operation.

Whether RPS connects to it is the option-1 / option-2 split.

Under **option 1** RPS needs no database: all of its tables are configuration and it keeps no device
or runtime state, so its connection string is dropped. It must not read Console's database either —
both ship independent schemas for the same table names with diverging column types, and neither is
a superset of the other.

Under **option 2** RPS keeps its connection string, pointed at Console's database, and the schema
divergences are closed on Console's side per the requirements under
[1](#option-2-rps-reads-consoles-database).

RPS and MPS already share one Vault, and the namespaces don't collide. With option 1, we need Console
to read `MPS_PASSWORD` from `devices/{guid}` written by RPS for CIRA APF authentication, and write profile secrets at the paths in
[1](#1-console-owns-profiles-rps-orchestrates-provisioning). We also propose seeding `MPSCerts` from
Console's root certificate for RPS's TLS activation path.

**Requirements:**

| # | Requirement | Why |
| --- | --- | --- |
| 1 | With option 1, Console owns the only database; `consoledb` is the proposed name | RPS needs no database connection. Renaming the existing `rpsdb` database is a separate migration operation |
| 2 | **Option 1 only.** Drop RPS_CONNECTION_STRING | RPS has no database under option 1. Option 2 keeps it, pointed at consoledb |
| 3 | **Option 1 only.** RPS serves activation without its own database and waits for Console `/healthz` before starting listeners | the configuration provider is Console's API |
| 4 | With option 1, Console must normalize the Vault base path before joining secret keys | RPS may use the shared `secret/data/` path; Console must avoid double slashes in Vault requests |
| 5 | With option 1, we propose a one-time seed of `MPSCerts` from Console's root certificate | RPS's TLS activation path requires this secret |
| 6 | With option 1, Console needs Vault read access to `MPS_PASSWORD` at `devices/{guid}` for CIRA APF authentication, and write access to profile secrets | RPS writes device credentials, including `MPS_PASSWORD`, at activation; RPS reads profile secrets |

### 4 Device API compatibility

Console must serve the endpoints RPS calls, and persist `status`, `activatedAt` and
`lastProvisionedAt` in `deviceInfo`:

- `GET /api/v1/devices/{guid}?tenantId=...`
- `POST /api/v1/devices`
- `PATCH /api/v1/devices`
- `DELETE /api/v1/devices/{guid}?tenantId=...`
- `DELETE /api/v1/devices/refresh/{guid}?tenantId=...`

The contract change is upsert: a POST for a GUID that already exists must update that row instead of
failing. MPS behaves this way; Console returns 409. RPS posts the same device more than once per
activation — registration and provisioning status always, plus CIRA registration with mpsusername on
the CIRA path — so a 409 on any of them fails provisioning.

**Proposal:** on GUID conflict, POST merges the supplied fields the same way PATCH does. 201 stays
"created", 200 means "merged". A caller can then overwrite mpsusername, hostname or tags on an existing
device; the control against that is the trust boundary in [5](#5-trust-boundary).

If duplicate POSTs may run concurrently, we propose serializing merges by GUID or making the merge
atomic to avoid lost field updates.

DELETE /api/v1/devices/refresh/{guid} is called after an AMT password change. Console caches a WSMAN
connection per GUID, and without this route it keeps using the old password.

### 5 Trust boundary

The proposal keeps the Cloud 2.x trust model: auth is enforced at the gateway, not on the service APIs
behind it.

**Proposal:** a Console auth mode, `auth.gatewayEnforced` (`AUTH_GATEWAY_ENFORCED`), used with
`AUTH_DISABLED=false`. It changes one thing: `/api` is mounted without Console's JWT middleware.
Login still checks credentials and signs the JWT and session cookie Kong verifies, the relay token is
still signed per device and checked by Console, and a JWT key is still required. Console refuses to
start with both `disabled` and `gatewayEnforced` set. Tenant comes from the `x-tenant-id` header and is
unaffected.

| Behaviour | MPS | Console, gateway-enforced |
| --- | --- | --- |
| Login checks credentials and signs the JWT | yes | yes |
| JWT checked on `/api` by the service | no | no |
| JWT checked on `/api` by Kong | yes | yes |
| Relay token signed and checked by the service | yes | yes |
| RPS calls the service without credentials | yes | yes |

This rests on one invariant: **8181 is only on the internal Compose network, never published to the
host.**

Known gaps, bounded by that invariant:

- **RPS→Console is unauthenticated.** Any caller on the internal network can register, merge or delete
  a device, or drive AMT operations, indistinguishably from RPS. Closing this needs a service token or
  mTLS between RPS and Console — an RPS change, out of scope for v3.0.
- **The configuration reads run on the same path.** Per
  [1](#1-console-owns-profiles-rps-orchestrates-provisioning) RPS reads profiles, wireless, 802.1x and
  domain configs over that same unauthenticated API.

### 6 Migration from MPS + RPS

Moving to Console + RPS requires a data migration, not only a Compose or routing change. MPS owns device inventory in mpsdb; RPS owns profiles and provisioning configuration in rpsdb; Vault holds device and configuration secrets. The migration must preserve tenant ownership and references while avoiding a shared, incompatible database schema.

**Open decisions:** whether migration is online or requires downtime; which historical fields and records are in scope; how secrets and encrypted database fields are converted; whether the importer is one-time or rerunnable; and the supported rollback window and data-loss objective.

**Proposal:** provide a repeatable migration/export-import procedure with a pre-migration backup, write freeze, validation, cutover, and rollback. The option 1 / option 2 read-path choice remains open; either option must move the source data into Console-owned storage before Console becomes the source of truth.

| Source | Proposed target | Migration notes |
| --- | --- | --- |
| mpsdb.devices | Console device inventory | Preserve GUID, tenant, tags, device metadata, activation/provisioning status, and CIRA username. Do not copy live socket state or MPS instance affinity; connections must be re-established. |
| rpsdb.profiles and profile links | Console profiles and associations | Convert fields and nullability to Console's model; preserve profile names, tenant IDs, tags, CIRA/wireless/802.1x references, and activation settings. |
| rpsdb.ciraconfigs, domains, wirelessconfigs, ieee8021xconfigs, proxy configuration | Corresponding Console configuration | Reconcile unsupported proxy data and domain certificate path differences before cutover; preserve relationships and tenant scope. |
| Shared Vault | Existing compatible paths or controlled path migration | Keep device credentials at devices/{guid}. Verify profile/configuration secret keys and migrate paths without writing plaintext secrets to export files. |

**Proposed migration sequence:**

1. Inventory source databases, Vault paths, service versions, tenant mappings, and unsupported configuration; take restorable database and Vault backups.
2. Freeze configuration and device-inventory writes, then export records and transform them into Console's schema using a repeatable importer or supported Console APIs. Do not point both services at the legacy shared schema.
3. Preserve Vault secrets in Vault; reconcile key/path differences and verify required secrets by read checks without logging their values.
4. Validate record counts, GUID uniqueness, tenant assignments, profile references, device metadata, and representative credential lookups before switching traffic.
5. Switch the gateway/UI and RPS configuration provider during a planned cutover. Keep legacy databases and services read-only until the new deployment is accepted.
6. Define rollback to the pre-cutover services and data snapshots, including how to handle writes made after cutover so rollback does not lose or split-brain data.
