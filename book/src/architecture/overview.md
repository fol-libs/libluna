# System Overview & Module Map

`libluna` is organized into eight cohesive FOL modules under `src/`, wired together by the thin executable entrypoint `src/main.fol`. Every layer has a narrow, explicit responsibility and communicates through value types, integer arena handles, and FOL error channels (`T / E`).

## Module Map

| Module | Files | Responsibility |
| :--- | :--- | :--- |
| `src/host/` | `lib.fol` | Bounded host file reads (`read_limited`) and symlink-safe path confinement (`is_inside`, `resolve_inside`), shared by restricted `require` and functional evaluation. |
| `src/value/` | `lib.fol`, `opcode.fol`, `num.fol`, `bytes.fol` | Runtime `Value` and `Constant` sum types, 46-variant `Opcode` enum and `Op` instruction record, 29 metamethod IDs (`MM_*`), `LuaErr` error kinds, exact Lua 5.4 numeric arithmetic/parsing/formatting, and byte-slice utilities. |
| `src/heap/` | `lib.fol`, `objects.fol`, `table.fol`, `gc.fol` | Arena-allocated `Vm` state container, object pools with free-list recycling, short-string interning (`<= 40` bytes), hybrid array+hash `LuaTable` with weak modes and functional canonical key sorting, cycle-safe `deep_freeze`, and mark-ephemeron-finalize-sweep GC. |
| `src/compiler/` | `lexer.fol`, `parser.fol`, `codegen.fol`, `dump.fol` | Full Lua 5.4 lexer (with line/column tracking), arena-based recursive-descent + Pratt parser (`MAX_PARSE_DEPTH = 120`), register-based bytecode compiler (`MAX_REGS = 256`, `<const>`/`<close>`, `goto`, functional capture checks), and validated binary chunk serializer/deserializer (`\x1bLuna`). |
| `src/vm/` | `helpers.fol`, `meta.fol`, `exec.fol` | Stackless VM burst execution loop (`vm_run`, `exec_lua_burst`), 15 `CallFrame` kinds, metamethod fast paths and continuation frames, coroutines, `pcall`/`xpcall`, TBC `<close>` unwinding, debug hooks, fuel metering, and GC pacing. |
| `src/stdlib/` | `lib.fol`, `base.fol`, `coroutine.fol`, `string.fol`, `pattern.fol`, `format.fol`, `pack.fol`, `table.fol`, `math.fol`, `utf8.fol`, `os.fol`, `io.fol`, `package.fol`, `debug.fol`, `embed.fol` | Complete Lua 5.4 standard library modules, bounded Lua pattern engine, `string.format` and binary `pack`/`unpack`, embedding helpers (`execute_with_fuel`, `call_with_fuel`, `call_value`), persistent event callbacks (`event_*`), and confined `load_package_with`. |
| `src/functional/` | `data.fol`, `formats.fol`, `files.fol`, `embedded.fol`, `luals.fol`, `eval.fol` | Arena-backed `DataStore` with `DataLimits`, canonical binary codec, JSON/TOML/YAML/INI codecs, `.luna-files.json` atomic manifest writer, embedded `lib.lua` and `definitions.lua`, programmatic `LuaLs` stub generator, pure sandbox VM, `Api` registration, schema checking, diagnostics, and SHA-256 caching. |
| `src/app/` | `lib.fol` | CLI flag parser and command runners for `eval`, `build`, `definitions`, `run`, and interactive REPL (`app::run_cli`). |

## Layered Architecture

