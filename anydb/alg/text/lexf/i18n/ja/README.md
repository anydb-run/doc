# lexf

全文検索で、ユーザーが `cut` を検索すると `cutting` にヒットし、`数据库` を検索すると `數據庫` にヒットし、`1000.5` を検索すると `1,000.50` にヒットすることを期待する。

`lexf` は分かち書き後の各語を複数の検索形態に展開する：まず正規化された原形を提示し、次に語根と変形を提示する。

インデックス作成とクエリで同じ規則セットを展開し、両端が自然にアラインするため、屈折・簡体/繁体・記述フォーマットを跨いでもリコール可能。

規則はすべてアルゴリズムと組み込みコードテーブルに基づき、辞書やモデルを読み込まず、外部依存がなく、`unsafe` を含まない。

設計上、[mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) の `CutMode::Search` による分割結果と組み合わせて使用し、出力は PostgreSQL 互換の全文インデックスに直接書き込むことができます。

## 使用

```rust
//! 検索語を正規化形態と語幹に展開

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // インデックス側：各語に原形および語根、変形を提示
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("數據庫", cfg), ["數據庫", "数据库"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // クエリ側：接頭辞検索と完全フレーズは語幹を抽出しない
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut と連携：テキスト全体で一度言語を検出し、すべての語が同じバッファグループを再利用
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

出力：

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## 展開規則

すべての語はまず一般的な正規化を行う：小文字化、全角文字を半角化、各文字の十進数値を ASCII 数字に変換、カーリ括弧・各種ハイフン・空白を統一、合成付加文字を除去。

その後、語中に出現する文字に応じて分けて処理する：

| 文字 | 正規化 | 語幹 |
|---|---|---|
| ラテン文字 | 発音記号を除去（`café` → `cafe`）；ドイツ語の二重文字（`häuser` → `haeuser`）；ハイフン付きの二部語を結合（`e-mail` → `email`） | 英語は Snowball Porter2 で語形復元（`studies` → `study`）；独・仏・西・ポルトガル・伊・蘭・スウェーデン・トルコは簡略化 Snowball 規則を使用 |
| 漢字 | 繁体を簡体へ変換（OpenCC コードテーブル） | なし |
| 日文かな | 半角カタカナを全角化、カタカナをひらがなへ変換 | 敬体と活用語尾を除去（`ます`、`ました` など） |
| ハングル | なし | 助詞と語尾を除去（`를`、`에서` など） |
| キリル文字 | `ё` → `е` | Snowball ロシア語 |
| アラビア文字 | 母音記号を除去、alef・taa marbuta などの変体を統一 | Light10 前後接辞剥離 |
| ギリシャ文字 | アクセント記号を除去、`ς` → `σ` | 一般的な屈折接尾辞 |

数字と文字数字混合の語は個別に処理：

- 純数字：桁区切りカンマを除去（カンマ以降がすべて 3 桁単位の場合のみ、`3,14` は影響を受けない）、小数末尾の 0 を除去。
- 文字数字混合（`gpt-4o`、`v1.2.0`）：正規化のみ、語幹を抽出しない。

ハイフン付きラテン語は語幹を抽出しない。

## インターフェース

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

1 つの語を展開し、各形態を取得するたびに `emit` を 1 回呼び出す。

出力順序は固定：正規化原形が先、次に正規化変形、最後に語幹。

出力は重複排除済み、空の形態は出力しない、最大 `cfg.max_form` 個まで出力。

前後の空白は無視され、空白語は形態を出力しない。

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each` の便利版、結果を `Vec<String>` に収集。

各呼び出しで新しいバッファを作成、一括処理には `expand_each` を使用。

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`：言語ヒント、デフォルトは `LangHint::Auto`。漢字・かな・ハングルなどは文字自体で処理方法が決まり、このフィールドは主にラテン文字の語でどの言語の語幹規則を使うかを決定する。
- `max_form`：各語の最大出力形態数、デフォルトは `DEFAULT_MAX_FORM`（6）。0 の場合は出力しない。
- `mode`：展開深度、デフォルトは `Mode::NormAndStem`。

`lang` が `Auto` の場合、ラテン文字の語は自身の発音記号で語ごとに言語を判定し、発音記号がない場合は英語として処理。

`lang` が中国語・日本語などの非ラテン言語に指定されている場合、その中のラテン文字の語は英語として処理。

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`：正規化のみ。接頭辞検索（例：`'cutin':*`）と完全フレーズに使用し、語幹で接頭辞が変わるのを防ぐ。
- `NormAndStem`：正規化＋語幹。インデックス作成と通常クエリに使用。

### Scratch

```rust
pub struct Scratch
```

再利用可能な作業バッファ。

ループの中で同じ `Scratch` を繰り返し渡すことで、各語の処理時にヒープメモリを割当しなくなる。

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

言語ヒント。

`LangHint::from_code` は ISO コードまたは PostgreSQL 全文検索設定名を受け取り、大小区別なし、例：`"de"`、`"German"`；認識できない場合は `None` を返す。

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

テキストの主要言語を検出、文書全体で一度検出してから結果を `LexConfig::lang` に埋め込むのに適している。

非ラテン文字は文字の所属する Unicode ブロックでカウントし、最多を採用。かなの割合が十分に大きい場合、同じ段落の漢字は日本語にカウント。

ラテン文字は言語固有の発音記号と Snowball 停止語リストの各言語固有の機能語でスコア付け。

支持される文字に含まれない文字がある場合は `LangHint::Other` を返し、ラテン文字で区別できない場合は `LangHint::En` を返す。
