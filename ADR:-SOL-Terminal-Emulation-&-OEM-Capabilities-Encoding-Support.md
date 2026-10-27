## Status

**Proposed**

## Context

Serial-over-LAN (SOL) redirection on Intel vPro and ISM platforms transmits console text and terminal control sequences between the remote target's firmware/operating system and the management console. Currently, `ui-toolkit` acts as the intermediary processor between the redirection WebSocket stream and the terminal display component (`xterm.js`), which is consumed by frontend component libraries (`ui-toolkit-angular`, `ui-toolkit-react`) and applications (`sample-web-ui`, `console`).

As tracked in [ui-toolkit Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855) and [ui-toolkit Issue #1768](https://github.com/device-management-toolkit/ui-toolkit/issues/1768), character corruption occurs under two primary operational scenarios:

1. **Chunk-Boundary Multi-Byte Fragmentation:** Network packets and WebSocket frames fragment multi-byte UTF-8 sequences (2 to 4 bytes). If an incoming frame cuts off mid-character, standard stateless decoders treat trailing bytes as illegal sequences, emitting replacement symbols.

2. **Terminal Emulation and Character Set Mismatches:** Legacy BIOS POST and configuration setup utilities output single-byte extended ASCII (Code Page 437) to render menus, dialog boundaries, and drop shadows (e.g., `0xDA`, `0xC4`, `0xBF`). When parsed as UTF-8, these single bytes violate UTF-8 leading-byte rules, corrupting screen layout ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)).

### Spike Test Findings: Handshake Observation on Hardware

While the Intel CSME/AMT Redirection documentation notes OEM capability structures intended to indicate terminal configurations, empirical inspection on hardware revealed the following:

* **Inspection of 0x11 Reply:** The POC inspected the OEM payload in the successful Start Redirection Session Reply (`0x11`). Three physical test devices (spanning Intel vPro and ISM platforms) returned a zero-length payload. (Note: The existing codebase processes `0x21` as the serial-settings reply).
* **Unverified Interpretation:** The proposed terminal-type field location and interpretation require formal specification verification before being considered for automatic selection.
* **Conclusion:** Automatic OEM terminal detection cannot be treated as an available or verified capability. The system architecture must not rely on hardware capability handshakes to establish the correct terminal emulation mode.

### Prior Art from MeshCommander

MeshCommander demonstrates the usefulness of operator-selectable terminal modes. This implementation uses native streaming UTF-8 decoding to handle fragmented multibyte input. No comparative claim about MeshCommander’s fragmentation correctness is made.

---

## Decision Drivers

* **Spike Objectives ([Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)):** Define an end-to-end decoding and sequence translation flow for Intel vPro and ISM devices that fixes multi-byte chunk corruption while preserving legacy BIOS display rendering.

* **Account for Hardware Reality:** Base the architecture on empirical test results showing empty OEM payloads on tested hardware, avoiding unverified protocol dependencies.

* **Explicit Operator Selection with Safe Default:** Default to UTF-8 and offer explicit PC-ANSI / CP437 selection before connection and during an active session, reapplying the selection across reconnects while the SOL page remains open.

* **Preserve Component Boundaries:** Keep decoding logic inside `TerminalDataProcessor` in `ui-toolkit` so downstream consumers (`ui-toolkit-angular`, `ui-toolkit-react`, `sample-web-ui`) remain clean wrappers.

* **Avoid Screen Distortion in Legacy BIOS:** Ensure DOS-style box-drawing characters in BIOS setup menus render correctly as crisp Unicode lines instead of broken question marks or replacement symbols.

* **Standard Memory Safety:** Rely on Web API native streaming bounds for incomplete UTF-8 input, ensuring trailing bytes do not leak across sessions.

* **Phased Delivery Strategy:** Focus the initial pull request strictly on `TerminalDataProcessor` decoder strategies and public mode/reset APIs, separating downstream UI integration and upstream keyboard handling.

---

## Decisions

### D1 — Decouple Character Decoding from Terminal Sequence Emulation

`TerminalDataProcessor` in `ui-toolkit` will manage both a stateful byte decoder and an emulation profile based on the active terminal mode.

