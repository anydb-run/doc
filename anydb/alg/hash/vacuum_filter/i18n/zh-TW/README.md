# vacuum_filter

動態 Vacuum Filter，支援高負載的寫入、查詢與刪除，針對 `no_std` 與可攜式向量化情境設計。

基於 Wang & Zhou（VLDB）的 Alternate Range 尋址與對稱對合映射，在維持局部性的同時支援高槽位利用率。當驅逐鏈超限時，依逆序回滾所有替換，並回傳 `Error::Full`，確保已寫入的鍵不會遺失。

提供 `Vf8` 與 `Vf16` 兩種不同指紋寬度，皆內建零 `unsafe` 的向量桶匹配核心；`no_std` 環境下自動使用目標平台的基線後端。

${ ./bench.md }

## 使用

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // 刪除一個鍵，其餘已寫入的鍵仍保持可達。
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // 批次查詢複用預先計算的雜湊值，並採用交錯向量匹配。
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 可降低誤報率，其介面與 Vf8 保持對稱。
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## 介面

`Vf8` 與 `Vf16` 提供對稱的方法集合：

- `with_capacity(item_n)`：依目標容量配置桶陣列，並自動處理空容量與極小容量的邊界。
- `insert_hash(hash)` / `insert_key(key)`：寫入預先計算的雜湊值或原始鍵；驅逐超限時完整回滾並回傳 `Error::Full`。
- `contains_hash(hash)` / `contains_key(key)`：並行匹配主要桶與備用桶的指紋槽。
- `contains_batch(hash_li, out)`：依輸入與輸出切片的共同前綴進行批次查詢。
- `delete_hash(hash)` / `delete_key(key)`：移除一個匹配的指紋副本，回傳是否成功刪除。
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`：讀取目前狀態與指紋儲存開銷。
- `clear()`：清空所有槽位，同時保留已配置的記憶體。

## 錯誤類型

- `Error::Full`：達到驅逐上限，無法繼續插入，已完成全部回滾。
- `Error::CapacityOverflow`：容量計算超出可尋址記憶體範圍。

## 功能與依賴

預設啟用 `std` 功能以開啟執行時向量指令分派；關閉預設功能後僅依賴 `alloc`。

- [ihash](https://crates.io/crates/ihash)：原始鍵的雜湊計算。
- [fearless_simd](https://crates.io/crates/fearless_simd)：安全且可攜的向量匹配。
