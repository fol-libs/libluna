# Quickstart

This guide gets you running Lua 5.4 scripts, evaluating pure functional configurations, materializing generated config files, and setting up editor autocomplete in a few minutes.

## 1. Running Lua 5.4 Scripts and the REPL

Use `libluna run` to execute full Lua 5.4 code with the complete standard library (`base`, `coroutine`, `string`, `table`, `math`, `utf8`, `os`, `io`, `package`, `debug`).

### One-Liner Snippets (`-e`)

```sh
libluna run -e 'print("Lua:", _VERSION, "Luna:", _LUNA)'
# Lua:	Lua 5.4	Luna:	0.8.0

libluna run -e 'local x = 10' -e 'print(x == nil)'
# true
```

Multiple `-e` chunks execute in order inside the same VM state.

### Script Files with Arguments

```lua
-- greet.lua
local who = arg[1] or "world"
print(string.format("hello, %s (from %s)", who, arg[0]))
```

```sh
libluna run greet.lua alice
# hello, alice (from greet.lua)
```

`arg[0]` holds the script path, and `arg[1..N]` hold the trailing arguments (which are also passed as chunk varargs `...`).

### Interactive REPL

Invoke `libluna run` with no file or `-e` snippet, or pass `-i` / `--repl` / `-r` to drop into the REPL after running a script or snippet:

```sh
libluna run
> 20 + 22
42
> local function square(n)
>>   return n * n
>> end
> square(9)
81
```

The REPL first tries compiling your input as `return <input>` (printing any returned values through `print`), and falls back to compiling it as a statement; incomplete chunks automatically prompt with `>> `.

## 2. Evaluating Pure Functional Configurations (`eval`)

Create a configuration file `service.lua`:

```lua
-- service.lua
return function(inputs)
    local env = inputs.env or "dev"
    local is_prod = env == "prod"

    return {
        service = "api",
        environment = env,
        port = is_prod and 443 or 8080,
        tls = is_prod,
        tags = lib.concat({ "core" }, is_prod and { "production" } or lib.empty_list()),
    }
end
```

Evaluate it to canonical JSON, TOML, YAML, or INI:

```sh
# Pretty-printed JSON with inputs
libluna eval service.lua --pretty --input-string env=prod
```

```json
{
  "environment": "prod",
  "port": 443,
  "service": "api",
  "tags": [
    "core",
    "production"
  ],
  "tls": true
}
```

```sh
# Render the same configuration as TOML, with content-addressed caching
libluna eval service.lua --format toml --input-string env=dev --cache .luna-cache

# Inspect cryptographic input/output hashes and cache status
libluna eval service.lua --input-string env=dev --cache .luna-cache --hash

# List every file read during evaluation and its SHA-256 digest
libluna eval service.lua --files
```

Notice that if a root file returns a function, `libluna eval` automatically calls it with the frozen `inputs` table. You can also access the global `inputs` table directly from top-level code.

## 3. Composing Modular Configurations & Materializing Files (`build`)

Suppose you want to generate dotfiles or service configs from composable modules and write them safely into a target directory.

```lua
-- home.lua
local base_module = {
    options = {
        user = lib.option({ type = lib.types.string }),
        editor = lib.option({ type = lib.types.string, default = "nvim" }),
        files = lib.option({
            type = lib.types.map(lib.types.one_of(
                lib.types.string,
                lib.types.record({
                    text = lib.types.string,
                    executable = lib.types.default(lib.types.boolean, false),
                })
            )),
            default = lib.empty_map(),
        }),
    },
    config = function(cfg)
        return {
            files = {
                [".config/app/settings.toml"] = lib.to_toml({
                    user = cfg.user,
                    editor = cfg.editor,
                }),
                ["bin/edit"] = {
                    text = lib.dedent([[
                        #!/usr/bin/env sh
                        exec ]] .. lib.escape_shell(cfg.editor) .. [[ "$@"
                    ]]),
                    executable = true,
                },
            },
        }
    end,
}

return function(inputs)
    local user_module = {
        user = inputs.user or "alice",
        editor = lib.mk_default("hx"),
    }
    return lib.modules.evaluate({
        modules = { base_module, user_module },
    })
end
```

Materialize the `files` attribute into `./out`:

```sh
libluna build home.lua --input-string user=trim --out ./out --attr files
# + .config/app/settings.toml
# + bin/edit
```

`libluna build` creates `./out/.luna-files.json` recording the SHA-256 hash of every file it wrote:
- Re-running with unchanged outputs prints nothing and leaves files untouched.
- Removing an entry from `files` deletes the stale file (and prunes empty parent directories) if it was not edited externally.
- If you hand-edit a managed file or point at an existing unmanaged file, `build` refuses to overwrite it unless you pass `--force`.

## 4. Generating `lua-language-server` Definitions

Generate type stubs for `lib`, `inputs`, `import`, `read_file`, and `read_dir` so your editor provides full completions and diagnostics:

```sh
libluna definitions > .luna.d.lua
```

If your application exposes a recorded API via `--api`, include its generated definitions in the same command:

```sh
libluna definitions \
  --api app \
  --record env.set \
  --returning 'sys.pwd="/srv"' \
  --value 'version="1.0"' > .luna.d.lua
```

Then reference the directory containing `.luna.d.lua` in your `.luarc.json`'s `workspace.library`.
