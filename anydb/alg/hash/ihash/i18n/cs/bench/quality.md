## Kvalita hashování

Podle kompletní sady 20 testů kvality z nástroje [smhasher3](https://crates.io/crates/smhasher3) implementovaného čistě v Rustu prošla všechna 4 výstupní bitové šířky s nulovým počtem selhání (pokrývající `Sanity`, `Avalanche`, `BIC`, `Sparse` včetně 512bitových 22 370 049 řídkých klíčů, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` a `BadSeeds`):

| Algoritmus | Bitová šířka | Prošla sada | Prošla podpoložka | Počet selhání |
| -------- | ---: | -------: | --------: | -----: |
| ihash32    |           32 |     20 / 20 |         188 / 188 |             0 |
| ihash64    |           64 |     20 / 20 |         189 / 189 |             0 |
| ihash128   |          128 |     20 / 20 |         189 / 189 |             0 |
| ihash256   |          256 |     20 / 20 |         187 / 187 |             0 |
