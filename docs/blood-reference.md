# Blood v0.0.25 Verified Reference for Yastreb

Verified against `/Users/azgd0/.blood/bin/blood` (`blood 0.0.25`) and `/Users/azgd0/temp/kan0jo/blood-src/std`. Every syntax pattern and stdlib call below was compiled and executed with `blood check`, `blood test`, and `blood build`.

---

## 1. Multi-File Package & Module Layout

- **Manifest (`package.blood`)** at repo root. All `.blood` files recursively under `src` (default `.`) are auto-discovered — no `mod` declarations or file list needed.
- **No imports:** there is no `import`/`use` syntax. Reference items in the same namespace by bare name, `@prelude` items bare, and everything else by full dotted path (never `::`).
- **One namespace per declaration:** `namespace a.b` applies until the next `namespace` or EOF. Subdirectories like `src/format/elf.blood` can use `namespace yastreb.format` or share `namespace yastreb`.
- **No re-exports:** place shared public types in `namespace yastreb` (or `yastreb.types`) and reference them by their canonical dotted path.
- **Tests:** put in sibling `*_tests.blood` (auto-assigned to a test batch skipped by `blood build`) or inline `test "..." { ... }`.

```blood
// package.blood
Package {
    name: "yastreb"
    version: "0.1.0"
    src: "src"
    entry: "yastreb.main"
}
```

### Visibility Rules
- Mark all exported items and exported `pub struct` fields `pub`; mark internal items/fields `priv` (never leave new helpers bare).
- `priv fn helper(...)` (free function) is visible to sibling files in the **same package and exact same namespace** by bare name.
- `priv fn Type.method(...)` (companion method) is **file-private only** — sibling files in the same namespace CANNOT call it.
- `priv` fields on a `pub struct` can be read across namespaces in the same package, but construction, writes, `mut` borrows, struct updates (`..old`), and destructuring stay in the declaring namespace.
- In binary packages, `blood lint` flags `pub fn` reached only by tests with `unwired_export`. Keep test-only helpers `priv fn`.

---

## 2. Core Types, Ownership & Syntax

### Primitive & Standard Types
- **Integers:** `u8`, `u16`, `u32`, `u64`, `i8`, `i16`, `i32`, `i64` (**NO `usize` or `isize`** — all lengths and slice/Vec indices are `u64`).
- **Floats / Bool / Unit:** `f16`, `f32`, `f64`, `bool`, `()`.
- **Limits:** `std.u64.MAX`, `std.i64.MIN`, `std.u32.MAX`, etc.
- **Casts:** **NO `as` keyword.** Use methods: `x.to_u64()`, `x.to_i64()`, `x.to_u32()`, `x.to_u16()`, `x.to_u8()`, `x.to_i32()`. Integer casts never trap (narrow keeps low bits; widen uses source signedness).
- **Strings:** **`str`** (NO `String`/`Substring`). `str` is owned UTF-8 (24B, <=23B inline SSO). Borrowed view is `view str`. Concatenate with `s.push(other)` or interpolation `"$a ${b.len()}"` (**NO `+` on `str`**).
- **Collections (`@prelude`, no `std.` prefix needed):**
  - `Vec<T>`: `[]`, `Vec.new<T>()`, `Vec.with_capacity<T>(n)`, `.len()`, `.is_empty()`, `.push(move x)`, `.pop() -> T fails { NotFound }`, `.clear()`, `.truncate(n)`, `.sort()`, `.sort_by { a, b => ... }`, `.view_of() -> [T]`, `.slice_mut(a, b) -> [T]`, `.get_view(i) -> Option<view T>`, `.get_cloned(i) -> Option<T>`, `.get(i) -> T fails { NotFound }` (clones!), `v[i]` (borrows, traps OOB).
  - `Map<K, V>` (`K: Eq + Hash`, preserves insertion order until `.remove`; `.shift_remove(k)` keeps order): `Map.new()`, `.insert(move k, move v)`, `.remove(k) -> Option<V>`, `.contains(k) -> bool`, `.len()`, `.get_view(k) -> Option<view V>`, `.get_cloned(k) -> Option<V>`, `.lookup(k) -> Option<V>` (clones), `.get(k) -> V fails { NotFound }` (clones), `.keys_view() -> [K]`, `.for_each { k, v => ... }`, `.for_each_mut { k, mut v => ... }`.
  - `std.OrderedMap<K, V>` (not prelude): keeps insertion order on `.remove`.
  - `Set<T>`: `Set.new()`, `.insert(move x) -> bool`, `.remove(x) -> bool`, `.contains(x) -> bool`, `.items_view() -> [T]`.
  - `Option<T>`: `.Some(v)` / `Option.Some(v)`, `.None` / `Option.None` (never bare `Some(v)`/`None` in expressions!).
  - `Result<T, E>`: `.Ok(v)` / `Result.Ok(v)`, `.Err(e)` / `Result.Err(e)`.
  - `Box<T>`: `Box.new(move x)`, `.view()`, `.get()`, `.set(move x)`, `.take()`.
  - Byte slices/buffers: `[u8]` (borrowed), `[u8; N]` (fixed array), `b"raw"` (`[u8; N]`), `std.bytes.Bytes` (mutable growable buffer). `str`, `Vec<u8>`, `Bytes`, `[u8; N]` all auto-borrow to `[u8]` parameters.

