## Hash sifati

Toza Rustda amalga oshirilgan [smhasher3](https://crates.io/crates/smhasher3) 20 ta sifat to'plamining to'liq to'plami asosida, 4 ta chiqish bit kengligi barchasi nol xatolik bilan o'tkazildi (`Sanity`, `Avalanche`, `BIC`, `Sparse` — 512 bitli 22,370,049 ta siyrak kalitni qamrab olgan, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` va `BadSeeds`):

| Algoritm | Bit kengligi | O'tilgan to'plam | O'tilgan bo'limlar | Muvaffaqiyatsizlik soni |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |           32 |          20 / 20 |          188 / 188 |                       0 |
| ihash64  |           64 |          20 / 20 |          189 / 189 |                       0 |
| ihash128 |          128 |          20 / 20 |          189 / 189 |                       0 |
| ihash256 |          256 |          20 / 20 |          187 / 187 |                       0 |
