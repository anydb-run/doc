## Gæði heitustafils

Samkvæmt öllum 20 gæðaprófum í [smhasher3](https://crates.io/crates/smhasher3), sem er gert í hreinu Rust, liðu allir 4 úttaksbitastærðir með enga villu (dekkja `Sanity`, `Avalanche`, `BIC`, `Sparse` (með 512 bitum og 22,370,049 fjarlægðarlyklum), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` og `BadSeeds`):

| Útreikningsaðferð | Bítbreidd | Gegndir prófunarsamsettir | Gegndir undirliðir | Fjöldi sjálfs |
| -------- | ---: | -------: | --------: | -----: |
| ihash32           |        32 |                   20 / 20 |          188 / 188 |             0 |
| ihash64           |        64 |                   20 / 20 |          189 / 189 |             0 |
| ihash128          |       128 |                   20 / 20 |          189 / 189 |             0 |
| ihash256          |       256 |                   20 / 20 |          187 / 187 |             0 |
