## Status

**Proposed**

## Context

Serial-over-LAN (SOL) redirection on Intel vPro and ISM platforms transmits console text and terminal control sequences between the remote target's firmware/operating system and the management console. Currently, `ui-toolkit` acts as the intermediary processor between the redirection WebSocket stream and the terminal display component (`xterm.js`), which is consumed by frontend component libraries (`ui-toolkit-angular`, `ui-toolkit-react`) and applications (`sample-web-ui`, `console`).

As tracked in [ui-toolkit Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855) and [ui-toolkit Issue #1768](https://github.com/device-management-toolkit/ui-toolkit/issues/1768), character corruption occurs under two primary operational scenarios:

1. **Chunk-Boundary Multi-Byte Fragmentation:** Network streaming delivers the SOL byte stream in arbitrary input chunks. If an input chunk ends midway through a multi-byte UTF-8 code point, a stateless decoder may emit replacement characters.

2. **Character Set Mismatches in Pre-Boot Output:** Some legacy BIOS setup screens may emit single-byte Code Page 437 (DOS extended ASCII) characters to render borders, lines, and menus (e.g., `0xDA`, `0xC4`, `0xBF`). A BIOS vendor alone does not establish its character encoding. Treating CP437 data as UTF-8 can produce invalid sequences, replacement characters, or combine into incorrect Unicode characters, corrupting layout and text readability ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)).

### Additional Defect Uncovered During Implementation: Literal 'J' Byte Interception (Untracked)

Separate from the issues tracked in #1855 and #1768, investigation of existing terminal data processing uncovered that the processor previously intercepted every uppercase `J` byte (`0x4A`) and treated it as a command to clear the terminal display, regardless of context. This caused two distinct defects:
* Ordinary text containing an uppercase `J` could trigger an unintended terminal clear and drop characters.
* It prematurely stripped the trailing `J` character from valid ANSI/ECMA-48 erase-in-display sequences (such as `<ESC>[2J`), preventing complete escape sequences from reaching `xterm.js`.

This POC removes that custom byte-interception logic so that literal `J` characters pass through cleanly as text and complete escape sequences reach `xterm.js` intact.

### Spike Test Findings: Handshake Inspection & Hardware Test Matrix

The POC inspected the OEM payload in the successful Start Redirection Session Reply (`0x11`). Three inspected physical devices returned a zero-length OEM payload. Existing redirection code handles `0x21` as the serial-settings reply.

| \# | System Model | Platform Classification | AMT Version | System BIOS Vendor & Version String | Mode Selected During Test | Inspected 0x11 OEM Payload |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Dell OptiPlex 5060 | ISM | 12.0.6 | Dell 1.2.22 | VT-UTF8 | 0 bytes (Empty) |
| **2** | Dell OptiPlex 7000 | Intel vPro | 16.1.38 | Dell 1.33.2 | PC-ANSI / CP437 | 0 bytes (Empty) |
| **3** | Intel NUC94VQNX | Intel vPro | 12.0.95 | AMI Aptio QNCFLX70.0077.2024.0801.1649 | PC-ANSI / CP437 | 0 bytes (Empty) |
| **4** | Intel NUC14RVH | Intel vPro | 18.1.18 | AMI Aptio RVMTLV57.0051.2025.1013.1556 | PC-ANSI / CP437 | *Not tested* |
| **5** | Intel NUC7i5DNHE | Intel vPro | 11.8.65 | Intel DNKBLi5v.86A.0066.2019.0710.1158 | PC-ANSI / CP437 | *Not tested* |

Observing empty OEM payloads in the `0x11` reply across the inspected devices does not establish what encoding they use or prove that automatic detection is impossible across all firmware. However, because automatic OEM detection was not demonstrated on any tested device, automatic mode selection is deferred until a reliable, documented device configuration source is verified.

### Prior Art from MeshCommander

MeshCommander demonstrates the usefulness of operator-selectable terminal modes. This implementation uses native streaming UTF-8 decoding to handle fragmented multibyte input.

---

## Decision Drivers

