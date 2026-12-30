## Ansodderedd Hash

Yn seiliedig ar set lawn o 20 prawf ansodderedd [smhasher3](https://crates.io/crates/smhasher3) a weithredwyd mewn Rust pur, pasiodd y pedair eangder bit allbwn gyda dim meithiannau (yn gorchuddio `Sanity`, `Avalanche`, `BIC`, `Sparse` sy'n cynnwys 22,370,049 allwedd wan mewn 512 bit, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` a `BadSeeds`):

| Algoridm | Lled bit | Swytiau llwyddiannus | Is-ddarnau llwyddiannus | Nifer methiannau |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |       32 |              20 / 20 |               188 / 188 |                0 |
| ihash64  |       64 |              20 / 20 |               189 / 189 |                0 |
| ihash128 |      128 |              20 / 20 |               189 / 189 |                0 |
| ihash256 |      256 |              20 / 20 |               187 / 187 |                0 |
