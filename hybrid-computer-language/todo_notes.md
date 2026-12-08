# Bytecode as the Safe Host: A Book on Compilers That Run Anywhere and Trust Nothing

---

## Preface

This book is about a specific architectural choice: **put the bytecode interpreter on the application side, not the system side.** The interpreter becomes a *compile object* — a portable, self-contained program the host application links or loads — and that placement is what buys safety, portability, and control simultaneously.

The choice is not new. The JVM did it, .NET did it, WebAssembly is doing it now. What is new, and what this book argues, is that the *reason* to do it has shifted. Historically bytecode was chosen for portability ("write once, run anywhere"). Today the stronger argument is **safety**: an application-side interpreter is a controlled program that can run untrusted code on multiple platforms while the host retains every lever — memory, threads, syscalls, time, and the ABI itself.

The book covers how to build such a compiler end to end, and how to let a *runner* choose the backend: LLVM for native speed, or an internal portable format (we will call ours **AIR**, after the abstract intermediate representation) modeled on Microsoft's MSIL — a stack-based, verifiable, typed instruction set designed for validation before execution.

---

# Part I — Why the Interpreter Belongs on the Application Side

## Chapter 1: The placement argument

A compiler can emit three things: native machine code, bytecode for an external VM, or bytecode for an interpreter *you ship inside your application*. The third option is the one this book defends, and the defense rests on four properties that only application-side placement gives you together.

**1. The trust boundary is yours to draw.** When the interpreter is a library your application loads, the boundary between "trusted host" and "untrusted program" is a function call. You control what crosses it. When the interpreter is a system VM, the boundary is an OS process or a syscall interface you do not own and cannot audit at the granularity you need.

**2. Every capability is a vtable entry.** An application-side interpreter exposes syscalls, file access, network, clocks, and randomness as *host functions the embedder registers*. If the host registers none, the untrusted program can compute but cannot act. This is the single most powerful safety property in the design, and it is impossible to retrofit onto a native-code path.

**3. The interpreter is a compile object.** It is ordinary portable C or C++ (or Rust, or Zig) that builds on Linux, macOS, Windows, WASM, and embedded targets from one source tree. There is no per-platform syscall layer to port, because the interpreter does not make syscalls — it calls host functions the embedder supplied.

**4. The verifier runs before execution, on the host's terms.** Bytecode can be *statically validated* — typed, stack-balanced, control-flow-checked — before a single instruction executes. Native code cannot be validated this way. This is the property MSIL was built around and the property that makes application-side execution genuinely safer than "run this .so and hope."

The rest of Part I develops each of these.

## Chapter 2: What "secure and controlled" actually means

"Secure" is a word that hides four distinct guarantees. An application-side interpreter must state which it provides:

- **Memory safety.** Untrusted code cannot read or write outside its own heap. Enforced by the verifier (bounds and types are checked before execution) and by the runtime's allocator (every object lives in a host-owned arena).
- **Control-flow integrity.** Untrusted code cannot jump to arbitrary addresses or call arbitrary functions. Enforced by the verifier (jump targets are basic-block labels) and by the call mechanism (calls go through a typed function table, never through raw pointers).
- **Capability confinement.** Untrusted code cannot invoke host capabilities that were not registered. Enforced by the import table — the only way out of the sandbox is a named, typed, embedder-supplied host function.
- **Resource confinement.** Untrusted code cannot consume unbounded memory, CPU, or wall-clock time. Enforced by the runtime — the interpreter counts instructions, the allocator counts bytes, the scheduler counts time, and each can be capped per task.

Native code gives you *none* of these by construction. It gives you what the OS gives you: pages, threads, and syscalls. An application-side interpreter gives you all four, because the interpreter sits *between* the program and the machine and can enforce rules on every instruction.

## Chapter 3: Portability as a byproduct

The portability story is simpler than it is usually made to sound. The interpreter is portable because it is *portable code*. The bytecode format is portable because it is *data*. What is not portable — syscalls, threading primitives, clocks — is exactly what the interpreter abstracts behind host functions.

This yields a clean three-layer model, which the rest of the book uses:

```
+--------------------------------------------------+
|  Untrusted program (bytecode / AIR)              |   portable data
+--------------------------------------------------+
|  Interpreter + verifier (compile object)         |   portable code
+--------------------------------------------------+
|  Host function table (embedder-supplied)         |   platform-specific
+--------------------------------------------------+
```

Only the bottom row changes per platform. The interpreter and the verifier build unchanged everywhere, and the bytecode travels unchanged everywhere. A program verified on Linux is verified on Windows because the verifier is the same code.

## Chapter 4: The two backends — native and portable

A runner may execute bytecode in two ways:

- **Interpret it directly.** The interpreter is the executor. Slow but simple, fully portable, fully controlled.
- **JIT or AOT it to native code.** LLVM, or a lighter JIT, translates bytecode to machine code for speed.

This book argues a specific policy: **the verifier is mandatory on both paths.** Bytecode that fails verification never reaches LLVM and never reaches the interpreter. This is the design .NET adopted with MSIL, and it is what makes native-code execution of untrusted bytecode defensible at all.

The portable alternative to LLVM is an internal format — **AIR** — that plays the role MSIL plays: typed, stack-based, verifiable, and executable by the reference interpreter. A runner that wants maximum safety runs AIR directly. A runner that wants speed JITs AIR through LLVM, *after* verification, with the same host-function table wired in. The two paths differ only in performance, not in the security model.

---

# Part II — The Bytecode Format

## Chapter 5: Design principles for a verifiable instruction set

A bytecode designed for safety differs from one designed only for compactness. Six principles, each learned from MSIL, the JVM, and WebAssembly:

1. **Typed stack machine.** Every value on the evaluation stack has a static type; every instruction declares its stack effect. Verification reduces to simulating the stack with types.
2. **Structured control flow.** Jumps target basic-block labels, never raw offsets. The verifier reconstructs the control-flow graph and checks it is well-formed.
3. **Explicit locals and no raw pointers.** Locals are typed slots. References to heap objects are *handles* (indices into a host-owned table), never addresses. There is no way to express "load from address X."
4. **Bounded, checked memory.** Arrays carry lengths; every index is checked at execution. The verifier checks the *type* of the index; the runtime checks the *value*.
5. **Typed imports and exports.** The only way out is the import table. Each import has a declared signature; the host supplies a matching function or the program does not load.
6. **Separate metadata from code.** Type tables, method tables, and import tables are sections the verifier reads *before* execution. Code does not self-describe at runtime.

AIR adopts all six. The result is a format whose static verifier is a few hundred lines and whose dynamic safety follows from the verifier plus a small number of runtime checks.

## Chapter 6: The AIR instruction set

AIR is a stack-based bytecode with typed locals, a fixed instruction encoding, and a compact metadata section. The instruction families are:

- **Constants and locals:** `push.i32`, `push.i64`, `push.f64`, `push.str`, `ldloc`, `stloc`.
- **Arithmetic and logic:** typed `add`, `sub`, `mul`, `div`, `rem`, `and`, `or`, `xor`, `shl`, `shr`, plus comparisons producing `bool`.
- **Control flow:** `br label`, `br_if label`, `br_table`, `call method_idx`, `ret`, `switch`.
- **Heap and objects:** `new type_idx`, `ldfld field_idx`, `stfld field_idx`, `ldarr`, `starr`, `len`, `isinst type_idx`, `castclass type_idx`.
- **Calls and capabilities:** `callimport import_idx` — the *only* way to reach the host.
- **Diagnostics:** `panic code`, used by the verifier's inserted checks.

Every instruction is a single opcode byte plus fixed-width operands (or a length-prefixed operand for strings and tables). The encoding is chosen so the verifier can decode forward without backtracking and so a disassembler is trivial.

## Chapter 7: The metadata sections

A verified format needs data the code refers to but does not contain inline. AIR defines five sections, all validated before code:

- **Type table.** Every object type: name, field list (name, type, offset), method list (name, signature, entry point). This is the AIR analog of MSIL's type metadata and is what lets `isinst`/`castclass` be checked.
- **Method table.** Every function: signature, locals, max stack, body offset. The verifier reads `max stack` and rejects any body that could exceed it.
- **Import table.** Every host capability: name, signature. The embedder must supply a matching function for each, or loading fails.
- **Export table.** Every entry point the host may call, with its signature.
- **String and constant pool.** Immutable data referenced by `push.str` and similar.

All five are *typed data*, not code. The verifier treats them as ground truth and checks the code against them. A file whose code disagrees with its metadata fails to load.

## Chapter 8: The verifier

The verifier is the heart of the safety model. It is a static analysis over each method body that establishes six facts before any instruction runs:

1. **Decodability.** Every byte belongs to a known instruction; operands are in range.
2. **Stack balance.** Every control-flow join point has a single stack height and single type per slot. This is the hardest check and the one MSIL's design makes tractable.
3. **Local typing.** Every `ldloc`/`stloc` matches the declared local type.
4. **Jump targets.** Every branch targets a basic-block boundary and stays within the body.
5. **Type correctness.** Every instruction's operands match its declared signature; `call` matches the method table; `ldfld`/`stfld` match the type table; `callimport` matches the import table.
6. **Heap discipline.** Every object access goes through a handle or array that the type system says exists.

