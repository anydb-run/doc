# ordkey

針對儲存引擎、索引層與物件原資料的保序雙射元組鍵編碼庫，支援 `no_std` 與純安全 Rust，並借助 [fearless_simd](https://crates.io/crates/fearless_simd) 加速零位元組掃描與按位取反。

滿足單射性、無前綴性與嚴格保序同構，任意元組拼接皆可唯一且可逆地解碼，不含啟發式分隔符或截斷推測。

## 功能

- 固定寬度數值全序映射：涵蓋無號整數、符號位翻轉的有號整數、IEEE-754 全序浮點數與布林值，同時支援按位取反的嚴格降序變體
- 變長位元組零轉義編碼：升序時將 `0x00` 轉義為 `0x00 0xFF`，並以 `0x00 0x00` 結尾；一般不含零位元組的輸入僅增加 2 位元組開銷，降序時則為其精確按位補碼
- 精確前綴上界：`prefix_end` 與 `bytes_prefix_bounds` 會計算最小互斥上界；全 `0xFF` 輸入會明確回傳 `None`，避免靜默迴繞
- 嚴格規範解碼：`KeyCursor` 與位元組解碼器會拒絕截斷、非法轉義、非法布林值與結尾髒位元組
- 零 `unsafe` 實作，可在 `no_std` 加 `alloc` 環境中執行

## 使用範例

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // 編碼複合物件版本元組：(網域標籤, 儲存桶編號, 物件鍵, 降序時間戳記)。
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // 計算精確的半開前綴區間，支援分隔符折疊跳掃。
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## 介面說明

- `KeyEncoder`：鏈式元組編碼器，支援基礎類型的升序與降序變體，以及結尾位元組字串與未結尾前綴的寫入
- `KeySink`：編碼器輸出抽象，預設實作為 `Vec<u8>`
- `KeyCursor`：零拷貝順序解碼器，`finish` 會嚴格驗證結尾無殘留位元組
- `encode_bytes`、`encode_bytes_prefix`、`encode_bytes_desc`、`encode_bytes_desc_prefix`、`decode_bytes`、`decode_bytes_desc`：獨立的位元組欄位編解碼函數
- `prefix_end`、`prefix_end_into`、`prefix_end_in_place`、`next_key`、`bytes_prefix_bounds`：精確半開前綴上界、原地遞增、直接後繼與區間計算函數
- `encode_*_arr`、`encode_*_desc_arr`、`decode_*_arr`、`decode_*_desc_arr`：定長棧陣列零配發編解碼函數
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`：向量化位元組掃描與按位取反輔助函數
- `Error`：編碼與解碼錯誤列舉，實作 `Display` 與 `core::error::Error`
