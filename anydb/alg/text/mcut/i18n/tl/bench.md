![Paghahambing ng mcut at mga pangunahing Rust tokenizer library sa paggamit ng memory at throughput sa maraming wika](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Aktwal na plataporma ng pagsusuri: **Apple M2 Max** (`darwin · arm64 · lokal na pagsusuri · bench profile (LTO=fat)`), hiwalay na kinokolekta ang bawat engine sa sarili nitong sub-process ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Cold start (ms) | Resident Live Heap (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Allocation kada beses (steady-state) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 beses / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 beses / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 beses / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 beses / 662424 B |

- **Zero resident heap at napakababang RSS**: Ang `mcut-stream` / `mcut-sm` ay nagpapakita lamang ng read-only page fault mapping gamit ang `&'static [u8]`, `Init Heap = 0.0 KB`, na tumutubos ng humigit-kumulang isang order of magnitude na pisikal na memorya kumpara sa `jieba-rs` (32.5 MB heap) at `charabia` (44.7 MB heap).
- **Zero heap allocation sa hot path**: Ang streaming interface ng `cut_each` ay nagpapatupad ng `0` heap allocation kada pagkakagawa ng document segmentation; ang `jieba-rs` at `charabia` ay nagpapakita ng `1` at libo-libong heap allocation, pagkataya.
- **Kumpletong saklaw ng Simplified at Traditional Chinese, pati na rin ng maraming wika**: May katutubong suporta ang `mcut-stream` at `mcut-sm` para sa Simplified Chinese, Traditional Chinese, Japanese, Thai, at pinaghalong teksto sa pitong wika; hindi kasama ang Japanese sa `charabia` sa ilalim ng default na offline na feature nito. Tingnan ang [kumpletong detalye ng pagsusuri](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) para sa karagdagang impormasyon.