### Structs, Enums & Derives
```blood
namespace yastreb

@derive(Copy, Eq, Ord, Hash, Show, std.Json)
@std.Json(rename_all: "snake_case")
pub enum Confidence {
    VerifiedLive      // smallest Ord rank (0)
    VerifiedStatic    // 1
    ObservedRaw       // 2
    InferredBound     // 3
    Hypothesis        // largest Ord rank (4)
}

pub fn Confidence.lowest(a: Confidence, b: Confidence) -> Confidence {
    std.num.max(a, b) // Ord orders enum variants by declaration order
}

@derive(Eq, Show, std.Json)
pub struct Anchor {
    pub handle: str
    pub epoch: u64
    pub raw_value: u64
    pub confidence: Confidence
    @std.Json(omit_empty)
    pub symbol: Option<str> = .None
    pub tags: Vec<str> = []
}
```
- **Available derives:** `Copy`, `Eq`, `Ord`, `Hash`, `Show`, `Default`, `std.Json`, `std.BitFlags`, `cli.Command`, `bind.Pack`.
- **NEVER derive or impl `Clone`, `std.Copy`, `Discard`, `Storable`, `Portable`, `Shareable`** — they are structural and `.clone()` is built in.
- **Enum construction & patterns:**
  - Unit: `.None`, `Space.File`
  - Tuple / single-field named: `.Some(x)`, `Option.Some(x)`, `.Ok(v)`, `.Err(e)`
  - Multi-field named: `.StaleEpoch { expected: 3, actual: 2 }`
  - Pattern tests: `if x is .Some(v) { ... }`, `if k is .A | .B`, `let .Some(v) = x else { return }`.
  - No `..` in positional patterns (`Pt(a, _)`, not `Pt(a, ..)`). Braced patterns allow `..` (`.Note { tag, .. }`).

### Ownership, `let`, `mut`, `move` & Linear Types
- **`let` is mutable by default** — NEVER write `let mut` (refused as `old_syntax`).
- **Parameter modes:**
  - `x: T` = read borrow (cannot mutate or move out)
  - `mut x: T` = exclusive mutable borrow (must repeat `mut` at free-function call sites: `f(mut x)`; dot-call receivers add `mut` automatically: `v.push(x)`)
  - `move x: T` = transfers ownership (repeat `move` at call sites: `close(move fd)`)
- **Zero-RC:** affine by default (`@derive(Copy)` copies bitwise; `.clone()` duplicates heap owners; `.to_owned()` / `.to_vec()` owns a view/slice).
- **Linear types (`linear struct` / `linear enum`):** MUST be consumed exactly once on EVERY path (normal exit AND `?` failure exit!). Built-in linear types: `std.os.Fd`, `std.r#test.TempDir`, `std.tasks.Task<T, E>`, `std.ReadMap`, `std.sync.Shared<T>`, `std.sync.Mutex<T>`, `std.sync.Channel<T>`.
  - Always attach `defer` / `errdefer` immediately after binding a linear handle!
  - **Design note for Yastreb providers:** if a struct stores a `linear` field like `std.os.Fd`, the struct itself becomes linear (`!Discard`) and cannot live in ordinary `Vec<T>` / `Map<K, V>` / non-linear `Result` without `T: ?Discard`. Prefer storing connection endpoints/configs (or keeping live `Fd` scoped to a transport call/session with explicit `close(move ...)`).

### Loops & Control Flow
```blood
for i in 0..n { ... }          // 0..n or 1..=n (omit `: u64` when inferred)
for x in xs { ... }            // borrows elements
for x in mut xs { ... }        // mutates in place (cannot alias xs inside)
for x in move xs { ... }       // drains Vec by ownership
while cond { ... }
while (try v.pop()).ok() is .Some(x) { ... }
loop (i: u64 = 0, acc: u64 = 0) {
    if i >= n { break acc }
    continue(i + 1, acc + i)   // must pass ALL state vars; no `recur`
}
```
- Trailing closures: `xs.sort_by { a, b => a.cmp(b) }`. In `if`/`while`/`for`/`match` headers, parenthesize closures: `if (xs.any { x => x > 0 }) { ... }`.
- Stored closures `fn(A) -> B` CANNOT capture variables, `needs`, or `fails`.

