![mcut 與主流 Rust 分詞庫記憶體佔用與多語種吞吐對比](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

實測平台：**Apple M2 Max**（`darwin · arm64 · 本機實測 · bench profile (LTO=fat)`），各引擎在獨立子進程中隔離採集（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| 引擎 | 冷啟動 (ms) | 常駐 Live 堆 (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | 穩態每次分配 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 次 / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 次 / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 次 / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 次 / 662424 B |

- **零堆常駐與極低 RSS**：`mcut-stream` / `mcut-sm` 僅透過 `&'static [u8]` 唯讀缺頁映射，`Init Heap = 0.0 KB`，較 `jieba-rs`（32.5 MB 堆）與 `charabia`（44.7 MB 堆）節省約一個數量級物理記憶體。
- **熱路徑零堆分配**：`cut_each` 串流介面在每次文件切分中執行 `0` 次堆分配；`jieba-rs` 與 `charabia` 每次分別產生 `1` 次與上千次堆分配。
- **簡繁與多語全覆蓋**：`mcut-stream` 與 `mcut-sm` 原生支援簡體中文、繁體中文、日文、泰文與七語混雜文本；`charabia` 在離線預設特性下不含日語，詳見[完整評測詳情](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)。
