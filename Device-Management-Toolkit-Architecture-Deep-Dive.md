# Device Management Toolkit (DMT) — Architecture Deep Dive

> A comprehensive technical guide covering microservice deployment, device lifecycle, CIRA connectivity, command execution flows, and the WSMAN protocol. Prepared for customer technical review.

---

## Table of Contents

1. [System Overview & Deployment Architecture](#1-system-overview--deployment-architecture)
2. [Microservice Roles & Responsibilities](#2-microservice-roles--responsibilities)
3. [How RPC Operates Internally on the Device](#3-how-rpc-operates-internally-on-the-device)
4. [Device Lifecycle: Activation to Remote Manageability](#4-device-lifecycle-activation-to-remote-manageability)
5. [CIRA Connection: Establishment & Maintenance](#5-cira-connection-establishment--maintenance)
6. [Command Execution: API Request to Device Action](#6-command-execution-api-request-to-device-action)
7. [WSMAN Protocol Primer](#7-wsman-protocol-primer)
8. [APF Protocol Overview](#8-apf-protocol-overview)
9. [Architecture Diagrams & Sequence Flows](#9-architecture-diagrams--sequence-flows)
10. [Sample Web UI: Production Readiness Assessment](#10-sample-web-ui-production-readiness-assessment)
11. [Security Architecture](#11-security-architecture)
12. [Appendix: Port & Protocol Reference](#12-appendix-port--protocol-reference)

---

## 1. System Overview & Deployment Architecture

### 1.1 Component Map

DMT is composed of the following microservices, all deployed as Docker containers orchestrated via `docker-compose.yml`:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        External Network (HTTPS :443)                        │
│                                                                             │
│    ┌─────────────────────────────────────────────────────────────────┐      │
│    │                    Kong API Gateway (:443)                       │      │
│    │   JWT validation · Route prefixing · CORS · TLS termination     │      │
│    └───────┬───────────────┬──────────────┬──────────────┬───────────┘      │
│            │               │              │              │                   │
│     /mps/*          /mps/login/*    /rps/*         /mps/ws/relay/*           │
│            │               │              │              │                   │
│    ┌───────▼───────┐ ┌─────▼─────┐ ┌──────▼──────┐ ┌────▼────────┐         │
│    │  MPS Router   │ │    MPS    │ │     RPS     │ │  MPS (WS)   │         │
│    │  (Go :8003)   │ │ (:3000)   │ │ (REST:8081) │ │ Relay :3000 │         │
│    │ Device affinity│ │ Auth only │ │ (WS:8080)   │ │ KVM/SOL/IDER│        │
│    └───────┬───────┘ └───────────┘ └──────┬──────┘ └─────────────┘         │
│            │                               │                                │
│    ┌───────▼──────────────────────────────────────────────────────┐         │
│    │              MPS — Management Presence Server                │         │
│    │              (Node.js, two servers in one process)           │         │
│    │                                                              │         │
│    │  ┌──────────────────────┐  ┌──────────────────────────────┐ │         │
│    │  │ MPS Server (:4433)   │  │ Web Server (:3000)           │ │         │
│    │  │ TLS · APF Protocol   │  │ REST API /api/v1/*           │ │         │
│    │  │ CIRA Device Conns    │  │ WebSocket /relay/*           │ │         │
│    │  └──────────┬───────────┘  └──────────────────────────────┘ │         │
│    └─────────────│───────────────────────────────────────────────┘         │
│                  │                                                          │
│    ┌─────────────▼───────────────────────────────────────────────┐         │
│    │                   Backing Services                          │         │
│    │  ┌────────────┐  ┌──────────┐  ┌────────┐  ┌───────────┐  │         │
│    │  │ PostgreSQL  │  │  Vault   │  │ Consul │  │ Mosquitto │  │         │
│    │  │ :5432       │  │  :8200   │  │ :8500  │  │ MQTT :8883│  │         │
│    │  │ rpsdb+mpsdb │  │ Secrets  │  │Optional│  │ Optional  │  │         │
│    │  └────────────┘  └──────────┘  └────────┘  └───────────┘  │         │
│    └─────────────────────────────────────────────────────────────┘         │
│                                                                             │
│    ┌─────────────────────────────────────────────────────────────┐         │
│    │   Sample Web UI (Angular, served via nginx :80)             │         │
│    │   Reference management console                              │         │
│    └─────────────────────────────────────────────────────────────┘         │
└─────────────────────────────────────────────────────────────────────────────┘
                              ▲
                              │ TLS :4433 (CIRA)
                              │
                 ┌────────────┴────────────┐
                 │    Intel AMT Devices     │
                 │    (with RPC installed)  │
                 └─────────────────────────┘
```

### 1.2 Inter-Service Communication

| From | To | Protocol | Purpose |
|------|----|----------|---------|
| **Kong** | MPS Router | HTTP :8003 | Route API requests to correct MPS instance |
| **Kong** | MPS | HTTP :3000 | Auth endpoint, WebSocket relay |
| **Kong** | RPS | HTTP :8081 | Config/profile management API |
| **MPS Router** | MPS | HTTP :3000 | Forward device-specific requests |
| **RPS** | MPS | HTTP :3000 | Register device after activation (`POST /api/v1/devices`) |
| **RPS** | Vault | HTTP :8200 | Read/write provisioning certs, device passwords |
| **RPS** | PostgreSQL | TCP :5432 | Profiles, CIRA configs, domains |
| **MPS** | Vault | HTTP :8200 | Device MPS passwords, AMT credentials |
| **MPS** | PostgreSQL | TCP :5432 | Device inventory, connection state |
| **MPS** | Mosquitto | TCP :8883 | Lifecycle events (optional) |
| **AMT Devices** | MPS | TLS :4433 | Persistent CIRA connections |
| **RPC (on device)** | RPS | WebSocket :8080 | Activation/deactivation/maintenance |
| **Web UI** | Kong | HTTPS :443 | All API calls and WebSocket relay |

### 1.3 Database Layout

Two separate PostgreSQL databases share the same server:

| Database | Owner | Key Tables |
|----------|-------|------------|
| **rpsdb** | RPS | `profiles`, `ciraconfigs`, `domains`, `wirelessconfigs`, `ieee8021xconfigs`, `proxyconfigs` |
| **mpsdb** | MPS, MPS Router | `devices` (GUID, status, mpsInstance, tags, tenantId, lastSeen, deviceInfo) |

---

## 2. Microservice Roles & Responsibilities

### 2.1 RPS — Remote Provisioning Server

**Purpose:** Activates (provisions) AMT devices and applies configuration profiles.

| Capability | Details |
|------------|---------|
| **Activation** | CCM (Client Control Mode) and ACM (Admin Control Mode) |
| **Configuration** | CIRA, TLS, WiFi, 802.1x, proxy, KVM/SOL/IDER features |
| **Deactivation** | Unprovision devices remotely |
| **Maintenance** | Sync clock, hostname, IP, password rotation, device info |
| **Profile Management** | CRUD for AMT profiles, CIRA configs, domains, wireless profiles |

**Runtime behavior:** RPS runs an Express REST API (port 8081) for profile management and a WebSocket server (port 8080) for RPC client connections. The activation logic is driven by **XState v5 state machines** that orchestrate dozens of WSMAN calls against the device.

**Key interaction with MPS:**
- Fetches MPS root CA certificate from Vault (path `MPSCerts`) for CIRA configuration
- Registers activated devices with MPS via `POST /api/v1/devices`
- Checks tenant access on already-activated devices via `GET /api/v1/devices/{uuid}`

### 2.2 MPS — Management Presence Server

**Purpose:** Maintains persistent connections to AMT devices and provides the management API.

| Capability | Details |
|------------|---------|
| **CIRA Connections** | Accepts and manages persistent TLS connections from devices via APF protocol |
| **REST API** | Power control, feature management, certificates, audit/event logs, hardware info |
| **WebSocket Relay** | Bridges browser WebSocket connections to AMT redirection channels (KVM/SOL/IDER) |
| **Device Inventory** | Tracks connection status, last seen timestamps, device metadata in PostgreSQL |
| **Multi-Instance** | Supports horizontal scaling via MPS Router for device affinity |

**Two servers in one process:**

| Server | Port | Clients |
|--------|------|---------|
| MPS Server | 4433 | AMT devices (CIRA over TLS) |
| Web Server | 3000 | API clients, Web UI, MPS Router |

### 2.3 MPS Router

**Purpose:** Routes API requests to the correct MPS instance in multi-instance deployments.

**How it works:** MPS Router is a raw TCP reverse proxy (Go). When a request arrives:
1. Extracts the device GUID from the URL path
2. Queries `SELECT mpsinstance FROM devices WHERE guid = $1` in PostgreSQL
3. Forwards the connection to the MPS instance that holds the device's CIRA connection
4. If no GUID found or device not in DB, routes to default MPS instance

This is **affinity-based routing**, not load balancing — each device's persistent CIRA connection is owned by exactly one MPS instance.

### 2.4 Kong API Gateway

**Purpose:** External HTTPS entry point with JWT authentication and route management.

| Route | Target Service | Purpose |
|-------|---------------|---------|
| `/mps/*` | MPS Router :8003 | Device management API |
| `/mps/login/*` | MPS :3000 | Authentication (JWT token issuance) |
| `/mps/ws/relay/*` | MPS :3000 | KVM/SOL/IDER WebSocket relay |
| `/rps/*` | RPS :8081 | Profile/config management API |
| `/activate`, `/deactivate`, `/maintenance` | RPS :8080 | WebSocket for RPC clients |
| `/vault/*` | Vault :8200 | Secret management |
| `/` | Web UI :80 | Sample management console |

---

## 3. How RPC Operates Internally on the Device

### 3.1 Architecture on the Device

RPC-Go is a command-line tool (or shared library) that runs on the managed device. It communicates with AMT firmware through the **Intel Management Engine Interface (MEI)** via the HECI driver.

```
┌─────────────────────────────────────────────────────────────────┐
│                      Managed Device (OS)                        │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  RPC-Go Process                                          │  │
│  │                                                          │  │
│  │  ┌──────────────┐   ┌───────────────────────────────┐   │  │
│  │  │ CLI Parser   │   │ Command Executor               │   │  │
│  │  │ (cobra-like) │──▶│  activate / deactivate /       │   │  │
│  │  └──────────────┘   │  configure / maintenance /     │   │  │
│  │                     │  amtinfo                       │   │  │
│  │                     └──────┬────────────┬────────────┘   │  │
│  │                            │            │                │  │
│  │                     ┌──────▼──────┐  ┌──▼─────────────┐  │  │
│  │                     │ Local Mode  │  │ Remote Mode    │  │  │
│  │                     │ (WSMAN     │  │ (WebSocket     │  │  │
│  │                     │  direct)   │  │  to RPS)       │  │  │
│  │                     └──────┬──────┘  └──┬─────────────┘  │  │
│  │                            │            │                │  │
│  │                     ┌──────▼────────────▼──────────────┐  │  │
│  │                     │     Local Management (LM)        │  │  │
│  │                     │                                  │  │  │
│  │                     │  ┌─────────────┐ ┌────────────┐ │  │  │
│  │                     │  │ LMS (TCP)   │ │ LME (MEI)  │ │  │  │
│  │                     │  │ :16992/93   │ │ Direct APF │ │  │  │
│  │                     │  │ (preferred) │ │ (fallback) │ │  │  │
│  │                     │  └──────┬──────┘ └─────┬──────┘ │  │  │
│  │                     └─────────┼──────────────┼────────┘  │  │
│  └───────────────────────────────┼──────────────┼───────────┘  │
│                                  │              │               │
│  ┌───────────────────────────────▼──────────────▼────────────┐ │
│  │                    HECI Driver (kernel)                     │ │
│  │          Device GUID: {E2D1FF34-3458-49A9-88DA-...}       │ │
│  └──────────────────────────────┬────────────────────────────┘ │
│                                 │                               │
│  ┌──────────────────────────────▼────────────────────────────┐ │
│  │                Intel Management Engine (ME)                │ │
│  │                                                            │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────────────────────┐  │ │
│  │  │  PTHI    │ │   LME    │ │      AMT Firmware        │  │ │
│  │  │ Commands │ │  (APF)   │ │  WSMAN :16992/:16993     │  │ │
│  │  │ (binary) │ │          │ │  KVM   :16994            │  │ │
│  │  └──────────┘ └──────────┘ │  SOL   :16995            │  │ │
│  │                            │  IDER  :16996            │  │ │
│  │                            └──────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Hardware Interface Stack

RPC communicates with AMT firmware through three layers:

| Layer | Interface | Protocol | Purpose |
|-------|-----------|----------|---------|
| **HECI** | `pkg/heci/` | IOCTLs to MEI device | Raw byte transport to Management Engine |
| **PTHI** | `pkg/pthi/` | Binary commands over HECI | AMT host commands (UUID, version, control mode, cert hashes, unprovision) |
| **WSMAN** | `go-wsman-messages` | HTTP/SOAP over LMS or LME | Full AMT configuration (activation, CIRA, TLS, WiFi, etc.) |

Three MEI client GUIDs are used:

| Client | GUID | Purpose |
|--------|------|---------|
| **PTHI** | `{12F80028-...}` | Primary provisioning commands |
| **LME** | `{6733A4DB-...}` | Local Manageability Engine (APF protocol for WSMAN) |
| **Watchdog** | `{05B79A6F-...}` | AMT operational state, TLS enforcement check |

### 3.3 Remote Mode (RPC as Proxy)

In remote activation mode (`rpc activate -u wss://server/activate -profile myProfile`), RPC acts purely as a **bidirectional proxy** between RPS and AMT:

1. Gathers device info from MEI (version, UUID, control mode, cert hashes, DNS suffix, LSA credentials)
2. Opens WebSocket to RPS, sends initial activation message with device payload
3. **Event loop:** Receives WSMAN commands from RPS → forwards to local AMT via LMS/LME → sends AMT response back to RPS
4. RPS drives the entire provisioning logic; RPC just passes bytes

### 3.4 Local Mode (RPC as Orchestrator)

In local mode (`rpc activate -local -acm -config config.yaml`), RPC directly orchestrates the activation:
- Parses provisioning certificates, validates against AMT trusted root hashes
- Executes WSMAN calls locally through LMS TCP or LME MEI fallback
- Handles ACM/CCM activation, TLS configuration, CIRA setup

---

## 4. Device Lifecycle: Activation to Remote Manageability

### 4.1 Complete Lifecycle Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  UNPROVISIONED│────▶│  ACTIVATING  │────▶│  PROVISIONED │────▶│   MANAGED    │
│  (Factory)    │     │  (RPC↔RPS)   │     │  (CIRA cfg'd)│     │  (Connected) │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                                       │
                                                                       ▼
                                                               ┌──────────────┐
                                                               │  OPERATIONAL │
                                                               │  Power, KVM  │
                                                               │  SOL, etc.   │
                                                               └──────────────┘
```

### 4.2 Step-by-Step: What Happens Behind Each Phase

#### Phase 1: Pre-Activation Setup

Before any device can be activated, an administrator must configure:

1. **AMT Profile** (in RPS via API or Web UI) — Defines activation mode (ACM/CCM), random password generation, TLS mode, features (KVM/SOL/IDER), CIRA config name, WiFi profiles
2. **CIRA Configuration** (in RPS) — MPS server address, port (4433), authentication method, MPS root certificate
3. **Domain** (for ACM only, in RPS) — DNS suffix that matches the device's network, plus the provisioning certificate (PFX) that chains to a root hash trusted by AMT

#### Phase 2: Activation (RPC ↔ RPS)

This is the most complex phase. The XState state machine in RPS orchestrates the following:

**Step 2a — Connection & Device Discovery**
```
RPC                                    RPS
 │                                      │
 │──── WebSocket Connect ──────────────▶│
 │                                      │
 │──── {method: "activation",           │
 │      payload: {                      │
 │        version, build, sku,          │
 │        uuid, currentMode,            │
 │        username, password (LSA),     │
 │        certificateHashes[],          │
 │        dnsSuffix, hostname,          │
 │        tlsEnforced                   │
 │      }} ────────────────────────────▶│
 │                                      │
 │                                      │── Look up profile by name
 │                                      │── Check activation mode (ACM/CCM)
 │                                      │── For ACM: match domain suffix
 │                                      │   to provisioning cert
```

**Step 2b — AMT General Settings Query**
```
RPS                    RPC                    AMT Firmware
 │                      │                      │
 │── WSMAN XML ────────▶│                      │
 │   AMT_GeneralSettings│── Forward to LMS ───▶│
 │   .Get()             │                      │── Process WSMAN
 │                      │◀── HTTP Response ────│
 │◀── {method:"response"│                      │
 │     payload: base64} │                      │
 │                      │                      │
 │── Extract DigestRealm, hostname             │
```

**Step 2c — ACM Activation (Admin Control Mode)**
```
RPS                                 AMT (via RPC)
 │                                      │
 │── IPS_HostBasedSetupService.Get() ──▶│  Get ConfigurationNonce
 │◀── {nonce, allowedControlModes} ─────│
 │                                      │
 │── AddNextCertInChain(cert[0]) ──────▶│  ─┐
 │◀── {returnValue: 0} ────────────────│   │ Push provisioning
 │── AddNextCertInChain(cert[1]) ──────▶│   │ cert chain one
 │◀── {returnValue: 0} ────────────────│   │ cert at a time
 │── AddNextCertInChain(cert[n]) ──────▶│  ─┘
 │◀── {returnValue: 0} ────────────────│
 │                                      │
 │── AdminSetup(                       │
 │     passwordHash,                   │
 │     nonce,                          │
 │     signature) ─────────────────────▶│  Activate in ACM
 │◀── {returnValue: 0} ────────────────│
 │                                      │
 │── SetMEBXPassword(hash) ────────────▶│  Set MEBx password
 │◀── {returnValue: 0} ────────────────│
```

**Step 2d — CCM Activation (Client Control Mode)**
```
RPS                                 AMT (via RPC)
 │                                      │
 │── IPS_HostBasedSetupService         │
 │   .Setup(MD5(admin:realm:pass)) ────▶│  Activate in CCM
 │◀── {returnValue: 0} ────────────────│
 │                                      │
 │── AMT_SetupAndConfiguration         │
 │   Service.CommitChanges() ──────────▶│  Commit activation
 │◀── {returnValue: 0} ────────────────│
```

**ACM vs CCM Summary:**

| Aspect | CCM (Client Control Mode) | ACM (Admin Control Mode) |
|--------|--------------------------|--------------------------|
| **Provisioning Cert** | Not required | Required (must match AMT trusted root hash) |
| **User Consent** | Required for KVM/SOL | Can be disabled |
| **MEBx Password** | Not set | Set during activation |
| **Features** | Limited | Full control |
| **Certificate Chain** | Not injected | Injected via AddNextCertInChain |
| **Signature** | Not used | SHA-256 signed with provisioning cert private key |

#### Phase 3: Post-Activation Configuration

After successful activation, RPS applies the profile configuration:

```
RPS                                 AMT (via RPC)
 │                                      │
 │── Save AMT credentials to Vault ────▶│ (Vault)
 │── Register device with MPS ─────────▶│ (MPS POST /api/v1/devices)
 │                                      │
 │  ┌── Network Configuration ──────────┤
 │  │   AMT_EthernetPortSettings.Put()  │  Wired/WiFi settings
 │  │   WiFiPortConfigurationService    │  WiFi profiles
 │  └───────────────────────────────────┤
 │                                      │
 │  ┌── Feature Configuration ──────────┤
 │  │   AMT_RedirectionService          │  Enable KVM/SOL/IDER
 │  │   IPS_OptInService                │  User consent policy
 │  └───────────────────────────────────┤
 │                                      │
 │  ┌── CIRA Configuration ────────────▶│  (see Section 5)
 │  │   AddTrustedRootCertificate()     │  MPS CA cert
 │  │   AddMPS()                        │  Register MPS server
 │  │   AddRemoteAccessPolicyRule()     │  Periodic + user-initiated
 │  │   EnvironmentDetection.Put()      │  Detection domain
 │  │   UserInitiatedConnection         │  Enable all connections
 │  └───────────────────────────────────┤
 │                                      │
 │── Success message to RPC ───────────▶│
 │                                      │
 │◀── WebSocket close ─────────────────│
```

#### Phase 4: First CIRA Connection

After RPC completes and CIRA is configured, AMT firmware **autonomously** initiates an outbound TLS connection to MPS (see Section 5).

---

## 5. CIRA Connection: Establishment & Maintenance

### 5.1 What is CIRA?

**CIRA (Client-Initiated Remote Access)** is an Intel AMT feature where the device's AMT firmware establishes an **outbound TLS connection** to a Management Presence Server. This eliminates the need for inbound firewall rules — the device "calls home" to the cloud.

### 5.2 CIRA Configuration (Done During Activation)

The CIRA state machine in RPS configures AMT firmware with these WSMAN calls (in order):

| Step | WSMAN Call | Purpose |
|------|-----------|---------|
| 1 | `AMT_PublicKeyManagementService.AddTrustedRootCertificate(mpsRootCert)` | Install MPS server's root CA so AMT trusts the TLS connection |
| 2 | Save MPS password to Vault | `devices/{uuid}/MPS_PASSWORD` |
| 3 | `POST /api/v1/devices` to MPS | Register device in MPS database |
| 4 | `AMT_RemoteAccessService.AddMPS(server, port, username, password)` | Register MPS server address/credentials in AMT firmware |
| 5 | `AMT_RemoteAccessService.AddRemoteAccessPolicyRule(trigger=2)` | **Periodic** connection policy (connect on schedule) |
| 6 | `AMT_RemoteAccessService.AddRemoteAccessPolicyRule(trigger=0)` | **User-initiated** connection policy |
| 7 | `AMT_RemoteAccessPolicyAppliesToMPS.Put()` | Bind policies to MPS (type=Both) |
| 8 | `AMT_EnvironmentDetectionSettingData.Put()` | Set detection domain (prevents CIRA on corporate LAN) |
| 9 | `AMT_UserInitiatedConnectionService.RequestStateChange(32771)` | Enable all CIRA connection types |

### 5.3 CIRA Connection Establishment

After configuration, AMT firmware handles the connection autonomously:

```
AMT Firmware                              MPS Server (:4433)
     │                                          │
     │──── TLS ClientHello ────────────────────▶│
     │◀─── TLS ServerHello + Certificate ───────│  (MPS TLS cert)
     │──── TLS Finished ──────────────────────▶│
     │◀─── TLS Finished ───────────────────────│
     │                                          │
     │     ═══ TLS Tunnel Established ═══       │
     │                                          │
     │──── APF: PROTOCOL_VERSION ──────────────▶│  Version negotiation
     │◀─── APF: PROTOCOL_VERSION ───────────────│  (includes SystemId = device UUID)
     │                                          │
     │──── APF: SERVICE_REQUEST("auth") ───────▶│
     │◀─── APF: SERVICE_ACCEPT("auth") ────────│
     │                                          │
     │──── APF: USERAUTH_REQUEST ──────────────▶│  username + password
     │                                          │── Verify against Vault:
     │                                          │   devices/{uuid}/MPS_PASSWORD
     │                                          │── Verify username matches DB
     │                                          │── Create ConnectedDevice in memory
     │                                          │── Update DB: mpsInstance, status=1
     │                                          │── Publish MQTT: CIRA_Connected
     │◀─── APF: USERAUTH_SUCCESS ───────────────│
     │                                          │
     │     ═══ CIRA Session Active ═══          │
     │                                          │
     │──── APF: GLOBAL_REQUEST ────────────────▶│  Bind ports (16992, 16994, etc.)
     │◀─── APF: REQUEST_SUCCESS ────────────────│
     │                                          │
     │     ═══ Ready for Management ═══         │
```

### 5.4 Connection Maintenance

| Mechanism | Details |
|-----------|---------|
| **Keepalive** | AMT sends `APF: KEEPALIVE_REQUEST` periodically; MPS replies with `KEEPALIVE_REPLY`. MPS updates `lastSeen` timestamp in DB. |
| **Idle Timeout** | MPS sets `socket.setTimeout(CIRA_MAX_IDLE_TIME * 1000)`. If no data received within the timeout, socket is closed. |
| **Reconnection** | If connection drops, AMT firmware automatically reconnects based on the periodic policy. This is handled entirely by the ME firmware — no OS/RPC involvement needed. |
| **Environment Detection** | AMT checks if it's on the corporate network (by DNS suffix). If detected, CIRA connection is not established (device is already locally reachable). |
| **Multi-Instance Tracking** | Each MPS instance writes its name to `device.mpsInstance` in the DB. On disconnect, this is cleared. On process exit, SIGINT/SIGTERM handlers clean up all owned device records. |

### 5.5 Connection State in Memory

```
MPS Process Memory
  └── devices: Record<string, ConnectedDevice>
       └── {guid}: ConnectedDevice
            ├── ciraSocket (TLS socket with APF accumulator)
            ├── httpHandler (WSMAN-over-HTTP with digest auth cache)
            ├── limiter (Bottleneck: max 3 concurrent, 250ms min interval)
            ├── kvmConnect (boolean flag for active KVM session)
            ├── solConnect (boolean flag for active SOL session)
            ├── iderConnect (boolean flag for active IDER session)
            ├── username (AMT admin username)
            ├── password (AMT admin password)
            └── tenantId (multi-tenancy isolation)
```

---

## 6. Command Execution: API Request to Device Action

### 6.1 Example: Power Action (e.g., "Power Off" a device)

This traces the complete path of a `POST /mps/api/v1/amt/power/action/{guid}` with `{action: 8}` (graceful power off):

```
Browser / API Client
       │
       │  POST https://server/mps/api/v1/amt/power/action/{guid}
       │  Authorization: Bearer <JWT>
       │  Body: { "action": 8 }
       │
  ┌────▼────────────────────────────────────────┐
  │  Kong API Gateway (:443)                     │
  │  1. TLS termination                          │
  │  2. JWT validation (verify signature + exp)  │
  │  3. Route: /mps/* → MPS Router :8003         │
  │  4. Strip /mps prefix                        │
  └────┬────────────────────────────────────────┘
       │
       │  POST http://mpsrouter:8003/api/v1/amt/power/action/{guid}
       │
  ┌────▼────────────────────────────────────────┐
  │  MPS Router (Go :8003)                       │
  │  1. Parse GUID from URL path                 │
  │  2. SELECT mpsinstance FROM devices          │
  │     WHERE guid = '{guid}'                    │
  │  3. Route to MPS instance holding CIRA conn  │
  └────┬────────────────────────────────────────┘
       │
       │  POST http://mps-instance:3000/api/v1/amt/power/action/{guid}
       │
  ┌────▼────────────────────────────────────────────────────────────┐
  │  MPS Web Server (Express :3000)                                 │
  │                                                                 │
  │  1. Auth middleware: validate JWT Bearer token                   │
  │  2. Validation middleware: validate {action} in body            │
  │  3. CIRA middleware (cira.ts):                                  │
  │     a. Check devices[guid] exists in memory (device connected?) │
  │     b. If not → return 404 "device not connected"               │
  │     c. Create DeviceAction instance with ConnectedDevice        │
  │     d. Verify tenantId (if multi-tenant)                        │
  │  4. Route handler: amt/power/action                             │
  └────┬────────────────────────────────────────────────────────────┘
       │
  ┌────▼────────────────────────────────────────────────────────────┐
  │  DeviceAction.sendPowerAction(action=8)                         │
  │                                                                 │
  │  Constructs WSMAN XML via @device-management-toolkit/wsman-messages:  │
  │                                                                 │
  │  1. CIM_PowerManagementService.RequestPowerStateChange(          │
  │       PowerState=8,                                              │
  │       ManagedElement=CIM_ComputerSystem                          │
  │     )                                                            │
  │                                                                 │
  │  Resulting SOAP XML:                                             │
  │  <s:Envelope>                                                    │
  │    <s:Header>                                                    │
  │      <a:Action>RequestPowerStateChange</a:Action>                │
  │      <a:To>http://schemas.xmlsoap.org/...</a:To>                 │
  │      <w:ResourceURI>CIM_PowerManagementService</w:ResourceURI>   │
  │    </s:Header>                                                   │
  │    <s:Body>                                                      │
  │      <PowerState>8</PowerState>                                  │
  │      <ManagedElement>                                            │
  │        <ReferenceParameters>CIM_ComputerSystem</...>             │
  │      </ManagedElement>                                           │
  │    </s:Body>                                                     │
  │  </s:Envelope>                                                   │
  └────┬────────────────────────────────────────────────────────────┘
       │
  ┌────▼────────────────────────────────────────────────────────────┐
  │  CIRAHandler.Send(socket, rawXml)                               │
  │                                                                 │
  │  Rate limited by Bottleneck (max 3 concurrent, 250ms interval): │
  │                                                                 │
  │  1. If no CIRA channel open → SetupCiraChannel(socket, 16992)   │
  │     └─ APF: CHANNEL_OPEN → wait for CHANNEL_OPEN_CONFIRMATION   │
  │  2. HttpHandler wraps XML in HTTP POST request:                 │
  │     POST /wsman HTTP/1.1                                        │
  │     Authorization: Digest username=admin, ...                   │
  │     Content-Type: application/soap+xml; charset=UTF-8           │
  │     <SOAP XML body>                                             │
  │  3. Write HTTP bytes into CIRA channel:                         │
  │     APF: CHANNEL_DATA(channelId, httpBytes)                     │
  └────┬────────────────────────────────────────────────────────────┘
       │
       │  APF frames flow through TLS socket to AMT
       │
  ┌────▼────────────────────────────────────────────────────────────┐
  │  AMT Firmware                                                    │
  │                                                                 │
  │  1. Receives CHANNEL_DATA on bound port 16992                   │
  │  2. Parses HTTP request, challenges with Digest auth (401)      │
  │  3. MPS retries with Digest credentials (auto-retry in code)   │
  │  4. Processes WSMAN RequestPowerStateChange                     │
  │  5. Executes hardware power action                              │
  │  6. Returns SOAP response via CHANNEL_DATA                     │
  └────┬────────────────────────────────────────────────────────────┘
       │
       │  Response flows back through: AMT → APF → CIRAHandler → DeviceAction → Express → Kong → Client
       │
  ┌────▼────────────────────────────────────────────────────────────┐
  │  API Response                                                    │
  │  HTTP 200: { "ReturnValue": 0, "ReturnValueStr": "SUCCESS" }   │
  └─────────────────────────────────────────────────────────────────┘
```

### 6.2 KVM/SOL/IDER Redirection Flow

For interactive sessions (remote desktop, serial console, boot media), MPS uses WebSocket relay:

```
Browser                    MPS Web Server                    AMT Device
   │                           │                                │
   │── GET /authorize/         │                                │
   │   redirection/{guid} ───▶│                                │
   │◀── Short-lived JWT ──────│                                │
   │                           │                                │
   │── WebSocket Upgrade ─────▶│                                │
   │   /relay/webrelay.ashx    │                                │
   │   ?host={guid}            │                                │
   │   &port=16994 (KVM)       │                                │
   │   &mode=kvm               │                                │
   │   Sec-WebSocket-Protocol: │                                │
   │     <short-lived-JWT>     │                                │
   │                           │── Verify JWT (host + exp) ──  │
   │                           │── Open CIRA channel to :16994 ▶│
   │                           │                                │
   │◀══════ Bidirectional raw byte relay ═══════════════════════▶│
   │   Browser ←→ WsRedirect ←→ CIRAChannel ←→ AMT KVM port   │
   │                           │                                │
   │   (RFB/VNC protocol       │   (APF CHANNEL_DATA frames    │
   │    in browser via          │    wrapping raw bytes)         │
   │    ui-toolkit component)   │                                │
```

---

## 7. WSMAN Protocol Primer

### 7.1 What is WSMAN?

**WS-Management (WSMAN)** is a SOAP-based protocol used by Intel AMT for device management. It follows the DMTF standard and provides operations like Get, Put, Enumerate, Pull, Create, Delete, and custom method invocations.

### 7.2 Message Structure

Every WSMAN message is a SOAP XML envelope:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<s:Envelope
  xmlns:s="http://www.w3.org/2003/05/soap-envelope"
  xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
  xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">

  <s:Header>
    <!-- What operation to perform -->
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</a:Action>

    <!-- Where to send the request -->
    <a:To>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</a:To>

    <!-- Which AMT class to target -->
    <w:ResourceURI>
      http://intel.com/wbem/wscim/1/amt-schema/1/AMT_GeneralSettings
    </w:ResourceURI>

    <!-- Unique message identifier -->
    <a:MessageID>uuid:unique-id-here</a:MessageID>
  </s:Header>

  <s:Body>
    <!-- Operation-specific content -->
  </s:Body>
</s:Envelope>
```

### 7.3 Transport

WSMAN rides on standard HTTP:

| Context | Transport |
|---------|-----------|
| **RPC → AMT (local)** | HTTP POST to `localhost:16992/wsman` (non-TLS) or `:16993/wsman` (TLS) |
| **MPS → AMT (remote via CIRA)** | HTTP POST tunneled through APF CHANNEL_DATA on port 16992 |
| **Authentication** | HTTP Digest authentication (username: `admin`, password: AMT admin password) |

### 7.4 Supported Class Namespaces

| Namespace | URI Prefix | Examples | Purpose |
|-----------|-----------|----------|---------|
| **AMT** | `http://intel.com/wbem/wscim/1/amt-schema/1/` | AMT_GeneralSettings, AMT_RedirectionService, AMT_RemoteAccessService | Intel AMT-specific management |
| **CIM** | `http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/` | CIM_PowerManagementService, CIM_SoftwareIdentity, CIM_Chassis | Standard hardware/system info |
| **IPS** | `http://intel.com/wbem/wscim/1/ips-schema/1/` | IPS_HostBasedSetupService, IPS_OptInService | Intel Platform Services |

### 7.5 Common Operations via WSMAN

| Operation | SOAP Action | Use Case |
|-----------|------------|----------|
| **Get** | `.../transfer/Get` | Read a single instance (e.g., AMT_GeneralSettings) |
| **Put** | `.../transfer/Put` | Update an instance (e.g., enable KVM) |
| **Enumerate** | `.../enumeration/Enumerate` | Start listing instances |
| **Pull** | `.../enumeration/Pull` | Retrieve enumerated instances |
| **Create** | `.../transfer/Create` | Create new instance (e.g., alarm) |
| **Delete** | `.../transfer/Delete` | Remove instance (e.g., WiFi profile) |
| **Custom Methods** | Class-specific URI | RequestPowerStateChange, AddMPS, AdminSetup, etc. |

### 7.6 DMT WSMAN Libraries

DMT provides two WSMAN message construction libraries:

| Library | Language | Package | Scope |
|---------|----------|---------|-------|
| `wsman-messages` | TypeScript | `@device-management-toolkit/wsman-messages` | Message construction only (used by MPS, RPS) |
| `go-wsman-messages` | Go | `github.com/device-management-toolkit/go-wsman-messages/v2` | Message construction + transport + digest auth (used by RPC-Go) |

Both support 60+ AMT/CIM/IPS classes covering all management operations.

---

## 8. APF Protocol Overview

### 8.1 What is APF?

**APF (AMT Port Forwarding Protocol)** is the multiplexing protocol used inside the CIRA TLS tunnel. It's based on SSH's channel architecture and allows multiple logical channels over a single TCP connection.

Reference: [Intel AMT Port Forwarding Protocol Reference Manual](https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/HTMLDocuments/MPSDocuments/Intel%20AMT%20Port%20Forwarding%20Protocol%20Reference%20Manual.pdf)

### 8.2 APF Message Types

| Code | Name | Direction | Purpose |
|------|------|-----------|---------|
| 192 | `PROTOCOL_VERSION` | Both | Version negotiation, carries SystemId (device UUID) |
| 5 | `SERVICE_REQUEST` | Device→MPS | Request authentication service |
| 6 | `SERVICE_ACCEPT` | MPS→Device | Accept service request |
| 50 | `USERAUTH_REQUEST` | Device→MPS | Username + password authentication |
| 52 | `USERAUTH_SUCCESS` | MPS→Device | Authentication succeeded |
| 51 | `USERAUTH_FAILURE` | MPS→Device | Authentication failed |
| 80 | `GLOBAL_REQUEST` | Device→MPS | Bind port forwarding (tcpip-forward) |
| 81 | `REQUEST_SUCCESS` | MPS→Device | Global request accepted |
| 90 | `CHANNEL_OPEN` | MPS→Device | Open channel to specific AMT port |
| 91 | `CHANNEL_OPEN_CONFIRMATION` | Device→MPS | Channel opened successfully |
| 94 | `CHANNEL_DATA` | Both | Data transfer on channel |
| 93 | `CHANNEL_WINDOW_ADJUST` | Both | Flow control (sliding window) |
| 97 | `CHANNEL_CLOSE` | Both | Close channel |
| 208 | `KEEPALIVE_REQUEST` | Device→MPS | Connection keepalive |
| 209 | `KEEPALIVE_REPLY` | MPS→Device | Keepalive acknowledgment |
| 1 | `DISCONNECT` | Both | Connection teardown |

### 8.3 Channel Multiplexing

Multiple AMT services are accessed through different channels on the same CIRA connection:

```
CIRA TLS Connection
  │
  ├── Channel 0 → Port 16992 (WSMAN management commands)
  │     └── HTTP POST /wsman with Digest auth
  │
  ├── Channel 1 → Port 16994 (KVM remote desktop)
  │     └── Raw RFB/VNC protocol bytes
  │
  ├── Channel 2 → Port 16995 (SOL serial console)
  │     └── Raw serial data bytes
  │
  └── Channel 3 → Port 16996 (IDER boot media)
        └── Raw IDE redirection bytes
```

### 8.4 Flow Control

APF uses a sliding window mechanism:
- Each channel has a `cira_window_size` (default 81920 bytes, configurable 65536–1048576)
- Sender tracks available window; receiver sends `CHANNEL_WINDOW_ADJUST` to grant more space
- Prevents fast senders from overwhelming slow receivers

---

## 9. Architecture Diagrams & Sequence Flows

### 9.1 End-to-End Deployment Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     CLOUD / DATA CENTER                         │
│                                                                 │
│  ┌────────┐  ┌─────────┐  ┌──────┐  ┌───────┐  ┌───────────┐ │
│  │  Kong   │  │   Web   │  │ RPS  │  │  MPS  │  │MPS Router │ │
│  │  :443   │  │   UI    │  │:8081 │  │:3000  │  │  :8003    │ │
│  │(gateway)│  │ :80     │  │:8080 │  │:4433  │  │           │ │
│  └────┬───┘  └────┬────┘  └──┬───┘  └──┬────┘  └─────┬─────┘ │
│       │           │          │         │              │        │
│  ─────┴───────────┴──────────┴─────────┴──────────────┴─────  │
│                    Docker Network (bridge)                      │
│  ──────────────────────────────────────────────────────────── │
│       │           │          │                                  │
│  ┌────┴───┐  ┌────┴────┐  ┌─┴──────────┐                     │
│  │  Vault │  │PostgreSQL│  │ Mosquitto  │                     │
│  │ :8200  │  │  :5432   │  │ MQTT:8883  │                     │
│  │Secrets │  │rpsdb+    │  │ (optional) │                     │
│  │        │  │mpsdb     │  │            │                     │
│  └────────┘  └──────────┘  └────────────┘                     │
└─────────────────────────────────────────────────────────────────┘
          ▲                        ▲
          │ HTTPS :443             │ TLS :4433
          │ (API + WebSocket)      │ (CIRA)
          │                        │
┌─────────┴────────────────────────┴──────────────────────────────┐
│                    MANAGED DEVICE (Intel vPro)                   │
│                                                                 │
│   ┌─────────────┐    ┌──────────────────────────────────────┐  │
│   │  RPC-Go     │    │     Intel Management Engine (ME)      │  │
│   │  (one-shot  │    │                                       │  │
│   │   or library│    │  ┌─────────────────────────────────┐ │  │
│   │   mode)     │    │  │      AMT Firmware                │ │  │
│   │             │───▶│  │  WSMAN :16992 / :16993          │ │  │
│   │             │    │  │  KVM   :16994                   │ │  │
│   │             │    │  │  SOL   :16995                   │ │  │
│   │             │    │  │  IDER  :16996                   │ │  │
│   │             │    │  │                                  │ │  │
│   │             │    │  │  CIRA client ──────────────────▶│ │  │
│   └─────────────┘    │  └─────────────────────────────────┘ │  │
│                      └──────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 9.2 Complete Activation Sequence

```
     RPC (Device)          RPS (Cloud)           MPS (Cloud)        Vault        PostgreSQL
          │                     │                     │               │              │
          │── WS Connect ──────▶│                     │               │              │
          │                     │                     │               │              │
          │── Activation msg ──▶│                     │               │              │
          │   (UUID, version,   │                     │               │              │
          │    cert hashes,     │── Lookup profile ──────────────────────────────────▶│
          │    LSA creds)       │◀── Profile data ───────────────────────────────────│
          │                     │                     │               │              │
          │                     │── Lookup domain ──────────────────────────────────▶│ (ACM)
          │                     │◀── Domain + cert ─────────────────────────────────│
          │                     │                     │               │              │
          │◀── WSMAN: Get ──────│                     │               │              │
          │    GeneralSettings  │                     │               │              │
          │── WSMAN resp ──────▶│                     │               │              │
          │                     │                     │               │              │
     [CCM: Setup() | ACM: AddNextCertInChain() + AdminSetup()]                       │
          │◀── WSMAN calls ────▶│                     │               │              │
          │    (multiple        │                     │               │              │
          │     round-trips)    │                     │               │              │
          │                     │                     │               │              │
          │                     │── Save credentials ───────────────▶│              │
          │                     │   devices/{uuid}    │               │              │
          │                     │                     │               │              │
          │                     │── POST /devices ───▶│               │              │
          │                     │   (register device) │── Insert ────────────────────▶│
          │                     │◀── 201 Created ─────│               │              │
          │                     │                     │               │              │
     [CIRA Configuration: AddTrustedRootCert, AddMPS, PolicyRules, EnvDetection]     │
          │◀── WSMAN calls ────▶│                     │               │              │
          │                     │                     │               │              │
          │◀── Success ─────────│                     │               │              │
          │── WS Close ────────▶│                     │               │              │
          │                     │                     │               │              │
     [AMT firmware autonomously initiates CIRA]       │               │              │
          │                     │                     │               │              │
      AMT─│── TLS + APF ──────────────────────────────▶│               │              │
          │                     │                     │── Verify pwd ▶│              │
          │                     │                     │◀── pwd ───────│              │
          │                     │                     │── Update ────────────────────▶│
          │                     │                     │   status=1    │              │
          │                     │                     │               │              │
          │     ═══ Device is now remotely manageable ═══             │              │
```

### 9.3 Power Action Sequence

```
  API Client          Kong          MPS Router         MPS              AMT Device
      │                 │               │                │                   │
      │── POST ────────▶│               │                │                   │
      │   /mps/api/v1/  │               │                │                   │
      │   amt/power/    │               │                │                   │
      │   action/{guid} │               │                │                   │
      │   {action: 8}   │               │                │                   │
      │                 │── JWT valid ──▶│                │                   │
      │                 │  strip /mps   │                │                   │
      │                 │               │── DB lookup ──▶│                   │
      │                 │               │   mpsInstance   │                   │
      │                 │               │── Route ──────▶│                   │
      │                 │               │                │                   │
      │                 │               │                │── CIRA check ──  │
      │                 │               │                │   (in-memory)     │
      │                 │               │                │                   │
      │                 │               │                │── Build WSMAN ── │
      │                 │               │                │   XML            │
      │                 │               │                │                   │
      │                 │               │                │── APF:           │
      │                 │               │                │   CHANNEL_OPEN   │
      │                 │               │                │   (port 16992)  ▶│
      │                 │               │                │◀─ CHANNEL_OPEN   │
      │                 │               │                │   _CONFIRMATION  │
      │                 │               │                │                   │
      │                 │               │                │── CHANNEL_DATA  ▶│
      │                 │               │                │   (HTTP+WSMAN)   │
      │                 │               │                │◀─ 401 Digest ────│
      │                 │               │                │── CHANNEL_DATA  ▶│
      │                 │               │                │   (with auth)    │
      │                 │               │                │◀─ 200 OK ────────│
      │                 │               │                │                   │
      │◀── 200 {ReturnValue: 0} ────────────────────────│                   │
      │                 │               │                │                   │
```

### 9.4 KVM Session Sequence

```
  Browser           Kong          MPS Web Server         AMT Device
     │                │                │                     │
     │── GET /mps/    │                │                     │
     │   authorize/   │                │                     │
     │   redirection/ │                │                     │
     │   {guid} ─────▶│───────────────▶│                     │
     │◀── {token} ────│◀───────────────│                     │
     │                │                │                     │
     │── WS Upgrade ─▶│               │                     │
     │   /mps/ws/     │               │                     │
     │   relay/       │───────────────▶│                     │
     │   webrelay.ashx│               │── Verify token ──  │
     │   ?host={guid} │               │── Open CIRA ch    │
     │   &port=16994  │               │   to port 16994 ──▶│
     │   &mode=kvm    │               │◀─ CHANNEL_OPEN     │
     │                │               │   _CONFIRMATION ───│
     │                │               │                     │
     │◀═══════════════ Bidirectional byte stream ══════════▶│
     │   (RFB/VNC     │               │   (APF             │
     │    protocol)   │               │    CHANNEL_DATA)    │
     │                │               │                     │
     │   ui-toolkit   │               │   WsRedirect        │
     │   KVM viewer   │               │   bridges WS↔CIRA  │
```

---

## 10. Sample Web UI: Production Readiness Assessment

### 10.1 What is the Sample Web UI?

The Sample Web UI is an **Angular-based reference implementation** (Angular 21, Material UI) that demonstrates the full capabilities of the DMT APIs. It provides:

- Device dashboard with connection statistics
- Device list with filtering, pagination, and bulk operations
- KVM (remote desktop), SOL (serial console), IDER (boot media) via `ui-toolkit-angular` components
- Power management with boot options
- Audit and event log viewing
- Hardware information display
- Certificate management
- Profile, domain, CIRA config, WiFi, 802.1x, and proxy management
- Multi-language support (i18n via ngx-translate)

### 10.2 Intended Usage Model

The Sample Web UI and the `ui-toolkit` components serve **different purposes**:

| Component | Purpose | Production Intent |
|-----------|---------|-------------------|
| **Sample Web UI** | Reference implementation, demo, developer quickstart | **Not intended for direct production use** |
| **ui-toolkit-angular** / **ui-toolkit-react** | Reusable KVM/SOL/IDER components | **Designed for embedding in production applications** |
| **MPS/RPS REST APIs** | Core management services | **Production-ready backend** |

### 10.3 What Would Be Needed for Production

If considering production deployment based on the sample UI, the following areas would need attention:

| Area | Current State | Production Requirement |
|------|--------------|----------------------|
| **Authentication** | Basic username/password to MPS, optional OAuth2/OIDC | Integrate with enterprise IdP (Active Directory, Okta, etc.) |
| **Authorization** | Basic tenant isolation via `tenantId` | Role-based access control (RBAC), fine-grained permissions |
| **Session Management** | JWT with configurable expiration | Session management, refresh tokens, SSO integration |
| **Audit Trail** | AMT audit logs only | Application-level audit logging for compliance |
| **Error Handling** | Developer-oriented error messages | User-friendly error handling and recovery flows |
| **Scalability** | Single-instance tested | Load testing, CDN for static assets, horizontal scaling |
| **Monitoring** | Health endpoints only | APM integration (DataDog, New Relic, etc.), alerting |
| **Customization** | Generic device management | Industry/customer-specific workflows and branding |
| **Accessibility** | Partial (Material UI defaults) | Full WCAG 2.1 compliance |
| **Testing** | Cypress E2E + Karma unit tests | Comprehensive integration and load testing |

### 10.4 Recommended Approach for Production

**Best practice: Build a custom console using the DMT APIs and ui-toolkit components as building blocks.**

```
┌─────────────────────────────────────────────────┐
│         Your Production Console                  │
│                                                  │
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ Your Auth &  │  │ Your Business Logic &    │ │
│  │ RBAC Layer   │  │ Workflow Orchestration    │ │
│  └──────┬───────┘  └──────────┬───────────────┘ │
│         │                     │                  │
│  ┌──────▼─────────────────────▼───────────────┐ │
│  │     DMT ui-toolkit (KVM/SOL/IDER)          │ │
│  │     Angular or React components             │ │
│  └──────┬─────────────────────────────────────┘ │
│         │                                        │
│  ┌──────▼─────────────────────────────────────┐ │
│  │     DMT REST APIs (MPS + RPS)              │ │
│  │     Your API wrapper / middleware           │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

The `ui-toolkit-angular` and `ui-toolkit-react` packages provide production-quality KVM, SOL, and IDER viewer components that can be directly embedded into any Angular or React application. These handle the complex WebSocket relay and protocol negotiation.

### 10.5 Key Considerations

| Concern | Details |
|---------|---------|
| **Scalability** | MPS supports horizontal scaling via MPS Router. Each MPS instance is limited by memory (one `ConnectedDevice` object per device) and CIRA connection rate limiting (3 concurrent WSMAN requests per device, 250ms min interval). |
| **Security** | Vault integration for secrets is solid. Production deployments should replace dev-mode Vault tokens, use proper TLS certificates (not self-signed), and implement network segmentation. Kong provides JWT auth but should be configured with rate limiting and IP allowlisting. |
| **High Availability** | MPS Router provides device affinity routing. If an MPS instance goes down, devices will reconnect to another instance. Database should be deployed with HA (PostgreSQL replication). |
| **Certificate Management** | Production should use CA-signed certificates for Kong TLS, MPS CIRA TLS, and AMT provisioning (ACM). Self-signed certs are for development only. |

---

## 11. Security Architecture

### 11.1 Authentication Layers

| Layer | Mechanism | Details |
|-------|-----------|---------|
| **API Clients → Kong** | JWT (Bearer token) | Signed with shared `jwt_secret`, expiration enforced |
| **Kong → MPS/RPS** | Internal network | No additional auth (trusted Docker network) |
| **AMT Device → MPS** | TLS + APF USERAUTH | Device authenticates with username + password (verified against Vault) |
| **RPC → RPS** | WebSocket | API key in message header |
| **MPS → AMT** | HTTP Digest Auth | Over CIRA channel, credentials from Vault |
| **Services → Vault** | Vault Token | Dev token for development, AppRole/Kubernetes auth for production |
| **Services → PostgreSQL** | Username/Password | Via connection string |

### 11.2 Secrets Management

| Secret | Storage | Path |
|--------|---------|------|
| AMT admin password | Vault | `devices/{uuid}/AMT_PASSWORD` |
| AMT MEBx password | Vault | `devices/{uuid}/MEBX_PASSWORD` |
| MPS device password | Vault | `devices/{uuid}/MPS_PASSWORD` |
| TLS issued certificate | Vault | `devices/{uuid}/TLS_ISSUED_CERTIFICATE` |
| Provisioning cert (ACM) | Vault | `certs/{domainName}/CERT` + `CERT_PASSWORD` |
| MPS root CA keys | Vault | `MPSCerts/root_key`, `root_ca` |
| Profile passwords | Vault | `profiles/{profileName}/AMT_PASSWORD` |

### 11.3 TLS Certificate Chain

```
For CIRA:
  MPS Root CA (stored in Vault: MPSCerts)
    └── MPS TLS Server Cert (presented to devices on :4433)

For AMT TLS (local management):
  MPS Root CA or Self-Signed CA
    └── Device-specific TLS cert (stored in AMT firmware + Vault)

For ACM Provisioning:
  Commercial CA (e.g., DigiCert, Comodo, GoDaddy)
    └── Provisioning Certificate (PFX)
         └── Must chain to a root hash trusted by AMT firmware
```

---

## 12. Appendix: Port & Protocol Reference

### 12.1 Cloud Services

| Service | Port | Protocol | Direction | Purpose |
|---------|------|----------|-----------|---------|
| Kong | **443** | HTTPS | Inbound | API gateway, TLS termination |
| Kong Admin | 8001 | HTTP | Internal | Kong configuration |
| MPS CIRA | **4433** | TLS+APF | Inbound (devices) | Persistent device connections |
| MPS Web | 3000 | HTTP/WS | Internal | REST API + WebSocket relay |
| MPS Router | 8003 | HTTP | Internal | Device-affinity routing |
| RPS REST | 8081 | HTTP | Internal | Profile management API |
| RPS WebSocket | 8080 | WS | Inbound (RPC) | Activation/deactivation |
| PostgreSQL | 5432 | TCP | Internal | Shared database |
| Vault | 8200 | HTTP | Internal | Secrets management |
| Consul | 8500 | HTTP | Internal (optional) | Distributed config |
| Mosquitto | 8883 | MQTT/TLS | Internal (optional) | Event streaming |
| Web UI | 80 | HTTP | Internal (via Kong) | Management console |

### 12.2 AMT Device Ports (tunneled through CIRA or accessed locally)

| Port | Protocol | Service | Used By |
|------|----------|---------|---------|
| **16992** | HTTP | WSMAN (non-TLS) | Management commands |
| **16993** | HTTPS | WSMAN (TLS) | Management commands (TLS enforced) |
| **16994** | TCP | KVM | Remote desktop (RFB/VNC) |
| **16995** | TCP | SOL | Serial Over LAN |
| **16996** | TCP | IDER | IDE Redirection (boot media) |

### 12.3 Key AMT WSMAN Classes

| Class | Namespace | Purpose |
|-------|-----------|---------|
| `AMT_GeneralSettings` | AMT | Hostname, digest realm, network settings |
| `AMT_SetupAndConfigurationService` | AMT | Provisioning mode, commit changes |
| `AMT_RemoteAccessService` | AMT | Register MPS, add CIRA policies |
| `AMT_RemoteAccessPolicyRule` | AMT | CIRA connection triggers (periodic/user-initiated) |
| `AMT_EnvironmentDetectionSettingData` | AMT | Corporate network detection |
| `AMT_UserInitiatedConnectionService` | AMT | Enable/disable user-initiated CIRA |
| `AMT_PublicKeyManagementService` | AMT | Certificate operations (add, generate) |
| `AMT_RedirectionService` | AMT | KVM/SOL/IDER enable/disable |
| `AMT_AuthorizationService` | AMT | Change admin password |
| `AMT_EthernetPortSettings` | AMT | Wired/WiFi network configuration |
| `AMT_TLSSettingData` | AMT | TLS configuration |
| `AMT_BootSettingData` | AMT | Boot options configuration |
| `AMT_AuditLog` | AMT | Security audit trail |
| `CIM_PowerManagementService` | CIM | Power on/off/reset/cycle |
| `CIM_SoftwareIdentity` | CIM | AMT firmware version |
| `CIM_Chassis` / `CIM_Card` / `CIM_Chip` | CIM | Hardware inventory |
| `CIM_KVMRedirectionSAP` | CIM | KVM session management |
| `IPS_HostBasedSetupService` | IPS | Activation (Setup, AdminSetup, AddNextCertInChain) |
| `IPS_OptInService` | IPS | User consent configuration |

---

## Glossary

| Term | Definition |
|------|-----------|
| **AMT** | Intel Active Management Technology — hardware-based remote management built into Intel vPro platforms |
| **CIRA** | Client-Initiated Remote Access — AMT feature where the device establishes an outbound connection to a management server |
| **APF** | AMT Port Forwarding Protocol — multiplexing protocol inside CIRA TLS tunnel (SSH-like channels) |
| **WSMAN** | WS-Management — SOAP/XML-based management protocol used by AMT |
| **MEI** | Management Engine Interface — OS driver interface to Intel Management Engine |
| **HECI** | Host Embedded Controller Interface — hardware interface to ME (accessed via MEI driver) |
| **PTHI** | Platform/Topology Host Interface — binary command protocol for AMT host operations |
| **LMS** | Local Manageability Service — OS service that provides TCP socket access to AMT firmware |
| **LME** | Local Manageability Engine — direct MEI access using APF protocol (fallback when LMS unavailable) |
| **CCM** | Client Control Mode — activation mode that doesn't require provisioning certificates (limited features) |
| **ACM** | Admin Control Mode — full-featured activation requiring provisioning certificates |
| **KVM** | Keyboard Video Mouse — remote desktop access to AMT-managed device |
| **SOL** | Serial Over LAN — remote serial console access |
| **IDER** | IDE Redirection — remote boot media mounting |
| **RPC** | Remote Provisioning Client — agent installed on managed devices |
| **RPS** | Remote Provisioning Server — cloud service for device activation |
| **MPS** | Management Presence Server — cloud service maintaining device connections |
| **MEBx** | Management Engine BIOS Extension — BIOS-level AMT configuration interface |
| **LSA** | Local System Account — AMT-provided credentials for local WSMAN access |
