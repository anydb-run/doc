# nt_bench

評估解析器與序列化庫時，只統計耗時無法反映堆分配帶來的記憶體壓力。

`nt_bench` 為 [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) 與 [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) 提供對照基準。

以 [`nested-text`](https://docs.rs/nested-text) 為基線，同步測量平均耗時與每次操作的堆分配次數。

基準結束前交叉校驗反序列化與序列化回環結果，確保對比雙方語義一致。

## 使用

```bash
cargo run --profile bench -p nt_bench
```

樣本在記憶體中生成：200 條巢狀字典，每項包含兩個字串、一個三元素列表與一個兩鍵子字典（其中 `desc` 為三行多行值）。

每項操作先預熱 10 次，再計時 200 輪，列印平均耗時與單次操作分配次數。

## 效能對比

`aarch64` 實測，`--profile bench`（`opt-level = 3`、`lto = "fat"`、`codegen-units = 1`）：

| 操作             | 本次實作                       | [`nested-text`](https://docs.rs/nested-text) | 分配次數        |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| 語法校驗         | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| 解析為值樹       | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| 反序列化（擁有） | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| 反序列化（借用） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| 序列化           | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

絕對耗時隨硬體與編譯參數變化，橫向比較倍數更有參考價值。

## 說明

- 基線採用 `nested-text` 的 `loads`、`from_str` 與 `to_string`，與本倉處於相同優化構建配置。
- 分配次數透過 `GlobalAlloc` 包裝器統計，`alloc` 與 `realloc` 均計一次。
- 樣本在記憶體中生成，不讀寫磁碟，排除檔案讀寫干擾。
- 結束前校驗兩種實作反序列化結果一致、借用版與擁有版逐欄位相同，且序列化輸出可回環解析。
