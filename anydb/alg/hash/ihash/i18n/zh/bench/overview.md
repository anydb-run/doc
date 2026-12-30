## 性能评测

以下汇总 6 台实测主机（Apple M2 Max、Intel Xeon Platinum 8269CY、AMD EPYC、Qualcomm Technologies, Inc SDM845、ARM Neoverse-N1、Intel Core i7-10510U）的跨平台几何平均表现，完整 16 组算法榜单与失败清单见 [smhasher3](https://crates.io/crates/smhasher3)。

各平台分档细节与图表见文末[性能评测明细](#性能评测明细)。

![跨平台几何平均吞吐对比](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

对照库包含 [gxhash](https://docs.rs/gxhash)（v4，`gxhash4`）、[lanehash](https://crates.io/crates/lanehash)（AES 版 `lh_aes` 与纯算术版 `lanehash64`）、[foldhash](https://docs.rs/foldhash)（`foldhash_fast` 与 `foldhash_quality`）、[rapidhash](https://docs.rs/rapidhash)、[xxhash-rust](https://docs.rs/xxhash-rust)（`xxh3`）、[ahash](https://docs.rs/ahash)、[rustc-hash](https://docs.rs/rustc-hash)（`fxhash`）与标准库 `std`。

切片场景跨机几何平均吞吐（单位 GiB/s，数值越大越快）：

| 算法          | 短切片 4..=128 B | 长切片 256 B..=256 KiB | 随机短切片 | 几何平均 |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |             6.92 |                  39.40 |       4.15 |    17.66 |
| gxhash4       |             6.26 |                  37.50 |       4.02 |    16.42 |
| foldhash_fast |             5.31 |                  13.77 |       3.51 |     8.87 |
| lh_aes        |             2.30 |                  27.62 |       1.85 |     8.76 |
| lanehash64    |             2.94 |                  19.97 |       2.11 |     8.25 |
| xxh3          |             4.04 |                  13.93 |       2.59 |     7.86 |
| ahash         |             4.20 |                  13.00 |       3.30 |     7.71 |

`HashMap` 多键型跨机几何平均吞吐（10,000 键，含 32..=59 B URL，单位 Mop/s，数值越大越快）：

| 哈希器           | u64 读写 | 短串读写 | URL 读写 | 总几何平均 |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |    139.0 |     33.6 |     24.6 |       48.6 |
| ihash            |    128.6 |     33.3 |     24.9 |       47.4 |
| foldhash_fast    |    122.4 |     33.0 |     23.7 |       45.7 |
| ahash            |    110.7 |     30.8 |     23.6 |       43.2 |
| foldhash_quality |    111.3 |     31.3 |     22.4 |       42.7 |
| gxhash4          |    105.9 |     29.8 |     23.1 |       41.8 |
| rapidhash        |    106.9 |     29.6 |     21.3 |       40.7 |
| std              |     61.6 |     26.3 |     16.4 |       29.9 |

质量与场景说明：

- `gxhash4` 未通过 `SMHasher3` 4 套检验（`Zeroes`、`SeedZeroes`、`SeedBlockLen`、`SeedBlockOffset`）。
- `fxhash` 与 `foldhash_fast` 为加速短键读写省略或简化了雪崩收尾，未通过 `SMHasher3` 检验，完整失败明细见 [smhasher3](https://crates.io/crates/smhasher3)。
- `ihash` 的 32 / 64 / 128 / 256 位均零失败通过全部 20 套检验，详见[哈希质量](#哈希质量)。
