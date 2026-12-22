# Cloud-v3 Keycloak Multi-Tenancy: Architecture

How one Cloud-v3 deployment (Console with RPC-Go) serves several tenants using Keycloak for identity and Kong for enforcement, and what each component contributes.

## Contents

- [Scope](#scope)
- [The design in one paragraph](#the-design-in-one-paragraph)
- [Architecture](#architecture)
- [Component responsibilities](#component-responsibilities)
  - [Keycloak](#keycloak)
  - [Kong](#kong)
  - [Console](#console)
  - [Sample Web UI](#sample-web-ui)
  - [RPC-Go](#rpc-go)
- [How the tenant travels](#how-the-tenant-travels)
  - [Users and RPC-Go, through Kong](#users-and-rpc-go-through-kong)
  - [Devices connecting over CIRA](#devices-connecting-over-cira)
- [Flows](#flows)
  - [A. Browser sign-in and an API call](#a-browser-sign-in-and-an-api-call)
  - [B. RPC-Go activation under a tenant token](#b-rpc-go-activation-under-a-tenant-token)
  - [C. KVM, SOL and IDER](#c-kvm-sol-and-ider)
  - [D. A device connects over CIRA](#d-a-device-connects-over-cira)
- [What is tenant-scoped](#what-is-tenant-scoped)
- [Configuration](#configuration)
- [Security model](#security-model)
- [Design decisions](#design-decisions)
- [References](#references)

## Scope

This covers Option 1 of the Cloud-v3 multi-tenancy work: **Console with RPC-Go**, where Console is the only service that stores and serves tenant data. Option 2 (Console with RPS, where RPS provisions over a WebSocket) is a separate follow-up. RPS is not tenant-aware in this design.

Tenancy is opt-in. With tenancy turned off (the default) nothing described here changes for an existing deployment, and Keycloak mode without tenancy keeps working as before.

## The design in one paragraph

**Keycloak says who the user is and which tenant they belong to. Kong checks the token and turns the tenant into a trusted header. Console scopes every query by that header.** The tenant is a user attribute in Keycloak, copied into the access token as a claim. Kong verifies the token, throws away any `x-tenant-id` header the client sent, and sets the header from the verified claim. Console never sees a token's tenant directly. It reads `x-tenant-id` and filters its data by it. A client therefore cannot choose its tenant, and Console needs no knowledge of Keycloak's token format for tenancy.

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        Browser["Browser: Sample Web UI"]
        RPC["RPC-Go on the managed device"]
    end
    subgraph Edge["Trust boundary: the only published entry points"]
        Kong["Kong gateway: TLS 443, CIRA 4433 passthrough"]
        KC["Keycloak: realm console, port 8443"]
    end
    subgraph Internal["Internal network: not published to the host"]
        Console["Console: REST, WebSocket relay, CIRA server"]
        WebUI["webui container: static UI"]
        DB[("PostgreSQL: data with tenantid")]
        Vault[("Vault: certificates and keys")]
    end
    AMT["Intel AMT firmware"]

    Browser -- "1. sign in, authorization code" --> KC
    Browser -- "2. page and API calls, Bearer token" --> Kong
    RPC -- "access token, Bearer" --> Kong
    Kong -- "static files" --> WebUI
    Kong -- "API calls with x-tenant-id set by Kong" --> Console
    Console -- "validates the token against the issuer keys" --> KC
    Console --> DB
    Console --> Vault
    AMT -- "CIRA TCP 4433" --> Kong
    Kong -- "L4 passthrough" --> Console
    RPC -. "local AMT access" .- AMT
```

Two things to notice.

1. First, Kong is the only component that turns identity into a tenant, and Console trusts what Kong sends, so **Console must be reachable only through Kong** (its ports are not published to the host).
2. Second, Keycloak is contacted by the browser (sign-in), by Kong at setup time (its public key is copied into Kong's config), and by Console (token validation).

## Component responsibilities

### Keycloak

**Role:** identity provider. Owns users, passwords, sign-in and the tenant of each user.

**What it does for multi-tenancy**
- Holds one realm, `console`, and one client, `device-management-toolkit`, used by the UI, RPC-Go token requests and Console's validation.
- Stores each user's tenant as the user attribute `tenant_id`. The realm's user profile declares the attribute as **admin-only** (users can neither see nor edit it), otherwise Keycloak 26 would drop an undeclared attribute and a user could change their own tenant.
- A protocol mapper, `tenant-claim`, copies `tenant_id` into the **access token** as a claim (named `tenantid` by default, and configurable).
- Signs tokens with RS256. The matching public key is also given to Kong so it can verify tokens locally.
- The deployment can generate two demo users, `tenant-a-user` and `tenant-b-user`, and can assign a tenant to the main app user.

**What it does not do:** it does not enforce anything on data. It only states who the user is. Adding a tenant means creating users in the realm with a `tenant_id`. There is no tenant API or tenant administrator role.

**Operational note:** in the sample deployment Keycloak keeps no persistent data, so users added through its admin console are lost when it is recreated. The password grant is off unless explicitly enabled. It exists only so RPC-Go can obtain a token, because RPC-Go cannot sign in through a browser.

### Kong

**Role:** the gateway and the **policy enforcement point**. Everything a client sends passes through it.

**What it does for multi-tenancy**
- Verifies the access token with the `jwt` plugin (RS256, the Keycloak realm's public key, `iss` and `exp` checked) on the API route. Unauthenticated calls get 401 here and never reach Console.
- Runs a small custom script right after the JWT check on the API route. It deletes any `x-tenant-id` header the client sent, reads the tenant claim from the verified token and sets `x-tenant-id` itself. A token without a valid claim gets **403** `tenant claim missing or invalid`.
- On the routes that do not carry a verified token (login, health, version and the WebSocket relay) it only **removes** the client's `x-tenant-id`, so a spoofed header cannot reach Console through them.
- The login route matches only the exact public endpoints `/api/v1/authorize` and `/api/v1/authorize/logout`. Every other path under `/api/v1/authorize`, including the redirection token request and encoded variants such as `/api/v1/authorize%2Fredirection/<guid>`, falls through to the API route and gets the token check and the tenant.
- Passes the CIRA port (4433) through to Console at layer 4, and serves the UI files from the `webui` container.

**What it does not do:** it does not interpret data or know what a tenant owns. It also does not re-verify the token in that script, it relies on the JWT check that ran just before it.

**Operational note:** with tenancy turned off, Kong adds no tenant behaviour and works as before.

### Console

**Role:** the application backend. REST API, device management, the WebSocket relay for KVM, SOL and IDER, and the CIRA server that devices connect to.

**What it does for multi-tenancy**
- A middleware reads `x-tenant-id`, validates it against `^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$` (400 otherwise) and stores it on the request context. An absent header means the **empty tenant**, which is where all single-tenant and pre-existing data lives.
- Every handler passes that tenant down to the repository, and queries filter on `tenantid`. Reads and writes outside the caller's tenant behave as not found (404).
- Independently of Kong, in OIDC mode Console validates the token itself on the protected routes: signature through the issuer's published keys, issuer, expiry and audience (the client). Kong is the tenant authority, Console remains a second check on the token.
- Issues the **redirection token** for KVM, SOL and IDER, and verifies it on the relay (see [flow C](#c-kvm-sol-and-ider)).

**What it does not do:** it does not read the tenant claim from the token, and it does not know which users belong to which tenant. That is deliberate, see [Design decisions](#design-decisions). It trusts `x-tenant-id` completely, which is why it must not be reachable except through Kong.

### Sample Web UI

**Role:** the browser application. It is **tenant-agnostic**: it has no notion of tenants and sends no tenant header.

**What it does**
- In Keycloak mode it signs the user in with the OAuth 2.0 authorization code flow, discovering Keycloak's endpoints from the issuer. The sign-in settings (client, issuer, redirect address and scope) are configuration of the UI container.
- Attaches the access token as a Bearer header on calls to the API (`sendAccessToken` for the API URL). Whatever the user sees is decided by Kong and Console from that token.
- For KVM, SOL and IDER it first asks for a redirection token, then opens a WebSocket and passes that token as the WebSocket subprotocol (a browser cannot set an `Authorization` header on a WebSocket).
- Shows a tenant user the same screens as before, with only that tenant's devices, profiles, CIRA configs and domains.

**What it does not do:** it does not choose, display or validate a tenant. Nothing in the UI had to change for tenancy.

### RPC-Go

**Role:** the command-line client that runs on the managed device and drives local AMT, optionally against Console.

**What it does for multi-tenancy**
- It cannot sign in through a browser and has no OIDC support. It takes a Keycloak **access token**, supplied through its environment or a command line option, and sends it as a Bearer token to Console through Kong. The token decides the tenant, so the device registers in that tenant.
- Activation reads the profile and domain from Console (`.../api/v1/admin/profiles/export/<profile>?domainName=<domain>`), which are the calling tenant's own, then configures AMT locally (including CIRA).
- Deactivation can be done locally with the AMT password, and the device is then removed from Console by the tenant.

**Getting a token:** the reference setup uses the OAuth password grant. It is **off by default** and for reference only. A production flow would use a service account or a device-code style flow so RPC-Go never handles a user's password.

## How the tenant travels

There are two paths, because there are two kinds of caller. Users and RPC-Go present a Keycloak token through Kong. Devices connecting over CIRA present neither a token nor a header, so their tenant comes from the record stored when they were activated.

### Users and RPC-Go, through Kong

```mermaid
flowchart LR
    A["Keycloak user attribute: tenant_id"] -->|"mapper tenant-claim"| B["access token claim: tenantid"]
    B -->|"Authorization: Bearer"| C["Kong: jwt plugin verifies the token"]
    C --> D["Kong: delete client x-tenant-id, set x-tenant-id from the claim"]
    D -->|"x-tenant-id header"| E["Console middleware validates and stores the tenant"]
    E --> F["Repository filters by tenantid"]
```

A request with a valid token but no usable claim stops at Kong with 403. A request with no token stops at Kong with 401. A client-supplied `x-tenant-id` is removed on every Console route, so it never has an effect.

### Devices connecting over CIRA

A device that connects to port 4433 cannot carry a tenant. There is no user, no Keycloak token and no HTTP header on this path, and Kong passes the connection through at layer 4 without inspecting it. Console therefore **derives the tenant from the device's own record**, which was written when a tenant user activated it.

```mermaid
flowchart LR
    A["Activation by a tenant user: the device record is stored with that tenant, together with the CIRA credentials from the tenant's CIRA config"] --> B["The device opens the CIRA connection to port 4433, Kong passes it through"]
    B --> C["The device identifies itself by its GUID and presents its CIRA username and password"]
    C --> D["Console looks the device up by GUID, across tenants, and compares the credentials"]
    D --> E["The connection is registered under the GUID and the device is marked connected"]
    E --> F["A tenant user's request for that device: tenant-checked lookup first, then the live connection is found by GUID"]
```

In words:

1. **At activation** the tenant user's token sets the tenant of the device record (see [flow B](#b-rpc-go-activation-under-a-tenant-token)). The profile used for activation brings the tenant's CIRA config, so the device is configured with the CIRA username and password stored on its record.
2. **At connection time** the device is identified by its GUID. Console looks the record up by GUID **without a tenant filter**, because the device cannot supply one, and checks the CIRA credentials against the record. Proving possession of those credentials is the authentication. Defaulting to the empty tenant here would reject every tenant device.
3. **Afterwards** the live connection is kept under the GUID. A tenant user can only use it after a tenant-scoped lookup of the device succeeds, so tenant isolation is enforced when the user acts, not when the device connects.

This relies on a GUID belonging to one tenant. The device table allows the same GUID under different tenants, but the lookup at connection time does not distinguish them, so a physical device should be activated by only one tenant at a time. Deactivating it and removing it from its tenant releases the GUID.

## Flows

### A. Browser sign-in and an API call

```mermaid
sequenceDiagram
    participant U as Browser (Sample Web UI)
    participant K as Keycloak
    participant G as Kong
    participant C as Console
    U->>K: Sign in (authorization code flow)
    K-->>U: Access token (carries tenantid)
    U->>G: GET /api/v1/devices with Bearer token
    G->>G: jwt plugin verifies signature, issuer, expiry
    G->>G: Remove client x-tenant-id, set x-tenant-id from the claim
    G->>C: GET /api/v1/devices with x-tenant-id
    C->>C: Validate the token, read the tenant, filter by tenantid
    C-->>G: Only that tenant's devices
    G-->>U: Response
```

### B. RPC-Go activation under a tenant token

```mermaid
sequenceDiagram
    participant O as Operator or script
    participant K as Keycloak
    participant R as RPC-Go on the device
    participant G as Kong
    participant C as Console
    participant A as AMT firmware
    O->>K: Request a token for the tenant user (password grant, reference setup)
    K-->>O: Access token that carries the tenantid claim
    O->>R: Run activate with the access token
    R->>G: GET /api/v1/admin/profiles/export/PROFILE?domainName=DOMAIN, Bearer access token
    G->>G: jwt plugin verifies the token, x-tenant-id is set from the claim
    G->>C: Same request with x-tenant-id
    C-->>R: The tenant's own profile, CIRA config and domain certificate
    R->>A: Activate (ACM), configure network, TLS and CIRA locally
    R->>G: Register or update the device (PATCH), Bearer access token
    G->>C: With x-tenant-id
    C->>C: Store the device with tenantid
```

RPC-Go cannot sign in to Keycloak itself, so the token is obtained outside it, by the operator or a script that holds the tenant user's credentials, and handed to RPC-Go. The token then decides the tenant for every call RPC-Go makes. Because the password grant is off by default, the token request only works in a deployment that has enabled it.

A tenant can only activate with profiles and domains in its own tenant. Asking for another tenant's profile name returns not found.

### C. KVM, SOL and IDER

```mermaid
sequenceDiagram
    participant U as Browser
    participant G as Kong
    participant C as Console
    participant A as AMT via CIRA
    U->>G: GET /api/v1/authorize/redirection/GUID, Bearer token
    G->>C: With x-tenant-id (API route)
    C->>C: Look the device up in the caller's tenant, issue a 5 minute token bound to the GUID
    C-->>U: Redirection token
    U->>G: WebSocket /relay/webrelay.ashx?host=GUID&mode=kvm, token as subprotocol
    G->>C: Upgrade (no JWT check on this route, client x-tenant-id removed)
    C->>C: Verify the redirection token: signature, expiry, GUID equals host
    C->>A: Open the redirection channel over the device's CIRA connection
    C-->>U: 101 Switching Protocols, then the session
```

Why the relay has no Kong JWT check: the token in the subprotocol is signed by Console, not Keycloak, and Kong's plugin cannot read that header anyway. Console verifies it, and it is only issued after the tenant-checked device lookup, so a tenant cannot obtain a token for another tenant's device. The relay finds the device by GUID and needs no tenant.

### D. A device connects over CIRA

The device opens a TCP connection to port 4433, which Kong passes through to Console. There is no user token on this path, the device authenticates with its CIRA credentials and is matched to its stored record by GUID. The record already carries the tenant from activation, so nothing about the connection needs a tenant header. How the tenant is derived is described under [Devices connecting over CIRA](#devices-connecting-over-cira).

## What is tenant-scoped

Scoped by the `tenantid` column: devices, AMT profiles, CIRA configs, domains, wireless profiles and IEEE 802.1x profiles.

- **Names are unique per tenant.** Two tenants can both have a CIRA config named `ciraConfig` and a profile named `acmProfileCloud`.
- **Domains are the exception:** the unique index on the domain name and suffix does not include the tenant, so the same domain name in two tenants collides (409). A tenant can also have only one domain per suffix. The demo works around it by giving each tenant its own domain name (`vprodemo-tenant-a`, `vprodemo-tenant-b`).
- **Existing data keeps the empty tenant.** Rows created before tenant mode are invisible to tenant users and still reachable to a request with no tenant. A name used by such a row can still block the same domain name for a tenant (the index ignores the tenant).
- **The main app user** needs a tenant when tenancy is on, otherwise its token has no claim and Kong answers 403.

**Not scoped:** the MPS root certificate and Vault contents, the Console service itself, and the Keycloak realm (one realm, many tenants).

## Configuration

The implementation shall provide a deployment configuration to support tenancy. The requirements it meets:

- Tenancy can be turned on and off. Off is the default and leaves existing deployments unchanged.
- The name of the token claim that carries the tenant can be configured.
- Demo tenant users can be generated, for trying the setup out.
- The main app user can be given a tenant, so it keeps working when tenancy is on, and its user name can be configured.
- The password grant that RPC-Go can use to obtain a token can be turned on. It is off by default.
- Tenants need no configuration in Console. A tenant exists when a Keycloak user carries its name in the tenant attribute.
- The Keycloak realm and the Kong configuration are generated once at first start. Applying a change means regenerating them and recreating those two services. This discards users created in the Keycloak admin console, because Keycloak keeps no persistent data in the sample deployment.

## Security model

| Threat | How it is handled |
|---|---|
| A client sets its own `x-tenant-id` | Removed by Kong on every Console route. Only the verified token sets it. |
| A token without a tenant | 403 at Kong. |
| No or invalid token | 401 at Kong, and Console validates tokens again. |
| A user changes their own tenant | `tenant_id` is an admin-only attribute in the realm's user profile. |
| An encoded path (`/api/v1/authorize%2Fredirection/<guid>`) skips the token check | The login route matches only the two exact public paths, everything else goes through the API route. |
| Reaching Console without Kong | Console's ports are not published. This is a deployment requirement, not enforced in code. |
| A tenant gets a KVM token for another tenant's device | The redirection token is issued only after the tenant-scoped device lookup, and is bound to the device GUID. |
| Stolen redirection token | Valid for 5 minutes by default and for one device only. |
| Password grant exposes user passwords to RPC-Go | Off by default, documented as a reference setup only. |
## Design decisions

- **Enforce in Kong, not in Console.** One place that already verifies tokens decides the tenant, Console keeps its small contract (`x-tenant-id`) and needs no Keycloak-specific code for tenancy. The same Console works with any gateway that sets the header.
- **Console trusts the header.** This is the price of the previous decision. It keeps Console simple and makes the network boundary part of the security model.
- **Opt-in.** Tenant mode off adds no tenant behaviour to Kong, so existing deployments are unchanged.
- **Claim in the access token, not a header or a lookup table.** The tenant travels with the signed token, nothing else has to stay in sync.
- **Main user needs a tenant (decision A).** With tenancy on, a token without the claim is refused rather than mapped to a default tenant, so a missing tenant is an error and never an accidental share. The main user is given a tenant in the deployment configuration.
- **Existing issues are left alone.** Data created before tenancy stays under the empty tenant. No migration was done.
- **Relay without a Kong JWT check.** A browser cannot send an Authorization header on a WebSocket, and the redirection token is Console's own, verified by Console.

## References

- Issue: [#754](https://github.com/device-management-toolkit/deployment/issues/754) (multi-tenancy with Keycloak).