#### Mode 1: VT-UTF8 (Default Mode)

* **Problem Solved:** UTF-8 characters require 1 to 4 bytes. When network frames cut off midway through a multi-byte character, standard stateless decoders treat trailing bytes as invalid, emitting replacement symbols.

* **Stream Decoding Implementation:** Employs native streaming UTF-8 decoding:

```typescript
this.decoder = new TextDecoder('utf-8', { fatal: false });
const text = this.decoder.decode(incomingChunk, { stream: true });
```

Setting `{ stream: true }` instructs `TextDecoder` to buffer incomplete trailing bytes across chunk boundaries and automatically combine them with the next incoming chunk.

* **Sequence Behavior:** Standard ANSI/ECMA-48 escape codes pass directly to `xterm.js`. Upstream keyboard mapping (such as function key F8) is deferred as future work.

#### Mode 2: PC-ANSI / CP437 (Legacy BIOS Mode)

* **Problem Solved:** Legacy BIOS setup utilities (Aptio, Phoenix, Insyde) output IBM Code Page 437 (DOS character set). Single bytes between `0x80` and `0xFF` represent box borders, corners, and blocks. Treating them as UTF-8 causes illegal-sequence decoding failures ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)).

* **Character Mapping Implementation:** Bytes are processed single-byte without UTF-8 parsing:

  * Standard ASCII (`0x00`–`0x7F`): Emitted as standard characters.

  * Extended High-ASCII (`0x80`–`0xFF`): Mapped directly to Unicode box-drawing characters using a static 128-entry lookup table before passing strings to `xterm.js`:

    * `0xDA` -> `┌` (`\u250C`), `0xBF` -> `┐` (`\u2510`)

    * `0xC0` -> `└` (`\u2514`), `0xD9` -> `┘` (`\u2518`)

    * `0xC4` -> `─` (`\u2500`), `0xB3` -> `│` (`\u2502`)

    * `0xC5` -> `┼` (`\u253C`), `0xCD` -> `═` (`\u2550`)

    * `0xBA` -> `║` (`\u2551`), `0xDB` -> `█` (`\u2588`)

* **Sequence Behavior:** PC-ANSI color attributes (`<ESC>[3Xm`, `<ESC>[4Xm`) and standard cursor movements pass through directly to `xterm.js`.

#### Mode 3: VT52 (Serial Mode — Incoming Translation Subset)

* **Problem Solved:** VT52 uses compact 2-byte escape codes (like `<ESC>A` instead of ANSI `<ESC>[A`) and character-offset cursor coordinates (`<ESC>Y<row><col>`). Because `xterm.js` expects ANSI/ECMA-48 sequences, raw VT52 streams produce corrupt output.

* **Translation Implementation:** Bytes are decoded as standard 7-bit ASCII (`byte & 0x7F`). `TerminalDataProcessor` intercepts an implemented incoming translation subset of VT52 commands and converts them to ANSI equivalents before forwarding to `xterm.js`:

  * `<ESC>A` (Up) -> `<ESC>[A`

  * `<ESC>B` (Down) -> `<ESC>[B`

  * `<ESC>C` (Right) -> `<ESC>[C`

  * `<ESC>D` (Left) -> `<ESC>[D`

  * `<ESC>H` (Home) -> `<ESC>[H`

  * `<ESC>J` (Erase Screen) -> `<ESC>[J`

  * `<ESC>K` (Erase Line) -> `<ESC>[K`

  * `<ESC>Y<row><col>` (Jump) -> `<ESC>[{row - 31};{col - 31}H`

* **Upstream Status:** Upstream keyboard arrow translation for VT52 is deferred as future work.

#### Mode 4: VT100+ (Legacy Mode — Basic Pass-Through)

* **Compatibility Scope:** Retained as basic legacy pass-through without firmware-specific warnings or extended function-key mappings (deferred as future work).

---

### D2 — Dynamic UI Configuration and Selection

