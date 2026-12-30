# anydb_tuple

PostgreSQL 값과 TiKV 9 스토리지 형식(행 형식 v2, Comparable Datum, `VectorFloat32` 및 상대적 논리 키) 간의 인코딩/디코딩 계층입니다.

로컬 실행 엔진, TiKV 행 스토리지 및 Coprocessor DAG 모두 이 계층을 공유하여 쓰기 및 읽기의 바이트 단위 일관성을 보장합니다. 키는 항상 상대적 논리 키이며, `x{keyspace}` 접두사는 `kv/tikv`에서만 주입되거나 제거됩니다.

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

  // 거리 코어는 f32로 누적하며 TiKV와 일치합니다.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: 부호 비트를 반전시키고, 부동 소수점 NaN은 +무한대보다 큰 값으로 정렬되도록 정규화합니다.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 인터페이스

### Row Format v2

- `RowColumn`: 열의 ID 및 압축된 페이로드이며, `None`은 NULL을 나타냅니다.
- `encode_row`: 작은 행은 `u8`/`u16_le`를 사용하며, 열 ID가 255를 초과하거나 페이로드가 65535바이트를 초과하면 자동으로 큰 행 형식인 `u32_le`로 전환됩니다.
- `encode_row_with_checksum_stream`: 열 ID 오름차순으로 정규화된 열 값을 스트리밍 CRC32에 쓰고 5바이트 또는 9바이트의 트레일러를 추가하며, 중간 버퍼를 전혀 할당하지 않습니다.
- `RowV2`: 파싱 후 열 ID를 기준으로 이진 탐색을 수행하며, `get` 및 `is_null`은 다른 열을 역직렬화하지 않습니다. `verify_checksum_stream`은 스트리밍 방식으로 체크섬을 다시 계산하여 트레일러의 체크섬과 비교합니다.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: 각각 비교 가능한 키 인코딩과 압축된 값 인코딩을 생성하며, `encode_key_li`는 여러 값을 연속적으로 인코딩할 수 있습니다.
- 비교 가능한 키 인코딩은 먼저 `-0.0`을 `+0.0`으로 정규화한 다음, 모든 `NaN`(음수 NaN 포함)을 표준화된 양수 `NaN`으로 정규화하고, 마지막으로 부호 비트를 반전시킵니다. 따라서 `NaN`은 +무한대보다 크고 자기 자신과 같습니다. 값 인코딩은 `-0.0`의 부호와 원본 NaN 페이로드를 유지하여 TiKV와 바이트 단위 일관성을 보장합니다.
- `COMPACT_BYTES`의 길이는 무부호 가변 정수가 아닌 TiKV의 부호 있는 지그재그 가변 정수를 사용합니다.

### 벡터

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` 차원 뒤에 연속적인 `f32_le` 값으로 구성되며, 빈 벡터는 `[0, 0, 0, 0]`입니다.
- 구성 및 디코딩 시 `NaN` 및 양/음의 무한대를 엄격하게 거부합니다.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV와 일치하여 `f32`로 누적합니다.
- `l2_norm`: pgvector와 일치하여 `f64`로 누적합니다.
- `cosine_distance`: 영벡터에는 `NaN`을 반환합니다.

### 논리적 키

- `encode_i64` / `decode_i64`: 대엔디안 정수이며, 가장 유효한 부호 비트가 반전됩니다.
- 행 키: `b't' || encode_i64(table_id) || b"_r" || handle`.
- 인덱스 키: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`으로, `tail_len | 125 | 1 | 127 | u16_be(length) | handle`로 인코딩됩니다. 길이가 9바이트 이하일 경우 TiKV가 이를 이전 버전 인코딩으로 잘못 해석할 수 있으므로, 너무 짧은 핸들은 거부됩니다.
- `encode_memcmp` / `decode_memcmp`: TiKV 메모리 비교 가능 문자열로, 8바이트 단위로 분할하며, 부족한 부분은 0으로 채운 뒤 `0xFF - pad_bytes` 마커가 이어집니다.