The verifier is *conservative*: it rejects anything it cannot prove safe. This is a feature, not a limitation. A conservative verifier means a malicious program cannot smuggle a type confusion past it by being clever. The price is that some legitimate programs must be rewritten; the benefit is that the runtime never has to guess.

The verifier runs *once per method at load time*. Its output is a verified method table plus, optionally, a summary the JIT can use to skip re-checking.

---

# Part III — The Compiler

## Chapter 9: Front end — from source to typed AST

The compiler front end is the part every compiler book covers, and this book does not re-derive it. What matters here is the *contract with the verifier*: the front end must produce a typed AST in which every expression has a static type, every declaration is resolved, and every name refers to a metadata index.

Two design choices are worth stating because they interact with safety:

- **Type checking is complete before bytecode generation.** There is no "trust the programmer" path. A program that type-checks on the front end is the only program that can reach AIR generation.
- **The front end owns the abstract-to-class lowering** discussed in the companion design: class layouts, vtables, and field offsets are computed here and emitted into the type table. The verifier and runtime then trust the type table absolutely.

## Chapter 10: Middle end — from typed AST to AIR

The middle end lowers the typed AST to AIR in three passes:

1. **CFG construction.** Expressions and control constructs are lowered to basic blocks. Every branch becomes a `br`/`br_if`/`br_table` to a label; the CFG is explicit.
2. **Stack scheduling.** Each basic block is lowered to a stack program that balances at entry and exit. The scheduler is *constrained* by the verifier's rules: it may not introduce an unbalanced join, because that would fail verification.
3. **Metadata emission.** Types, methods, imports, exports, and constants are collected into the five sections, with all indices resolved.

The key discipline is that **the middle end is verifier-aware**. The verifier's rules are not a post-hoc filter; they are the target the middle end compiles against. This is why AIR is easier to compile to than a raw assembly: the compiler has a formal specification of "well-formed" to hit.

## Chapter 11: Back end 1 — the reference interpreter

The reference interpreter executes AIR directly. It is the simplest executor and the one that defines correctness for every other backend. It is:

- **A stack machine loop.** `fetch → decode → execute`, with the evaluation stack as an array of typed cells.
- **Handle-based.** Object references are indices into a host-owned object table. There are no raw addresses.
- **Checked.** Every array index, every cast, every null reference is checked at the point of use, with a `panic` on failure.
- **Instrumentable.** The loop has a hook per N instructions; the host uses it for time limits, cancellation, and tracing.

The reference interpreter is the *definition* of AIR semantics. If the JIT and the interpreter disagree, the interpreter is correct and the JIT is a bug. This is the same relationship MSIL's reference interpreter has with its JIT, and it is what makes multi-backend execution safe.

## Chapter 12: Back end 2 — the LLVM JIT/AOT path

The LLVM path translates verified AIR to LLVM IR, then to native code. It is where speed comes from, and it is where the safety argument has to be stated most carefully.

The policy this book recommends:

- **Verification is a precondition.** The LLVM backend runs only on AIR that passed verification. It never sees unverified code.
- **Checks are preserved unless proven redundant.** Array bounds, null checks, and casts are lowered to LLVM IR *with* their checks. An optimization pass may remove a check only when it can prove it redundant *from verified type information* — not from a guess.
- **The host-function table is the only exit.** Imports lower to indirect calls through the embedder-supplied table. There is no inline syscall path.
- **Handles stay handles.** Object references remain indices into the host table; the JIT does not "optimize" them into raw pointers. This is a deliberate cost: it keeps the sandbox intact and keeps the object table as the single source of truth for memory.

The result is a JIT that is faster than the interpreter and *exactly as safe*, because it executes the same verified semantics with the same capability table and the same object model. The performance difference is real; the security difference is zero.

## Chapter 13: The runner — choosing a backend

The runner is the component that decides how to execute AIR. It is the seam the book's subtitle references. A runner has three jobs:

1. **Load and verify.** Read the AIR file, validate every section, run the verifier over every method. Fail closed.
2. **Select a backend.** Interpreter, LLVM JIT, or LLVM AOT, chosen by policy (speed, memory, startup latency) or by the embedder.
3. **Wire the host table.** Resolve every import against embedder-supplied functions. A missing import is a load failure, not a runtime surprise.

A well-designed runner makes the backend choice *invisible to the security model*. The same verified program, run by any backend, sees the same capabilities and is subject to the same checks. This is the property that lets an application ship the interpreter by default and enable the JIT as an optimization, without changing its trust model.

---

# Part IV — The Host Application

## Chapter 14: Embedding the interpreter as a compile object

The interpreter ships as a compile object — a static or shared library with a small C ABI. The embedding contract has four functions:

- `engine_load(bytes) -> module_handle` — load, verify, and register.
- `engine_link(module, imports) -> linked_handle` — bind imports; fail if any are missing.
- `engine_call(linked, export, args) -> result` — invoke an export.
- `engine_free(handle)` — release.

The embedder supplies the import table as an array of `{name, signature, function_pointer}`. Everything the untrusted program can do is in that array. If the embedder wants a pure calculator, it supplies `arithmetic` and nothing else. If it wants a plugin system, it supplies `filesystem` scoped to a directory. The capability model is the import table, and the import table is the embedder's to write.

## Chapter 15: Threading and resources in the host

The host owns threading. Untrusted code requests a task via an import the embedder chose to supply (`thread.spawn`), and the runtime schedules it on the host pool. The untrusted code cannot create an OS thread, cannot exceed the pool, and cannot outlive a cancellation. The same pattern covers memory (an arena the host sizes), wall-clock (an instruction budget the host sets), and I/O (only through registered imports).

This is where the application-side placement pays its largest dividend. In a system-VM model, resource limits are per-process and coarse. In an embedded-interpreter model, limits are per-*call*, which is what a host actually wants when it runs thousands of small untrusted programs.

## Chapter 16: The safety discussion, stated plainly

The book's central safety claim can now be stated exactly:

> An application-side bytecode interpreter provides memory safety, control-flow integrity, capability confinement, and resource confinement for untrusted code, on every platform it compiles for, *because* the interpreter sits between the program and the machine and enforces each of these on every instruction, with the verifier establishing the static facts before execution and the runtime establishing the dynamic ones during it.

Each clause maps to a mechanism the book has described: memory safety to the verifier's typing plus the runtime's checks and arena; control-flow integrity to structured branches and the function table; capability confinement to the import table; resource confinement to the host's per-call limits; portability to the compile-object model; and the "because" to the placement decision itself.

The claim is strong precisely because it is *conditional*: it holds for bytecode that passes verification and for hosts that wire their import table deliberately. The book has been careful to state those conditions rather than wave them away.

---

# Part V — Building It

## Chapter 17: A reference implementation, module by module

The final part walks the construction of a reference implementation in portable C++20:

- **`air/format.hpp`** — the file format: section headers, instruction encoding, metadata structures.
- **`air/verifier.cpp`** — the static verifier, method by method.
- **`air/interp.cpp`** — the reference interpreter.
- **`air/llvm_backend.cpp`** — AIR-to-LLVM lowering.
- **`air/loader.cpp`** — the C ABI the host links.
- **`air/host.hpp`** — the import-table contract the embedder fills in.

Each module is small, testable in isolation, and has a single contract with its neighbors. The verifier is the only module that can *reject* a program; every other module assumes verification has passed and is written accordingly.

## Chapter 18: Testing the safety properties

The safety properties of Chapters 2 and 16 become test obligations:

- **Verifier rejection tests.** A corpus of hand-crafted malformed AIR files, one per rule, each of which must be rejected at load.
- **Differential tests.** The interpreter and the LLVM backend must produce identical results on the same verified programs, including on error paths.
- **Capability tests.** Programs that attempt imports not in the table must fail to link, not fail at runtime.
- **Resource tests.** Programs that loop forever, allocate without bound, or spawn without limit must be terminated by the host's limits, not by the OS.
- **Portability tests.** The same corpus runs on every target the interpreter compiles for, with identical results.

These tests are the book's proof obligations. A compiler that passes them has earned the safety claim; one that does not has only asserted it.

## Chapter 19: When to JIT, when to interpret, when to AOT

The closing chapter turns to practice. Interpret by default: it is the safest, the most portable, and the easiest to reason about. JIT when profiling shows a hot path and the host can afford the memory. AOT when the program is known in advance and startup latency matters — and never forget that AOT still runs *after* verification, on the same capability table, with the same object model.

The backend choice is an optimization. The safety model is fixed. That separation is the book's final and most practical lesson: **the placement decision (application-side), the format decision (verified AIR), and the backend decision (interpreter or LLVM) are independent, and a well-built system lets each be made on its own merits.**

---

## Appendix A — AIR opcode summary

# Appendix A — AIR Opcode Summary

