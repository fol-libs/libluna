# Installation & Building

`libluna` is written in [FOL](https://github.com/fol-lang/fol) and requires the FOL toolchain (`>= 0.11.1`). It compiles to a single standalone executable (`.fol/install/bin/libluna`) with zero runtime Lua dependencies and can also be imported as a FOL package from another project.

## Development Shell via Nix Flake

The repository includes a `flake.nix` that pins `nixpkgs`, `flake-utils`, and `fol` (`github:fol-lang/fol`) along with `clang`, `mold`, `pkg-config`, and `git-cliff`:

```sh
nix develop
```

If you use `direnv`, the checkout is already compatible with flake-based direnv profiles. The flake also configures the binary cache `https://cache.bresilla.com/bresilla` in `nixConfig`.

## Building with `oslo make`

Project build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo). Run `oslo make` to list available recipes, or invoke them directly:

| Recipe | Alias | Description |
| :--- | :--- | :--- |
| `oslo make build` | `b` | Build binary with `PROFILE` (defaults to `release`) and print size/linkage report |
| `oslo make compile` | `c` | Run `clean` then `build` |
| `oslo make test` | `t` | Execute the full 136-check test suite (`fol code test`) |
| `oslo make check` | `vet` | Typecheck and verify proofs without building (`fol code check`) |
| `oslo make fmt` | — | Format all `.fol` files (`build.fol`, `src/`, `test/`) |
| `oslo make fmt-check` | — | Verify formatting without modifying files |
| `oslo make verify` | `v` | Local CI gate: runs `fmt-check`, `check`, and `test` |
| `oslo make run [words] [--args "..."]` | `r` | Run via `fol code run -- ...` |
| `oslo make install` | — | Build and install into `$PREFIX/bin/libluna` (default `~/.local/bin`) |
| `oslo make uninstall` | — | Remove `$PREFIX/bin/libluna` |
| `oslo make clean` | — | Clean FOL artifacts, `.fol/`, and `./libluna` |
| `oslo make version` | — | Print current version from git tag or `build.fol` |
| `oslo make changelog` | — | Regenerate `CHANGELOG.md` via `git-cliff` |
| `oslo make release --type <kind>` | — | Cut a release (`patch`, `minor`, `major`, or `M.m.p`) via `git-rel` |
| `oslo make configs [--dest DIR]` | — | Sync `config/` (if present) into `$XDG_CONFIG_HOME/libluna` |

### Common Workflows

```sh
# Build the optimized release binary (.fol/install/bin/libluna)
oslo make build

# Build with a different profile (e.g., debug)
PROFILE=debug oslo make build

# Run the complete verification gate (formatting, typecheck/proofs, tests)
oslo make verify

# Install to ~/.local/bin/libluna (or set PREFIX=/usr/local)
oslo make install
```

After installation, verify the binary:

```sh
libluna --version
# libluna 0.9.1
```

## Building Directly with `fol`

The package build graph is declared in `build.fol`:

```fol
pro[] build(): non = {
    var build = .build();
    build.require_fol({ minimum = "0.11.1" });
    build.meta({ name = "libluna", version = "0.9.1" });
    build.add_dep({ alias = "std", source = "internal", target = "standard" });
    var graph = build.graph();
    var app = graph.add_exe({
        name = "libluna",
        root = "src/main.fol",
        fol_model = "memo",
    });
    graph.install(app);
    graph.add_run(app);
    var tests = graph.add_test({
        name = "libluna-test",
        root = "test/main.fol",
        fol_model = "memo",
    });
    return;
};
```

You can invoke `fol` directly without `oslo`:

```sh
# Release build -> .fol/install/bin/libluna
fol code --profile release build

# Typecheck without emitting a binary
fol code check

# Run the test suite
fol code test

# Run the CLI directly through fol
fol code run -- eval config.lua --pretty
```

## Using `libluna` as a FOL Library Dependency

Another FOL package can import `libluna`'s source tree directly (just as `test/main.fol` does via `use libluna: loc = {"../src"};`):

```fol
use std: pkg = {"std"};
use libluna: loc = {"path/to/libluna/src"};

pro[] main(): int = {
    var[mut] v: libluna::heap::Vm = libluna::stdlib::new_core_vm();
    var res: vec[libluna::value::Value] = libluna::stdlib::run_lua_source(
        [mut, bor]v,
        "return 20 + 22",
        "=example",
    ) || on(err) {
        std::io::write_err(err.msg + "\n");
        return 1;
    };
    if (.len(res) > 0) {
        std::io::echo_str(libluna::vm::value_to_string_raw([bor]v, [bor]res[0]));
    };
    return 0;
};
```

Notice that `libluna` uses the `memo` FOL memory model (`fol_model = "memo"` in `build.fol`) and depends only on FOL's internal `standard` library (`std`).
