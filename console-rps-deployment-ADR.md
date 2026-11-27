# Console + RPS Cloud Deployment ADR

Proposal for deploying Console with existing RPS infrastructure
([deployment#614](https://github.com/device-management-toolkit/deployment/issues/614)).

## Contents

- [Deployment Models](#deployment-models)
- [Architectural Decisions](#architectural-decisions)
  - [1 Console owns profiles, RPS orchestrates provisioning](#1-console-owns-profiles-rps-orchestrates-provisioning)
  - [2 RPS authenticates to Console with a shared service token](#2-rps-authenticates-to-console-with-a-shared-service-token)
  - [3 One database; passwords stay there](#3-one-database-passwords-stay-there)
  - [4 Vault holds certificates and the app encryption key](#4-vault-holds-certificates-and-the-app-encryption-key)
  - [5 Console must match the MPS device API, including upsert on POST](#5-console-must-match-the-mps-device-api-including-upsert-on-post)
- [References](#references)

## Deployment Models

- Console in the cloud is the primary deployment model, for provisioning that trusts the device's
  OS:
  - rpc-go provisions the device directly against Console, using local orchestration.
  - Console owns the profiles, CIRA, wireless, 802.1x and domain configuration a device needs.
- Console + RPS is an optional deployment model, for customers who do not trust the device's OS for
  provisioning:
  - rpc-go provisions the device through RPS, using remote orchestration.
  - RPS is added on top of an existing Console deployment without redeploying it, and reads its
    configuration from Console's API, per
    [1](#1-console-owns-profiles-rps-orchestrates-provisioning).
- All five decisions below stand for the Console + RPS model.

## Architectural Decisions

These are proposals for review, not settled decisions.

See the [Component map](https://github.com/device-management-toolkit/deployment/wiki/console-rps-deployment-design#component-map) diagram for how Console and RPS fit together in this proposal.

### 1 Console owns profiles, RPS orchestrates provisioning

**Status:** Proposed

**Context:** In the MPS + RPS deployment, RPS owns profile, CIRA, wireless, 802.1x, domain and proxy
configuration. Deploying Console alongside RPS needs one owner for that configuration.

**Decision:**

- Console is the source of truth for profiles, CIRA, wireless, 802.1x, domain and proxy configs.
- RPS keeps the activation, deactivation and maintenance state machines, and reads the
  configuration it needs at activation from Console's API.
- RPS authenticates those reads, and every other call to Console's API, with the shared service
  token. See [2](#2-rps-authenticates-to-console-with-a-shared-service-token).
- RPS configuration CRUD routes are turned off by RPS_MODE; the health route remains.
- RPS supports both deployments: MPS + RPS as it works today, and Console + RPS. One env setting
  selects which.

**Consequences:** mps stays the default, so existing MPS + RPS deployments are unchanged. Console
must add the configuration CRUD and read endpoints RPS depended on, authenticated the same way as
the device API.

### 2 RPS authenticates to Console with a shared service token

**Status:** Proposed

**Context:** RPS calls Console's API for configuration reads and for device registration, merge and
delete. Console enforces authentication at the gateway, so any caller on Console's internal network
can reach these routes indistinguishably from RPS.

**Decision:** RPS authenticates every call to Console's API with a shared service token,
AUTH_SERVICE_TOKEN on Console, sent as the X-Service-Token header. Console checks it on all
RPS-facing routes - the configuration reads in
[1](#1-console-owns-profiles-rps-orchestrates-provisioning), the profile secrets and device-credential
writes in [3](#3-one-database-passwords-stay-there), and the device API in
[5](#5-console-must-match-the-mps-device-api-including-upsert-on-post) - independently of the JWT
check. An unconfigured token rejects every request on that path.

**Consequences:** The network is no longer the trust boundary for RPS traffic. The Sample Web UI is
unaffected: it keeps authenticating through Kong's JWT check.

### 3 One database; passwords stay there

**Status:** Proposed

**Context:** Console and RPS otherwise ship separate databases. Console already stores device and
profile passwords (AMT_PASSWORD, MPS_PASSWORD, MEBX_PASSWORD) encrypted in its own database.

**Decision:** Console owns the only database; RPS needs none, since all its tables are
configuration. Device and profile passwords stay in Console's database, as today; RPS writes and
reads device credentials through Console's API rather than directly to Vault. Vault API calls are
costly, and passwords are read far more often than MPSCerts. RPS authenticates these reads and
writes with the shared service token from
[2](#2-rps-authenticates-to-console-with-a-shared-service-token). This applies when RPS_MODE selects
the Console + RPS deployment.

**Consequences:** RPS's database connection is dropped, and Console becomes the only writer of
configuration data, including passwords. RPS's device-credential writes move from Vault to
Console's API, which must support them.

### 4 Vault holds certificates and the app encryption key

**Status:** Proposed. The certificate part is not finalized and needs further analysis.

**Context:** Vault already holds MPSCerts, the CIRA TLS identity. Standalone Console reads
APP_ENCRYPTION_KEY, the key that encrypts password columns, from local configuration.

**Decision:** Vault also holds APP_ENCRYPTION_KEY for the cloud deployment, alongside MPSCerts.
Console reads it from Vault at startup instead of local configuration.

**Consequences:** The key that encrypts passwords in the database is itself Vault-backed, without
putting the passwords themselves in Vault.

**Note:** RPS reading and writing its secrets directly in Vault, instead of through Console, is an
enhancement to be taken up later if required.

### 5 Console must match the MPS device API, including upsert on POST

**Status:** Proposed

**Context:** RPS registers the same device more than once per activation.

**Decision:** Console's device API must behave like MPS's, including upsert on POST. RPS
authenticates these calls with the shared service token from
[2](#2-rps-authenticates-to-console-with-a-shared-service-token).

**Consequences:** Without upsert, CIRA provisioning fails on the second POST for the same device.

## References

- [Console + RPS Deployment Design](https://github.com/device-management-toolkit/deployment/wiki/console-rps-deployment-design)

## Revision log

- **18-Sep-2026**: Initial proposal. First design, Separate DB, Single Vault model, Console and RPS maintain independent databases while secrets remain in the shared Vault, aligned with Cloud v2 architecture. From [deployment#614](https://github.com/device-management-toolkit/deployment/issues/614).
- **16-Oct-2026**: Single DB, Single Vault model added on 28-Oct-2026: Console and RPS share a common database for configuration while secrets continue to be stored in Vault.
- **06-Nov-2026**: Single DB, Secrets in DB, Keys/Certificates in Vault proposed. Console becomes custodian of configuration and device secrets, while Vault retains encryption keys and certificates.
- **17-Nov-2026**: Envelope Encryption as a Service (EaaS) proposal introduced. Vault stores domain master keys; database stores encrypted data and wrapped DEKs. Separate security domains envisioned for Console and RPS.
- **19-Nov-2026**: Provisioning certificate storage options formally evaluated. Three alternatives analyzed: whole certificate in Vault, encrypted certificate in DB with password in Vault, and split storage with private key in Vault and certificate chain in DB. Recommendation initially made toward Option 3.
- **23-Nov-2026**: Requirement added to support two Console + RPS deployment models: (1) DB stores encrypted secrets and Vault stores tenant keys/certificates; (2) DB stores profiles/devices while Vault stores secrets and certificates. Original commitment covered only one console + RPS model. Additional estimation required. Final security sign-off requested.


## Review Comments - Divneil (5/November/2026)

The current proposal makes "Console" the sole custodian of all device and profile secrets.

This allows "Console" to have access to secrets which it does not need. This is not a least-privilege design.

[Moving away from vault](https://github.com/device-management-toolkit/deployment/wiki/console-rps-deployment-ADR#3-one-database-passwords-stay-there) mentions that "Vault API calls are costly". Is there a performance benchmark done?

### Reply

Console standalone is the primary deployment model and already needs these secrets for rpc-go
activating directly against it; Console + RPS, covered by this ADR, is the optional model layered
on top of that existing Console deployment. See [Deployment Models](#deployment-models).

For Console + RPS, the least-privilege point stands: Console ends up holding secrets that only RPS
needs. Letting RPS read and write those secrets in Vault directly, instead of through Console, is a
later enhancement, to be taken up if required rather than as part of this ADR.

No benchmark has been run for the Vault API cost claim.