---

## 3. Traits & Polymorphism (CRITICAL FOR `RuntimeProvider`)

Blood v0.0.25 has **NO `dyn Trait`**, **NO associated types**, **NO generic trait methods**, and:

> **CRITICAL COMPILER RULE (verified live):**
> `trait` and `impl` methods **CANNOT declare `needs { ... }`** (`old_syntax: trait method cannot declare needs; traits are strictly pure — use a service and layer for capability-bearing operations`).

### Recommended Pattern for Yastreb: Tagged `enum` Dispatch (with `match move` for `mut`)
An `enum` with companion methods supports **`mut` state + `needs { std.sys.Fs, std.sys.Net, std.sys.Unix }` + `fails { YastrebError }`**, stores cleanly in structs/sessions/Vecs, and has zero overhead.

**CRITICAL `mut` TRAP in `match`:** `match p { .Mock(m) => ... }` binds `m` as an immutable borrow — calling a `mut` method on `m` is rejected (`cannot_mutate_immutable_borrow`)! Use **`match move p` and restore `p` before propagating `?`** (a `mut` parameter must be refilled on every exit path, including error returns):

```blood
namespace yastreb

pub enum RuntimeProvider {
    Mock(MockProvider)
    // Linux(LinuxProvider), Qemu(QemuProvider), Ios(IosProvider), Blackbox(BlackboxProvider)
}

pub fn RuntimeProvider.read_bytes(
    mut p: RuntimeProvider,
    addr: u64,
    size: u64,
) -> Vec<u8> needs { std.sys.Fs, std.sys.Net, std.sys.Unix } fails { YastrebError } {
    match move p {
        .Mock(m) => {
            let res: Result<Vec<u8>, YastrebError> = try m.read_bytes(addr, size)
            p = .Mock(move m) // MUST refill mut param before `?`!
            res?
        }
    }
}

pub fn RuntimeProvider.kind_name(p: RuntimeProvider) -> str {
    match p {
        .Mock(m) => m.kind_name(), // read-only match borrows fine
    }
}
```

### Pure Trait + Generic Dispatch (for pure algorithms / format parsers / mockable pure helpers)
```blood
pub trait PureReader {
    fn kind_name(p: Self) -> str
    fn read_mem(mut p: Self, addr: u64, size: u64) -> Vec<u8> fails { YastrebError }
}

pub fn read_u32<P: PureReader>(mut p: P, addr: u64) -> u32 fails { YastrebError } {
    let bs = p.read_mem(addr, 4)?
    std.bytes.load_u32_le(bs, 0)
}
```

### Open Capability-Bearing Interface (`service` + `layer`)
Use `service` + `layer` when you want DI across package boundaries (like `std.sys.Fs`). Note: layers cannot capture `mut` borrows (`layer_captures_borrow`) — only `view`/`move` values (or `Mutex`/`Shared<Mutex<T>>` for mutable state).
```blood
pub service TargetBackend {
    fn backend_name() -> str
    fn read_file(path: str) -> Vec<u8> fails { YastrebError }
}

pub layer TargetBackend.LiveFs: TargetBackend needs { std.sys.Fs } {
    fn backend_name() -> str { "live-fs" }
    fn read_file(path: str) -> Vec<u8> fails { YastrebError } {
        try { std.sys.Fs.read(path)? } catch {
            e => fail .IoError { message: "$e" },
        }
    }
}
// Caller wires at root/test: provide { std.sys.MemFs, TargetBackend.LiveFs } { ... }
```

---

## 4. Error Handling (`fails`, `?`, `??`, `try`/`catch`, `defer`/`errdefer`)

- **Signature order:** return type FIRST, then `needs { ... }`, then `fails { ... }`.
  ```blood
  pub fn load_file(path: str) -> str needs { std.sys.Fs } fails { YastrebError }
  ```
- **Error types** must be structs or enums satisfying `Discard` (NOT `str`).
- **Custom structured error enum with tagged JSON:**
  ```blood
  @derive(Eq, Show, std.Json)
  @std.Json(tag: "code", rename_all: "SCREAMING_SNAKE_CASE")
  pub enum YastrebError {
      StaleEpochError { expected: u64, actual: u64, message: str }
      ParseError { message: str }
      IoError { message: str }
  }
  // Encodes as: {"code":"STALE_EPOCH_ERROR","expected":3,"actual":2,"message":"..."}
  ```
