## Hashkvalitet

Med den rent Rust-implementerade [smhasher3](https://crates.io/crates/smhasher3) som referens – dess fullständiga 20-delade kvalitetsuite – klarade alla 4 utdata-bitsbreddar med noll fel (täckning av `Sanity`, `Avalanche`, `BIC`, `Sparse` (med 512 bits och 22 370 049 sparsamma nycklar), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` och `BadSeeds`):

| Algoritm | Bitbredd | Godkända suite | Godkända delmoment | Felantal |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |       32 |        20 / 20 |          188 / 188 |        0 |
| ihash64  |       64 |        20 / 20 |          189 / 189 |        0 |
| ihash128 |      128 |        20 / 20 |          189 / 189 |        0 |
| ihash256 |      256 |        20 / 20 |          187 / 187 |        0 |
