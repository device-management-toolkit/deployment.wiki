# ADR: Intel AMT 22 support in RPS, MPS and RPC-GO

Date: 2026-10-12

## Status: Proposed

## 1. Context and requirements

### 1.1 CSME crypto-hardening requirements

AMT 22 (Nova Lake) enforces CSME crypto-hardening that disallows use of AES-128, SHA-256, RSA-2K and ECC-256 which
result into the following key requirements applicable for DMT.

| # | Requirement | Bearing |
| --- | --- | --- |
| 1 | Remove `TLS_RSA_WITH_AES_128_GCM_SHA256` / `TLS_AES_128_GCM_SHA256` | Constrains what the device offers; MPS cipher list is compliance only. |
| **2** | Do not accept leaf certificates with RSA-2K or ECC-256 keys in TLS handshake and all WSMAN certificate configuration APIs | Primary driver. Two clauses: the device's own TLS leaf, **and** the MPS server certificate the device validates on CIRA. |
| 3 | Block TLS RSA-2K Key Pair generation. WSMAN Key Generation API | Removes the alternative to ECC-384. |
| 4 | `HostBasedSetupServiceSetup()` - hash the certificate with SHA-384, and change `SigningAlgorithm` to **RSA SHA-384 or ECC-384** | Sets the provisioning-certificate digest floor **and** the `SigningAlgorithm` value RPS must send (`3`). |
| 5 | `HBProvisioningValidateSignature()` - validate the nonce signature **with SHA-384** | Sets the digest RPS signs the provisioning nonce pair with - SHA-384 on AMT 22, which is the firmware half of requirement 4's `SigningAlgorithm` change. Together they fix `SigningAlgorithm=3` as the only admissible value RPS can send on AMT 22. |
| 6 | `HostBasedSetupServiceUpgradeToAdmin()` - remove SHA-256 from `TlsProvisionCertificateLeafTestCommon()` and `TlsProvisionVerifyLeafCertificate()` | The ACM-upgrade path re-runs leaf validation, so the SHA-384 leaf requirement is enforced a second time at `UpgradeClientToAdmin`, not only at credential bind. |
| 7 | `HostBasedSetupServiceAddNextCertInChain()` - `TlsUtilsVerifyGeneralCert()` checks **key size and signing algorithm** | Each certificate of the provisioning chain is validated as it is uploaded, so an RSA-2K or SHA-256 certificate *anywhere* in the chain - not just the leaf - is rejected. |
| 8 | `CFG_StartConfigurationHBased()` (HECI API) - remove `CERT_HASH_ALGORITHM_SHA256` | The local HECI configuration entry point drops SHA-256 as well, so `rpc-go`'s local path cannot be used to work around the WSMAN-side rules. |
| **9** | `TlsProvisionVerifyLeafCertificate()` - remove SHA-256 | Primary driver. Sets the device leaf signature digest. |

### 1.2 DICE support

Independently of the rules above, AMT 22 on Nova Lake no longer presents a firmware TLS certificate issued under Intel's
**OnDie CA (ODCA)**. It presents a **DICE** chain instead - a device-identity hierarchy rooted in the chipset, whose
lower levels are created on the part itself and whose serials are scoped to the firmware version. RPS validates the
firmware's certificate when it opens the activation tunnel, so it must hold a trust anchor for this new hierarchy;
otherwise every AMT 22 device either fails verification or is accepted unverified.

The scope of DICE is limited to verifying that a genuine Intel platform is being provisioned. It does not cover any other
aspect of provisioning or crypto policy enforcement.

### 1.3 Firmware reporting the CSME hardening

The CSME firmware reports the hardening through the HECI `STATE_INDEPENDENCE_IsChangeToAMTEnabled` response which packs
a `WeakAlgorithmsRemoved` flag into **bit 4** of its single response byte which is valid only when the
IsNewInterfaceVersion bit (**bit 7**) is set.

```c
typedef struct {
     UINT8  Enabled : 1;
     UINT8  CurrentOperationalState : 1;
     UINT8  Reserved : 2;
     UINT8  WeakAlgorithmsRemoved : 1;   // bit 4
     UINT8  CIRAPeriodicTimerFix : 1;
     UINT8  TlsOnLocalPorts : 1;
     UINT8  IsNewInterfaceVersion : 1;   // bit 7
} STATE_INDEPENDENCE_IS_CHANGE_ENABLED_RESPONSE;
```

Here's how the relevant bits appear across different AMT generations:

| Platform | RawResponse | bit 4 `WeakAlgorithmsRemoved` | bit 7 `IsNewInterfaceVersion` |
| --- | --- | --- | --- |
| AMT 11 | `0x01` | 0 | 0 |
| AMT 16 | `0x02` | 0 | 0 |
| AMT 18 | `0xA2` | 0 | 1 |
| AMT 20 | `0xE2` | 0 | 1 |
| AMT 21 | `0xE2` | 0 | 1 |
| AMT 22 | `0xF2` | **1** | 1 |

Bit 4 is set on exactly the generation that has dropped AES-128, SHA-256, RSA-2K and ECC-256 - the requirement set in
the table above. It is a *capability report*, not a version number: the hardening can reach an older platform through a
firmware update, and when it does the AMT version still reads 11 or 16 while this bit is the only thing that has
changed. That makes the bit, and not the version string, the correct input to the crypto policy - see D1.

