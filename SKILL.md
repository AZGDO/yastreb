---
name: yastreb
description: Coordinate-grounded memory, address, binary, and blackbox verification engine. Use whenever reasoning about runtime addresses, ASLR slides, ARM64e PAC/TBI pointers, ELF/Mach-O/PE mappings, Linux/iOS/QEMU targets, or blackbox crash logs so every address is anchored, dimensionally validated, and verified against ground truth.
---

# Yastreb — Coordinate-Grounded Address & Binary Verification Skill

`yastreb` is a deterministic, machine-readable verification engine for reverse engineering, debugging, kernel/hypervisor analysis, and blackbox crash triage. Never do mental hex arithmetic on live pointers, guess ASLR bases, or reuse stale addresses across restarts — anchor every value in `yastreb`, let it enforce coordinate/epoch/alignment invariants, and read its structured JSON output.

---

## Core Concepts

### Coordinate Spaces

Every address in Yastreb belongs to one explicit coordinate space. Mixing spaces without `convert` fails with `SPACE_MISMATCH_ERROR`.

| Space | Kind | Epoch-Bound | Meaning |
| --- | --- | --- | --- |
| `file` | Static | No | Byte offset within an on-disk binary image |
| `rva` | Static | No | Relative virtual address (`static_va - static_base`) |
| `static_va` | Static | No | Preferred link-time virtual address in ELF/Mach-O/PE |
| `runtime_va` | Live | Yes | Live process virtual address (`static_va + slide`) |
| `gva` | Live | Yes | Guest virtual address inside a VM/emulator (QEMU/KVM) |
| `gpa` | Live | Yes | Guest physical address obtained by walking guest page tables |
| `hva` | Live | Yes | Host virtual address backing guest RAM in the hypervisor |

### Confidence Lattice & Inheritance Law

Every anchor, inferred region, translation, and calculation carries a grounding confidence level ordered strictly from highest to lowest:

1. `verified_live` — Confirmed against live target memory/registers/page tables in the active epoch.
2. `verified_static` — Confirmed from parsed on-disk ELF/Mach-O/PE headers, segments, or symbols (and UUID-matched when paired with live state).
3. `observed_raw` — Directly observed in a crash log, UART dump, telemetry output, or `anchor observe` record without a backing binary or live memory read.
4. `inferred_bound` — Page-aligned anonymous memory range inferred by clustering observed pointers within a single run (`[start .. >=end]`).
5. `hypothesis` — Explicitly ungrounded guess permitted only with `--hypothesis`.

**Inheritance Law:** Any derived address or arithmetic result inherits the **minimum** confidence of its operands (`Confidence.min(a, b)`).

### Epochs & Snapshot Binding

- `yastreb` maintains a monotonically increasing `epoch` (`u64`) in the session ledger (`.yastreb/session.json`, configurable via `--session <path>` or `YASTREB_SESSION`).
- Live spaces (`runtime_va`, `gva`, `gpa`, `hva`) are bound to the `epoch` in which they were observed.
- Every target restart, `exec`, PID change, ASLR base shift, or `sync` advances the `epoch`. Referencing an anchor from an older `epoch` fails with `STALE_EPOCH_ERROR`.
- On emulators (QEMU/KVM), named VM snapshots (`savevm` / `loadvm`) bind to their saved ledger epoch so restoring a snapshot restores the matching anchors and mappings instead of losing grounding.

### Pointer Normalization (`raw_value` vs `canonical_value`)

Yastreb always preserves **both** the exact observed bits (`raw_value`) and the normalized lookup address (`canonical_value`), recording every transformation in `pointer_flags`:

- **ARM64e PAC & AArch64 TBI:** Uses bit 55 to distinguish user (`0`) vs kernel (`1`) addresses, stripping upper PAC/TBI bits for user pointers and sign-extending upper bits for kernel pointers (respecting target `va_bits` / `NT_ARM_PAC_MASK`).
  - Example: `0x804200018a2144b0` -> `0x000000018a2144b0` (`pointer_flags: ["arm64e_pac_stripped", "aarch64_tbi_stripped"]`).
- **ARM32 Thumb:** Clears bit 0 (`arm_thumb_bit_cleared`) for instruction address lookups while preserving `raw_value`.
- **x86_64:** Validates canonical 48-bit sign-extension (`canonicalized_x86_64` / `non_canonical_input`).

### Platform Alignment Guards

