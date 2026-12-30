## パフォーマンス評価

以下は 6 台の実測ホスト（Apple M2 Max、Intel Xeon Platinum 8269CY、AMD EPYC、Qualcomm Technologies, Inc SDM845、ARM Neoverse-N1、Intel Core i7-10510U）のクロスプラットフォーム幾何平均パフォーマンスをまとめたものである。16 アルゴリズムの完全なランキングと失敗リストは [smhasher3](https://crates.io/crates/smhasher3) を参照。

各プラットフォームの区分詳細とグラフは文末の[パフォーマンス評価詳細](#パフォーマンス評価詳細)を参照してください。

![クロスプラットフォーム幾何平均スループット比較](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

比較対象ライブラリには[gxhash](https://docs.rs/gxhash)（v4、`gxhash4`）、[lanehash](https://crates.io/crates/lanehash)（AES版 `lh_aes` と純演算版 `lanehash64`）、[foldhash](https://docs.rs/foldhash)（`foldhash_fast` と `foldhash_quality`）、[rapidhash](https://docs.rs/rapidhash)、[xxhash-rust](https://docs.rs/xxhash-rust)（`xxh3`）、[ahash](https://docs.rs/ahash)、[rustc-hash](https://docs.rs/rustc-hash)（`fxhash`）および標準ライブラリ `std` が含まれます。

スライスシーンのマシン間幾何平均スループット（単位：GiB/s、数値が大きいほど高速）：

| アルゴリズム  | 短スライス 4..=128 B | 長スライス 256 B..=256 KiB | ランダム短スライス | 幾何平均 |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                 6.92 |                      39.40 |               4.15 |    17.66 |
| gxhash4       |                 6.26 |                      37.50 |               4.02 |    16.42 |
| foldhash_fast |                 5.31 |                      13.77 |               3.51 |     8.87 |
| lh_aes        |                 2.30 |                      27.62 |               1.85 |     8.76 |
| lanehash64    |                 2.94 |                      19.97 |               2.11 |     8.25 |
| xxh3          |                 4.04 |                      13.93 |               2.59 |     7.86 |
| ahash         |                 4.20 |                      13.00 |               3.30 |     7.71 |

`HashMap` 多キー型のマシン間幾何平均スループット（10,000 キー、32..=59 B の URL を含む、単位：Mop/s、数値が大きいほど高速）：

| ハッシャー       | u64 読み書き | 短文字列読み書き | URL 読み書き | 総合幾何平均 |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |        139.0 |             33.6 |         24.6 |         48.6 |
| ihash            |        128.6 |             33.3 |         24.9 |         47.4 |
| foldhash_fast    |        122.4 |             33.0 |         23.7 |         45.7 |
| ahash            |        110.7 |             30.8 |         23.6 |         43.2 |
| foldhash_quality |        111.3 |             31.3 |         22.4 |         42.7 |
| gxhash4          |        105.9 |             29.8 |         23.1 |         41.8 |
| rapidhash        |        106.9 |             29.6 |         21.3 |         40.7 |
| std              |         61.6 |             26.3 |         16.4 |         29.9 |

品質およびシーンの説明：

- `gxhash4` は `SMHasher3` の4件のテスト（`Zeroes`、`SeedZeroes`、`SeedBlockLen`、`SeedBlockOffset`）に合格していません。
- `fxhash` と `foldhash_fast` は短キーの読み書き高速化のためアバランチの最終混和処理を省略または簡素化しており、`SMHasher3` のテストに合格していません。完全な失敗明細は[smhasher3](https://crates.io/crates/smhasher3)を参照してください。
- `ihash` の 32 / 64 / 128 / 256 ビットすべてが失敗ゼロで全20件のテストに合格しています。詳細は[ハッシュ品質](#ハッシュ品質)を参照してください。