This is capability discovery by the firmware, not a security obligation placed on the software layer. The software reads
what the firmware expects and configures to match it. A misconfiguration is rejected by the firmware, so configuration
driven by the software components cannot downgrade the crypto. If a firmware update changes the reported capability on an
older platform, RPS follows the reported value at the next activation, so nothing has to be assumed in advance. The one
gap is an older rpc-go that does not forward the bit (see D1).

**One capability is reported only indirectly:** whether host-based setup can *verify* a SHA-384 nonce signature. There
is no bit for it, and the generations do not agree - AMT 20.0.5 returns `PT_STATUS_INVALID_PT_MODE` for
`SigningAlgorithm = 3`, where AMT 21 and AMT 22 accept it. Bit 4 is still sufficient to decide, because the decision
only ever needs to be made in one direction: firmware that reports the hardening *requires* SHA-384 and therefore
verifies it, and firmware that does not report it accepts a SHA-256 nonce signature on every generation from AMT 11
upward. The nonce digest is independent of the digest the provisioning certificate itself was signed with, so nothing is
lost by signing the nonce with SHA-256 on unhardened firmware.

### 1.4 Summary

**Where this leaves the implementation.** Taken together, six things must hold for an AMT 22 device to activate and stay
manageable:

1. **ECC-384** device TLS leaf (2, 3),
2. **SHA-384** on that leaf's signature (6, 9),
3. **SHA-384 provisioning chain** validated certificate by certificate (4, 7, 8),
4. **SHA-384 nonce signature labelled `SigningAlgorithm=3`** (4, 5),
5. **RSA-3072 or RSA-4096 MPS server certificate** on the CIRA connection (2, handshake clause), and
6. A **trust anchor for the Intel DICE hierarchy**, so the firmware's own certificate chain can be verified (§1.2 - not
   a rule from the table above).

> Note: 1-4 and 6 are RPS; 5 is MPS.

```mermaid
flowchart LR
  subgraph device["Managed device"]
    CSME["CSME / AMT firmware<br/>holds the device key and the DICE chain"]
    RPC["rpc-go<br/>host agent"]
  end

  subgraph cloud["Management stack"]
    RPS["RPS<br/>activation and TLS configuration"]
    MPS["MPS<br/>CIRA endpoint"]
    DB[("DB / Vault<br/>profiles, domain PFX, MPS certificates")]
  end

  MPS <-- "0 - at startup: root and leaf<br/>(RSA-3072 or RSA-4096 leaf for req 5)" --> DB
  CSME -- "1 - HECI: WeakAlgorithmsRemoved bit 4" --> RPC
  RPC -- "2 - activation payload carries the capability" --> RPS
  DB -- "3 - profile, SHA-384 provisioning PFX,<br/>DICE anchor (req 6)" --> RPS
  RPS -- "4 - WSMAN over the rpc-go tunnel:<br/>ECC-384 key pair (req 1), SHA-384 leaf (req 2),<br/>chain upload (req 3), SigningAlgorithm 3 (req 4)" --> CSME
  RPS -- "5 - CIRA profile and MPS root" --> CSME
  CSME <-- "6 - CIRA TLS: device validates the<br/>RSA-3072 or RSA-4096 MPS leaf (req 5)" --> MPS
```

> Note: The leading number on each arrow is the order things happen; `req N` points back to the six requirements listed above.
Step 0 runs once at MPS startup, long before any device activates. Everything the firmware will accept follows from the
one capability reported at step 1. The AMT version is used only as a fallback when an older rpc-go does not report it (see D1).

**Goals.**

1. AMT 22 activates; The CIRA tunnel coming up - *not* activation reaching `PROVISIONED`.
2. AMT 11-21 are unaffected on paths that already work;

---

## 2. Decisions

### D1 - Crypto policy is data keyed on a firmware-reported capability, not a code path

**The key is the firmware's own report.** rpc-go reads bit 4 of the change-enabled response (§1.3) during activation and
ships it in the activation payload as `weakAlgorithmsRemoved`. When the field is present, RPS selects one of two fixed policies (the tuples in the table below) from it,
whatever the AMT version, so a platform that gained the hardening through a firmware update is handled correctly. Only a
real boolean counts as a report. When the field is absent, as with an rpc-go that predates it, RPS falls back to the AMT
version: AMT 22 or later is treated as hardened, everything else as legacy.

| `weakAlgorithmsRemoved` | Tuple | `hashAlgorithm` (TLS leaf digest) | `rsaKeySize` (root RPS creates) | `deviceKeyPair` | `requiresSha384ProvisioningCert` | Provisioning certificate digest accepted | Nonce digest |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `true` | `HARDENED_CRYPTO_POLICY` | `sha384` | `3072` | `{ KeyAlgorithm: 1, KeyLength: 384 }` | `true` | SHA-384 only | SHA-384 (`SigningAlgorithm` 3) |
| `false` | `LEGACY_CRYPTO_POLICY` | `sha256` | `2048` | `{ KeyAlgorithm: 0, KeyLength: 2048 }` | `false` | SHA-256 or SHA-384 | SHA-256 (`SigningAlgorithm` 2), even with a SHA-384 certificate |