- **Raising:** `fail .ParseError { message: "bad hex" }` infers the enum type from the unique `fails` row entry (or write `fail YastrebError.ParseError { ... }`).
- **Propagating & converting:**
  - `?` propagates failures in `fails { ... }` functions, `try` blocks, and `test` blocks. On `Result<T, E>`, `?` raises `e` into `fails { E }` or returns `.Err(e)` if the enclosing fn returns `Result<_, E>`. On `Option<T>`, `?` works ONLY in a fn returning `Option<_>`.
  - `??` supplies a fallback on failure or `.None`: `val = parse(s) ?? 0`.
  - `try expr` (with no `catch`) converts a single-error-type failing expression into `Result<T, E>`: `let r: Result<u64, YastrebError> = try parse(s)`.
  - `try { ... } catch { ... }` handles errors:
    ```blood
    try {
        std.sys.Fs.read_text(path)?
    } catch {
        std.sys.IoError { kind, path: p } => fail .IoError { message: "$p: $kind" },
        std.Malformed { at } => fail .ParseError { message: "bad utf8 at $at" },
    }
    ```
  - When a `catch` leaves multiple error types to a wildcard `e => ...`, `e` cannot be formatted with `"$e"` — give each error type its own arm or re-raise `_ => ?`.
- **`defer` / `errdefer`:** run in reverse order on fallthrough, `return`, `?`, `fail`, `break`, `continue` (not traps). `errdefer` runs ONLY on failure and cannot fail. Never use `?`/`return` inside a `defer` body (`jump_out_of_defer`); use `close_quiet` or `let _ = try ...`.

---

## 5. JSON (`std.json` IS BUILT IN — Rock-Solid RFC 8259!)

**Do NOT write a JSON parser/serializer from scratch.** `std.json` is built directly into the precompiled `std` store and supports:

1. **Typed `@derive(std.Json)`** (structs, enums, `bool`, `u8..u64`, `i8..i64`, `f32`/`f64`, `str`, `Vec<T>`, `Option<T>`, `Map<str, T>`, `std.json.Value`, `std.json.Number`):
   - `@std.Json(rename_all: "snake_case" | "camelCase" | "kebab-case" | "lowercase" | "UPPERCASE" | "PascalCase" | "SCREAMING_SNAKE_CASE")`
   - `@std.Json(rename: "wire_name")`, `@std.Json(alias: "alt")`
   - `@std.Json(omit_empty)` — omits `Option.None`, `""`, empty `Vec`, empty `Map` on encode; missing key decodes to default/empty
   - `@std.Json(tag: "code")` — internally tagged enum (`{"code":"VARIANT", ...}`)
   - `@std.Json(flatten)`, `@std.Json(transparent)`, `@std.Json(raw)`, `@std.Json(default)`, `@std.Json(deny_unknown_fields)`
   - Functions:
     - `std.json.encode<T: std.Json>(x: T) -> str` (compact)
     - `std.json.encode_pretty<T: std.Json>(x: T) -> str` (2-space indented)
     - `std.json.encode_pretty_with<T: std.Json>(x: T, opts: std.json.PrettyOptions) -> str`
     - `std.json.format_pretty(raw: str) -> str fails { std.json.Bad }`
     - `std.json.decode<T: std.Json>(text: str) -> T fails { std.json.Bad }`
     - `std.json.decode_bytes<T: std.Json>(bytes: [u8]) -> T fails { std.json.Bad }`

2. **Owned Dynamic DOM (`std.json.Value`)** — preserves insertion order deterministically:
   ```blood
   // Build dynamic object
   let b = std.json.object()
   b.push("ok", .Bool { value: true })
   b.push("epoch", std.json.Value.from_u64(7))
   b.push("handle", .Str { value: "@main" })
   b.push("none_val", .Null)
   let val: std.json.Value = b.finish()
   let compact: str = val.encode()
   let pretty: str = std.json.encode_pretty(val)

   // Parse & inspect without cloning
   let doc: std.json.Value = std.json.Value.parse(compact)?
   if doc.get_view("epoch") is .Some(ev) {
       let n: Option<u64> = ev.as_u64() // also as_i64(), as_f64(), as_bool(), as_str(), as_str_view()
   }
   // Array access: doc.at_view(i) -> Option<view std.json.Value> (prefer over .at(i)? / .get(k)? which clone!)
   ```
   - `std.json.Value` variants: `.Null`, `.Bool { value }`, `.Number { value: std.json.Number }`, `.Str { value }`, `.List { items: buf<Value> }`, `.Object { keys: buf<str>, values: buf<Value> }`.
   - Also available: `std.json.Writer` (streaming builder), `std.json.Cursor` (zero-alloc reader), `std.json.Framer` (splits streaming chunks — handy for QMP!).
   - **Note:** `src/json.blood` can be a thin helper module wrapping `std.json` (e.g., mapping `std.json.Bad` -> `YastrebError.ParseError`, formatting `0x` hex strings, deterministic key sorting if ever needed).