Complete one-page reference. Every opcode, its encoding, its stack effect, and its verifier rule.

**Notation.** Stack effects read bottom-to-top: `… a b → … c` means the instruction pops `b` then `a` and pushes `c`. Types: `i8 i16 i32 i64 f32 f64` are primitives; `ref T` is a handle to an object of type `T`; `arr T` is a handle to an array of `T`; `str` is a handle to an immutable string; `bool` is `i8` restricted to 0/1; `⊥` is the bottom (unreachable) type; `*` is a wildcard the verifier unifies. Operands are fixed-width unless marked `u16`/`u32` (index operands) or `str16` (length-prefixed string).

**Global verifier rules (apply to every opcode).** (V1) The stack height at every join point must agree across all predecessors. (V2) Every operand index must be in range for its table. (V3) An instruction is never executed with `⊥` beneath it except after unconditional `br`/`ret`/`panic`/`throw`. (V4) The per-method `max_stack` declared in the method table must be ≥ the maximum height the verifier computes. (V5) No instruction may access memory except through a `ref`/`arr`/`str` handle or a local slot.

---

## A.1 Constants and literals

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `nop` | 0x00 | — | `… → …` | Trivial. |
| `push.i8` | 0x01 | `imm8` | `… → … i8` | Height +1 ≤ `max_stack`. |
| `push.i16` | 0x02 | `imm16` | `… → … i16` | Same. |
| `push.i32` | 0x03 | `imm32` | `… → … i32` | Same. |
| `push.i64` | 0x04 | `imm64` | `… → … i64` | Same. |
| `push.f32` | 0x05 | `imm32` | `… → … f32` | Same. |
| `push.f64` | 0x06 | `imm64` | `… → … f64` | Same. |
| `push.true` | 0x07 | — | `… → … bool` | Same. |
| `push.false` | 0x08 | — | `… → … bool` | Same. |
| `push.null` | 0x09 | — | `… → … ref *` | Pushes null of polymorphic ref type; unifies with any `ref`. |
| `push.str` | 0x0A | `u32 pool_idx` | `… → … str` | `pool_idx` in string pool; entry is valid UTF-8. |
| `push.i32.const` | 0x0B | `u32 const_idx` | `… → … i32` | `const_idx` in constant pool; entry is `i32`. |
| `push.i64.const` | 0x0C | `u32 const_idx` | `… → … i64` | Entry is `i64`. |
| `push.f64.const` | 0x0D | `u32 const_idx` | `… → … f64` | Entry is `f64`. |

## A.2 Locals

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `ldloc` | 0x10 | `u16 slot` | `… → … T` | `slot < locals_count`; `T = locals[slot]`. |
| `stloc` | 0x11 | `u16 slot` | `… T → …` | `slot < locals_count`; popped type must equal `locals[slot]`. |
| `ldloc.a` | 0x12 | `u8 slot` | `… → … T` | `slot < 256` and `< locals_count`. |
| `stloc.a` | 0x13 | `u8 slot` | `… T → …` | `slot < 256`; type must match. |
| `ldloc.0`–`ldloc.3` | 0x14–0x17 | — | `… → … T` | `locals_count ≥ n+1`. |
| `stloc.0`–`stloc.3` | 0x18–0x1B | — | `… T → …` | Same; type must match. |
| `ldarg` | 0x1C | `u16 arg` | `… → … T` | `arg < params_count`; `T = params[arg]`. |
| `starg` | 0x1D | `u16 arg` | `… T → …` | Same; type must match. |

## A.3 Stack manipulation

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `pop` | 0x20 | — | `… v → …` | Height ≥ 1. |
| `dup` | 0x21 | — | `… v → … v v` | Height ≥ 1; both copies share type. |
| `swap` | 0x22 | — | `… a b → … b a` | Height ≥ 2. |
| `rot3` | 0x23 | — | `… a b c → … b c a` | Height ≥ 3. |

## A.4 Integer arithmetic

Each op has typed variants `i8 i16 i32 i64`. Stack effect is identical per variant; only the type differs.

| Opcode | Hex (per type) | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `add` | 0x30–0x33 | — | `… T T → … T` | Both pops equal `T`; pushes `T`. |
| `sub` | 0x34–0x37 | — | `… T T → … T` | Same. |
| `mul` | 0x38–0x3B | — | `… T T → … T` | Same. |
| `div` | 0x3C–0x3F | — | `… T T → … T` | Same; runtime inserts divide-by-zero `panic 0x02`. |
| `rem` | 0x40–0x43 | — | `… T T → … T` | Same; runtime inserts divide-by-zero `panic 0x02`. |
| `neg` | 0x44–0x47 | — | `… T → … T` | Unary; type must be `T`. |
| `and` | 0x48–0x4B | — | `… T T → … T` | Same. |
| `or` | 0x4C–0x4F | — | `… T T → … T` | Same. |
| `xor` | 0x50–0x53 | — | `… T T → … T` | Same. |
| `not` | 0x54–0x57 | — | `… T → … T` | Unary. |
| `shl` | 0x58–0x5B | — | `… T i32 → … T` | Shift amount is `i32`; value is `T`. |
| `shr` | 0x5C–0x5F | — | `… T i32 → … T` | Same (arithmetic shift for signed, logical for unsigned `u*` variants if added). |
| `ushr` | 0x60–0x63 | — | `… T i32 → … T` | Same; logical shift. |

## A.5 Floating-point arithmetic

Each op has `f32` and `f64` variants.

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `add` | 0x70–0x71 | — | `… F F → … F` | Both pops equal `F`; pushes `F`. |
| `sub` | 0x72–0x73 | — | `… F F → … F` | Same. |
| `mul` | 0x74–0x75 | — | `… F F → … F` | Same. |
| `div` | 0x76–0x77 | — | `… F F → … F` | Same; IEEE-754 semantics, no runtime check. |
| `rem` | 0x78–0x79 | — | `… F F → … F` | Same. |
| `neg` | 0x7A–0x7B | — | `… F → … F` | Unary. |
| `abs` | 0x7C–0x7D | — | `… F → … F` | Unary. |
| `sqrt` | 0x7E–0x7F | — | `… F → … F` | Unary. |
| `min` | 0x80–0x81 | — | `… F F → … F` | Binary. |
| `max` | 0x82–0x83 | — | `… F F → … F` | Binary. |

## A.6 Conversions

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `i32.trunc.i8` | 0x90 | — | `… i32 → … i8` | Pop is `i32`. |
| `i32.trunc.i16` | 0x91 | — | `… i32 → … i16` | Pop is `i32`. |
| `i64.trunc.i32` | 0x92 | — | `… i64 → … i32` | Pop is `i64`. |
| `i32.extend.i8` | 0x93 | — | `… i8 → … i32` | Pop is `i8`. |
| `i32.extend.i16` | 0x94 | — | `… i16 → … i32` | Pop is `i16`. |
| `i64.extend.i32` | 0x95 | — | `… i32 → … i64` | Pop is `i32`. |
| `f32.demote.f64` | 0x96 | — | `… f64 → … f32` | Pop is `f64`. |
| `f64.promote.f32` | 0x97 | — | `… f32 → … f64` | Pop is `f32`. |
| `f32.conv.i32` | 0x98 | — | `… i32 → … f32` | Pop is `i32`. |
| `f32.conv.i64` | 0x99 | — | `… i64 → … f32` | Pop is `i64`. |
| `f64.conv.i32` | 0x9A | — | `… i32 → … f64` | Pop is `i32`. |
| `f64.conv.i64` | 0x9B | — | `… i64 → … f64` | Pop is `i64`. |
| `i32.trunc.f32` | 0x9C | — | `… f32 → … i32` | Pop is `f32`; runtime may `panic` on non-representable values (see A.14). |
| `i32.trunc.f64` | 0x9D | — | `… f64 → … i32` | Same. |
| `i64.trunc.f64` | 0x9E | — | `… f64 → … i64` | Same. |
| `bitcast.i32.f32` | 0x9F | — | `… f32 → … i32` | Pop is `f32`. |
| `bitcast.f32.i32` | 0xA0 | — | `… i32 → … f32` | Pop is `i32`. |
| `bitcast.i64.f64` | 0xA1 | — | `… f64 → … i64` | Pop is `f64`. |
| `bitcast.f64.i64` | 0xA2 | — | `… i64 → … f64` | Pop is `f64`. |

## A.7 Comparisons

Integer comparisons: variants `i8 i16 i32 i64` (0xB0–0xB3). Float comparisons: variants `f32 f64` (0xB4–0xB5). All produce `bool`.

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `eq` | 0xB0–0xB5 | — | `… T T → … bool` | Both pops equal `T`. |
| `ne` | 0xB6–0xBB | — | `… T T → … bool` | Same. |
| `lt` | 0xBC–0xC1 | — | `… T T → … bool` | Same; floats: `lt` is ordered-less-than. |
| `le` | 0xC2–0xC7 | — | `… T T → … bool` | Same. |
| `gt` | 0xC8–0xCD | — | `… T T → … bool` | Same. |
| `ge` | 0xCE–0xD3 | — | `… T T → … bool` | Same. |
| `ref.eq` | 0xD4 | — | `… ref T ref U → … bool` | Both refs; types may differ (handle equality). |
| `ref.isnull` | 0xD5 | — | `… ref T → … bool` | Pop is ref. |

