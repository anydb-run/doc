# burr_map

針對靜態唯讀鍵值映射的 Bumped Ribbon Retrieval（BuRR）實作，支援任意位寬值儲存（1 到 64 位）、接近資訊理論下界的空間開銷、無對齊要求的零拷貝視圖，以及基於 `fearless_simd` 的帶狀 GF(2) 向量化的點積查詢。

${ ./bench.md }

## 功能

- 純 `no_std` + `alloc` 實作，不含 `unsafe` 程式碼
- 採用多層帶狀線性系統與分桶溢出閾值（bump threshold），尾項會落入有序精確後退區，確保唯一鍵集合成功建立
- 寫入的值會自動依位寬掩碼截斷；查詢未收錄的鍵時，會傳回任意相同位寬的值
- 具有嚴格版本號的序列化格式，解碼時會完整驗證魔數、版本、位寬、佈局、填充位與尾部冗餘，並支援對任意對齊位元組切片的零拷貝借用
- 針對常見的位元組對齊位寬（8、16、32、64 位）提供無分支 SIMD 點積與四路交錯批次查詢，並在 `no_std` 環境下回退到編譯期基準向量層級

## 使用範例

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 以 8 位值位寬建立靜態唯讀映射
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // 序列化後直接零拷貝借用視圖進行查詢
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## 介面說明

### BurrMap

- `from_pairs`：從預先雜湊的 `(hash, val)` 對建立映射，並拒絕重複雜湊值與超出範圍的位寬
- `from_key_vals`：使用 `ihash::hash64` 對位元組鍵雜湊後建立映射
- `get_hash` / `get_key`：單鍵查詢
- `get_batch`：批次雜湊查詢，並將輸入與輸出切片的共同字首寫入其中
- `len` / `is_empty` / `bits`：傳回鍵數量、是否為空以及值位寬
- `bytes` / `overhead_ratio`：傳回完整序列化位元組數，以及相對於理想下界的額外空間比例
- `to_bytes` / `from_bytes`：進行嚴格驗證的編碼與解碼二進位格式
- `as_ref`：借用為零拷貝視圖 `BurrMapRef`

### BurrMapRef

- `from_bytes`：零堆配置、驗證並借用位元組切片，無對齊要求
- `get_hash` / `get_key` / `get_batch`：與 `BurrMap` 一致的查詢介面
- `len` / `is_empty` / `bits`：傳回鍵數量、是否為空以及值位寬

### Error

- `DuplicateKey`：輸入中存在重複的鍵雜湊值
- `InvalidBits`：值位寬不在 `1..=64` 範圍內
- `InvalidFormat`：魔數、版本、保留標誌、填充位或尾部位元組無效
- `Truncated`：輸入緩衝區提前結束
- `InvalidLayout`：標頭、層參數或後退區約束遭到破壞

## 相關依賴

- [ihash](https://crates.io/crates/ihash)：確定性高速 64 位非加密雜湊
- [fearless_simd](https://crates.io/crates/fearless_simd)：零 `unsafe` 跨平台 SIMD 抽象
