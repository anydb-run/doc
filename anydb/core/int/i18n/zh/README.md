# anydb_int

由 anydb 引擎共享的固定宽度整数核心。

涵盖 `i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128` 和 `u128`。所有操作均经过检查：溢出、除以零以及无效移位各返回不同的错误。

包装器类型名称以比特宽度命名；`Int16` 表示 16 位有符号整数。在 SQL 方言中，`int2`、`int4` 和 `int8` 按字节数命名，与本模块的比特宽度命名方式不同——跨层映射时应留意这一区别。

无外部运行时依赖；使用 `#![no_std]` 构建。十进制格式化使用栈缓冲区，输出目标由调用方指定。

## 用法

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // 溢出时返回 None；try_* 保留具体错误原因。
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 二进制编码/解码使用固定宽度大端格式。
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // 十进制文本通过 Display 输出，底层复用栈缓冲区。
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`：所有十种宽度共享的带检查算术运算、位运算、移位操作以及文本/二进制编码与解码。
- `checked_*`：溢出或除以零时返回 `None`，与标准库行为一致。
- `try_*`：加法、减法、乘法、除法和取模返回 `ExtIntError`，并区分 `OutOfRange` 与 `DivisionByZero`。
- `parse_text`：十进制解析，支持可选符号；无符号类型会拒绝负号，首尾 ASCII 空白将被忽略。
- `ExtIntError`：`InvalidInput`（格式错误的文本）、`OutOfRange`（超出范围）、`DivisionByZero`（除以零）、`InvalidShift`（无效移位）以及 `BufferTooSmall`（目标缓冲区过小）。
- `encode_be` / `decode_be`：固定宽度大端字节编码/解码；长度不匹配时返回错误。
- `encode_memcmp` / `decode_memcmp`：保持顺序的大端编码，可复用于索引键及类似场景。
- `to_i128` / `to_u128` / `from_i128` / `from_u128`：跨宽度转换；超出范围时返回 `OutOfRange`。
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`：具体类型。
