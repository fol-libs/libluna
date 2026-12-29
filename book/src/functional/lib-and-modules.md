# The `lib.*` Standard Library, Schemas & Module System

Every pure functional VM embeds `lib.lua` (`src/functional/embedded.fol`) as the deeply frozen global `lib`. Every function in `lib` is pure, returns fresh tables, and leaves its inputs untouched so it works seamlessly on frozen data.

## Empty Table Markers & Predicates

Because Lua has a single table type, an empty `{}` is ambiguous when serialized to JSON or TOML. `libluna` solves this with frozen sentinel metatables (`empty_list_mt`, `empty_map_mt`):

| Function | Signature | Description |
| :--- | :--- | :--- |
| `lib.empty_list` | `() -> any[]` | Returns an empty table tagged as a list (`[]` in JSON/TOML). |
| `lib.empty_map` | `() -> table` | Returns an empty table tagged as a map (`{}` in JSON/TOML). |
| `lib.is_list` | `(value) -> boolean` | True if `value` is a marked empty list or a contiguous `1..#value` table with no other keys. |

All list-returning `lib.*` helpers (`map`, `filter`, `concat`, `range`, `unique`, `sort`, `keys`, `values`) initialize their results with `lib.empty_list()`, and map-returning helpers (`merge`, `deep_merge`, `group_by`, `map_values`, `filter_values`, `from_pairs`) initialize with `lib.empty_map()`.

## Merging, Lists, Maps & Strings (56 Helpers)

### Merging
- `lib.merge(...)` — Shallow left-to-right map merge (Nix `//`); later maps win per key.
- `lib.deep_merge(base, override)` — Recursive map merge (Nix `recursiveUpdate`); nested non-list maps merge recursively while lists and scalars are replaced.

### Lists
- `lib.map(list, f)` — Maps `f(value, index)` over `ipairs(list)`.
- `lib.filter(list, keep)` — Keeps elements where `keep(value, index)` is truthy.
- `lib.fold(list, initial, f)` — Left fold `acc = f(acc, value)`.
- `lib.concat(...)` — Concatenates any number of lists.
- `lib.flatten(lists)` — Concatenates a list of lists one level deep.
- `lib.range(first, last)` — Inclusive integer range `{ first, ..., last }` (returns `empty_list()` if `first > last`).
- `lib.find(list, test)` — Returns first `value, index` matching `test(value, index)`, or `nil`.
- `lib.any(list, test)` — True if any element matches `test(value, index)`.
- `lib.all(list, test)` — True if all elements match `test(value, index)`.
- `lib.contains(list, value)` — True if any element satisfies `lib.equal(v, value)`.
- `lib.unique(list)` — Deduplicates preserving first occurrence (using `lib.equal`).
- `lib.sort(list, less?)` — Non-mutating copy + `table.sort`.
- `lib.group_by(list, key_of)` — Groups list elements into a map `{ [key_of(v)] = { ... } }`.

### Maps
- `lib.keys(map)` — List of keys in canonical `pairs` order.
- `lib.values(map)` — List of values in canonical `pairs` order.
- `lib.map_values(map, f)` — Transforms each entry via `f(value, key)`.
- `lib.filter_values(map, keep)` — Keeps entries where `keep(value, key)` is truthy.
- `lib.from_pairs(list)` — Builds a map from `{ { key, val }, ... }`.

### Strings & Paths
Separators, affixes, and replacements are always plain text (never Lua patterns):
- `lib.split(text, separator)` — Splits `text` on non-empty `separator`.
- `lib.join(list, separator?)` — Joins list strings with `separator` (default `""`).
- `lib.replace(text, from, to)` — Plain-text global replacement.
- `lib.starts_with(text, prefix)` / `lib.ends_with(text, suffix)`
- `lib.remove_prefix(text, prefix)` / `lib.remove_suffix(text, suffix)`
- `lib.trim(text)` — Strips leading and trailing ASCII whitespace (` `, `\t`–`\r`).
- `lib.dedent(text)` — Strips a blank first line and the common leading indentation of all non-blank lines (like Nix `''` multiline strings).
- `lib.basename(path)` / `lib.dirname(path)` — POSIX path splitting (stripping trailing slashes while keeping `"/"`).
- `lib.escape_shell(text)` — Leaves shell-safe words (`^[%w,._+:@%%/-]+$`) unquoted and single-quotes everything else (`'` → `'\''`).

