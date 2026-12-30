# phonetic_code

外部依存ゼロの `no_std` クラシック発音符号化アルゴリズムライブラリ。ルールと出力順序は PostgreSQL `contrib/fuzzystrmatch` に全面的に準拠し、Soundex、シングルメタフォーン、ダブルメタフォーン、Daitch-Mokotoff 6文字発音コードを含む。

- [特性](#特性)
- [使用例](#使用例)
- [インターフェース説明](#インターフェース説明)

## 特性

- 外部依存ゼロ、`unsafe` コードゼロ、`core` と `alloc` のみで動作
- `soundex` は4バイトのコードを返す。ASCII 文字が一切ない場合は4つのゼロバイトを返し、PostgreSQL と同じ挙動をする
- `soundex_difference` は2つの Soundex コードの位置ごとの一致数をカウントする（`0..=4`）
- `metaphone` は入力と出力の255バイト上限を厳密に検証し、`PhoneticErr` でエラーを返す
- `double_metaphone` は UTF-8 キャラクターで `Ç`/`ç` と `Ñ`/`ñ` をデコードし、非ラテン文字先頭バイトの衝突を解消し、4バイトのプライマリーコードと異なる場合のオプション代替コードを返す
- `daitch_mokotoff` は先頭バイトに基づくバケット化ルールでスライスし、PostgreSQL のツリー走査順序で6文字発音コードをすべて出力する

## 使用例

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // 4バイトの Soundex コードと位置ごとの類似度を計算する。
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // シングルメタフォーンを計算し、255バイト制限とゼロ出力でない条件を検証する。
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // ダブルメタフォーンのプライマリーコード、オプション代替コード、および UTF-8 正規化の効果を計算する。
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL の順序で6文字 Daitch-Mokotoff 発音コードを出力する。
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## インターフェース説明

- `soundex(input: &str) -> [u8; 4]`：4バイトの Soundex コードを生成する（ASCII 文字がない場合は `[0; 4]` を返す）
- `soundex_difference(left: &str, right: &str) -> u8`：2つの Soundex コードの一致する位置数を計算する（`0..=4`）
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：シングルメタフォーンを生成し、入力と出力を255バイト以内に制限する
- `double_metaphone(input: &str) -> (String, Option<String>)`：4バイトのプライマリーコードと、異なる場合のオプション代替コードを生成する
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL の順序で6文字 Daitch-Mokotoff 発音コードをすべて生成する
- `PhoneticErr`：エラー列挙型。`InputTooLong`、`OutputTooLong`、`ZeroOutputLen` を含み、`Display` と `core::error::Error` を実装する
