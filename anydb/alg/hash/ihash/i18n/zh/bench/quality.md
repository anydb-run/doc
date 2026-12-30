## 哈希质量

以纯 Rust 实现的 [smhasher3](https://crates.io/crates/smhasher3) 全套 20 项质量套件为准，4 个输出位宽全部零失败通过（覆盖 `Sanity`、`Avalanche`、`BIC`、`Sparse` 含 512 位 22,370,049 个稀疏键、`Permutation`、`Cyclic`、`TwoBytes`、`PerlinNoise`、`Bitflip`、`Seed*` 与 `BadSeeds`）：

| 算法     | 位宽 | 通过套件 |  通过子项 | 失败数 |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |   32 |  20 / 20 | 188 / 188 |      0 |
| ihash64  |   64 |  20 / 20 | 189 / 189 |      0 |
| ihash128 |  128 |  20 / 20 | 189 / 189 |      0 |
| ihash256 |  256 |  20 / 20 | 187 / 187 |      0 |