## A.8 Control flow

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `br` | 0xE0 | `u16 label` | `… → ⊥` | `label` is a valid basic-block start; current block becomes unreachable after; predecessor join check (V1) at `label`. |
| `br_if` | 0xE1 | `u16 label` | `… bool → …` | Pop is `bool`; fall-through and `label` both must have matching stack height/type (V1). |
| `br_table` | 0xE2 | `u16 n, u16 labels[n], u16 default` | `… i32 → ⊥` | Pop is `i32`; all `labels` and `default` valid; all targets must agree (V1). |
| `call` | 0xE3 | `u16 method_idx` | `… params → … ret` | `method_idx` in method table; popped types equal `params` in order; pushes `ret` (or nothing if void). |
| `callvirt` | 0xE4 | `u16 method_idx` | `… ref T params → … ret` | As `call`, with a `ref T` beneath params; `T` must declare the method. |
| `callimport` | 0xE5 | `u16 import_idx` | `… params → … ret` | `import_idx` in import table; popped types equal `params`; pushes `ret`. **The only capability exit.** |
| `ret` | 0xE6 | — | `… ret → ⊥` | Popped type equals method return type (or nothing if void). |
| `switch` | 0xE7 | `u16 n, u16 labels[n]` | `… i32 → …` | Pop is `i32`; all labels valid; falls through to next block; all targets + fall-through must agree (V1). |
| `unreachable` | 0xE8 | — | `… → ⊥` | Trivial; block becomes `⊥`. |

## A.9 Objects and fields

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `new` | 0xF0 | `u16 type_idx` | `… → … ref T` | `type_idx` in type table; `T = types[type_idx]`; zero-initialized. |
| `newarr` | 0xF1 | `u16 type_idx` | `… i32 → … arr T` | `type_idx` in type table; pop is `i32` length; runtime checks ≥ 0; `T` is element type. |
| `ldfld` | 0xF2 | `u16 field_idx` | `… ref T → … F` | `field_idx` resolves to `F` declared in `T` or a base of `T`. |
| `stfld` | 0xF3 | `u16 field_idx` | `… ref T F → …` | Same; popped `F` matches field type. |
| `ldfld.a` | 0xF4 | `u8 field_idx` | `… ref T → … F` | As `ldfld`, `field_idx < 256`. |
| `stfld.a` | 0xF5 | `u8 field_idx` | `… ref T F → …` | As `stfld`, `field_idx < 256`. |
| `ldarr` | 0xF6 | `u16 elem_type` | `… arr T i32 → … E` | Pop is `i32` index; `E = elem_type` must equal `T`; runtime bounds-check → `panic 0x03`. |
| `starr` | 0xF7 | `u16 elem_type` | `… arr T i32 E → …` | `E` equals `T`; runtime bounds-check → `panic 0x03`. |
| `ldarr.i8` | 0xF8 | — | `… arr i8 i32 → … i32` | Specialized: loads byte, zero-extends to `i32`. |
| `starr.i8` | 0xF9 | — | `… arr i8 i32 i32 → …` | Specialized: stores low byte of `i32`. |
| `ldarr.i32` | 0xFA | — | `… arr i32 i32 → … i32` | Specialized. |
| `starr.i32` | 0xFB | — | `… arr i32 i32 i32 → …` | Specialized. |
| `len` | 0xFC | — | `… arr T → … i32` | Pop is array handle; pushes its length. |
| `str.len` | 0xFD | — | `… str → … i32` | Pop is `str`; pushes byte length. |
| `str.char` | 0xFE | — | `… str i32 → … i32` | Pops index; runtime bounds-check; pushes Unicode scalar value. |

## A.10 Type tests and casts

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `isinst` | 0x100 | `u16 type_idx` | `… ref * → … ref T` | `type_idx` valid; result may be null. Pushes `ref T`. |
| `castclass` | 0x101 | `u16 type_idx` | `… ref T → … ref T` | `type_idx` valid; runtime verifies dynamic type of object matches or is a subtype; else `panic 0x04`. |
| `box` | 0x102 | `u16 type_idx` | `… V → … ref T` | `V` is a primitive; `T` is a boxed type whose field is `V`. |
| `unbox` | 0x103 | `u16 type_idx` | `… ref T → … V` | `T` is a boxed type; `V` is its field type. |

## A.11 Strings

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `str.concat` | 0x110 | — | `… str str → … str` | Both pops `str`. |
| `str.eq` | 0x111 | — | `… str str → … bool` | Both pops `str`. |
| `str.hash` | 0x112 | — | `… str → … i32` | Pop `str`. |
| `str.sub` | 0x113 | — | `… str i32 i32 → … str` | Pops start, length; runtime bounds-checks; else `panic 0x03`. |

## A.12 Memory and GC-adjacent ops

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `alloc` | 0x120 | — | `… i32 → … handle` | Pop is size; runtime caps against host arena; failure → `panic 0x05`. **Only if host enables raw alloc; usually replaced by `new`.** |
| `free` | 0x121 | — | `… handle → …` | Pop is handle; no-op under arena allocator. |
| `memcpy` | 0x122 | — | `… handle handle i32 → …` | Host-bounded copy; runtime checks lengths. |

## A.13 Diagnostics and traps

All traps terminate the current method with the given `error_t.code`; no value is returned.

| Opcode | Hex | Encoding | Stack effect | Verifier rule |
|---|---|---|---|---|
| `panic` | 0x130 | `u8 code` | `… → ⊥` | Code is a recognized `code_t` value. |
| `throw` | 0x131 | `u16 type_idx` | `… ref T → ⊥` | `T` is a subtype of the engine's `Error` type; block becomes `⊥`. |
| `assert` | 0x132 | `u8 code` | `… bool → …` | Pop `bool`; runtime `panic code` if false. |
| `breakpoint` | 0x133 | — | `… → …` | Debug hook; no-op unless host registers a handler. |
| `trace` | 0x134 | `u32 pool_idx` | `… → …` | Debug-only; `pool_idx` in string pool. |

## A.14 Runtime-checked instructions

These have no verifier rule beyond type-correctness; the *runtime* inserts a check that may trap. This table is the checklist for the LLVM backend's "preserve the check" discipline.

| Instruction | Runtime check | Trap code |
|---|---|---|
| `div` (integer) | divisor ≠ 0 | 0x02 |
| `rem` (integer) | divisor ≠ 0 | 0x02 |
| `ldarr`/`starr` | index ≥ 0 and < length | 0x03 |
| `str.sub`, `str.char` | range within bounds | 0x03 |
| `castclass` | dynamic type matches | 0x04 |
| `newarr` | length ≥ 0 and within arena cap | 0x05 |
| `alloc` | size within arena cap | 0x05 |
| `i32.trunc.f32` etc. | value representable in target range | 0x06 |
| `call`/`callvirt`/`callimport` | host-supplied pointer non-null (link-time check) | 0x07 |
| `ldfld`/`stfld` on ref | ref non-null | 0x01 |

## A.15 Encoding conventions

- **Opcode width.** One byte for opcodes 0x00–0xFE; `0xFF` is an escape prefix followed by a `u16` extended opcode (used by A.10–A.13). Disassemblers render extended opcodes as `0x100`, `0x101`, etc.
- **Operand order.** Big-endian in the on-disk format; native-endian in memory after load. The loader normalizes.
- **Index widths.** `u8` for the `.a` and `.0–.3` short forms; `u16` for general forms. Table sizes are capped at 65535 entries, which the format enforces at load.
- **`max_stack` declaration.** Every method declares its maximum evaluation-stack height in the method table; the verifier enforces (V4). The reference interpreter allocates exactly `max_stack` cells, so no dynamic stack growth is ever needed.
- **`max_locals` declaration.** Every method declares its local-slot count; the verifier enforces (V3 and A.2 rules).

## A.16 Verifier decision procedure (one paragraph)

The verifier performs a forward dataflow over each method body's control-flow graph, treating each basic-block entry as a join point. The lattice element is a vector of stack-slot types of length `max_stack` plus the local-slot types (fixed) plus a reachability bit. The transfer function for each opcode is the table above. At each join, the meet is: reachable ∧ (heights equal) ∧ (each slot unifies). The fixed point is reached in at most `O(blocks × max_stack)` iterations. A method passes iff every reachable instruction's transfer function is defined and every declared operand index is in range. Any unreachable instruction is ignored (allowed but never executed). The verifier's output is the same method table plus a per-block "stack shape" summary that the LLVM backend uses to skip re-deriving types.

---

## A.17 Summary counts

