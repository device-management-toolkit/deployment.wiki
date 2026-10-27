## Status

**Proposed**

## Context

Serial-over-LAN (SOL) redirection on Intel vPro and ISM platforms transmits console text and terminal control sequences between the remote target's firmware/operating system and the management console. Currently, `ui-toolkit` acts as the intermediary processor between the redirection WebSocket stream and the terminal display component (`xterm.js`), which is consumed by frontend component libraries (`ui-toolkit-angular`, `ui-toolkit-react`) and applications (`sample-web-ui`, `console`).

As tracked in [[ui-toolkit Issue #1855](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1855)](https://github.com/device-management-toolkit/ui-toolkit/issues/1855) and [[ui-toolkit Issue #1768](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1768)](https://github.com/device-management-toolkit/ui-toolkit/issues/1768), character corruption occurs under two primary operational scenarios:

1. **Chunk-Boundary Multi-Byte Fragmentation:** Network packets and WebSocket frames fragment multi-byte UTF-8 sequences (2 to 4 bytes). If an incoming frame cuts off mid-character, standard stateless decoders treat trailing bytes as illegal sequences, emitting `\uFFFD` replacement symbols.

2. **Terminal Emulation and Character Set Mismatches:** Legacy BIOS POST and configuration setup utilities output single-byte extended ASCII (Code Page 437) to render menus, dialog boundaries, and drop shadows (e.g., `0xDA`, `0xC4`, `0xBF`). When parsed as UTF-8, these single bytes violate UTF-8 leading-byte rules, corrupting screen layout ([[Console Issue #530](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fconsole%2Fissues%2F530)](https://github.com/device-management-toolkit/console/issues/530)).

### Spike Test Findings: Handshake Inspection & OEM Detection

The POC inspected the OEM payload in the successful Start Redirection Session Reply (`0x11`). Three tested physical devices (spanning Intel vPro and ISM platforms) returned a zero-length payload. Existing redirection code handles `0x21` as the serial-settings reply. The proposed terminal-type field location and interpretation require specification verification before being used for automatic selection. 

Because automatic OEM detection was not demonstrated on any of the three tested devices, automatic terminal mode selection is deferred until a reliable, documented device configuration source is verified.

### Prior Art from MeshCommander

MeshCommander demonstrates the usefulness of operator-selectable terminal modes. This implementation uses native streaming UTF-8 decoding to handle fragmented multibyte input. No comparative claim about MeshCommander’s fragmentation correctness is made.

---

## Decision Drivers

* **Spike Objectives ([[Issue #1855](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1855)](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)):** Define an end-to-end decoding and sequence translation flow for Intel vPro and ISM devices that fixes multi-byte chunk corruption while preserving legacy BIOS display rendering.

* **Targeted Emulation Scope:** Focus exclusively on the two required modes in production environments: `VT-UTF8` (standard OS/UEFI) and `PC-ANSI / CP437` (legacy BIOS setup screens). Legacy VT52 and VT100+ profiles are out of scope.

* **Explicit Operator Selection with Persistent Session State:** Default to `VT-UTF8` and provide explicit `PC-ANSI / CP437` selection before connection and during an active session. Reapply the selected mode across reconnects while the SOL page remains open, without requiring database persistence.

* **Preserve Component Boundaries:** Keep decoding logic inside `TerminalDataProcessor` in `ui-toolkit` so downstream consumers (`ui-toolkit-angular`, `ui-toolkit-react`, `sample-web-ui`) remain clean wrappers.

* **Native Streaming Memory Safety:** Leverage native Web API streaming decoders to eliminate custom buffer-caching algorithms and ensure memory safety.

---

## Decisions

### D1 — Decouple Character Decoding from Terminal Sequence Emulation

`TerminalDataProcessor` in `ui-toolkit` will manage both a stateful byte decoder and an emulation profile based on the active terminal mode:

#### Mode 1: VT-UTF8 (Default Mode)

* **Problem Solved:** UTF-8 characters require 1 to 4 bytes. When network frames cut off midway through a multi-byte character, standard stateless decoders treat trailing bytes as invalid, emitting replacement symbols.

* **Stream Decoding Implementation:** Employs native streaming UTF-8 decoding:

```typescript
this.decoder = new TextDecoder('utf-8', { fatal: false });
const text = this.decoder.decode(incomingChunk, { stream: true });
```

* **Memory Safety & Buffering:** Pending incomplete UTF-8 input is bounded to at most three bytes by the decoder’s internal state machine. Malformed input follows standard nonfatal Web API replacement behavior (which may emit replacement characters depending on the invalid byte sequence). Reset discards pending input without emitting it into the next session or mode.

* **Sequence Behavior:** Standard ANSI/ECMA-48 escape codes pass directly to `xterm.js`. Upstream keyboard mapping (such as OEM function key F8 mapping) is marked as future work, not implemented behavior.

#### Mode 2: PC-ANSI / CP437 (Legacy BIOS Mode)

* **Problem Solved:** Legacy BIOS setup utilities (Aptio, Phoenix, Insyde) output IBM Code Page 437 (DOS character set). Single bytes between `0x80` and `0xFF` represent box borders, corners, and blocks. Treating them as UTF-8 causes illegal-sequence decoding failures ([[Console Issue #530](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fconsole%2Fissues%2F530)](https://github.com/device-management-toolkit/console/issues/530)).

* **Character Mapping Implementation:** Bytes are processed single-byte without UTF-8 parsing:

  * Standard ASCII (`0x00`–`0x7F`): Emitted as standard characters.

  * Extended High-ASCII (`0x80`–`0xFF`): Mapped directly to Unicode box-drawing characters using a static lookup table before passing strings to `xterm.js`:

    * `0xDA` -> `┌` (`\u250C`), `0xBF` -> `┐` (`\u2510`)

    * `0xC0` -> `└` (`\u2514`), `0xD9` -> `┘` (`\u2518`)

    * `0xC4` -> `─` (`\u2500`), `0xB3` -> `│` (`\u2502`)

    * `0xC5` -> `┼` (`\u253C`), `0xCD` -> `═` (`\u2550`)

    * `0xBA` -> `║` (`\u2551`), `0xDB` -> `█` (`\u2588`)

* **Sequence Behavior:** PC-ANSI color attributes (`<ESC>[3Xm`, `<ESC>[4Xm`) and standard cursor movements pass through directly to `xterm.js`.

---

### D2 — Dynamic UI Configuration and Selection

The initial implementation defaults to UTF-8 and offers explicit PC-ANSI / CP437 selection before connection and during an active session. The selected mode is reapplied across reconnects while the SOL page remains open. Automatic mode selection is deferred until a reliable, documented device configuration source is verified. No database is required for this behavior.

#### Part 1: Operator Selection Control

* **Toolbar Placement:** Exposed as a compact selection control in the SOL header/action bar across consumer applications (`sample-web-ui` and `console`), situated adjacent to terminal power and connection indicators.

* **Available Modes:**

  * `VT-UTF8` — "Modern OS / UEFI Shell (Default)"

  * `PC-ANSI` — "Legacy BIOS Setup Menus (CP437 Box-Drawing)"

#### Part 2: Non-Destructive Runtime Switching

* **Zero Socket Disruption:** Changing mode does not intentionally disconnect or restart the session. Toggling the selection invokes `terminalDataProcessor.setTerminalType(selectedType)` dynamically.

* **Decoder Reset vs. Screen Clear:** Calling `setTerminalType()` triggers `.reset()`, which discards partial decoding state so that leftover bytes do not leak into the new mode. It does not clear visible lines already rendered in `xterm.js`.

* **Switching Limitations & Redraw Mechanics:** Mode changes affect subsequent received bytes only. They do not reconstruct an already-rendered screen or request a target redraw. The target system must send fresh output (e.g., navigating to another BIOS page or pressing an arrow key).

---

## Implementation & Technical Specifications

### Strongly Typed Terminal Enumeration (`ui-toolkit`)

```typescript
export enum SolTerminalType {
  VTUTF8 = 1,
  PCANSI = 2
}
```

### Buffer Lifecycle Controls & Memory Safety

* **Bounded State Machine:** Native `TextDecoder` streaming ensures pending multi-byte fragments are restricted to at most three bytes. No manual unbounded byte cache is maintained.

* **Deterministic Session Reset (`reset()`):** `TerminalDataProcessor` exposes an explicit `.reset()` method invoked whenever the SOL WebSocket disconnects, reconnects, or when the operator changes the terminal mode in the UI. Reset cleanly discards pending input without emitting it into the next session.

---

## Architecture Flow

```
┌────────────────────────────────────────────────────────┐
│               Consumer UI / Sample Web UI              │
│       [ Emulation Selector: VT-UTF8 | PC-ANSI ]        │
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
│  │   Incoming Chunks ──► [ Native Stream Decoder ]  │  │
│  │                                │                 │  │
│  │                     Active Emulation Mode        │  │
│  │                     ┌──────────┴──────────┐      │  │
│  │                     ▼                     ▼      │  │
│  │                [ VT-UTF8 ]           [ PC-ANSI ] │  │
│  │             TextDecoder Stream     CP437 Map     │  │
│  └─────────────────────┬─────────────────────┬──────┘  │
└────────────────────────┼─────────────────────┼─────────┘
                         ▼                     ▼
             ┌─────────────────────────────────────┐
             │       xterm.js Terminal Display     │
             └─────────────────────────────────────┘
```

---

## POC Results & Validation Status

### Automated Validation
* **Core Unit Tests:** 52 focused core tests passed in `ui-toolkit`.
* **Consumer UI Tests:** 44 SOL-page tests passed in UI wrapper test suites.
* **Build & Lint Integrity:** Linting and both sample UI build configurations passed cleanly.

### Hardware Observation
* **Redirection Handshake:** An empty (zero-length) OEM payload was observed in the `0x11` Start Redirection Session Reply across three physical test devices.

### Validation Still Requiring Live Rigs
* Correct BIOS rendering under PC-ANSI across varied OEM firmware vendors.
* Live boot transitions from BIOS setup menus into OS loaders.
* Interactive keyboard input behavior during active sessions.
* Long-running session stability.

### Delivery Status
* Delivered as local POC changes validated via tarball integration, not a published multi-package release.

---

## Phased Implementation Plan

### Phase 1: Core Decoder Strategies & Public Mode APIs (`ui-toolkit`) — *Current POC PR Scope*

* **Target:** `TerminalDataProcessor` refactor (building on PR #1800).

* **Deliverables:**

  1. Add `SolTerminalType` enum (`VTUTF8`, `PCANSI`).

  2. Implement stateful `TextDecoder` streaming (`{ stream: true }`) for VT-UTF8.

  3. Implement CP437 single-byte high-ASCII lookup map for PC-ANSI.

  4. Expose public `setTerminalType(type: SolTerminalType)` and `reset()` APIs on the processor.

* **Test Scope:** Unit tests validating split UTF-8 bytes, CP437 box drawing, and mode switching.

### Phase 2: Wrapper & Application UI Integration — *Follow-up PRs*

* **Target:** `ui-toolkit-angular`, `ui-toolkit-react`, `sample-web-ui`, and `console`.

* **Deliverables:**

  1. Expose `terminalType` binding and change event emitters on wrapper components.

  2. Add dropdown selector in SOL header toolbar with `VT-UTF8` as default and `PC-ANSI` as legacy BIOS option.

  3. Retain the selected mode across reconnects while the SOL page remains open.

### Phase 3 (Future Work): Upstream Keyboard Mapping & OEM Detection Research

* **Scope:** Upstream function key mapping (such as VT-UTF8 F8) and exploratory verification of OEM handshake payloads across future platform firmware.

---

## References

* [[ui-toolkit Issue #1855: Spike: Investigate SOL Character Decoding](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1855)](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)

* [[ui-toolkit Issue #1768: Root Terminal Character Display Issue](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fissues%2F1768)](https://github.com/device-management-toolkit/ui-toolkit/issues/1768)

* [[ui-toolkit PR #1800: UTF-8 Decoding Proof of Concept](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fui-toolkit%2Fpull%2F1800)](https://github.com/device-management-toolkit/ui-toolkit/pull/1800)

* [[sample-web-ui PR #3510: Sample Web UI Integration POC](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fsample-web-ui%2Fpull%2F3510)](https://github.com/device-management-toolkit/sample-web-ui/pull/3510)

* [[Console Issue #530: BIOS Screen Distortion](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fdevice-management-toolkit%2Fconsole%2Fissues%2F530)](https://github.com/device-management-toolkit/console/issues/530)

* [MeshCommander Terminal Implementation (`amtterminal.js`)](https://github.com/Ylianst/MeshCommander)
