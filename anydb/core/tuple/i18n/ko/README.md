# anydb_tuple

PostgreSQL 값과 TiKV 9 스토리지 형식 간의 인코딩/디코딩 계층: Row Format v2, 비교 가능한 Datum, `VectorFloat32` 및 상대적 논리 키.

로컬 실행 엔진, TiKV 행 스토리지, Coprocessor DAG 모두 이 계층을 공유하며 쓰기 및 읽기 간 바이트 단위 일관성을 보장합니다. 키는 항상 상대적 논리 키이며, `x{keyspace}` 접두사는 `kv/tikv`에서만 주입되거나 제거됩니다.

## 사용법

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 행 값은 압축된 v2 페이로드를 사용하며, NULL 열은 열 ID만 기록합니다.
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

  // 거리 커널은 TiKV와 동일하게 f32로 누적됩니다.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // 비교 가능한 Datum: 부호 비트가 반전되며, 부동 소수점 NaN은 양의 무한대보다 위에 정렬되도록 정규화됩니다.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 인터페이스

### Row Format v2

- `RowColumn`: 열의 ID와 압축된 페이로드; `None`은 NULL을 나타냅니다.
- `encode_row`: 작은 행은 `u8`/`u16_le`를 사용하며, 열 ID가 255를 초과하거나 페이로드가 65535바이트를 초과하면 자동으로 큰 행용 `u32_le`로 전환됩니다.
- `encode_row_with_checksum_stream`: 정규화된 열 값을 열 ID 오름차순으로 스트리밍 CRC32에 기록하고, 5바이트 또는 9바이트 트레일러를 추가하며, 전체 과정에서 중간 버퍼를 할당하지 않습니다.
- `RowV2`: 파싱 후 열 ID에 따라 이진 검색을 수행하며, `get`과 `is_null`은 다른 열을 역직렬화하지 않습니다. `verify_checksum_stream`은 스트리밍 방식으로 체크섬을 다시 계산하여 트레일러와 비교합니다.

### 비교 가능한 Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: 각각 비교 가능한 키 인코딩과 압축된 값 인코딩을 생성합니다. `encode_key_li`는 여러 값을 연속적으로 인코딩합니다.
- 비교 가능한 키 인코딩은 먼저 `-0.0`을 `+0.0`으로 정규화한 다음, 모든 `NaN`(음수 NaN 포함)을 표준 양수 `NaN`으로 정규화하고 마지막으로 부호 비트를 반전시킵니다. 따라서 `NaN`은 양의 무한대보다 크고 자기 자신과 같다고 비교됩니다. 값 인코딩은 `-0.0`의 부호와 원래 NaN 페이로드를 보존하여 TiKV와의 바이트 단위 일관성을 보장합니다.
- `COMPACT_BYTES`의 길이는 부호 없는 varint가 아닌 TiKV의 부호 있는 지그재그 varint를 사용합니다.

### 벡터

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` 차원 뒤에 연속된 `f32_le` 값이 따릅니다. 빈 벡터는 `[0, 0, 0, 0]`입니다.
- 생성 및 디코딩 시 `NaN`과 양/음의 무한대를 엄격하게 거부합니다.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV에서와 같이 `f32`로 누적합니다.
- `l2_norm`: pgvector에서와 같이 `f64`로 누적합니다.
- `cosine_distance`: 영 벡터에 대해서는 `NaN`을 반환합니다.

### 논리적 키

- `encode_i64` / `decode_i64`: 가장 중요한 부호 비트가 반전된 빅 엔디안 정수입니다.
- 행 키: `b't' || encode_i64(table_id) || b"_r" || handle`.
- 인덱스 키: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`을 `tail_len | 125 | 1 | 127 | u16_be(length) | handle`로 인코딩합니다. 길이가 9바이트 이하일 경우 TiKV가 이를 레거시 인코딩으로 잘못 읽을 수 있으므로 지나치게 짧은 핸들은 거부됩니다.
- `encode_scope_datum`: 모드 A에서 `_scope_id`는 `[0x04, u64_be(scope_id)]`로 인코딩됩니다. `scope_range` / `scope_index_range`는 해당 범위에 대한 반열린 구간을 생성하며, 상한은 `u64::MAX`를 `[0x05]`로 인코딩합니다.
- `encode_memcmp` / `decode_memcmp`: TiKV의 메모리 내 비교 가능 문자열로, 8바이트 블록으로 그룹화되고 0으로 패딩되며 `0xFF - pad_bytes` 마커가 뒤따릅니다.
