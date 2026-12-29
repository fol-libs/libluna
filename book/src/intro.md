# Introduction

**libluna** (`v0.8.0`) is a complete Lua 5.4 stackless virtual machine, bytecode compiler, cycle-collecting garbage collector, and deterministic pure functional configuration evaluator written in [FOL](https://github.com/fol-lang/fol). It is a direct FOL port of [onix-os/luna](https://github.com/onix-os/luna), carrying forward the stackless interpreter and bounded execution model originating in `piccolo`, `gc-arena`, and `ottavino`.

`libluna` serves two complementary roles from a single codebase and binary:

1. **Full Lua 5.4 Runtime & Embeddable Library** — A register-based bytecode VM (`46` opcodes in `ent Opcode`), full Lua 5.4 lexer/parser/compiler, validated binary chunk serialization (`string.dump`/`load`), full coroutine support, `<const>` and `<close>` to-be-closed (TBC) variable unwinding, all 29 metamethods, weak tables and multi-pass ephemerons, `__gc` finalizers, and the complete Lua 5.4 standard library (`base`, `coroutine`, `string`, `table`, `math`, `utf8`, `os`, `io`, `package`, and `debug`). Host applications embed it with fuel-metered execution (`execute_with_fuel`, `call_with_fuel`), persistent Lua event callbacks (`on`/`once`/`off`), and root-confined or virtual `require` loaders (`load_package_with`).
2. **Pure Functional Configuration Engine (`eval` / `build`)** — A sealed, deterministic Lua 5.4 sandbox inspired by Starlark and Nix. Globals, `lib`, and the string metatable are deeply frozen; nondeterministic and side-effecting APIs are stripped; table traversal (`pairs`/`next`) runs in canonical key order; `import`, `read_file`, and `read_dir` are strictly confined to `--root`; fuel, heap memory, data size/depth, file-read, and declaration limits protect the host; evaluations are cached by SHA-256 content hashes; and `libluna build` atomically materializes generated files with `.luna-files.json` manifest ownership tracking.

## Key Capabilities

| Area | Highlights |
| :--- | :--- |
| **Lua 5.4 Runtime** | Stackless VM burst loop (`exec_lua_burst`), jump-table `Opcode` dispatch, metamethod continuations (yielding across `__add`, `__tostring`, `__close`, `table.sort`, `string.gsub`, `pcall`/`xpcall`), `<const>`/`<close>` unwinding, and 4th generic-`for` TBC slot support. |
| **Memory & GC** | Arena-allocated object pools with free-list recycling (`strings`, `tables`, `protos`, `upvalues`, `closures`, `callbacks`, `threads`, `userdata`), short-string interning (`<= 40` bytes), hybrid array+hash tables, multi-pass ephemeron resolution, reverse-order `__gc` finalizers, and hard `memory_limit` enforcement. |
| **Standard Library** | All 10 Lua 5.4 modules plus extensions (`table.freeze`, `table.isfrozen`, `table.clear`, `table.interceptall`, `coroutine.continue`, `coroutine.yieldto`), bounded pattern engine, `string.format`, `string.pack`/`unpack`/`packsize`, and `debug` hooks/locals/upvalues/tracebacks. |
| **Embedding API** | `stdlib::execute_with_fuel`, `stdlib::call_with_fuel`, `stdlib::call_value`, persistent GC-rooted event callbacks (`event_register`, `event_emit`, `event_emit_with_fuel`, `event_install`), and confined `stdlib::load_package_with` (`heap::PackageConfig`). |
| **Functional Mode** | Frozen pure sandbox, root-confined `import`/`read_file`/`read_dir`, recorded host APIs (`--api`, `--record`, `--returning`, `--value`) with call-site tracking, `--schema` checking, SHA-256 content-addressed cache (`--cache`), and atomic manifest file materialization (`build`). |
| **Functional `lib.*`** | 56 pure helpers (`lib.empty_list`/`lib.empty_map`, merging, lists, maps, strings, paths, structural `equal`/`copy`/`rewrite`), JSON/TOML/YAML/INI codecs, `lib.types` schema validator, NixOS-style `lib.modules.evaluate` fixpoint evaluator (`mk_if`, `mk_default`, `mk_force`, `mk_merge`, `mk_before`, `mk_after`), and `---@meta` lua-language-server definitions. |
| **Standalone CLI** | `libluna eval`, `libluna build`, `libluna definitions`, and `libluna run` (scripts, `-e` snippets, and multi-line interactive REPL). |

## Port Scope & What Is Not Ported

`libluna` targets parity with `onix-os/luna` `0.8.0` in pure FOL. The following Rust-specific features from `onix-os/luna` `0.8.0` are intentionally **not** ported:

- `serde` serialization derives
- `async` Rust runtime integration
- `derive` proc-macros
- `jit` experimental backend
- Callbacks typed through Rust traits

Instead, `libluna` exposes idiomatic FOL records, sum types (`ent`), error channels (`T / E`), and first-class procedure values (`{pro (...): ...}`) across its `host`, `value`, `heap`, `compiler`, `vm`, `stdlib`, `functional`, and `app` modules.

## Navigating This Book

- **[Getting Started](getting-started/installation.md)** walks through building, testing, installing `libluna`, and running your first Lua scripts and pure configurations.
- **[Architecture](architecture/overview.md)** maps all eight modules in `src/` and shows how data flows through both the full runtime and the functional evaluator.
- **[Lua 5.4 Runtime](runtime/values-and-heap.md)** dives deep into `value`, `heap`, `compiler`, `vm`, `stdlib`, and `host` — including embedding and package confinement.
- **[Functional Configuration Engine](functional/sandbox-and-evaluation.md)** details the pure sandbox, limits, caching, recorded host APIs, manifest builds, the `lib.*` library, `lib.types`, `lib.modules`, and lua-language-server definitions.
- **[CLI Reference](cli.md)** documents every subcommand, flag, output format, and exit code implemented in `src/app/lib.fol`.
- **[Reference](reference/api-index.md)** provides a complete exported FOL symbol index, test suite overview, benchmark comparisons against Rust `onix/luna`, and upstream acknowledgments.
