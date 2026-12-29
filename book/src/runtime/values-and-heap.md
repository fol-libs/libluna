# Values, Opcodes & Arena Heap

This chapter covers `src/value/` and `src/heap/`, the foundational data representation and memory management layer of `libluna`.

## Runtime Values (`src/value/lib.fol`)

Every Lua 5.4 runtime value is represented by the `value::Value` sum type (`ent`). Scalar primitives live inline; heap-allocated objects are integer handles into the corresponding arena inside `heap::Vm`:

```fol
typ[exp] Value: ent = {
    con Nil;
    con Bool: bol;
    con Int: int;
    con Float: flt;
    con Str: int;
    con Table: int;
    con Closure: int;
    con Native: int;
    con Thread: int;
    con UserData: int;
};
```

Compiled prototype constant pools use the smaller `value::Constant` sum type (`Nil`, `Bool`, `Int`, `Float`, `Str`), convertible via `value::const_to_value`.

Helper predicates and equality checks:
- `value::is_nil(v)` — true only for `Value::Nil`.
- `value::is_truthy(v)` — false only for `Value::Nil` and `Value::Bool(false)`; all other values (including `0` and `""`) are truthy.
- `value::type_name(v)` — returns the Lua `type()` string (`"nil"`, `"boolean"`, `"number"`, `"string"`, `"table"`, `"function"`, `"thread"`, `"userdata"`).
- `value::rawequal_scalar(a, b)` — compares scalar values with exact Lua 5.4 `i64`/`f64` cross-type equality (`cmp_int_float`) and compares heap handles by ID. For full string content equality (needed when long strings > 40 bytes are not interned), use `heap::rawequal_val(vm, a, b)`.

### Error Types (`LuaErr`)

All VM, compiler, and resource errors are carried in `value::LuaErr`:

```fol
con[exp] ERR_LUA: int = 0;
con[exp] ERR_SYNTAX: int = 1;
con[exp] ERR_EOF: int = 2;
con[exp] ERR_FUEL: int = 3;
con[exp] ERR_MEMORY: int = 4;
con[exp] ERR_EXIT: int = 5;

typ[exp] LuaErr: rec = {
    kind: int,
    val: Value,
    msg: str,
    chunk: str,
    line: int,
    column: int,
    exit_code: int,
    trace: vec[str],
};
```

- `ERR_LUA` is catchable by Lua `pcall`/`xpcall` and stores arbitrary Lua error objects in `val`.
- `ERR_SYNTAX` and `ERR_EOF` report lexer/parser/undumper errors with `chunk`, 1-based `line`, and 1-based byte `column` (0 when unknown). The REPL uses `ERR_EOF` to detect incomplete multi-line input.
- `ERR_FUEL`, `ERR_MEMORY`, and `ERR_EXIT` are **uncatchable** by `pcall`/`xpcall` and unwind directly back to the host.

Constructors: `make_err_msg`, `make_err_val`, `make_err_syntax`, `make_err_syntax_at`, `make_err_fuel`, `make_err_memory`, `make_err_exit`.

### Metamethod Registry (`MM_*`)

`src/value/lib.fol` defines all 29 Lua 5.4 metamethod indices (`MM_INDEX = 0` through `MM_MODE = 28`, `MM_COUNT = 29`):

`__index`, `__newindex`, `__call`, `__len`, `__concat`, `__unm`, `__bnot`, `__add`, `__sub`, `__mul`, `__div`, `__idiv`, `__mod`, `__pow`, `__band`, `__bor`, `__bxor`, `__shl`, `__shr`, `__eq`, `__lt`, `__le`, `__tostring`, `__name`, `__metatable`, `__pairs`, `__close`, `__gc`, `__mode`.

At VM creation (`heap::new_vm`), all 29 metamethod names are pre-interned, pinned against GC (`pinned = true`), and cached in `vm.meta_str_ids` for O(1) lookup without allocating strings.

## Lua 5.4 Numeric & Byte Utilities (`src/value/num.fol`, `src/value/bytes.fol`)

`src/value/num.fol` implements Lua 5.4 numeric semantics:
- **Constants & Bounds:** `INT_MAX = 9223372036854775807`, `int_min()` (`-2^63`), `MAX_STRING_LEN = 1073741824` (1 GiB), `pos_inf()`, `neg_inf()`, `canonical_nan()`, `normalize_nan(f)`.
- **Exact Conversions & Comparisons:** `flt_to_exact_int(f)` converts floats in `[-2^63, 2^63)` with zero fractional part to `opt[int]`; `cmp_int_float(i, f)` performs exact `i64` vs `f64` ordering (`-1`, `0`, `1`, or `-2` for NaN) without losing precision on 64-bit integers.
- **Floor Arithmetic & Shifts:** `int_floor_div` (`//`), `int_floor_mod` (`%`), `flt_floor_mod`, `int_shl` (`<<`), and `int_shr` (`>>`) match Lua 5.4 wrapping, division-by-zero errors, and negative/oversized shift counts.
- **Parsing & Formatting:** `parse_lua_number` parses decimal integers, wrapping hexadecimal integers (`0x...`), decimal floats, and hexadecimal floats (`0x...p...`); `parse_lua_int_base` handles `tonumber(s, base)` for bases `2..36`; `format_lua_float(f, canon_nan)` formats floats in PUC-Rio `%.14g` style (appending `.0` for integral floats, normalizing NaN when `canon_nan` is true).