* **Spike Objectives ([Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)):** Define an end-to-end character decoding solution for Intel vPro and ISM devices that fixes multi-byte chunk corruption while preserving readability on legacy screens emitting CP437.

* **Targeted Encoding Scope:** Focus exclusively on the two required modes: `PC-ANSI / CP437 byte decoding` and `VT-UTF8`. Full PC-ANSI terminal emulation and legacy VT52/VT100+ profiles are out of scope.

* **Explicit Operator Selection with Session-Lifetime Persistence:** Default to `PC-ANSI / CP437 byte decoding` and provide explicit `VT-UTF8` selection. Reapply the selected mode across reconnects while the SOL page remains open for that device, without requiring database persistence.

* **Automated Disconnect and Reconnect on Mode Switch:** Plan for the UI to disconnect SOL and automatically reconnect when an operator switches modes. Because an already-rendered terminal screen does not automatically re-render under the newly selected mode without receiving fresh screen output from the remote target, an automated reconnect cycle ensures the target emits a clean display stream under the new encoding.

* **Removal of Erroneous Control-Byte Interception:** Eliminate bespoke byte checks (such as unconditional uppercase `J` terminal clears) so valid ASCII text and ECMA-48 escape sequences pass transparently to `xterm.js`.

* **Preserve Component Boundaries:** Keep byte-decoding logic inside `TerminalDataProcessor` in `ui-toolkit` so downstream consumers remain clean wrappers, while leaving terminal control-sequence interpretation and visual display to `xterm.js`.

* **Bounded Fragment Buffering:** Leverage native Web API streaming decoders to eliminate custom fragment buffers and bound incomplete-sequence buffering to at most three bytes.

---

## Decisions

### D1 — Decouple Character Decoding from Terminal Sequence Emulation

`TerminalDataProcessor` in `ui-toolkit` converts incoming bytes into Unicode using the selected encoding strategy; `xterm.js` handles terminal controls and visual rendering.

#### Mode 1: PC-ANSI / CP437 Byte Decoding (Default Mode)

* **Problem Solved:** Some legacy BIOS setup screens may emit CP437. Single bytes between `0x80` and `0xFF` represent box borders, corners, accented letters, and symbols. Treating them as UTF-8 causes decoding failures and screen distortion ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)). Full PC-ANSI emulation is out of scope; this mode provides character decoding only.

* **Character Mapping Implementation:** Bytes are processed single-byte without UTF-8 parsing:

  * **ASCII Characters (`0x20`–`0x7E`):** Pass through unchanged. Literal uppercase `J` (`0x4A`) passes through as text.

  * **Terminal Control Bytes (`0x00`–`0x1F`, `0x7F`):** Pass through unchanged to `xterm.js`, preserving standard escape and cursor control sequences (including `<ESC>[2J`).

  * **Extended High-ASCII (`0x80`–`0xFF`):** Mapped directly to each byte's Unicode equivalent using a complete 128-entry lookup table before passing strings to `xterm.js`. This covers the full CP437 high-byte range (box-drawing glyphs, block shading, accented letters, Greek characters, and mathematical symbols):

    * `0xDA` $\rightarrow$ `┌` (`\u250C`), `0xBF` $\rightarrow$ `┐` (`\u2510`)

    * `0xC0` $\rightarrow$ `└` (`\u2514`), `0xD9` $\rightarrow$ `┘` (`\u2518`)

    * `0xC4` $\rightarrow$ `─` (`\u2500`), `0xB3` $\rightarrow$ `│` (`\u2502`)

    * `0xC5` $\rightarrow$ `┼` (`\u253C`), `0xCD` $\rightarrow$ `═` (`\u2550`)

    * `0xBA` $\rightarrow$ `║` (`\u2551`), `0xDB` $\rightarrow$ `█` (`\u2588`)

* **Sequence Behavior:** Terminal control sequences (such as color attributes `<ESC>[3Xm` and cursor movement commands) pass through to `xterm.js` without modification.