The three digests are independent: the TLS leaf digest depends only on the firmware, the certificate digest is fixed by
the uploaded provisioning certificate, and the nonce digest is what RPS signs during ACM activation. AMT 20.0.5, for
example, accepts a SHA-384 certificate but refuses a SHA-384 nonce signature.

> Note: **A missing field falls back to the AMT version.** An AMT 22 device on an rpc-go that predates the field is still
treated as hardened, so it gets the right certificates. The remaining gap is a platform below AMT 22 that has the
hardening through a firmware update and an older rpc-go: it reports nothing, takes the legacy policy, and fails the
`Put AMT_TLSCredentialContext` bind with `HTTP 500 / AMT-STATUS 1`. The firmware's response does not name the cause.
That case needs rpc-go to ship before, or with, RPS.

### D2 - Refuse an incompatible provisioning certificate before the ACM request is sent

**Decision.** RPS judges the provisioning certificate against the device's reported capability (D1) before anything is
sent to the device, and refuses an incompatible one with an error that names the certificate and the problem. A mismatch
that is left to the firmware shows up as an unexplained rejection, and on a TLS-enforced activation it appears only after
the device is already in CCM.

The check has three properties:

- **It covers the whole chain.** Every certificate in the provisioning chain is checked, by signing digest and by key
  size, not only the leaf. Hardened firmware needs SHA-384 and RSA-3072 or larger throughout, because the firmware
  validates each certificate as it is uploaded (requirement 7).
- **It does not depend on the root being trusted.** The compatibility check runs before the certificate's root is matched
  against the device's trusted-root hashes. Hardened firmware lists those hashes as SHA-384 only, so a root known only by
  an older hash can never match, and without this ordering such a certificate would fail with a generic "no matching
  certificate hash" instead of naming the digest.
- **It runs before the device enters CCM.** The domain certificate is looked up for the device's FQDN suffix and judged
  before the first activation message, including on a TLS-enforced activation. An incompatible pair therefore never starts
  provisioning, and the device is never left in CCM with a credential bound.

A refusal is reported in the provisioning status as an activation failure with the reason.

**One direction only.** A SHA-384 certificate is never rejected, because every generation tested accepts one (A2). Older
firmware also accepts a SHA-256 certificate, so nothing is refused there. The digest used to sign the nonce is a separate
matter, covered in D1.

### D3 - Copy the elliptic-curve device key into the leaf without parsing it

Hardened firmware generates an **ECC-384** key pair, and RPS has to put that public key into a TLS certificate signed by
the RPS root's RSA key. RPS builds certificates with **node-forge**, which cannot read an elliptic-curve public key.

It does not need to. RPS only has to *place* the key in the certificate, never sign with it, so the key can stay opaque.
The firmware already returns it in the exact shape a certificate expects - `AMT_PublicPrivateKeyPair.DERKey` is a
DER-encoded `SubjectPublicKeyInfo`, which *is* the X.509 public-key field - and `forge.pki.certificateToAsn1` will sign
a `cert.tbsCertificate` the caller supplies instead of building its own.

**Decision.** Splice the firmware's DER key into the certificate body as opaque bytes and let node-forge sign around it.
RPS does not interpret the key: the bytes in the certificate are identical to those the firmware returned. RSA device
keys keep the existing direct path.

**Safeguards.** Because the key is placed by position in node-forge's output, which is not a documented interface, two
checks guard it. The key must have the shape of a `SubjectPublicKeyInfo`, otherwise it is rejected and nothing is signed.
And before the key is placed, RPS confirms the position still holds the stand-in key it put there, so a change in
node-forge fails with a clear error instead of producing a bad certificate. The certificate's key identifier is derived
from the device key, not from the stand-in.

### D4 - Pin the Intel DICE **SubCA** as the AMT 22 trust anchor

**Decision.** RPS carries Intel's published **`Intel DICE SubCA CAID:343_1`** certificate (elliptic-curve P-384) as a
trust anchor alongside the existing ODCA anchors, and verifies the DICE chain by the same rules as any other: each
certificate within its validity window, each signed by the next, and the top of the chain matched to an anchor **by
certificate fingerprint** - identity proven cryptographically, never by comparing names. The anchor's fingerprint is
asserted by test so the embedded certificate cannot be substituted unnoticed.

**SubCA rotation policy.** Intel may introduce a new SubCA, for example a different CAID, so the anchor has to be
replaceable without disturbing devices that already work.

- **One shared anchor bundle.** RPS and rpc-go use the same set of SubCA anchors and the same verification rules, so a
  device is genuine to both or to neither. rpc-go needs this because in local orchestration mode it verifies the chain
  itself, with no RPS involved.
- **A default shipped in each release.** The current SubCA is built in and works without configuration.
- **Additional anchors by configuration.** An operator can add a SubCA without a new release. A configured anchor is
  matched by fingerprint like the built-in one.
- **Add before removing.** A new SubCA is added alongside the existing one, and the old one stays until every device
  signed by it has moved, so devices under either keep working.
- **Fingerprint only.** An anchor is identified by its certificate fingerprint, never by name, and the fingerprint of
  each built-in anchor is asserted by test.