`src/value/bytes.fol` provides arbitrary binary-safe byte vector helpers (`to_u8`, `u8_to_int`, `bytes_from_str`, `bytes_eq`, `bytes_cmp`, `bytes_concat`, `bytes_slice`, `bytes_push_str`, `bytes_push_vec`, `bytes_to_str_lossy`, ASCII character predicates, `hex_digit_val`, `base36_digit_val`, `int_to_hex`) so Lua strings can contain arbitrary bytes including NUL (`\0`).

## Instruction Encoding (`src/value/opcode.fol`)

Each bytecode instruction is an `Op` record using the 46-variant `Opcode` sum type (`OP_MOVE = 0` through `OP_BNOT = 45`) with optional constant-flag bits `kb` and `kc` (RK operands):

```fol
typ[exp] Op: rec = {
    code: Opcode,
    a: int,
    b: int,
    c: int,
    kb: bol,
    kc: bol,
};
```

`VAR_MULTI = -1` encodes variable-length argument/return counts ("up to top of stack"). `UpValDesc` and `DebugLocal` describe closure captures and local variable PC lifetimes inside `heap::Proto`.

## Arena-Allocated VM Heap (`src/heap/lib.fol`, `src/heap/objects.fol`)

`heap::Vm` owns eight flat object arenas paired with free lists:

| Arena | Element Type | Free List | Base Mem Charge |
| :--- | :--- | :--- | :--- |
| `vm.strings` | `LuaString` | `vm.free_strings` | `32 + len(bytes)` B |
| `vm.tables` | `LuaTable` | `vm.free_tables` | `96` B (+ `16`/array slot, `48`/map entry) |
| `vm.protos` | `Proto` | `vm.free_protos` | `128` B (+ `24`/op, `16`/const) |
| `vm.upvalues` | `UpValue` | `vm.free_upvalues` | `32` B |
| `vm.closures` | `Closure` | `vm.free_closures` | `48` B (+ `8`/upvalue) |
| `vm.callbacks` | `NativeCb` | `vm.free_callbacks` | `48` B |
| `vm.threads` | `LuaThread` | `vm.free_threads` | `128` B (+ `16`/stack slot, `96`/frame) |
| `vm.userdata` | `UserData` | `vm.free_userdata` | `96` B (+ `16`/uservalue) |

### String Interning

`heap::intern_bytes` and `heap::intern_str` intern all short strings up to `SHORT_STR_MAX = 40` bytes in an open-chained hash table (`vm.str_buckets`, load factor `0.75`), guaranteeing pointer-ID deduplication for identifiers, table keys, and short literals. Strings longer than 40 bytes are allocated directly without entering the intern table, avoiding hash-table bloat on large buffers; `heap::str_eq` checks ID equality first, then cached hash, then byte equality.

### Open & Closed Upvalues

`UpValue` tracks whether a captured variable still lives on a coroutine's stack (`is_open = true`, referencing `thread_id` + `stack_idx`) or has been closed into `closed: Value`:
- `heap::upvalue_get_open(vm, tid, stack_idx)` reuses an existing open upvalue for the same stack slot so sibling closures share mutations.
- `heap::close_upvalues_from(vm, tid, min_idx)` snapshots stack values into `closed` and detaches them when leaving a lexical scope, returning, tail-calling, or unwinding an error.
- `heap::upvalue_get` / `heap::upvalue_set` transparently read/write either the live stack slot or the closed cell.

### Deep Freeze & Empty Table Markers

- `heap::deep_freeze(vm, root)` performs a cycle-safe iterative traversal marking reachable tables `readonly = true` and recursively freezing their metatables, keys, values, userdata metatables, and closure upvalues.
- `heap::empty_marked(vm, as_list)` creates an empty table tagged with the VM's frozen sentinel metatable `vm.empty_list_mt` or `vm.empty_map_mt`, queried by `heap::is_marked_list` and `heap::is_marked_map`. This allows empty Lua tables (`lib.empty_list()` vs `lib.empty_map()`) to round-trip unambiguously through JSON (`[]` vs `{}`) and TOML.