---

## 6. Strings, Hex Parsing/Formatting & Binary I/O

### Hex & Signed Offset Parsing
`std.num.parse_u64_radix` and `std.num.parse_i64_radix` parse raw radix digits (optional leading `+`, and `-` for `i64`), **without** `0x` prefix or `_` separators — strip those first:
```blood
pub fn parse_hex_u64(raw: str) -> u64 fails { std.Malformed, std.Overflow } {
    let t = raw.trim()
    let body = if t.starts_with("0x") { std.text.strip_prefix(t, "0x") ?? t }
        else if t.starts_with("0X") { std.text.strip_prefix(t, "0X") ?? t }
        else { t }
    std.num.parse_u64_radix(body.replace("_", ""), 16)?
}
// Signed decimal or hex:
// std.num.parse_i64("-42")?
// std.num.parse_i64_radix("-10", 16)?  // -> -16
// Cursor-based parsing on [u8]:
// std.bytes.parse_u64(src, 16, mut at)?
// std.bytes.parse_i64(src, 10, mut at)?
```

### Hex Formatting & Byte-Slice Hex Codec
- `std.text.fmt_hex_u64(val, width) -> str` (lowercase, zero-padded to at least `width`; `width = 0` gives minimal digits, `width = 16` gives 16 digits; prepend `"0x"` via `"0x${std.text.fmt_hex_u64(v, 0)}"`).
- `std.text.fmt_hex_u64_upper(val, width) -> str`
- `std.text.push_hex_u64(mut s, val, width)` / `std.bytes.Bytes.push_hex(mut b, val, width, std.enc.Case.Lower)`
- `std.enc.hex_str(bytes: [u8]) -> str` / `std.enc.hex_str_in(bytes, .Upper)` (SIMD-accelerated!)
- `std.enc.hex_decode_vec(s: str) -> Vec<u8> fails { std.Malformed }` (SIMD-accelerated! Great for GDB RSP `m`/`g` hex payloads!)
- `std.enc.hex_decode(s: str, mut out: [u8]) -> u64 fails { std.Malformed }`

### Everyday `str` / `std.text` Operations
- Dot-methods on `str`: `.len()`, `.byte(i)`, `.is_empty()`, `.starts_with(p)`, `.ends_with(p)`, `.contains(p)`, `.find(p) -> u64 fails { NotFound }`, `.find_from(p, i)`, `.push(s)`, `.trim()`, `.trim_view() -> view str`, `.split(sep) -> Vec<str>`, `.lines() -> Vec<str>`, `.replace(from, to) -> str`.
- `std.text.*`: `strip_prefix(s, p) -> str fails { NotFound }`, `strip_suffix`, `split_once(s, sep) -> std.text.Pair fails { NotFound }` (`.left`, `.right`), `rsplit_once`, `split_whitespace(s) -> Vec<str>`, `splitn(s, sep, n)`, `join(Vec<str>, sep) -> str`, `ascii_lower_str(s)`, `ascii_upper_str(s)`, `from_utf8_slice([u8]) -> str fails { Malformed }`, `from_utf8_lossy([u8]) -> str`, `push_u64(mut s, n)`, `push_i64(mut s, n)`.
- **String slicing:** write `let tail: view str = s[a..b]` (with explicit `: view str` so it borrows zero-alloc). Slicing mid-UTF-8-char traps `utf8_boundary`.

### Binary Parsing & Framing (`std.bytes`)
- **`std.bytes.Reader`** (`Copy`, zero-alloc cursor over `[u8]` — ideal for ELF, Mach-O, PE, usbmux headers):
  ```blood
  let r = std.bytes.Reader.new(data) // copy `r` anytime to bookmark!
  let magic = r.u32_le()             // -> Option<u32> (also u8, u16_{le,be}, u32_{le,be}, u64_{le,be}, i8..i64_{le,be})
  let slice = r.take(16)             // -> Option<[u8]>
  let _ = r.skip(4)                  // -> Option<()>
  let _ = r.seek(off)                // -> Option<()>
  let pos = r.pos()
  let rem = r.remaining()
  ```
