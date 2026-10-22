## Status
**Proposed**

## Context
Serial-over-LAN (SOL) redirection on Intel vPro and ISM devices transmits text and control sequences from remote platforms during BIOS POST and runtime execution. Currently, `ui-toolkit` decodes incoming SOL data before passing it down to frontend component wrappers (`ui-toolkit-angular`, `ui-toolkit-react`) and consumer applications (such as `sample-web-ui` and `console`).

As tracked in [ui-toolkit Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855) and [ui-toolkit Issue #1768](https://github.com/device-management-toolkit/ui-toolkit/issues/1768), character rendering corruptions occur under two primary conditions:

1. **Multi-byte UTF-8 split across chunks:** Network packets and WebSocket chunks may break multi-byte UTF-8 characters across boundaries, causing chunk-by-chunk decoders to treat partial trailing bytes as invalid sequences.
2. **Character set and emulation mismatches:** Legacy BIOS setup screens transmit OEM terminal emulation types (such as PC-ANSI single-byte high-ASCII box-drawing characters like `0xDA`, `0xC4`, `0xBF`), but the toolkit blindly decodes them as UTF-8, resulting in garbled replacement glyphs (reported in [Console BIOS Issue #530](https://github.com/device-management-toolkit/console/issues/530)).

According to the [Intel CSME/AMT Redirection specification](https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/default.htm?turl=WordDocuments%2Fredirectionsolandstorageredirection.htm), the **2nd Byte of [OEMCapabilities2](https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/default.htm?turl=WordDocuments%2Famtinformationtableparameterdefinitions.htm) (Terminal Emulation)** defines the terminal emulation expected by the remote host:

* **Bit 0:3 – Terminal Type:**
  * `1` – **VT52** (Basic monochrome)
  * `2` – **VT100+** (Adds function keys F5–F14; *Note: Deprecated/unsupported in CSME 14.0 and later*)
  * `3` – **VT-UTF8** (Adds function key F8; standard streaming UTF-8)
  * `4` – **PC-ANSI** (Standard PC-ANSI / Code Page 437 box-drawing characters)
  * `5 and higher` – *Reserved for future definitions*

To support both modern and legacy devices, console operators require the ability to configure or override the terminal emulation type directly from the UI, with sensible automatic defaults derived from device OEM capabilities.

---

## Decision Drivers
* **Spike Objectives ([Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)):** Resolve character rendering distortions on Intel vPro and ISM devices without regressing legacy BIOS terminal rendering.
* **Compatibility:** Modern environments expect standard VT-UTF8, whereas legacy BIOS setup utilities depend heavily on CP437/PC-ANSI box-drawing characters or VT52 sequences.
* **Split-Chunk Stream Safety:** Buffer and stitch multi-byte characters split across chunk boundaries without leaking memory or corrupting succeeding sessions.
* **Separation of Concerns:** Keep core byte decoding and emulation translations centralized within `ui-toolkit`, keeping `ui-toolkit-angular` and `ui-toolkit-react` wrappers lightweight.
* **User Control & Fallback:** Support auto-negotiation via OEM capabilities while giving UI operators manual dropdown controls to override terminal emulation if firmware reports incorrect flags.

---

## Decisions

### D1 — Represent Terminal Types via an Enum in `ui-toolkit`
Define a strongly typed enum matching the OEM capability bit definitions:

```typescript
export enum SolTerminalType {
  VT52 = 1,
  VT100Plus = 2, // Deprecated in CSME >= 14.0; maintained for backwards compatibility
  VTUTF8 = 3,
  PCANSI = 4
}
```

* Deprecation metadata and UI annotations will flag `VT100Plus` as unavailable or deprecated for CSME >= 14.0 platforms.

---

### D2 — Decouple Character Decoding from Terminal Sequence Emulation
`TerminalDataProcessor` in `ui-toolkit` will manage both a stateful byte decoder and an emulation profile based on the active terminal mode:

1. **VT-UTF8 Mode (OEM Bit 0:3 = 3):**
   * **Why it is needed:** UTF-8 characters can take between 1 and 4 bytes. In network streaming, a packet or WebSocket chunk can end right in the middle of a multi-byte character (for example, receiving byte 1 of a 2-byte character in Chunk $A$, and byte 2 in Chunk $B$). A standard decoder like `Buffer.toString('utf-8')` fails on Chunk $A$ because the trailing byte looks like an invalid character, producing replacement symbols like  (`\uFFFD`).
   * **How it works:** Employs a stateful stream decoder using native Web APIs:
     ```typescript
     this.decoder = new TextDecoder('utf-8', { fatal: false });
     const text = this.decoder.decode(incomingChunk, { stream: true });
     ```
     Setting `{ stream: true }` instructs `TextDecoder` to hold any incomplete 1- to 3-byte sequence in memory at the end of the chunk instead of erroring out. When the subsequent chunk arrives, `TextDecoder` automatically prepends those held bytes to complete the character cleanly.
   * **Sequence behavior:** Standard ANSI/ECMA-48 escape codes pass directly to `xterm.js`. For keyboard input, function key **F8** is mapped to the OEM sequence expected by pre-boot menus (such as `<ESC>Oq`).

2. **PC-ANSI / CP437 Mode (OEM Bit 0:3 = 4):**
   * **Why it is needed:** Legacy BIOS configuration utilities (such as Aptio, Phoenix, or Insyde BIOS setup screens) do not use multi-byte UTF-8. Instead, they use IBM Code Page 437 (DOS character set), where single bytes between `0x80` and `0xFF` represent box borders, lines, corners, and blocks. If the decoder treats these bytes as UTF-8, they violate UTF-8 encoding rules and fail to display, collapsing menus and dialog borders ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)).
   * **How it works:** Instead of UTF-8 decoding, incoming bytes are processed byte-by-byte:
     * Standard ASCII bytes (`0x00`–`0x7F`): Converted to standard characters.
     * High-ASCII bytes (`0x80`–`0xFF`): Mapped directly to their equivalent Unicode box-drawing characters using a static lookup table before sending the string to `xterm.js`:
       * `0xDA` $\rightarrow$ `┌` (Top-left corner, `\u250C`)
       * `0xBF` $\rightarrow$ `┐` (Top-right corner, `\u2510`)
       * `0xC0` $\rightarrow$ `└` (Bottom-left corner, `\u2514`)
       * `0xD9` $\rightarrow$ `┘` (Bottom-right corner, `\u2518`)
       * `0xC4` $\rightarrow$ `─` (Horizontal border, `\u2500`)
       * `0xB3` $\rightarrow$ `│` (Vertical border, `\u2502`)
       * `0xC5` $\rightarrow$ `┼` (Cross intersection, `\u253C`)
       * `0xCD` $\rightarrow$ `═` (Double horizontal border, `\u2550`)
       * `0xBA` $\rightarrow$ `║` (Double vertical border, `\u2551`)
       * `0xDB` $\rightarrow$ `█` (Full solid block, `\u2588`)
   * **Sequence behavior:** PC-ANSI color attributes (`<ESC>[3Xm`, `<ESC>[4Xm`) and standard cursor movements are already recognized by `xterm.js` and pass through without modification.

3. **VT52 Mode (OEM Bit 0:3 = 1):**
   * **Why it is needed:** VT52 is a vintage terminal standard that predates modern ANSI (`xterm.js`). It uses compact 2-byte escape codes (like `<ESC>A` instead of ANSI `<ESC>[A`) and direct character-offset cursor coordinates (`<ESC>Y<row><col>`). Because `xterm.js` only understands ANSI/ECMA-48 escape sequences, raw VT52 streams result in unhandled text and failed cursor jumps.
   * **How it works:** Bytes are decoded as standard 7-bit ASCII (`byte & 0x7F`). `TerminalDataProcessor` runs a lightweight translator that intercepts VT52 commands and converts them into the ANSI equivalents that `xterm.js` expects:
     * `<ESC>A` (Cursor Up) $\rightarrow$ `<ESC>[A`
     * `<ESC>B` (Cursor Down) $\rightarrow$ `<ESC>[B`
     * `<ESC>C` (Cursor Right) $\rightarrow$ `<ESC>[C`
     * `<ESC>D` (Cursor Left) $\rightarrow$ `<ESC>[D`
     * `<ESC>H` (Cursor Home) $\rightarrow$ `<ESC>[H`
     * `<ESC>I` (Reverse Line Feed) $\rightarrow$ `<ESC>M`
     * `<ESC>J` (Clear to End of Screen) $\rightarrow$ `<ESC>[J`
     * `<ESC>K` (Clear to End of Line) $\rightarrow$ `<ESC>[K`
     * `<ESC>Y<row><col>` (Direct Cursor Jump) $\rightarrow$ `<ESC>[{row - 31};{col - 31}H`
   * **Keyboard input:** Translates local arrow keys back into VT52 sequences (`<ESC>A`–`<ESC>D`) when sent upstream to the host.

4. **VT100+ Mode (OEM Bit 0:3 = 2):**
   * **Why it is needed:** Provided for backward compatibility on older firmware (Intel CSME < 14.0). It behaves identically to standard VT100/ANSI with extended function keys F5–F14.
   * **Behavior:** On modern platforms (Intel CSME $\ge 14.0$), this mode is deprecated by firmware. If encountered, `TerminalDataProcessor` logs a deprecation warning and operates with standard ANSI handling.
---

### D3 — Implement Safe Buffer Lifecycle and Memory Guardrails
To address vulnerabilities identified during review of [PR #1800](https://github.com/device-management-toolkit/ui-toolkit/pull/1800):
* **Hard Buffer Boundary:** The cache for split trailing bytes is capped at 3 bytes (the maximum possible incomplete prefix for a 4-byte UTF-8 character). If an invalid sequence persists beyond this boundary, the buffer is purged, a replacement character (`\uFFFD`) is output, and the state resets.
* **Session Lifecycle Hook (`reset()`):** An explicit `.reset()` method flushes all cached state upon WebSocket disconnects, session renegotiation, or terminal type switching, preventing stale bytes from bleeding into new sessions.

---

### D4 — Dynamic UI Configuration and Selection
The UI architecture will support capability-negotiated defaults alongside manual operator overrides:
* **Default Negotiation:** When the redirector completes the capability handshake, the initial terminal emulation type defaults to the value parsed from Bit 0:3 of the 2nd Byte of OEM Capabilities.
* **UI Selector:** A dropdown menu is exposed in the terminal toolbar across consumer applications (`sample-web-ui`, `console`) displaying:
  * `VT-UTF8` (Default for modern firmware)
  * `PC-ANSI` (Recommended for BIOS setup menus)
  * `VT52`
  * `VT100+` (Marked as "Legacy only (< CSME 14)")
* Dynamic selection changes take effect immediately on `TerminalDataProcessor` without restarting or dropping the underlying WebSocket redirector connection.

---

## Architecture Flow

```
┌────────────────────────────────────────────────────────┐
│               Consumer UI / Sample Web UI              │
│     [ Terminal Selector: VT-UTF8 | PC-ANSI | VT52 ]    │
└──────────────────────────┬─────────────────────────────┘
                           │ (Input / Property Change)
┌──────────────────────────▼─────────────────────────────┐
│       ui-toolkit-angular / ui-toolkit-react Wrappers   │
└──────────────────────────┬─────────────────────────────┘
                           │ setTerminalType(type)
┌──────────────────────────▼─────────────────────────────┐
│                 ui-toolkit Core                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │             TerminalDataProcessor                │  │
│  │                                                  │  │
│  │   Incoming Chunks ──► [ Stateful Stream Cache ]  │  │
│  │                                │                 │  │
│  │                      Active Decoder Match        │  │
│  │                     ┌──────────┴──────────┐      │  │
│  │                     ▼                     ▼      │  │
│  │                [VT-UTF8]             [PC-ANSI]   │  │
│  └─────────────────────┬─────────────────────┬──────┘  │
└────────────────────────┼─────────────────────┼─────────┘
                         ▼                     ▼
             ┌─────────────────────────────────────┐
             │       xterm.js Terminal Display     │
             └─────────────────────────────────────┘
```

---

## Consequences

### Positive
* **Resolves Issue #1855:** Eliminates character corruption caused by multi-byte UTF-8 splits across network packets.
* **Preserves Legacy Compatibility:** Restores accurate layout and line drawing for console BIOS setup menus ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)).
* **Specification Compliance:** Aligns terminal handling with Intel CSME/AMT Redirection OEM capability bit specifications.
* **Manual Recovery Path:** Enables operators to override emulation if BIOS firmware misreports capabilities.

