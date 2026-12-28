# Yastreb (Pure Blood v0.0.25)

Yastreb is a coordinate-grounded memory, address, and binary verification engine implemented in **100% pure Blood** (zero external runtime tools or FFI dependencies). It prevents pointer hallucination, stale ASLR offsets, PAC/TBI tag confusion, binary UUID mismatches, and cross-space arithmetic bugs across Linux, QEMU, iOS/ARM64e, and blackbox crash/dump workflows.

## Architecture Overview

- **Core Schema & Errors** (`src/types.blood`, `src/error.blood`, `src/json.blood`):
  - Seven explicit coordinate spaces: `file`, `rva`, `static_va`, `runtime_va`, `gva`, `gpa`, `hva`.
  - Ordered confidence lattice: `verified_live > verified_static > observed_raw > inferred_bound > hypothesis` (arithmetic inherits `Confidence.min(a, b)`).
  - Structured SCREAMING_SNAKE_CASE error codes (`STALE_EPOCH_ERROR`, `EPOCH_MISMATCH_ERROR`, `BINARY_MISMATCH_ERROR`, `UNGROUNDED_BLACKBOX_LITERAL`, `ALIGNMENT_ERROR`, `SPACE_MISMATCH_ERROR`, `UNMAPPED_ADDRESS_ERROR`, etc.) with machine-readable JSON envelopes and actionable nudges.
- **Pointer Normalization Engine** (`src/normalize.blood`):
  - ARM64e PAC / AArch64 TBI / MTE canonicalization with bit-55 user/kernel sign extension, `NT_ARM_PAC_MASK` & `--pac-mask` overrides, and 39/47/48/52-bit VA widths.
  - x86_64 LA48/LA57 canonical validation, ARM32 Thumb bit clearing, and platform slide alignment guards (`0x1000` Linux/x86, `0x4000` iOS/Apple Silicon, `0x10000` Windows PE).
- **Session Ledger & Dimensional Calculator** (`src/ledger.blood`, `src/calc.blood`):
  - Monotonic session `epoch` tracking with hard `STALE_EPOCH_ERROR` enforcement, auto-registered live register anchors (`$pc`, `$sp`, `$fp`/`$rbp`, `$lr`), ELF build-ID & Mach-O `LC_UUID` verification, VM named snapshot epoch binding (`savevm`/`loadvm`), and deterministic canonical JSON persistence.
  - Dimensional expression evaluator (`@handle + offset`, `@a - @b`, `--mode normalize`) with blackbox anti-hallucination gating for ungrounded hex literals `> 0x1000`.
- **Binary Parsers, Transports & Providers** (`src/provider.blood`, `src/format/*`, `src/transport/*`, `src/providers/*`):
  - Pure-Blood ELF32/64/core, Mach-O 64/Fat, PE32/PE32+, `.ips`/`/proc/<pid>/maps`/`vmmap`/`kallsyms` parsers, and lightweight AArch64/x86_64 instruction decoder.
  - Pure-Blood GDB RSP, QEMU QMP/HMP, and Apple `usbmuxd` transports backing `LinuxProvider`, `QemuProvider`, `IosProvider`, `BlackboxProvider`, and `MockProvider`.
- **CLI** (`src/cli.blood`, `src/main.blood`):
  - Eight commands: `connect`, `sync`, `load`, `anchor`, `rebase`, `convert`, `calc`, `verify`.

## Build, Test & Lint

Requires Blood compiler `v0.0.25` (`blood`).

```sh
# Type-check & ownership-check the full package
blood check

# Run the entire test suite
blood test

# Filter tests by substring
blood test -k "normalize"

# Run static lints
blood lint

# Build native executable
blood build -o ./yastreb
```

## CLI Quickstart

Global flags (`--session <path>` or `YASTREB_SESSION`, `--compact`, `--help`, `--version`) are accepted before or after any subcommand. Default session path: `.yastreb/session.json`.

```sh
# 1. Connect to a target (or use built-in mock presets `mock:ios` / `mock:linux`)
./yastreb connect --provider mock --uri mock:ios

# 2. Define a grounded anchor (PAC/TBI bits are automatically stripped & recorded)
./yastreb anchor define @dyld_target_fn 0x8042000104204000 --space runtime_va --module SpringBoard

# 3. Evaluate dimensional pointer arithmetic or normalize raw PAC pointers
./yastreb calc "@dyld_target_fn + 0x10" --save @callee
./yastreb calc 0x804200018a2144b0 --mode normalize

# 4. Translate across coordinate spaces with live byte peeking
./yastreb convert @dyld_target_fn --to static_va

# 5. Verify epoch freshness, UUID parity, page alignment, permissions, live RAM vs disk bytes, and disassembly
./yastreb verify @dyld_target_fn --live
./yastreb verify 0x8042000104204100 --live

# 6. Load local ELF / ELF-core / Mach-O / PE / .ips / /proc/maps / vmmap / kallsyms / blackbox logs
./yastreb load /path/to/binary --format auto
./yastreb load /path/to/uart.log --format log --run 1

# 7. Rebase with platform page-alignment & UUID verification
./yastreb rebase --module SpringBoard --slide 0x05004000 --build-uuid 11223344-5566-7788-99aa-bbccddeeff00

# 8. Save & restore VM/session epoch snapshots without invalidating handles
./yastreb sync --snapshot-save pre_trigger
./yastreb sync --snapshot-load pre_trigger
```
