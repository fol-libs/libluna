# Compiler, Binary Chunks & Stackless VM

This chapter documents `src/compiler/` (lexing, parsing, bytecode generation, and hardened binary serialization) and `src/vm/` (the stackless burst execution loop, metamethod continuations, coroutines, and `<close>` unwinding).

## Lexer (`src/compiler/lexer.fol`)

`compiler::tokenize(src, chunk)` scans raw UTF-8/binary source bytes into `vec[Token]`:
- Handles all 22 Lua 5.4 keywords (`and` through `while`), all Lua 5.4 operators (`//`, `<<`, `>>`, `~`, `~=`, `::`, `..`, `...`, etc.), shebang lines (`#!...` at file start), short comments (`--`), and arbitrary-level long strings and long comments (`[=[...]=]`, `--[=[...]=]`).
- Supports all Lua 5.4 string escape sequences: `\a`, `\b`, `\f`, `\n`, `\r`, `\t`, `\v`, `\\`, `\"`, `\'`, newline continuations, `\z` whitespace skipping, decimal `\ddd`, hex `\xXX`, and extended Unicode `\u{XXXXXX}` via `compiler::encode_lua_utf8` (encoding code points up to `0x7FFFFFFF`).
- Tracks both 1-based `line` and 1-based byte `column` on every `Token` and syntax error. Unfinished strings, comments, or unexpected EOFs set `kind = ERR_EOF` so the REPL knows to prompt for continuation lines.

## Parser & Arena AST (`src/compiler/parser.fol`)

`compiler::parse_chunk(src, chunk)` tokenizes and builds an arena-allocated `Ast` (`exprs`, `stmts`, `blocks`, `funcs`) using recursive descent for statements and a Pratt precedence-climbing parser for expressions:
- **Hard Nesting Limit:** `MAX_PARSE_DEPTH = 120` guards every recursive grammar rule (parentheses, unary/binary chains, table constructors, nested blocks, `if`/`do`/`while`/`repeat`/`for`, and function definitions) against stack-exhaustion syntax bombs, reporting `"chunk has too many syntax levels"`. Flat binary chains (e.g., 1,000 `+` terms) iterate rather than recurse.
- **Lua 5.4 Local Attributes:** Parses `<const>` (`ATTR_CONST`) and `<close>` (`ATTR_CLOSE`) annotations on `local` declarations.
- **Statements:** `local`, assignment (multi-target), call statements, `do..end`, `while`, `repeat..until`, `if/elseif/else`, numeric `for`, generic `for`, function and method declarations, `local function`, `break`, `goto`, `::label::`, and `return`.

## Bytecode Compiler (`src/compiler/codegen.fol`)

`compiler::compile_source_proto(vm, src, chunk_name)` compiles an `Ast` into a tree of `heap::Proto` objects using a register allocator with `MAX_REGS = 256` registers per frame:

- **Entry Points:**
  - `compiler::compile_source_proto(vm, src, chunk_name)` → returns top-level `Proto` ID (`_ENV` is always upvalue `0`).
  - `compiler::load_chunk(vm, src, chunk_name, mode, env_val)` → dispatches on binary signature (`byte 0 == 27`) vs text source, checks `mode` (`"t"`, `"b"`, `"bt"`), rejects binary chunks when `vm.functional` is true, initializes upvalue `0` to `env_val` (and remaining upvalues of binary chunks to `nil`), and returns a `Closure` ID.
- **Constant Folding & RK Operands:** Deduplicates constants per prototype and folds register/constant operands into `Op.kb` / `Op.kc` flags for table indexing, arithmetic, bitwise, comparison, and method lookup instructions.
- **Upvalue Resolution:** Tracks lexical scopes (`ScopeInfo`), local mutability (`is_const`, `is_close`, `is_captured`, `is_mutated`), and nested upvalue chains (`UpValDesc`).
- **Functional Mode Purity Checks:** When `vm.functional == true`, assigning to a captured local variable (either from an inner closure or in the enclosing scope after capture) or assigning to `_ENV` is rejected at compile time with `"cannot assign to a captured variable"`.
- **Labels, `goto`, and Scope Closing:** Validates duplicate labels, unresolved `goto` targets, and illegal jumps into the scope of a local variable. Emits `OP_JUMP` with a non-zero `a` close-base whenever exiting a scope containing captured locals or `<close>` variables.
- **Debug Info:** Records line numbers per instruction and, when `vm.debug_locals` is true, emits `DebugLocal` PC lifetimes for `debug.getlocal` / `debug.setlocal`.

### Instruction Set (`src/value/opcode.fol`)

`libluna` uses 46 register-based opcodes (`Opcode` sum type) dispatched via a jump table in `exec_lua_burst`:

