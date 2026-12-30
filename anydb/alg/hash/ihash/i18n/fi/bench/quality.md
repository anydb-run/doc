## Hajautuslaatu

Viittauskohtana on puhtaalla Rustilla toteutetun [smhasher3](https://crates.io/crates/smhasher3) koko 20 osion laatutestikokonaisuus: kaikki 4 lähtöbittileveyttä läpäistyin nollalla virheellä (kattaa `Sanity`, `Avalanche`, `BIC`, `Sparse` (mukaan lukien 512 bittiä ja 22 370 049 harvaa avainta), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` ja `BadSeeds`):

| Algoritmi | Bittileveys | Onnistuneet testipaketit | Onnistuneet alakohteet | Virheiden lukumäärä |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |          32 |                  20 / 20 |              188 / 188 |                   0 |
| ihash64   |          64 |                  20 / 20 |              189 / 189 |                   0 |
| ihash128  |         128 |                  20 / 20 |              189 / 189 |                   0 |
| ihash256  |         256 |                  20 / 20 |              187 / 187 |                   0 |
