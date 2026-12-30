## Jakość hashu

Według pełnego zestawu 20 testów jakości [smhasher3](https://crates.io/crates/smhasher3) w czystym Rust wszystkie 4 szerokości wyjścia przechodzą bez żadnej porażki (obejmujące `Sanity`, `Avalanche`, `BIC`, `Sparse` – w tym 22 370 049 rzadkich kluczy 512-bitowych, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` oraz `BadSeeds`):

| Algorytm | Szerokość bitowa | Zaliczone zestawy | Zaliczone podtesty | Liczba niepowodzeń |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |               32 |           20 / 20 |          188 / 188 |                  0 |
| ihash64  |               64 |           20 / 20 |          189 / 189 |                  0 |
| ihash128 |              128 |           20 / 20 |          189 / 189 |                  0 |
| ihash256 |              256 |           20 / 20 |          187 / 187 |                  0 |