| Platform | Default Page / Slide Alignment | Guard |
| --- | --- | --- |
| Linux / x86_64 / AArch64 4KB | `0x1000` (4 KB) | `(slide & 0xfff) == 0` |
| iOS / Apple Silicon (ARM64e) | `0x4000` (16 KB) | `(slide & 0x3fff) == 0` |
| Windows PE | `0x10000` (64 KB) | `(slide & 0xffff) == 0` |

Violations fail with `ALIGNMENT_ERROR`.

---

## Command Reference (8 Core Commands)

All commands emit deterministic JSON with `ok: true|false`, structured data, `checks`, and actionable `nudges`.

Global flags (accepted before or after any subcommand):
- `--session <path>` — session ledger JSON path (defaults to `YASTREB_SESSION` env var or `.yastreb/session.json`)
- `--compact` — emit single-line compact JSON instead of pretty-printed JSON
- `--help` / `-h`, `--version` / `-V`

### 1. `connect` — Attach to a Target or Blackbox Session

Initializes the session ledger and binds a runtime or blackbox provider.

```sh
yastreb connect --provider <linux-gdb|linux-proc|ios-lldb|ios-ips|qemu|blackbox|mock> \
  [--uri <uri>] [--gdb <uri>] [--qmp <uri>] [--udid <id>] [--pid <n>] \
  [--arch <arm64e|arm64|x86_64>] [--page-size <0x1000|0x4000>] [--pac-mask <hex>] \
  [--dump <path>] [--target <name>] [--bundle <id>] [--no-sync]
```

Supported target URIs:
- Linux local `/proc` or offline maps: `linux:pid=<pid>`, `linux-proc:pid=<pid>`, `linux-proc:<maps-path>` (`--provider linux-proc [--dump <maps>]`)
- Linux GDB/LLDB server: `linux:gdb://<host>:<port>`, `linux-gdb:gdb://<host>:<port>`, `linux:unix://<socket>` (`--provider linux-gdb`)
- QEMU/KVM dual-channel: `qemu:gdb://<host>:<port>,qmp=<host>:<port>` or `qemu:gdb://<host>:<port>,qmp=/path/to/qmp.sock` (`--provider qemu`)
- iOS live / `usbmuxd` / tunnel: `ios:usb://<udid>`, `ios:usb:pid=<pid>`, `ios-lldb:usbmux://<udid>:<port>`, `ios:gdb://<host>:<port>`, `ios:unix://<socket>`, `ios:tunnel://<json>` (`--provider ios-lldb`)
- iOS offline `.ips` crash report: `ios-ips:<path/to/crash.ips>`, `ips://<path/to/crash.ips>` (`--provider ios-ips --dump <crash.ips>`)
- Blackbox (no binary / no symbols): `blackbox:<case-or-evidence-dir>` (`--provider blackbox [--dump <uart.log>]`)
- Built-in deterministic mocks: `mock:ios`, `mock:linux` (`--provider mock`)

### 2. `sync` — Capture a Fresh Monotonic Epoch Snapshot

Refreshes live memory maps, loaded modules, build UUIDs, and CPU registers (`$pc`, `$sp`, `$fp`/`$rbp`, `$lr`), advancing `epoch` when PID or ASLR bases change. Supports named VM snapshot epoch binding (`savevm`/`loadvm`).

```sh
yastreb sync [--snapshot-save <name> [--note <text>] | --snapshot-load <name> | --snapshot-list]
```

### 3. `load` — Parse Local Binaries, Offline Dumps & Blackbox Logs

Loads static binary metadata (`ELF32`/`ELF64`, `Mach-O 64`/Fat, `PE32`/`PE32+`), offline dumps (`.ips`, `/proc/<pid>/maps`, `vmmap`, `kallsyms`/`nm`, JSON module manifests), or raw UART/crash/telemetry logs (`--format log --run <N>`, auto-detected for `.log`/`.uart`/`.txt`), extracting segments, sections, symbols, build UUID / GNU build-ID / PDB GUID, or blackbox observations.

```sh
yastreb load <path> [--format <auto|elf|elf-core|macho|pe|ips|maps|vmmap|kallsyms|symbols|log|json>] \
  [--name <mod>] [--arch <arch>] [--slide <hex>] [--base <hex>] [--run <N>]
```

### 4. `anchor` — Create, Observe, Inspect & Manage `@handle` Anchors

