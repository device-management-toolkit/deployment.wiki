# DMT Cloud-v3 Architecture Options

DMT Cloud-v3 makes Console the primary component, replacing MPS and owning provisioning profile, configuration, and device management APIs. The three deployment options below vary provisioning orchestration and secret storage to address the ISV requirement to reduce calls to external secret providers. RPS is optional when customers need remote orchestration; Options 2 and 3 can add it without redeploying an existing Console environment.

## Option 1: Console + RPC-Go (Local Orchestration)

### Architecture

```mermaid
flowchart LR
    subgraph Clients[Clients]
        ISV[ISV / Application]
        subgraph Device[Managed device: same machine]
            RPCGo[RPC-Go: application layer]
            AMT[Intel AMT: firmware]
            RPCGo -->|Local provisioning control| AMT
        end
    end
    subgraph Gateway[API Gateway]
        Kong[Kong]
    end
    subgraph Logic[Business Logic]
        Console[Console]
        Router[MPS-Router]
    end
    subgraph Data[Data]
        DB[(Database)]
        Vault[(Vault / OpenBao)]
    end
    ISV -->|External APIs| Kong
    Kong -->|REST API requests| Router
    Router <-->|Routes API requests to a Console instance| Console
    Console <-->|Profiles, devices, encrypted secrets| DB
    Vault -->|Tenant keys; provisioning and MPS certificates / private keys| Console
    RPCGo <-->|Provisioning profile API| Kong
    AMT -->|CIRA TCP| Kong
    Kong -->|TCP ingress| Console
```

### Component responsibilities

- **Console:** Owns provisioning profile APIs, configuration APIs, and device management APIs.
- **RPC-Go:** Runs in the application layer on the same machine as Intel AMT firmware and orchestrates provisioning locally. The complete provisioning profile, including required secrets, is securely sent to the device.
- **MPS-Router (standalone DMT service):** Routes API requests to the appropriate Console instance for scaling. CIRA reaches Console through Kong's TCP ingress.
- **Kong:** API gateway for external APIs.
- **Database:** Stores profile information, device data, and encrypted secrets.
- **Vault/OpenBao:** Stores tenant-specific encryption keys, provisioning certificates, and deployment-level MPS certificates and private keys.

### Provisioning flow

1. The ISV creates a provisioning profile using Console APIs.
2. Console stores profile information and encrypted secrets in the database.
3. RPC-Go receives the complete provisioning profile, including required secrets.
4. RPC-Go orchestrates provisioning with Intel AMT locally.
5. After activation, Intel AMT establishes a CIRA connection through Kong's TCP ingress to Console.
6. Console handles device management operations.

**RPS is not used in this option.**

### Multi-tenancy and secret storage

- Each tenant has its own encryption key in Vault/OpenBao.
- Each tenant's profiles, devices, and encrypted credentials are logically separated in the database.
- MPS root/leaf certificates and private keys are deployment-level and shared across tenants.

## Option 2: Console + RPS (Remote Orchestration)

### Architecture

```mermaid
flowchart LR
    subgraph Clients[Clients]
        ISV[ISV / Application]
        subgraph Device[Managed device: same machine]
            RPCGo[RPC-Go: application layer]
            AMT[Intel AMT: firmware]
            RPCGo <-->|Local AMT communication| AMT
        end
    end
    subgraph Gateway[API Gateway]
        Kong[Kong]
    end
    subgraph Logic[Business Logic]
        Console[Console]
        RPS[RPS]
        Router[MPS-Router]
    end
    subgraph Data[Data]
        DB[(Database)]
        Vault[(Vault / OpenBao)]
    end
    ISV -->|External APIs| Kong
    Kong -->|REST API requests| Router
    Router <-->|Routes requests to a Console instance| Console
    Console <-->|Profiles, devices, encrypted credentials| DB
    Vault -->|Provisioning and MPS certificates / private keys| Console
    Console <-->|Configuration / credential service APIs| RPS
    Vault -->|Tenant encryption key| RPS
    RPCGo <-->|Provisioning relay over WSS| Kong
    Kong <-->|Provisioning relay over WSS| RPS
    RPS -->|Tenant-encrypted device credentials via internal APIs| Console
    AMT -->|CIRA TCP| Kong
    Kong -->|TCP ingress| Console
```

### Component responsibilities

- **Console:** Owns provisioning profile APIs, configuration APIs, and device management APIs.
- **RPS:** Handles remote provisioning orchestration and generates random AMT, MEBx, and MPS/CIRA passwords as required.
- **RPC-Go:** Runs in the application layer on the same machine as Intel AMT firmware and relays provisioning communication between the device and RPS through Kong, similar to Cloud-v2.
- **MPS-Router (standalone DMT service):** Routes API requests to the appropriate Console instance. CIRA reaches Console through Kong's TCP ingress.
- **Kong:** API gateway for external APIs.
- **Database:** Stores profiles, device information, and encrypted credentials.
- **Vault/OpenBao:** Stores tenant-specific encryption keys, provisioning certificates, and deployment-level MPS certificates and private keys.