```
                         ┌───────────────────────────┐
                         │      src/main.fol         │
                         │     src/app/lib.fol       │
                         │ (eval / build / defs/run) │
                         └─────────────┬─────────────┘
                                       │
                  ┌────────────────────┴────────────────────┐
                  ▼                                         ▼
     ┌─────────────────────────┐               ┌─────────────────────────┐
     │     src/functional/     │               │       src/stdlib/       │
     │  Pure sandbox, DataStore│──────────────▶│ Lua 5.4 stdlib, pattern │
     │  codecs, cache, lib.lua │               │ fuel calls, events, pkg │
     │  manifests, luals stubs │               └────────────┬────────────┘
     └────────────┬────────────┘                            │
                  │                                         │
                  └────────────────────┬────────────────────┘
                                       ▼
                     ┌───────────────────────────────────┐
                     │             src/vm/               │
                     │ Stackless burst loop, metamethods │
                     │ continuations, coroutines, TBC    │
                     └─────────────────┬─────────────────┘
                                       │
                  ┌────────────────────┴────────────────────┐
                  ▼                                         ▼
     ┌─────────────────────────┐               ┌─────────────────────────┐
     │      src/compiler/      │               │        src/heap/        │
     │ Lexer, Pratt parser,    │──────────────▶│ Arena pools, interner,  │
     │ bytecode emitter, dump  │               │ hybrid tables, GC/weak  │
     └────────────┬────────────┘               └────────────┬────────────┘
                  │                                         │
                  └────────────────────┬────────────────────┘
                                       ▼
                     ┌───────────────────────────────────┐
                     │   src/value/    &    src/host/    │
                     │ Value, Opcode, num,  bounded I/O  │
                     │ bytes, LuaErr        confinement  │
                     └───────────────────────────────────┘
```

## Core Design Principles

### 1. Index-Based Arena Heap
Rather than relying on host-language pointer graphs or reference counting, every garbage-collected Lua object (`LuaString`, `LuaTable`, `Proto`, `UpValue`, `Closure`, `NativeCb`, `LuaThread`, `UserData`) lives in a flat `vec` arena inside `heap::Vm` and is addressed by an integer ID stored in `value::Value`. Free-lists (`free_tables`, `free_strings`, `free_closures`, etc.) recycle dead slots on sweep. This guarantees deterministic cycle collection, simple serialization/freezing, and zero dangling references.

### 2. Truly Stackless Execution
The VM never recurses on the native host call stack for Lua-to-Lua calls, metamethods, `pcall`/`xpcall`, `coroutine.resume`, `table.sort` comparators, `string.gsub` callbacks, `string.format`/`print` `__tostring` hooks, `require`, `import`, or `<close>` handlers. Every suspended operation pushes a typed `CallFrame` continuation onto the active `LuaThread.frames` vector. Consequently:
- Coroutines can yield cleanly across metamethods, `pcall`, `table.sort`, `string.format`, `print`, and `__close`.
- Deep Lua recursion is bounded purely by `Vm.max_call_depth` (default `100,000`), never by host OS stack limits.
- Fuel and memory checks can interrupt execution cleanly at any instruction boundary.

### 3. Single Runtime, Two Execution Modes
Full Lua 5.4 mode (`stdlib::new_full_vm`) and pure functional mode (`functional::new_functional_vm`) run on the exact same compiler, heap, and VM. Setting `vm.functional = true` enables compile-time and runtime purity invariants:
- The compiler forbids mutating captured locals (upvalues) and `_ENV`, and forbids loading binary chunks.
- `table_set_metatable` rejects `__gc` and `__mode`.
- `string.format` rejects `%p`; `tostring` omits memory addresses; NaN values are normalized to a canonical bit pattern.
- `next` and `pairs` iterate in deterministic canonical key order (`boolean < number < string`).
- Impure library loaders (`try_load_core`, `try_load_io`, `try_load_os`, `try_load_debug`, `try_load_package`, `try_load_package_with`) refuse to attach to a functional VM.

### 4. Defense-in-Depth Hardening
Every boundary crossing between untrusted Lua code or data and the host enforces explicit ceilings:
- **Parser & Binary Undumper:** `MAX_PARSE_DEPTH = 120`, `MAX_REGS = 256`, `MAX_DUMP_DEPTH = 120`, `MAX_DUMP_ITEMS = 1048576`, plus exhaustive per-instruction register/constant/jump validation on binary load.
- **VM & Heap:** Fuel budgets (`ERR_FUEL`), hard heap ceilings (`ERR_MEMORY`, uncatchable by `pcall`), `MAX_META_CHAIN = 2000`, `MAX_STRING_LEN = 1 GiB`, and pattern engine step/depth caps (`PAT_MAX_STEPS = 2000000`, `PAT_MAX_DEPTH = 200`).
- **Host & Functional I/O:** Symlink-resolved root confinement (`host::resolve_inside`, `resolve_in_root`), `HostLimits` (`max_file_bytes`, `max_total_read_bytes`, `max_files`, `max_dir_entries`, `max_declarations`), and `DataLimits` (`max_depth`, `max_nodes`, `max_bytes`, `max_encoded_bytes`).
