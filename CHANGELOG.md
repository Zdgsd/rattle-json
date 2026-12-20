# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- `proved = false` → `proved = true` (rung 2 of the ladder). The proof pass discharges the three
  obligations the compiler leaves: `index-bytes-requires` (the digit slice fits the input),
  `loop-k-preserved` (the `\u` accumulator bound `cp < 2 ^ (4 * k)` survives one iteration), and
  `push_utf8-requires` (at loop exit `k = 4`, so `cp < 2 ^ 16 < 2 ^ 22`). `bazel build //:json`
  exits 0. The accumulator bound is carried in the loop invariant against its own counter `k`,
  not against a fixed `2 ^ 22`, and the invariant also pins the upper bound `k ≤ 4` so the exit
  value is forced.
- The "Compile gate" known limitation is resolved: `bazel build //:json` now builds (and proves)
  in ~4 minutes on this machine, not 4–6 h.

## [0.1.0] - 2026-12-19

### Added

- `parse(&str) -> Result<Value, String>` — recursive-descent JSON parser over bytes:
  literals, numbers (fraction + exponent), strings with all escapes including `\uXXXX`
  (UTF-8 encoded by hand), arrays, objects in document order, whitespace handling,
  trailing-characters rejection.
- `Value` enum (`Null`, `Bool`, `Num(f64)`, `Str`, `Arr`, `Obj`) with `is_null`,
  `index`, `get` helpers.
- `to_json(&Value) -> String` — the inverse, escaping strings, `format!` for numbers.
- 13 tests: every literal kind, numbers, escapes, arrays, objects, whitespace,
  four rejection cases, and a round trip.
- `rattle.toml` + `MODULE.bazel` + `BUILD.bazel` (`proved = False`, rung 1 of the ladder).

### Known limitations (v0.1.0)

- **Compile gate**: no bazel machine has built it yet — first `bazel build //json` is the gate
  (bootstrap needs ~100 GB and 4–6 h). Syntax risks live in `while let`, range patterns and
  `format!` width specifiers; each is a one-line fix when the compiler answers.
- Rung 2 contracts pending: `parse` has no `ensures` yet, so the build proves safety only.
- `Num` is always `f64` — no integer/decimal distinction (serde_json's `preserve_order`
  shape, but numbers are floats).
- Invalid UTF-8 inside a number or string is an error, not a lossy conversion.

[Unreleased]: https://github.com/Zdgsd/rattle-json/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Zdgsd/rattle-json/releases/tag/v0.1.0