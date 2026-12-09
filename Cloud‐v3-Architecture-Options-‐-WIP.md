# DMT Cloud-v3 Architecture Options

I wanted to clarify the requirements and provide some context behind the proposed Cloud-v3 architecture, especially around Vault.

First, DMT is an open-source toolkit that provides building blocks for ISVs to integrate Intel vPro/ISM manageability into their solutions. The requirements are largely driven by feedback from these ISVs and customers.

One of the recurring requests has been to reduce the number of calls to external secret providers. Since we're not delivering DMT as a hosted product, we don't have our own production cost benchmarks. However, customers have raised this as a cost consideration.

Another internal solution also follows a similar approach, where certificates and encryption keys are stored in a secret manager, while other sensitive information is encrypted and stored in the database.

From a deployment perspective, I'd like to see three options supported in Cloud-v3. The third option would retain the existing Vault-based secret storage approach for customers who prefer to store all their secrets directly in Vault/OpenBao.

I've outlined the three options in the attached architecture proposal for discussion.

In Cloud-v3, Console replaces MPS as the primary component and owns provisioning profile, configuration, and device management APIs. The options below vary orchestration and secret storage; RPS can be added in Options 2 and 3 without redeploying an existing Console environment.

## Option 1: Console + RPC-Go (Local Orchestration)

### Architecture

```mermaid
flowchart TB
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
    Console <-->|Read/write profiles, devices, encrypted secrets and provisioning certificates| DB
    Vault <-->|Tenant keys and provisioning certificate passwords; shared MPS roots, leaves, and keys| Console
    RPCGo <-->|Provisioning profile API| Kong
    AMT -->|CIRA TCP| Kong
    Kong -->|TCP ingress| Console
```

### Component responsibilities

- **Console:** Owns provisioning profile APIs, configuration APIs, and device management APIs.
- **RPC-Go:** Runs in the application layer on the same machine as Intel AMT firmware and orchestrates provisioning locally. The complete provisioning profile, including required secrets, is securely sent to the device.
- **MPS-Router (standalone DMT service):** Routes API requests to the appropriate Console instance for scaling. CIRA reaches Console through Kong's TCP ingress.
- **Kong:** API gateway for external APIs.
- **Database:** Stores profile information, device data, encrypted secrets, and provisioning certificates.
- **Vault/OpenBao:** Stores tenant-specific encryption keys and provisioning certificate passwords, plus shared deployment-level MPS root/leaf certificates and root/leaf keys.

**RPS is not used in this option.**

### Multi-tenancy and secret storage

- Each tenant has its own encryption key and provisioning certificate passwords in Vault/OpenBao; provisioning certificates are stored in the database.
- Each tenant's profiles, devices, and encrypted credentials are logically separated in the database.
- MPS root/leaf certificates and root/leaf keys are shared across tenants. Cipher suites and TLS version are also common to all tenants.

## Option 2: Console + RPS (Remote Orchestration)

### Architecture

```mermaid
flowchart TB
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
    Console <-->|Read/write profiles, devices, encrypted credentials| DB
    Vault <-->|Tenant provisioning certificates; shared MPS roots, leaves, and keys| Console
    RPS -->|Read profile/config; write tenant-encrypted AMT, MEBx, CIRA passwords| DB
    Vault <-->|Tenant encryption key and provisioning certificates| RPS
    RPCGo <-->|Provisioning relay over WSS| Kong
    Kong <-->|Provisioning relay over WSS| RPS
    AMT -->|CIRA TCP| Kong
    Kong -->|TCP ingress| Console
```

### Component responsibilities

- **Console:** Owns provisioning profile APIs, configuration APIs, and device management APIs.
- **RPS:** Reads profile and provisioning configuration from the database, orchestrates remote provisioning, and generates random AMT, MEBx, and CIRA passwords.
- **RPC-Go:** Runs in the application layer on the same machine as Intel AMT firmware and relays provisioning communication between the device and RPS through Kong, similar to Cloud-v2.
- **MPS-Router (standalone DMT service):** Routes API requests to the appropriate Console instance. CIRA reaches Console through Kong's TCP ingress.
- **Kong:** API gateway for external APIs.
- **Database:** Stores profiles, device information, and encrypted credentials.
- **Vault/OpenBao:** Stores tenant-specific encryption keys and provisioning certificates, plus shared deployment-level MPS root/leaf certificates and root/leaf keys.