Binds a named handle (`@<name>`) to a grounded address in a specific space, epoch/run, and confidence tier. Top-level `yastreb observe ...` is an alias for `yastreb anchor observe ...`.

```sh
yastreb anchor define <@handle> <hex> [--space <space>] [--module <name>] [--confidence <level>] \
  [--perms <rwx>] [--provenance <src>] [--tag <tag>] [--symbol <name>] [--run <N>]
yastreb anchor observe [<@handle>] <hex> [--run <N>] [--tag <tag>] [--space <space>] \
  [--perms <rwx>] [--provenance <src>] [--note <text>]
yastreb anchor list [--current-epoch] [--space <space>] [--run <N>]
yastreb anchor show <@handle> [--allow-stale]
yastreb anchor delete <@handle>
yastreb anchor invariants [--tag <tag>]
yastreb anchor clusters [--window <hex>] [--run <N>]
```

### 5. `rebase` — Compute/Validate ASLR Slide & Refresh Handles

Pairs static binaries with live runtime bases (`runtime_va = static_va + slide`), enforces build-ID / `LC_UUID` verification (`BINARY_MISMATCH_ERROR`) and platform page-size alignment (`ALIGNMENT_ERROR`), and rebases anchors into the current epoch.

```sh
yastreb rebase --module <name> (--slide <signed-hex> | --base <hex>) \
  [--static-base <hex>] [--build-uuid <uuid>] [--page-size <N>] [--force-align] [--no-bump]
yastreb rebase <@handle> [--slide <signed-hex>] [--page-size <N>] [--force-align]
```

### 6. `convert` — Translate Explicitly Between Coordinate Spaces

Converts an address or `@handle` from one space to another (`file <-> rva <-> static_va <-> runtime_va`, `gva -> gpa -> hva`). `--from` is optional for `@handle` and required for raw hex literals. Automatically strips ARM64e PAC/TBI upper bits before lookup, uses QMP `gva2gpa` / `gpa2hva` on QEMU, and peeks live/static bytes for instruction preview.

```sh
yastreb convert <@handle|hex> [--from <space>] --to <space> [--module <name>] [--live] [--len <N>] [--hypothesis]
```

### 7. `calc` — Dimensionally Safe Pointer Arithmetic & Normalization

Evaluates pointer expressions with overflow checking, dimensional safety (rejects `addr + addr`, cross-space arithmetic, stale epochs, and cross-run blackbox subtraction), confidence inheritance (`Confidence.min`), and the blackbox anti-hallucination literal gate.

```sh
yastreb calc "<expr>" [--mode <eval|normalize>] [--space <space>] [--hypothesis] \
  [--blackbox] [--allow-stale] [--pac-mask <hex>] [--save <@handle>]
```

Supported expressions:
- `@handle + <offset>` / `@handle - <offset>` (pointer +/- signed offset -> same space & epoch)
- `@a - @b` (same-space, same-epoch/run signed delta)
- `$pc`, `$sp`, `$fp`, `$lr`, `$rip`, `$rsp`, `$rbp` register handles, parenthesized sub-expressions, and unary minus
- `--mode normalize`: canonicalizes ARM64e PAC / AArch64 TBI / Thumb pointers and prints `raw_value`, `canonical_value`, and `pointer_flags`

### 8. `verify` — Ground-Truth Verification & Live Instruction Check

Verifies a `@handle` or address against live target memory and static segment metadata: checks epoch currency (`epoch_current`), PAC canonicalization (`pac_canonical`), UUID match (`uuid_match`), platform page alignment (`page_16k_aligned` / `page_4k_aligned` / `page_64k_aligned`), live/static mapping (`mapped_live` / `mapped_static`), QEMU RAM vs MMIO classification (`mem_class`), instruction alignment (`insn_aligned`), live RAM vs disk bytes (`disk_bytes_match`), and instruction decode (`live_bytes`, `insn`).

```sh
yastreb verify <@handle|hex> [--space <space>] [--live] [--len <N>] [--allow-stale]
```

> **Exit-code contract for `verify`:** When checks run to completion, `verify` exits `0` and reports the verdict in JSON (`"ok": true` if mapped and all checks passed, `"ok": false` if any check failed). Always inspect `"ok"` and `"checks"` in stdout rather than relying on exit status alone. Hard guard/input failures (e.g. `STALE_EPOCH_ERROR`, `UNGROUNDED_BLACKBOX_LITERAL`, `NOT_FOUND_ERROR`) emit an `ErrorResponse` JSON with a non-zero exit code (`2`–`5`).

