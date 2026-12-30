## Kalidad ng Hash

Batay sa buong 20-item na suite ng kalidad ng [smhasher3](https://crates.io/crates/smhasher3) na inimplementahan sa purong Rust, ang lahat ng 4 lapad ng output bit ay pumasa nang zero failure (kasama ang `Sanity`, `Avalanche`, `BIC`, `Sparse` (kabilang ang 512-bit, 22,370,049 na sparse key), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` at `BadSeeds`):

| Algorithm | Lapad ng bit | Suite na pumasa | Sub-item na pumasa | Bilang ng pagkabigo |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |           32 |         20 / 20 |          188 / 188 |                   0 |
| ihash64   |           64 |         20 / 20 |          189 / 189 |                   0 |
| ihash128  |          128 |         20 / 20 |          189 / 189 |                   0 |
| ihash256  |          256 |         20 / 20 |          187 / 187 |                   0 |