### Structural Operations
- `lib.equal(a, b)` — Deep, cycle-safe structural equality; distinguishes `empty_list()` from `empty_map()` / `{}`.
- `lib.copy(value)` — Cycle-preserving mutable deep copy (retaining metatables).
- `lib.rewrite(tree, replace)` — Persistent structural rewrite by table identity (`replace` is a lookup table or `fun(node) -> replacement?`); only rebuilds ancestor tables along modified paths, sharing unchanged subtrees.

### Encodings
- `lib.to_json(value, options?)` — Canonical JSON (`options = { pretty = true }` for indented output).
- `lib.to_toml(value)` — Canonical TOML 1.0.
- `lib.to_yaml(value)` — Canonical YAML.
- `lib.to_ini(value)` — Canonical INI.
- `lib.from_json(text)` — Parses JSON into Lua values (preserving `[]` as `empty_list()` and `{}` as `empty_map()`).
- `lib.from_toml(text)` — Parses TOML 1.0 into Lua tables.

## Schema Validation (`lib.types` & `lib.check`)

`lib.check(value, schema, name?)` validates `value` against a `lib.types` schema, fills in defaults, tags empty lists/maps properly, and raises errors naming the exact dotted path (`name` defaults to `"value"`). Every type also carries a `merge` strategy used by `lib.modules`.

| Type / Combinator | Validation Behavior | Module Merge Behavior |
| :--- | :--- | :--- |
| `lib.types.any` | Accepts any value | Lists concatenate, maps merge recursively, scalars must be equal |
| `lib.types.string` | `type(v) == "string"` | Equal definitions only |
| `lib.types.integer` | `math.type(v) == "integer"` | Equal definitions only |
| `lib.types.number` | `type(v) == "number"` | Equal definitions only |
| `lib.types.boolean` | `type(v) == "boolean"` | Equal definitions only |
| `lib.types.func` | `type(v) == "function"` | Equal definitions only |
| `lib.types.custom(name, test)` | Accepts when `test(v)` is truthy | Equal definitions only |
| `lib.types.enum(choices)` | Accepts when `lib.contains(choices, v)` | Equal definitions only |
| `lib.types.list(item)` | Validates list elements against `item` | Concatenates lists in `order` (stable) |
| `lib.types.map(item)` | String-keyed map; `item` may be a `Type` or `fun(key) -> Type` | Merges key-by-key |
| `lib.types.optional(item)` | Allows `nil`, otherwise checks `item` | Delegates to `item.merge` |
| `lib.types.default(item, fallback)` | Uses `fallback` when `nil`, then checks `item` | Delegates to `item.merge` |
| `lib.types.one_of(...)` | Succeeds on the first matching alternative | Equal definitions only |
| `lib.types.record(fields, opts?)` | Validates declared fields, rejects unknown keys unless `opts = { open = true }` | Merges field-by-field |

### Schema Example

```lua
local t = lib.types

local server_schema = t.record({
    host = t.default(t.string, "127.0.0.1"),
    port = t.custom("port 1..65535", function(v)
        return math.type(v) == "integer" and v >= 1 and v <= 65535
    end),
    mode = t.enum({ "dev", "staging", "prod" }),
    routes = t.default(t.map(t.string), lib.empty_map()),
})

local cfg = lib.check({ port = 8080, mode = "dev" }, server_schema, "server")
-- cfg.host == "127.0.0.1", cfg.routes is an empty_map()
```

## NixOS-Style Fixpoint Module System (`lib.modules`)

`lib.modules` implements a deterministic fixpoint module evaluator modeled directly on NixOS `nixpkgs` `lib.modules`.

### Declaring Options
- `lib.option(spec?)` — Declares an option with optional fields:
  - `type`: `luna.Type` (default `lib.types.any`)
  - `default`: fallback value (assigned priority `1500`)
  - `default_from`: `fun(config) -> any` computing a dynamic default from the settled configuration
  - `description`: human-readable documentation string
  - `example`: example value
- `lib.is_option(value)` — True if `value` was created by `lib.option`.
- `lib.enable_option(description)` — Shorthand for a boolean option defaulting to `false` with `"Whether to enable " .. description .. "."`.