**Why the anchor sits at the SubCA and not at the root above it.** Intel publishes two certificates for this hierarchy,
a DCP DICE Global Root CA and the SubCA beneath it. They do not chain to each other: their key identifiers do not
correspond, signature verification of the SubCA against the root's public key fails, and the published root's validity
begins months after the SubCA was issued - the SubCA was signed by a different root key than the one published.
Anchoring at the global root would therefore verify nothing and reject every AMT 22 device. **Anyone "completing" the
bundle by adding the global root will break AMT 22 activation.** The SubCA is not a convenient shortcut; against the
published material it is the only workable anchor - and it is the better posture besides, being an Intel-controlled
anchor scoped to Intel's own enterprise identifier rather than an industry root that would admit any SubCA it ever
signs.

**Why a single anchor is sufficient.** The device presents its chain all the way up to and including the SubCA, so the
anchor appears in the chain itself and matches directly. No intermediate fetching or path building is required.

**rpc-go must validate DICE too.** In local orchestration mode rpc-go is also a TLS client of the AMT firmware, so it
meets the same DICE chain and must verify it by the same rules and against the same SubCA anchor. DICE validation is
therefore needed in rpc-go as well as RPS, and the two should share one anchor and one set of rules so they cannot
disagree about whether a device is genuine.

**What is deliberately not checked.** Extended Key Usage: AMT's activation leaf carries no `serverAuth` usage, so a
conventional purpose check would reject a chain that is otherwise entirely valid. Revocation is also not consulted - the
DICE hierarchy publishes a revocation list covering the on-device levels, but RPS makes no outbound fetch on this path
today.

### D5 - MPS can reissue the **leaf only**, never the root, and only when enabled

AMT 22 needs a larger MPS server certificate than earlier generations, so a deployment already in the field has to change
what MPS serves without breaking the devices that trust it.

**The root cannot move.** The MPS root exists in two places outside MPS, and both are copies of the root, not of the
leaf:

