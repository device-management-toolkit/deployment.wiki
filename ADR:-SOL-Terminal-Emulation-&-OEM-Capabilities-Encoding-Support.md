## Status

**Proposed**

## Context

Serial-over-LAN (SOL) redirection on Intel vPro and ISM platforms transmits console text and terminal control sequences between the remote target's firmware/operating system and the management console. Currently, `ui-toolkit` acts as the intermediary processor between the redirection WebSocket stream and the terminal display component (`xterm.js`), which is consumed by frontend component libraries (`ui-toolkit-angular`, `ui-toolkit-react`) and applications (`sample-web-ui`, `console`).

As tracked in [ui-toolkit Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855) and [ui-toolkit Issue #1768](https://github.com/device-management-toolkit/ui-toolkit/issues/1768), character corruption occurs under two primary operational scenarios:

1. **Chunk-Boundary Multi-Byte Fragmentation:** Network packets and WebSocket frames fragment multi-byte UTF-8 sequences (2 to 4 bytes). If an incoming frame cuts off mid-character, standard stateless decoders treat trailing bytes as illegal sequences, emitting `\uFFFD` replacement symbols.

2. **Terminal Emulation and Character Set Mismatches:** Legacy BIOS POST and configuration setup utilities output single-byte extended ASCII (Code Page 437) to render menus, dialog boundaries, and drop shadows (e.g., `0xDA`, `0xC4`, `0xBF`). When parsed as UTF-8, these single bytes violate UTF-8 leading-byte rules, corrupting screen layout ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)).

The Intel CSME/AMT Redirection specification establishes that the host communicates its expected terminal format through the **2nd Byte of OEM Capabilities (Terminal Emulation)**:

* **Bit 0:3 – Emulation Profile:**

  * `1` – **VT52** (Standard monochrome, 2-byte escape grammar)

  * `2` – **VT100+** (ANSI/VT100 baseline with function keys F5–F14; *Note: Deprecated and unsupported in Intel CSME 14.0 and later*)

  * `3` – **VT-UTF8** (Standard streaming UTF-8 Unicode stream with OEM function key F8 mapping)

  * `4` – **PC-ANSI** (IBM PC-compatible ANSI sequence set with Code Page 437 box-drawing glyphs)

  * `5–15` – *Reserved for future architecture definitions*

---

## Comparative Analysis: Proposed Architecture vs. MeshCommander Approach

MeshCommander (`amtterminal.js`) serves as notable prior art. In MeshCommander, terminal emulation modes (VT100, PC-ANSI, VT-UTF8) can be manually switched by the user, successfully clearing visual distortion on legacy screens. During this spike, we evaluated whether to adopt MeshCommander's approach directly or proceed with the newly proposed architecture.

### Architectural Evaluation Matrix

| Evaluation Vector | MeshCommander Approach | Proposed Architecture | Architectural Justification |
| :--- | :--- | :--- | :--- |
| **Initial User Experience** | **Exclusively Manual.** The user must know the target state in advance and manually click buttons to select the right emulation mode for every session. | **Auto-Negotiated with Manual Fallback.** Automatically detects and configures the terminal mode from OEM Capabilities Bit 0:3 on session start, while retaining a toolbar dropdown. | Eliminates repetitive manual user configuration for over 90% of sessions while maintaining an escape hatch for edge cases. |
| **Multi-Byte Chunk Splitting** | **Vulnerable.** Relies on ad-hoc JavaScript byte loops. Multi-byte UTF-8 sequences cut across TCP/WebSocket packet boundaries risk emitting `\uFFFD` replacement symbols. | **Modern Streaming Web API.** Uses `TextDecoder('utf-8', { fatal: false })` with `{ stream: true }` and an explicit 3-byte ceiling buffer guardrail. | Directly resolves the primary bug tracked in [Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855) natively at the browser runtime level without brittle custom accumulators. |
| **Terminal Rendering Engine** | **Custom Bespoke Emulator.** Uses custom Canvas/DOM rendering routines written over a decade ago (`amtterminal.js`). | **Industry Standard (`xterm.js`).** Decouples character/sequence decoding in `ui-toolkit` and delegates rendering to `xterm.js`. | `xterm.js` is actively maintained, battle-tested across thousands of production terminal products, and provides hardware acceleration and accessibility support. |
| **Maintainability & Layering** | **Monolithic Coupling.** Redirection protocol, byte decoding, and UI canvas rendering are tightly coupled in a single script. | **Clean Modular Hierarchy.** Redirection (`AMTRedirector`) $\rightarrow$ Processor (`TerminalDataProcessor`) $\rightarrow$ UI Component (`ui-toolkit-angular`/`react`) $\rightarrow$ App (`sample-web-ui`). | Preserves strict separation of concerns, enabling isolated unit testing, clean component bindings, and reusable npm packages. |
| **Session Lifecycle Safety** | **No Formal Memory Guardrails.** Unbounded accumulator buffers can leak memory or bleed stale bytes across reconnects. | **Strict Lifecycle Management.** Enforces a hard 3-byte cache limit and provides deterministic `.reset()` hooks on reconnect or mode change. | Prevents stale byte bleed and memory exhaustion in unstable network conditions. |