| Family | Opcode range | Count |
|---|---|---|
| Constants & literals | 0x00–0x0D | 14 |
| Locals | 0x10–0x1D | 14 |
| Stack | 0x20–0x23 | 4 |
| Integer arithmetic | 0x30–0x63 | 52 |
| Float arithmetic | 0x70–0x83 | 20 |
| Conversions | 0x90–0xA2 | 19 |
| Comparisons | 0xB0–0xD5 | 38 |
| Control flow | 0xE0–0xE8 | 9 |
| Objects & fields | 0xF0–0xFE | 15 |
| **Subtotal (1-byte)** | 0x00–0xFE | **185** |
| Type tests & casts (ext) | 0x100–0x103 | 4 |
| Strings (ext) | 0x110–0x113 | 4 |
| Memory (ext) | 0x120–0x122 | 3 |
| Diagnostics (ext) | 0x130–0x134 | 5 |
| **Subtotal (extended)** | 0x100–0x134 | **16** |
| **Total opcodes** | | **201** |

Every opcode in this table has a defined stack effect and a defined verifier rule, and every runtime-checked instruction is listed in A.14 with its trap code. The set is closed: additions require a format-version bump.

## Appendix B — The import-table ABI

# Appendix B — The Import-Table ABI

The exact C ABI an embedder implements to host an AIR module. This appendix is normative: an implementation that does not match it is not an AIR host.

**Scope.** This appendix defines (B.1) the C types shared across the boundary, (B.2) the struct layouts and their alignment/offset guarantees, (B.3) the calling convention, (B.4) error propagation, (B.5) the import-table contract and link rules, (B.6) the embedder's lifecycle obligations, (B.7) worked examples, and (B.8) the conformance checklist.

---

## B.1 The shared C types

All types below are declared in `air/host.h`. They are `extern "C"` when included from C++. They use only `stdint.h` types and are ABI-stable across compilers, platforms, and AIR format versions within `ENGINE_ABI = 1`.

```c
/* air/host.h — AIR import-table ABI, v1 */

#pragma once
#include <stdint.h>
#include <stddef.h>

#define AIR_ABI_V1 1u

/* ---- primitive value types ---------------------------------------- */

typedef enum air_vtype {
    AIR_VOID    = 0,
    AIR_I8      = 1,
    AIR_I16     = 2,
    AIR_I32     = 3,
    AIR_I64     = 4,
    AIR_F32     = 5,
    AIR_F64     = 6,
    AIR_BOOL    = 7,
    AIR_STR     = 8,    /* handle to immutable string      */
    AIR_REF     = 9,    /* handle to object                */
    AIR_ARR     = 10,   /* handle to array                 */
    AIR_HANDLE  = 11,   /* opaque host handle (see B.2.6)  */
    AIR_RAWPTR  = 12,   /* opaque 64-bit token, never deref */
} air_vtype;

/* ---- error codes: identical to code_t in object.hpp -------------- */

typedef enum air_code {
    AIR_OK              = 0,
    AIR_NOT_FOUND       = 1,
    AIR_ABI_MISMATCH    = 2,
    AIR_VERSION_MISMATCH= 3,
    AIR_SYMBOL_MISSING  = 4,
    AIR_GRAMMAR_INVALID = 5,
    AIR_PARSE_ERROR     = 6,
    AIR_ANALYSIS_ERROR  = 7,
    AIR_JIT_ERROR       = 8,
    AIR_RUNTIME_ERROR   = 9,
    AIR_CANCELLED       = 10,
    AIR_CONFLICT        = 11,
    AIR_OUT_OF_MEMORY   = 12,
    AIR_NOT_REENTRANT   = 13,
    AIR_TRAP            = 14,   /* runtime-inserted panic         */
} air_code;

/* ---- error record: flat, fixed-size, no ownership ----------------- */

typedef struct air_error {
    air_code    code;            /* 4 bytes                         */
    uint32_t    stage;           /* 4 bytes: 0=package..5=runtime   */
    uint32_t    trap;            /* 4 bytes: trap subcode (A.14)    */
    uint32_t    reserved;        /* 4 bytes: zero                   */
    uint64_t    detail;          /* 8 bytes: handler-defined value  */
    const char* message;         /* 8 bytes: NUL-terminated, may be
                                    NULL; lifetime = handler's call   */
} air_error;                     /* total 32 bytes, align 8         */

/* ---- result: value + error, trivially copyable ------------------- */

typedef struct air_result {
    air_vtype   type;            /* 1 byte: AIR_VOID if none        */
    uint8_t     is_ok;           /* 1 byte: 1 = success             */
    uint16_t    _pad;            /* 2 bytes: zero                   */
    uint32_t    _pad2;           /* 4 bytes: zero                   */
    union {
        int8_t    i8;
        int16_t   i16;
        int32_t   i32;
        int64_t   i64;
        float     f32;
        double    f64;
        uint8_t   b;
        uint64_t  handle;        /* STR, REF, ARR, HANDLE, RAWPTR   */
    } v;                         /* 8 bytes                         */
    air_error   err;             /* 32 bytes                        */
} air_result;                    /* total 48 bytes, align 8         */

/* ---- host capability table --------------------------------------- */

typedef struct air_import {
    const char*  name;           /* NUL-terminated, e.g. "fs.read"  */
    const char*  signature;      /* NUL-terminated, "(str,i32)->..." */
    uint32_t     n_params;       /* redundant with signature; checked */
    uint32_t     flags;          /* AIR_IMP_* below                 */
    void*        fn;             /* function pointer (B.3)          */
} air_import;

#define AIR_IMP_THREAD_SAFE   0x0001u   /* may be called concurrently  */
#define AIR_IMP_NORETURN      0x0002u   /* never returns normally      */
#define AIR_IMP_BLOCKING      0x0004u   /* may block; scheduler may pin */
#define AIR_IMP_CANCELLABLE   0x0008u   /* should poll task_cancelled() */

typedef struct air_import_table {
    uint32_t          abi;       /* must equal AIR_ABI_V1           */
    uint32_t          count;
    const air_import* entries;
    void*             user;      /* opaque; passed back to fn (B.3) */
} air_import_table;

/* ---- embedder-facing API ----------------------------------------- */

typedef struct air_engine air_engine;         /* opaque */
typedef struct air_module air_module;         /* opaque */
typedef struct air_link   air_link;           /* opaque */

air_engine* air_engine_new(const air_import_table* imports);
void        air_engine_free(air_engine* e);

air_module* air_module_load(air_engine* e, const void* bytes, size_t len,
                            air_error* out);
air_link*   air_module_link(air_module* m, air_error* out);
air_result  air_link_call(air_link* l, const char* export_name,
                          const air_result* args, uint32_t n_args);
void        air_link_cancel(air_link* l);
void        air_module_free(air_module* m);
void        air_link_free(air_link* l);
```

---

## B.2 Struct layout, alignment, and offsets

Every struct below has a **guaranteed layout**. Hosts may assume it; the engine asserts it at startup with `static_assert` in the loader's init. Offsets are byte offsets from the start of the struct on all 64-bit platforms; on 32-bit targets only `handle` and pointers shrink to 4 bytes, and the loader re-asserts.

### B.2.1 `air_vtype`

`sizeof = 4, align = 4`. Values are exactly as listed; any value outside the enum range is a load error.

### B.2.2 `air_code`

`sizeof = 4, align = 4`. Values mirror `engine::code_t` one-to-one (design doc §1). `AIR_TRAP` is the only code the *interpreter/JIT* raises for `panic`/`throw`; hosts never raise it.

### B.2.3 `air_error`

```
offset  field      size  notes
  0     code         4    air_code
  4     stage        4    0..5 (package..runtime)
  8     trap         4    subcode for AIR_TRAP (A.14 table)
 12     reserved     4    must be zero
 16     detail       8    handler-defined (e.g. errno on fs errors)
 24     message      8    const char*, may be NULL
                                lifetime = duration of handler's frame
sizeof = 32, align = 8
```

