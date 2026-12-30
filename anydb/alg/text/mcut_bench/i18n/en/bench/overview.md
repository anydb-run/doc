![mcut vs. Mainstream Rust Tokenization Libraries: Memory Footprint and Multilingual Throughput Comparison](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Test platform: **Apple M2 Max** (`darwin · arm64 · native test · bench profile (LTO=fat)`), with each engine profiled in isolation within a separate subprocess ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Cold Start (ms) | Resident Live Heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Steady-state Allocs/Call |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 times / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 times / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 time / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 times / 662424 B |

- **Zero Heap Residency & Ultra-Low RSS**: `mcut-stream` / `mcut-sm` rely solely on `&'static [u8]` read-only demand-paging mappings, yielding `Init Heap = 0.0 KB` — roughly an order of magnitude less physical memory than `jieba-rs` (32.5 MB heap) or `charabia` (44.7 MB heap).
- **Zero-Heap Hot Path**: The `cut_each` streaming interface performs `0` heap allocations per segmentation call; `jieba-rs` and `charabia` trigger `1` and 1000+ heap allocations per call, respectively.
- **Full coverage of Simplified/Traditional Chinese and multilingual text**: `mcut-stream` and `mcut-sm` natively support Simplified Chinese, Traditional Chinese, Japanese, Thai, and mixed text across seven languages; `charabia` does not include Japanese under its default offline feature set. See [full evaluation details](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
