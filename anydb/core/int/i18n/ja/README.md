# anydb_int

anydbエンジンで共有される固定長整数コア。

`i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128`、`u128`に対応。すべての演算でチェックが行われ、オーバーフロー、ゼロ除算、不正なシフトはそれぞれ個別のエラーを返す。

ラッパー型の名称はビット幅に従う。`Int16`は16ビットの符号付き整数である。SQL方言では`int2`、`int4`、`int8`はバイト数で命名されるが、これは本モジュールのビット幅に基づく命名とは異なる。階層間でマッピングする際にはこの違いに注意すること。

外部のランタイム依存性はゼロ。`#![no_std]`でビルドされる。10進数形式化にはスタックバッファを使用し、出力先は呼び出し元が選択する。

## 使用例

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // オーバーフロー時はNoneを返す。try_*は具体的な原因を保持する。
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // 2進数エンコード/デコードは固定長のビッグエンディアンを使用する。
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // 10進数テキストはDisplayを通じて出力され、内部ではスタックバッファが再利用される。
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: 10種類の幅すべてで共有される、チェック付き算術演算、ビット演算、シフト、テキスト/2進数エンコード・デコード。
- `checked_*`: オーバーフローまたはゼロ除算時にNoneを返し、標準ライブラリと整合する。
- `try_*`: 加算、減算、乗算、除算、剰余は`ExtIntError`を返し、`OutOfRange`と`DivisionByZero`を区別する。
- `parse_text`: 10進数解析。任意の符号に対応。符号なし型ではマイナス記号を拒否し、前後のASCII空白は無視される。
- `ExtIntError`: `InvalidInput`（不正なテキスト形式）、`OutOfRange`（範囲外）、`DivisionByZero`、`InvalidShift`、`BufferTooSmall`（出力バッファが小さすぎる）。
- `encode_be` / `decode_be`: 固定長のビッグエンディアンによるバイトエンコード/デコード。長さが一致しない場合はエラーを返す。
- `encode_memcmp` / `decode_memcmp`: 順序を保持するビッグエンディアンエンコード。インデックスキーなど、同様のユースケースで再利用可能。
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: 幅を越えた変換。範囲外の場合は`OutOfRange`を返す。
- `Int8`、`Uint8`、`Int16`、`Uint16`、`Int32`、`Uint32`、`Int64`、`Uint64`、`Int128`、`Uint128`: 具体的な型。