The initial implementation defaults to UTF-8 and offers explicit PC-ANSI / CP437 selection before connection and during an active session. The selected mode is reapplied across reconnects while the SOL page remains open. Automatic mode selection is deferred until a reliable, documented device configuration source is verified. No database is required for this behavior.

#### Toolbar Presentation & Switching Mechanics

* **Toolbar Placement:** Exposed as a dropdown in the SOL header/action bar across consumer applications (`sample-web-ui` and `console`), situated next to terminal power and connection indicators.

* **Selectable Modes:**
  * `VT-UTF8` — "Modern OS / UEFI Shell (Default)"
  * `PC-ANSI` — "Legacy BIOS Setup Menus (CP437 Box-Drawing)"
  * `VT52` — "Basic Monochrome Serial"
  * `VT100+` — "Legacy Pass-Through"

* **Non-Destructive Switching:** Toggling the dropdown invokes `terminalDataProcessor.setTerminalType(selectedType)` dynamically without dropping, restarting, or re-authenticating the underlying WebSocket or TCP redirector connection.

#### Switching Limitations & Redraw Mechanics

* **Forward-Only Processing:** Mode changes affect subsequent received bytes only. They do not reconstruct an already-rendered screen or request a target redraw. The target host must send fresh output. Changing mode does not intentionally disconnect the session.
* **Decoder Reset vs. Screen Clear:** Calling `.reset()` discards pending partial decoding state; it does not clear visible lines already rendered in `xterm.js`.

---

## Implementation & Technical Specifications

### Strongly Typed Terminal Enumeration (`ui-toolkit`)

```typescript
export enum SolTerminalType {
  VT52 = 1,
  VT100Plus = 2,
  VTUTF8 = 3,
  PCANSI = 4
}
```

### Buffer Lifecycle Controls & Memory Safety

* **Native Streaming Bounds:** Use native streaming UTF-8 decoding (`TextDecoder` with `{ stream: true }`). Pending incomplete UTF-8 input is naturally bounded to at most three bytes by the decoder’s state machine. Malformed input follows standard nonfatal Web API replacement behavior (which may emit one or more replacement characters depending on the invalid byte sequence).
* **Deterministic Session Reset (`reset()`):** `TerminalDataProcessor` exposes an explicit `.reset()` method invoked whenever the SOL WebSocket disconnects, reconnects, or when the operator changes the terminal emulation mode. Reset discards pending input without emitting it into the next session or mode.

---

## POC Results & Validation Status

The viability of this architecture was validated through a targeted Proof of Concept with the following outcomes:

### 1. Automated Validation
* **Unit & Component Tests:** 52 focused core tests passed in `ui-toolkit` and 44 SOL-page tests passed in consumer suites.
* **Build Integrity:** Lint checks and both Sample Web UI build configurations compiled and passed successfully.

### 2. Hardware Observations
* **OEM Payload Reality:** The OEM payload in the Start Redirection Session Reply (`0x11`) was inspected across three physical test rigs (spanning Intel vPro and ISM devices) and returned an empty (zero-length) payload.
* **Implication:** Demonstrates that hardware auto-negotiation cannot be assumed and confirms the necessity of operator-driven selection.

### 3. Items Requiring Live Validation
The following operational scenarios remain to be validated on live targets during upcoming hardware test cycles:
* Visual correctness of BIOS setup screens under the selected `PC-ANSI` encoding across multiple BIOS vendors (Aptio, Phoenix, Insyde).
* Target boot transitions (behavior when the machine transitions from BIOS POST to OS bootloader while SOL remains connected).
* Upstream keyboard behavior and interactive navigation.
* Long-running session stability across repeated network reconnects.

### 4. Delivery Status
* **Current Delivery:** Local POC changes validated via tarball package integration—not a published multi-package release.
* **Bottom Line:** Retain the streaming decoder, CP437 mapping, reset APIs, and manual selector. Revise the ADR so automatic detection is an unverified follow-up, not a capability the current design or POC has demonstrated.

---

## Architecture Flow

