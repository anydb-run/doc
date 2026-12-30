# nt_bench

When evaluating parser and serialization libraries, measuring only elapsed time cannot reflect the memory pressure caused by heap allocations.

`nt_bench` provides a benchmark for comparing [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) and [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Using [`nested-text`](https://docs.rs/nested-text) as the baseline, it measures the average elapsed time and the number of heap allocations per operation simultaneously.

Before the benchmark ends, it cross-checks the deserialization and serialization round-trip results to ensure both compared implementations are semantically consistent.

## Usage

```bash
cargo run --profile bench -p nt_bench
```

The sample is generated in memory: 200 nested dictionaries, each item contains two strings, a three-element list, and a two-key sub-dictionary (where `desc` is a three-line multiline value).

Each operation is warmed up 10 times first, then timed for 200 rounds, printing the average elapsed time and the allocation count per operation.

## Performance Comparison

Measured on `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operation                  | This implementation           | [`nested-text`](https://docs.rs/nested-text) | Allocations     |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntax validation          | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849     |
| Parse to value tree        | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849   |
| Deserialization (owned)    | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682 |
| Deserialization (borrowed) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682   |
| Serialization              | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415     |

Absolute elapsed time varies with hardware and compilation parameters; cross-comparison ratios are more informative.

## Description

- The baseline uses `nested-text`'s `loads`, `from_str`, and `to_string`, under the same optimized build configuration as this repository.
- Allocation counts are collected via a `GlobalAlloc` wrapper; both `alloc` and `realloc` count as one.
- The sample is generated in memory without disk reads or writes, eliminating file I/O interference.
- Before finishing, it verifies that the deserialization results of the two implementations are identical, the borrowed and owned versions are field-by-field identical, and the serialized output can be parsed in a round trip.