- **Direct random-access loads:** `std.bytes.load_u{16,24,32,64}_{le,be}(bytes, at)` and `load_i{16,24,32,64}_{le,be}(bytes, at)`.
- **Writing binary frames (`std.bytes.Bytes` or `Vec<u8>`):**
  - `Bytes.new()`, `Bytes.with_capacity(n)`, `.push_byte(b)`, `.push_bytes(slice)`, `.push_str(s)`, `.push_u{16,24,32,64}_{le,be}(v)`, `.put_u{16,32,64}_{le,be}(at, v)`, `.consume(count)` (drops prefix and shifts tail to 0), `.view_of() -> [u8]`, `.to_str() -> str fails { Malformed }`, `Bytes.into_vec(move b) -> Vec<u8>`, `Bytes.from_vec(move v) -> Bytes`.

---

## 7. File I/O, Env, CLI Args & Processes (`std.sys.Host`)

`provide { std.sys.Host } { ... }` (use at `main` or test root) supplies:
`Fs`, `Clock`, `Process`, `Net`, `Unix`, `Dns`, `Poll`, `Signals`, `Env`, `Stdio`, `Tty`, `Random`, `TlsRoots`.
(It does **NOT** include `std.os.Libc` or `std.tasks.PoolTasks` — avoid `std.os.print`/`std.os.exit`; use `std.sys.Stdio` and `pub fn main() -> u8` instead!)

- **CLI args (`needs { std.sys.Env }`):**
  - `let args: Vec<str> = std.os.args()` — **`args[0]` is the FIRST CLI argument, NOT the program name!**
  - `std.sys.Env.arg(i) -> Option<str>`, `std.sys.Env.var(name) -> Option<str>`, `std.os.env(name) -> str fails { NotFound }`.
  - Built-in `@derive(cli.Command)` exists in `std/cli/`, or parse `std.os.args()` directly for full control over Yastreb's 8 subcommands (`connect`, `sync`, `load`, `anchor`, `rebase`, `convert`, `calc`, `verify`).
- **Stdio (`needs { std.sys.Stdio }`):**
  - `std.sys.Stdio.write_out(text)?` (`[u8]` — `str` auto-borrows; no auto newline; fails `std.sys.IoError`)
  - `std.sys.Stdio.eprintln(line)` (writes line + `\n` to stderr; infallible)
  - `std.sys.Stdio.read_in(mut buf: std.bytes.Bytes) -> u64 fails { std.sys.IoError }` (`0` = EOF)
  - `std.sys.Stdio.read_all_bytes(std.u64.MAX)?` -> `Bytes`
- **Filesystem (`needs { std.sys.Fs }`, all fail `std.sys.IoError`):**
  - `std.sys.Fs.read(path) -> Vec<u8>`
  - `std.sys.Fs.read_into(path, mut buf)`
  - `std.sys.Fs.read_text(path) -> str fails { std.sys.IoError, std.Malformed }`
  - `std.sys.Fs.write(path, bytes: Vec<u8>)` (durable atomic replace)
  - `std.sys.write_text(path, text)` (convenience wrapper)
  - `std.sys.Fs.exists(path) -> bool`, `.make_dir_all(path)`, `.list(dir) -> Vec<std.sys.DirEntry>`, `.stat(path) -> std.sys.Stat` (note: `st.len` is a struct field, no `()`!), `.remove(path)`, `.remove_tree(path)`.
  - Descriptor I/O: `let fd: std.os.Fd = std.sys.Fs.open(path, std.sys.OpenHow.Read)?` + `defer std.sys.Fs.close_quiet(move fd)` + `std.sys.Fs.read_at(fd, offset, len, mut buf)?` (positional `pread` — ideal for `/proc/<pid>/mem`!).
- **Paths (pure, no `needs`):** `std.path.join(a, b)`, `std.path.parent(p) fails { NotFound }`, `std.path.normalize(p)`, `std.path.relative(base, p)`.
- **Process (`needs { std.sys.Process }`):**
  - `let cmd = std.sys.command("prog"); std.sys.arg(mut cmd, "a"); let out = std.sys.Process.run(cmd)?` (fails `IoError`, `Nonzero`; `out.stdout`, `out.stderr`, `out.status`).

---

## 8. Networking: TCP & Unix Domain Sockets (Client + Listener)

