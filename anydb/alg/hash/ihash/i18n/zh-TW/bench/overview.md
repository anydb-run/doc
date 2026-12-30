## 效能評測

以下彙總 6 台實測主機（Apple M2 Max、Intel Xeon Platinum 8269CY、AMD EPYC、Qualcomm Technologies, Inc SDM845、ARM Neoverse-N1、Intel Core i7-10510U）的跨平台幾何平均表現，完整 16 組演算法榜單與失敗清單見 [smhasher3](https://crates.io/crates/smhasher3)。

各平台分級細節與圖表見文末[效能評測明細](#效能評測明細)。

![跨平台幾何平均吞吐對比](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

對照函式庫包含 [gxhash](https://docs.rs/gxhash)（v4，`gxhash4`）、[lanehash](https://crates.io/crates/lanehash)（AES 版 `lh_aes` 與純算術版 `lanehash64`）、[foldhash](https://docs.rs/foldhash)（`foldhash_fast` 與 `foldhash_quality`）、[rapidhash](https://docs.rs/rapidhash)、[xxhash-rust](https://docs.rs/xxhash-rust)（`xxh3`）、[ahash](https://docs.rs/ahash)、[rustc-hash](https://docs.rs/rustc-hash)（`fxhash`）與標準函式庫 `std`。

切片情境跨機幾何平均吞吐量（單位 GiB/s，數值越大越快）：

| 演算法        | 短切片 4..=128 B | 長切片 256 B..=256 KiB | 隨機短切片 | 幾何平均 |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |             6.92 |                  39.40 |       4.15 |    17.66 |
| gxhash4       |             6.26 |                  37.50 |       4.02 |    16.42 |
| foldhash_fast |             5.31 |                  13.77 |       3.51 |     8.87 |
| lh_aes        |             2.30 |                  27.62 |       1.85 |     8.76 |
| lanehash64    |             2.94 |                  19.97 |       2.11 |     8.25 |
| xxh3          |             4.04 |                  13.93 |       2.59 |     7.86 |
| ahash         |             4.20 |                  13.00 |       3.30 |     7.71 |

`HashMap` 多鍵型跨機幾何平均吞吐量（10,000 鍵，含 32..=59 B URL，單位 Mop/s，數值越大越快）：

| 雜湋器           | u64 讀寫 | 短串讀寫 | URL 讀寫 | 總幾何平均 |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |    139.0 |     33.6 |     24.6 |       48.6 |
| ihash            |    128.6 |     33.3 |     24.9 |       47.4 |
| foldhash_fast    |    122.4 |     33.0 |     23.7 |       45.7 |
| ahash            |    110.7 |     30.8 |     23.6 |       43.2 |
| foldhash_quality |    111.3 |     31.3 |     22.4 |       42.7 |
| gxhash4          |    105.9 |     29.8 |     23.1 |       41.8 |
| rapidhash        |    106.9 |     29.6 |     21.3 |       40.7 |
| std              |     61.6 |     26.3 |     16.4 |       29.9 |

品質與情境說明：

- `gxhash4` 未通過 `SMHasher3` 4 套檢驗（`Zeroes`、`SeedZeroes`、`SeedBlockLen`、`SeedBlockOffset`）。
- `fxhash` 與 `foldhash_fast` 為加速短鍵讀寫而省略或簡化了雪崩收尾，未通過 `SMHasher3` 檢驗，完整失敗明細見 [smhasher3](https://crates.io/crates/smhasher3)。
- `ihash` 的 32 / 64 / 128 / 256 位均零失敗通過全部 20 套檢驗，詳見[哈希品質](#哈希品質)。
