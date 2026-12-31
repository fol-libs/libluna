# Testing, Benchmarks & Acknowledgments

## Test Suite (`test/`)

`libluna` ships with a 136-check test suite split across `test/main.fol`, `test/embedding.fol`, and `test/functional.fol`. Run the entire suite with:

```sh
oslo make test
# or: fol code test, in the root of the repository
```

### Coverage Breakdown

1. **CLI & Metadata Sanity:** Verifies `app::help_text()`, `app::version_text()` (`0.9.0`), embedded `functional_definitions_lua()`, and `_LUNA == "0.8.0"` in Lua `_G`.
2. **45 Upstream Lua Conformance Scripts:** Executes the `onix/luna` test script corpus in `test/lua/scripts` (`arithmetic.lua`, `attributes.lua`, `basic.lua`, `bit.lua`, `concat.lua`, `coroutine.lua`, `environment.lua`, `expression_order.lua`, `for.lua`, `function.lua`, `function_assign.lua`, `globals.lua`, `goto.lua`, `if.lua`, `jumps_close_upvalues.lua`, `math.lua`, `metacall.lua`, `metaeq.lua`, `metaindex.lua`, `metaop_add.lua`, `metaops.lua`, `methods.lua`, `multi.lua`, `next.lua`, `operators.lua`, `overflow.lua`, `pairs.lua`, `pcall.lua`, `pcall_concat_err.lua`, `recursion.lua`, `repeat.lua`, `scope.lua`, `select.lua`, `sort.lua`, `string.lua`, `swap.lua`, `table.lua`, `table_move.lua`, `tailcall.lua`, `tonumber.lua`, `type.lua`, `unpack.lua`, `upvalues.lua`, `varargs.lua`, `while.lua`).
3. **PUC-Rio `strings.lua` & Parity Audit (`test_parity_audit`):** Runs the full PUC-Rio `strings.lua` conformance suite plus targeted Lua 5.4 parity checks (`package.searchers`, `xpcall`, `string.pack`/`unpack`/`format`/`gsub`/`dump`, `utf8`, `debug.getlocal`/`sethook`, `os.date`/`clock`/`tmpname`, `<close>` + coroutines, 256-register frames, float formatting, and `print` `__tostring`).
4. **GC & Extended Standard Library (`test_gc_and_stdlib`):** Tests weak-value and weak-key ephemeron tables, reverse-order `__gc` finalizers, `string.dump`/`load`, `string.pack`/`unpack`/`packsize`, `utf8`, `coroutine.continue`, `table.freeze`/`isfrozen`/`clear`/`interceptall`, `debug`, `os`, and `io`.
5. **Adversarial Hardening (`test_hardening`, `test_adversarial_hardening`):**
   - Fuel exhaustion, uncatchable `s .. s` memory bombs, call-depth cap, parser nesting bombs across all grammar constructs, and 1,000-term flat binary expressions.
   - Binary bytecode undumper truncation sweep + 200-mutation fuzzing (must never panic).
   - Pattern ReDoS step limits, invalid `table.sort` comparators, yielding inside `__add`/`__tostring`/`__close`/`table.sort`, cyclic ephemeron chains, extreme `INT_MAX`/`INT_MIN` bounds in `error`/`os.date`/`os.time`/`io.seek`/`utf8`, and subnormal float formatting (`5e-324`).
   - Functional sandbox immutability (`rawset` on `_G`, `lib`, and `string` metatable) and JSON/TOML depth bombs.
6. **Embedding & Restricted Package (`test/embedding.fol`):**
   - `execute_with_fuel` value/fuel accounting, loop/memory termination, and VM reuse after budget exhaustion.
   - Event callbacks (`event_install`, `event_emit`, `event_emit_with_fuel`, `on`/`once`/`off`, GC rooting of callbacks/args/results, mid-emission `off`).
   - `load_package_with` root confinement, symlink escape rejection, binary chunk rejection, module size cap, virtual host loader (`ModuleSource`), cycle detection, and loading-set cleanup on error or `coroutine.close`.
