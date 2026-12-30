# anydb_int

anydb エンジンで共有される固定幅整数コア。

`i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128` および `u128` をカバー。すべての操作はチェック済みであり、オーバーフロー、ゼロ除算、無効なシフトはそれぞれ異なるエラーを返します。

ラッパー型の名称はビット幅に基づいて命名されます。`Int16` は 16 ビット符号付き整数を表します。SQL 方言では `int2`、`int4`、`int8` がバイト数に基づいて命名されており、このモジュールのビット幅に基づく命名方式とは異なります。レイヤー間のマッピング時にはこの違いに注意してください。

外部のランタイム依存はありません。`#![no_std]` でビルドされます。10 進数フォーマットにはスタックバッファを使用し、出力先は呼び出し側が指定します。

## 使用方法

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // オーバーフロー時は None を返します。try_* は具体的なエラー原因を保持します。
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 2 進数エンコード/デコードでは固定幅ビッグエンディアン形式を使用します。
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // 10 進数テキストは Display 経由で出力され、内部ではスタックバッファが再利用されます。
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`：全 10 幅で共有されるチェック付き算術演算、ビット演算、シフト操作、およびテキスト/2 進数エンコード・デコード。
- `checked_*`：オーバーフローまたはゼロ除算時に `None` を返し、標準ライブラリの動作と一致します。
- `try_*`：加算、減算、乗算、除算、剰余演算は `ExtIntError` を返し、`OutOfRange` と `DivisionByZero` を区別します。
- `parse_text`：10 進数解析。任意の符号に対応します。符号なし型では負号を拒否し、先頭と末尾の ASCII 空白は無視されます。
- `ExtIntError`：`InvalidInput`（形式不正のテキスト）、`OutOfRange`（範囲外）、`DivisionByZero`（ゼロ除算）、`InvalidShift`（無効なシフト）、`BufferTooSmall`（ターゲットバッファが小さすぎる）。
- `encode_be` / `decode_be`：固定幅ビッグエンディアン形式のバイトエンコード/デコード。長さが一致しない場合はエラーを返します。
- `encode_memcmp` / `decode_memcmp`：順序を保持するビッグエンディアンエンコード。インデックスキーや類似のシナリオで再利用可能です。
- `to_i128` / `to_u128` / `from_i128` / `from_u128`：幅を越えた変換。範囲外の場合は `OutOfRange` を返します。
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`: 具体的な型。
