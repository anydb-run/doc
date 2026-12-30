## Kvalita hashovania

Kritériom je kompletný balík 20 kvalitných testov [smhasher3](https://crates.io/crates/smhasher3) implementovaný v čistom Ruste – všetky 4 výstupné bitové šírky prešli s nulovým počtom neúspechov (pokrýva `Sanity`, `Avalanche`, `BIC`, `Sparse` vrátane 512-bitových 22 370 049 riedkych kľúčov, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` a `BadSeeds`):

| Algoritmus | Bitová šírka | Úspešné sady | Úspešné podpoložky | Počet chýb |
| -------- | ---: | -------: | --------: | -----: |
| ihash32    |           32 |      20 / 20 |          188 / 188 |          0 |
| ihash64    |           64 |      20 / 20 |          189 / 189 |          0 |
| ihash128   |          128 |      20 / 20 |          189 / 189 |          0 |
| ihash256   |          256 |      20 / 20 |          187 / 187 |          0 |