7. **Functional Configuration Engine (`test_functional_mode`, `test/functional.fol`):**
   - Purity enforcement, canonical `pairs`/`next`, all `lib.*` helpers, JSON/TOML/YAML/INI codecs, `lib.types` schemas, `lib.empty_list`/`lib.empty_map` round-trips, cold vs warm cache evaluation, `.luna-files.json` manifest lifecycle (create, idempotent skip, conflict refusal, `--force` overwrite).
   - `DataLimits` (shared DAG node explosion, byte limit, encoded byte limit, depth limit) and `HostLimits` (single file, cumulative bytes, file count, directory entries, declaration count).
   - Structured `eval_diagnostic`, syntax line/column/caret snippets, import traces, declaration call sites (cached without altering `output_hash`), and deterministic `LuaLs` / `api_definitions` generation with type inference.

---

## Benchmarks vs Rust `onix/luna`

Measured with `libluna` version `0.7.1` using a `fol 0.3.13` release build (`1.80 MiB` stripped, including `run`/REPL) against Rust `onix/luna` release interpreter (`1.40 MiB`, `opt-level = "s"`, LTO) on an Intel Core i7-13700KF with byte-for-byte identical stdout and full source compilation on every run:

| Workload | Rust `onix/luna` | FOL `libluna` | Ratio |
| :--- | ---: | ---: | ---: |
| `alloc_gc_50k` | 10.84 ms | 10.50 ms | **0.97×** |
| `table_sort_10k` | 6.98 ms | 7.15 ms | **1.03×** |
| `string_patterns_5k` | 22.00 ms | 24.91 ms | **1.13×** |
| `home_warm_cache` | 1.14 ms | 1.30 ms | **1.14×** |
| `modules_eval_20` | 9.98 ms | 11.86 ms | **1.19×** |
| `home_cold` | 9.50 ms | 12.52 ms | **1.32×** |
| `fib_24` | 16.82 ms | 22.25 ms | **1.32×** |
| `startup` (`return 1 + 1`) | 3.98 ms | 5.28 ms | **1.33×** |
| `int_loop_200k` | 6.83 ms | 11.61 ms | **1.70×** |

---

## Acknowledgments & License

`libluna` is released under the **MIT License** (see `LICENSE`) and builds on the architecture and design of the following upstream projects (see `ACKNOWLEDGMENT.md`):

- **[onix-os/luna](https://github.com/onix-os/luna)** (MIT — Trim Bresilla / OnixOS): The direct upstream Rust implementation ported to FOL, including the stackless VM, pure functional `eval`/`build` engine, codecs, content-addressed cache, and `lib.modules` fixpoint evaluator.
- **[`piccolo`](https://github.com/kyren/piccolo) & [`gc-arena`](https://github.com/kyren/gc-arena)** (MIT or CC0 — kyren & contributors): Originated the stackless register VM, fuel-metered execution, bounded sandboxing model, and arena garbage-collection design (`onix-os/luna` descends from `piccolo` via `ottavino`).
- **[`ottavino`](https://github.com/lumen-oss/ottavino)** (MIT or CC0 — lumen-oss & contributors): Carried `piccolo` forward, expanded PUC-Rio Lua 5.4 standard-library compatibility, and served as the direct fork base for `onix-os/luna`.
- **[Lua 5.4](https://www.lua.org)** (MIT — Copyright © 1994–2024 Lua.org, PUC-Rio; Roberto Ierusalimschy, Luiz Henrique de Figueiredo, Waldemar Celes): Language specification, bytecode semantics, and upstream conformance tests (`strings.lua` et al.).
- **Starlark**: Inspiration for the strict pure-evaluation and deep-frozen output model used in functional mode.
- **NixOS `nixpkgs` `lib.modules`** (MIT — NixOS contributors): Design of the fixpoint configuration module system (`mk_if`, `mk_default`, `mk_force`, `mk_merge`).
