<p align="center">
  <img src="assets/yastreb-card.png" alt="Yastreb — Coordinate-Grounded Runtime &amp; Binary Verification Engine in Pure Blood" width="100%" />
</p>

<p align="center">
  <strong>Coordinate-grounded runtime, memory, and binary verification engine in 100% pure Blood.</strong><br />
  <sub>Pure Blood v0.0.25 &middot; 111/111 Tests &middot; 8 CLI Commands &middot; 7 Coordinate Spaces &middot; Zero External Runtime Dependencies</sub>
</p>

Yastreb eliminates pointer hallucination, stale ASLR arithmetic, ARM64e PAC/TBI tag confusion, binary UUID mismatches, and cross-space address bugs across Linux devices, iOS ARM64e targets, QEMU/KVM emulators, and zero-symbol blackbox crash triage. Every handle is bound to an explicit coordinate space, execution epoch, and epistemic confidence tier, emitting deterministic JSON for both human engineers and LLM debugging agents.

---

## Why Yastreb

- **Execution Epochs & Snapshot Binding** — Every live session tracks a monotonically increasing `epoch` in `.yastreb/session.json`. Target restarts, `exec`, PID changes, or ASLR base shifts advance the epoch and hard-fail stale references with `STALE_EPOCH_ERROR`. On QEMU/KVM, named VM snapshots (`savevm` / `loadvm`) bind to their saved ledger epoch so restoring VM state restores grounded anchors instead of losing provenance.
- **PAC / TBI Canonicalization & Alignment Guards** — Preserves both `raw_value` and `canonical_value` while recording every normalization step in `pointer_flags` (`arm64e_pac_stripped`, `aarch64_tbi_stripped`, `arm_thumb_bit_cleared`, `canonicalized_x86_64`). Handles bit-55 user/kernel sign extension, `NT_ARM_PAC_MASK` and `--pac-mask` overrides, 39/47/48/52-bit VA widths, and strict platform slide alignment guards (`0x1000` Linux/x86, `0x4000` iOS/Apple Silicon, `0x10000` Windows PE).
- **Epistemic Confidence Lattice & Blackbox Discipline** — Every anchor, cluster, translation, and calculation carries an ordered confidence tier (`verified_live` → `hypothesis`) governed by `Confidence.min(a, b)`. In blackbox mode without symbols or binaries, cross-run pointer subtraction fails with `EPOCH_MISMATCH_ERROR` and ungrounded hex literals `> 0x1000` fail with `UNGROUNDED_BLACKBOX_LITERAL` unless derived from an observed handle or explicitly marked `--hypothesis`.

---

## Architecture & Coordinate Spaces

### Seven Explicit Coordinate Spaces

Every address belongs to exactly one coordinate space. Mixing incompatible spaces without an explicit `convert` fails with `SPACE_MISMATCH_ERROR`.

| Space | Kind | Epoch-Bound | Meaning |
| :--- | :--- | :---: | :--- |
| `file` | Static | No | Byte offset within an on-disk binary image |
| `rva` | Static | No | Relative virtual address (`static_va - static_base`) |
| `static_va` | Static | No | Preferred link-time virtual address in ELF, Mach-O, or PE |
| `runtime_va` | Live | Yes | Live process virtual address (`static_va + slide`) |
| `gva` | Live | Yes | Guest virtual address inside a VM or emulator (QEMU/KVM) |
| `gpa` | Live | Yes | Guest physical address obtained via guest page-table walk |
| `hva` | Live | Yes | Host virtual address backing guest RAM in the hypervisor |

### Epistemic Confidence Lattice

Arithmetic and coordinate translations always inherit `Confidence.min(a, b)`:

| Rank | Confidence | Provenance |
| :---: | :--- | :--- |
| 1 | `verified_live` | Confirmed against live target memory, registers, or page tables in the active epoch |
| 2 | `verified_static` | Confirmed from parsed on-disk ELF/Mach-O/PE headers, segments, or symbols (UUID-matched when paired) |
| 3 | `observed_raw` | Directly observed in a crash log, UART dump, telemetry output, or `anchor observe` record |
| 4 | `inferred_bound` | Page-aligned anonymous memory range inferred by clustering same-run observations (`[start .. >=end]`) |
| 5 | `hypothesis` | Explicitly ungrounded guess permitted only with `--hypothesis` |

### Key Guard & Error Codes

