## Kualiti Hash

Berdasarkan suite kualiti penuh 20 item [smhasher3](https://crates.io/crates/smhasher3) yang dilaksanakan sepenuhnya dalam Rust tulen, kesemua 4 lebar bit output lulus dengan sifar kegagalan (merangkumi `Sanity`, `Avalanche`, `BIC`, `Sparse` termasuk 22,370,049 kunci jarang berlebar 512 bit, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` dan `BadSeeds`):

| Algoritma | Lebar bit | Suite lulus | Subitem lulus | Bilangan kegagalan |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |        32 |     20 / 20 |     188 / 188 |                  0 |
| ihash64   |        64 |     20 / 20 |     189 / 189 |                  0 |
| ihash128  |       128 |     20 / 20 |     189 / 189 |                  0 |
| ihash256  |       256 |     20 / 20 |     187 / 187 |                  0 |
