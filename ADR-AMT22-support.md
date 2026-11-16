# ADR: Intel AMT 22 support in RPS, MPS and RPC-GO

Date: 2026-11-16

## Status: Accepted

## 1. Context and requirements

### 1.1 CSME crypto-hardening requirements

AMT 22 (Nova Lake) enforces CSME crypto-hardening that disallows use of AES-128, SHA-256, RSA-2K and ECC-256 as described
here [Transport Layer Security](https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/default.htm?turl=WordDocuments%2Ftransportlayersecurity.htm) and also list the same here:

- AES128-CTS-HMAC-SHA1-96 and TLS_RSA_WITH_AES_128_GCM_SHA256 will no longer be supported for use by Intel AMT TLS but can still be used for 802.1x.
- Root Certificate Authorities that use SHA256 for provisioning will be removed.
- Support for secp256r1 (ECC256) TLS named group for key exchange will end. Still allowed for 802.1x for interoporability
- Certificates using SHA256 will not be allowed to serve as TLS server certificate, CIRA root or client certificate, WS-event root or as a certificate received during a TLS/CIRA/WS-event session. It will also not be possible to generate a pkcs10 request with SHA256.
- Certificates that use 2K keys will not be allowed to serve as TLS server certificate, CIRA root or client certificate, WS-event root or as a certificate received during a TLS/CIRA/ WS-event session. It will also not be possible to generate 2K key pairs.
- It will not be possible to use SHA256/2k keys in the following WS-MAN provisioning commands: IPS_HostBasedSetupService.Setup, IPS_HostBasedSetup.UpgradeClientToAdmin, IPS_HostBasedSetup.AddNextCertInChain.
- It will not be possible to use SHA256 in the Intel MEI command CFG_StartConfigurationHBased.
- The Intel MEI command CFG_StartConfiguration is no longer available. In addition, initiating PKI remote configuration from MEBX is no longer supported.

### 1.2 DICE support

AMT 22 no longer presents a firmware TLS certificate issued under Intel's **OnDie CA (ODCA)**. It presents a **DICE** chain instead - a device-identity hierarchy rooted in the chipset, whose lower levels are created on the part itself and whose serials are scoped to the firmware version.

The process for [Verifying the ODCA Certificate Chain](https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/default.htm?turl=WordDocuments%2FODCA.htm) changes for AMT 22 in one step, the root the chain must reach:

- For AMT 21 and earlier, the chain must reach the Intel ODCA Root CA.
- For Nova Lake and later, Intel's guidance is to verify against the DICE certificate [Intel_DICE_SubCA_CAID343_1_001.cer](<https://tsci.intel.com/content/DICE/certs/Intel_DICE_SubCA_CAID343_1_001.cer>), which the DCP DICE Global Root CA issues. The trust anchor DMT uses is set in D4.

**How the AMT 22 chain is structured.** AMT presents 7 certificates, leaf first. It does not send the root. With the root,
the chain has 8 certificates (confirmed by the CSME team).

| # | Certificate | Role |
| --- | --- | --- |
| 0 | `AMT RCFG` | The AMT activation certificate |
| 1 | `CSME NVL SVN 01 AMT CA` | CSME CA for AMT |
| 2 | `CSME NVL SVN 01 Kernel CA` | CSME kernel CA |
| 3 | `Intel DICE SubCA CAID:343_1 CSME NVL IDevID` | Device identity (IDevID) CA |
| 4, 5 | `Intel DICE SubCA CAID:343_1 CSME NVL_D ...` | DICE intermediate CAs. `_D` marks a debug chain, `_P` a production chain (confirmed by the CSME team) |
| 6 | `Intel DICE SubCA CAID:343_1` | The top certificate AMT sends, issued by the DCP root |
| - | `DCP DICE Global Root CA` | The root. Not sent, the verifier holds it |

The DICE certificates are 3 to 6. Earlier AMT generations use an ODCA chain, which ends at the Intel ODCA root. This chain was
captured from a pre-production device. A production chain should have the same shape with `_P` in the names, but none has been
tested yet.

**Roots.** The verifier must obtain the root from Intel, because anyone can create a self-signed certificate that claims to
be Intel's (confirmed by the CSME team). Intel publishes the DCP DICE Global Root CA in two editions: the release edition
signs production hardware, and the debug edition signs pre-production hardware. The top certificate AMT sends has the same
name in both hierarchies, so its name does not show which one it belongs to.

