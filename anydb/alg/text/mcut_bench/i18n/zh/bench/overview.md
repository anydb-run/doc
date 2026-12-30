![mcut 与主流 Rust 分词库内存占用与多语种吞吐对比](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

实测平台：**Apple M2 Max**（`darwin · arm64 · 本机实测 · bench profile (LTO=fat)`），各引擎在独立子进程中隔离采集（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| 引擎 | 冷启动 (ms) | 常驻 Live 堆 (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | 稳态每次分配 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 次 / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 次 / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 次 / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 次 / 662424 B |

- **零堆常驻与极低 RSS**：`mcut-stream` / `mcut-sm` 仅通过 `&'static [u8]` 只读缺页映射，`Init Heap = 0.0 KB`，较 `jieba-rs`（32.5 MB 堆）与 `charabia`（44.7 MB 堆）节省约一个数量级物理内存。
- **热路径零堆分配**：`cut_each` 流式接口在每次文档切分中执行 `0` 次堆分配；`jieba-rs` 与 `charabia` 每次分别产生 `1` 次与上千次堆分配。
- **简繁与多语全覆盖**：`mcut-stream` 与 `mcut-sm` 原生支持简体中文、繁体中文、日文、泰文与七语混杂文本；`charabia` 在离线默认特性下不含日语，详见[完整评测明细](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)。