**BOTH TCP (`std.sys.Net`) AND Unix domain sockets (`std.sys.Unix`) are built into `std` and included in `std.sys.Host`!**
- Both return linear `std.os.Fd`.
- **Important:** `std.sys.Unix` handles endpoint setup (`listen`, `connect`, `accept`, `pair`, `pair_nonblocking`, `peer`); **all byte transfer and closing for BOTH TCP and Unix sockets go through `std.sys.Net`** (`send`, `send_from`, `recv`, `recv_upto`, `set_nonblocking`, `shutdown_write`, `close`, `close_quiet`).
- `SIGPIPE` is suppressed automatically (`SO_NOSIGPIPE` on macOS, `MSG_NOSIGNAL` on Linux); writing to a closed peer fails `std.sys.IoKind.BrokenPipe`.
- Connect timeout: `std.sys.Net.connect(addr, .Some(std.os.Timespec { sec: 5, nsec: 0 }))?` (or `.None`).
- Non-blocking / readiness: `std.sys.Net.set_nonblocking(fd, true)?` (fails `IoKind.WouldBlock`), `std.sys.Net.readable(fd)?`, `std.sys.Poll` (`kqueue`/`epoll`), or wrap waits in `std.tasks.with_timeout(std.time.millis(500)) { ... }` (cancelling a task scope wakes blocked `Net`/`Unix` ops with `IoKind.Other { code: std.os.ECANCELED }`).
- **Non-blocking write trap:** `Net.send` on a non-blocking socket may partially write before failing `WouldBlock` without returning byte count — use `Net.send_from(fd, tx, from) -> u64` on non-blocking sockets.

### Verified Loopback TCP Mock Server + Client Pattern (for RSP / QMP tests)
```blood
test "loopback TCP with PoolTasks" {
    provide { std.sys.Host, std.tasks.PoolTasks } {
        let listener = std.sys.Net.listen(
            std.sys.SocketAddr.localhost(0),
            std.sys.ListenOptions { backlog: 4 },
        )?
        defer std.sys.Net.close_quiet(move listener)
        let port = std.sys.Net.local_port(listener)?

        scope {
            let srv = fork {
                let conn = std.sys.Net.accept(listener)?
                defer std.sys.Net.close_quiet(move conn)
                let rx = std.bytes.Bytes.new()
                let _ = std.sys.Net.recv(conn, mut rx)?
                std.sys.Net.send(conn, rx)?
            }
            errdefer srv.cancel() // REQUIRED: Task is linear, must be consumed on ? failure!
            let client = std.sys.Net.connect(std.sys.SocketAddr.localhost(port), .None)?
            defer std.sys.Net.close_quiet(move client)
            std.sys.Net.send(client, b"$g#67")?
            let reply = std.bytes.Bytes.new()
            let n = std.sys.Net.recv(client, mut reply)?
            assert n == 5 && reply.to_str()? == r"$g#67"
            assert srv.join() is .Ok(_)
        }
    }
}
```

### Verified Unix Domain Socket & Socketpair Pattern (for usbmuxd / QMP tests)
```blood
test "loopback Unix socket and socketpair" {
    provide { std.sys.Host } {
        // Option 1: Unnamed socketpair (zero filesystem path, great for unit tests!)
        let (a, b) = std.sys.Unix.pair()?
        defer std.sys.Net.close_quiet(move a)
        defer std.sys.Net.close_quiet(move b)
        std.sys.Net.send(a, b"usbmux")?
        let rx = std.bytes.Bytes.new()
        assert std.sys.Net.recv(b, mut rx)? == 6 && rx.to_str()? == "usbmux"

        // Option 2: Named Unix socket under /tmp (KEEP PATH SHORT: macOS UNIX_PATH_MAX = 104!)
        let dir = std.r#test.TempDir.new_in("/tmp", "yastreb")?
        defer std.r#test.TempDir.close_quiet(move dir)
        let sock_path = std.path.join(dir.path(), "s")
        let listener = std.sys.Unix.listen(sock_path, 4)?
        defer std.sys.Net.close_quiet(move listener)
        let client = std.sys.Unix.connect(sock_path)?
        defer std.sys.Net.close_quiet(move client)
        let server = std.sys.Unix.accept(listener)?
        defer std.sys.Net.close_quiet(move server)
        std.sys.Net.send(client, b"qmp")?
        let rx2 = std.bytes.Bytes.new()
        assert std.sys.Net.recv(server, mut rx2)? == 3 && rx2.to_str()? == "qmp"
    }
}
```
> **macOS Unix socket path tip:** always use `std.r#test.TempDir.new_in("/tmp", "y...")` with a short filename like `"s"` — default macOS `$TMPDIR` (`/var/folders/...`) can exceed `UNIX_PATH_MAX` (104 bytes) and fail `ENAMETOOLONG`!

---

## 9. Testing & CLI Workflow