### Provisioning flow

1. The ISV creates provisioning profiles through Console APIs.
2. Console stores configuration and encrypted secrets in the database.
3. RPS obtains the required provisioning configuration through Console's internal service APIs.
4. RPS handles provisioning orchestration, communicating with Intel AMT through RPC-Go.
5. RPS generates device credentials, encrypts them using the tenant encryption key, and stores them in the database through internal service interfaces.
6. Intel AMT establishes a CIRA connection through Kong's TCP ingress to Console.
7. Console handles device management operations.

RPS is optional and can be added when remote orchestration is required, without redeploying the existing Console environment.

### Multi-tenancy and secret storage

- Each tenant has its own encryption key in Vault/OpenBao.
- Profiles, devices, and encrypted credentials are tenant-scoped in the database.
- Shared MPS certificates and private keys remain at the deployment level across tenants.

## Option 3: Console + RPS (Vault-Based Secret Storage)

This option is similar to Cloud-v2, except Console replaces MPS and also owns the provisioning profile APIs.

### Architecture

```mermaid
flowchart LR
    subgraph Clients[Clients]
        ISV[ISV / Application]
        subgraph Device[Managed device: same machine]
            RPCGo[RPC-Go: application layer]
            AMT[Intel AMT: firmware]
            RPCGo <-->|Local AMT communication| AMT
        end
    end
    subgraph Gateway[API Gateway]
        Kong[Kong]
    end
    subgraph Logic[Business Logic]
        Console[Console]
        RPS[RPS]
        Router[MPS-Router]
    end
    subgraph Data[Data]
        DB[(Database)]
        Vault[(Vault / OpenBao)]
    end
    ISV -->|External APIs| Kong
    Kong -->|REST API requests| Router
    Router <-->|Routes requests to a Console instance| Console
    Console <-->|Profile metadata, devices, secret references| DB
    Console <-->|Profile and management secrets| Vault
    Console -->|Provisioning configuration| RPS
    Vault <-->|Provisioning and generated device credentials| RPS
    RPCGo <-->|Provisioning relay over WSS| Kong
    Kong <-->|Provisioning relay over WSS| RPS
    AMT -->|CIRA TCP| Kong
    Kong -->|TCP ingress| Console
```

### Component responsibilities

- **Console:** Owns provisioning profile APIs, configuration APIs, and device management APIs.
- **RPS:** Handles remote provisioning orchestration and generates device credentials.
- **RPC-Go:** Runs in the application layer on the same machine as Intel AMT firmware and relays provisioning communication between the device and RPS through Kong.
- **MPS-Router (standalone DMT service):** Routes API requests to the appropriate Console instance. CIRA reaches Console through Kong's TCP ingress.
- **Kong:** API gateway for external APIs.
- **Database:** Stores profile/configuration data, device information, and references to secrets.
- **Vault/OpenBao:** Stores individual secrets directly, including profile credentials, device credentials, provisioning certificates, and deployment-level MPS certificates and private keys.

### Provisioning flow

1. The ISV creates provisioning profiles through Console APIs.
2. Console stores profile/configuration metadata in the database and provisioning secrets in Vault/OpenBao.
3. RPS retrieves the required provisioning configuration and secrets.
4. RPS orchestrates provisioning through RPC-Go.
5. RPS generates device credentials and stores them directly in Vault/OpenBao.
6. Intel AMT establishes its CIRA connection through Kong's TCP ingress to Console.
7. Console handles device management operations, using the required device credentials from Vault/OpenBao.

### Multi-tenancy and secret storage

- Tenant-specific secrets are organized and isolated within Vault/OpenBao.
- Database records remain tenant-scoped.
- No tenant encryption key is required for secrets stored directly in Vault/OpenBao.
- Deployment-level MPS certificates and private keys can remain shared across tenants.

## Architecture comparison

| Area | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Profile APIs | Console | Console | Console |
| Management APIs | Console | Console | Console |
| Provisioning orchestration | RPC-Go | RPS | RPS |
| RPS required | No | Yes | Yes |
| RPC-Go role | Local orchestration | Relay | Relay |
| Secret storage | Encrypted database | Encrypted database | Vault/OpenBao |
| Encryption keys | Per tenant | Per tenant | Not required for Vault-stored secrets |
| Tenant isolation | Tenant-scoped database and keys | Tenant-scoped database and keys | Tenant-scoped database and Vault secrets |
| MPS functionality | Console | Console | Console |
| CIRA routing | Kong TCP ingress to Console | Kong TCP ingress to Console | Kong TCP ingress to Console |
| API gateway | Kong | Kong | Kong |
