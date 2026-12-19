# rattle-json

[![Stars](https://img.shields.io/github/stars/Zdgsd/rattle-json?style=social)](https://github.com/Zdgsd/rattle-json) [![Release](https://img.shields.io/github/v/release/Zdgsd/rattle-json)](https://github.com/Zdgsd/rattle-json/releases) [![Rattle](https://img.shields.io/badge/rattle-package-blue)](https://github.com/anthropics/rattle)

JSON parsing and emitting, in [Rattle](https://github.com/anthropics/rattle). The first real
package of the rattle-pm ecosystem — and the first dependency an agentic framework needs, since
every provider-API call passes through it.

```console
$ rattle-pm add https://github.com/Zdgsd/rattle-json@v0.1.0
rattle-pm: added rattle-json -> git+https://github.com/Zdgsd/rattle-json?tag=v0.1.0
```

```rattle
use json::parse::parse;
use json::value::Value;

match parse("{\"role\": \"assistant\", \"tools\": [1, true, null]}") {
    Ok(Value::Obj(fields)) => { /* fields in document order */ }
    Err(msg) => panic!(msg),
}
```

- `parse(text: &str) -> Result<Value, String>` — one JSON value, whitespace-tolerant,
  escapes resolved (`\uXXXX` included), objects kept in document order.
- `to_json(&Value) -> String` — the inverse, up to whitespace.
- `Value` — `Null`, `Bool`, `Num(f64)`, `Str`, `Arr`, `Obj`, with `is_null`, `index`, `get`.

## Status: rung 1 of the ladder

This is [PORTING.md](../rattle-pkg/PORTING.md) rung 1 — a dialect port: it compiles and runs,
proved *safe* but unproved *correct*. `proved = false` in both `rattle.toml` and `BUILD.bazel`,
honestly. Rung 2 (contracts on `parse`/`to_json`) and rung 3 (the spec-level JSON grammar) land
with the proof loop, on a machine that can run `bazel run //json:json.dev`.

## Build

```sh
bazel build //json      # proves nothing yet (proved = False)
bazel run //json:json.tests.dev
```

Consuming from another Bazel module needs the usual override, as in the rattle repo's own
`tests/outside`:

```python
bazel_dep(name = "rattle-json")
local_path_override(module_name = "rattle-json", path = "…")
```