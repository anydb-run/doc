# myers_dist

支援 `no_std` 的 Myers 位並行編輯距離與 Ukkonen 帶狀加權 Levenshtein 距離函式庫，內建基於 [fearless_simd](https://crates.io/crates/fearless_simd) 的共享前後綴剝離。

單位代價情境採用 Myers 位並行路徑，非負自訂權重與閾值截斷情境採用 Ukkonen 非對稱帶狀動態規劃，語義與 PostgreSQL 的 `levenshtein` 及 `levenshtein_less_equal` 保持一致。

## 效能評測

評測環境為 Apple M2 Max，使用 `bench` 設定檔（啟用完整連結時進行最佳化）實際量測，所有路徑的驗證指紋均一致。

- ASCII 長度 16：Myers 63.12 ns，標量動態規劃 250.68 ns（加速 3.97 倍）
- ASCII 長度 64：Myers 277.41 ns，標量動態規劃 3581.13 ns（加速 12.91 倍）
- ASCII 長度 128：Myers 857.79 ns，標量動態規劃 18604.90 ns（加速 21.69 倍）
- ASCII 長度 255：Myers 2176.60 ns，標量動態規劃 69448.55 ns（加速 31.91 倍）
- Unicode 長度 16：字元切片 80.02 ns，字串 122.71 ns，標量動態規劃 337.07 ns（加速 4.21 倍）
- Unicode 長度 64：字元切片 369.12 ns，字串 650.58 ns，標量動態規劃 4393.22 ns（加速 11.90 倍）
- Unicode 長度 128：字元切片 1620.96 ns，字串 1163.87 ns，標量動態規劃 18795.30 ns（加速 11.60 倍）
- Unicode 長度 255：字元切片 3309.11 ns，字串 4949.59 ns，標量動態規劃 72872.69 ns（加速 22.02 倍）
- 共享前綴 256 位元組（位置 240 失配）：向量路徑 6.69 ns，標量路徑 95.93 ns（加速 14.33 倍）

## 功能

- 共享前綴與共享後綴會先透過 SIMD 剝離，UTF-8 字串以字元邊界為依據收斂，縮減核心計算長度。
- 單位代價採用 Myers 位並行演算法：短輸入採用單字路徑，中等輸入採用棧上多字區塊，超長輸入在啟用 `alloc` 時會回退至堆配置。
- 支援任意非負插入、刪除與替換權重以及閾值截斷，會根據實際對角線偏移約束頻寬，並正確處理零代價與非對稱權重。
- 純安全 Rust 實作，不含任何 `unsafe`，即使停用 `alloc`，仍可在棧容量範圍內無配置運行。

## 使用範例

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // 單位代價位元組編輯距離（Myers 位並行）。
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD 共享前綴與共享後綴長度。
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 字串的 Unicode 編輯距離。
  let d_uni = try_edit_str("中文測試前綴_甲乙丙_後綴", "中文測試前綴_甲丁丙戊_後綴").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // 與 PostgreSQL 語義對齊的加權 Levenshtein 距離。
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // 拒絕負數權重。
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## 介面說明

- `Cost`：非負操作權重結構體，包含 `ins`、`del`、`sub` 欄位以及 `UNIT`、`new`、`try_new`、`is_unit`。
- `Error`：錯誤枚舉，涵蓋 `NegativeCost`、`InputTooLong`、`Overflow`，並實作 `Display` 與 `core::error::Error`。
- `edit_bytes`：單位代價位元組切片編輯距離（需啟用 `alloc` 功能）。
- `try_edit_bytes`、`try_edit_chars`、`try_edit_str`：可回傳錯誤的單位代價編輯距離，支援無配置 `no_std` 呼叫。
- `try_distance_bytes`、`try_distance_chars`、`try_distance_str`：任意非負權重下的精確加權編輯距離。
- `try_distance_bytes_less_equal`、`try_distance_chars_less_equal`、`try_distance_str_less_equal`：帶有閾值截斷的加權編輯距離，回傳 `min(distance, max_d + 1)`。
- `common_prefix_len`、`common_suffix_len`：基於向量指令計算最長共享位元組前綴與後綴長度。