## Hybrid Array + Hash Tables (`src/heap/table.fol`)

Each `LuaTable` combines a dense 1-based `array: vec[Value]` with a chained hash map (`entries`, `free_entries`, `buckets`, `map_count`):

- **Key Normalization:** `normalize_key` rejects `nil` and `NaN` on writes (`"table index is nil"`, `"table index is NaN"`) and normalizes integral floats (including `-0.0` → `0`) to `Value::Int` per Lua 5.4 rules. `normalize_lookup_key` returns `nil` cleanly on lookups.
- **Array Promotion:** Storing at `idx == len(array) + 1` on a non-weak table appends directly to `array` and pulls consecutive integer keys (`idx + 1, idx + 2, ...`) out of the hash part into the array.
- **Border Operator (`#t`):** `table_raw_len` computes a valid Lua 5.4 border using binary search over the array part when it ends in `nil`, or exponential probing + binary search over the hash part (overflow-safe up to `INT_MAX`).
- **Weak Tables:** Calling `table_set_metatable` parses `__mode` (`WEAK_NONE`, `WEAK_K`, `WEAK_V`, `WEAK_KV`). When a table becomes weak, `table_demote_array_to_map` migrates all array elements into hash entries so weak clearing operates uniformly. In functional mode (`vm.functional == true`), attaching a metatable with `__gc` or `__mode` is rejected.
- **Readonly & Interception Flags:** `readonly = true` causes `table_raw_set`, `table_clear`, and `table_set_metatable` to report an error (powering both `table.freeze` and functional immutability). `intercept_all = true` (set by `table.interceptall`) forces `__newindex` to fire even when a key already exists.
- **Functional Canonical Ordering:** `table_sorted_keys_functional` collects all keys, rejects non-scalar keys (tables, functions, threads, userdata), and merge-sorts them in strict deterministic order: `Bool` (`false < true`) `<` `Number` (exact numeric order via `cmp_int_float`) `<` `String` (lexicographical byte order).

## Mark-and-Sweep GC with Ephemerons & Finalizers (`src/heap/gc.fol`)

`heap::gc_collect(vm)` runs a complete, cycle-collecting five-phase stop-the-world collector:

1. **Reset Mark Bits:** Clears `marked` across all eight arenas (retaining `marked = true` for pinned strings such as the 29 metamethod names).
2. **Root Marking & Worklist Drain:** Traces `globals_table`, `registry_table`, `string_mt`, `file_mt`, `func_lib_table`, `func_next_fn`, `main_thread`, `current_thread`, default I/O handles, `empty_list_mt`, `empty_map_mt`, `hook_func`, `event_callbacks`, `gc_roots`, `func_import_cache`, `func_declarations`, and already-`pending_finalizers`.
   - For `WEAK_V` tables, keys and string values are marked (per Lua 5.4 §2.5.4, strings are values and never collected from weak tables).
   - For `WEAK_K` and `WEAK_KV` tables, string keys/values are marked while non-string entries wait for the ephemeron pass.
3. **Multi-Pass Ephemeron Fixed Point (`gc_propagate_ephemerons`):** Iterates over live `WEAK_K` tables until fixed point: whenever an entry's key is marked, its value is marked and traced. Cyclic key-value chains whose keys are unreachable from outside the weak table are collected cleanly.
4. **Weak-Value Clearing & Finalizer Resurrection:**
   - Clears unreachable values from `WEAK_V` and `WEAK_KV` tables **before** finalizer resurrection, matching Lua 5.4 semantics.
   - Moves unreachable objects registered in `vm.finalizers` into `vm.pending_finalizers` (marking `finalized = true` so each object finalizes at most once), resurrects them and their transitive references, and re-runs the ephemeron fixed-point pass.
   - Clears remaining dead keys from `WEAK_K` and `WEAK_KV` tables **after** resurrection.
5. **Sweep & Accounting:** Reclaims dead objects back to their arena free-lists, closes any leaked OS file descriptor on swept `UD_FILE` userdata, rehashes the short-string table if needed, recomputes `vm.mem_bytes`, and sets `vm.gc_threshold = max(262144, live_bytes * 2)`.

### Pacing & Hard Memory Ceiling

`heap::gc_maybe_collect(vm)` is called periodically by the VM loop (every 256 instructions, on explicit `collectgarbage` requests, or whenever `mem_bytes - mem_base_bytes > memory_limit`):
- If `memory_limit > 0` and net allocations exceed `memory_limit`, it forces a full `gc_collect` first.
- If net allocations still exceed `memory_limit` after collection, it reports `value::make_err_memory(vm.memory_limit)` (`ERR_MEMORY`), terminating execution immediately without allowing `pcall` to catch the error.
