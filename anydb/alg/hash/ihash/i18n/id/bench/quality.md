## Kualitas Hash

Mengacu pada 20 suite kualitas penuh dari [smhasher3](https://crates.io/crates/smhasher3) yang diimplementasikan dalam Rust murni, 4 lebar bit output semuanya lolos dengan nol kegagalan (mencakup `Sanity`, `Avalanche`, `BIC`, `Sparse` termasuk 22,370,049 kunci sparse 512-bit, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*`, dan `BadSeeds`):

| Algoritma | Lebar bit | Suite yang lulus | Subitem yang lulus | Jumlah kegagalan |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |        32 |          20 / 20 |          188 / 188 |                0 |
| ihash64   |        64 |          20 / 20 |          189 / 189 |                0 |
| ihash128  |       128 |          20 / 20 |          189 / 189 |                0 |
| ihash256  |       256 |          20 / 20 |          187 / 187 |                0 |
