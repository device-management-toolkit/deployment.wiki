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
  - [7 Deployment profiles and provider selection](#7-deployment-profiles-and-provider-selection)
  - [8 Console scaling and device affinity](#8-console-scaling-and-device-affinity)
- [Review feedback](#review-feedback)
  - [Deployment profiles](#deployment-profiles)
  - [Greenfield and brownfield differ only at first start](#greenfield-and-brownfield-differ-only-at-first-start)
  - [Differences from the current implementation](#differences-from-the-current-implementation)
  - [Vault paths Console and RPS must agree on](#vault-paths-console-and-rps-must-agree-on)
  - [Certificate reuse is the brownfield precondition](#certificate-reuse-is-the-brownfield-precondition)
  - [API additions accepted as Console scope](#api-additions-accepted-as-console-scope)
  - [Changes the ADR body needs](#changes-the-adr-body-needs)
  - [Proposed diagrams](#proposed-diagrams)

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
| 4 | Problem 3 worked around by seeding the Vault key, activation reports success but the device is not in the Sample Web UI | Console runs with AUTH_DISABLED=false and RPS sends no credentials, so all three POSTs to /api/v1/devices on the CIRA path - registration, CIRA registration and provisioning status - are 401 and no device row is ever created. Activation itself succeeds, and the only sign on the device is one line, "CIRA: Failed to save device to mps", followed by "Device activated successfully". | [5](#5-trust-boundary) |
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
   gateway; the unauthenticated surface behind it is wider than 2.x, since RPS also reads Console's
   configuration over that same path. With Console + RPS, we propose gateway-enforced
   auth (`AUTH_GATEWAY_ENFORCED=true`, `AUTH_DISABLED=false`) and `8181` internal-only, never
   published to the host. See [5](#5-trust-boundary).

6. **Migration from MPS + RPS to Console + RPS must be planned.** Propose an explicit, repeatable migration for device inventory, configuration, and Vault secrets, with verification and rollback. See [6](#6-migration-from-mps--rps).

7. **Support three deployment profiles with standalone defaults.** Standalone Console, Cloud
   greenfield, and Cloud brownfield use two explicitly selected providers for secrets and CIRA
   certificates. Leaving the settings unset preserves standalone behavior. See
   [7](#7-deployment-profiles-and-provider-selection).

8. **Console is single-instance for v3.0.** Horizontal CIRA scaling and MPS Router device affinity
   are not replaced in this release; this is a documented regression from Cloud v2 and a follow-up
   requirement before scaling Console horizontally. See
   [8](#8-console-scaling-and-device-affinity).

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
      subgraph Core["Core Services - internal network only, never published to the host"]
         Console["Console, single instance<br/>:8181 REST API + WS Relay<br/>:4433 CIRA (TLS+APF)"]
         RPS["RPS<br/>:8080 WebSocket (activation)<br/>config API off (RPS_MODE=console)"]
      end
      subgraph Backing["Backing Services (3rd Party)"]
         DB["Console database :5432"]
         Vault["Vault :8200<br/>MPSCerts · devices/guid · profile secrets"]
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
   RPS -->|"POST /api/v1/devices, upsert"| Console
   RPS -. "option 1, configuration API" .-> Console
   RPS -. "option 2, direct DB and schema compatibility required" .-> DB
   Console --> DB
   Console -->|"read MPSCerts for the CIRA listener"| Vault
   Console -->|"read devices/{guid}, write profile secrets"| Vault
   RPS -->|"write devices/{guid}, read profile secrets"| Vault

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
   RPS -->|"write devices/{guid}, read profile secrets"| Vault[Vault :8200]
   Console -->|"read MPSCerts for the CIRA listener"| Vault
   Console -->|"read devices/{guid}, write profile secrets"| Vault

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

Standalone Console, Cloud v2 MPS + RPS, and Console + RPS are three separate deployment profiles; RPS_MODE selects the RPS deployment per [decision 2](#2-rps-supports-both-deployments).

```mermaid
flowchart TB
   subgraph SA["Standalone Console"]
      ConsoleSA[Console] --> SADB[("Console database<br/>devices, configuration,<br/>secrets encrypted in columns")]
   end
   subgraph V2["Cloud v2, MPS + RPS, the brownfield source"]
      MPS2[MPS] --> MPSDB[("mpsdb<br/>devices")]
      RPS2[RPS] --> RPSDB[("rpsdb<br/>configuration")]
      MPS2 --- V2Vault[("Vault<br/>MPSCerts, devices/guid,<br/>profile secrets")]
      RPS2 --- V2Vault
   end
   subgraph CP["Console + RPS cloud, greenfield and brownfield"]
      ConsoleC[Console] --> CDB[("Console database<br/>devices and configuration")]
      RPSC[RPS] -. "option 1, configuration API" .-> ConsoleC
      RPSC -. "option 2, direct DB" .-> CDB
      ConsoleC --- CVault[("Vault<br/>MPSCerts, devices/guid,<br/>profile secrets")]
      RPSC --- CVault
   end
   V2 -. "migrate records, secrets stay in Vault" .-> CP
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
   CDB[("Console database")]
   Vault[("Vault")]
   RPS -->|"POST /api/v1/devices, upsert"| Console
   RPS -. "option 1, configuration over Console's API" .-> Console
   RPS -. "option 2, configuration direct from the database" .-> CDB
   Console --> CDB
   RPS -->|"write devices/{guid}, read profile secrets"| Vault
   Console -->|"read MPSCerts and devices/{guid}, write profile secrets"| Vault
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

   Console->>Vault: Read existing MPSCerts at startup
   Vault-->>Console: Existing MPS root and server TLS material
   Console->>Console: Start the CIRA listener on 4433
   Note over Console: Fail startup if MPSCerts is missing or unreadable, never generate a replacement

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
   Note over RPS,AMT: CIRA configuration installs the MPS root into AMT's trusted store
   RPS->>Vault: Write device credentials at devices/{guid}
   loop Registration, CIRA registration (when enabled), and provisioning status
      RPS->>Console: POST /api/v1/devices
      Console->>DB: Insert or merge by GUID
   end
   AMT->>Kong: Outbound CIRA TLS + APF connection
   Kong->>Console: TCP passthrough to CIRA listener
   Console-->>AMT: Present server certificate from MPSCerts
   AMT->>AMT: Validate against MPS root installed at activation
   Console->>DB: Read device record for MPSUsername
   Console->>Vault: Read MPS_PASSWORD for APF authentication
   Console-->>AMT: APF authentication succeeds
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

RPS still exposes the same CRUD on its own API, so it must be turned off. RPS's configuration API
is withdrawn in this deployment, not reproduced by Console; ISVs move to Console's API, with a
field mapping for profile tags, wireless link policy, the proxy model, and domain lookup by suffix.

**Proposal:** add RPS_MODE, mps by default, console in this deployment. **This is a change in RPS
source and ships in an RPS release.** No deployment configuration substitutes for it: RPS mounts
its routes in its own code, so the setting has to exist there. The config key is `mode` - rc strips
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
| 4 | RPS puts the profile's tags straight into the device payload, so the profile read must return tags as an array | already satisfied - `dto.Profile.Tags` is `[]string`. The `text` column is Console's storage, not its response, so it does not surface on this path |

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
or runtime state, so its connection string is dropped. It must not read Console's database either -
both ship independent schemas for the same table names with diverging column types, and neither is
a superset of the other.

Under **option 2** RPS keeps its connection string, pointed at Console's database, and the schema
divergences are closed on Console's side per the requirements under
[1](#option-2-rps-reads-consoles-database).

RPS and MPS already share one Vault, and the namespaces don't collide. With option 1, we need Console
to read `MPS_PASSWORD` from `devices/{guid}` written by RPS for CIRA APF authentication, and write profile secrets at the paths in
[1](#1-console-owns-profiles-rps-orchestrates-provisioning). For brownfield deployments, Console must read the existing
`MPSCerts` in place rather than seeding it from Console's root certificate.

**Requirements:**

| # | Requirement | Why |
| --- | --- | --- |
| 1 | With option 1, Console owns the only database; `consoledb` is the proposed name | RPS needs no database connection. Renaming the existing `rpsdb` database is a separate migration operation |
| 2 | **Option 1 only.** Drop RPS_CONNECTION_STRING | RPS has no database under option 1. Option 2 keeps it, pointed at consoledb |
| 3 | **Option 1 only.** RPS serves activation without its own database and waits for Console `/healthz` before starting listeners | the configuration provider is Console's API |
| 4 | With option 1, Console must normalize the Vault base path before joining secret keys | RPS may use the shared `secret/data/` path; Console must avoid double slashes in Vault requests |
| 5 | With option 1, Console reads the existing `MPSCerts` in place; it does not seed or generate a new root. Console fails to start if `MPSCerts` is missing or unreadable | RPS's TLS activation path requires this secret, and reusing the existing MPS root is required for brownfield devices to reconnect |
| 6 | With option 1, Console needs Vault read access to `MPS_PASSWORD` and `AMT_PASSWORD` at `devices/{guid}` for CIRA APF and WSMAN authentication, and write access to `profiles/{name}`, `CIRAConfigs/{name}`, `Wireless/{name}` and `certs/{profileName}` | RPS writes device credentials, including `MPS_PASSWORD` and `AMT_PASSWORD`, at activation; RPS reads these paths for profile, CIRA, wireless and domain-certificate secrets |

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
activation - registration and provisioning status always, plus CIRA registration with mpsusername on
the CIRA path - so a 409 on any of them fails provisioning.

**Proposal:** on GUID conflict, POST merges the supplied fields the same way PATCH does. 201 stays
"created", 200 means "merged". A caller can then overwrite mpsusername, hostname or tags on an existing
device; the control against that is the trust boundary in [5](#5-trust-boundary).

If duplicate POSTs may run concurrently, we propose serializing merges by GUID or making the merge
atomic to avoid lost field updates.

DELETE /api/v1/devices/refresh/{guid} is called after an AMT password change. Console caches a WSMAN
connection per GUID, and without this route it keeps using the old password. Console reads device
credentials from Vault at the point of use rather than caching its own copy, so RPS must write the
rotated password to Vault before calling this route; refreshing first re-caches the old value.

### 5 Trust boundary

The proposal keeps the Cloud 2.x pattern of gateway-enforced authentication, but the unauthenticated
surface behind the gateway is wider than 2.x: RPS now also reads Console's configuration over that
same path, not only device operations.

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

This is a deployment requirement, not only an assumption: **8181 is only on the internal Compose
network, never published to the host.**

Known gaps, bounded by that requirement:

- **RPS→Console is unauthenticated.** Any caller on the internal network can register, merge or delete
  a device, or drive AMT operations, indistinguishably from RPS. Closing this needs a service token or
  mTLS between RPS and Console - an RPS change, deferred to a future release (proposed v3.1), out of
  scope for v3.0.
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
| Shared Vault | Existing Vault, adopted in place | Preserve `MPSCerts` unchanged for brownfield. Keep device credentials at `devices/{guid}`; verify and reconcile configuration-secret paths without writing plaintext secrets to export files. |

**Proposed migration sequence:**

1. Inventory source databases, Vault paths, service versions, tenant mappings, and unsupported configuration; take restorable database and Vault backups.
2. Freeze configuration and device-inventory writes, then export records and transform them into Console's schema using a repeatable importer or supported Console APIs. Do not point both services at the legacy shared schema.
3. Preserve Vault secrets in Vault, including `MPSCerts` unchanged; reconcile key/path differences and verify required secrets by read checks without logging their values. Do not rotate or regenerate the MPS root during brownfield cutover.
4. Validate record counts, GUID uniqueness, tenant assignments, profile references, device metadata, certificate-chain continuity, and representative credential lookups before switching traffic.
5. Switch the gateway/UI and RPS configuration provider during a planned cutover. Keep legacy databases and services read-only until the new deployment is accepted.
6. Define rollback to the pre-cutover services and data snapshots, including how to handle writes made after cutover so rollback does not lose or split-brain data.

### 7 Deployment profiles and provider selection

Console supports three deployment profiles. The secret provider and CIRA certificate source are
separate startup selections; their defaults preserve the existing standalone installation.

| Profile | Database | Secret provider | CIRA certificate source | RPS |
| --- | --- | --- | --- | --- |
| Standalone Console | Console-owned, including embedded | Database-encrypted columns | Local files; CIRA disabled by default | None |
| Cloud greenfield | One Console-owned database | Shared Vault | `MPSCerts` created once by deployment bootstrap, then read by Console | Activation orchestrator |
| Cloud brownfield | Console-owned database populated from MPS/RPS data | Existing shared Vault | Existing `MPSCerts` adopted in place and read by Console | Activation orchestrator |

**Proposal:** unset provider settings mean standalone behavior. Cloud deployments must explicitly
select Vault-backed secrets and Vault-backed CIRA certificates. Console must validate the selected
provider at startup; in Vault certificate mode, missing or unreadable `MPSCerts` is fatal. It must
not fall back to database secrets, local certificate files, or a newly generated identity.

Greenfield and brownfield use the same runtime profile after startup. They differ only in the
deployment bootstrap: greenfield provisions the CIRA identity once before Console starts;
brownfield retains the existing MPS identity and its existing Vault paths.

### 8 Console scaling and device affinity

**Decision for v3.0:** Console is deployed as a single instance. The CIRA listener keeps active
connections in process, and this proposal does not replace MPS Router's `mpsinstance`-based device
affinity. Horizontal Console scaling is unsupported in this release; devices must reconnect after
an instance restart. This is a regression from Cloud v2's horizontally routed MPS tier and must be
resolved before Console is scaled horizontally. The migrated `mpsinstance` value is not a routing
mechanism in Console mode.

## Review feedback

Architecture-level feedback from reviewing this proposal against the [Cloud v2 architecture reference](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive) and the current Console and RPS sources.

Scope reviewed: the end-state where Console owns every REST API, including the configuration APIs RPS serves in v2, and Console's database owns all the data behind them. RPS is then an activation, deactivation and maintenance orchestrator with no REST surface and no database.

The direction proposed is that **Console adapts**: it works with the single database, the shared Vault and the missing APIs, while the standalone on-premises deployment continues to work unchanged. The differences this rests on are recorded in [differences from the current implementation](#differences-from-the-current-implementation).

Code references are permalinks pinned to Console [`46b1d54`](https://github.com/device-management-toolkit/console/commit/46b1d549df0badc585dbde16b8cd98de2b82b829) and RPS [`b797117`](https://github.com/device-management-toolkit/rps/commit/b797117f8656dca148590e4a13cdaeee8074f2be), both on `main`, so the line numbers stay valid as the branches move.

### Deployment profiles

Console has to serve three deployments from one codebase. Most of the feedback above applies to the two cloud profiles. The standalone profile is a constraint on the solution, not a target of it.

| Profile | Database | Secret store | CIRA listener | RPS | Status |
| --- | --- | --- | --- | --- | --- |
| **Standalone Console** (enterprise, on-premises) | Console's own, including embedded | Encrypted columns under `APP_ENCRYPTION_KEY` | Disabled; Console reaches AMT directly on the LAN | None | Ships today. Must keep working unchanged |
| **Console + RPS cloud, greenfield** | One Console database | Shared Vault | Enabled; `MPSCerts` created once at first deployment | Orchestrates activation | Target of this ADR |
| **Console + RPS cloud, brownfield** | One Console database, migrated from `mpsdb` and `rpsdb` | Shared Vault, already populated | Enabled; `MPSCerts` adopted in place, never generated | Orchestrates activation | Target of this ADR, [decision 6](#6-migration-from-mps--rps) |

**Proposal:** Console adopts the single database and shared Vault for the cloud profiles, and adds the missing APIs, behind two selectable providers whose defaults reproduce standalone behaviour exactly.

| Abstraction | Default (standalone) | Cloud profiles |
| --- | --- | --- |
| Secret provider | `database` - encrypted columns, as today | `vault` - device and profile secrets in the shared Vault at the paths RPS reads and writes |
| CIRA certificate source | `file` - local certificate and key, CIRA off by default | `vault` - `MPSCerts` read in place |

This is not a new idea for Console. The choice between Vault and the database is already in the code, just made in the wrong place:

- **Domains.** Fetches the certificate from Vault when a certificate store is configured and the database column is empty, and carries on with whatever the database held when it is not ([`domains/usecase.go` L140-L152](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/usecase/domains/usecase.go#L140-L152)).
- **Profile export.** Tries to decrypt the domain's provisioning certificate password, and treats a failed decryption as "this one came from Vault as plaintext" ([`profiles/usecase.go` L231-L238](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/usecase/profiles/usecase.go#L231-L238)).

Each read site decides for itself, so the answer can differ from one to the next, and nothing states what the deployment as a whole is doing.

**Proposal:** make it one choice, read once at startup, and apply it everywhere. Individual read sites stop deciding.

Three rules keep the standalone deployment safe:

1. **Standalone is the default.** A deployment that sets nothing new behaves exactly as it does today: secrets encrypted into Console's database ([`devices/usecase.go` L114-L128](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/usecase/devices/usecase.go#L114-L128)), certificates read from local files ([`app.go` L220-L223](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/app/app.go#L220-L223)). Nobody has to change a standalone install.
2. **Never mix the two.** A deployment reads its secrets from Vault or from the database, never from both. The either/or fallbacks in the code today are there to help migration; they are not a way to run.
3. **Fail loudly, not quietly.** In Vault mode, Console does not quietly fall back to the database if Vault is unreachable, and does not quietly generate a certificate if `MPSCerts` is missing. It refuses to start.

Rule 3 matters most at cutover. Without it, one wrong Vault setting gives a Console that looks healthy, turns away every device that tries to authenticate, and offers a certificate no device recognises. The deployment appears to work and manages nothing. With rule 3, it stops at startup and says why.

### Greenfield and brownfield differ only at first start

Once running, the two cloud profiles are the same deployment. They differ in what already exists when Console first starts, which is what [decision 6](#6-migration-from-mps--rps) has to cover.

| Concern | Greenfield | Brownfield |
| --- | --- | --- |
| Device inventory (DB) | Empty; populated as devices activate | Migrated from `mpsdb.devices`, preserving GUID, tenant, tags, CIRA username and provisioning status |
| Configuration (DB) | Created through Console's APIs | Migrated from `rpsdb` profiles, CIRA, domains, wireless and 802.1x into Console's model |
| `MPSCerts` (Vault) | Created once at deployment and written to Vault | **Adopted in place, never regenerated.** See [certificate reuse](#certificate-reuse-is-the-brownfield-precondition) |
| `devices/{guid}` secrets (Vault) | Written by RPS as each device activates | Already present; Console begins reading them |
| Profile secrets (Vault) | Written by Console at the paths RPS reads | Already present for migrated profiles; verify by read check before cutover |
| CIRA connections (runtime, neither) | None yet | Break at cutover and re-establish against Console, provided the certificate precondition holds |

Nothing in the brownfield column requires a code path the greenfield profile does not also use. The migration is a data and ordering problem, not a second implementation.

Secrets stay where they are throughout. Because both cloud profiles read Vault, [decision 6](#6-migration-from-mps--rps)'s "keep device credentials at `devices/{guid}`" is accurate as written: the migration moves device records, not device secrets, and nothing has to decrypt and re-encrypt a credential on the way.

### Differences from the current implementation

The baseline the proposal rests on: what v2 does today, and where Console differs. Split by whether the proposal answers the difference or leaves it open.

**Addressed by this proposal**

| # | Concern | Cloud v2 (MPS + RPS) | Console today | How it is addressed |
| --- | --- | --- | --- | --- |
| 1 | Device and profile secrets | Vault only, at `devices/{guid}` and `profiles/{name}` | Encrypted into Console's own database columns; Vault used narrowly, mainly for domain certificates | The secret provider in [deployment profiles](#deployment-profiles): Vault for the cloud profiles, the database for standalone. [Decision 3](#3-one-database-shared-vault) requirement 6 and the [decision 1](#option-1-rps-reads-from-consoles-api) gap 1 still name Vault paths Console does not read or write, so both need rewording |
| 2 | CIRA APF authentication | MPS verifies the device password against Vault `devices/{guid}/MPS_PASSWORD` | Console compares `MPSUsername` and `MPSPassword` read from its device record ([`cira/handler.go` L107-L118](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/controller/tcp/cira/handler.go#L107-L118)) | Console reads `MPS_PASSWORD` from `devices/{guid}` in the cloud profiles, so the password does not travel in the device API body and exists in one copy. Open item 3 |
| 3 | CIRA server TLS identity | MPS reads `MPSCerts` from Vault; self-signed fallback when absent | Local certificate and key files, with `common_name` defaulting to a detected IP address | `MPSCerts` read in place, with no generation and no fallback; see [certificate reuse](#certificate-reuse-is-the-brownfield-precondition). Replaces [decision 3](#3-one-database-shared-vault) requirement 5 |
| 4 | Configuration API surface | RPS serves profiles, domains, CIRA, wireless, 802.1x and proxy CRUD | Console serves all of these except proxy, and has no domain-lookup-by-suffix route | Console adds the proxy entity and CRUD, and the domain-lookup-by-suffix route; see [API additions](#api-additions-accepted-as-console-scope) |

**Gaps this proposal does not yet answer**

| # | Concern | Cloud v2 (MPS + RPS) | Console today | What is still undecided | What is expected |
| --- | --- | --- | --- | --- | --- |
| 5 | Horizontal scaling of the CIRA tier | MPS Router resolves `mpsinstance` from the database and TCP-proxies to the owning MPS | Single in-process CIRA listener; the `mpsinstance` column exists with no routing tier behind it | Whether v3.0 is single-instance Console, or device affinity gets a replacement design. Either is defensible; saying nothing reads as an oversight rather than a decision, and v2 shipped horizontal MPS scaling as a feature | A stated position in this ADR. If single-instance: say so, record it as a regression from v2, and either drop `mpsinstance` or document it as unused. If scaled: a device-affinity design, covering how Console claims a device on CIRA connect, releases it on shutdown, and how a request reaches the instance holding the connection |
| 6 | Unauthenticated internal surface | Device operations behind the gateway | Same model proposed, plus the configuration reads | [Decision 5](#5-trust-boundary) claims parity with the 2.x trust model. It is wider: provisioning certificates, profile secrets and CIRA credentials now cross the same unauthenticated path. Needs restating, with what crosses it enumerated | [Decision 5](#5-trust-boundary) reworded to claim a wider surface than 2.x rather than parity, listing what crosses it; the "8181 is never published to the host" invariant stated as a deployment requirement rather than an assumption; and the service token or mTLS between RPS and Console recorded as deferred, with the release it is expected in |

### Vault paths Console and RPS must agree on

Selecting the Vault provider is not enough on its own. Console and RPS have to use the same paths, and today they do not.

| # | Change | Why |
| --- | --- | --- |
| 1 | Console writes profile, CIRA and wireless secrets at the paths RPS reads | RPS's read sites stay unchanged; see the [decision 1](#option-1-rps-reads-from-consoles-api) gap 1 |
| 2 | Align the domain certificate path, or adapt RPS's read of it | Console writes `certs/domains/{tenantID}/{profileName}`; RPS reads `certs/{profileName}`. ACM activation fails while these disagree |
| 3 | Normalise the Vault base path before joining keys | Already [decision 3](#3-one-database-shared-vault) requirement 4; avoids double slashes on the shared `secret/data/` path |

### Certificate reuse is the brownfield precondition

[Decision 3](#3-one-database-shared-vault) requirement 5 proposes seeding `MPSCerts` from Console's root certificate. For existing deployments this is reversed, and it is the single item that decides whether migrated devices reconnect at all. The MPS root is load-bearing in two places on the firmware side:

1. **CIRA trust.** RPS installed the MPS root into AMT's trusted root store with `AddTrustedRootCertificate` at activation. Console's CIRA listener must present a leaf chaining to that same root, or the TLS handshake fails permanently. AMT does not retry its way out of a trust failure.
2. **The E2E TLS device leaf.** Each device certificate at `devices/{guid}/TLS_ISSUED_CERTIFICATE` was signed by the MPS root private key, and AMT holds the matching private key internally. It cannot be reissued without re-running `GenerateKeyPair` and `AddCertificate` on the device.

**Proposal:** replace requirement 5 with an in-place read. Console reads the existing MPS root and server TLS material from `MPSCerts` unchanged; it neither generates a root nor relocates the existing one. A Console deployment that cannot read `MPSCerts` must fail to start rather than fall back to generating a self-signed set, because that fallback turns a Vault misconfiguration at cutover into a silent loss of every migrated device.

### API additions accepted as Console scope

The missing APIs are Console's to add. Each is additive, so none of them changes standalone behaviour: a standalone deployment gains endpoints and an entity it need not use.

| # | Addition | Why | Standalone impact |
| --- | --- | --- | --- |
| 1 | `proxyconfigs` entity, CRUD at `/api/v1/admin/proxyconfigs`, a profile link table, and `proxyConfigs` returned in the profile read | Console has no proxy entity; proxy is a `proxydetails` column on `ciraconfigs`. RPS's model has five fields and its profile read joins a link table. Without this, `rpsdb` proxy configuration has no migration destination and migrated profiles silently lose the capability | New, unused unless configured |
| 2 | Domain lookup by domain suffix | RPS resolves the ACM provisioning certificate by DNS suffix, not by name. Every ACM activation depends on it. The usecase method exists; only the route is missing | New route, additive |
| 3 | Upsert on `POST /api/v1/devices` | RPS posts the same GUID more than once per activation; a 409 on any of them fails provisioning. Already [decision 4](#4-device-api-compatibility) | Changes a 409 to a merge; no standalone caller relies on the conflict |
| 4 | `DELETE /api/v1/devices/refresh/{guid}` | Console caches a WSMAN connection per GUID and would otherwise keep using the old password after a rotation. Already [decision 4](#4-device-api-compatibility) | New route, additive |

Two questions to settle alongside them:

- **Do Console's APIs match RPS's?** ISVs build against the RPS REST API today, and [the toolkit documentation tells them to](https://github.com/device-management-toolkit/deployment/wiki/Device-Management-Toolkit-Architecture-Deep-Dive#14-production-integration-guide). If the request and response shapes differ, this is a breaking change and has to be called one. RPS serves proxy CRUD that Console has no entity for ([`proxy/index.ts` L18-L22](https://github.com/device-management-toolkit/rps/blob/b797117f8656dca148590e4a13cdaeee8074f2be/src/routes/admin/proxy/index.ts#L18-L22)), and Console has the domain-by-suffix lookup as a usecase with no route behind it ([`domains/usecase.go` L98](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/usecase/domains/usecase.go#L98)).
- **Who updates Console's copy of the AMT password?** RPS changes the password during maintenance and writes it to `devices/{guid}` in Vault ([`changePassword.ts` L102-L107](https://github.com/device-management-toolkit/rps/blob/b797117f8656dca148590e4a13cdaeee8074f2be/src/stateMachines/maintenance/changePassword.ts#L102-L107)), while Console keeps its own encrypted copy ([`devices/usecase.go` L114-L128](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/usecase/devices/usecase.go#L114-L128)). The refresh route in [decision 4](#4-device-api-compatibility) does not exist in Console yet; once added it would only drop the cached connection, so a stale stored copy is read again.

**Proposal:** adapt Console in both cases, and leave RPS's behaviour as it is.

| # | Adaptation in Console | Why this way round |
| --- | --- | --- |
| 1 | Keep Console's API as the published contract, and declare RPS's configuration API withdrawn in the cloud profiles rather than reproduced. Publish a field mapping for the known differences: profile tags, wireless link policy, the proxy model, and domain lookup by suffix | RPS's API and its schema are internal and unversioned. Making Console match them field for field rebuilds exactly the coupling that [decision 1](#1-console-owns-profiles-rps-orchestrates-provisioning) rejects option 2 for. A mapping ISVs can read beats a compatibility layer nobody can version. Some of the mapping is already free: Console's profile DTO returns tags as an array ([`profile.go` L37](https://github.com/device-management-toolkit/console/blob/46b1d549df0badc585dbde16b8cd98de2b82b829/internal/entity/dto/v1/profile.go#L37)) |
| 2 | In Vault mode, Console does not keep its own copy of device credentials. It reads the AMT and MPS passwords from `devices/{guid}` at the point of use, so the refresh route only has to drop the cached connection | RPS already writes the rotated password to `devices/{guid}` at the end of maintenance, so nothing new is asked of RPS. The stale-copy problem disappears rather than being synchronised, and the same change closes the two-copies difference in row 2 above |

One ordering requirement follows from adaptation 2: RPS must write the new password to Vault **before** it calls the refresh route. Refreshing first makes Console re-read and re-cache the old value.

### Changes the ADR body needs

The review above is written as feedback. These are the edits to the decisions themselves, where the current text states something the code contradicts or a position it does not yet take. Rows 1 to 6 are the decision text; rows 7 to 12 are the diagrams.

| # | Change | Where | Status |
| --- | --- | --- | --- |
| 1 | Promote the deployment profiles and the two selectable providers to a numbered decision, with standalone as the default | new decision, extends [3](#3-one-database-shared-vault) | Fixed |
| 2 | Rewrite requirement 5: Console reads the existing `MPSCerts` in place, rather than seeding it from Console's root certificate. Add the fail-fast rule, with no file-path or self-signed fallback | [3](#3-one-database-shared-vault) | Fixed |
| 3 | Reword requirement 6 and the option 1 gap 1 so they stop naming Vault paths Console neither reads nor writes, and state the paths Console will use | [3](#3-one-database-shared-vault), [1](#option-1-rps-reads-from-consoles-api) | Fixed |
| 4 | Replace the parity claim with a statement that the surface is wider than 2.x, listing what crosses it, and record the "8181 is never published to the host" invariant as a deployment requirement | [5](#5-trust-boundary) | Fixed |
| 5 | Add the scaling position: single-instance Console for v3.0, or a device-affinity design replacing the MPS Router | new decision | Fixed |
| 6 | Record that RPS's configuration API is withdrawn in the cloud profiles, with the field mapping ISVs need | [1](#1-console-owns-profiles-rps-orchestrates-provisioning) | Fixed |
| 7 | Correct the roles diagram. Option 2's configuration read is drawn as an arrow into Console, but under option 2 RPS reads Console's database directly. As drawn, the two options are indistinguishable | [microservice roles](#microservice-roles-and-responsibilities) | Fixed |
| 8 | Add the CIRA TLS handshake to the activation flow: Console loading `MPSCerts`, presenting the server certificate, and AMT validating it against the MPS root installed at activation. No diagram shows the certificate path, which is what brownfield reconnection depends on | [activation flow](#activation-flow), [certificate reuse](#certificate-reuse-is-the-brownfield-precondition) | Fixed |
| 9 | Label the Vault edges. The component map and inter-service diagrams both draw `RPS --> Vault` and `Console --> Vault` unlabelled, so the `devices/{guid}` write-then-read handoff that [decision 3](#3-one-database-shared-vault) turns on is invisible | [component map](#component-map), [inter-service communication](#inter-service-communication) | Fixed |
| 10 | Draw the device registration POST repeating in the activation flow. It appears once, which hides the duplicate registration that the upsert requirement in [decision 4](#4-device-api-compatibility) exists to handle | [activation flow](#activation-flow) | Fixed |
| 11 | Draw the v2 layout alongside the proposal in the database layouts diagram, or retitle it. The heading is plural and the lead-in compares two deployment modes, but only the proposal is drawn, and with the deployment profiles there are now three | [database layouts](#database-layouts) | Fixed |
| 12 | Mark what the component map leaves implicit: that Console's CIRA listener is a single instance with no routing tier, and that `8181` is internal-only. Both are load-bearing and neither is visible | [component map](#component-map) | Fixed |

Two verification tasks come with them, neither of which is an edit:

- Confirm device GUID uniqueness is global rather than per-tenant, before migration merges tenants into one database.
- Add standalone-profile regression coverage to CI, so adopting the shared Vault and single database does not regress the on-premises deployment.

### Proposed diagrams

Replacements for the four diagrams rows 7 to 12 refer to. Each carries the same information as the original plus the missing parts.

**Red marks what is new or changed** relative to the diagram it replaces. Everything in the original styling is unchanged. The red is a review aid; drop it once the diagrams are adopted.

**Microservice roles** - fixes row 7, where option 2's read is drawn into Console instead of the database, and labels the Vault edges from row 9.

```mermaid
graph LR
   RPS["RPS<br/>activation · deactivation · maintenance<br/>profile application · device registration"]
   Console["Console<br/>devices · AMT operations · CIRA/APF listener<br/>profiles and all configuration · login"]
   CDB[("Console database")]
   Vault[("Vault")]
   RPS -->|"POST /api/v1/devices, upsert"| Console
   RPS -. "option 1, configuration over Console's API" .-> Console
   RPS -. "option 2, configuration direct from the database" .-> CDB
   Console --> CDB
   RPS -->|"write devices/{guid}, read profile secrets"| Vault
   Console -->|"read MPSCerts and devices/{guid}, write profile secrets"| Vault

   style RPS fill:#1976D2,color:#fff
   style Console fill:#1565C0,color:#fff
   %% new nodes
   style CDB fill:#C62828,color:#fff
   style Vault fill:#C62828,color:#fff
   %% new edges: option 2 to the database, and the Vault reads and writes
   linkStyle 2,3,4,5 stroke:#C62828,stroke-width:2px
```

**Component map** - adds the single-instance CIRA listener and the internal-only boundary from row 12, and the labelled Vault edges from row 9.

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
      subgraph Core["Core Services - internal network only, never published to the host"]
         Console["Console, single instance<br/>:8181 REST API + WS Relay<br/>:4433 CIRA (TLS+APF)<br/>connections held in process"]
         RPS["RPS<br/>:8080 WebSocket (activation)<br/>config API off (RPS_MODE=console)"]
      end
      subgraph Backing["Backing Services (3rd Party)"]
         DB["Console database :5432"]
         Vault["Vault :8200<br/>MPSCerts · devices/guid · profile secrets"]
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
   RPS -->|"POST /api/v1/devices, upsert"| Console
   RPS -. "option 1, configuration API" .-> Console
   RPS -. "option 2, direct DB and schema compatibility required" .-> DB
   Console --> DB
   Console -->|"read MPSCerts for the CIRA listener"| Vault
   Console -->|"read devices/{guid}, write profile secrets"| Vault
   RPS -->|"write devices/{guid}, read profile secrets"| Vault

   style Console fill:#1565C0,color:#fff,stroke:#C62828,stroke-width:3px
   style RPS fill:#1976D2,color:#fff
   style WebUI fill:#2196F3,color:#fff
   style RPC fill:#42A5F5,color:#fff
   style Kong fill:#616161,color:#fff
   style DB fill:#616161,color:#fff
   style Vault fill:#616161,color:#fff,stroke:#C62828,stroke-width:3px
   style Client fill:#616161,color:#fff
   style AMT fill:#616161,color:#fff
   style Device fill:#EEEEEE,color:#000
   style Cloud fill:#ffffff,color:#000,stroke:#1565C0
   style Core fill:#E3F2FD,color:#000,stroke:#C62828,stroke-width:3px
   style Backing fill:#FAFAFA,color:#000
   style External fill:#FAFAFA,color:#000
   %% new edges: the three labelled Vault paths
   linkStyle 12,13,14 stroke:#C62828,stroke-width:2px
```

Red outlines mark the three changed labels: the Core subgraph gains the internal-only boundary, Console gains the single-instance note, and Vault names what it holds.

**Activation flow** - adds the certificate path from row 8 and the repeated registration from row 10.

```mermaid
sequenceDiagram
   autonumber
   participant Admin
   participant Kong
   participant Console
   participant DB as Console database
   participant RPS
   participant Vault
   participant RPC as RPC-Go
   participant AMT

   rect rgb(255, 235, 238)
      Note over Console,Vault: New. Startup. Console refuses to start if MPSCerts is missing.
      Console->>Vault: Read MPSCerts, root and server certificate
      Vault-->>Console: Certificate material, read in place
      Console->>Console: Start the CIRA listener on 4433
   end

   Admin->>Kong: Create profile and related configuration
   Kong->>Console: Authenticated Console API request
   Console->>DB: Store profile/configuration
   Console->>Vault: Store profile secrets at the paths RPS reads

   RPC->>Kong: WSS /activate
   Kong->>RPS: Activation request
   RPS->>Console: Read profile/configuration (option 1 API, option 2 database)
   RPS->>Vault: Read profile secrets

   loop WSMAN round-trips
      RPS->>RPC: WSMAN request
      RPC->>AMT: Forward via LMS/MEI
      AMT-->>RPC: WSMAN response
      RPC-->>RPS: Relay response
   end

   rect rgb(255, 235, 238)
      Note over RPS,AMT: New. CIRA configuration installs the MPS root into AMT's trusted store.
   end

   RPS->>Vault: Write device credentials at devices/{guid}

   rect rgb(255, 235, 238)
      Note over RPS,DB: New. Drawn once before, which hid the upsert requirement.
      loop Registration, CIRA registration and provisioning status
         RPS->>Console: POST /api/v1/devices
         Console->>DB: Insert, or merge when the GUID already exists
      end
   end

   rect rgb(255, 235, 238)
      Note over Console,AMT: New. The certificate path brownfield reconnection depends on.
      AMT->>Kong: TLS ClientHello on 4433
      Kong->>Console: TCP passthrough to the CIRA listener
      Console-->>AMT: Server certificate from MPSCerts
      AMT->>AMT: Validate against the MPS root installed at activation
      AMT->>Console: APF USERAUTH_REQUEST
   end

   Console->>DB: Read device record for MPSUsername
   Console->>Vault: Read MPS_PASSWORD at devices/{guid}
   Console-->>AMT: APF USERAUTH_SUCCESS
```

Red-tinted blocks are new. The unshaded steps are carried over from the existing activation flow.

**Database layouts** - fixes row 11 by drawing all three, including the v2 layout the brownfield migration reads from.

```mermaid
flowchart TB
   subgraph SA["Standalone Console"]
      ConsoleSA[Console] --> SADB[("Console database<br/>devices, configuration,<br/>secrets encrypted in columns")]
   end
   subgraph V2["Cloud v2, MPS + RPS, the brownfield source"]
      MPS2[MPS] --> MPSDB[("mpsdb<br/>devices")]
      RPS2[RPS] --> RPSDB[("rpsdb<br/>configuration")]
      MPS2 --- V2Vault[("Vault<br/>MPSCerts, devices/guid,<br/>profile secrets")]
      RPS2 --- V2Vault
   end
   subgraph CP["Console + RPS cloud, greenfield and brownfield"]
      ConsoleC[Console] --> CDB[("Console database<br/>devices and configuration")]
      RPSC[RPS] -. "option 1, configuration API" .-> ConsoleC
      RPSC -. "option 2, direct DB" .-> CDB
      ConsoleC --- CVault[("Vault<br/>MPSCerts, devices/guid,<br/>profile secrets")]
      RPSC --- CVault
   end
   V2 -. "migrate records, secrets stay in Vault" .-> CP

   %% new: the standalone and v2 layouts, and the migration edge
   style SA fill:#FFEBEE,color:#000,stroke:#C62828,stroke-width:3px
   style V2 fill:#FFEBEE,color:#000,stroke:#C62828,stroke-width:3px
   linkStyle 10 stroke:#C62828,stroke-width:2px
```

The existing diagram drew only the Console + RPS layout. The two red subgraphs and the migration edge are new.

The recommendation of option 1 over option 2 in [decision 1](#1-console-owns-profiles-rps-orchestrates-provisioning) is unaffected by the above, and observation 2 in the problem table remains the strongest argument for it: a missing relation in RPS's unversioned schema surfaced to the device as profile-not-found.
