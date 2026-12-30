# vacuum_filter

動的 Vacuum Filter。高負荷の書き込み・クエリ・削除に対応し、`no_std` 環境およびポータブルなベクトライズ用途を想定している。

Wang & Zhou（VLDB）の Alternate Range アドレスリングと対称的対合写像に基づき、局所性を維持しつつ高いスロット利用率を実現する。エビクションチェーンの上限超過時は逆順で全置換をロールバックし `Error::Full` を返すことで、書き込まれたキーの損失を防止する。

`Vf8` と `Vf16` の異なるフィンガープリント幅を提供。いずれも `unsafe` を一切含まないベクタースロットマッチングコアを内蔵しており、`no_std` 環境ではターゲットプラットフォームのベースラインバックエンドを自動使用する。

${ ./bench.md }

## 使い方

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // キーを 1 件削除し、残りの書き込まれたキーはアクセス可能のまま維持される。
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // バルククエリでは事前ハッシュ値を再利用し、インターリーブドベクトルマッチングを採用する。
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 は偽陽性率を低減し、インターフェースは Vf8 と対称性を保つ。
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## インターフェース

`Vf8` と `Vf16` は対称的なメソッドセットを公開する：

- `with_capacity(item_n)`：目標容量に応じてバケット配列を割り当て、容量が空または極端に小さい場合の境界を自動処理する。
- `insert_hash(hash)` / `insert_key(key)`：事前ハッシュ値または生キーを書き込み。エビクション上限超過時は完全なロールバックを実行し `Error::Full` を返す。
- `contains_hash(hash)` / `contains_key(key)`：プライマリバケットとスペアバケットのフィンガープリントスロットを並行マッチングする。
- `contains_batch(hash_li, out)`：入力と出力スライスの共通プレフィックスに基づきバルククエリを実行する。
- `delete_hash(hash)` / `delete_key(key)`：マッチしたフィンガープリントのコピーを 1 つ削除し、削除に成功したかを返す。
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`：現在の状態とフィンガープリントのストレージオーバーヘッドを読み取る。
- `clear()`：全スロットをクリアし、割り当て済みメモリは保持する。

## エラータイプ

- `Error::Full`：エビクション上限に到達し、さらに挿入できない状態。全ロールバックが完了済み。
- `Error::CapacityOverflow`：容量の計算がアドレス可能メモリ範囲を超えた。

## フィーチャーと依存関係

デフォルトで `std` フィーチャーが有効になっており、ランタイムのベクトル命令ディスパッチを有効化する。デフォルトフィーチャーを無効にすると `alloc` のみ依存する。

- [ihash](https://crates.io/crates/ihash)：生キーのハッシュ計算。
- [fearless_simd](https://crates.io/crates/fearless_simd)：安全なポータブルベクトルマッチング。
