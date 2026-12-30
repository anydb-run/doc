## 雜湊品質

以純 Rust 實現的 [smhasher3](https://crates.io/crates/smhasher3) 全套 20 項品質套件為準，4 個輸出位寬全部零失敗通過（涵蓋 `Sanity`、`Avalanche`、`BIC`、`Sparse` 含 512 位 22,370,049 個稀疏鍵、`Permutation`、`Cyclic`、`TwoBytes`、`PerlinNoise`、`Bitflip`、`Seed*` 與 `BadSeeds`）：

| 演算法   | 位寬 | 通過套件 |  通過子項 | 失敗數 |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |   32 |  20 / 20 | 188 / 188 |      0 |
| ihash64  |   64 |  20 / 20 | 189 / 189 |      0 |
| ihash128 |  128 |  20 / 20 | 189 / 189 |      0 |
| ihash256 |  256 |  20 / 20 | 187 / 187 |      0 |
