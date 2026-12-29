# Pure Sandbox, Caching & Manifest Materialization

This chapter explains how `libluna`'s pure functional configuration engine (`src/functional/eval.fol`, `data.fol`, `formats.fol`, `files.fol`) guarantees deterministic, sandboxed, cacheable evaluation and safe file materialization.

## The Pure Functional Sandbox

`functional::new_functional_vm()` constructs a sealed Lua 5.4 VM (`vm.functional = true`) with strict determinism and purity guarantees:

### 1. Stripped Impure APIs
Only `load_pure_core` (`base`, `string`, `table`, `math`, `utf8`) is loaded, and then all side-effecting or nondeterministic globals are removed:
- **Omitted libraries:** `coroutine`, `io`, `os`, `package`/`require`, `debug` (and attempting to attach them via `try_load_*` fails).
- **Removed globals:** `collectgarbage`, `dofile`, `loadfile`, `print`.
- **Removed module fields:** `math.random`, `math.randomseed`, `string.dump`, `table.interceptall`.

### 2. Frozen Shared Environment
- The embedded standard library (`lib.lua`) is evaluated once and installed as global `lib`.
- `_G` (including `lib`, `math`, `string`, `table`, `utf8`) and `string`'s metatable (`vm.string_mt`) are deeply frozen via `heap::deep_freeze`.
- Every chunk (root file, imported `.lua` module, and `--schema` file) executes inside its own fresh mutable environment table (`functional::environment_over`) whose `__index` falls back to the frozen shared scope (`inputs`, `import`, `read_file`, `read_dir`, optional API, and `_G`). One module's globals never leak into another.
- Imported results and the final evaluation result are deeply frozen before being cached or returned.

### 3. Determinism & Compile-Time Purity
- **No Mutable Captures:** Assigning to a captured local variable (upvalue) or `_ENV` is a compile-time error (`"cannot assign to a captured variable"`).
- **Text-Only `load`:** Binary chunks are forbidden in both `load()` and `compiler::load_chunk`.
- **No GC/Weak Hooks:** `setmetatable` rejects `__gc` and `__mode`.
- **No Pointer Leakage:** `string.format` forbids `%p`, and `tostring()` omits hex addresses (`"table"`, `"function"`, `"userdata"`).
- **Canonical Floats:** NaN bit patterns are normalized to `canonical_nan()` so `string.pack("d", 0/0) == string.pack("d", -(0/0))`.
- **Canonical Iteration:** `pairs()` and `next()` iterate tables in deterministic key order (`boolean < number < string`, rejecting table/function/thread/userdata keys). Tables with a `__pairs` metamethod continue to invoke `__pairs`.

## Root-Confined File Access (`import`, `read_file`, `read_dir`)

All filesystem access during evaluation is confined to `root_dir` (`--root`, defaulting to the parent directory of the evaluated file). Relative paths may not be empty, start with `/`, or contain `.` or `..` segments; symlinks are canonicalized and rejected if they resolve outside `root_dir`.

| Global | Behavior |
| :--- | :--- |
| `import(name)` | Evaluates `name` relative to `root_dir` at most once (memoized in `vm.func_import_cache`), freezes the result, and tracks its SHA-256 hash. Files ending in `.json` or `.toml` are parsed directly as frozen data. Detects import cycles with full import-site traces. |
| `read_file(name)` | Reads raw bytes of `name` inside `root_dir` (within `HostLimits`), records its SHA-256 hash in `vm.func_files`, and returns a Lua string. |
| `read_dir(name)` | Lists entries of directory `name` (`"."` for `root_dir`) as a frozen map `{ [entry_name] = "file" | "directory" | "other" }`. Records the SHA-256 of the canonical listing under `name .. "/"` so cache invalidation detects added, removed, or retyped directory entries. |

### Entry Point Convention
If the evaluated root Lua file returns a **function**, `functional::evaluate` automatically invokes it with the frozen `inputs` table and uses its return value as the configuration result. Otherwise, the returned value itself is the result.

## Resource & Safety Limits

Every evaluation is guarded by four independent layers of limits configured in `functional::EvalOptions`:

### VM Limits
| Option Field | CLI Flag | Default |
| :--- | :--- | :--- |
| `opts.fuel` | `--fuel N` | `4294967296` (2^32 instructions) |
| `opts.memory_limit` (`opts.has_memory`) | `--memory BYTES` | `1073741824` (1 GiB) |

### Data Conversion Limits (`heap::DataLimits`)
Enforced across Lua → `DataStore`, `DataStore` → Lua, canonical binary encoding, and JSON/TOML/YAML/INI encoders/decoders:

| Field | Default (`heap::default_data_limits()`) | Protects Against |
| :--- | :--- | :--- |
| `max_depth` | `512` | Deeply nested tables, JSON, or TOML structures |
| `max_nodes` | `1,000,000` | Shared-table DAG expansion bombs (e.g., `t = { t, t }` × 30) |
| `max_bytes` | `67,108,864` (64 MiB) | In-memory data trees (`32` bytes per node + string bytes) |
| `max_encoded_bytes` | `67,108,864` (64 MiB) | Oversized serialized output buffers |

### Host Read & Declaration Limits (`heap::HostLimits`)
A negative value disables a bound:

| Field | Default (`heap::default_host_limits()`) | Protects Against |
| :--- | :--- | :--- |
| `max_file_bytes` | `16,777,216` (16 MiB) | Single oversized file read (root, schema, `import`, `read_file`) |
| `max_total_read_bytes` | `67,108,864` (64 MiB) | Cumulative bytes read across the entire evaluation |
| `max_files` | `4,096` | Excessive distinct file reads |
| `max_dir_entries` | `4,096` | Huge `read_dir` listings |
| `max_declarations` | `100,000` | Unbounded recorded API calls |

## Recorded Host APIs (`functional::Api`)

Applications that use `libluna` for declarative configuration can expose a structured global namespace (e.g. `--api app` or `opts.api_name = "app"`) whose functions record calls without performing side effects during evaluation:

- **`AK_RECORD`** (`api_record`, `api_record_with`, `--record PATH`): Exposes a function at dotted `PATH` (e.g., `env.set`). Each call freezes its arguments, captures the nearest Lua `SourceSite` (`file`, `line`, `column`), and appends a `RecordedDecl` to `vm.func_declarations`. Returns nothing.
- **`AK_RETURNING`** (`api_returning`, `api_returning_with`, `--returning PATH=JSON`): Exposes a pure function at `PATH` that always returns a frozen copy of the given `DataStore` value.
- **`AK_VALUE`** (`api_value`, `api_value_with`, `--value PATH=JSON`): Exposes a frozen plain data value at `PATH`.

At the end of evaluation:
- `ev.declarations` holds a `DataStore` list of `{ name = "<path>", args = [ ... ] }` objects.
- `ev.declaration_locations` holds a parallel `vec[opt[heap::SourceSite]]` giving the exact call site (`file:line`) of each recorded declaration. Call sites are preserved in the cache **without** affecting `ev.output_hash`, so moving comments or blank lines does not churn downstream build hashes.

## Schema Validation (`--schema`)

When `opts.has_schema` is true (`--schema FILE`), the schema file is evaluated inside the same pure sandbox and must return a `lib.types` schema object. `evaluate` then calls `lib.check(result, schema, "config")`, filling in defaults and returning the normalized value (or failing with a path-qualified error). The schema's SHA-256 digest is included in both `ev.files` (under `"schema:" + schema_path`) and the cache key.

## Diagnostics & Error Formatting

- **Compile Errors:** Reported as `name:line:column: message` (or `name:line: message` when column is 0) followed by the offending source line and a `^` caret under the column.
- **Import Traces:** Errors occurring inside imported files append `\n  in '<name>', imported from <site>` frames.
- **Structured Parsing:** `functional::eval_diagnostic(message)` parses any evaluation error string into a `functional::Diagnostic { message, location: opt[SourceSite], trace: vec[SourceSite] }` for IDE or host-tool integration.

## Content-Addressed Caching (`--cache`)

`evaluate` computes two deterministic SHA-256 hex digests over canonical binary `DataStore` encodings (`data_canonical`):