### Architectural Conclusion
Directly adopting MeshCommander's architecture is not recommended because it would reintroduce manual friction to every session, leave the split-chunk UTF-8 fragmentation issue unresolved, and bypass the modern `xterm.js` rendering pipeline. 

Instead, the **proposed hybrid approach** adopts the core operational strength demonstrated by MeshCommander—providing a non-destructive manual dropdown to survive BIOS-to-OS boot transitions—while executing the decoding and sequence translation through modern Web Standards and the existing DMT layered architecture.

---

## Decision Drivers

* **Spike Objectives ([Issue #1855](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)):** Define an end-to-end decoding and sequence translation flow for Intel vPro and ISM devices that fixes multi-byte chunk corruption while preserving legacy BIOS display rendering.

* **Preserve Component Boundaries:** Keep decoding logic inside `TerminalDataProcessor` in `ui-toolkit` so downstream consumers (`ui-toolkit-angular`, `ui-toolkit-react`, `sample-web-ui`) remain clean wrappers.

* **Avoid Screen Distortion in Legacy BIOS:** Ensure DOS-style box-drawing characters in BIOS setup menus render correctly as crisp Unicode lines instead of broken question marks or replacement symbols.

* **Handle Network Chunks Safely:** Ensure trailing bytes cut across network packets do not crash the decoder or leak memory.

* **Auto-Select with Operator Override:** Auto-detect the terminal type on session initialization using OEM Capabilities while providing a MeshCommander-style manual dropdown for runtime transitions.

---

## Decisions

### D1 — Decouple Character Decoding from Terminal Sequence Emulation

`TerminalDataProcessor` in `ui-toolkit` will manage both a stateful byte decoder and an emulation profile based on the active terminal mode.

#### Mode 1: VT-UTF8 (OEM Bit 0:3 = 3)

* **Problem Solved:** UTF-8 characters require 1 to 4 bytes. When network frames cut off midway through a multi-byte character, standard stateless decoders treat trailing bytes as invalid, emitting `\uFFFD` replacement symbols.

* **Stream Decoding Implementation:** Employs a stateful stream decoder using native Web APIs:

```typescript
this.decoder = new TextDecoder('utf-8', { fatal: false });
const text = this.decoder.decode(incomingChunk, { stream: true });
```

Setting `{ stream: true }` instructs `TextDecoder` to hold incomplete 1- to 3-byte sequences in memory across chunk boundaries and automatically prepend them to the next incoming chunk.

* **Sequence & Keymap Behavior:** Standard ANSI/ECMA-48 escape codes pass directly to `xterm.js`. Upstream keyboard input maps function key **F8** to the OEM sequence expected by pre-boot menus (`<ESC>Oq`).

#### Mode 2: PC-ANSI / CP437 (OEM Bit 0:3 = 4)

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

#### Mode 3: VT52 (OEM Bit 0:3 = 1)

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

* **Keyboard Input:** Translates local arrow keys back into VT52 codes (`<ESC>A` through `<ESC>D`) when transmitting upstream.

#### Mode 4: VT100+ (OEM Bit 0:3 = 2)

* **Compatibility Scope:** Retained for backward compatibility with older firmware (Intel CSME < 14.0).

* **Behavior:** Operates as standard ANSI/VT100 with function keys F5–F14. On modern platforms (CSME >= 14.0), it logs a deprecation warning and runs standard ANSI handling.

---

### D2 — Dynamic UI Configuration and Selection

The UI architecture implements a hybrid approach combining hardware auto-negotiation with runtime operator override.

#### Part 1: Automatic Initialization via OEM Capabilities

* **Backend Pass-Through (MPS / Console):** MPS acts as a transparent TCP/WebSocket proxy. The OEM Capabilities structure is already transmitted over the wire by Intel AMT during the SOL session setup; no backend MPS changes are required.

* **Client Extraction in `ui-toolkit`:** During the SOL handshake (`Start Channel Reply` `0x21`), `AMTRedirector` reads the 2nd Byte of OEM Capabilities and masks the lower 4 bits:

```typescript
const oemTerminalCode = oemCapabilitiesByte & 0x0F;
```

* **Initial Mode Assignment:** Automatically selects `SolTerminalType.VT52` (1), `VT100Plus` (2), `VTUTF8` (3), or `PCANSI` (4). If Bit 0:3 is `0` or >= 5, it defaults to `VTUTF8`.

#### Part 2: Operator Override Dropdown (MeshCommander Model)

* **Toolbar Placement:** Exposed as a dropdown in the SOL action bar in `sample-web-ui` and `console`.

* **Options:** `VT-UTF8` (Modern default), `PC-ANSI` (Legacy BIOS setup), `VT52` (Serial), and `VT100+` (Legacy < CSME 14).

* **Status Badge:** Indicates "Auto (Negotiated)" when matching the hardware handshake, switching to "Manual" upon user override.

#### Part 3: Non-Destructive Runtime Switching

* **No Connection Drop:** Changing the dropdown updates the decoding strategy on `TerminalDataProcessor` without resetting or disconnecting the WebSocket/TCP redirection stream.

* **Safe Buffer Reset:** Calls `.reset()` to flush incomplete 1- to 3-byte partial character caches, avoiding stale byte pollution while retaining visible lines in `xterm.js`.

* **Keymap Synchronization:** Immediately switches upstream keyboard encoding (e.g., swapping VT52 vs. ANSI arrow keys) for subsequent keystrokes.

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

```text
┌────────────────────────────────────────────────────────┐
│               Consumer UI / Sample Web UI              │
│     [ Emulation Selector: VT-UTF8 | PC-ANSI | VT52 ]   │
└──────────────────────────┬─────────────────────────────┘
                           │ (Input / User Selection)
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

## Consequences

### Positive

* **Resolves Issue #1855:** Stateful streaming prevents multi-byte character corruption across split network packets.

* **Restores BIOS Setup Screen Fidelity:** Direct CP437 mapping ensures legacy setup menus, borders, and dialogs render as clean box lines instead of corrupt symbols ([Console Issue #530](https://github.com/device-management-toolkit/console/issues/530)).

* **Standard Compliant:** Adheres directly to Intel AMT/CSME OEM Capabilities specifications.

* **Best of Both Worlds:** Combines automatic hardware negotiation on startup with MeshCommander's proven manual override model for boot transitions.

### Negative / Trade-offs

* **CP437 Lookup Table:** Requires maintaining a static 128-entry Unicode character lookup array in `ui-toolkit`.

* **Multi-Package Release Dependency:** Changes must be released in order: `ui-toolkit` -> `ui-toolkit-angular` / `ui-toolkit-react` -> `sample-web-ui`.

---

## Implementation & Release Plan

| Step | Repository | Scope of Work | 
| :--- | :--- | :--- | 
| **Step 1** | `ui-toolkit` | Add `SolTerminalType` enum, parse OEM Capability Byte 2 in `AMTRedirector`, implement `TerminalDataProcessor` modes (VT-UTF8 streaming, CP437 lookup map, VT52 sequence translation), add buffer guardrails and `.reset()`. | 
| **Step 2** | `ui-toolkit-angular` | Update `ui-toolkit` dependency; expose `@Input() terminalType` and change emitter on the SOL component. | 
| **Step 3** | `ui-toolkit-react` | Update `ui-toolkit` dependency; expose `terminalType` prop and change handlers. | 
| **Step 4** | `sample-web-ui` & `console` | Update toolkit dependencies; add terminal selection dropdown in the SOL header/toolbar; bind selection to the terminal session. | 

---

## References

* [ui-toolkit Issue #1855: Spike: Investigate SOL Character Decoding](https://github.com/device-management-toolkit/ui-toolkit/issues/1855)

* [ui-toolkit Issue #1768: Root Terminal Character Display Issue](https://github.com/device-management-toolkit/ui-toolkit/issues/1768)

* [ui-toolkit PR #1800: UTF-8 Decoding Proof of Concept](https://github.com/device-management-toolkit/ui-toolkit/pull/1800)

* [sample-web-ui PR #3510: Sample Web UI Integration POC](https://github.com/device-management-toolkit/sample-web-ui/pull/3510)

* [Console Issue #530: BIOS Screen Distortion](https://github.com/device-management-toolkit/console/issues/530)

* [MeshCommander Terminal Implementation (`amtterminal.js`)](https://github.com/Ylianst/MeshCommander)
