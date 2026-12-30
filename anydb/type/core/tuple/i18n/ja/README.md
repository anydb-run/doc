# anydb_tuple

PostgreSQL の値と TiKV 9 のストレージ形式（行形式 v2、Comparable Datum、`VectorFloat32`、および相対ロジックキー）の間のエンコード/デコード層。

ローカル実行エンジン、TiKV 行ストレージ、Coprocessor DAG はすべてこの層を共有し、書き込みと読み出しのバイトレベルでの一貫性を保証します。キーは常に相対ロジックキーであり、`x{keyspace}` プレフィックスは `kv/tikv` によってのみ注入または除去されます。

## 使用方法

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行値はコンパクトな v2 ペイロードを使用します。NULL 列は列 ID のみを記録します。
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // 距離カーネルは f32 で累積し、TiKV と一致します。
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum：符号ビットを反転；浮動小数点の NaN は正の無限大より上位にソートされるように正規化されます。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## インターフェース

### Row Format v2

- `RowColumn`：列の ID とコンパクトなペイロード。`None` は NULL を表します。
- `encode_row`：小規模な行は `u8`/`u16_le` を使用します。列 ID が 255 を超えるか、ペイロードが 65535 バイトを超える場合は、自動的に大規模行形式 `u32_le` に切り替わります。
- `encode_row_with_checksum_stream`：列 ID の昇順に正規化された列値をストリーミング CRC32 に書き込み、5 バイトまたは 9 バイトのトレーラーを追加します。中間バッファは一切割り当てません。
- `RowV2`：解析後、列 ID で二分探索を行います。`get` と `is_null` は他の列をデシリアライズしません。`verify_checksum_stream` はストリーミング方式でチェックサムを再計算し、トレーラーのチェックサムと比較します。

### Comparable Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：それぞれ比較可能なキーエンコードとコンパクトな値エンコードを生成します。`encode_key_li` は複数の値を連続してエンコードできます。
- 比較可能なキーエンコードは、まず `-0.0` を `+0.0` に正規化し、次にすべての NaN（負の NaN を含む）を標準的な正の NaN に正規化し、最後に符号ビットを反転させます。これにより、NaN は正の無限大より大きく、自身と等しくなります。値エンコードは `-0.0` の符号と元の NaN ペイロードを保持し、TiKV とのバイト単位での一致を保証します。
- `COMPACT_BYTES` 内の長さは、TiKV の符号付きジグザグ可変長整数を使用し、符号なし可変長整数は使用しません。

### ベクトル

- `VectorFloat32` / `VectorFloat32Ref`：`u32_le` の次元の後に連続する `f32_le` 値が続く構成です。空のベクトルは `[0, 0, 0, 0]` となります。
- 構築時およびデコード時に、NaN および正/負の無限大を厳格に拒否します。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：TiKV と一致し、`f32` で累積します。
- `l2_norm`：pgvector と一致し、`f64` で累積します。
- `cosine_distance`：ゼロベクトルには `NaN` を返します。

### 論理キー

- `encode_i64` / `decode_i64`：ビッグエンディアンの整数で、最上位の符号ビットが反転されています。
- 行キー: `b't' || encode_i64(table_id) || b"_r" || handle`。
- インデックスキー：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1` で、`tail_len | 125 | 1 | 127 | u16_be(length) | handle` としてエンコードされます。長さが 9 バイト以下の場合は、TiKV が旧バージョンのエンコードと誤読する可能性があるため、短すぎるハンドルは拒否されます。
- `encode_memcmp` / `decode_memcmp`：TiKV のメモリ内比較可能文字列を 8 バイトごとにブロック分割し、不足分はゼロでパディングし、その後に `0xFF - pad_bytes` マーカーを続けます。
