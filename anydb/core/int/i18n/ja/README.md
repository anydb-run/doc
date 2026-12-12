# anydb_int

anydb エンジンで共通使用する固定幅整数コア。

`i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128`、`u128` をカバー。すべての演算にチェックを付与し、オーバーフロー、除算ゼロ、不正なシフトはそれぞれ明確なエラーを返す。

ラッパー型の名称はビット幅に基づいて命名され、`Int16` は 16 ビットの符号付き整数を意味する。SQL 方言における `int2`、`int4`、`int8` はバイト数に基づいて命名されており、本モジュールのビット幅命名とは異なるため、階層をまたぐマッピング時に区別に注意すること。

外部ランタイム依存がゼロで、`#![no_std]` を使用する。10 進数形式化にはスタックバッファを使用し、出力先は呼び出し側で決定する。

## 使用

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // オーバーフロー時は None を返す。try_* は具体的な原因を保持する。
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 2 進数エンコード・デコードは固定幅ビッグエンディアン形式。
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // 10 進数テキストは Display 経由で出力し、内部でスタックバッファを再利用する。
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## インターフェース

- `ExtInt`：10 種類の幅で共通のチェック演算、ビット演算、シフト、テキストおよび 2 進数エンコード・デコード。
- `checked_*`：オーバーフローまたは除算ゼロで `None` を返し、標準ライブラリと一致する。
- `try_*`：加減乗除および剰余で `ExtIntError` を返し、`OutOfRange` と `DivisionByZero` を区別する。
- `parse_text`：10 進数解析。任意の正負符号をサポート。符号なし型では負符号を拒否し、先頭・末尾の ASCII 空白は無視される。
- `ExtIntError`：`InvalidInput`（不正なテキスト）、`OutOfRange`（範囲外）、`DivisionByZero`、`InvalidShift`、`BufferTooSmall`（出力バッファ不足）。
- `encode_be` / `decode_be`：固定幅ビッグエンディアン形式のバイトエンコード・デコード。長さが一致しない場合はエラーを返す。
- `encode_memcmp` / `decode_memcmp`：順序を保持するビッグエンディアン形式でのエンコード。インデックスキーなどのユースケースで再利用可能。
- `to_i128` / `to_u128` / `from_i128` / `from_u128`：異なる幅間の変換。範囲外の場合は `OutOfRange` を返す。
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`：具体的な型。