- **On every provisioned device**, in its trusted-root store. RPS installs it with `AddTrustedRootCertificate`
  ([`ciraConfiguration.ts`](https://github.com/device-management-toolkit/rps/blob/19ced53beda95d3207eadcea59c18fdf8baa5af8/src/stateMachines/ciraConfiguration.ts#L194)
  for CIRA, [`tls.ts`](https://github.com/device-management-toolkit/rps/blob/19ced53beda95d3207eadcea59c18fdf8baa5af8/src/stateMachines/tls.ts#L155) for TLS).
- **In the RPS database**, in the stored CIRA configuration (the `mps_root_certificate` column of the `ciraconfigs`
  table, see [`ciraConfigs.ts`](https://github.com/device-management-toolkit/rps/blob/19ced53beda95d3207eadcea59c18fdf8baa5af8/src/data/postgres/tables/ciraConfigs.ts#L65)).
  This is a snapshot taken when the CIRA configuration was created, shared by every device on that profile, and RPS
  installs it on devices it provisions later.

Neither copy is updated when MPS changes. Regenerating the root therefore leaves every provisioned device trusting the
old one, and each device needs re-provisioning. The leaf is never stored on a device: MPS presents it on each connection
and the device checks it against the root it already trusts, so the leaf can be replaced freely.

**Decision.**

| Area | Decision |
| --- | --- |
| MPS root | **Never changes.** Created once, at 3072 with SHA-384. |
| MPS leaf | **Replaceable, but never automatically by default.** MPS reissues the leaf under the existing root on startup only when `mps_cert_reissue_enabled` is `true` and the stored leaf size differs from `mps_cert_key_size`. The root and its key are untouched. |
| Reissue switch | A **boolean, `mps_cert_reissue_enabled`, default `false`.** With `false`, changing `mps_cert_key_size` does not change the leaf MPS serves. |
| Leaf size | A **per-deployment** setting: 2048, 3072 or 4096. The default is 2048. |
| On failure | **Degrade, never regenerate.** If the stored root is missing or unreadable, MPS warns and leaves the certificates alone. |

**Why reissue is opt-in.** Some deployments supply their own certificates and rotate the leaf on their own schedule and
through their own process. MPS replacing that leaf at startup, because a size setting changed, would overwrite a
certificate the operator manages and could break their rotation. The default therefore leaves the stored leaf alone, and
an operator who wants MPS to manage the leaf size turns the switch on.

**What testing showed.** CIRA was tested with a SHA-384 provisioning certificate and a 3072-bit root. These are the leaf
sizes each generation accepted:

| AMT version | Leaf sizes that work |
| --- | --- |
| 22 | 3072, 4096 (2048 is refused) |
| 16, 18, 20, 21 | 2048, 3072, 4096 |
| 12 | 2048, 4096 (3072 fails the TLS handshake) |

A **4096-bit leaf works from AMT 12 to AMT 22**. A fleet with no older generation than AMT 12 can use one endpoint with a
4096-bit leaf. AMT 12 is the exception to a simple "bigger is fine" rule, because it accepts 2048 and 4096 but not 3072.

**What happens at startup.** Both cases follow the same rule, and the only difference is whether a root already exists.

| Deployment | At startup |
| --- | --- |
| **Existing, `mps_cert_reissue_enabled` is `false` (default)** | The stored root and leaf are served unchanged, whatever `mps_cert_key_size` says. If the stored leaf size differs from the setting, MPS logs a warning that names both sizes and says the leaf was not changed, so the difference is visible rather than silent. |
| **Existing, `mps_cert_reissue_enabled` is `true`** | The stored root is reused. If the stored leaf differs from `mps_cert_key_size`, MPS reissues the leaf under that root, in either direction. Devices keep trusting the chain and nothing is re-provisioned. This is the upgrade path for AMT 22: a deployment that first started on the 2048-bit default is moved to a larger leaf by raising the size and enabling the switch. It is also the way back to a 2048-bit leaf for older generations when AMT 22 is not served. |
| **Fresh** | No secret exists, so root and leaf are created together. The root is 3072 whatever the setting; the leaf follows `mps_cert_key_size`. The switch has no effect, because nothing is being replaced. Set the size before first start. |

Operators who rotate the leaf themselves do not need the switch: they replace the stored leaf with one of the size they
want, and MPS serves it.

A fleet that includes AMT 22 together with a generation that needs a 2048-bit leaf cannot be served by one endpoint. That
case is covered in D6.

**Checking what is served.** MPS logs the size of its server certificate and root at startup, and logs the size and cipher
for each CIRA connection and each failed handshake. Confirm the leaf on the wire or in these logs instead of trusting the
configuration, because a firmware failure from a leaf of the wrong size looks like a device problem.

### D6 - Onboarding AMT 22 is a two-sided change, and a mixed fleet needs two MPS endpoints

**Both sides must move together.** Adding AMT 22 to an existing deployment requires a SHA-384 domain profile on the RPS
side **and** an MPS server certificate of 3072 or 4096 bits on the other (`mps_cert_key_size`, applied at MPS startup).
On an existing deployment the size takes effect only with `mps_cert_reissue_enabled` set to `true`, or after the
operator replaces the leaf. Neither is inferred from the device. An estate that does only the first activates its AMT 22 devices and leaves them
without CIRA - provisioned, and unmanageable.

**A single MPS certificate cannot serve a fleet that includes both AMT 11 and AMT 22.** The two ends of the supported
range share no leaf size on the CIRA handshake:

| Generation | MPS server certificate sizes that work |
| --- | --- |
| AMT 11 | **2048 only.** 4096 is not supported |
| AMT 12 | **2048 and 4096.** AMT 12.0.95 rejects a 3072-bit leaf - confirmed on hardware |
| AMT 16, 18, 20, 21 | 2048, 3072 and 4096 |
| AMT 22 | **3072 and 4096.** A 2048-bit leaf is refused under the hardening rules |

One listening endpoint presents one certificate, so no single value of the setting satisfies both AMT 11 and AMT 22.
This cannot be detected or reported during activation: it surfaces only at the CIRA handshake, long after RPS has
finished and reported success.

A fleet **without AMT 11** needs only one endpoint, with a **4096-bit** leaf, which works from AMT 12 to AMT 22. Use 4096
and not 3072 when AMT 12 is present.

**Decision.** A deployment that includes AMT 11 together with AMT 22 runs **MPS with two CIRA endpoints on separate
ports** - one serving a 2048-bit leaf for AMT 11, one serving a 4096-bit leaf for AMT 12 to AMT 22 - and **one CIRA
profile per endpoint**, so each device is configured to connect to the port whose certificate its firmware will accept.
Profile selection is therefore by device generation, and is the operator's decision at enrolment.

Both leaves are issued under the **same MPS root** (D5). The root is what each device installs in its trusted-root
store, so keeping it common means the two endpoints differ only in the leaf they present - and a device moved between
profiles still trusts the anchor it already holds.

---

## 3. Alternatives rejected

| Alternative | Why not |
| --- | --- |
| **A1** - Derive `SigningAlgorithm` from the provisioning certificate alone | Tried. AMT 20.0.5 refused the ACM upgrade with `ReturnValue 3`. The firmware's capability is a second input, and it cannot be inferred from the certificate. |
| **A2** - Refuse a SHA-384 *certificate* on older generations | Tried and **wrong**. AMT 11 and AMT 12 activate with a SHA-384 provisioning certificate, as do AMT 16/18/20, so there is no digest ceiling to enforce. |
| **A3** - One `useSha384` flag for all three digests | The TLS leaf, the provisioning chain and the nonce signature are not one decision - the nonce digest also depends on what the certificate actually is. The tuple names each digest separately even though the hardening bit moves all of them together today. |
| **A4** - Anchor DICE at the DCP global root | It does not sign the SubCA (D4), so every AMT 22 device would be rejected. |
| **A5** - Two full MPS **instances** instead of two ports on one | Reaches much further than the problem: it splits device state, the management API and the UI in two, for a difference that is only in the certificate presented at the handshake. Not rejected outright - see below; it remains a legitimate **customer deployment choice** where the generations are already operated as separate estates. |

**A5 in more detail.** Both options serve two certificates; they differ in how much of the system is duplicated to do
it.

Running two *instances* means duplicating everything behind the endpoint, and the cost is paid by the components around
MPS rather than by MPS itself:

- **The Sample Web UI assumes one MPS.** It is configured with a single MPS address and lists devices from it. With two
  instances a device appears in one or the other, so either the UI learns to merge two sources, or the operator switches
  between two UIs and has to know in advance which one holds a device.
- **Device state splits in two.** Connection status, and any record keyed to the live tunnel, lives with the instance
  the device actually connected to. "Which MPS has this device?" becomes a question somebody has to answer before any
  management action can be routed.
- **Redirection must land on the right instance.** KVM, SOL and storage redirection run over the device's existing CIRA
  tunnel, so a session request is only serviceable by the instance holding it. A load balancer in front of two instances
  cannot distribute these freely.
- **Two of everything operationally** - API endpoints and their authentication, certificate material and secrets,
  monitoring, upgrade and restart windows.
- **A new way to break the root invariant.** Two instances with independent certificate stores can drift onto two
  different MPS roots, which is precisely the estate-wide failure D5 exists to prevent. The two-port design keeps one
  root by construction; two instances keep it only by discipline.

Two ports on one instance avoid all of the above: one device list, one API, one certificate store, one root - and the
only thing that differs is which leaf is presented on which port.

**When A5 is nevertheless the right choice.** Where the old and new generations are already run as separate estates -
different sites, different operators, separate upgrade schedules, or a hard requirement to isolate legacy devices - the
duplication is not an added cost, because it already exists. Treated as a customer decision rather than a product
default.
## 4. Review Comments - Divneil

[ADR Section 1.1](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#11-csme-crypto-hardening-requirements)
I would suggest to rephrase the table into 3 columns for better clarity. One of the examples below.
|AMT22 Changes| DMT Component(s) Impacted | Impact|
| -------- | -------- | -------- |
| TLS Cipher Suite Dropped (TLS_RSA_WITH_AES_128_GCM_SHA256 / TLS_AES_128_GCM_SHA256) | MPS, rpc-go | To be decided??

>> Sudhir : These are the requirements as provided by the AMT22 RCR. Section 1 talks about the requirments and the context and in the Summary I have provided what is for RPS and what is for MPS.

1. There are 2 points here:
  - MPS impact: I believe none
    - AMT is TLS client of MPS, and if AMT stops some ciphers and MPS is changed in response to that, how will the earlier AMT devices function?
    - Does AMT now supports TLS1.3?
  -  rpc-go impact: I believe none
     - rpc-go is TLS client of AMT over LMS. So, the impact needs to be mentioned depending on the TLS version. go does not allow cipher suites modification for TLS1.3. So, if AMT stops some ciphers but still comply to the TLS specification, no impact either.

>> Sudhir: MPS impact is none on functionally. AMT is the TLS client of MPS and AMT 22 now offers TLS 1.3 and 1.2 with AES-256 suites only. From a capture of an AMT 22 ClientHello to MPS: `TLS_AES_256_GCM_SHA384`, `ECDHE_ECDSA_AES256_GCM_SHA384`, `ECDHE_RSA_AES256_GCM_SHA384` and a DHE AES-256 suite. Earlier devices are unaffected because MPS still offers the older suites. rpc-go has no impact: it is a TLS client of AMT over LMS and Go does not let us restrict TLS 1.3 suites. The MPS cipher list is for compliance only.

2. MPS generates AMT22 and previous version compatible leaf certificates. Doesn't AMT support SNI to distinguish between correct endpoints rather than exposing 2 ports?

>> AMT does not support SNI

3. OK.

4. RSA keysize should be specified as RSA3072. Do you mean that provisioning certificate should be bumped up to use RSA3072/SHA384 combination otherwise AMT22 will reject the ACM provisioning? Currently D2 checks only the hash algorithm, not the key size.

>> Sudhir: Yes. Requirement 7 means every certificate in the provisioning chain is checked for key size and signing algorithm as it is uploaded, so RSA-3072 or larger with SHA-384 is needed. RPS currently checks only the digest of the leaf, not the key size or the rest of the chain (see D2).

5.  Is a correlation being established between the provisioning certificate crypto and nonce signing? It reads as if customers need 2 provisioning certificates, RSA2048/SHA256 and RSA3072/SHA384. Doesn't one RSA3072/SHA384 provisioning certificate work? Its RSA3072 key could sign the nonce over SHA256 for earlier AMT versions.

>> Sudhir: One SHA-384 provisioning certificate is enough. We tested an RSA-4096 / SHA-384 chain: older firmware worked with a SHA-256 nonce signature (`SigningAlgorithm` 2), and AMT 22 with a SHA-384 nonce (`SigningAlgorithm` 3). An RSA-3072 leaf is untested. The table shows the results.

6. Maps to point 4.

7. This impacts the provisioning certificate so maps to point 4.

8. This either looks like leaf certificate or provisioning certificate. Pls clarify. Also, does this ADR local rpc-go functionality?

>> Sudhir: This is neither the leaf nor the provisioning certificate digest. It is the hash algorithm for the local HECI configuration entry point that rpc-go's local activation uses. This ADR covers the RPS and MPS flow and only adds the capability read and forwarding to rpc-go. SHA-384 handling in rpc-go's local activation is not changed here.

9. Looks Duplicate of point 4. What is primary driver?

>> Sudhir: Not a duplicate. Point 9 is the digest of the TLS leaf the device accepts, which is the certificate RPS creates for the device. Point 4 is the provisioning certificate digest and `SigningAlgorithm`. The primary drivers are points 2 and 9.

[ADR Section 1.2](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#12-dice-support)
- Pls do specify that the scope of DICE is only to check if a genuine Intel platform is getting provisioned.
- Is there more to it?

>> Sudhir: Agreed. The scope of DICE is only to check that a genuine Intel platform is being provisioned. §1.2 now says so. **[the §1.2 text still needs that sentence]**


[ADR Section 1.3](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#13-firmware-reporting-the-csme-hardening)
Pls state that this is a capability discovery of the AMT firmware and not a security obligation on the software layer, so, that the configuration criteria is met as per the firmware expectation. A misconfiguration gets rejected by AMT firmware, so, downgrading crypto capabilities cannot be performed by the software components driven configuration.

Also, if the firmware upgrades of older platforms modifies this capability it could potentially breaks the existing systems, so, pls make sure that this could happen or not. A speculation brings uncertainity to the deployment

>> Sudhir: Agreed, this is capability discovery by the firmware and not a security obligation on the software. A misconfiguration is rejected by the firmware, so software cannot downgrade crypto. If a firmware upgrade changes the capability, RPS follows the reported value at the next activation. The only gap is an older rpc-go on an upgraded older platform, which reports nothing. D1 covers it.

[Section 2 D1](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#d1---crypto-policy-is-data-keyed-on-a-firmware-reported-capability-not-a-code-path)
- Referring A3, the table is missing nonce sha. Also, if the AMT is clubbing the decision together, why is DMT choosing not to?

>> Sudhir: The table now includes the nonce digest. DMT resolves it separately because the firmware does not combine them: AMT 20.0.5 accepts a SHA-384 certificate chain but refuses a SHA-384 nonce signature, and AMT 16, 18, 20 and 21 work with a SHA-384 chain and a SHA-256 nonce. Hardened firmware needs both SHA-384.


- Is 802.1x authentication in scope?
>> Sudhir : Not in scope for this requirement.

[Section 2 D2](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#d2---refuse-an-incompatible-provisioning-certificate-before-the-acm-request-is-sent)
- Pls remove the rejected content and republish (tagged: "Improvement - reject earlier")
- If the content is to check the validity of the provisioning certificate, full chain needs to be parsed. Only checking the pfx certificate misaligns with AMT22 requirement of complete chain of higher crypto

>> Sudhir: Removed, and D2 is rewritten to describe the check as implemented.

[Section 2 D3](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#d3---copy-the-elliptic-curve-device-key-into-the-leaf-without-parsing-it)
- Pls move away for manually patching the undocumented way of supporting ecdsa with node-forge.

>> Sudhir: node-forge has no ECC support, so there is no supported way to put an ECC key into a certificate with it. The device's key is already a complete SubjectPublicKeyInfo from AMT, so RPS carries it into the certificate unchanged. No cryptography is hand-written: the hash and RSA signature are still node-forge's. It is three small methods, used only when node-forge's RSA parse fails, so older devices are unaffected. Checks:
> - The device key must parse as a SubjectPublicKeyInfo, otherwise it is rejected and nothing is signed.
> - Before overwriting the field that holds the key, the code confirms it still holds the stand-in key it placed there. If node-forge's layout changes, signing fails with a clear error.
>
> Replacing this needs a maintained certificate library such as `@peculiar/x509` or `pkijs`. Node's built-in `crypto` can parse certificates but cannot create them. That is a larger change and can be taken separately.

[Section 2 D4](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#d4---pin-the-intel-dice-subca-as-the-amt-22-trust-anchor)
- Is there a plan to support with rpc-go?
- Pls add the plan to provision and rotate subCA

>> Sudhir: rpc-go: yes, rpc-go also needs to implement DICE validation in local orchestration mode, using the same SubCA anchor and rules as RPS. D4 now says so. SubCA provisioning and rotation: D4 now has a rotation policy. The current SubCA ships in each release, an operator can add another by configuration, and a new one is added alongside the old before the old is removed. RPS and rpc-go share the same anchors and rules.

[Section 2 D6](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support#d6---onboarding-amt-22-is-a-two-sided-change-and-a-mixed-fleet-needs-two-mps-endpoints)
- Pls refer earlier comment of exploring SNI usage

>> Sudhir: See point 2.

## Ganesh Feedback - 11/3

I’ve suggested simpler titles below, but I’ll leave the final wording to you. Now that we have a lot more clarity on what needs to be done, I think the ADR would be easier to read if it focused on the key decisions and important context, following the approach in the other recent ADRs, with implementation details in a separate document.

I also suggest reordering the decisions. The MPS root and leaf certificate change, currently D6, is the biggest MPS change and should be introduced first as D1. The current D1 would then become D2, with the remaining decisions renumbered in the same order.

## D1 - rpc-go sends AMT's `WeakAlgorithmsRemoved` bit to RPS, which selects the crypto settings

The decision text should explain the flow directly: rpc-go reads AMT's `WeakAlgorithmsRemoved` bit through HECI and sends it to RPS as `weakAlgorithmsRemoved`. RPS uses it to choose the crypto settings.

I suggest replacing the existing tuple table with this simpler comparison:

| Item | `weakAlgorithmsRemoved: true` | `weakAlgorithmsRemoved: false` |
| --- | --- | --- |
| AMT TLS certificate | &bull; Key: ECC-384 (`KeyAlgorithm=1`, `KeyLength=384`).<br>&bull; Hash: SHA-384. | &bull; Key: RSA-2048 (`KeyAlgorithm=0`, `KeyLength=2048`).<br>&bull; Hash: SHA-256. |
| Provisioning certificate chain | &bull; Key: RSA-3072+.<br>&bull; Hash: SHA-384. | &bull; Key: RSA-2048+.<br>&bull; Hash: SHA-256 or SHA-384. |
| Activation nonce signature | &bull; Hash: SHA-384.<br>&bull; `SigningAlgorithm=3`. | &bull; Hash: SHA-256.<br>&bull; `SigningAlgorithm=2`, including with a SHA-384 provisioning certificate. |
| 802.1X key pair and signature policy | &bull; Key: ECC-384 (`KeyAlgorithm=1`, `KeyLength=384`).<br>&bull; Hash: SHA-384. | &bull; Key: RSA-2048 (`KeyAlgorithm=0`, `KeyLength=2048`).<br>&bull; Hash: SHA-256. |

RPS uses its public/private key-pair generation class for the AMT TLS certificate used in E2E-TLS and for wired and Wi-Fi 802.1X. Each use should apply the `weakAlgorithmsRemoved` setting sent by rpc-go. EA itself is unchanged. Focused tests should verify the selected key settings are used and that the generated 802.1X public key is sent to EA; a full 802.1X flow test is not needed.

Please avoid calling the settings "hardened" and "legacy," since those labels may become misleading as crypto requirements change.

## D2 - In RPS, check the provisioning certificate before moving the device to CCM

In RPS, the provisioning certificate is selected using the device's DNS suffix, and its certificate-chain hashes are compared with the hashes reported by AMT. There are two paths, and only the TLS-enforced path needs to change:

- **Regular ACM path (non-TLS):** The certificate is selected and checked before activation. This is the existing path; no changes are needed, and it should remain unaffected.
- **TLS-enforced path:** RPS first activates the device to CCM, sets up TLS, and switches ports, then gets the provisioning certificate for the ACM upgrade. Where feasible, the new provisioning-certificate crypto-compatibility check should happen before the initial move to CCM, so an incompatible certificate is caught earlier.

## D3 - Node-forge dependency: ECC not supported limitation

Node's built-in `crypto` supports ECC. Please check whether it can handle the AMT key for this change; if so, this decision may not be needed. Prefer Node crypto in the new implementation where possible, with the longer-term goal of removing the node-forge dependency.

## D4 - Add DICE trust for AMT 22 while retaining ODCA trust for earlier AMT version

AMT is the TLS server and RPS is the TLS client. To establish end-to-end TLS, RPS must verify AMT's certificate chain, using the ODCA trust anchor for earlier AMT generations and DICE for AMT 22. I don't yet understand how the AMT 22 DICE chain is structured: how many certificates AMT presents and where the DICE certificate sits in the chain. The current description still feels vague. If you already know of relevant AMT SDK documentation or internal notes, I'd be glad to review them. I'll look for them as well and provide feedback after reviewing.

The SubCA rotation, configuration, and fingerprint details seem outside this decision; move them to implementation documentation or remove them if they are not needed.


## D5 - Reissue the MPS leaf without changing the root

AMT 22 requires RSA-3072 or larger keys throughout the MPS server certificate chain. For our chain, that means both the root and leaf. An existing deployment should be able to update the leaf MPS serves to meet this requirement without recreating the root.

The table captures everything we need. Just two questions/changes:

- What does “Degrade, never regenerate” mean in practice? For an existing deployment, if required stored certificate material is missing or unreadable, MPS should fail startup with a clear error rather than continue without it or regenerate it. Fresh installations can still generate their certificates.
- With the major release adding NVL support, change the default MPS leaf key size in the table from RSA-2048 to RSA-3072.

The larger follow-up is to rotate the leaf certificate without restarting MPS. Once that is supported, I don't expect customers to use this startup-time reissue path.

Also, we need to document these as part of our breaking changes doc from v2 to v3 of MPS: 
- After a leaf rotation, add that hey need to create a new CIRA profile and link it to a new profile or exisiting profile. 
- The purpose of mps_cert_reissue_enabled and the implications

I like that you added why reissue is opt-in: customers own their deployments, and should not be forced to change or replace customer-managed certificates.

## D6 - One CIRA port for AMT 12-22 vs. two ports to retain AMT 11

- **Deprecate AMT 11 (preferred):** Support AMT 12 through AMT 22 on one CIRA port with an RSA-4096 / SHA-384 MPS leaf. State clearly that AMT 11 is no longer supported.
- **Retain AMT 11:** Configure two CIRA ports on MPS, with a separate profile for each port: an RSA-2048 leaf for AMT 11 and an RSA-4096 / SHA-384 leaf for AMT 12-22.

For AMT 12-22, keep the MPS root at RSA-3072 / SHA-384 and set `minVersion` to `TLSv1.2`. The current [MPS cipher configuration](https://github.com/device-management-toolkit/mps/blob/main/src/utils/certificates.ts#L68) uses the strong cipher list for TLS 1.2 and TLS 1.3, which does not include the cipher AMT 12 needs. Add a `legacy_compatible_ciphers` setting to `mps_tls_config`, defaulting to `true`. When enabled, append `AES128-GCM-SHA256` to the cipher list so AMT 12 can connect. Keep this weakest cipher at the end of the list:

```text
TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:AES128-GCM-SHA256
```

D1 addresses the RSA leaf key-size requirement: AMT 12 test notes say AMT 12 rejects an RSA-3072 MPS leaf and accepts RSA-4096. Separately, the MPS cipher configuration must include `AES128-GCM-SHA256` for AMT 12. Both changes are required for AMT 12 compatibility.