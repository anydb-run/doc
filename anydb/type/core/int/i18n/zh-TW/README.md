# anydb_int

由 anydb 引擎共享的固定寬度整數核心。

涵蓋 `i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128` 和 `u128`。所有操作均經過檢查：溢出、除以零以及無效移位各返回不同的錯誤。

包裝器類型名稱以位元寬度命名；`Int16` 表示 16 位有符號整數。在 SQL 方言中，`int2`、`int4` 和 `int8` 按位元組數命名，與本模組的位元寬度命名方式不同——跨層映射時應留意這一區別。

無外部運行時相依性；使用 `#![no_std]` 建置。十進位格式化使用堆疊緩衝區，輸出目標由呼叫方指定。

## 用法

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // 溢出時返回 None；try_* 保留具體錯誤原因。
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 二進位編碼/解碼使用固定寬度大端格式。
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

## API

- `ExtInt`：所有十種寬度共享的帶檢查算術運算、位元運算、移位操作以及文字/二進位編碼與解碼。
- `checked_*`：溢出或除以零時返回 `None`，與標準函式庫行為一致。
- `try_*`：加法、減法、乘法、除法和取模返回 `ExtIntError`，並區分 `OutOfRange` 與 `DivisionByZero`。
- `parse_text`：十進位解析，支援可選符號；無符號類型會拒絕負號，首尾 ASCII 空白將被忽略。
- `ExtIntError`：`InvalidInput`（格式錯誤的文字）、`OutOfRange`（超出範圍）、`DivisionByZero`（除以零）、`InvalidShift`（無效移位）以及 `BufferTooSmall`（目標緩衝區過小）。
- `encode_be` / `decode_be`：固定寬度大端位元組編碼/解碼；長度不匹配時返回錯誤。
- `encode_memcmp` / `decode_memcmp`：保持順序的大端編碼，可複用於索引鍵及類似情境。
- `to_i128` / `to_u128` / `from_i128` / `from_u128`：跨寬度轉換；超出範圍時返回 `OutOfRange`。
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`：具體類型。
