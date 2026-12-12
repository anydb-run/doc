# anydb_tuple

PostgreSQL 값과 TiKV 9 스토리지 포맷 간의 인코딩/디코딩 계층: Row Format v2, 비교 가능한 Datum, `VectorFloat32` 및 상대적 논리 키.

로컬 실행 엔진, TiKV 행 스토리지 및 Coprocessor DAG가 이 계층을 공유하여 쓰기와 읽기가 바이트 단위로 일치하도록 보장합니다. 키는 모두 상대적 논리 키이며, `x{keyspace}` 접두사는 `kv/tikv`에서만 주입하거나 제거합니다.

## 사용

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // 행 값은 압축 v2 페이로드를 사용하며, NULL 열은 열 ID만 기록합니다.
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

  // 코어-간 거리는 TiKV에 따라 f32로 누적합니다.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // 비교 가능한 Datum: 부호 비트를 반전시키고, 부동소수점 NaN은 정규화 후 양의 무한대 위에 배치합니다.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## 인터페이스

### 행 포맷 v2

- `RowColumn`: 한 열의 열 ID와 압축 페이로드이며, `None`은 NULL을 나타냅니다.
- `encode_row`: 작은 행은 `u8`/`u16_le`를 사용하고, 열 ID가 255를 초과하거나 페이로드가 65535바이트를 초과하면 자동으로 큰 행인 `u32_le`로 전환합니다.
- `encode_row_with_checksum_stream`: 열 ID 오름차순으로 정규화된 열 값을 스트림 CRC32에 쓰고 5바이트 또는 9바이트 트레일러를 추가하며, 중간 버퍼를 전혀 할당하지 않습니다.
- `RowV2`: 파싱 후 열 ID로 이진 탐색하며, `get`과 `is_null`은 다른 열을 역직렬화하지 않습니다; `verify_checksum_stream`은 스트림으로 다시 계산하여 트레일러와 비교합니다.

### 비교 가능한 Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: 각각 비교 가능한 키 인코딩과 압축된 값 인코딩을 생성합니다; `encode_key_li`는 여러 값을 연속적으로 인코딩합니다.
- 비교 가능한 키 인코딩은 먼저 `-0.0`을 `+0.0`으로 정규화한 다음, 모든 `NaN`(음수 NaN 포함)을 양의 표준 `NaN`으로 정규화하고, 마지막으로 부호 비트를 반전시킵니다; 따라서 `NaN`은 양의 무한대보다 크고 자기 자신과 같습니다. 값 인코딩은 `-0.0`의 부호와 원본 NaN 페이로드를 보존하여 TiKV와 바이트 단위로 일치합니다.
- `COMPACT_BYTES`의 길이는 무부호 varint가 아닌 TiKV의 부호 있는 zig-zag varint를 사용합니다.

### 벡터

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` 차원에 연속된 `f32_le`가 오며, 빈 벡터는 `[0, 0, 0, 0]`입니다.
- 생성 및 디코딩 시 `NaN`과 양/음의 무한대를 엄격하게 거부합니다.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV에 따라 `f32`로 누적합니다.
- `l2_norm`: pgvector에 따라 `f64`로 누적합니다.
- `cosine_distance`: 영벡터는 `NaN`을 반환합니다.

### 논리 키

- `encode_i64` / `decode_i64`: 최상위 부호 비트를 반전시킨 빅엔디안 정수입니다.
- 행 키: `b't' || encode_i64(table_id) || b"_r" || handle`.
- 인덱스 키: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || 열 값 || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`이며, `tail_len | 125 | 1 | 127 | u16_be(길이) | handle`입니다; 길이가 9바이트를 초과하지 않으면 TiKV에서 이전 인코딩으로 잘못 읽힐 수 있으므로 지나치게 짧은 handle은 거부됩니다.
- `encode_scope_datum`: Mode A의 `_scope_id`는 `[0x04, u64_be(scope_id)]`로 인코딩됩니다; `scope_range` / `scope_index_range`는 해당 scope의 반개방 구간을 제공하며, `u64::MAX` 상한은 `[0x05]`입니다.
- `encode_memcmp` / `decode_memcmp`: TiKV 메모리 비교 가능 문자열로, 8바이트씩 그룹화하여 제로 패딩하고 `0xFF - 패딩 바이트 수` 마커를 씁니다.
