## ハッシュ品質

純 Rust 実装の [smhasher3](https://crates.io/crates/smhasher3) の全 20 項目の品質スイートを基準とし、4 通りの出力ビット幅がすべて零失敗で合格（`Sanity`、`Avalanche`、`BIC`、`Sparse`（512 ビット、22,370,049 個のスパースキーを含む）、`Permutation`、`Cyclic`、`TwoBytes`、`PerlinNoise`、`Bitflip`、`Seed*`、`BadSeeds` をカバー）：

| アルゴリズム | ビット幅 | 合格スイート | 合格サブ項目 | 失敗数 |
| -------- | ---: | -------: | --------: | -----: |
| ihash32      |       32 |      20 / 20 |    188 / 188 |      0 |
| ihash64      |       64 |      20 / 20 |    189 / 189 |      0 |
| ihash128     |      128 |      20 / 20 |    189 / 189 |      0 |
| ihash256     |      256 |      20 / 20 |    187 / 187 |      0 |
