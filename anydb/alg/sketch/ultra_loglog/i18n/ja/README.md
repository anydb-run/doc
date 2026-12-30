# ultra_loglog

`no_std` と `alloc` に対応する UltraLogLog カルディナリティ推定ライブラリ。Otmar Ertl が VLDB 2024 で提案した 8 ビットレジスタエンコーディングと閉形式 FGRA 推定器を実装する。

[fearless_simd](https://crates.io/crates/fearless_simd) によるレジスタマージのベクトル化加速、[libm](https://crates.io/crates/libm) による標準ライブラリ非依存の数学計算、[ihash](https://crates.io/crates/ihash) によるデフォルトバイトハッシュを提供。

## 性能ベンチマーク

Apple Silicon のリリースビルド環境で実行したベンチマークの測定結果を以下に示す。

マージスループット（ベクトル化版とスカラー参照実装の比較）：

- `p=10`（1024 バイトレジスタ）：ベクトル化 `91.5 ns`（`11.19 GB/s`）、スカラー `941.9 ns`、高速化 `10.30x`
- `p=12`（4096 バイトレジスタ）：ベクトル化 `370.9 ns`（`11.04 GB/s`）、スカラー `4150.9 ns`、高速化 `11.19x`
- `p=14`（16384 バイトレジスタ）：ベクトル化 `1488.4 ns`（`11.01 GB/s`）、スカラー `26190.1 ns`、高速化 `17.60x`

単一挿入と 4 路アンロールのバッチ挿入スループット（64 ビット乱数ハッシュ 100 万件）：

- `p=10`：単一 `1.75 ns/op`（`570.5 M/s`）、バッチ `1.59 ns/op`（`630.5 M/s`）
- `p=12`：単一 `2.32 ns/op`（`431.2 M/s`）、バッチ `2.16 ns/op`（`463.4 M/s`）
- `p=14`：単一 `3.79 ns/op`（`263.6 M/s`）、バッチ `3.44 ns/op`（`290.7 M/s`）

精度評価（カルディナリティ `100000`、256 回の独立試行）：

- `p=10`（メモリ 1024 バイト）：平均偏差 `-0.034%`、測定相対標準誤差 `2.304%`、理論値 `2.444%`、同メモリ HyperLogLog の理論値 `3.250%`
- `p=12`（メモリ 4096 バイト）：平均偏差 `-0.162%`、測定相対標準誤差 `1.200%`、理論値 `1.222%`、同メモリ HyperLogLog の理論値 `1.625%`

## 特徴

- 精度パラメータの範囲は `4..=20` に限定。範囲外または精度ミスマッチ時はエラーを明示的に返す
- 1 バイトレジスタは `(k << 2) | h` でエンコードし、`0` を空きスロット、上位 6 ビットにプライマリランク、下位 2 ビットにセカンダリ履歴ビットを記録
- 挿入とマージは同一のレジスタ遷移ルールを共用し、可交換律・結合律・冪等律を満たす
- マージカーネルは分岐なしベクトル命令で実装し、スカラー参照実装とバイト単位で等価
- マジックナンバー、バージョン、予約フィールド、レジスタ有効性検証を備えたシリアライズ形式を内蔵し、ゼロコピー借用ビューによる直接推定をサポート
- 完全な safe Rust 実装、`unsafe` 不使用

## 使用例

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // 2 つの独立スケッチに重複のあるキー集合を書き込む。
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // ベクトル化レジスタマージを使用。
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // シリアライズし、ゼロコピー借用ビューで検証・読み出し。
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## インターフェース説明

- `MIN_PRECISION`、`MAX_PRECISION`、`HEADER_LEN`：精度の境界値とシリアライズヘッダ長の定数
- `UltraLogLog`：可変カルディナリティ推定スケッチ。`new`、`add_hash`、`add_key`、`add_hash_batch`、`merge`、`estimate`、`precision`、`len`、`is_empty`、`clear`、`as_bytes`、`to_bytes`、`from_bytes`、`as_ref` を提供
- `UltraLogLogRef`：シリアライズバイトに基づくゼロコピーの読み取り専用ビュー。`from_bytes`、`precision`、`estimate`、`as_bytes`、`is_empty` を提供
- `merge_bytes`：ベクトル命令に基づくインプレースのレジスタバイトマージ関数
- `merge_bytes_scalar`、`merge_reg_scalar`：スカラー参照マージ関数。等価検証と比較評価に使用
- `Error`：パラメータ検証、マージ、シリアライズ復元の失敗時に返されるエラー列挙型。`Display` と `core::error::Error` を実装
