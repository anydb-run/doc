## Hešošanas kvalitāte

Izmantojot visus 20 kvalitātes testu komplektus no pilnībā Rust valodā implementētā [smhasher3](https://crates.io/crates/smhasher3), visi 4 izvades bitu platumi ir izturēti bez nevienas kļūmes (ietverot `Sanity`, `Avalanche`, `BIC`, `Sparse` ar 22 370 049 512 bitu retajām atslēgām, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` un `BadSeeds`):

| Algoritms | Bitu platums | Ieguvu komplekti | Ieguvu apakšpozīcijas | Neizdevās skaits |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |           32 |          20 / 20 |             188 / 188 |                0 |
| ihash64   |           64 |          20 / 20 |             189 / 189 |                0 |
| ihash128  |          128 |          20 / 20 |             189 / 189 |                0 |
| ihash256  |          256 |          20 / 20 |             187 / 187 |                0 |
