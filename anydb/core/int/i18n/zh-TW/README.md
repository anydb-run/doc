# anydb_int

anydb 引擎共用的固定寬度整數核心。

涵蓋 `i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128`、`u128`。所有運算都帶有檢查：溢位、除以零、非法移位會分別傳回明確錯誤。

包裝類型名稱依位寬命名，`Int16` 即為 16 位有號數。SQL 方言中的 `int2`、`int4`、`int8` 依位元組數命名，與本模組的位寬命名方式不同，跨層映射時請注意區分。

零外部執行時間相依性，使用 `#![no_std]`。十進位格式化使用堆疊緩衝區，輸出目標由呼叫端決定。

## 使用方式

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // 溢位時傳回 None；try_* 保留具體原因。
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 二進位編解碼為固定寬度的大端位。
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // 十進位文字透過 Display 輸出，底層複用堆疊緩衝區。
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## 介面

- `ExtInt`：十種寬度共用的檢查運算、位運算、移位、文字與二進位編解碼。
- `checked_*`：溢位或除以零時傳回 `None`，與標準庫一致。
- `try_*`：加減乘除與取餘傳回 `ExtIntError`，區分 `OutOfRange` 與 `DivisionByZero`。
- `parse_text`：十進位解析，支援可選的正負號；無號類型會拒絕負號，首尾 ASCII 空白會被忽略。
- `ExtIntError`：`InvalidInput`（非法文字）、`OutOfRange`（超出範圍）、`DivisionByZero`、`InvalidShift` 與 `BufferTooSmall`（目標緩衝區不足）。
- `encode_be` / `decode_be`：固定寬度大端位元組編解碼，長度不符時傳回錯誤。
- `encode_memcmp` / `decode_memcmp`：維持順序的大端位編碼，供索引鍵等情境複用。
- `to_i128` / `to_u128` / `from_i128` / `from_u128`：跨寬度轉換，超出範圍時傳回 `OutOfRange`。
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`：具體類型。