```sh
/Users/azgd0/.blood/bin/blood check                    # typecheck & ownership across package
/Users/azgd0/.blood/bin/blood test                     # run all tests (auto-syncs disk)
/Users/azgd0/.blood/bin/blood test -k "json"           # substring filter
/Users/azgd0/.blood/bin/blood test src/foo_tests.blood # target one file
/Users/azgd0/.blood/bin/blood lint                     # soundness/style/dead-code lints
/Users/azgd0/.blood/bin/blood build --dev -o ./yastreb # fast dev binary
/Users/azgd0/.blood/bin/blood build -o ./yastreb       # optimized release binary
/Users/azgd0/.blood/bin/blood run -- verify @handle    # build + run with CLI args
/Users/azgd0/.blood/bin/blood map --sig 'std.json.*'   # inspect exact std signatures
/Users/azgd0/.blood/bin/blood show --docs std.sys.Net  # inspect symbol docs/fields
```
- **Test syntax:** `test "descriptive name" { assert ... }`. Tests infer `fails` (so `?` works directly inside `test` blocks), and wire host services with `provide { std.sys.Host } { ... }` or `provide { std.sys.MemFs } { ... }`.
- **`std.r#test.TempDir`:** note the `r#test` raw identifier because `test` is a keyword!
- **`blood test` exits `2`** if 0 tests match.
- **`assertless_test` lint:** every `test` must contain `assert`, `fail`, `?`, or call a helper named `assert*`/`expect*`/`check*`/`verify*`.

---

## 10. Top Compiler Traps & Current Omissions (Avoid These!)

1. **Reserved keywords `region`, `recur`, `test`:** NEVER name a variable, field, or module `region` (e.g. for a `MemoryRegion`!). Use `mem_region` / `seg` / `r#region`. Similarly `std.r#test.TempDir`.
2. **NO `/* */` comments:** parser rejects block comments. Use `//` and `///` only.
3. **NO `needs` on `trait` / `impl` methods:** traits are strictly pure. Use tagged `enum` dispatch (with companion methods) or `service` + `layer` for I/O providers.
4. **NO `dyn Trait`, associated types, or generic trait methods:** use `enum`, `<T: Trait>`, or `service` + `layer`.
5. **Immutable `match` bindings:** `match p { .V(x) => ... }` borrows `x` read-only. To mutate an enum payload through `mut p`, use `match move p { .V(x) => { let r = try x.op(); p = .V(move x); r? } }` so `p` is ALWAYS refilled before `?` exits.
6. **`$` string interpolation breaks GDB RSP packets:** `"$g#67"` tries to interpolate variable `g`! Write `r"$g#67"` or `"$$g#67"` in `str` literals (`b"$g#67"` byte literals do NOT interpolate). Also `"$user.name"` interpolates `user` + literal `".name"` — use `"${user.name}"`.
7. **NO `let mut`, NO `as`, NO `usize`, NO `String`, NO `::`, NO imports, NO `+` on `str`, NO `b'x'` char literals:** write plain `let`, `x.to_u64()`, `u64`, `str`, `.`, full dotted paths, `s.push(t)`, and ASCII char literals `'a'`/`'\n'`.
8. **Linear handles (`Fd`, `Task`, `TempDir`) require consumption on ALL exit paths:** always place `defer std.sys.Net.close_quiet(move fd)` or `errdefer srv.cancel()` immediately after binding so `?` never triggers `linear_not_consumed`.
9. **Checked arithmetic traps on overflow by default (even in release!):** `+`, `-`, `*`, unary `-`, and shifts `>= width` trap on overflow! For 64-bit address/pointer/PAC/TBI/sign-extension bit-twiddling and checksums, use `.wrapping_add`, `.wrapping_sub`, `.wrapping_mul`, `.checked_add` / `.checked_sub` (which fail `std.Overflow`), or annotate the function `@overflow(wrap)` when wraparound is intentional.
10. **Untyped literals (`untyped_literal`):** annotate one side (`let x: u64 = 0`, `0u8`) when context doesn't fix the integer type.
11. **`std.os.args()[0]` is the FIRST argument**, NOT `argv[0]`!
12. **Silent-clone traps:** `v.get(i)?`, `m.get(k)?`, `m.lookup(k)`, `json_val.get(k)?`, `json_val.at(i)?` all CLONE. Prefer `v.get_view(i)`, `m.get_view(k)`, `json_val.get_view(k)`, `json_val.at_view(i)`, and `let s: view str = text[a..b]`.
13. **`for x in vec` inside `defer`:** triggers `aliased_loop_source` if enclosing scope mutates `vec`; use `for i in 0..vec.len()` instead.
14. **Avoid `str.clear()` in pure code/tests:** demotes test tier from cacheable `Pure` to `HostEffectful`; use a fresh `""` or `std.bytes.Bytes.clear`.
15. **`blood lint` warnings:** `unwired_export` (public fn reached only by tests) and `unused_needs` (unused service in `needs`) are flagged. Mark internal helpers `priv fn` and list only the `needs` a function actually calls.
