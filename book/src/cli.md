# CLI Reference

The `libluna` command-line interface is implemented in `src/app/lib.fol` (`app::run_cli`, version `0.9.0`).

## Synopsis

```sh
libluna eval FILE [options]
libluna build FILE --out DIR [--attr PATH] [--force] [options]
libluna definitions [--api NAME [--record PATH]... [--returning PATH=JSON]... [--value PATH=JSON]...]
libluna run [FILE] [-e CODE] [-i|--repl|-r] [--] [script-args...]
libluna --help | -h
libluna --version | -V
```

## Exit Codes

| Exit Code | Meaning |
| :--- | :--- |
| `0` | Success (or `os.exit(0)` in `run`) |
| `1` | Evaluation error, Lua runtime/compile error, schema mismatch, manifest conflict, or I/O error (or `os.exit(code)` in `run`) |
| `2` | CLI usage error (unknown command/option, missing flag argument, malformed JSON flag, missing `FILE` or `--out`) |

---

## `libluna eval`

Evaluates `FILE` in a sealed pure functional state and prints the result to stdout (canonical compact JSON by default).

### Output & Format Options

| Flag | Description |
| :--- | :--- |
| `--json` | Print canonical JSON (default). |
| `--pretty` | Pretty-print indented JSON (applies when format is JSON). |
| `--format <json\|toml\|yaml\|ini>` | Select output serialization format (`json`, `toml`, `yaml`, or `ini`). |
| `--raw` | Print a string result verbatim as raw bytes (no quotes, no trailing newline). Fails if the result is not a string. |
| `--declarations` | Print `{"declarations": [...], "value": ...}` instead of only the value. |
| `--hash` | Print `{"cached": <bool>, "input": "<sha256>", "output": "<sha256>"}` instead of the value. |
| `--files` | Print a map of every file/directory read during evaluation to its SHA-256 digest instead of the value. |

> Note: `--hash`, `--files`, and `--declarations` are evaluated in that priority order when inspecting metadata; the selected JSON/TOML/YAML/INI formatter renders the resulting object.

### Input Options

| Flag | Description |
| :--- | :--- |
| `--input NAME=JSON` | Add field `NAME` to `inputs`, parsed as RFC 8259 JSON. Repeatable. |
| `--input-string NAME=TEXT` | Add field `NAME` to `inputs` as a raw UTF-8 string. Repeatable. |
| `--inputs FILE` | Read a UTF-8 JSON object file and add every top-level key/value to `inputs`. Repeatable. |

Duplicate input keys across flags are rejected by canonical map construction.

### Recorded Host API Options

| Flag | Description |
| :--- | :--- |
| `--api NAME` | Expose the recorded host API table as global `NAME`. |
| `--record PATH` | Add a recording function at dotted `PATH` (e.g. `env.set`). Calls are captured in `declarations`. Repeatable. |
| `--returning PATH=JSON` | Add a pure function at dotted `PATH` returning the parsed JSON value. Repeatable. |
| `--value PATH=JSON` | Add a frozen plain data value at dotted `PATH`. Repeatable. |

### Sandbox, Schema & Cache Options

| Flag | Description |
| :--- | :--- |
| `--schema FILE` | Evaluate `FILE` as a `lib.types` schema and validate/normalize the result via `lib.check(value, schema, "config")`. |
| `--cache DIR` | Content-addressed cache directory (`<key>.luna`). Reuses cached results whenever all sources, imports, read files/dirs, inputs, API, and schema are unchanged. |
| `--root DIR` | Root directory confining `import`, `read_file`, and `read_dir` (default: `FILE`'s parent directory). |
| `--fuel N` | Maximum VM instructions allowed (non-negative integer; default `4294967296`). |
| `--memory BYTES` | Maximum net VM heap bytes allowed (non-negative integer; default `1073741824`). |

### Examples

```sh
# Pretty JSON with mixed typed and string inputs
libluna eval deploy.lua --pretty --input replicas=3 --input-string region=eu-west-1

# Validate against a schema and render TOML with caching
libluna eval app.lua --schema schema.lua --format toml --cache .cache

# Record host declarations and inspect both value and calls
libluna eval init.lua --api oslo --record env.set --returning 'sys.pwd="/srv"' --declarations --pretty

# Render a generated shell script verbatim
libluna eval script.lua --raw > run.sh
```

---

## `libluna build`

Evaluates `FILE` (accepting all `eval` input, API, schema, cache, root, fuel, and memory options) and writes the resulting file map into `--out DIR` with `.luna-files.json` manifest tracking.

### Build-Specific Options

| Flag | Required | Description |
| :--- | :--- | :--- |
| `--out DIR` | Yes | Target directory to materialize files into (created if missing). |
| `--attr PATH` | No | Dotted path inside the evaluated result containing the file map (e.g. `--attr home.files`). |
| `--force` | No | Overwrite existing files not written by `libluna` or modified externally since the last build. |

### Output Format

`build` prints one status line per affected file:
- `+ <path>` — file created or updated
- `- <path>` — stale previously managed file removed (empty parent dirs pruned)
- `kept, changed since written: <path>` — stale file left untouched because it was modified externally

Unchanged files produce no output.

### Example

```sh
libluna build home.lua \
  --input-string home="$HOME" \
  --out "$HOME" \
  --attr home.files \
  --cache ~/.cache/libluna
```

---

## `libluna definitions`

Prints `---@meta` type definitions for `lua-language-server` (`lib`, `inputs`, `import`, `read_file`, `read_dir`) to stdout.

### Options

| Flag | Description |
| :--- | :--- |
| `--api NAME` | Also append generated `---@meta NAME` definitions for the host API described by the flags below. |
| `--record PATH` | Declare a recorded function `NAME.PATH(...)` taking `... any`. |
| `--returning PATH=JSON` | Declare a function `NAME.PATH()` whose `@return` type is inferred from `JSON`. |
| `--value PATH=JSON` | Declare a field `NAME.PATH` whose type is inferred from `JSON`. |
| `-h`, `--help` | Print CLI usage text and exit `0`. |

### Example

```sh
libluna definitions \
  --api app \
  --record env.set \
  --returning 'sys.pwd="/srv"' \
  --value 'ports=[80, 443]' > .luna.d.lua
```

---

## `libluna run`

Runs full Lua 5.4 code using `stdlib::new_full_vm()` (`base`, `coroutine`, `string`, `table`, `math`, `utf8`, `os`, `io`, `package`, `debug`).

### Options

| Flag | Description |
| :--- | :--- |
| `-e CODE` | Execute Lua snippet `CODE` (chunk name `=(command line)`). May be repeated; snippets run in order before any script file. |
| `FILE` | Load and execute `FILE` (text or binary `\x1bLuna` chunk, chunk name `@FILE`). Trailing arguments populate global `arg[1..N]` and chunk varargs `...`, with `arg[0] = FILE`. |
| `-i`, `--repl`, `-r` | Enter the interactive REPL after running `-e` snippets and/or `FILE`. |
| `--` | Stop parsing `run` flags; the first following argument is `FILE` and the rest are script arguments. |

When invoked with neither `-e` nor `FILE`, `libluna run` starts the interactive REPL automatically.

### Examples

```sh
# Execute a script with arguments
libluna run tool.lua --flag value

# Run setup snippet then enter interactive REPL
libluna run -e 'json = require("json")' -i

# Start interactive REPL directly
libluna run
```
