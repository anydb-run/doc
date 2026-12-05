# anydb_int

anydb 引擎共用的定宽整型核。

覆盖 `i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128`、`u128`。所有运算都带检查：溢出、除零、非法移位分别返回明确错误。

包装类型名按位宽命名，`Int16` 就是 16 位有符号数。SQL 方言里的 `int2`、`int4`、`int8` 按字节数命名，与本模块的位宽命名不同，跨层映射时注意区分。

零外部运行时依赖，使用 `#![no_std]`。十进制格式化使用栈缓冲，输出目标由调用方决定。

## 使用

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // 溢出返回 None；try_* 保留具体原因。
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 二进制编解码为定宽大端。
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // 十进制文本通过 Display 输出，底层复用栈缓冲。
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## 接口

- `ExtInt`：十种宽度共用的检查运算、位运算、移位、文本与二进制编解码。
- `checked_*`：溢出或除零返回 `None`，与标准库一致。
- `try_*`：加减乘除与取余返回 `ExtIntError`，区分 `OutOfRange` 与 `DivisionByZero`。
- `parse_text`：十进制解析，支持可选正负号；无符号类型拒绝负号，首尾 ASCII 空白会被忽略。
- `ExtIntError`：`InvalidInput`（非法文本）、`OutOfRange`（越界）、`DivisionByZero`、`InvalidShift` 与 `BufferTooSmall`（目标缓冲不足）。
- `encode_be` / `decode_be`：定宽大端字节编解码，长度不符返回错误。
- `encode_memcmp` / `decode_memcmp`：保序大端编码，供索引键等场景复用。
- `to_i128` / `to_u128` / `from_i128` / `from_u128`：跨宽转换，越界返回 `OutOfRange`。
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`：具体类型。
