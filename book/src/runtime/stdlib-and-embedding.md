# Standard Library, Embedding & Host Confinement

This chapter covers `src/stdlib/` and `src/host/`: the complete Lua 5.4 standard library, the bounded pattern engine, host-side embedding APIs (fuel-bounded execution and persistent event callbacks), and confined package loading.

## Loading Standard Libraries (`src/stdlib/lib.fol`)

`libluna` provides composable library loaders so embedders can expose exactly the capabilities they want:

| Loader | Installs | Functional-VM Behavior |
| :--- | :--- | :--- |
| `stdlib::load_pure_core(vm)` | `base`, `string`, `table`, `math`, `utf8` | Allowed (used by `new_functional_vm`) |
| `stdlib::load_core(vm)` / `try_load_core(vm)` | `load_pure_core` + `coroutine` | No-op / returns error on functional VM |
| `stdlib::load_io(vm)` / `try_load_io(vm)` | `io` and file userdata metatable | Refused on functional VM |
| `stdlib::load_os(vm)` / `try_load_os(vm)` | `os` | Refused on functional VM |
| `stdlib::load_package(vm)` / `try_load_package(vm)` | `package` and `require` (unrestricted `./?.lua;./?/init.lua`) | Refused on functional VM |
| `stdlib::load_package_with(vm, cfg)` / `try_load_package_with(vm, cfg)` | Confined `package` and `require` using `heap::PackageConfig` | Refused on functional VM |
| `stdlib::load_debug(vm)` / `try_load_debug(vm)` | `debug` | Refused on functional VM |
| `stdlib::load_full(vm)` | `core` + `io` + `os` + `package` + `debug` | No-op on functional VM |

Convenience VM constructors:
- `stdlib::new_core_vm()` → `heap::new_vm()` + `load_core`
- `stdlib::new_full_vm()` → `heap::new_vm()` + `load_full`
- `stdlib::run_lua_source(vm, source, chunk_name)` → compiles `source` with `_ENV = globals_table` and runs it via `vm::run_closure(..., dispatch_stdlib)`.

## Lua 5.4 Standard Library Modules

Every standard Lua 5.4 module is implemented in `src/stdlib/`:

### `base` (`src/stdlib/base.fol`)
Globals: `_G`, `_VERSION` (`"Lua 5.4"`), `_LUNA` (`"0.8.0"`), `assert`, `collectgarbage`, `dofile`, `error`, `getmetatable`, `ipairs`, `load`, `loadfile`, `next`, `pairs`, `pcall`, `print`, `rawequal`, `rawget`, `rawlen`, `rawset`, `select`, `setmetatable`, `tonumber`, `tostring`, `type`, `warn`, `xpcall`.

### `coroutine` (`src/stdlib/coroutine.fol`)
Functions: `create`, `resume`, `yield`, `status`, `running`, `isyieldable`, `wrap`, `close`, plus the Luna/piccolo extensions **`coroutine.continue`** (resumes like `wrap` without returning a leading boolean) and **`coroutine.yieldto`** (symmetric transfer to another coroutine).

### `string` (`src/stdlib/string.fol`, `pattern.fol`, `format.fol`, `pack.fol`)
Functions: `byte`, `char`, `dump`, `find`, `format`, `gmatch`, `gsub`, `len`, `lower`, `match`, `pack`, `packsize`, `rep`, `reverse`, `sub`, `unpack`, `upper`. Also attaches `string` as `__index` on `vm.string_mt` so string methods (`s:sub(...)`) work everywhere.
- **Pattern Engine (`pattern.fol`):** Full Lua 5.4 pattern syntax (`%a`–`%x`, `%bxy`, `%f[set]`, captures, back-references, frontier patterns, stackless function/table/metamethod `gsub` replacements) bounded by `PAT_MAX_CAPTURES = 32`, `PAT_MAX_DEPTH = 200`, and `PAT_MAX_STEPS = 2000000` plus VM fuel checks to stop catastrophic backtracking (ReDoS).
- **Formatting (`format.fol`):** Full Lua 5.4 `string.format` including `%q`, `%a`/`%A`, `%e`/`%g`/`%f`, `%d`/`%i`/`%u`/`%o`/`%x`/`%X`, `%c`, `%s` (with stackless `__tostring` continuation), and `%p` (forbidden in functional mode).
- **Binary Packing (`pack.fol`):** Full Lua 5.4 `string.pack`, `string.unpack`, and `string.packsize` (`<`, `>`, `=`, `!`, `b`/`B`, `h`/`H`, `l`/`L`, `j`/`J`, `T`, `i[n]`/`I[n]`, `f`, `d`, `n`, `c[n]`, `z`, `s[n]`, `x`, `Xop`), enforcing `MAX_STRING_LEN` and VM memory limits.

