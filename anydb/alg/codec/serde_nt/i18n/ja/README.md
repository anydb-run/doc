# serde_nt

[NestedText](https://nestedtext.org) は設定ファイルと人手編集テキスト向け。

[serde](https://serde.rs) エコシステムとの連携では、中間ツリーを構築してから変換するとヒープ割り当てとコピーのオーバーヘッドが増える。

`serde_nt` は [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) を基に、ストリーム形式の逆シリアル化とシリアル化を提供します。

日列化はゼロコピー借用 `&str` と `Cow<str>` をサポートし、リーフ値を文字列から数値・ブール値・文字・列挙型にマッピングする。

## 使用

デモコードは [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) を参照してください。

実行コマンド：`cargo run -p serde_nt --example conf`

```rust
//! NestedText を構造体に日列化し、テキストに直列化する

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## インターフェース

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

単パス・ストリーミングで NestedText テキストを `T` に日列化。中間ツリーを構築せず、`&str` や `Cow<'_, str>` を直接借用可能。

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

解析済みの `nt_syntax::Value` 値ツリーから `T` に日列化。

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

単パス・ストリーミングで NestedText テキストに直列化。中間 `Value` ツリーを割り当てず、出力末尾に改行を付与。

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` を所有権付き `nt_syntax::Value<'static>` に直列化。

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` 値ツリーをテキストに書き戻す。整形ルールは `to_string` と同一。

### Error と Result

`Error` は `Syntax(nt_syntax::SyntaxError)` と `Msg(String)` を含み、`Error::msg` でセマンティックエラーを構築可能。

`Result<T>` は `Result<T, Error>` のエイリアス。

## 型マッピング

- 文字列はそのままマッピング；数値・ブール値（`true`/`yes` と `false`/`no`、大小文字を区別しない）・`char`・`FromStr` 型は文字列として解析
- `Option<T>`：空値は `None`、非空値は `Some` に対応
- リスト・タプル・マップ・構造体は NestedText のリストと辞書に対応
- 列挙型は文字列または単一キー辞書に対応し、ユニットバリアントとデータ付きバリアントをサポート
- `#[serde(untagged)]` と `#[serde(borrow)]` をサポート；借用日列化はゼロコピー

## 書き戻し規則

- 縮込みは固定 2 スペース；改行や前後空白を含む文字列は `>` マルチラインブロックとして記述
- 1 行で記述できないキー（`: `・前後空白・改行を含む、または構文誘導符で始まるもの）は `: ` マルチラインキーとして書き換え
- 空リストは `[]`、空辞書は `{}`、空文字列は `key:` として記述
- `\r\n` と単独 `\r` は `\n` に統一

## エラー

NestedText にスキーマ制約はなく、構文エラーは行単位で報告される。

テキストと公式実装は `invalid indentation.`、`duplicate key: name.`、`expected ‘:’, found ‘}’.` のように一字一句一致させます。

`from_str` と `from_value` の型不一致は `Error::Msg` に分類され、行番号は付かない。

## パフォーマンス

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) による実測：200 個のネストされた辞書、`aarch64`、`--profile bench` の条件下での各操作の所要時間とヒープ割り当て回数。

| 操作                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | アロケーション回数 |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| 構文チェック           | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849        |
| 値ツリーへのパース     | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849      |
| デシリアライズ（所有） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| デシリアライズ（借用） | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| シリアライズ           | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## 制限

- バイト配列をサポートしない。NestedText にはバイナリ型が存在しない
- 辞書のキーは文字列に直列化必須。リストや辞書をキーに使用するとエラーとなる

整合性テストは公式テストセットの 148 件のユースケースをカバー。正当なドキュメントを書き戻した後に再パースしても値ツリーは不変。

エラーメッセージと行番号の逐字比較は `nt_syntax` のテストを参照。
