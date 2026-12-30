# nt_syntax

[NestedText](https://nestedtext.org) を解析する際、字句分割、インデント検証、値ツリー構築を複数回のスキャンに分けると、ヒープ割り当てとコピーが何度も発生する。

`nt_syntax` は単一パス走査内で構文検証、ゼロコピー値ツリー解析、行単位のストリーミング走査、国際化サブセット抽出を完了する。

単一行のキーと値はいずれも入力スライスを直接借用する。

上位層の [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)、[`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) および [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) は、いずれもこの構文層に基づいています。

## 使用

デモコードは [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) を参照してください。

実行コマンド：`cargo run -p nt_syntax --example parse`

```rust
//! NestedText を検証・解析し、行番号付きの i18n サブセットツリーを抽出する

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("空でないドキュメント");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## インターフェース

### check

`pub fn check(src: &str) -> Result<()>`

単一パスで構文を検証し、さらに行中の裸の CR を拒否して、行方向の書き戻しのずれを防ぐ。

構文エラーはサブセット制限のエラーより優先され、入力が非準拠の場合に裸の CR 制限として誤報されることはない。

### validate

`pub fn validate(src: &str) -> Result<()>`

ドキュメントの構文のみを検証し、コンテナを構築せず、複数行文字列の結合も行わない。

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

ドキュメントを `Value` に解析する；空のドキュメント、またはコメントと空行のみを含む入力は `None` を返す。

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

国際化サブセットツリーを解析し、1 から始まる行番号を持つ `Entry` のリストを返す。

ルート辞書、ネストした辞書、単一行または複数行の文字列、および純粋な文字列リストをサポートする。

サブセットを超える記法（トップレベルが辞書でない、インライン集合、複数行キー、リストのネスト、行中の裸の CR）は、まず構文検証を最後まで実行する。

その後で `SyntaxError::Unsupported` を報告する。

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

まず `check` を実行し、次に翻訳可能な値の区間を走査して、バイト範囲、インデント、行構造、テキストを返す。空の値は項目を生成しない。

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

単一行の `[...]` または `{...}` のインライン集合をゼロコピーで `Value` に解析する。

### line_iter と Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

空でなくコメントでもない `Line` をストリーミングで生成する：

- `line_no`：行番号
- `start` / `end` / `after`：現在行の開始・終了オフセットと次の行の開始バイトオフセット
- `depth` / `rest`：インデントのスペース数とインデントを除いた本文

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`、`as_str`、`as_list`、`as_dict`、`into_owned` メソッドを提供する。

### Entry と Node

`Entry<'a>` は辞書キー `key`、行番号 `line_no`、値ノード `node` を保持する。

`Node<'a>` は `Str(Cow<'a, str>)`、`List(Vec<(u32, Cow<'a, str>)>)`、`Dict(Vec<Entry<'a>>)` を区別する。

### Item と Kind

`Item<'a>` はバイト範囲 `span`、インデントのスペース数 `indent`、行構造 `kind`、テキスト `text` を保持する。

`Kind<'a>` は `Block`（`>` 複数行ブロック）、`List`（`-` リスト項目）、`Dict(&'a str)`（コロン付き辞書ラベル）を区別する。

### render_inline、render_block と push_indent

書き戻しプリミティブ：

- `render_inline(out, indent, tag, text)`：単一行のラベルと値を書き出す；`text` に改行が含まれる場合、またはリスト項目が `key: val` の形をしている場合は `>` ブロックに変換する
- `render_block(out, indent, text)`：複数行 `>` ブロックとして書き出し、`\r\n` と `\r` を `\n` に統一する
- `push_indent(out, indent)`：先頭のインデントスペースをまとめて書き込む

### SyntaxError と Result

`SyntaxError` は構文エラー `Line { line_no, msg }` とサブセット制限 `Unsupported { line_no, msg }` に分かれる。

`line`、`unsupported`、`is_unsupported`、`dup_key` メソッドを提供する。

`Result<T>` は `Result<T, SyntaxError>` の別名である。

## セマンティクス

- 状態機械は単一パスの走査で行分類、インデント検証、重複キー検査、ツリー構築を完了する；`validate` は同じ状態機械を通るがコンテナを割り当てない
- 単一行のキーと単一行の値は入力スライスを借用し、複数行 `>` ブロックを結合するときのみ文字列を割り当てる
- 公式 NestedText テストセットの 148 ケースはすべて通過；66 個の UTF-8 ケースは文案と行番号を逐一比較し、残り 2 個の非 UTF-8 ケースはデコード層で拒否される
- ネスト深度の上限は 256 で、超えるとエラーを返し、呼び出しスレッドのスタックをオーバーフローさせない
- 空行とコメントを除いた後、同じインデントの隣接する `>` 行は 1 つの値に結合される；`scan` の `span` は複数行ブロック全体をカバーする
- 拡張として `- <key>: <value>` のリストインラインマッピングをサポートする（キーは ASCII 英字、数字、`_`/`-`/`.` に限る）；`parse_tree` と `scan` はこの記法を拒否する
