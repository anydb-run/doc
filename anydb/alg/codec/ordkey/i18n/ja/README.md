# ordkey

ストレージエンジン、インデックス層、オブジェクトメタデータ向けの順序保持全単射タプルキーエンコードライブラリ。`no_std` と純粋な安全 Rust をサポートし、[fearless_simd](https://crates.io/crates/fearless_simd) を用いてゼロバイトスキャンとビット反転を高速化する。

単射性、無接頭辞性、厳密な順序保持同型を満たす。任意のタプル連結を一意かつ可逆的にデコードでき、ヒューリスティックな区切り文字や切り捨て推測は含まれない。

## 機能

- 固定幅数値の全順序マッピング：符号なし整数、符号ビット反転付き符号付き整数、IEEE-754 全順序浮動小数点数、ブール値をカバー。ビット反転による厳密な降順バリアントもサポート
- 可変長バイトのゼロエスケープエンコード：昇順では `0x00` を `0x00 0xFF` にエスケープし `0x00 0x00` で終端する。ゼロバイトを含まない通常入力では 2 バイトのオーバーヘッドのみ増加し、降順はその厳密なビット反転補数
- 正確な接頭辞上限：`prefix_end` と `bytes_prefix_bounds` が最小の相互排他上限を計算する。すべて `0xFF` の入力は明示的に `None` を返し、サイレントなラップアラウンドを回避
- 厳密な仕様に準拠したデコード：`KeyCursor` とバイトデコーダは切り捨て、不正なエスケープ、不正なブール値、末尾のダストバイトを拒否
- `unsafe` を一切使用しない実装で、`no_std` かつ `alloc` ありの環境で動作

## 使用例

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // 複合オブジェクトのバージョンタプルをエンコード：(ドメインラベル, バケット番号, オブジェクトキー, 降順タイムスタンプ)。
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // 正確な半開プレフィックス区間を計算し、セパレータ折りたたみによるスキップスキャンをサポート。
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## インターフェース説明

- `KeyEncoder`：連鎖的タプルエンコーダ。基本型の昇順・降順バリアント、終端バイト列、および非終端プレフィックスの書き込みに対応
- `KeySink`：エンコーダ出力の抽象化。デフォルト実装は `Vec<u8>`
- `KeyCursor`：ゼロコピーの順次デコーダ。`finish` は末尾の残留バイトがないことを厳密に検証
- `encode_bytes`、`encode_bytes_prefix`、`encode_bytes_desc`、`encode_bytes_desc_prefix`、`decode_bytes`、`decode_bytes_desc`：独立バイトフィールドのエンコード・デコード関数
- `prefix_end`、`prefix_end_into`、`prefix_end_in_place`、`next_key`、`bytes_prefix_bounds`：正確な半開プレフィックス上限、インプレースインクリメント、直接後継および区間計算関数
- `encode_*_arr`、`encode_*_desc_arr`、`decode_*_arr`、`decode_*_desc_arr`：固定長スタック配列の割り当てなしエンコード・デコード関数
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`：ベクトル化バイトスキャンとビット反転の補助関数
- `Error`：エンコード・デコードのエラー列挙型。`Display` と `core::error::Error` を実装