Structured failures emit an `ErrorResponse` JSON envelope (`"ok": false`) with actionable `nudges` (see [`SKILL.md`](SKILL.md#error-codes--agent-recovery-actions) for all 16 codes):

| Code | Exit | Trigger | Recovery |
| :--- | :---: | :--- | :--- |
| `STALE_EPOCH_ERROR` | `3` | Handle originates from an older execution epoch | Run `yastreb sync` or `yastreb rebase @handle` |
| `EPOCH_MISMATCH_ERROR` | `3` | Operands span different epochs or blackbox runs | Compare page offsets (`addr & (page_size - 1)`) or rebase |
| `BINARY_MISMATCH_ERROR` | `3` | On-disk GNU build-ID, Mach-O `LC_UUID`, or PE GUID mismatches live module | Load the exact matching binary before converting |
| `UNGROUNDED_BLACKBOX_LITERAL` | `4` | Raw hex literal `> 0x1000` used in blackbox arithmetic | Record via `anchor observe --run <N>` or pass `--hypothesis` |
| `ALIGNMENT_ERROR` | `4` | Slide or address violates `0x1000` / `0x4000` / `0x10000` / Thumb alignment | Verify platform page size and PAC/TBI normalization |
| `SPACE_MISMATCH_ERROR` | `4` | Expression mixed incompatible spaces (e.g. `gva` vs `gpa`) | Convert explicitly with `yastreb convert --from <src> --to <dst>` |
| `UNMAPPED_ADDRESS_ERROR` | `4` | Address falls outside known segments, maps, or guest page tables | Re-sync target or verify normalization with `calc --mode normalize` |

---

## Runtime Provider Matrix

All wire protocols — GDB RSP, QEMU QMP/HMP, and Apple `usbmuxd` — are implemented directly in pure Blood with zero external CLI wrappers or FFI libraries.

| Provider | CLI Flag | Transports & Channels | Capabilities |
| :--- | :--- | :--- | :--- |
| **Linux Real Devices** | `linux-gdb`, `linux-proc` | GDB RSP over TCP/Unix (`gdbserver`, `lldb-server`), `/proc/<pid>/maps`, `/proc/<pid>/mem` | Live register anchors, ELF GNU build-ID verification, live memory reads, 4 KB page guards |
| **iOS ARM64e** | `ios-lldb`, `ios-ips` | Native `usbmuxd` USB multiplexing, `debugserver` RSP, tunnel/Unix sockets, offline `.ips` | ARM64e PAC/TBI stripping, 16 KB (`0x4000`) slide alignment, Mach-O `LC_UUID` checks, crash-report parsing |
| **QEMU / KVM** | `qemu` | Dual-channel GDB RSP + QMP/HMP monitor (TCP or Unix socket) | Hardware page walks (`gva2gpa`, `gpa2hva`), `info mtree` RAM vs MMIO classification, `savevm`/`loadvm` epoch binding |
| **Blackbox Evidence** | `blackbox` | Session ledger `blackbox_store`, raw UART/crash/telemetry log ingestion | Run-scoped `observe`, cross-run page-offset `invariants`, page-aligned `clusters`, ungrounded literal gate |
| **Deterministic Mocks** | `mock` | Built-in `mock:ios` (ARM64e 16 KB + PAC) and `mock:linux` presets | Zero-setup offline verification, workflow scripting, and CI testing |

---

## Binary, Dump & Disassembly Support

| Category | Formats & Sources | Extracted Ground Truth |
| :--- | :--- | :--- |
| **Native Binaries** | `ELF32`, `ELF64`, `ET_CORE`, `Mach-O 64`, Universal Fat, `PE32`, `PE32+` | Segments/sections, preferred link bases, `.symtab`/`.dynsym`/`LC_SYMTAB`/exports, GNU build-ID, `LC_UUID`, PDB GUID, `NT_ARM_PAC_MASK` |
| **Memory Maps & Dumps** | Apple `.ips`, Linux `/proc/<pid>/maps`, macOS/iOS `vmmap`, `/proc/kallsyms`, `nm`, raw UART/crash logs, JSON manifests | Runtime image bases, ASLR slides, RWX permissions, symbol addresses, run-tagged blackbox observations |
| **Instruction Decoding** | Pure-Blood `AArch64` (4-byte fixed) & `x86_64` decoders ([`src/format/disasm.blood`](src/format/disasm.blood)) | Live RAM vs on-disk byte comparison (`disk_bytes_match`), instruction alignment checks, mnemonic previews |

---

## The 8-Command CLI Surface

Global flags (`--session <path>` or `YASTREB_SESSION`, `--compact`, `--help`, `--version`) are accepted before or after any subcommand. Default ledger path: `.yastreb/session.json`.

| Command | Role |
| :--- | :--- |
| `connect` | Initialize session ledger and attach to a live, emulator, dump, mock, or blackbox provider |
| `sync` | Refresh memory maps, modules, UUIDs, and register anchors (`$pc`, `$sp`, `$fp`, `$lr`), or save/load VM snapshots |
| `load` | Parse local ELF/Mach-O/PE binaries, `.ips`/`maps`/`vmmap`/`kallsyms` dumps, or blackbox UART/crash logs |
| `anchor` | `define`, `observe`, `list`, `show`, `delete` `@handle` anchors; compute blackbox `invariants` and `clusters` |
| `rebase` | Pair static binaries with live bases, verify build UUID + page alignment, and rebase handles into the active epoch |
| `convert` | Translate explicitly across spaces (`file <-> rva <-> static_va <-> runtime_va`, `gva -> gpa -> hva`) with byte peeking |
| `calc` | Evaluate dimensionally safe pointer expressions (`@a + off`, `@a - @b`, registers) or `--mode normalize` PAC/TBI pointers |
| `verify` | Run full ground-truth verification: epoch freshness, PAC strip, UUID parity, alignment, mapping, RAM-vs-disk bytes, disassembly |

### 1. iOS ARM64e PAC Canonicalization & Live Verification

```sh
# Attach to an iOS ARM64e target (or deterministic built-in preset `mock:ios`)
./target/yastreb connect --provider mock --uri mock:ios

# Anchor a raw PAC-signed runtime pointer — upper bits are preserved AND stripped automatically
./target/yastreb anchor define @dyld_target_fn 0x804200018a2144b0 --space runtime_va --module libobjc.A.dylib

# Verify epoch freshness, PAC canonicalization, LC_UUID parity, 16KB page alignment, and live disassembly
./target/yastreb verify @dyld_target_fn --live
```

```json
{
  "ok": true,
  "epoch": 3,
  "handle": "@dyld_target_fn",
  "raw_input": "0x804200018a2144b0",
  "canonical_value": "0x18a2144b0",
  "space": "runtime_va",
  "confidence": "verified_live",
  "module": "libobjc.A.dylib",
  "build_uuid": "11223344-5566-7788-99aa-bbccddeeff00",
  "slide": 69206016,
  "context": {
    "segment": "__TEXT",
    "perms": "r-x",
    "symbol": "_objc_msgSend",
    "live_bytes": "3f0000f16d010054",
    "insn": "cmp x1, #0"
  },
  "checks": [
    { "name": "uuid_match", "passed": true, "detail": "ok" },
    { "name": "mapped_live", "passed": true, "detail": "ok (r-x)" }
  ],
  "nudges": [
    "[INFO] Stripped arm64e PAC/TBI bits from 0x804200018a2144b0 -> 0x18a2144b0."
  ],
  "pointer_flags": ["arm64e_pac_stripped", "aarch64_tbi_stripped"]
}
```

### 2. QEMU / KVM Guest-to-Host Translation & Snapshot Binding

```sh
# Connect to dual-channel QEMU GDB stub + QMP monitor
./target/yastreb connect --provider qemu \
  --uri "qemu:gdb://127.0.0.1:1234,qmp=/tmp/qemu-qmp.sock" --arch x86_64

# Walk real guest page tables (gva -> gpa -> hva) instead of guessing direct-map offsets
./target/yastreb convert 0xffffffff81004000 --from gva --to gpa --live
./target/yastreb convert 0x0000000001004000 --from gpa --to hva

# Bind named VM snapshots to ledger epochs so restoring state restores matching handles
./target/yastreb sync --snapshot-save pre_trigger --note "before ioctl trigger"
./target/yastreb sync --snapshot-load pre_trigger
```

### 3. Blackbox Evidence Workflow (No Binary / No Symbols)

```sh
# Start a blackbox session and record run-scoped crash/UART observations
./target/yastreb connect --provider blackbox --target router-uart --page-size 0x1000
./target/yastreb anchor observe @obs_1 0x7f8a1240c830 --tag crash_pc  --run 1
./target/yastreb anchor observe @obs_2 0x7f8a12400140 --tag stack_ret --run 1
./target/yastreb anchor observe @obs_3 0x7f910420c830 --tag crash_pc  --run 2

# Same-run delta succeeds; cross-run subtraction hard-fails with EPOCH_MISMATCH_ERROR
./target/yastreb calc "@obs_1 - @obs_2"
./target/yastreb calc "@obs_1 - @obs_3"   # -> EPOCH_MISMATCH_ERROR

# Detect cross-run page-offset invariance and infer page-aligned anonymous regions
./target/yastreb anchor invariants        # -> crash_pc: page_offset=0x830 (n=2)
./target/yastreb anchor clusters          # -> anon_region_0 [0x7f8a12400000 .. >=0x7f8a1240d000]

# Anti-hallucination gate: raw hex literals > 0x1000 fail UNGROUNDED_BLACKBOX_LITERAL
./target/yastreb calc "0x7f8a12400000 + 0x20"               # -> UNGROUNDED_BLACKBOX_LITERAL
./target/yastreb calc "0x7f8a12400000 + 0x20" --hypothesis  # -> allowed only at confidence: hypothesis
```

---

## LLM / Agent Skill Integration

Yastreb ships with a ready-to-load agent skill specification in [`SKILL.md`](SKILL.md) defining the complete **Runtime, Device, Emulator & Blackbox Discipline**:

- Always run `sync` after restarts, `exec`, crashes, or snapshot restores — never reuse stale-epoch handles.
- Pass raw ARM64e signed pointers straight to `convert` or `calc --mode normalize` rather than performing mental bit-masking.
- Keep `gva`, `gpa`, and `hva` strictly separated on QEMU/KVM via monitor-backed `convert`.
- Record blackbox crash/UART pointers with `anchor observe --run <N>` before reasoning, compare only page offsets across ASLR runs, and inspect both `"ok"` and `"checks"` in `verify` JSON output.

---

## Build, Test & Lint

Requires the [Blood](docs/blood-reference.md) compiler `v0.0.25` (`blood`).

```sh
# Type-check & ownership-check the entire package
blood check --all-errors

# Execute all 111 unit and integration tests
blood test

# Run static soundness and style lints
blood lint

# Build an optimized native binary
blood build --release --opt 2 -o target/yastreb
```

---

## Project Structure

```text
yastreb/
├── package.blood              # Pure Blood package manifest (zero external dependencies)
├── SKILL.md                   # LLM / agent integration & verification discipline
├── docs/
│   └── blood-reference.md     # Verified Blood v0.0.25 syntax & stdlib reference
├── assets/
│   ├── yastreb-mark.svg       # Adaptive dark/light 5-primitive vector brand mark
│   ├── yastreb-card.html      # Self-contained 1280×640 hero card source
│   └── yastreb-card.png       # Retina 2× (2560×1280) README hero card
└── src/
    ├── main.blood             # Executable entry point
    ├── lib.blood              # Public package surface
    ├── types.blood            # 7 coordinate spaces, confidence lattice, handles, reports
    ├── error.blood            # 16 structured error codes & JSON ErrorResponse envelopes
    ├── json.blood             # Deterministic canonical JSON parser & serializer
    ├── normalize.blood        # ARM64e PAC / AArch64 TBI / Thumb / x86_64 canonicalizer
    ├── ledger.blood           # Monotonic epoch ledger, register anchors, snapshot binding
    ├── calc.blood             # Dimensional pointer expression evaluator & literal gate
    ├── provider.blood         # Provider trait dispatch & mock:ios / mock:linux presets
    ├── cli.blood              # 8-command CLI parser, dispatcher & JSON formatter
    ├── format/                # Pure-Blood binary, dump & instruction decoders
    │   ├── elf.blood          # ELF32/ELF64 & ET_CORE (build-ID, NT_ARM_PAC_MASK)
    │   ├── macho.blood        # Mach-O 64 & Universal Fat (LC_UUID, segments, symtab)
    │   ├── pe.blood           # PE32 / PE32+ (sections, exports, PDB GUID)
    │   ├── dumps.blood        # .ips, /proc/<pid>/maps, vmmap, kallsyms, UART/crash logs
    │   └── disasm.blood       # AArch64 & x86_64 lightweight instruction decoder
    ├── transport/             # Pure-Blood native protocol implementations
    │   ├── rsp.blood          # GDB / LLDB Remote Serial Protocol (TCP & Unix sockets)
    │   ├── qmp.blood          # QEMU Machine Protocol & HMP command bridge
    │   └── usbmux.blood       # Apple usbmuxd plist multiplexing & debugserver attach
    └── providers/             # Target runtime & blackbox backends
        ├── linux.blood        # Linux gdbserver + /proc/<pid> provider
        ├── ios.blood          # iOS ARM64e usbmuxd/debugserver + offline .ips provider
        ├── qemu.blood         # Dual-channel QEMU/KVM GDB + QMP provider
        └── blackbox.blood     # Run-scoped observation, invariance & clustering engine
```

---

## Regenerating the Hero Card

Render [`assets/yastreb-card.html`](assets/yastreb-card.html) to `assets/yastreb-card.png` at Retina 2× (`2560×1280`) via headless Chrome (`--window-size=1280,640 --force-device-scale-factor=2`).
