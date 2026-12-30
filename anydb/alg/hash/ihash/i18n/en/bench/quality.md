## Hash Quality

Per the full 20-item quality suite of the pure-Rust [smhasher3](https://crates.io/crates/smhasher3), all four output bit widths passed with zero failures (covering `Sanity`, `Avalanche`, `BIC`, `Sparse` with 512-bit 22,370,049 sparse keys, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*`, and `BadSeeds`):

| Algorithm | Bit Width | Passed Suites | Passed Sub-items | Failure Count |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |        32 |       20 / 20 |        188 / 188 |             0 |
| ihash64   |        64 |       20 / 20 |        189 / 189 |             0 |
| ihash128  |       128 |       20 / 20 |        189 / 189 |             0 |
| ihash256  |       256 |       20 / 20 |        187 / 187 |             0 |