| Category | Opcodes |
| :--- | :--- |
| **Loads & Moves** | `Move`, `LoadConst`, `LoadBool`, `LoadNil`, `Varargs`, `Closure` |
| **Tables** | `NewTable`, `GetTable`, `SetTable`, `GetUptable`, `SetUptable`, `SetList`, `Method` |
| **Upvalues** | `GetUpval`, `SetUpval` |
| **Control Flow & Loops** | `Jump`, `Test`, `TestSet`, `NumForPrep`, `NumForLoop`, `GenForCall`, `GenForLoop` |
| **Calls & Scoping** | `Call`, `TailCall`, `Return`, `MarkTbc` |
| **Arithmetic & Unary** | `Add`, `Sub`, `Mul`, `Div`, `Idiv`, `Mod`, `Pow`, `Minus`, `Not`, `Len`, `Concat` |
| **Bitwise** | `Band`, `Bor`, `Bxor`, `Shl`, `Shr`, `Bnot` |
| **Comparisons** | `Eq`, `Less`, `LessEq` |

## Hardened Binary Chunks (`src/compiler/dump.fol`)

`string.dump(fn, strip)` and `load(chunk, name, "b")` use `compiler::dump_proto` and `compiler::undump_proto`:
- **Format Header:** 5-byte magic `\x1bLuna` (`27, 76, 117, 110, 97`) followed by `DUMP_VERSION = 1`.
- **Stripping:** Passing `strip = true` omits source names, upvalue names, line tables, and `debug_locals`.
- **Exhaustive Validation on Undump:** Untrusted binary chunks can never panic the VM. `undump_proto` enforces:
  - Nesting depth `<= MAX_DUMP_DEPTH` (`120`) and item counts `<= MAX_DUMP_ITEMS` (`1,048,576`).
  - String lengths `<= MAX_STRING_LEN` and within remaining input bytes; no trailing bytes after the root prototype.
  - Valid opcode range (`0..45`), frame bounds (`num_params <= stack_size <= 256`), and upvalue count `<= 256`.
  - **Per-instruction operand verification:** Every instruction's register indices (`a`, `b`, `c`), RK constant indices (`kb`, `kc`), upvalue indices, child prototype indices (including child upvalue descriptor bounds), `SET_LIST`/`CALL`/`RETURN`/`VARARGS`/`CONCAT` ranges, and `JUMP`/`NUM_FOR`/`GEN_FOR` branch targets are bounds-checked before returning the prototype.

## Stackless VM Architecture (`src/vm/`)

The VM lives in `src/vm/helpers.fol`, `src/vm/meta.fol`, and `src/vm/exec.fol`.

### Public Entry Points

```fol
pro[exp] vm_run(
    vm[mut, bor]: heap::Vm,
    dispatch: {pro (vm[mut, bor]: heap::Vm, tid: int, native_id: int, base: int, argc: int, ret_dest: int, exp_ret: int): NativeOutcome},
): vec[value::Value] / value::LuaErr;

pro[exp] run_callable(
    vm[mut, bor]: heap::Vm,
    fn_val: value::Value,
    args[bor]: vec[value::Value],
    dispatch: ...,
): vec[value::Value] / value::LuaErr;

pro[exp] run_closure(
    vm[mut, bor]: heap::Vm,
    closure_id: int,
    args[bor]: vec[value::Value],
    dispatch: ...,
): vec[value::Value] / value::LuaErr;
```

Both `run_callable` and `run_closure` reset the main thread's stack/frames, push the initial frame via `push_call_frame`, and invoke `vm_run`. Native callbacks return a `vm::NativeOutcome` sum type:

```fol
typ[exp] NativeOutcome: ent = {
    con Returned: int;
    con PushedFrame;
    con Yielded: int;
    con SwitchedThread: int;
    con Raise: value::LuaErr;
    con Exit: int;
};
```

### Burst Loop & Fuel Metering

Inside `vm_run`:
1. Every 256 steps (or on explicit `gc_request` or when `mem_bytes - mem_base_bytes > memory_limit`), the VM invokes `heap::gc_maybe_collect`.
2. When `vm.pending_finalizers` is non-empty and the top frame is a Lua frame, the VM pops finalizers in LIFO order (reverse registration order) and schedules each `__gc` call under a `CONT_FINALIZER` frame. Errors inside `__gc` emit a warning via `emit_warning` instead of aborting execution.
3. When no debug hook is active, `vm_run` executes up to `256 - gc_tick` consecutive Lua bytecode instructions inside `exec_lua_burst` before returning to the outer loop, keeping hot loops register-cached while still honoring fuel, GC, and memory bounds tightly.
4. When `vm.fuel_enabled` is true, every instruction decrements `vm.fuel_remaining`; reaching `0` raises `ERR_FUEL` immediately.

