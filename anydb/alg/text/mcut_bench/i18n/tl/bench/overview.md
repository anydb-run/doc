![Paghahambing ng mcut at mga pangunahing Rust tokenization library sa paggamit ng memorya at multi-language throughput](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platform ng aktwal na pagsukat:**Apple M2 Max**（`darwin · arm64 · lokal na pagsukat · bench profile (LTO=fat)`），bawat engine ay kinokolekta nang hiwalay sa sariling sub-process（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| Engine | Cold Start (ms) | Resident Live Heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Bawat Allocation sa Steady-state |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 bes / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 bes / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 bes / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 bes / 662424 B |

- **Walang Resident na Heap at Napababang RSS**: ang `mcut-stream` / `mcut-sm` ay gumagamit lamang ng `&'static [u8]` read-only page-fault mapping, `Init Heap = 0.0 KB`, na humigit-sikat na isang order of magnitude na bawasan sa physical memory kumpara kay `jieba-rs` (32.5 MB heap) at `charabia` (44.7 MB heap).
- **Walang Heap Allocation sa Hot Path**: ang `cut_each` streaming interface ay nagpapakita ng `0` heap allocation bawat pag-segment ng dokumento; ang `jieba-rs` at `charabia` naman ay nagbibigay ng `1` at libo-libong heap allocation bawat bes.
- **Kumpletong saklaw ng Simplified, Traditional, at multilingual**：`mcut-stream` at `mcut-sm` ay may katutubong suporta para sa Simplified Chinese, Traditional Chinese, Japanese, Thai, at teksto na pinagsasalo ang pitong wika; hindi kasama ang Japanese sa `charabia` sa ilalim ng default na offline feature, tingnan ang[kumpletong detalye ng pagsukat](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