Rules:
- `message` is **borrowed**, never owned by the engine. The handler must keep it valid until the handler returns.
- `reserved` must be zero; the engine treats non-zero as a contract violation and degrades to `AIR_RUNTIME_ERROR`.
- `detail` is opaque to the engine; it is propagated to the calling AIR program only if the program imports a `get_last_detail()` capability (host's choice).

### B.2.4 `air_result`

```
offset  field      size  notes
  0     type         1    air_vtype of v
  1     is_ok        1    0 = error, 1 = ok
  2     _pad         2    zero
  4     _pad2        4    zero
  8     v            8    union (interpret per type)
 16     err         32    air_error
sizeof = 48, align = 8
```

Rules:
- If `is_ok == 1`, `err` is zero-initialized and ignored.
- If `is_ok == 0`, `type` and `v` are zero and `err` is meaningful.
- `v.handle` is only valid for `type ∈ {STR, REF, ARR, HANDLE, RAWPTR}` and only when `is_ok == 1`.
- The result is trivially copyable; there is no ownership transfer, no destructor.

### B.2.5 `air_import`

```
offset  field      size  notes
  0     name         8    const char*
  8     signature    8    const char*, "(...)->..."
 16     n_params     4    must equal parsed arity of signature
 20     flags        4    AIR_IMP_*
 24     fn           8    function pointer, non-NULL
sizeof = 32, align = 8
```

### B.2.6 `air_import_table`

```
offset  field      size  notes
  0     abi          4    must equal AIR_ABI_V1
  4     count        4    number of entries
  8     entries      8    const air_import*
 16     user         8    opaque, passed to every import call
sizeof = 24, align = 8
```

The table is **owned by the embedder** and must outlive the `air_engine`. The engine does not copy entries; it reads them at `air_engine_new` and again at each `air_module_link` (to re-validate arity).

### B.2.7 Handles are not pointers

`AIR_STR`, `AIR_REF`, `AIR_ARR`, `AIR_HANDLE`, and `AIR_RAWPTR` are **opaque 64-bit tokens**, not pointers. The engine's object table maps them to storage. Hosts must never dereference them. `AIR_RAWPTR` is reserved for host-specific uses (e.g. file descriptors encoded as tokens) and is never dereferenced by the engine either.

---

## B.3 Calling convention

Every import function has one of two shapes, determined by whether the import has a return value:

### B.3.1 Value-returning import

```c
air_result (*)(void* user, const air_result* args, uint32_t n_args);
```

- `user` is the `air_import_table.user` pointer; passed back unchanged.
- `args` is an array of `n_args` `air_result` values in **declaration order** (parameter 0 at index 0).
- `n_args` must equal `n_params`; the engine guarantees this and the handler may assert it.
- Return value is an `air_result` populated per B.2.4.

### B.3.2 Void import

Void imports use the *same* shape and return `{ .is_ok = 1, .type = AIR_VOID }`. There is no second calling convention; this keeps the function-pointer type uniform and the verifier's job trivial.

### B.3.3 Uniformity rules

- **`extern "C"` only.** No C++ exceptions, no name mangling, no `thiscall`, no `stdcall`. The engine rejects imports whose function pointer is declared otherwise (it cannot check, but the docs mandate it and conformance tests assert it on known platforms).
- **No varargs.** `n_params` is fixed at link time.
- **Calm on failure.** The handler must not `longjmp`, must not `throw`, must not call back into the engine synchronously on the same link handle. It may return an error; that is the only sanctioned failure path.
- **Threading.** The engine calls the handler on the current task's thread. If the task is on the pool, `AIR_IMP_THREAD_SAFE` must be set; the engine refuses to schedule a task that calls a non-thread-safe import on a shared thread (design §7.2). Non-thread-safe imports run on a pinned thread.
- **Blocking.** If `AIR_IMP_BLOCKING` is set, the scheduler may pin the calling task to a dedicated thread so it cannot starve the pool. If not set, the handler must not block.
- **Cancellation.** If `AIR_IMP_CANCELLABLE` is set, the handler should poll `task_cancelled()` (exposed via the engine's `air_task_cancelled()` in `host.h`, not shown in the ABI above because it depends on the scheduler's `user` plumbing) and return `AIR_CANCELLED` promptly.

### B.3.4 Argument marshalling

The engine marshals AIR values into `air_result` as follows:

| AIR type | `air_vtype` | union field | Notes |
|---|---|---|---|
| `i8` | `AIR_I8` | `i8` | |
| `i16` | `AIR_I16` | `i16` | |
| `i32` | `AIR_I32` | `i32` | |
| `i64` | `AIR_I64` | `i64` | |
| `f32` | `AIR_F32` | `f32` | IEEE-754 |
| `f64` | `AIR_F64` | `f64` | IEEE-754 |
| `bool` | `AIR_BOOL` | `b` | 0 or 1 only |
| `str` | `AIR_STR` | `handle` | engine-owned; host may not free |
| `ref T` | `AIR_REF` | `handle` | engine-owned |
| `arr T` | `AIR_ARR` | `handle` | engine-owned |
| host handle | `AIR_HANDLE` | `handle` | host owns meaning |
| raw token | `AIR_RAWPTR` | `handle` | never dereferenced |

**Rule:** string and object handles passed *into* a handler remain valid for the duration of the call only. A handler that needs to retain one must copy via `str`-copy or `object`-copy helpers exported by the engine (host.h, out of scope here). The engine may reclaim handles at return.

---

## B.4 Error propagation

### B.4.1 Handler failures

When a handler returns `is_ok == 0`, the engine:

1. Copies `err` into the executing task's error slot.
2. If the AIR program's `callimport` is wrapped by a `try`/`catch` construct (see the language layer), the engine resumes at the matching `catch` with the error object.
3. Otherwise the task terminates with `AIR_TRAP` and the error is surfaced to the embedder via the `air_result` returned by `air_link_call`.

The `err.message` pointer is **not** copied; the embedder must treat it as valid only until `air_link_call` returns. If the embedder needs a durable message, it must copy inside the handler into the embedder's own storage.

### B.4.2 Engine failures calling the host

Two failure shapes originate in the engine, not the handler:

- **Link-time.** A missing import, arity mismatch, or signature mismatch fails at `air_module_link`, not at call time. The embedder gets `AIR_SYMBOL_MISSING` with `err.detail` set to the index of the offending import. The engine never calls a handler whose signature disagrees with the module's import table.
- **Scheduler failures.** Cancellation before dispatch yields `AIR_CANCELLED`; resource exhaustion yields `AIR_OUT_OF_MEMORY`; a bug in the JIT that traps yields `AIR_JIT_ERROR`. None of these involve the handler.

### B.4.3 Traps

`AIR_TRAP` is the only error code the *executing code* raises. Its `err.trap` field carries the A.14 subcode (0x01 = null deref, 0x02 = divide-by-zero, 0x03 = bounds, 0x04 = bad cast, 0x05 = alloc cap, 0x06 = conversion overflow, 0x07 = missing import). The handler never returns `AIR_TRAP`; only the engine raises it.

### B.4.4 Error stability

`air_error.code` and `air_error.trap` values are stable across AIR format versions. `air_error.stage` is informational. `air_error.detail` is handler-defined and may change meaning per import; embedders must document it per import in their manifest.

---

## B.5 The import-table contract and link rules

### B.5.1 The import table is the whole capability set

The import table is the **only** way untrusted code reaches the host. There are no ambient capabilities, no environment variables, no file descriptors inherited from the process, no `stdout` unless the host registers `io.write`. If the table has zero entries, the loaded program can compute and cannot act.

### B.5.2 Validation at `air_engine_new`

The engine validates the table once:

- `abi == AIR_ABI_V1`.
- `entries` is non-NULL when `count > 0`.
- Every `name` is non-NULL, non-empty, ASCII-printable, and ≤ 255 bytes.
- Every `signature` parses against the engine's signature grammar.
- `n_params` equals the parsed arity.
- `flags` has no bits set outside the defined mask.
- Every `fn` is non-NULL.

On failure, `air_engine_new` returns NULL and no further action is possible; the embedder should print `errno`-style diagnostics itself.

### B.5.3 Validation at `air_module_link`

For each import the module declares, the engine looks up the matching entry by **exact name match**. Then it checks:

- The declared signature in the module's import table equals the host's `signature` after normalization (whitespace-insensitive, arity must match).
- The host's flags are compatible: a module that calls a non-thread-safe import from a pool task fails to link.

Any mismatch is a **link error**, not a call error. The engine builds the linked handle only if every import resolves. Partial links do not exist.

### B.5.4 Unused imports are still validated

An import the module declares but never calls must still resolve. This makes the manifest the ground truth for what capabilities a module *can* use, regardless of what it *does* use. Auditors read the module's import table, not its code.

### B.5.5 Over-provisioning is discouraged but allowed

A host may register more imports than a module needs. The link succeeds; unused entries are inert. The engine's design recommendation is to register exactly what the embedder intends for the current load, not one global maximal table, because capability confinement is per-link.

### B.5.6 No dynamic import mutation

The table is read-only during the engine's lifetime. To change capabilities, the embedder frees the engine and constructs a new one. This keeps the audit surface stable.

---

## B.6 Embedder lifecycle obligations

### B.6.1 Ownership

| Object | Owner | Frees with |
|---|---|---|
| `air_import_table` and its `entries` array | embedder | embedder's lifetime |
| each `air_import.name` and `air_import.signature` string | embedder | embedder's lifetime |
| `air_engine` | embedder | `air_engine_free` |
| `air_module` | embedder | `air_module_free` |
| `air_link` | embedder | `air_link_free` |
| handles in results | engine | automatic (per B.3.4) |

### B.6.2 Ordering

`air_engine_free` may be called only after every `air_link` and `air_module` has been freed. The engine asserts this in debug builds and returns `AIR_RUNTIME_ERROR` from `air_engine_free` (which returns `void` in release; the assertion is the diagnostic).

### B.6.3 Concurrency

`air_engine` is safe to use from multiple host threads simultaneously, provided:

- Each `air_link` is used by one host thread at a time; use one link per host thread.
- The import table's functions are safe to call concurrently if they set `AIR_IMP_THREAD_SAFE`; the engine relies on this.
- `air_link_cancel` is safe to call from any thread.

### B.6.4 Signal and exception safety

Handlers must not install signal handlers or use `setjmp`. The engine's interpreter loop is not signal-reentrant. Cancellation is delivered through `AIR_IMP_CANCELLABLE` imports and the scheduler, not through signals.

### B.6.5 Reentrancy

A handler may not reenter the engine on the same `air_link` it was called from. It may create a new `air_link` if the embedder wants recursive embedding; that is a host design choice, not part of this ABI.

---

## B.7 Worked examples

### B.7.1 A calculator host

```c
static air_result imp_add(void* user, const air_result* args, uint32_t n) {
    air_result r = {0};
    if (n != 2 || args[0].type != AIR_I64 || args[1].type != AIR_I64) {
        r.is_ok = 0; r.err.code = AIR_RUNTIME_ERROR;
        r.err.message = "add: bad arguments";
        return r;
    }
    r.is_ok = 1; r.type = AIR_I64; r.v.i64 = args[0].v.i64 + args[1].v.i64;
    return r;
}

static const air_import imports[] = {
    { "math.add", "(i64,i64)->i64", 2, AIR_IMP_THREAD_SAFE, (void*)imp_add },
};
static air_import_table table = { AIR_ABI_V1, 1, imports, NULL };
```

A module loaded against this table can add 64-bit integers and nothing else. It has no filesystem, no network, no clock, no logging. It can loop forever; the embedder's resource budget (A.14 / design §7.3) terminates it.

### B.7.2 A sandboxed-filesystem host

```c
typedef struct { int root_fd; } fs_ctx;

static air_result imp_fs_open(void* user, const air_result* args, uint32_t n) {
    fs_ctx* ctx = (fs_ctx*)user;
    air_result r = {0};
    if (n != 2 || args[0].type != AIR_STR || args[1].type != AIR_I32) {
        r.is_ok = 0; r.err.code = AIR_RUNTIME_ERROR;
        r.err.message = "fs.open: bad arguments";
        return r;
    }
    /* args[0].v.handle is an AIR_STR token; resolve it via
       engine copy helpers (out of scope here) into a UTF-8 path,
       reject "..", openat(ctx->root_fd, path, O_RDONLY),
       return AIR_HANDLE token. */
    return r;
}

static fs_ctx       g_fs = { .root_fd = -1 };
static const air_import imports[] = {
    { "fs.open", "(str,i32)->handle", 2,
      AIR_IMP_THREAD_SAFE | AIR_IMP_BLOCKING, (void*)imp_fs_open },
};
static air_import_table table = { AIR_ABI_V1, 1, imports, &g_fs };
```

Every path the program opens is relative to `root_fd`. The program cannot escape. `detail` carries `errno` for diagnostics. Because `AIR_IMP_BLOCKING` is set, the scheduler pins the calling task so a slow disk does not starve the pool.

### B.7.3 A trace-only host

```c
static const air_import imports[] = {
    { "trace.write", "(str)->void", 1, AIR_IMP_THREAD_SAFE, (void*)imp_trace },
};
static air_import_table table = { AIR_ABI_V1, 1, imports, NULL };
```

This host lets a module emit trace lines and nothing else. The module's import table in its AIR file lists exactly `trace.write`; the link fails if the host ever removes it. The capability confinement is legible from the module's metadata alone.

---

## B.8 Conformance checklist

An embedder that implements this appendix must pass the following:

1. **Layout.** `static_assert(sizeof(air_error) == 32)`, `sizeof(air_result) == 48`, `sizeof(air_import) == 32`, `sizeof(air_import_table) == 24`, all with `align = 8` on 64-bit targets.
2. **ABI version.** `table.abi == AIR_ABI_V1`; the engine rejects anything else at `air_engine_new`.
3. **Signature arity.** `n_params` equals the parsed arity of `signature`.
4. **No exceptions, no varargs, no `longjmp`.** Handlers return `air_result` and nothing else.
5. **Cancellation.** Cancellable imports poll and return `AIR_CANCELLED` promptly.
6. **Lifecycle.** The import table, its entries, and its strings outlive every `air_link`.
7. **Concurrency.** Each `air_link` used by one host thread; thread-safe imports actually thread-safe.
8. **Error contract.** `err.message` valid for the handler's frame; `reserved` zero; `detail` documented per import.
9. **No ambient capabilities.** A zero-entry table yields a compute-only engine.
10. **Partial-link rejection.** A module whose import table does not exactly resolve is refused by `air_module_link`.

The engine runs these checks at startup and at link time; the conformance test suite exercises each of them with crafted tables and modules. An embedder that passes all ten has implemented the import-table ABI; one that does not has implemented a lookalike.

## Appendix C — Comparison with MSIL, JVM bytecode, and WebAssembly
# Appendix C — Comparison with MSIL, JVM Bytecode, and WebAssembly

This appendix maps each of the six design principles from Chapter 5 onto how MSIL (CIL), JVM bytecode, and WebAssembly (Wasm) realized it, and where AIR differs. The comparison is not a scorecard—each prior system optimized for different constraints. It is a map of the design space, showing that AIR's choices are deliberate positions relative to three well-tested precedents.

**A note on naming.** MSIL is now officially CIL (Common Intermediate Language), though the older name persists in tooling and virus definitions . This appendix uses "MSIL" for continuity with the book's subtitle and the reader's likely familiarity.

---

## C.1 Principle 1: Typed stack machine

**Principle.** Every value on the evaluation stack has a static type; every instruction declares its stack effect. Verification reduces to simulating the stack with types.

| System | Realization | Source |
|---|---|---|
| **MSIL** | Stack-based; a single `add` opcode accepts any numeric type, with type deduced from metadata at JIT time. This design was chosen for JIT simplicity and future generics support, not for interpretation. |  |
| **JVM** | Stack-based with **typed opcodes**: `iadd`, `fadd`, `ladd`, `dadd`, etc. The interpreter knows the type from the opcode alone. Chosen for low-memory interpreted environments (originally set-top boxes). |  |
| **Wasm** | Stack-based with typed instructions (`i32.add`, `f64.add`), a middle ground: type is in the opcode but the set is systematic and small. |  |
| **AIR** | **Typed stack machine with typed opcodes** (A.4–A.7: `add.i32`, `add.i64`, `add.f64`). Chosen for verifier simplicity and interpreter speed, at the cost of larger opcode space (201 vs. MSIL's ~220 but JVM's ~200). | Design |

**Where AIR differs.** AIR follows the JVM's typed-opcode model rather than MSIL's generic-opcode model. The reason is the verifier: a generic `add` requires the verifier to track operand types through the dataflow to determine which `add` the JIT will emit. A typed `add.i32` makes the verifier's job local and trivial at each instruction. MSIL can afford generic opcodes because it targets JIT-only execution with rich metadata; AIR targets both interpretation and JIT, and interpretation rewards explicit types.

---

## C.2 Principle 2: Structured control flow

**Principle.** Jumps target basic-block labels, never raw offsets. The verifier reconstructs the control-flow graph and checks it is well-formed.

| System | Realization | Source |
|---|---|---|
| **MSIL** | Branches target instruction labels within a method. Control flow is verified by the CLR's type-safety verifier at load time (unless `SkipVerification` is granted). |  |
| **JVM** | Branches target bytecode offsets; the verifier builds the CFG and performs a dataflow analysis with a "changed" bit per instruction until a fixed point. The analysis is the canonical reference for bytecode verification. |  |
| **Wasm** | Structured control flow via `block`, `loop`, `if`, `br`, `br_table`. Branches target **label depths**, not offsets. This eliminates arbitrary jumps entirely—a radical simplification that makes validation a single page of formal notation. |  |
| **AIR** | **Label-based structured branches** (`br label`, `br_if label`, `br_table`). The verifier reconstructs the CFG from labels; labels are basic-block boundaries by construction. | Design |

**Where AIR differs.** AIR takes a middle position. Wasm's label-depth model is the most verifiable but requires a structured-programming discipline that complicates lowering from unstructured source ASTs. MSIL/JVM's offset-based branches are flexible but require the verifier to validate that every branch lands on an instruction boundary. AIR's **named-label model** gives the verifier a simple check (label exists, stack shapes agree at join) while allowing the front end to lower arbitrary control flow without restructuring. It is less elegant than Wasm and less permissive than JVM, but it is the right trade for a format that must be *both* verifiable and compilable from a grammar-driven front end.

---

## C.3 Principle 3: Explicit locals and no raw pointers

**Principle.** Locals are typed slots. References to heap objects are handles, never addresses. There is no way to express "load from address X."

| System | Realization | Source |
|---|---|---|
| **MSIL** | Typed locals; managed references are GC-tracked. **However**, the CLR supports unsafe C-style pointers and value types (structs, unions) for languages like C. Unverifiable code is permitted with `SkipVerification`. |  |
| **JVM** | Typed locals; all object references are managed. No raw pointer type exists in the bytecode. The verifier assigns **class names** (not full types) to stack slots to avoid premature class loading; full checks are deferred to runtime loading constraints. |  |
| **Wasm** | Locals are typed. Memory is a **linear array** accessed by offset; there is no pointer type, only `i32`/`i64` addresses into linear memory. Function references are table indices, not addresses. |  |
| **AIR** | **Typed locals; all references are handles.** `AIR_REF`, `AIR_STR`, `AIR_ARR`, `AIR_HANDLE`, `AIR_RAWPTR` are opaque 64-bit tokens (B.2.7). No instruction can dereference a token as an address. The import table is the only exit. | Design |

**Where AIR differs.** AIR is closer to the JVM than to MSIL: there is no unsafe mode. MSIL's support for unverifiable code (for C interop) is a deliberate multi-language platform choice , but it means "MSIL is safe" is conditional—safe only if verification is not skipped. AIR's design *requires* verification for all loaded code (Chapter 8), so the unsafe path does not exist. This makes AIR less general than MSIL but strictly safer for the embedder's use case: running untrusted code with no escape hatch.

Relative to Wasm: Wasm's linear memory is a single contiguous byte array, and bounds checks are per-access against the memory size. AIR's handle table is an indirection layer the host owns, which costs a lookup per access but gives the host the ability to *revoke* or *migrate* objects, and makes the object graph inspectable for tracing and resource accounting.

---

## C.4 Principle 4: Bounded, checked memory

**Principle.** Arrays carry lengths; every index is checked at execution. The verifier checks the type of the index; the runtime checks the value.

| System | Realization | Source |
|---|---|---|
| **MSIL** | Array bounds are checked at runtime; the JIT may eliminate checks it can prove redundant. Verification ensures type correctness of array references. |  |
| **JVM** | Array bounds checked at runtime; the verifier ensures that `iaload` etc. operate on array references of the correct element type. |  |
| **Wasm** | Memory accesses are checked against the linear memory size; **there are no per-object bounds** because there are no objects—only the single linear memory. Wasm's safety is at module granularity: "no memory location read or written except those explicitly defined." |  |
| **AIR** | **Per-array length + per-access bounds check** (A.9: `ldarr`/`starr` check index against length; `panic 0x03` on failure). Handles carry the object identity; arrays are first-class with their lengths in the object header. | Design |

**Where AIR differs.** AIR follows the JVM/MSIL per-array model rather than Wasm's linear-memory model. The consequence is more runtime checks per access (a length load and compare) but stronger intra-module isolation: a bug in one array cannot corrupt an adjacent object, because arrays are distinct allocations in the host arena. Wasm's linear memory is more efficient for C-like languages that expect a flat address space, but it concentrates corruption risk within that space . AIR is designed for untrusted programs whose internal correctness cannot be assumed, so per-object bounding is the safer default.

---

## C.5 Principle 5: Typed imports and exports (the only exit)

**Principle.** The only way out of the sandbox is the import table. Each import has a declared signature; the host supplies a matching function or the program does not load.

| System | Realization | Source |
|---|---|---|
| **MSIL** | P/Invoke and COM interop provide unmanaged exits. The CLR's security model has evolved (Code Access Security largely deprecated); modern .NET relies on process boundaries. Imports are not a first-class *capability* mechanism in the bytecode—they are a runtime feature. |  |
| **JVM** | JNI is the native exit. The JVM has no capability system; native methods can do anything. SecurityManager (deprecated) attempted a policy model but was coarse and unmaintainable. |  |
| **Wasm** | Imports are **first-class**: a module declares imports (functions, memory, tables, globals) with types; the host supplies them at instantiation. WASI is a separate standardization effort for a capability-based import set. Wasm's sandbox is "validated trust boundary, used in browsers and FaaS." |  |
| **AIR** | **Imports are the only exit, validated at link time, with no dynamic mutation.** The import table is the entire capability set (B.5.1). Link fails if any declared import does not resolve (B.5.3). The table is read-only for the engine's lifetime (B.5.6). | Design |

**Where AIR differs.** AIR is closest to Wasm here, and deliberately so. The JVM and MSIL were designed as general-purpose platforms where native interop was a necessary feature; their security models treat native code as trusted-by-default or policy-gated. Wasm and AIR were designed for *embedding untrusted code*, where the host must be able to enumerate and constrain every capability. AIR's contribution relative to Wasm is the **link-time signature check** (B.5.3): not only must an import exist, its declared signature must match the host's exactly, or the module does not load. This moves a class of type-confusion attacks from runtime to load time.

---

## C.6 Principle 6: Separate metadata from code

**Principle.** Type tables, method tables, and import tables are sections the verifier reads before execution. Code does not self-describe at runtime.

| System | Realization | Source |
|---|---|---|
| **MSIL** | Rich metadata in the PE file: type definitions, member signatures, references. The JIT consumes metadata heavily; the metadata is essential to the execution model. |  |
| **JVM** | The `class` file format carries a constant pool, field/method tables, and attributes. Verification reads the constant pool and method descriptors. |  |
| **Wasm** | The module format separates types, functions, tables, memories, globals, imports, exports, and code. Validation reads the type section first; the code section is checked against it. The spec is small enough that a basic interpreter is "a few days" of work. |  |
| **AIR** | **Five sections validated before code** (Chapter 7): type table, method table, import table, export table, string/constant pool. The verifier treats metadata as ground truth; code that disagrees fails to load. | Design |

**Where AIR differs.** The structural similarity is high across all four systems. AIR's distinction is the **explicitness of the verifier's contract with metadata**: the verifier's rules are stated as checks against the metadata tables (Chapter 8), and the metadata is the *only* source of truth. MSIL's metadata is richer (attributes, custom modifiers) and JVM's constant pool serves both verification and execution. AIR's metadata is deliberately minimal because the format is designed to be **auditable by reading the file, not by running a tool**: the import table in an AIR file tells an auditor exactly what capabilities the module can use, without disassembly. This is a design goal inherited from the embedding use case, not from the systems' general-purpose origins.

---

## C.7 Summary matrix

| Principle | MSIL | JVM | Wasm | AIR |
|---|---|---|---|---|
| **1. Typed stack** | Generic opcodes (`add`) | Typed opcodes (`iadd`) | Typed opcodes (`i32.add`) | Typed opcodes (`add.i32`) |
| **2. Structured CF** | Offset branches, verifier CFG | Offset branches, dataflow verifier | Label-depth structured | Named-label CFG |
| **3. No raw pointers** | Unsafe mode exists | No raw pointers | No pointers; linear memory offsets | No pointers; opaque handles |
| **4. Bounded memory** | Per-array runtime check | Per-array runtime check | Module-granularity linear memory | Per-array runtime check |
| **5. Typed imports** | P/Invoke, not capability-first | JNI, no capability model | First-class imports, WASI optional | First-class, link-time signature check, immutable |
| **6. Separate metadata** | Rich PE metadata | Constant pool + class file | Sectioned module format | Five sections, verifier reads before code |

---

## C.8 The historical lesson, stated plainly

The JVM's verifier took "a decade of research to properly systematize," including discovered vulnerabilities . MSIL inherited that work and simplified the JIT path, but retained unverifiable code for multi-language support . Wasm's designers, learning from both, **co-designed the format and its formalization in lock-step**, producing a validator that fits on a single page of formal notation instead of 150 .

AIR's position is downstream of all three. It borrows the JVM's typed-opcode discipline, Wasm's import-as-capability model, and MSIL's metadata-first validation, while rejecting MSIL's unsafe escape hatch and Wasm's linear-memory concentration. The result is not a novel design—it is a *conservative synthesis* for a specific use case the prior three did not target: **application-side execution of untrusted code with no native interop, on every platform the interpreter compiles for.**

The historical lesson is that verification is not an add-on. It must be designed into the format from the first opcode. AIR's 201-opcode table (Appendix A) and its import-table ABI (Appendix B) are both written as if the verifier already exists, because in a correctly built system, it does.

## Appendix D — Glossary

Verifier, basic block, handle, arena, import table, capability, verification summary, reference interpreter, JIT, AOT.

---

## Afterword

The argument of this book fits in one sentence: **an application-side bytecode interpreter is the only execution model that gives a host memory safety, control-flow integrity, capability confinement, and resource confinement together, on every platform, for untrusted code** — and everything else in the book is the engineering that makes that sentence true.

The tools exist. The format is small. The verifier is a few hundred lines. The interpreter is a loop. LLVM is optional. The hard part is not the code; it is the discipline of keeping the verifier mandatory, the import table the only exit, and the backend choice independent of the safety model. A system that keeps those three disciplines has earned the claim; one that relaxes any of them has only borrowed its vocabulary.

---

*If you want, I can follow this with any of the following, in the same book-length format: (a) the full `air/format.hpp` specification with every opcode and section layout, (b) the verifier's algorithm written out as pseudocode rule by rule, or (c) the embedder's import-table ABI as a complete header with examples for a calculator host, a plugin host, and a sandboxed-filesystem host.*