```
┌────────────────────────────────────────────────────────┐
│               Consumer UI / Sample Web UI              │
│     [ Emulation Selector: VT-UTF8 | PC-ANSI | VT52 ]   │
│                (Defaults to VT-UTF8)                   │
└──────────────────────────┬─────────────────────────────┘
                           │ (Operator Selection)
┌──────────────────────────▼─────────────────────────────┐
│       ui-toolkit-angular / ui-toolkit-react Wrappers   │
└──────────────────────────┬─────────────────────────────┘
                           │ setTerminalType(type)
┌──────────────────────────▼─────────────────────────────┐
│                 ui-toolkit Core                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │             TerminalDataProcessor                │  │
│  │                                                  │  │
│  │   Incoming Chunks ──► [ Stateful Stream Buffer ] │  │
│  │                                │                 │  │
│  │                     Active Emulation Mode        │  │
│  │            ┌───────────────────┼───────────────┐ │  │
│  │            ▼                   ▼               ▼ │  │
│  │       [ VT-UTF8 ]        [ PC-ANSI ]       [ VT52 ]││
│  │     TextDecoder Stream  CP437 Table Map   ANSI Trans││
│  └────────────┬───────────────────┬───────────────┬─┘  │
└───────────────┼───────────────────┼───────────────┼────┘
                ▼                   ▼               ▼
    ┌───────────────────────────────────────────────────┐
    │              xterm.js Terminal Display            │
    └───────────────────────────────────────────────────┘
```

---

## Phased Pull Request & Release Plan

### Phase 1: Core Decoder Strategies & Public Mode APIs (`ui-toolkit`) — *Current POC PR Scope*

* **Target:** `TerminalDataProcessor` refactor (building on PR #1800).
* **Deliverables:**
  1. Add `SolTerminalType` enum.
  2. Implement native `TextDecoder` streaming (`{ stream: true }`) for VT-UTF8.
  3. Implement CP437 single-byte high-ASCII lookup map for PC-ANSI.
  4. Implement VT52 incoming translation subset.
  5. Enforce bounded native state and `.reset()` lifecycle method.
  6. Expose public `setTerminalType(type: SolTerminalType)` and `reset()` APIs on the processor.
* **Test Scope:** Automated tests validating split UTF-8 bytes, CP437 box drawing, and mode switching.

### Phase 2: Wrapper & Application UI Integration — *Follow-up PRs*

* **Target:** `ui-toolkit-angular`, `ui-toolkit-react`, `sample-web-ui`, and `console`.
* **Deliverables:**
  1. Expose `terminalType` `@Input()` / prop and change event emitters on wrapper components.
  2. Add dropdown selector in SOL header toolbar with `VT-UTF8` as the default selection, persisting mode across reconnects while the page remains open.
  3. Wire selection changes directly to `terminalDataProcessor.setTerminalType()`.

### Phase 3: Upstream Keystroke Translation — *Future Work*

* **Target:** Keyboard event handler in `ui-toolkit`.
* **Deliverables:**
  1. Translate arrow keys to VT52 escape codes (`<ESC>A`–`<ESC>D`) when VT52 is active.
  2. Map function key F8 to OEM pre-boot sequence (`<ESC>Oq`).
  3. Map VT100+ function keys.

### Phase 4 (Unverified Follow-up): Re-evaluate Automatic OEM Detection

* **Target:** `AMTRedirector`.
* **Scope:** Specification verification and testing to determine whether any future firmware version or platform profile exposes a verified, non-empty OEM configuration source.

---

## References

* [ui-toolkit Issue #1855: Spike: Investigate SOL Character Decoding](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)
* [ui-toolkit Issue #1768: Root Terminal Character Display Issue](https://github.com/device-management-toolkit/ui-toolkit/issues/1768)
* [ui-toolkit PR #1800: UTF-8 Decoding Proof of Concept](https://github.com/device-management-toolkit/ui-toolkit/pull/1800)
* [sample-web-ui PR #3510: Sample Web UI Integration POC](https://github.com/device-management-toolkit/sample-web-ui/pull/3510)
* [Console Issue #530: BIOS Screen Distortion](https://github.com/device-management-toolkit/console/issues/530)
* [MeshCommander Terminal Implementation (`amtterminal.js`)](https://github.com/Ylianst/MeshCommander)
