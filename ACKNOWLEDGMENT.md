# Acknowledgments

`libluna` is a pure-FOL port of `onix-os/luna`, carrying forward the stackless
Lua 5.4 interpreter architecture, sandboxing model, and extended standard
library built by the upstream projects credited below.

## onix-os/luna

- Repository: https://github.com/onix-os/luna
- License: MIT
- Author: Trim Bresilla / OnixOS

`libluna` is a direct FOL port of `onix-os/luna`, including its stackless VM,
pure functional configuration mode (`eval`/`build`), codecs, content-addressed
caching, and `lib.modules` fixpoint evaluator.

## `piccolo` & `gc-arena` — the Stackless VM & Collector Architecture

- Repositories: https://github.com/kyren/piccolo and https://github.com/kyren/gc-arena
- License: MIT or CC0
- Author: kyren & contributors

`onix-os/luna` is forked from `piccolo` (by way of `ottavino`). The stackless
register VM, bytecode compiler, fuel-metered execution, bounded sandboxing
guarantees, and arena garbage-collection design originate with kyren's work on
`piccolo` and `gc-arena` (see
https://kyju.org/blog/piccolo-a-stackless-lua-interpreter/).

## `ottavino` — Standard Library & Upstream Maintenance

- Repository: https://github.com/lumen-oss/ottavino
- License: MIT or CC0
- Maintainers: lumen-oss & contributors

`ottavino` carried `piccolo` forward, expanded PUC-Rio Lua 5.4 standard-library
compatibility, and served as the direct fork base for `onix-os/luna`.

## Lua 5.4 & Functional Configuration Design

- **Lua 5.4** (https://www.lua.org, MIT — Copyright (c) 1994–2024 Lua.org,
  PUC-Rio; Roberto Ierusalimschy, Luiz Henrique de Figueiredo, Waldemar Celes)
  for the language specification, bytecode semantics, and upstream conformance
  tests (`strings.lua` et al.). `test/lua` holds copies of these tests and of the
  test scripts of `onix-os/luna`; `test/lua/LICENSE` is the license of the latter.
- **Starlark** for the strict pure-evaluation and deep-frozen output model used
  by functional mode.
- **NixOS `nixpkgs` `lib.modules`** (MIT, NixOS contributors) for the fixpoint
  configuration module system (`mk_if`, `mk_default`, `mk_force`, `mk_merge`).