1. **Cache Lookup Key (`cache_key`):**
   `SHA-256(canonical([ "luna-functional-2", "0.8.0", name, source_hash, inputs, api_desc_or_nil, schema_hash_or_nil ]))`
   Stored atomically as `<cache_dir>/<cache_key>.luna`.
2. **Cache Validation (`try_load_cache`):**
   On lookup, `libluna` re-hashes every recorded import/read file and directory listing recorded in the cache entry against the current filesystem under `root_dir`. If every dependency matches, it returns the cached `Evaluated` with `cached = true` without starting a Lua VM.
3. **Evaluation Digests:**
   - `ev.input_hash`: `SHA-256(canonical([ "luna-functional-2", "0.8.0", name, all_files_map, inputs, api_desc_or_nil ]))`
   - `ev.output_hash`: `SHA-256(canonical({ declarations = ..., value = ... }))`

## Data Model & Codecs (`src/functional/data.fol`, `formats.fol`)

`DataStore` is an arena of `DataNode`s (`DATA_NIL`, `DATA_BOOL`, `DATA_INT`, `DATA_FLOAT`, `DATA_STR`, `DATA_LIST`, `DATA_MAP`) with strict canonical key ordering on maps.

- **Lua → Data Conversion (`data_from_value`):** Rejects cycles, functions, threads, and userdata. Distinguishes lists from maps:
  - Non-empty tables whose keys are contiguous integers `1..n` become `DATA_LIST`.
  - Empty tables marked by `lib.empty_list()` become `DATA_LIST`; plain `{}` or `lib.empty_map()` become `DATA_MAP`.
- **Canonical Binary (`data_canonical` / `data_from_canonical`):** Compact, lossless binary format used for SHA-256 hashing and `.luna` cache files.
- **JSON (`data_to_json` / `data_from_json`):** RFC 8259 compliant, canonical sorted keys, shortest round-trip float formatting, optional `pretty` indentation. Rejects non-UTF-8 strings, NaN/Inf floats, and non-string map keys.
- **TOML (`data_to_toml` / `data_from_toml`):** Full TOML 1.0 parser and canonical emitter supporting sections (`[a.b]`), arrays of tables (`[[items]]`), inline tables, bare/quoted keys, `inf`/`nan`, and `empty_list()` preservation (`items = []`). Rejects `nil` values.
- **YAML (`data_to_yaml`):** Canonical YAML emitter with sorted keys and proper quoting.
- **INI (`data_to_ini`):** Flat key/section emitter (`[section]\nkey=value\n`, repeating keys for list values). Requires a top-level map and rejects `\n`, `\r`, `=`/`[` in keys, `]` in section names, and NaN/Inf.

## Manifest-Tracked File Materialization (`src/functional/files.fol`)

`functional::write_files(ds, root_nid, out_dir, force)` (invoked by `libluna build`) writes a map of relative file paths to `out_dir`:

- **Accepted File Entries:** Each map value must be either:
  - a string (written with mode `0644`), or
  - a map `{ text = <string>, executable = <bool> }` (written with mode `0755` when `executable = true`, else `0644`).
- **Path Safety:** Rejects absolute paths, NUL bytes, trailing `/`, `.`, `..`, the manifest name itself (`.luna-files.json`), and any intermediate symlink escaping `out_dir`.
- **Manifest Ownership (`.luna-files.json`):** Stores `{ "files": { "<relpath>": "<sha256>" }, "format": "luna-files-1" }`.
  - **Conflict Detection:** Before writing anything, every target file is checked. If a file exists on disk with a different hash/mode and either is not in the manifest or was modified externally since `libluna` wrote it, `write_files` fails with a conflict list unless `force = true`. Directories at a file path always conflict.
  - **Atomic Writes:** New/changed files and the manifest itself are written to a sibling temp file (`.luna-tmp-*`), `chmod`ded, and atomically renamed into place.
  - **Stale Pruning:** Previously managed files no longer present in the new spec are deleted (along with empty parent directories up to `out_dir`) if their on-disk hash still matches the manifest; if modified externally, they are preserved and reported in `Written.kept`.

The returned `functional::Written` record lists `written`, `unchanged`, `removed`, and `kept` paths.