### Continuation Frame Stack (`CallFrame`)

Every Lua thread (`heap::LuaThread`) maintains its own `stack`, `frames`, `open_upvalues`, and `tbc_slots`. The 15 frame kinds allow every Lua construct to suspend and resume without native recursion:

| Frame Kind | Purpose |
| :--- | :--- |
| `FRAME_LUA` | Executing a Lua bytecode closure |
| `FRAME_NATIVE` | Invoking a native callback through `dispatch` |
| `FRAME_PCALL` | Protected call boundary catching `ERR_LUA` |
| `FRAME_XPCALL` | Protected call with error handler (`msgh`, bounded against recursive `"error in error handling"`) |
| `FRAME_META_CONT` | Resumes after a metamethod call (`CONT_STORE_ONE`, `CONT_DISCARD`, `CONT_EQ_SKIP`, `CONT_LT_SKIP`, `CONT_LE_SKIP`, `CONT_NOT_LT_SKIP`, `CONT_METHOD`, `CONT_CONCAT_LOOP`, `CONT_TOSTRING`, `CONT_PAIRS`, `CONT_XPCALL_MSGH`, `CONT_FINALIZER`, `CONT_TABLE_CONCAT`, `CONT_IPAIRS_CHECK`) |
| `FRAME_CLOSE_CONT` | Sequentially invokes `__close(val, err)` handlers on TBC slots during scope exit, return, error unwind, or `coroutine.close` |
| `FRAME_FOR_CONT` | Generic `for` loop continuation |
| `FRAME_GSUB_CONT` | Stackless `string.gsub` function/metamethod replacement loop |
| `FRAME_SORT_CONT` | Stackless `table.sort` comparator / proxy-table metamethod continuation |
| `FRAME_RESUME_CONT` | Caller-side boundary for `coroutine.resume`, `coroutine.wrap`, `coroutine.continue`, and `coroutine.close` |
| `FRAME_IMPORT_CONT` | Functional-mode `import()` completion, caching, deep-freezing, and error-chain annotation |
| `FRAME_HOOK_CONT` | Debug line/count hook execution with re-entrancy suppression (`hook_suppress_depth`) |
| `FRAME_FORMAT_CONT` | Stackless `string.format` `%s` `__tostring` invocation |
| `FRAME_PRINT_CONT` | Stackless `print` `__tostring` invocation |
| `FRAME_REQUIRE_CONT` | Stackless `require` searcher iteration and loading-set cleanup (`CONT_REQUIRE`) |

### Metamethod Fast Paths (`src/vm/meta.fol`)

All operators check fast paths before touching metatables and return `MetaOutcome::Done(val)`, `MetaOutcome::DoneBool(b)`, or `MetaOutcome::Call({ func, args })` (with `LeOutcome` adding `CallNotLt` for `<=` fallback to `not (b < a)`):
- `meta_index` / `meta_newindex` walk up to `MAX_META_CHAIN = 2000` table links before reporting a loop error, and respect `table.interceptall`.
- `meta_arith` handles integer fast paths (`+`, `-`, `*`, `//`, `%`), float-always ops (`/`, `^`), Lua 5.4 string-to-number coercion, and NaN normalization in functional mode.
- `meta_bitwise`, `meta_unm`, `meta_bnot`, `meta_len`, `meta_eq`, `meta_lt`, `meta_le`, and `meta_concat2` follow Lua 5.4 metamethod dispatch rules, pushing a `FRAME_META_CONT` whenever a metamethod closure or native needs to execute.

### Coroutines & `<close>` Unwinding

- **Thread States:** `THREAD_SUSPENDED`, `THREAD_RUNNING`, `THREAD_NORMAL`, `THREAD_DEAD`.
- **TBC (`<close>`) Semantics:** `OP_MARK_TBC` validates that non-nil, non-false values have a `__close` metamethod and records them in `thread.tbc_slots`. On scope exit, `return`, `break`/`goto`, or error unwinding, `step_close_tbc` closes slots in strict LIFO order, passing `nil` on normal exit or the active error object on unwind. If a `__close` handler raises an error, the new error replaces the active error while remaining outer `<close>` variables still run.
- **Coroutine Error Preservation:** Matching Lua 5.4, an uncaught error in a `coroutine.create` thread suspends TBC cleanup and saves the error on the dead thread until `coroutine.close(co)` is called; `coroutine.wrap` closes TBC slots immediately and propagates the error to the caller.
- **Generic-`for` 4th Value:** The optional 4th value returned by a generic `for` iterator expression is automatically marked as a TBC variable and closed on normal completion, `break`, or error.
