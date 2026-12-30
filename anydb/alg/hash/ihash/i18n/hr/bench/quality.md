## Kvaliteta heširanja

Prema punom setu od 20 suita kvalitete [smhasher3](https://crates.io/crates/smhasher3) implementiranom u čistom Rustu, sve četiri širine izlaznih bitova prošle su s nultim brojem neuspjeha (pokriveni su `Sanity`, `Avalanche`, `BIC`, `Sparse` uključujući 512-bitnih 22.370.049 rijedakih ključeva, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` i `BadSeeds`):

| Algoritam | Širina bitova | Prošli setovi | Prošli podstavci | Broj neuspjeha |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |            32 |       20 / 20 |        188 / 188 |              0 |
| ihash64   |            64 |       20 / 20 |        189 / 189 |              0 |
| ihash128  |           128 |       20 / 20 |        189 / 189 |              0 |
| ihash256  |           256 |       20 / 20 |        187 / 187 |              0 |