### `table` (`src/stdlib/table.fol`)
Standard functions: `concat` (with metamethod continuations), `insert`, `move`, `pack`, `remove`, `sort` (stackless, detects invalid non-strict-weak-order comparators, works on proxy tables and across yields), `unpack`.
Extensions:
- **`table.freeze(t)`** — marks `t` readonly (`vm.tables[tid].readonly = true`) and returns `t`.
- **`table.isfrozen(t)`** — returns whether `t` is readonly.
- **`table.clear(t)`** — removes all array and hash entries from a non-frozen table.
- **`table.interceptall(t)`** — enables `intercept_all` on `t` so `__newindex` fires even when overwriting existing keys (stripped in functional mode).

### `math` (`src/stdlib/math.fol`)
Functions: `abs`, `acos`, `asin`, `atan`, `ceil`, `cos`, `deg`, `exp`, `floor`, `fmod`, `log`, `max`, `min`, `modf`, `rad`, `random`, `randomseed`, `sin`, `sqrt`, `tan`, `tointeger`, `type`, `ult`.
Constants: `pi`, `huge`, `maxinteger`, `mininteger`.

### `utf8` (`src/stdlib/utf8.fol`)
Functions: `char`, `codes`, `codepoint`, `len`, `offset`, plus `utf8.charpattern`.

### `os` (`src/stdlib/os.fol`)
Functions: `clock`, `date`, `difftime`, `execute`, `exit` (raises `ERR_EXIT` with exit code), `getenv`, `remove`, `rename`, `time`, `tmpname`.

### `io` (`src/stdlib/io.fol`)
Standard handles: `io.stdin`, `io.stdout`, `io.stderr`.
Module functions: `open`, `close`, `flush`, `input`, `output`, `lines`, `popen`, `read`, `tmpfile`, `type`, `write`.
File handle methods (`file_mt`, with `__name = "FILE*"`, `__tostring`, `__gc`, and `__close` so `<close>` auto-closes files): `close`, `flush`, `lines`, `read`, `seek`, `setvbuf`, `write`.

### `package` (`src/stdlib/package.fol`)
Global `require` and `package` table (`config`, `path`, `loaded`, `preload`, `searchers`, `searchpath`). `require` tracks in-progress modules in a private loading set (with `CONT_REQUIRE` frame unwinding via `heap::release_loading`) so circular dependencies raise `"loop or previous error loading module '...'"`, while failed or aborted loads cleanly release the module name for retry.

### `debug` (`src/stdlib/debug.fol`)
Functions: `gethook`, `sethook` (line and count hooks), `getinfo`, `getlocal`, `setlocal`, `getmetatable`, `setmetatable`, `getregistry`, `getupvalue`, `setupvalue`, `getuservalue`, `setuservalue`, `traceback`, `upvalueid`, `upvaluejoin`.

## Embedding API (`src/stdlib/embed.fol`)

`src/stdlib/embed.fol` provides host-facing entry points for executing Lua code safely and wiring bidirectional event hooks.

> **Note:** `call_value`, `call_with_fuel`, `execute_with_fuel`, `event_emit`, and `event_emit_with_fuel` restart the VM's main thread; host code should call them from outside a running Lua native callback.

### Fuel-Bounded Calls

```fol
typ[exp] FuelCall: rec = {
    values: vec[value::Value],
    fuel_left: int,
};
```

- `stdlib::call_value(v, func, args)` — calls any Lua closure, native, or `__call`-able value on the main thread without modifying the current fuel settings.
- `stdlib::call_with_fuel(v, func, args, fuel)` — runs `func(args...)` with a temporary instruction budget of `fuel`. Restores the VM's prior `fuel_enabled`, `fuel_remaining`, and `fuel_limit` afterwards (leaving the VM completely usable even after a budget error). Formats `ERR_FUEL` as `"execution exceeded instruction budget of <fuel>"` and `ERR_MEMORY` as `"execution exceeded memory limit of <memory> bytes"`.
- `stdlib::execute_with_fuel(v, source, chunk_name, fuel)` — compiles `source` (mode `"bt"`) and calls it with `call_with_fuel`.

```fol
var[mut] v: libluna::heap::Vm = libluna::stdlib::new_core_vm();
v.memory_limit = 2097152; // 2 MiB net allocation ceiling

var res: libluna::stdlib::FuelCall = libluna::stdlib::execute_with_fuel(
    [mut, bor]v,
    "return 20 + 22",
    "=snippet",
    10000,
) || on(err) {
    // Handle ERR_SYNTAX, ERR_LUA, ERR_FUEL, or ERR_MEMORY
    ...
};
```