* **Character Mapping Boundary: Degree Symbol vs. Light Shade (`0xB0` vs. `0xF8`):**
  * *Observed Symptom:* In testing on certain pre-boot screens displaying temperature readings (e.g., Celsius), the degree symbol renders as a shaded dotted block (`░C`) instead of `°C`.
  * *Root Cause Analysis:* In standard Code Page 437:
    * `0xF8` is the degree symbol (`°`, `\u00B0`).
    * `0xB0` is the light-shade block character (`░`, `\u2591`).
    In ISO-8859-1 (Latin-1) and Windows-1252, byte `0xB0` represents the degree symbol (`°`). When a device firmware emits byte `0xB0` expecting a degree sign under Latin-1/Windows-1252 conventions while communicating over a CP437 terminal channel, the CP437 lookup table faithfully maps `0xB0` to `░` (`\u2591`).
  * *Architectural Decision:* **Do not remap `0xB0` to `°` in the CP437 table.** Byte `0xB0` is a foundational block character in CP437 used extensively for drop shadows, progress bars, and textured background fills in DOS/BIOS utilities. Globally remapping `0xB0` to `°` would correct isolated temperature labels at the expense of corrupting legitimate graphical shading. Discrepancies where firmware mixes character sets require target-side encoding consistency or targeted profile definitions rather than table corruption.

#### Mode 2: VT-UTF8

* **Problem Solved:** UTF-8 code points require 1 to 4 bytes. If an input chunk ends midway through a UTF-8 code point, a stateless decoder may emit replacement characters.

* **Stream Decoding Implementation:** Employs native streaming UTF-8 decoding via the Web API:

```typescript
this.decoder = new TextDecoder('utf-8', { fatal: false });
const text = this.decoder.decode(incomingChunk, { stream: true });
```

* **Buffering & Error Handling:** Avoids a custom fragment buffer and bounds incomplete-sequence buffering to at most three bytes within the decoder's internal state machine. Malformed input follows standard nonfatal Web API replacement behavior. Reset discards pending input without emitting it into the next session or mode.

* **Sequence Behavior:** ANSI/ECMA-48 escape sequences pass directly through as Unicode strings to `xterm.js`. Upstream keyboard mapping (such as OEM function key F8 mapping) is marked as future work, not implemented behavior.

---

### D2 — Dynamic UI Configuration and Selection

The initial implementation defaults to PC-ANSI / CP437 and offers explicit VT-UTF8 selection before connection and during an active session. The selected mode is reapplied across reconnects while the SOL page remains open. Automatic mode selection is deferred until a reliable, documented device configuration source is verified. No database is required for this behavior.

#### Part 1: Operator Selection Control & Initial-Connect Behavior

* **Toolbar Placement:** Exposed as a selection dropdown in the SOL header/action bar in `sample-web-ui`, located adjacent to connection indicators.

* **Available Modes:**

  * `PC-ANSI` — "Legacy BIOS Setup Menus (CP437) (Default)"

  * `VT-UTF8` — "Modern OS / UEFI Shell"

* **Direct State Display:** The dropdown displays the active selection directly. Because there is no automatic selection to distinguish, no "Auto / Manual" badges or state indicators are present.

* **Initial-Connect Limitation & Intended Release Behavior:**

  * *Current POC Limitation:* `sample-web-ui` currently auto-connects on page initialization. Selecting an alternate mode before the initial connection is not yet a guaranteed workflow; the user may need to disconnect, select `VT-UTF8`, and reconnect to guarantee the choice applies to the initial screen data.

  * *Intended Release Behavior:* When the operator changes the mode, the client intentionally disconnects the active SOL session and automatically reconnects with the new encoding selection applied from the first byte of the new stream.

* **Wrapper Integration Reality:** The current POC accesses the wrapper's public `dataProcessor` property directly. The Angular wrapper has not yet gained a formal `terminalType` `@Input()` or lifecycle integration, and React wrapper integration is pending follow-up.

#### Part 2: Runtime Switching via Disconnect/Reconnect & Mode Lifetime

