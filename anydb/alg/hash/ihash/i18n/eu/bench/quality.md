## Hashen kalitatea

Rust hutsan inplementatutako [smhasher3](https://crates.io/crates/smhasher3)ren 20 kalitate-suite osoko arau hartuta, 4 irteera-bit-zabalera guztiek zero porrota pasatu dute (`Sanity`, `Avalanche`, `BIC`, `Sparse` (512 bitz 22.370.049 gak leunekoen barne), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` eta `BadSeeds` barne):

| Algoritmoa | Bit-zabalera | Gailendu diren suiteak | Gailendu diren azpi-elementuak | Porroten kopurua |
| -------- | ---: | -------: | --------: | -----: |
| ihash32    |           32 |                20 / 20 |                      188 / 188 |                0 |
| ihash64    |           64 |                20 / 20 |                      189 / 189 |                0 |
| ihash128   |          128 |                20 / 20 |                      189 / 189 |                0 |
| ihash256   |          256 |                20 / 20 |                      187 / 187 |                0 |