### Persistent Event Callbacks

Host applications can expose an event bus (`on`, `once`, `off`) to Lua scripts while keeping registered Lua functions rooted across garbage collection:

```fol
typ[exp] EventResult: rec = {
    id: int,
    ok: bol,
    values: vec[value::Value],
    err: value::LuaErr,
    fuel_left: int,
};
```

- `stdlib::event_install(v, target_table_id)` — installs `on(event, fn) -> id`, `once(event, fn) -> id`, and `off(id) -> bool` on any Lua table (e.g., an `app` global).
- `stdlib::event_register(v, event, func, once) -> id` — registers a callback from FOL.
- `stdlib::event_unregister(v, id) -> bol` — removes a callback by ID.
- `stdlib::event_clear(v, event)` / `stdlib::event_clear_all(v)` — clears listeners for one event or all events.
- `stdlib::event_count(v, event)` / `stdlib::event_total(v)` — inspects listener counts.
- `stdlib::event_emit(v, event, args) -> vec[EventResult]` — invokes all listeners registered for `event` at the start of emission in registration order. `once` listeners are removed before invocation; listeners unregistered by an earlier listener during emission are skipped; emission arguments and earlier results stay GC-rooted until all listeners finish.
- `stdlib::event_emit_with_fuel(v, event, args, fuel) -> vec[EventResult]` — same as `event_emit`, giving each listener its own instruction budget of `fuel`. A failing or over-budget listener sets `res.ok = false` without aborting subsequent listeners.

```fol
var[mut] h: libluna::heap::Vm = libluna::stdlib::new_core_vm();
var app_tid: int = libluna::heap::table_new([mut, bor]h, 0, 4);
libluna::stdlib::event_install([mut, bor]h, app_tid);
libluna::heap::set_global_str([mut, bor]h, "app", libluna::value::Value::Table(app_tid));

// Lua script calls: app.on("tick", function(n) return n * 10 end)
var args: vec[libluna::value::Value] = { libluna::value::Value::Int(2) };
var outcomes: vec[libluna::stdlib::EventResult] =
    libluna::stdlib::event_emit_with_fuel([mut, bor]h, "tick", [bor]args, 50000);
```

## Confined `package` & Host Confinement (`src/host/lib.fol`, `src/stdlib/package.fol`)

When embedding Lua with module loading, full `load_package` allows arbitrary filesystem paths and modifying `package.searchers`. Use `stdlib::load_package_with(v, cfg)` instead, starting from the deny-by-default `heap::restricted_package()`:

```fol
typ[exp] ModuleSource: rec = {
    found: bol,
    source: vec[u8],
    reason: str,
};

typ[exp] PackageConfig: rec = {
    roots: vec[str],
    allow_binary: bol,
    allow_searchpath: bol,
    freeze_searchers: bol,
    freeze_path: bol,
    max_module_bytes: int,
    path_templates: vec[str],
    has_loader: bol,
    loader: {pro (name: str): ModuleSource},
};
```

Defaults of `heap::restricted_package()`:
- `roots = {}` (no filesystem access)
- `allow_binary = false` (rejects `\x1b` binary chunks)
- `allow_searchpath = false` (`package.searchpath` is omitted)
- `freeze_searchers = true` (`package.searchers` is frozen and pinned in `require`'s upvalue)
- `freeze_path = true` (changes to `package.path` from Lua are ignored by the root searcher)
- `max_module_bytes = 4194304` (4 MiB per module)
- `path_templates = { "?.lua", "?/init.lua" }`
- `has_loader = false`

Restricted module names reject `/`, `\`, NUL bytes, empty names, and empty dot-separated segments (such as `..` or `a..b`).

### Host Primitives (`src/host/lib.fol`)

Both `search_in_roots` and functional file reads rely on `src/host/lib.fol`:
- `host::read_limited(path, limit) -> FileRead { bytes, over, error }`: Checks `is_dir` and `fstat` up front; rejects oversized regular files before reading, and streams pipes/unknown-size files in `65536`-byte chunks (`READ_CHUNK`), stopping immediately once `limit` bytes are exceeded (`over = true`). A negative `limit` means unlimited.
- `host::is_inside(root, target) -> bol`: Verifies that canonical path `target` equals `root` or lies strictly beneath `root + "/"`.
- `host::resolve_inside(root, relative) -> str`: Rejects empty paths, leading `/`, leading `.`, and any `..` segment, resolves symlinks via `std::fs::resolve`, and verifies `is_inside(root, resolved)`, returning `""` on missing files or symlink escapes.
