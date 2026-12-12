# anydb_tuple

PostgreSQL の値と TiKV 9 ストレージ形式間のエンコード/デコード層：Row Format v2、比較可能 Datum、`VectorFloat32`、相対ロジックキー。

ローカル実行エンジン、TiKV 行ストレージ、Coprocessor DAG はこの層を共有し、書き込みと読み取りがバイト単位で一致することを保証します。キーは常に相対ロジックキーであり、`x{keyspace}` プレフィックスは `kv/tikv` によってのみ注入または剥離されます。

## 使用

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 行値はコンパクトな v2 ペイロードを使用し、NULL 列は列 ID のみを記録します。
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

  // 距離カーネルは TiKV に従い f32 で累加します。
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // 比較可能 Datum：符号ビットを反転し、浮動小数点 NaN は正規化後に正の無限大より上位に配置されます。
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## インターフェース

### 行形式 v2

- `RowColumn`：1 列の列 ID とコンパクトなペイロード。`None` は NULL を表します。
- `encode_row`：小規模な行は `u8`/`u16_le` を使用し、列 ID が 255 を超えるかペイロードが 65535 バイトを超える場合は自動的に大規模行の `u32_le` に切り替えます。
- `encode_row_with_checksum_stream`：列 ID の昇順に正規化された列値をストリーミング CRC32 に書き込み、5 バイトまたは 9 バイトのトレーラーを追加します。中間バッファは一切割り当てません。
- `RowV2`：解析後、列 ID で二分探索を行います。`get` と `is_null` は他の列をデシリアライズしません。`verify_checksum_stream` はストリーミングで再計算しトレーラーと照合します。

### 比較可能 Datum

- `KeyDatum`：`Null`、`Bytea`、`Int`、`Uint`、`Float`、`Decimal`、`Duration`、`Json`、`Vector`、`Min`、`Max`。
- `encode_key` / `encode_value`：それぞれ比較可能キーエンコードとコンパクトな値エンコードを生成します。`encode_key_li` は複数の値を連続エンコードします。
- 比較可能キーエンコードでは、まず `-0.0` を `+0.0` に正規化し、次にすべての `NaN`（負の NaN を含む）を正の標準 `NaN` に正規化し、最後に符号ビットを反転させます。これにより `NaN` は正の無限大より大きく、自身と等しくなります。値エンコードでは `-0.0` の符号と元の NaN ペイロードを保持し、TiKV とバイト単位で一致します。
- `COMPACT_BYTES` の長さは、TiKV の符号付き zig-zag varint を使用し、符号なし varint は使用しません。

### ベクトル

- `VectorFloat32` / `VectorFloat32Ref`：`u32_le` の次元と連続する `f32_le` で構成され、空ベクトルは `[0, 0, 0, 0]` です。
- 構築とデコードでは `NaN` と正負の無限大を厳格に拒否します。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`：TiKV に従い `f32` で累加します。
- `l2_norm`：pgvector に従い `f64` で累加します。
- `cosine_distance`：ゼロベクトルは `NaN` を返します。

### ロジックキー

- `encode_i64` / `decode_i64`：最上位の符号ビットを反転させたビッグエンディアン整数。
- 行キー：`b't' || encode_i64(table_id) || b"_r" || handle`。
- インデックスキー：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || 列の値 || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`、`tail_len | 125 | 1 | 127 | u16_be(長さ) | handle`。長さが 9 バイトを超えない場合、TiKV が旧エンコードとして誤読み取りするため、短すぎる handle は拒否される。
- `encode_scope_datum`：Mode A の `_scope_id` は `[0x04, u64_be(scope_id)]` としてエンコードされる。`scope_range` / `scope_index_range` はこの scope の半開区間を指定し、`u64::MAX` の上限は `[0x05]` となる。
- `encode_memcmp` / `decode_memcmp`：TiKV のメモリ内で比較可能な文字列は、8 バイトずつのグループに分けられ、ゼロでパディングした後に `0xFF - パディングバイト数` のマーカが書き込まれる。
