# 10進数のバイナリエンコード/デコード

PostgreSQL のバイナリ数値形式と10進係数の間で変換します。フィールドの内容のみを読み書きし、長さプレフィックスは呼び出し元が処理します。よく使われる整数係数はスタック上で直接グループ化し、デコード時は入力を借用し、整数範囲を超える場合にのみ10進文字列を構築します。

このパッケージは `NUMERIC` を扱います。日付、時刻、間隔は同じワークスペースの [pg_temporal_wire](../../../pg_temporal_wire) で扱います。データベース型の変換とプロトコルエラーのマッピングは `db/pg/proto` に残します。

## 使い方

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

係数に10の負のスケール乗を掛けると実際の値になります。`write_i128` は非負のスケールを受け付け、`write_coefficient` は任意の符号付き10進整数文字列を受け付け、負のスケールもサポートします。`Special::write` は非数または正負の無限大を書き込みます。書き込みは既存のバッファに追加され、引数が無効な場合は元の内容が保持されます。

`Numeric::decode` はデータ全体を検証し、整数係数とスケール、正確な小数テキスト、または特殊値を返します。表示スケールは最大 16383、重みは符号付き短整数、グループ数は符号なし短整数です。余分なバイト、不正なグループ、表示精度を超える非ゼロの数字はいずれもエラーになります。
