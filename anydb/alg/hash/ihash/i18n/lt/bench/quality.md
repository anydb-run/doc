## Hash kokybė

Remiantis gryto Rust [smhasher3](https://crates.io/crates/smhasher3) pilnais 20 kokybės testų rinkiniais, visi 4 išvesties bitų plotmeniai praleisti be pralaimėjimų (apima `Sanity`, `Avalanche`, `BIC`, `Sparse` (įskaitant 512 bitų 22 370 049 retų raktų), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` ir `BadSeeds`):

| Algoritmas | Bitų plotis | Praleisti rinkiniai | Praleisti posveiksniai | Nesėkmės skaičius |
| -------- | ---: | -------: | --------: | -----: |
| ihash32    |          32 |             20 / 20 |              188 / 188 |                 0 |
| ihash64    |          64 |             20 / 20 |              189 / 189 |                 0 |
| ihash128   |         128 |             20 / 20 |              189 / 189 |                 0 |
| ihash256   |         256 |             20 / 20 |              187 / 187 |                 0 |
