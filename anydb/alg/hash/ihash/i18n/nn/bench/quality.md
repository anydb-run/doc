## Hasj-kvalitet

Med den pure Rust-implementasjonen av [smhasher3](https://crates.io/crates/smhasher3) som standard: alle fire utdatabitbreidder med null feil i alle 20 kvalitetsuittar (dekkjer `Sanity`, `Avalanche`, `BIC`, `Sparse` inkludert 512-bitars med 22 370 049 sparselte nøklar, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` og `BadSeeds`):

| Algoritme | Bitbreidde | Bestått testsett | Beståtte deltest | Feilantall |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |         32 |          20 / 20 |        188 / 188 |          0 |
| ihash64   |         64 |          20 / 20 |        189 / 189 |          0 |
| ihash128  |        128 |          20 / 20 |        189 / 189 |          0 |
| ihash256  |        256 |          20 / 20 |        187 / 187 |          0 |