* **Mode Lifetime & Transition Mechanics:** The selected mode applies until changed. A single SOL session may display BIOS setup output and subsequently transition into operating system bootloader output without detection by the POC. In such scenarios, the operator may switch modes during the session.

* **Subsequent-Byte Scope & Reconnect Workflow:** Switching modes affects subsequent received bytes only. It does not reconstruct an already-rendered screen or request a target redraw. To ensure the remote target outputs fresh screen data under the newly selected encoding, changing the mode triggers an intentional disconnect of the active SOL session followed immediately by an automatic reconnection.

* **Decoder Reset vs. Screen Clear:** Calling `setTerminalType()` invokes `.reset()`. The `reset()` method discards pending partial decoder state while preserving the newly selected mode. It does not clear visible lines already rendered in `xterm.js`.

* **Selection Scope & Page Lifetime:** The selection is held in page memory across reconnects while the SOL page remains open. A newly initialized page starts at the configured default (`PC-ANSI`). Per-device selection retention or automated cross-device resetting is not implemented.

---

## Implementation & Technical Specifications

### Strongly Typed API Identifiers (`ui-toolkit`)

```typescript
export enum SolTerminalType {
  VTUTF8 = 1,
  PCANSI = 2
}
```

*Note: These enum values represent internal toolkit API identifiers, not OEM capability wire values. Legacy VT52 and VT100+ profiles were removed from the POC implementation.*

### Buffer Lifecycle and Bounds

* **Bounded State Machine:** Native `TextDecoder` streaming ensures pending multi-byte fragments are restricted to at most three bytes. No manual unbounded byte cache is maintained.

* **Deterministic Session Reset (`reset()`):** `TerminalDataProcessor` exposes an explicit `.reset()` method invoked whenever the SOL connection disconnects, reconnects, or when the operator changes the terminal mode in the UI. Reset cleanly discards pending decoder state without emitting it into the next session or mode.

---

## Architecture Flow

```
┌────────────────────────────────────────────────────────┐
│               Consumer UI (sample-web-ui)              │
│       [ Encoding Selector: PC-ANSI | VT-UTF8 ]         │
│                (Defaults to PC-ANSI)                   │
│   * Changing mode disconnects SOL & auto-reconnects *  │
└──────────────────────────┬─────────────────────────────┘
                           │ (Direct property access to processor)
┌──────────────────────────▼─────────────────────────────┐
│                 ui-toolkit Core                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │             TerminalDataProcessor                │  │
│  │                                                  │  │
│  │   Incoming Byte Chunks                           │  │
│  │            │                                     │  │
│  │            ▼                                     │  │
│  │   [ Mode Switch: PCANSI vs VTUTF8 ]              │  │
│  │            │                    │                │  │
│  │            ▼                    ▼                │  │
│  │   CP437 Table Map      Native Streaming UTF-8    │  │
│  │   (0x80-0xFF to Uni)   TextDecoder({stream:true})│  │
│  │            │                    │                │  │
│  │            └──────────┬─────────┘                │  │
│  │                       ▼                          │  │
│  │             Decoded Unicode Text                 │  │
│  └───────────────────────┼──────────────────────────┘  │
└──────────────────────────┼─────────────────────────────┘
                           ▼
               ┌─────────────────────────────────────┐
               │      xterm.js Terminal Display      │
               │  (Control sequences & rendering)    │
               └─────────────────────────────────────┘
```

---

## Acceptance Criteria

1. **Default Mode Initialization:** `TerminalDataProcessor` initializes by default in `PC-ANSI / CP437 byte decoding` mode.

2. **Chunk-Boundary Invariance:** In `VT-UTF8` mode, multi-byte characters split across arbitrary input chunks decode identically to contiguous input, without emitting spurious replacement characters.

3. **Complete High-Byte Mapping:** The CP437 table maps all 128 high bytes (`0x80`–`0xFF`) to their exact Unicode equivalents, preserving shading characters (`0xB0` $\rightarrow$ `░`) without ad-hoc remapping.

4. **Control Byte and Text Transparency:** ASCII characters (`0x20`–`0x7E`), including uppercase `J` (`0x4A`), and terminal control bytes (`0x00`–`0x1F`, `0x7F`, including `<ESC>[2J`) pass through unmodified in both modes.