### Provisioning flow

1. The ISV creates provisioning profiles through Console APIs.
2. Console stores configuration and encrypted secrets in the database.
3. RPS requests the required profile and provisioning configuration directly from the database.
4. RPS handles provisioning orchestration, communicating with Intel AMT through RPC-Go.
5. During orchestration, RPS generates random AMT, MEBx, and CIRA passwords, encrypts them with the tenant-specific encryption key, and writes them directly to the database.
6. Intel AMT establishes a CIRA connection through Kong's TCP ingress to Console.
7. Console handles device management operations.

RPS is optional and can be added when remote orchestration is required, without redeploying the existing Console environment.

### Multi-tenancy and secret storage

- Each tenant has its own encryption key and provisioning certificates in Vault/OpenBao.
- Profiles, devices, and encrypted credentials are tenant-scoped in the database.
- MPS root/leaf certificates and root/leaf keys are shared across tenants. Cipher suites and TLS version are also common to all tenants.

## Option 3: Console + RPS (Vault-Based Secret Storage)

This option is similar to Cloud-v2, except Console replaces MPS and also owns the provisioning profile APIs.

### Architecture

```mermaid
flowchart TB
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
    Console <-->|Read/write profile metadata, devices, secret references| DB
    Console <-->|Read/write profile and management secrets| Vault
    RPS -->|Read profile and provisioning configuration| DB
    Vault <-->|Tenant provisioning certificates and generated device credentials| RPS
    RPCGo <-->|Provisioning relay over WSS| Kong
    Kong <-->|Provisioning relay over WSS| RPS
    AMT -->|CIRA TCP| Kong
    Kong -->|TCP ingress| Console
```

### Component responsibilities

- **Console:** Owns provisioning profile APIs, configuration APIs, and device management APIs.
- **RPS:** Reads profile and provisioning configuration from the database, handles remote provisioning orchestration, and generates device credentials.
- **RPC-Go:** Runs in the application layer on the same machine as Intel AMT firmware and relays provisioning communication between the device and RPS through Kong.
- **MPS-Router (standalone DMT service):** Routes API requests to the appropriate Console instance. CIRA reaches Console through Kong's TCP ingress.
- **Kong:** API gateway for external APIs.
- **Database:** Stores profile/configuration data, device information, and references to secrets.
- **Vault/OpenBao:** Stores individual tenant-specific secrets directly, including profile credentials, device credentials, and provisioning certificates, plus shared deployment-level MPS root/leaf certificates and root/leaf keys.

### Provisioning flow

1. The ISV creates provisioning profiles through Console APIs.
2. Console stores profile/configuration metadata in the database and provisioning secrets in Vault/OpenBao.
3. RPS requests the required profile and provisioning configuration directly from the database and retrieves tenant-specific secrets from Vault/OpenBao.
4. RPS orchestrates provisioning through RPC-Go.
5. RPS generates random AMT, MEBx, and CIRA passwords and stores them directly in Vault/OpenBao.
6. Intel AMT establishes its CIRA connection through Kong's TCP ingress to Console.
7. Console handles device management operations, using the required device credentials from Vault/OpenBao.

### Multi-tenancy and secret storage

- Tenant-specific secrets, including provisioning certificates, are organized and isolated within Vault/OpenBao.
- Database records remain tenant-scoped.
- No tenant encryption key is required for secrets stored directly in Vault/OpenBao.
- MPS root/leaf certificates and root/leaf keys are shared across tenants. Cipher suites and TLS version are also common to all tenants.

## Review - Divneil (19.November.2026)

- Pls remove `rpc-go` from Option2. It is remote orchestration. I understand that in remote provisioning, AMT onboarding on the network allows it to find RPS, and this configuration is not driven by `rpc-go`

[Amarnath] rpc-go stays in Option 2. RPS sends the activation commands to rpc-go over the
websocket, and rpc-go runs them against the local AMT. That is different from AMT finding RPS on
its own over CIRA/DNS, which is the AMT to Kong line, not rpc-go.

- Pls clarify if Option3 is Remote or local orchestration or both

[Amarnath] It is both. rpc-go can activate directly against Console, same as Option 1, and it can
also go through RPS for remote orchestration, same as Option 2. Only the secret storage is
different in Option 3.