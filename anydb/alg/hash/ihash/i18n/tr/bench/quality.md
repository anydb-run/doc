## Hash Kalitesi

Tamamen Rust ile uygulanan [smhasher3](https://crates.io/crates/smhasher3) 20 maddelik tam kalite paketine göre, 4 çıktı bit genişliğinin tamamı sıfır hata ile geçti (`Sanity`, `Avalanche`, `BIC`, `Sparse` — 512 bit, 22.370.049 seyrek anahtar içeren —, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` ve `BadSeeds` kapsanır):

| Algoritma | Bit genişliği | Başarılı test kiti | Başarılı alt öğeler | Başarısız sayısı |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |            32 |            20 / 20 |           188 / 188 |                0 |
| ihash64   |            64 |            20 / 20 |           189 / 189 |                0 |
| ihash128  |           128 |            20 / 20 |           189 / 189 |                0 |
| ihash256  |           256 |            20 / 20 |           187 / 187 |                0 |