### Negative / Trade-offs
* **Encoding Lookup Table:** Requires embedding a lightweight CP437-to-Unicode conversion mapping inside `ui-toolkit` for browser environments lacking native CP437 `TextDecoder` support.
* **Coordinated Rollout:** Requires staged version bumps across multiple downstream repositories.

---

## Repository Implementation & Rollout Plan

| Step | Repository | Scope of Changes |
| :--- | :--- | :--- |
| **1** | `ui-toolkit` | Implement `SolTerminalType`, update `TerminalDataProcessor` with stateful `TextDecoder`, add CP437 mapping, introduce `setTerminalType()` and `reset()`. |
| **2** | `ui-toolkit-angular` | Update `ui-toolkit` dependency; expose `terminalType` `@Input()` and change emitter. |
| **3** | `ui-toolkit-react` | Update `ui-toolkit` dependency; expose `terminalType` prop and event callback. |
| **4** | `sample-web-ui` & `console` | Upgrade wrapper dependencies; add terminal selection dropdown in the SOL action bar. |

---

## References
* [ui-toolkit Issue #1855: Spike: Investigate SOL Character Decoding](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)
* [ui-toolkit Issue #1768: Character Rendering Distortion](https://github.com/device-management-toolkit/ui-toolkit/issues/1768)
* [ui-toolkit PR #1800: UTF-8 Decoding Proof of Concept](https://github.com/device-management-toolkit/ui-toolkit/pull/1800)
* [sample-web-ui PR #3510: Sample Web UI Integration POC](https://github.com/device-management-toolkit/sample-web-ui/pull/3510)
* [Console Issue #530: BIOS Screen Distortion](https://github.com/device-management-toolkit/console/issues/530)

