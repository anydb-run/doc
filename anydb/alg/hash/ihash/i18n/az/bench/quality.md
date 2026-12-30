## Hash keyfiyyəti

Təmiz Rust-da reallaşdırılmış [smhasher3](https://crates.io/crates/smhasher3)-ın 20 testdən ibarət tam keyfiyyət dəstinə əsasən, 4 çıxış bit eninin hamısı sıfır uğursuzluq qeyd olmaqla keçir (əhatə: `Sanity`, `Avalanche`, `BIC`, `Sparse` — 512 bitlik 22,370,049 seyrək açar daxil, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` və `BadSeeds`):

| Alqoritm | Bit genişliyi | Keçmiş test dəstləri | Keçmiş alt məqamlar | Uğursuzluq sayı |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |            32 |              20 / 20 |           188 / 188 |               0 |
| ihash64  |            64 |              20 / 20 |           189 / 189 |               0 |
| ihash128 |           128 |              20 / 20 |           189 / 189 |               0 |
| ihash256 |           256 |              20 / 20 |           187 / 187 |               0 |
