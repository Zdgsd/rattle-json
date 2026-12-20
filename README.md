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

## Status: rung 2 of the ladder — proved

`proved = true`. `bazel build //:json` checks the parser against its contracts and passes. The
proof pass discharged the three obligations the compiler leaves:

- `index-bytes-requires` — the digit slice `start..pos` fits the input (`pos` is monotone across
  every `pos += 1` branch, and the `in_bounds` ghost bounds it by `length bytes`).
- `loop-k-preserved` — the `\u` hex loop's accumulator bound `cp < 2 ^ (4 * k)` survives one
  iteration (`cp * 16 + d < 2 ^ (4 * (k+1))`).
- `push_utf8-requires` — at loop exit `k = 4`, so `cp < 2 ^ 16 < 2 ^ 22`, which is exactly the
  bound `push_utf8`'s 4-byte UTF-8 form needs.

The accumulator is bounded against its own loop counter, not against a fixed `2 ^ 22`: a fixed
bound is not inductively preserved (`cp * 16` overruns it), and the loop-exit test alone gives
`k ≥ 4`, so the invariant also carries the upper bound `k ≤ 4` that pins the exit value. The
bound is written in base 2 on purpose — the prover reduces `2 ^ n` natively but leaves a base-16
power (`16 ^ 4`) as an opaque atom.

## Build

```sh
bazel build //:json                      # proves the contracts; exits 0
bazel run //:json.tests.dev              # the 13 tests
```

Consuming from another Bazel module needs the usual override, as in the rattle repo's own
`tests/outside`:

```python
bazel_dep(name = "rattle-json")
local_path_override(module_name = "rattle-json", path = "…")
```