### Priority & Ordering Wrappers (`mk_*`)
Plain definitions have priority **`100`** and list order **`1000`**. Lower priority wins; lower order comes first in merged lists. Every wrapper records its caller site (`file:line`) for conflict error messages.

| Helper | Semantics |
| :--- | :--- |
| `lib.mk_override(priority, value)` | Explicit override priority (lower wins) |
| `lib.mk_force(value)` | Priority `50` — overrides plain (`100`) and default definitions |
| `lib.mk_default(value)` | Priority `1000` — loses to plain (`100`), beats option `default` (`1500`) |
| `lib.mk_if(condition, value)` | Includes `value` only when `condition` is `true` (errors if not boolean) |
| `lib.mk_merge(values)` | Splices a list of definitions at the same position (e.g., multiple `mk_if` blocks) |
| `lib.mk_order(order, value)` | Sets list merge order (lower comes first) |
| `lib.mk_before(value)` | Order `500` — placed before plain (`1000`) list definitions |
| `lib.mk_after(value)` | Order `1500` — placed after plain (`1000`) list definitions |

### Evaluating Modules (`lib.modules.evaluate` & `lib.modules.options`)

A module can be:
1. A table with any combination of `imports` (list of module values from `import()`), `options` (nested option tree), `config` (table or `fun(config, args) -> table?`), and optional `_name` (label for errors).
2. A shorthand config table containing neither `options` nor `config` (all keys except `imports` and `_name` are treated as `config`).
3. A function `fun(args) -> module` receiving `spec.args` merged with `{ lib = lib }`. (Accessing `args.config` inside a module function raises a helpful error instructing you to use `config = function(config) ... end`.)

```lua
local result = lib.modules.evaluate({
    modules = {
        import("modules/base.lua"),
        import("modules/shell.lua"),
        {
            _name = "host",
            shell = { enable = true, aliases = { ll = "ls -la" } },
        },
    },
    args = { user = inputs.user },
    rounds = 16, -- default: 16 fixpoint rounds
})
```

**How Fixpoint Convergence Works:**
1. All static definitions are settled first (non-strictly) into an initial `config`.
2. In each round (up to `spec.rounds`, default `16`), `config` is deeply frozen and passed to every dynamic `config(config, args)` function and `default_from(config)` callback.
3. Convergence compares consecutive rounds structurally, including comparing closures by bytecode prototype (`native.same_code`) and captured upvalues (`native.captures`).
4. Once two rounds agree, a final **strict** round runs so every missing required option, unknown option, type mismatch, or priority conflict is reported with exact module names and call sites. If the final strict round still mutates a path, `evaluate` errors with the exact changing path.

To inspect or document all declared options without evaluating config values, call `lib.modules.options({ modules = ..., args = ... })`, which returns a map of dotted option names to `{ type, default, computed, description, example, declared }`.

## `lua-language-server` Definitions (`src/functional/luals.fol`)

In addition to the built-in `functional::functional_definitions_lua()` stubs (printed by `libluna definitions`), `src/functional/luals.fol` provides a programmatic builder for generating `---@meta` type definitions for your host application's APIs:

- **API-Driven:** Attach `FnSpec` metadata directly to `functional::Api` via `api_doc`, `api_record_with`, `api_returning_with`, `api_value_with`, then render with `functional::api_definitions(api, root_name)`.
- **Direct Builder:** Construct a `LuaLs` tree with `luals_new(root_name)`, `luals_doc`, `luals_function`, `luals_value`, `luals_data_value`, and `luals_render`.
- **Function Specs:** Build signatures with `fn_spec()`, `fn_spec_doc`, `fn_spec_param`, `fn_spec_optional_param`, `fn_spec_param_doc`, `fn_spec_vararg`, `fn_spec_returns`, and `fn_spec_returns_doc`.
- **Type Inference:** `functional::infer_lua_type(ds, nid)` infers `LuaLS` types from any `DataStore` value: `boolean`, `integer`, `number`, `string`, `nil`, homogeneous `T[]` / `any[]`, record shapes `{ a: integer, b: string }` (for maps with up to 8 identifier keys), or `table<string, T>` / `table<string, any>`.