**ODCA production check.** Intel's ODCA process requires the 4th certificate to be a production ROM CA. That check does not
apply to a DICE chain. The CSME team will define the DICE equivalent with the factory CA changes.

The scope of DICE for DMT is limited to verifying that an authentic Intel platform is being configured. It does not cover any other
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

**Capability, not version**. Bit 4 is a capability report, not a version number. A firmware update can bring the hardening to an older platform, which still reads AMT 11 or 16 while only this bit changes. The policy that uses it is in D1.

**SHA-384 nonce verification has no bit**. The firmware does not report whether host-based setup can verify a SHA-384 nonce signature, and the generations differ: AMT 20.0.5 returns PT_STATUS_INVALID_PT_MODE for SigningAlgorithm = 3, while AMT 21 and AMT 22 accept it. Bit 4 is still enough to decide. Firmware that reports it requires SHA-384, and firmware that does not accepts a SHA-256 nonce signature on every generation from AMT 11 upward. The nonce digest is independent of the digest of the provisioning certificate, so signing the nonce with SHA-256 when bit 4 is not set loses nothing.

> Note: This is not a security obligation on the software layer. The firmware reports what it requires, and the software configures to match. The firmware rejects a configuration that does not meet its requirements, so the software cannot downgrade the crypto. If a firmware update changes the reported capability, the software follows the new value at the next activation.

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

> Note: 1-4 and 6 are RPS; 5 is MPS. In local orchestration mode rpc-go also verifies the AMT certificate chain, so requirement 6 applies to rpc-go as well (D4).

