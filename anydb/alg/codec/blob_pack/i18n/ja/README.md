# blob_pack

大量の小ファイルオブジェクトストレージおよびキーバリューストリーム向けイミュータブルパックボリュームライブラリ。安全 Rust による純粋な実装で `no_std` に対応。[ptr_mph](https://crates.io/crates/ptr_mph) と [eliasfano](https://crates.io/crates/eliasfano) を組み合わせコンパクトな末尾インデックスを構築し、二重 CRC32C により単一範囲リードの完全性とゼロ偽陽性を保証する。

数万の小ファイルをアライン境界で結合しリードオンリーパークボリュームとして格納することで、基盤ファイルシステム上の膨大な inode オーバーヘッドを解消し、完全にステートレスなスペース増幅回収用のボリューム選択プランナーを提供する。

## 特徴

- アライン追加書き込み：`PackBuilder` は 64 バイトから 64 KiB までの 2 の累乗アラインに対応し、各レコードに番号・長さ・CRC32C 検証ヘッダーをカプセル化
- コンパクトな末尾インデックス：[ptr_mph](https://crates.io/crates/ptr_mph) の最小完全ハッシュと [eliasfano](https://crates.io/crates/eliasfano) の単調オフセットエンコーディングを再利用し、48 バイトの `PackTrailer` と二重 slicing-by-8 CRC32C 検証を組み合わせ
- 単一範囲リードのゼロ偽陽性：`PackIndexRef::locate` とベクトル化バッチインターフェース `locate_batch` が定数時間で候補範囲リード区間を返却し、`decode_needle_record` が番号・長さ・CRC32C を厳密に検証。存在しないキーに対して偽陽性は返されない
- ゼロコピー全ボリュームビュー：`PackView` が番号による読み取りとシーケンシャル検証イテレータを提供
- 決定論的リサイクルプランニング：`CompactionPicker` が I/O バジェット内で、サバイバル率昇順・回収可能バイト降順・ボリューム番号昇順の順にボリュームを選択
- `unsafe` 一切なしの実装。`no_std` + `alloc` に対応

## 使用例

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 バイトアラインで小オブジェクトをパックする。
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // メモリゼロコピー全ボリュームビューでクエリ。
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // 末尾ブロックとインデックスでリモートの単一範囲リードをシミュレート。
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // リサイクル・圧縮対象のパックボリュームを決定論的に選択。
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## インターフェース説明

- `PackBuilder`：小オブジェクトを追加し、本文・末尾インデックス・末尾ブロックを含むイミュータブルバイト列を生成
- `PackTrailer`：48 バイト固定末尾ブロックの符号化・復号。マジックナンバー・バージョン・予約ビット・アラインメント・CRC32C を検証
- `PackIndexRef`：末尾ブロックと末尾インデックスのみを参照するゼロコピービュー。`locate` と `span_at_phys` を提供
- `PackView` と `PackIter`：完全なパックボリュームのゼロコピービューとシーケンシャル検証イテレータ
- `decode_needle_record`：単一のリモート範囲リードで返された番号・長さ・CRC32C を検証
- `CompactionPicker`、`CompactionPolicy` と `PackStat`：ステートレスなリサイクルボリューム選択プランナー
- `Error`：ビルド・パース・検証エラーの列挙型。`Display` と `core::error::Error` を実装