5. **Reconnection Pre-Payload Application:** The active mode selection held in memory is reapplied to `TerminalDataProcessor` before incoming payload chunks are processed on reconnection. Applying an alternate selection prior to the initial auto-connected payload remains a follow-up item.

6. **Mode Switching via Disconnect & Reconnect:** Changing modes disconnects the active SOL session and automatically reconnects with the new encoding active, discarding partial decoder state without clearing rendered terminal lines.

7. **Live Hardware Readability (Pending):** Legible BIOS borders, menus, and text on physical vPro/ISM targets under PC-ANSI decoding remain a separate live-hardware acceptance criterion.

---

## POC Results & Validation Status

### Hardware Observation

* **Redirection Handshake:** An empty (zero-length) OEM payload was observed in the `0x11` Start Redirection Session Reply across the three inspected physical test devices (#1, #2, and #3). Handshake inspection was not performed on #4 and #5.

* **Display Appearance & Encoding Mismatches:** Testing with PC-ANSI changed the displayed appearance, but borders and labels were still not clearly correct. Additionally, temperature symbols emitted as `0xB0` (Latin-1 degree symbol) render as light-shade blocks (`░C`) under standard CP437 decoding, illustrating that certain firmware utilities emit mixed character sets. Correct BIOS rendering therefore remains unvalidated.

* **Unresolved Environmental Anomalies:** Rapid session disconnects and terminal screen sizing/clipping anomalies were observed and require separate tracking.

### Delivery Status

* Delivered as local POC changes validated via tarball integration (`file:...tgz`), not a published multi-package release. Note that CI integration requires the pipeline to build/provide the tarball or the package to be published.

---

## Phased Implementation Plan

### Phase 1: Core Decoder Strategies & Sample UI Dropdown — *Current Local POC State*

* **ui-toolkit Core:** `SolTerminalType` enum (`VTUTF8 = 1`, `PCANSI = 2`), complete CP437 lookup map, streaming `TextDecoder` for UTF-8, removal of unconditional uppercase `J` clear handling, public `setTerminalType()` and `reset()` APIs, and 38 unit tests.

* **sample-web-ui:** Two-mode dropdown selector, direct property access to `dataProcessor`, and page-lifetime reconnect retention across 44 tests.

### Phase 2: Wrapper Formalization & Enterprise Deployment — *Follow-up Scope*

* **ui-toolkit-angular / react:** Expose formal `terminalType` `@Input()` / prop and wrapper-managed lifecycle integration (wrapper event emitters are optional since the host application owns the dropdown).

* **Pre-Connect Configuration & Auto-Reconnect Workflow:** Update `sample-web-ui` so selection can be made prior to initial connection initiation, and automate the disconnect/reconnect sequence when switching modes during an active session.

* **Console Deployment:** Deploy the updated enterprise build of `sample-web-ui` to `console` rather than implementing a separate UI.

### Phase 3 (Future Work): Verified OEM Detection & Keyboard Mappings

* **Scope:** Specification-verified OEM handshake payload extraction across firmware versions, target-specific function key mappings (e.g., F8), and investigation of screen-sizing anomalies.

---

## References

* [ui-toolkit Issue #1855: Spike: Investigate SOL Character Decoding](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)

* [ui-toolkit Issue #1768: Root Terminal Character Display Issue](https://github.com/device-management-toolkit/ui-toolkit/issues/1768)

* [ui-toolkit PR #1800: UTF-8 Decoding Proof of Concept](https://github.com/device-management-toolkit/ui-toolkit/pull/1800)

* [sample-web-ui PR #3510: Sample Web UI Integration POC](https://github.com/device-management-toolkit/sample-web-ui/pull/3510)

* [Console Issue #530: BIOS Screen Distortion](https://github.com/device-management-toolkit/console/issues/530)

* [MeshCommander Terminal Implementation (`amtterminal.js`)](https://github.com/Ylianst/MeshCommander)