```mermaid
flowchart LR
  subgraph device["Managed device"]
    CSME["CSME / AMT firmware<br/>holds the device key and the DICE chain"]
    RPC["rpc-go<br/>host agent"]
  end

  subgraph cloud["Management stack"]
    RPS["RPS<br/>activation and TLS configuration<br/>embeds the ODCA and DICE trust anchors (req 6)"]
    MPS["MPS<br/>CIRA endpoint"]
    DB[("DB / Vault<br/>profiles, domain PFX, MPS certificates")]
  end

  MPS <-- "0 - at startup: root and leaf<br/>(RSA-3072 or RSA-4096 leaf for req 5)" --> DB
  CSME -- "1 - HECI: WeakAlgorithmsRemoved bit 4" --> RPC
  RPC -- "2 - activation payload carries the capability" --> RPS
  DB -- "3 - profile, SHA-384 provisioning PFX" --> RPS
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

### D1 - rpc-go sends AMT's `WeakAlgorithmsRemoved` bit to RPS, which selects the crypto settings

rpc-go reads AMT's `WeakAlgorithmsRemoved` bit (bit 4 of the change-enabled response, §1.3) through HECI during
activation and sends it to RPS in the activation payload as `weakAlgorithmsRemoved`. RPS uses it to choose the crypto
settings, whatever the AMT version, so a platform that gained the weak-algorithm removal through a firmware update is
handled correctly. Only a real boolean counts as a report.

| Item | `weakAlgorithmsRemoved: true` | `weakAlgorithmsRemoved: false` |
| --- | --- | --- |
| AMT TLS certificate | Key: ECC-384 (`KeyAlgorithm=1`, `KeyLength=384`); Hash: SHA-384 | Key: RSA-2048 (`KeyAlgorithm=0`, `KeyLength=2048`); Hash: SHA-256 |
| Root certificate RPS creates | Key: RSA-3072 (`rsaKeySize=3072`) | Key: RSA-2048 (`rsaKeySize=2048`) |
| Provisioning certificate chain | Key: RSA-3072+; Hash: SHA-384 | Key: RSA-2048+; Hash: SHA-256 or SHA-384 |
| Provisioning certificate digest accepted | Hash: SHA-384 only (`requiresSha384ProvisioningCert=true`) | Hash: SHA-256 or SHA-384 (`requiresSha384ProvisioningCert=false`) |
| Activation nonce signature | Hash: SHA-384 (`SigningAlgorithm=3`) | Hash: SHA-256 (`SigningAlgorithm=2`), including with a SHA-384 provisioning certificate |
| 802.1X key pair and signature policy | Key: ECC-384 (`KeyAlgorithm=1`, `KeyLength=384`); Hash: SHA-384 | Key: RSA-2048 (`KeyAlgorithm=0`, `KeyLength=2048`); Hash: SHA-256 |

The hashes in the table are independent. The hash of the AMT TLS certificate depends only on the firmware. The hash of the provisioning certificate chain is fixed by the uploaded certificate. The hash of the activation nonce signature is what RPS signs during ACM activation. For example, AMT 20.0.5 accepts a SHA-384 provisioning certificate but refuses a SHA-384 activation nonce signature.

**Where the settings apply.** RPS uses its public/private key-pair generation class for the AMT TLS certificate used in
E2E-TLS and for wired and Wi-Fi 802.1X. Each use applies the `weakAlgorithmsRemoved` value sent by rpc-go. EA itself is
unchanged.

**Tests.** Focused tests verify that the selected key settings are used and that the generated 802.1X public key is sent
to EA. A full 802.1X flow test is not needed.

**A missing field falls back to the AMT version.** When the field is absent, as with an rpc-go that predates it, RPS
treats AMT 22 or later as `true` and everything else as `false`. An AMT 22 device on an older rpc-go therefore still gets
the right certificates. The remaining gap is a platform below AMT 22 that has the weak-algorithm removal through a firmware
update and an older rpc-go. It reports nothing, gets the `false` settings, and fails the `Put AMT_TLSCredentialContext`
bind with `HTTP 500 / AMT-STATUS 1`. The firmware's response does not name the cause. That case needs rpc-go to ship
before, or with, RPS.

### D2 - In RPS, check the provisioning certificate before moving the device to CCM

RPS selects the provisioning certificate using the device's DNS suffix, and compares the hashes of its certificate chain with the hashes reported by AMT. Before the device is moved to CCM, RPS also judges that certificate against the device's reported capability (D1), and refuses an incompatible one with an error that names the certificate and the problem.

There are two activation paths, and only the TLS-enforced path changes:

| Path | Flow | Change |
| --- | --- | --- |
| Regular ACM (non-TLS) | RPS selects the certificate and checks it before activation. | None. This is the existing path and stays unaffected. |
| TLS-enforced | RPS activates the device to CCM, sets up TLS, switches ports, then gets the provisioning certificate for the ACM upgrade. | The new compatibility check runs before the initial move to CCM, so an incompatible certificate is caught earlier. |

The check has two properties:

- **It covers the whole chain.** Every certificate in the provisioning chain is checked, by signing digest and by key size, not only the leaf. When `weakAlgorithmsRemoved` is `true`, the firmware needs SHA-384 and RSA-3072 or larger throughout, because it validates each certificate as it is uploaded (requirement 7).
- **It does not depend on the root being trusted.** The compatibility check runs before the certificate's root is matched against the device's trusted-root hashes. With `weakAlgorithmsRemoved` `true`, the firmware lists those hashes as SHA-384 only, so a root known only by an older hash can never match. Without this ordering such a certificate would fail with a generic "no matching certificate hash" and not name the digest.

A refusal is reported in the provisioning status as an activation failure with the reason.


### D3 - Use Node crypto for the ECC device key, with node-forge only for certificate encoding

When `weakAlgorithmsRemoved` is `true`, AMT generates an **ECC-384** key pair, and RPS has to put that public key into the
device's TLS certificate. That certificate is signed by the **root CA** the device trusts: the MPS root.
The root's key is RSA (D1, D5). RPS builds certificates with **node-forge**, which
cannot read an elliptic-curve public key.

Node's built-in `crypto` can read and validate the firmware's key and sign with the root's key, but it cannot build a
certificate. node-forge can build one, but it cannot read the key.

**Decision.** RPS builds the certificate body field by field in the order RFC 5280 defines, with the key validated by
`node:crypto` and node-forge used only to encode names, dates and extensions, and signs it with `node:crypto`. RSA device
keys keep the existing path.

**Safeguards.** A key that is not a valid elliptic-curve `SubjectPublicKeyInfo` is rejected and nothing is signed. A test
builds the same certificate with node-forge for an RSA key and requires identical bytes, so a change in node-forge or a
mistake in the layout fails the build.

**Alternative considered: keep node-forge for signing.** Put the firmware's key into the certificate node-forge builds, and
let node-forge sign it. Rejected: node-forge can only sign with an RSA key, so if the MPS root ever becomes an
elliptic-curve key, node-forge could not sign the device certificate. `node:crypto` signs with either key type. The
approach also depended on the field order of an undocumented node-forge function.

### D4 - Add DICE trust for AMT 22 while retaining ODCA trust for earlier AMT versions

AMT is the TLS server and RPS is the TLS client. To establish end-to-end TLS, RPS must verify AMT's certificate chain, using the ODCA trust anchor for earlier AMT generations and DICE for AMT 22.

RPS verifies the AMT 22 chain (§1.2) against Intel's `DCP DICE Global Root CA` (release edition), which is
embedded in RPS and taken from Intel, never from the device. The rules are the same as for ODCA: each certificate is within
its validity window, each is signed by the next, and the top certificate is signed by the trust anchor. Names are never
used as proof.

**Why the root and not the SubCA.** Intel's guidance names the SubCA file, but the SubCA has the same name in the release and
the debug hierarchies (§1.2), so neither its name nor a file fingerprint can tell them apart. The root that signs it can.

**Pre-production hardware.** The debug edition of the DCP root signs pre-production AMT 22 devices. RPS trusts it only
through a debug configuration, which is turned off by default. Each acceptance through it logs a warning.

**rpc-go.** In local orchestration mode rpc-go is the TLS client, so it verifies the same chain with the same rules and
the same anchors.

### D5 - MPS can reissue the **leaf only**, never the root, and only when enabled

AMT 22 requires RSA-3072 or larger keys throughout the MPS server certificate chain, which for our chain means both the root and the leaf. An existing deployment should be able to update the leaf that MPS serves without recreating the root.

**The root cannot move**. Copies of the MPS root are held outside MPS, and none of them is updated when MPS changes:

- **On every provisioned device**, in its trusted-root store.
- **In RPS**, in the stored CIRA configuration. It is a snapshot taken when the configuration was created, it is shared by every device on that profile, and RPS installs it on devices it provisions later.

Regenerating the root would leave every provisioned device trusting the old one, so each device would need re-provisioning. The leaf is never stored on a device. MPS presents it on each connection and the device checks it against the root it already trusts, so the leaf can be replaced freely.

**Decision.**

| Area | Decision |
| --- | --- |
| MPS root | **Never changes.** Created once, at 3072 with SHA-384. |
| MPS leaf | **Replaceable, but never automatically by default.** MPS reissues the leaf under the existing root on startup only when `mps_cert_reissue_enabled` is `true` and the stored leaf size differs from `mps_cert_key_size`. The root and its key are untouched. |
| Reissue switch | A **boolean, `mps_cert_reissue_enabled`, default `false`.** With `false`, changing `mps_cert_key_size` does not change the leaf MPS serves. |
| Leaf size | A **per-deployment** setting: 2048, 3072 or 4096. The default is **4096**, the one size that works from AMT 12 to AMT 22 (D6). Set 2048 only for a deployment that does not serve AMT 22. |
| On failure | **Fail startup, never regenerate, wherever MPS can tell that the deployment already exists.** If the stored certificate material is unreadable, or the secret was soft-deleted, MPS fails startup with a clear error rather than continue or regenerate. A secret that is absent altogether, including one removed by a permanent delete in the secret store, cannot be told apart from a first start. MPS then treats it as a fresh installation and generates the certificates. Protect the secret from permanent deletion with the secret store's access policy, and keep a backup. |

**Why reissue is opt-in.** Some deployments supply their own certificates and rotate the leaf through their own process.
Replacing that leaf at startup because a size setting changed would overwrite a certificate the operator manages. The
default therefore leaves the stored leaf alone. An operator who rotates the leaf does not need the switch: they replace
the stored leaf with one of the size they want, and MPS serves it. An operator who wants MPS to manage the size turns the
switch on.

**What testing showed.** CIRA was tested with a SHA-384 provisioning certificate and a 3072-bit root. These are the leaf
sizes each generation accepted:

| AMT version | Leaf sizes that work |
| --- | --- |
| 22 | 3072, 4096 (2048 is refused) |
| 16, 18, 20, 21 | 2048, 3072, 4096 |
| 12 | 2048, 4096 (3072 fails the TLS handshake) |

A **4096-bit leaf works from AMT 12 to AMT 22**, so a fleet with nothing older than AMT 12 can use one endpoint with a
4096-bit leaf. A fleet that includes AMT 22 together with a generation that needs a 2048-bit leaf cannot be served by one
endpoint, see D6.

**At startup**

- **Existing deployment, switch `false` (default).** The stored root and leaf are served unchanged, whatever
  `mps_cert_key_size` says. If the stored leaf size differs from the setting, MPS logs a warning that names both sizes
  and says the leaf was not changed.
- **Existing deployment, switch `true`.** The stored root is reused. If the stored leaf differs from `mps_cert_key_size`,
  MPS reissues the leaf under that root, in either direction. Devices keep trusting the chain and nothing is
  re-provisioned. This moves a deployment that started with a 2048-bit leaf up to a larger leaf for AMT 22, and back
  to 2048 for older generations when AMT 22 is not served.
- **Fresh deployment.** No secret exists, so root and leaf are created together. The root is 3072 whatever the setting,
  and the leaf follows `mps_cert_key_size`. The switch has no effect. Set the size before first start.

**Checking what is served.** MPS logs the size of its server certificate and root at startup, and the size and cipher for
each CIRA connection and each failed handshake. Confirm the leaf from these logs or on the wire, because a firmware
failure from a leaf of the wrong size looks like a device problem.

**Follow-ups**

- **Rotate the leaf without restarting MPS.** This is the larger follow-up. Once it is supported, the startup reissue path is not expected to be used.
- **Document in the MPS v2 to v3 breaking-changes document:**
  - After a leaf rotation, create a new CIRA profile and link it to a new or an existing profile.
  - The purpose of `mps_cert_reissue_enabled` and its implications.

### D6 - One CIRA port for AMT 12-22 vs. two ports to retain AMT 11

**Decision.** Deprecate AMT 11. MPS supports AMT 12 through AMT 22 on one CIRA port with an RSA-4096 / SHA-384 leaf. AMT 11 is no longer supported with this change.

**Not chosen: retain AMT 11.** This would configure two CIRA ports on MPS, with a separate profile for each port: an RSA-2048 leaf for AMT 11 and an RSA-4096 / SHA-384 leaf for AMT 12-22.

For AMT 12-22, keep the MPS root at RSA-3072 / SHA-384 and set `minVersion` to `TLSv1.2`. The current [MPS cipher configuration](https://github.com/device-management-toolkit/mps/blob/main/src/utils/certificates.ts#L68) uses the strong cipher list for TLS 1.2 and TLS 1.3, which does not include the cipher AMT 12 needs. Add a `legacy_compatible_ciphers` setting to `mps_tls_config`, defaulting to `true`. When enabled, append `AES128-GCM-SHA256` to the cipher list so AMT 12 can connect. Keep this weakest cipher at the end of the list:

```text
TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:AES128-GCM-SHA256
```

D5 addresses the RSA leaf key-size requirement: testing showed AMT 12 rejects an RSA-3072 MPS leaf and accepts RSA-4096. Separately, the MPS cipher configuration must include `AES128-GCM-SHA256` for AMT 12. Both changes are required for AMT 12 compatibility.

---

## 3. Alternatives rejected

| Alternative | Why not |
| --- | --- |
| **A1** - Derive `SigningAlgorithm` from the provisioning certificate alone | Tried. AMT 20.0.5 refused the ACM upgrade with `ReturnValue 3`. The firmware's capability is a second input, and it cannot be inferred from the certificate. |
| **A2** - Refuse a SHA-384 *certificate* on older generations | Tried and **wrong**. AMT 11 and AMT 12 activate with a SHA-384 provisioning certificate, as do AMT 16/18/20, so there is no digest ceiling to enforce. |
| **A3** - One `useSha384` flag for all three digests | The TLS leaf, the provisioning chain and the nonce signature are not one decision - the nonce digest also depends on what the certificate actually is. The tuple names each digest separately even though the hardening bit moves all of them together today. |
| **A4* - Two full MPS **instances** instead of two ports on one | Reaches much further than the problem: it splits device state, the management API and the UI in two, for a difference that is only in the certificate presented at the handshake. Not rejected outright - see below; it remains a legitimate **customer deployment choice** where the generations are already operated as separate estates. |
