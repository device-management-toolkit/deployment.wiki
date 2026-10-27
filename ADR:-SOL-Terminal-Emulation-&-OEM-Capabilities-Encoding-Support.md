*Note: the links and images in this document may point to external sources. Please review them before opening.*

# ADR: SOL Terminal Emulation & OEM Capabilities Encoding Support

## Status

**Proposed**

## Context

Serial-over-LAN (SOL) redirection on Intel vPro and ISM platforms transmits console text and terminal control sequences between the remote target's firmware/operating system and the management console. Currently, `ui-toolkit` acts as the intermediary processor between the redirection WebSocket stream and the terminal display component (`xterm.js`), which is consumed by frontend component libraries (`ui-toolkit-angular`, `ui-toolkit-react`) and applications (`sample-web-ui`, `console`).

As tracked in [[ui-toolkit Issue #1855](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1855)](https://github.com/device-management-toolkit/ui-toolkit/issues/1855) and [[ui-toolkit Issue #1768](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1768)](https://github.com/device-management-toolkit/ui-toolkit/issues/1768), character corruption occurs under two primary operational scenarios:

1. **Chunk-Boundary Multi-Byte Fragmentation:** Network packets and WebSocket frames fragment multi-byte UTF-8 sequences (2 to 4 bytes). If an incoming frame cuts off mid-character, standard stateless decoders treat trailing bytes as illegal sequences, emitting `\uFFFD` replacement symbols.

2. **Terminal Emulation and Character Set Mismatches:** Legacy BIOS POST and configuration setup utilities output single-byte extended ASCII (Code Page 437) to render menus, dialog boundaries, and drop shadows (e.g., `0xDA`, `0xC4`, `0xBF`). When parsed as UTF-8, these single bytes violate UTF-8 leading-byte rules, corrupting screen layout ([[Console Issue #530](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fconsole%2Fissues%2F530)](https://github.com/device-management-toolkit/console/issues/530)).

### Spike Test Findings: Automatic OEM Detection Not Demonstrated

While the Intel CSME/AMT Redirection specification describes a **2nd Byte of OEM Capabilities (Terminal Emulation)** intended to indicate the expected terminal type (1 = VT52, 2 = VT100+, 3 = VT-UTF8, 4 = PC-ANSI), **empirical testing across three physical test devices (spanning Intel vPro and ISM platforms) did not demonstrate automatic OEM detection on any of them**. 

In practice, the redirection channel negotiation packets returned from the tested devices did not supply actionable, reliable terminal emulation capability descriptors. As a result, **automatic OEM terminal detection cannot be treated as an available capability**, and the system architecture must not rely on hardware capability handshakes to establish the correct terminal emulation mode.

### Prior Art & Validation from MeshCommander

The test findings directly validate the engineering choices made in MeshCommander (`amtterminal.js`):

* **Mandatory Manual Selection:** MeshCommander relied exclusively on user-selected terminal mode toggles (VT100, PC-ANSI, VT-UTF8) precisely because real-world firmware across device generations does not reliably broadcast terminal capability flags, and devices transition character sets mid-session during the boot lifecycle (e.g., CP437 during BIOS setup to UTF-8 in operating system loaders).
* **Chunk Fragmentation Gap in MeshCommander:** While MeshCommander confirmed the necessity of manual mode switching, it relied on manual byte loops rather than modern streaming Web APIs (`TextDecoder` with `{ stream: true }`), leaving multi-byte split-chunk edge cases unaddressed.

---

## Decision Drivers

* **Spike Objectives ([[Issue #1855](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1855)](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)):** Define an end-to-end decoding and sequence translation flow for Intel vPro and ISM devices that fixes multi-byte chunk corruption while preserving legacy BIOS display rendering.

* **Account for Hardware Reality:** Base the architecture on empirical test results showing that automatic OEM capability detection is **not demonstrated** on tested hardware, avoiding unverified protocol dependencies.

* **Operator-Driven Control with Safe Defaults:** Default the terminal display to `VT-UTF8` (the modern standard for operating systems and UEFI consoles) while providing a real-time UI dropdown for operators to switch to `PC-ANSI` when accessing BIOS setup screens.

* **Preserve Component Boundaries:** Keep decoding logic inside `TerminalDataProcessor` in `ui-toolkit` so downstream consumers (`ui-toolkit-angular`, `ui-toolkit-react`, `sample-web-ui`) remain clean wrappers.

* **Avoid Screen Distortion in Legacy BIOS:** Ensure DOS-style box-drawing characters in BIOS setup menus render correctly as crisp Unicode lines instead of broken question marks or replacement symbols.

* **Handle Network Chunks Safely:** Ensure trailing bytes cut across network packets do not crash the decoder or leak memory.

* **Phased Delivery Strategy:** Focus the initial pull request strictly on `TerminalDataProcessor` decoder strategies and public mode/reset APIs, decoupling display decoding from wire handshake changes and keyboard input mappings.

---

## Decisions

### D1 — Decouple Character Decoding from Terminal Sequence Emulation

`TerminalDataProcessor` in `ui-toolkit` will manage both a stateful byte decoder and an emulation profile based on the active terminal mode.

#### Mode 1: VT-UTF8 (Default Mode)

* **Problem Solved:** UTF-8 characters require 1 to 4 bytes. When network frames cut off midway through a multi-byte character, standard stateless decoders treat trailing bytes as invalid, emitting `\uFFFD` replacement symbols.

* **Stream Decoding Implementation:** Employs a stateful stream decoder using native Web APIs:

```typescript
this.decoder = new TextDecoder('utf-8', { fatal: false });
const text = this.decoder.decode(incomingChunk, { stream: true });
```

Setting `{ stream: true }` instructs `TextDecoder` to hold incomplete 1- to 3-byte sequences in memory across chunk boundaries and automatically prepend them to the next incoming chunk.

* **Sequence Behavior:** Standard ANSI/ECMA-48 escape codes pass directly to `xterm.js`. Upstream keyboard mapping for function key **F8** (`<ESC>Oq`) is handled in the upstream keyboard layer.

#### Mode 2: PC-ANSI / CP437 (Legacy BIOS Mode)

* **Problem Solved:** Legacy BIOS setup utilities (Aptio, Phoenix, Insyde) output IBM Code Page 437 (DOS character set). Single bytes between `0x80` and `0xFF` represent box borders, corners, and blocks. Treating them as UTF-8 causes illegal-sequence decoding failures ([[Console Issue #530](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fconsole%2Fissues%2F530)](https://github.com/device-management-toolkit/console/issues/530)).

* **Character Mapping Implementation:** Bytes are processed single-byte without UTF-8 parsing:

  * Standard ASCII (`0x00`–`0x7F`): Emitted as standard characters.

  * Extended High-ASCII (`0x80`–`0xFF`): Mapped directly to Unicode box-drawing characters using a static 128-entry lookup table before passing strings to `xterm.js`:

    * `0xDA` -> `┌` (`\u250C`), `0xBF` -> `┐` (`\u2510`)

    * `0xC0` -> `└` (`\u2514`), `0xD9` -> `┘` (`\u2518`)

    * `0xC4` -> `─` (`\u2500`), `0xB3` -> `│` (`\u2502`)

    * `0xC5` -> `┼` (`\u253C`), `0xCD` -> `═` (`\u2550`)

    * `0xBA` -> `║` (`\u2551`), `0xDB` -> `█` (`\u2588`)

* **Sequence Behavior:** PC-ANSI color attributes (`<ESC>[3Xm`, `<ESC>[4Xm`) and standard cursor movements pass through directly to `xterm.js`.

#### Mode 3: VT52 (Serial Mode)

* **Problem Solved:** VT52 uses compact 2-byte escape codes (like `<ESC>A` instead of ANSI `<ESC>[A`) and character-offset cursor coordinates (`<ESC>Y<row><col>`). Because `xterm.js` expects ANSI/ECMA-48 sequences, raw VT52 streams produce corrupt output.

* **Translation Implementation:** Bytes are decoded as standard 7-bit ASCII (`byte & 0x7F`). `TerminalDataProcessor` intercepts VT52 commands and converts them to ANSI equivalents before forwarding to `xterm.js`:

  * `<ESC>A` (Up) -> `<ESC>[A`

  * `<ESC>B` (Down) -> `<ESC>[B`

  * `<ESC>C` (Right) -> `<ESC>[C`

  * `<ESC>D` (Left) -> `<ESC>[D`

  * `<ESC>H` (Home) -> `<ESC>[H`

  * `<ESC>J` (Erase Screen) -> `<ESC>[J`

  * `<ESC>K` (Erase Line) -> `<ESC>[K`

  * `<ESC>Y<row><col>` (Jump) -> `<ESC>[{row - 31};{col - 31}H`

#### Mode 4: VT100+ (Legacy Mode)

* **Compatibility Scope:** Retained for backward compatibility with older firmware (Intel CSME < 14.0).

* **Behavior:** Operates as standard ANSI/VT100 with function keys F5–F14. On modern platforms (CSME >= 14.0), it logs a deprecation warning and runs standard ANSI handling.

---

### D2 — Dynamic UI Configuration and Selection (Operator-Driven with VT-UTF8 Default)

Because empirical testing demonstrated that automatic OEM capability detection is **not available or functional across tested vPro and ISM devices**, terminal emulation cannot be auto-negotiated. The architecture adopts an operator-driven selection model patterned after MeshCommander's proven approach:

#### Part 1: Default Selection Baseline

* **Standard Default (`VT-UTF8`):** Sessions initialize unconditionally to `SolTerminalType.VTUTF8`. This ensures seamless, non-breaking support for modern Linux distributions, Windows console redirection, and UEFI shell environments out-of-the-box.
* **No Unverified Protocol Dependencies:** No blocking dependencies are placed on redirection packet capability inspection or MPS backend state.

#### Part 2: Operator Override Dropdown (MeshCommander Model)

* **Toolbar Placement:** Exposed as a compact `<select>` or dropdown component in the SOL header/action bar across consumer applications (`sample-web-ui` and `console`), situated next to terminal power and connection indicators.
* **Selectable Modes:**
  * `VT-UTF8` — "Modern OS / UEFI Shell (Default)"
  * `PC-ANSI` — "Legacy BIOS Setup Menus (CP437 Box-Drawing)"
  * `VT52` — "Basic Monochrome Serial"
  * `VT100+` — "Legacy (< CSME 14)"
* **User Workflow:** When an administrator opens a remote console session and enters the BIOS setup utility, observing corrupted box borders, they toggle the dropdown to `PC-ANSI` to instantly restore clean box lines. Once the machine boots into the OS, they toggle back to `VT-UTF8`.

#### Part 3: Non-Destructive Runtime Switching

* **Zero Socket Disruption:** Toggling the dropdown invokes `terminalDataProcessor.setTerminalType(selectedType)` dynamically without dropping, restarting, or re-authenticating the underlying WebSocket or TCP redirector connection.
* **Safe Buffer Reset:** Switching modes calls internal `.reset()`, clearing any pending 1- to 3-byte partial character caches to prevent byte pollution between modes while preserving existing text already rendered in `xterm.js`.

---

## Implementation & Technical Specifications

### Strongly Typed Terminal Enumeration (`ui-toolkit`)

```typescript
export enum SolTerminalType {
  VT52 = 1,
  VT100Plus = 2, // Deprecated in Intel CSME >= 14.0
  VTUTF8 = 3,
  PCANSI = 4
}
```

### Buffer Lifecycle Controls & Memory Safety

* **Hard 3-Byte Buffer Ceiling:** Incomplete UTF-8 fragments stored across chunks cannot exceed 3 bytes. If a buffer reaches 4 bytes without resolving a valid sequence, the processor flushes `\uFFFD`, discards the invalid sequence, and clears the cache.

* **Deterministic Session Reset (`reset()`):** `TerminalDataProcessor` exposes an explicit `.reset()` method invoked whenever the SOL WebSocket disconnects, reconnects, or when the operator changes the terminal emulation mode in the UI.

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

To minimize pull request complexity and deliver working fixes incrementally, the implementation is structured into focused phases:

### Phase 1: Core Decoder Strategies & Public Mode APIs (`ui-toolkit`) — *Current POC PR Scope*
* **Target:** `TerminalDataProcessor` refactor (building on PR #1800).
* **Deliverables:**
  1. Add `SolTerminalType` enum.
  2. Implement stateful `TextDecoder` streaming (`{ stream: true }`) for VT-UTF8.
  3. Implement CP437 single-byte high-ASCII lookup map for PC-ANSI.
  4. Implement VT52 2-byte escape translator.
  5. Enforce 3-byte cache ceiling and `.reset()` lifecycle method.
  6. Expose public `setTerminalType(type: SolTerminalType)` and `reset()` APIs on the processor.
* **Test Scope:** Unit tests with mocked chunks validating split UTF-8 bytes, CP437 box drawing, and mode switching.

### Phase 2: Wrapper & Application UI Integration — *Follow-up PRs*
* **Target:** `ui-toolkit-angular`, `ui-toolkit-react`, `sample-web-ui`, and `console`.
* **Deliverables:**
  1. Expose `terminalType` `@Input()` / prop and change event emitters on wrapper components.
  2. Add dropdown selector in SOL header toolbar with `VT-UTF8` as the default selection.
  3. Wire selection changes directly to `terminalDataProcessor.setTerminalType()` for real-time switching.

### Phase 3: Upstream Keystroke Translation — *Follow-up PR*
* **Target:** Keyboard event handler in `ui-toolkit`.
* **Deliverables:**
  1. Translate arrow keys to VT52 escape codes (`<ESC>A`–`<ESC>D`) when VT52 is active.
  2. Map function key F8 to OEM pre-boot sequence (`<ESC>Oq`).

### Phase 4 (Optional / Exploratory): Re-evaluate OEM Detection Capabilities
* **Target:** `AMTRedirector`.
* **Scope:** Conduct further research if future platform generations or firmware versions demonstrate reliable OEM capability transmission during the SOL handshake.

---

## References

* [[ui-toolkit Issue #1855: Spike: Investigate SOL Character Decoding](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1855)](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)

* [[ui-toolkit Issue #1768: Root Terminal Character Display Issue](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1768)](https://github.com/device-management-toolkit/ui-toolkit/issues/1768)

* [[ui-toolkit PR #1800: UTF-8 Decoding Proof of Concept](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fpull%2F1800)](https://github.com/device-management-toolkit/ui-toolkit/pull/1800)

* [[sample-web-ui PR #3510: Sample Web UI Integration POC](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fsample-web-ui%2Fpull%2F3510)](https://github.com/device-management-toolkit/sample-web-ui/pull/3510)

* [[Console Issue #530: BIOS Screen Distortion](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fconsole%2Fissues%2F530)](https://github.com/device-management-toolkit/console/issues/530)

* [MeshCommander Terminal Implementation (`amtterminal.js`)](https://github.com/Ylianst/MeshCommander)

* [[ADR AMT22 Support Reference](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fdeployment%2Fwiki%2FADR-AMT22-support)](https://github.com/device-management-toolkit/deployment/wiki/ADR-AMT22-support)