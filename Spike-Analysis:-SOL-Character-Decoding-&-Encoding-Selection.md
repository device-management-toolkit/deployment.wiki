*Note: the links and images in this document may point to external sources. Please review them before opening.*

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
* **Disconnected-Only Encoding Selection:** Allow encoding changes only while SOL is disconnected. Disable the selector during connection establishment, an active connection, and disconnection. Disconnect/reconnect does not guarantee that the target resends its complete screen, and changing the decoder cannot repair previously rendered output. Operators must explicitly disconnect, select the encoding, and reconnect. Reset To BIOS may be needed afterward to redraw the screen properly.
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
  * *Likely Explanation, Not Confirmed:* The observed dotted-block appearance is consistent with byte `0xB0` being interpreted as CP437 light shade rather than a Latin-1/Windows-1252 degree symbol. Raw bytes around the temperature were not successfully captured during the POC. Therefore, the device's emitted byte sequence and any mixed-encoding behavior remain unconfirmed.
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

### D2 — Explicit Encoding Selection While Disconnected

The implementation defaults to PC-ANSI / CP437 and offers explicit VT-UTF8 selection. Encoding changes are permitted only while SOL is disconnected. The selected mode is applied at connection startup and retained across reconnects while the SOL page remains open. Automatic mode selection remains deferred until a reliable, documented device configuration source is verified. No database persistence is required.

Selecting an encoding configures the viewer's decoder only. It does not change the remote firmware's or operating system's encoding.

#### Part 1: Operator Selection and Initial Connection

* **Presentation:** Display a "Serial Over LAN" overview card, consistent with the Remote Platform Erase and IDER pages. Place explanatory guidance beneath the title, followed by the encoding dropdown. Place the connection action in the card header.
* **Available Modes:** PC-ANSI / CP437 and UTF-8. These identify decoder strategies, not guaranteed BIOS or operating-system categories.
* **Selection Availability:** Enable the dropdown only while disconnected and idle. Disable it while connecting, connected, or disconnecting.
* **Initial-Connect Limitation:** The current sample still auto-connects during page initialization. To use a nondefault encoding, the operator may need to disconnect, select the desired mode, and reconnect. Allowing selection before the first automatic connection remains follow-up work.
* **Wrapper Integration:** The POC applies the selection through the Angular wrapper's public `dataProcessor` property at connection startup. A formal wrapper input/prop and React integration remain follow-up work.

#### Part 2: Changing Encoding and Selection Lifetime

* **Explicit Change Workflow:** Disconnect SOL, select the new encoding, then manually reconnect. No automatic reconnect is triggered by selecting an encoding.
* **Selection Lifetime:** Retain the selected encoding in page memory across reconnects. A newly initialized page starts with PC-ANSI / CP437. Persistence across page reloads or device navigation is not implemented.
* **Decoder Lifecycle:** `setTerminalType()` resets pending decoder state. This reset does not clear or reinterpret already-rendered terminal contents. Separately, the current wrapper's disconnect lifecycle resets/disposes the terminal, so reconnecting starts with an empty display.
* **Rejected Alternative — Automatic Reconnect:** Tested but rejected because reconnecting clears the viewer's terminal state without guaranteeing that the target resends borders, labels, and other static screen contents.
* **Rejected Alternative — Live Decoder Switching:** Does not repair previously decoded characters and may leave a display assembled from output interpreted under different encodings. It is not exposed by the sample UI, although the core decoder API supports changing strategies.

---

### SOL Screen State and Reset To BIOS

SOL transports a stream of character bytes and terminal-control sequences, not a framebuffer or a snapshot of the current BIOS screen.

* **Initial Connection:** BIOS may have drawn its screen before the SOL session connected. A new viewer does not receive those earlier bytes. Firmware may subsequently transmit only incremental changes, such as temperature values or selection highlights, leaving borders and other static content absent.
* **After an Encoding Change:** The operator disconnects and reconnects to apply the new selection. The viewer's terminal starts empty, but firmware may continue updating an existing logical screen without sending its complete layout again. Changing encoding does not request a redraw or reconstruct earlier output.
* **Reset To BIOS Observation:** In the observed POC behavior, Reset To BIOS restored the complete screen. The likely explanation is that restarting BIOS initialization causes the firmware to emit its screen layout again while SOL is connected. This is a screen-state/redraw limitation, separate from byte decoding; a reset does not correct an incorrectly selected encoding.
* **Operator Action Boundary:** Reset To BIOS may be needed, but is not universally required. Some firmware may redraw sufficiently after navigation. A reset is not guaranteed to resolve every rendering issue and remains an explicit operator action. The application must not automatically reset the device or inject keyboard input to force a redraw. Enter or other keys could activate a BIOS option, submit a command, or accept a prompt. No universal safe redraw command has been established.

#### User Guidance

* **Overview Card Guidance:** Display the following guidance in the overview card:
  > *"Select encoding before connecting. Changing it requires disconnecting. After changing encoding, Reset To BIOS may be needed to redraw the screen properly."*
* **Connection Snackbar Notice:** After each successful connection, display a snackbar:
  > *"Connected. If the screen is blank, use a navigation key to request fresh output."*
  The connection snackbar is informational; navigation may generate fresh output but does not guarantee a complete redraw. Localize both messages in all supported languages.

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
* **Deterministic Session Reset (`reset()`):** Pending UTF-8 decoder state is discarded when the selected strategy is applied at connection startup and when disconnect handling resets the processor. A new wrapper session creates a new processor. Decoder reset does not clear the display; terminal clearing/disposal is a separate wrapper lifecycle operation. The sample UI does not permit mode changes during an active connection.

