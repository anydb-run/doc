# myers_dist

`no_std` 対応の Myers ビット並列編集距離および Ukkonen 帯状重み付き Levenshtein 距離ライブラリ。[fearless_simd](https://crates.io/crates/fearless_simd) ベースの共有接頭辞・接尾辞除去を内蔵。

単位コストのシナリオでは Myers のビット並列パスを、非負のカスタム重みおよび閾値打ち切りのシナリオでは Ukkonen の非対称帯状動的計画法を使用。セマンティクスは PostgreSQL の `levenshtein` および `levenshtein_less_equal` と一致。

## パフォーマンス評価

評価環境は Apple M2 Max。`bench` 設定ファイル（フルリンク時に最適化を有効）で実測し、全パスの検証指紋が一致。

- ASCII 長さ 16：Myers 63.12 ns、スカラー動的計画法 250.68 ns（3.97 倍高速化）
- ASCII 長さ 64：Myers 277.41 ns、スカラー動的計画法 3581.13 ns（12.91 倍高速化）
- ASCII 長さ 128：Myers 857.79 ns、スカラー動的計画法 18604.90 ns（21.69 倍高速化）
- ASCII 長さ 255：Myers 2176.60 ns、スカラー動的計画法 69448.55 ns（31.91 倍高速化）
- Unicode 長さ 16：文字スライス 80.02 ns、文字列 122.71 ns、スカラー動的計画法 337.07 ns（4.21 倍高速化）
- Unicode 長さ 64：文字スライス 369.12 ns、文字列 650.58 ns、スカラー動的計画法 4393.22 ns（11.90 倍高速化）
- Unicode 長さ 128：文字スライス 1620.96 ns、文字列 1163.87 ns、スカラー動的計画法 18795.30 ns（11.60 倍高速化）
- Unicode 長さ 255：文字スライス 3309.11 ns、文字列 4949.59 ns、スカラー動的計画法 72872.69 ns（22.02 倍高速化）
- 共有接頭辞 256 バイト（位置 240 で不一致）：ベクトルパス 6.69 ns、スカラーパス 95.93 ns（14.33 倍高速化）

## 機能

- 共有接頭辞と共有接尾辞を SIMD で先行除去し、UTF-8 文字列は文字境界で収束させることでコア計算の長さを短縮
- 単位コストでは Myers ビット並列アルゴリズムを使用：短い入力は単一語パス、中程度入力はスタック上の複数語ブロック、超长入力は `alloc` 有効時にヒープ割当へフォールバック
- 任意の非負な挿入・削除・置換重みと閾値打ち切りに対応。実際の対角線オフセットに基づき帯域幅を制約し、ゼロコストおよび非対称重みを正しく処理
- 完全なセーフ Rust 実装で `unsafe` はゼロ。`alloc` を無効にしてもスタック容量内であれば割り当てなしで実行可能

## 使用例

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // 単位コストのバイト編集距離（Myers ビット並列）。
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD による共有接頭辞・接尾辞の長さ。
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 文字列の Unicode 編集距離。
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL のセマンティクスに合わせた重み付き Levenshtein 距離。
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // 負の重みを拒否。
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## インターフェース説明

- `Cost`：非負の操作重みを表す構造体。`ins`、`del`、`sub` フィールドおよび `UNIT`、`new`、`try_new`、`is_unit` を含む
- `Error`：エラー列挙型。`NegativeCost`、`InputTooLong`、`Overflow` をカバーし、`Display` と `core::error::Error` を実装
- `edit_bytes`：単位コストのバイトスライス編集距離（`alloc` 機能の有効化が必要）
- `try_edit_bytes`、`try_edit_chars`、`try_edit_str`：エラーを返す可能性のある単位コスト編集距離。割り当てなしの `no_std` 呼び出しに対応
- `try_distance_bytes`、`try_distance_chars`、`try_distance_str`：任意の非負重みにおける正確な重み付き編集距離
- `try_distance_bytes_less_equal`、`try_distance_chars_less_equal`、`try_distance_str_less_equal`：閾値打ち切り付きの重み付き編集距離。`min(distance, max_d + 1)` を返す
- `common_prefix_len`、`common_suffix_len`：ベクトル命令に基づき最長の共有バイト接頭辞・接尾辞の長さを計算
