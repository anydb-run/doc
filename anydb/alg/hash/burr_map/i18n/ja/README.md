# burr_map

静的な読み取り専用キー・値マッピング向けの Bumped Ribbon Retrieval（BuRR）実装。任意ビット幅の値保存（1～64ビット）、情報理論的下限に近いストレージオーバーヘッド、アライメント要件のないゼロコピービュー、`fearless_simd` ベースの帯状 GF(2) ベクトル化ドット積クエリに対応する。

${ ./bench.md }

## 特徴

- `no_std` + `alloc` のみの純粋実装、`unsafe` コード不使用
- 多層帯状線形システムとバケットオーバーフロー閾値（bump threshold）を使用し、末尾エントリは順序付けられた正確なフォールバック領域に格納され、一意キー集合の構築が保証される
- 書き込まれる値はビット幅マスクで自動的に切り捨てられ、登録されていないキーのクエリ時は同ビット幅の任意の値が返される
- 厳密なバージョン番号付きシリアライズ形式で、デコード時にマジックナンバー・バージョン・ビット幅・レイアウト・パディングビット・末尾冗長部分を完全検証し、任意アライメントのバイトスライスからのゼロコピー借用をサポート
- 一般的なバイトアライメントのビット幅（8・16・32・64ビット）向けに分岐なし SIMD ドット積と4ウェイ・インターリーブバッチクエリを提供し、`no_std` 環境ではコンパイル時基準のベクトルレベルにフォールバック

## 使用例

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 8ビットの値幅で静的な読み取り専用マッピングを構築
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // シリアライズ後、ゼロコピーでビューを借用して直接クエリ
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## インターフェース説明

### BurrMap

- `from_pairs`：事前ハッシュ化された `(hash, val)` ペアからマッピングを構築し、重複ハッシュと範囲外ビット幅を拒否
- `from_key_vals`：`ihash::hash64` でバイトキーをハッシュ化してからマッピングを構築
- `get_hash` / `get_key`：単一キークエリ
- `get_batch`：バッチハッシュクエリ、入力と出力スライスの共通接頭辞を記述
- `len` / `is_empty` / `bits`：キー数、空かどうか、値ビット幅を返す
- `bytes` / `overhead_ratio`：完全なシリアライズバイト数と理想下限に対する追加スペース比率を返す
- `to_bytes` / `from_bytes`：厳密検証を行うバイナリ形式のエンコードとデコード
- `as_ref`：ゼロコピービュー `BurrMapRef` として借用

### BurrMapRef

- `from_bytes`：ヒープ割り当てなしでバイトスライスを検証・借用、アライメント要件なし
- `get_hash` / `get_key` / `get_batch`：`BurrMap` と同一のクエリインターフェース
- `len` / `is_empty` / `bits`：キー数、空かどうか、値ビット幅を返す

### Error

- `DuplicateKey`：入力に重複キーハッシュが存在
- `InvalidBits`：値ビット幅が `1..=64` の範囲外
- `InvalidFormat`：マジックナンバー・バージョン・予約フラグ・パディングビット・末尾バイトが無効
- `Truncated`：入力バッファが途中で終了
- `InvalidLayout`：ヘッダー・層パラメータ・フォールバック領域の制約が破損

## 関連依存

- [ihash](https://crates.io/crates/ihash)：決定論的・高速な64ビット非暗号ハッシュ
- [fearless_simd](https://crates.io/crates/fearless_simd)：`unsafe` 零使用のクロスプラットフォーム SIMD 抽象化