---

## Runtime, Device, Emulator & Blackbox Rules

### 1. Always Sync Before Calculating on Live Targets
- Call `connect` once at session start, and call `sync` after every target restart, `exec`, crash, or VM snapshot restore.
- Never reuse a handle from an older `epoch`. If `yastreb` returns `STALE_EPOCH_ERROR`, re-sync and recompute from the new epoch's anchors.

### 2. Platform Coordinate Rules
- **Linux devices:** Always confirm `uuid_match:ok` / build-ID match when pairing a local binary with a remote process. Never assume host `libc` matches target `libc`.
- **iOS devices (ARM64e):** Never do manual math on raw signed pointers. Pass raw pointers directly to `yastreb convert` or `calc --mode normalize` so PAC/TBI upper bits are stripped accurately for lookup. Remember iOS uses 16KB (`0x4000`) pages, not 4KB.
- **Emulators (QEMU/KVM):** Never mix `gva` (guest virtual), `gpa` (guest physical), and `hva` (host virtual). Always use `convert --from gva --to gpa` so `yastreb` walks the real guest page tables via the monitor instead of guessing direct-map offsets.

### 3. Blackbox Discipline (No Binary / No Symbols)
- Record every observed runtime address, fault PC, or crash pointer with `anchor observe --run <N>` before reasoning about it.
- Never subtract pointers collected from different runs (`run 1` vs `run 2`) when ASLR is active; only compare their page offsets (`addr & 0xfff` or `0x3fff`) to check invariance.
- Never treat an `inferred_bound` or `hypothesis` handle as a confirmed address. Always state its confidence level and verify against a new observation before building further deductions on top of it.

---

## Blackbox Evidence Workflow

When working without a binary or symbols, use `--provider blackbox`. The CLI persists all observations, inferred regions, and evidence metadata in `Ledger.blackbox_store` inside the session JSON file (`.yastreb/session.json`, or `--session <path>` / `YASTREB_SESSION`), and can also ingest raw crash/UART log files via `--dump <path>` or `load <path> --format log --run <N>` (standalone `evidence_dir` JSON persistence is also supported by `BlackboxProvider`):

```sh
# 1. Start a blackbox session (persists Ledger.blackbox_store in .yastreb/session.json)
yastreb connect --provider blackbox --target router-uart --page-size 0x1000 [--dump run1.log]

# 2. Record raw crash/UART observations tagged by role and run (handle optional; auto-assigns @obs_N)
yastreb anchor observe @obs_1 0x7f8a1240c830 --tag crash_pc --run 1   # -> @obs_1 (observed_raw)
yastreb anchor observe @obs_2 0x7f8a12400140 --tag stack_ret --run 1  # -> @obs_2 (observed_raw)
yastreb anchor observe @obs_3 0x7f910420c830 --tag crash_pc --run 2   # -> @obs_3 (observed_raw)

#    Or batch-ingest a raw UART/crash log into a specific run:
yastreb load crash_run3.log --format log --run 3

# 3. Intra-run delta succeeds; cross-run subtraction hard-fails with EPOCH_MISMATCH_ERROR
yastreb calc "@obs_1 - @obs_2"   # -> +0xc6f0 (observed_raw, run 1)
yastreb calc "@obs_1 - @obs_3"   # -> ERROR: EPOCH_MISMATCH_ERROR (run 1 vs run 2)

# 4. Cross-run page-offset invariance and inferred anonymous regions:
yastreb anchor invariants        # -> crash_pc: page_offset=0x830, consistent_across_runs(n=2)
yastreb anchor clusters          # -> anon_region_0: [0x7f8a12400000 .. >=0x7f8a1240d000] (inferred_bound)

# 5. Anti-hallucination gate: raw hex literals > 0x1000 fail UNGROUNDED_BLACKBOX_LITERAL
yastreb calc "0x7f8a12400000 + 0x20"               # -> ERROR: UNGROUNDED_BLACKBOX_LITERAL
yastreb calc "0x7f8a12400000 + 0x20" --hypothesis  # -> allowed ONLY at confidence: hypothesis
```

---

## Error Codes & Agent Recovery Actions

Structured errors emit an `ErrorResponse` JSON (`"ok": false, "error": { ... }`) with a non-zero exit code (`2`–`5`). Note that `verify` check failures return a `VerifyReport` JSON with `"ok": false` and exit code `0` (always inspect `"ok"` and `"checks"`).