---

## Architecture Flow

```
┌────────────────────────────────────────────────────────┐
│               Consumer UI (sample-web-ui)              │
│       [ Encoding Selector: PC-ANSI | VT-UTF8 ]         │
│                (Defaults to PC-ANSI)                   │
│  * Encoding selection enabled only while disconnected *│
│  (Select while disconnected -> Connect -> Disconnect)  │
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
5. **Reconnection Pre-Payload Application:** Apply the selected encoding before incoming SOL payload is processed on reconnection. Retain the selection while the page remains open. Selecting a nondefault mode before the initial automatic connection remains follow-up work.
6. **Disconnected-Only Selection:** Disable the selector while connecting, connected, or disconnecting. Changing the selection while disconnected must not initiate a connection. Manual reconnection must use the selected encoding.
7. **Screen-Redraw Guidance:** Explain that Reset To BIOS may be needed after changing encoding to redraw the screen properly. Do not promise that reconnecting forces a complete redraw.
8. **Safe Connection Notice:** Show the localized blank-screen guidance after successful connection without automatically sending keystrokes or resetting the device.

---

## POC Results & Validation Status

### Hardware Observation

* **Redirection Handshake:** An empty (zero-length) OEM payload was observed in the `0x11` Start Redirection Session Reply across the three inspected physical test devices (#1, #2, and #3). Handshake inspection was not performed on #4 and #5.
* **Display State After Connection and Encoding Changes:** Missing BIOS borders and static layout were observed after reconnecting. Reset To BIOS restored the complete display in the reported test. This is consistent with a new terminal receiving incremental firmware updates without the original full-screen output; the precise firmware redraw behavior has not been independently traced.
* **Encoding Mismatch Observation:** Temperature degree symbols appeared as dotted shading under CP437 decoding. This suggests an encoding mismatch, but the raw byte sequence was not confirmed. No ad-hoc CP437 remapping or additional encoding profile was introduced.

### Automated Test Snapshot & Build Status

* **Automated Test Results (Local Snapshot):** 38 focused unit tests passed in `ui-toolkit` (20 decoder tests + 18 redirector tests). The targeted `sample-web-ui` SOL component suite contains 51 passing tests. These reflect local POC results rather than wrapper-suite runs or live hardware acceptance.
* **Build Configurations:** Both standard and enterprise UI build configurations succeeded. The enterprise build emitted CommonJS optimization warnings, which may warrant follow-up.

### Delivery Status

* Delivered as local POC changes validated via tarball integration (`file:...tgz`), not a published multi-package release. Note that CI integration requires the pipeline to build/provide the tarball or the package to be published.

---

## Phased Implementation Plan

### Phase 1: Core Decoder Strategies & Sample UI Dropdown — *Current Local POC State*

* **ui-toolkit Core:** `SolTerminalType` enum (`VTUTF8 = 1`, `PCANSI = 2`), complete CP437 lookup map, streaming `TextDecoder` for UTF-8, removal of unconditional uppercase `J` clear handling, public `setTerminalType()` and `reset()` APIs, and 38 unit tests.
* **sample-web-ui:** Two-mode dropdown enabled only while disconnected; selected mode applied at startup through direct processor access; page-lifetime retention across reconnects; localized overview guidance and connected-state snackbar. The current targeted SOL component suite contains 51 passing tests.

### Phase 2: Wrapper Formalization & Enterprise Deployment — *Follow-up Scope*

* **ui-toolkit-angular / react:** Expose formal `terminalType` `@Input()` / prop and wrapper-managed lifecycle integration (wrapper event emitters are optional since the host application owns the dropdown).
* **Initial Pre-Connect Configuration:** Allow the operator to choose an encoding before the first connection begins, rather than automatically connecting immediately on page initialization. Retain disconnected-only selection and manual reconnect behavior. Automatic reconnect on encoding selection is not planned.
* **Console Deployment:** Deploy the updated enterprise build of `sample-web-ui` to `console` rather than implementing a separate UI.

### Phase 3: Future Research & Extended Capabilities — *Deferred Scope*

* **Verified OEM Auto-Detection:** Re-evaluate automatic negotiation if future firmware platforms provide a verified, documented OEM capabilities payload.
* **Upstream Keyboard Mapping:** Implement target-specific escape sequences (e.g., F8 pre-boot mapping) if required by target firmware.

---

## References

* [ui-toolkit Issue #1855: Spike: Investigate SOL Character Decoding](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)
* [ui-toolkit Issue #1768: Root Terminal Character Display Issue](https://github.com/device-management-toolkit/ui-toolkit/issues/1768)
* [ui-toolkit PR #1800: UTF-8 Decoding Proof of Concept](https://github.com/device-management-toolkit/ui-toolkit/pull/1800)
* [sample-web-ui PR #3510: Sample Web UI Integration POC](https://github.com/device-management-toolkit/sample-web-ui/pull/3510)
* [Console Issue #530: BIOS Screen Distortion](https://github.com/device-management-toolkit/console/issues/530)
* [MeshCommander Terminal Implementation (`amtterminal.js`)](https://github.com/Ylianst/MeshCommander)