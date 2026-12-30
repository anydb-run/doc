# mcut_bench

獨立基準評測工具，在相同語料與編譯優化口徑下橫向對比 [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) 與主流 Rust 分詞庫（[jieba-rs](https://docs.rs/jieba-rs)、[charabia](https://docs.rs/charabia)、[unicode-segmentation](https://docs.rs/unicode-segmentation)）的吞吐量、冷啟動堆記憶體與進程 RSS 佔用。

該工具僅用於本地評測與資料採集，不對外發布。

## 執行方式

```bash
# 執行全部引擎獨立子行程記憶體與吞吐評測
cargo run --profile bench -p mcut_bench

# 輸出 JSON 採集結果供 SVG 圖表與文件產生器消費
cargo run --profile bench -p mcut_bench -- --json data/local.json

# 產生對比 SVG 圖表並寫入中英文評測文件
./bench/bench.js --local

# 列印常見簡繁體中文與混雜測試句的 Precise / Search 分詞結果
cargo run --profile bench -p mcut_bench -- --sample
```

## 評測設計

- 行程隔離：預設主控模式為每個引擎派生獨立的 `--worker <engine>` 子行程，避免各庫內部靜態快取或已載入詞典互相污染堆記憶體與 `Max RSS`。
- 記憶體統計：透過自訂 `#[global_allocator]` 原子計數即時記錄堆存活位元組、堆峰值與分配次數，並透過 `libc::getrusage` 採集系統實際高水位駐留集（`Max RSS`）。
- 情境涵蓋：同時對比 `mcut-stream`（預設大詞表）、`mcut-sm`（小詞表）、`mcut-zh` 與主流基準線，涵蓋簡體中文短句（`zh_short`）、簡體中文長文（`zh_doc`）、繁體中文長文（`zht_doc`）、中文搜尋模式（`zh_search`）、日文長文（`ja_doc`）、泰文長文（`th_doc`）與七語種混合長文（`mixed_doc`）。
- 對照範圍：`charabia` 在離線可用範圍內啟用 `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition`（不包含建置期需聯網下載大型詞典的 `japanese` 與 `korean` 特性）。