| Error Code | Exit | Cause | Required Agent Action |
| --- | --- | --- | --- |
| `STALE_EPOCH_ERROR` | `3` | Handle originates from an older `epoch` than the active session. | Run `yastreb sync` (or `yastreb rebase @handle`) and recompute from the active epoch. |
| `EPOCH_MISMATCH_ERROR` | `3` | Operands belong to different epochs or different blackbox runs (`run 1` vs `run 2`). | Never subtract cross-run pointers; compare page offsets (`addr & (page_size - 1)`) or rebase to one epoch. |
| `BINARY_MISMATCH_ERROR` | `3` | Local binary GNU build-ID / Mach-O `LC_UUID` / PE GUID does not match live module. | Stop immediately; fetch/load the exact matching binary before any static-to-runtime conversion. |
| `UNGROUNDED_BLACKBOX_LITERAL` | `4` | Raw hex literal `> 0x1000` used in blackbox mode without deriving from an observed handle. | Observe the pointer via `anchor observe --run <N>`, derive from `@obs_*`, or pass `--hypothesis` explicitly. |
| `ALIGNMENT_ERROR` | `4` | Slide or address violates platform page or instruction alignment (`0x1000` / `0x4000` / `0x10000` / Thumb). | Re-check target page size, PAC/TBI normalization, and slide base before retrying. |
| `SPACE_MISMATCH_ERROR` | `4` | Operation mixed incompatible coordinate spaces (e.g. `gva` vs `gpa`, `static_va` vs `runtime_va`). | Convert explicitly via `yastreb convert --from <src> --to <dst>`. |
| `UNMAPPED_ADDRESS_ERROR` | `4` | Address falls outside all known segments, memory regions, or guest page tables. | Run `yastreb sync`, verify coordinate space, or confirm PAC/TBI stripping with `calc --mode normalize`. |
| `OVERFLOW_ERROR` | `4` | Unsigned/signed 64-bit address or delta arithmetic overflowed or underflowed. | Inspect operand signs and magnitudes; do not wrap addresses silently. |
| `VERIFICATION_FAILED_ERROR` | `3` | Hard verification failure raised as an `ErrorResponse` (note: normal `verify` check mismatches return `VerifyReport` JSON with `ok: false` and exit `0`). | Inspect `error`/`checks` and `nudges` before trusting the address. |
| `PROVIDER_ERROR` | `5` | Target backend reported a runtime/protocol error. | Check target attachment status and reconnect/resync. |
| `TRANSPORT_ERROR` | `5` | TCP, Unix socket, GDB RSP, QMP, or `usbmuxd` transport failure. | Confirm stub/monitor/tunnel availability and reconnect. |
| `NOT_FOUND_ERROR` | `5` | Referenced `@handle`, module, symbol, register, or snapshot does not exist. | List anchors/modules or `load`/`sync` the missing artifact. |
| `PARSE_ERROR` | `2` | Invalid hex/offset syntax, JSON payload, binary header, or expression grammar. | Fix the input format or check the binary/dump file integrity. |
| `INVALID_ARGUMENT_ERROR` | `2` | Invalid CLI flag, page size, handle syntax, or missing required argument. | Correct the command arguments per the Command Reference above. |
| `IO_ERROR` | `5` | Filesystem read/write failure (binary, `/proc/<pid>/mem`, ledger, or evidence file). | Check file path and permissions. |
| `UNSUPPORTED_OPERATION_ERROR` | `5` | Operation not supported by the active provider (e.g. `gva -> gpa` without QMP). | Switch to a provider supporting that capability (e.g. `qemu` with QMP). |

---

## Canonical JSON Output Contract

Verification and conversion responses follow one deterministic schema:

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

Errors always return an `ErrorResponse` envelope:

```json
{
  "ok": false,
  "error": {
    "code": "UNGROUNDED_BLACKBOX_LITERAL",
    "message": "raw address literal 0x7f8a12400000 is ungrounded in blackbox mode",
    "actual": "0x7f8a12400000",
    "hint": "record the pointer with `yastreb anchor observe 0x7f8a12400000 --run <N>` first, derive from an existing @obs_* handle, or pass `--hypothesis`"
  },
  "nudges": [
    "record the pointer with `yastreb anchor observe 0x7f8a12400000 --run <N>` first, derive from an existing @obs_* handle, or pass `--hypothesis`"
  ]
}
```
