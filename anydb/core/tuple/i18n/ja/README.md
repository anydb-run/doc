# anydb_tuple

PostgreSQLの値とTiKV 9のストレージ形式（Row Format v2、Comparable Datum、`VectorFloat32`、および相対的な論理キー）との間のエンコード/デコード層。

ローカル実行エンジン、TiKVの行ストレージ、およびCoprocessor DAGはすべてこの層を共有しており、書き込みと読み取り間のバイト単位の一貫性が保証されます。キーは常に相対的な論理キーであり、`x{keyspace}`プレフィックスは`kv/tikv`のみによって挿入または削除されます。

## 使用方法

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行の値はコンパクトなv2ペイロードを使用し、NULL列は列IDのみを記録します。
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

  // 距離カーネルはTiKVと同様にf32で累積されます。
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum：符号ビットが反転され、浮動小数点のNaNは正の無限大より上にくるようにソートされます。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## インターフェース

### Row Format v2

- `RowColumn`：列のIDとコンパクトなペイロード。`None`はNULLを表します。
- `encode_row`：小規模な行では`u8`/`u16_le`を使用し、列IDが255を超えるか、ペイロードが65535バイトを超える場合は、自動的に大規模行用の`u32_le`に切り替わります。
- `encode_row_with_checksum_stream`：正規化された列値を列IDの昇順でストリーミングCRC32に書き込み、5バイトまたは9バイトのトレーラーを追加し、処理中に中間バッファを一切割り当てません。
- `RowV2`：解析後、列IDによるバイナリ検索を実行します。`get`と`is_null`は他の列をデシリアライズしません。`verify_checksum_stream`はチェックサムをストリーミング方式で再計算し、トレーラーと比較します。

### Comparable Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：それぞれ比較可能なキーエンコードとコンパクトな値エンコードを生成します。`encode_key_li`は複数の値を連続してエンコードします。
- 比較可能なキーエンコードでは、まず `-0.0` を `+0.0` に正規化し、次にすべての `NaN`（負の NaN を含む）を正の標準 `NaN` に正規化し、最後に符号ビットを反転させます。したがって `NaN` は正の無限大より大きく、自身と等しいと判定されます。値エンコードでは `-0.0` の符号と元の NaN ペイロードが保持され、TiKV とのバイト単位での整合性が保証されます。
- `COMPACT_BYTES` における長さは、符号なし varint ではなく、TiKV の符号付きジグザグ varint を使用します。

### ベクトル

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` の次元に続いて連続した `f32_le` 値が格納されます。空のベクトルは `[0, 0, 0, 0]` となります。
- 構築時およびデコード時には、`NaN` と正/負の無限大を厳格に拒否します。
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV と同様に、`f32` で累積します。
- `l2_norm`: pgvector と同様に、`f64` で累積します。
- `cosine_distance`: ゼロベクトルに対して `NaN` を返します。

### 論理キー

- `encode_i64` / `decode_i64`: 最上位符号ビットを反転させたビッグエンディアン整数です。
- 行キー: `b't' || encode_i64(table_id) || b"_r" || handle`。
- インデックスキー: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`。
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` を `tail_len | 125 | 1 | 127 | u16_be(length) | handle` としてエンコードします。長さが9バイト以下の場合、TiKV がこれを旧エンコードとして誤って読み取る可能性があるため、過度に短いハンドルは拒否されます。
- `encode_scope_datum`: モードAでは、`_scope_id` は `[0x04, u64_be(scope_id)]` としてエンコードされます。`scope_range` / `scope_index_range` はそのスコープに対する半開区間を生成し、上限値 `u64::MAX` は `[0x05]` としてエンコードされます。
- `encode_memcmp` / `decode_memcmp`: TiKV のメモリ内比較可能文字列で、8バイトブロックにグループ化され、ゼロパディングされた後、`0xFF - pad_bytes` マーカーが続きます。
