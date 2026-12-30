# ultra_loglog

支援 `no_std` 與 `alloc` 的 UltraLogLog 基數估計庫，實作 Otmar Ertl 在 VLDB 2024 提出的 8 位寄存器編碼與閉式 FGRA 估計器。

使用 [fearless_simd](https://crates.io/crates/fearless_simd) 向量化加速寄存器合併，使用 [libm](https://crates.io/crates/libm) 提供無標準庫數學計算，使用 [ihash](https://crates.io/crates/ihash) 提供預設位元組雜湊。

## 效能評測

在 Apple Silicon 發布建置下執行基準評測的實測結果如下。

合併吞吐量（向量化與標量參考實作對比）：

- `p=10`（1024 位元組寄存器）：向量化 `91.5 ns`（`11.19 GB/s`），標量 `941.9 ns`，加速 `10.30x`
- `p=12`（4096 位元組寄存器）：向量化 `370.9 ns`（`11.04 GB/s`），標量 `4150.9 ns`，加速 `11.19x`
- `p=14`（16384 位元組寄存器）：向量化 `1488.4 ns`（`11.01 GB/s`），標量 `26190.1 ns`，加速 `17.60x`

單次與四路展開批量插入吞吐量（100 萬次隨機 64 位雜湊）：

- `p=10`：單次 `1.75 ns/op`（`570.5 M/s`），批量 `1.59 ns/op`（`630.5 M/s`）
- `p=12`：單次 `2.32 ns/op`（`431.2 M/s`），批量 `2.16 ns/op`（`463.4 M/s`）
- `p=14`：單次 `3.79 ns/op`（`263.6 M/s`），批量 `3.44 ns/op`（`290.7 M/s`）

精度評測（基數 `100000`，256 組獨立試驗）：

- `p=10`（記憶體 1024 位元組）：平均偏差 `-0.034%`，實測相對標準誤差 `2.304%`，理論值 `2.444%`，同記憶體 HyperLogLog 理論值 `3.250%`
- `p=12`（記憶體 4096 位元組）：平均偏差 `-0.162%`，實測相對標準誤差 `1.200%`，理論值 `1.222%`，同記憶體 HyperLogLog 理論值 `1.625%`

## 特性

- 精度參數範圍限定為 `4..=20`，超出範圍或精度不匹配時顯式返回錯誤
- 單位元組暫存器按 `(k << 2) | h` 編碼，`0` 表示空槽位，高 6 位記錄主秩，低 2 位記錄次級歷史位
- 插入與合併共用同一套暫存器轉移規則，滿足交換律、結合律與冪等律
- 合併核心採用無分支向量指令實現，與標量參考實現逐位元組等價
- 內建帶魔數、版本、保留欄位與暫存器合法性校驗的序列化格式，支援零複製借用檢視直接估算
- 純安全 Rust 實現，零 `unsafe`

## 使用示範

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // 向兩個獨立草圖寫入有交集的鍵集合。
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // 使用向量化暫存器合併。
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // 序列化並透過零複製借用檢視校驗與讀取。
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## 介面說明

- `MIN_PRECISION`、`MAX_PRECISION`、`HEADER_LEN`：精度邊界與序列化頭部長度常數
- `UltraLogLog`：可變基數估計草圖，提供 `new`、`add_hash`、`add_key`、`add_hash_batch`、`merge`、`estimate`、`precision`、`len`、`is_empty`、`clear`、`as_bytes`、`to_bytes`、`from_bytes`、`as_ref`
- `UltraLogLogRef`：基於序列化位元組的零複製唯讀檢視，提供 `from_bytes`、`precision`、`estimate`、`as_bytes`、`is_empty`
- `merge_bytes`：基於向量指令的原地暫存器位元組合併函數
- `merge_bytes_scalar`、`merge_reg_scalar`：標量參考合併函數，用於等價校驗與對比評測
- `Error`：參數校驗、合併與反序列化失敗時返回的錯誤列舉，實作 `Display` 與 `core::error::Error`
