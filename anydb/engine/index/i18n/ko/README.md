# anydb_index

anydb의 2차 인덱스, 클러스터링 값, 벡터 인덱스 및 온라인 백필.

키-값 인코딩은 TiKV 9의 `IndexScanExecutor`와 엄격하게 정렬됩니다. 고유 클러스터링 인덱스는 `IndexValueForClusteredIndexVersion1`에 기록되고, 일반 인덱스는 핸들을 키 끝에 추가하며, PostgreSQL의 `NULLS DISTINCT`와 `NULLS NOT DISTINCT`는 모두 확정된 의미를 가집니다. 일부 인덱스와 표현식 인덱스는 기록 전에 로컬에서 평가되며, `INCLUDE`로 덮는 열은 로컬 값으로 저장되어 `KvScan`에서 디코딩되지만 TiKV로 푸시다운되지 않습니다.

벡터 인덱스는 KV 이웃 테이블과 `VectorFloat32` 바이너리 레이아웃을 제공하며, Mode A의 `[0x04, scope]`에 따라 파티션화됩니다. L2, 코사인 및 내적 검색을 지원합니다. 온라인 인덱스 생성은 `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` 상태 머신을 사용하며, `Public` 상태에서만 옵티마이저에 노출됩니다.

## 사용

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // 키 열, INCLUDE 열 및 핸들을 디코딩하며, 테이블 조회가 필요 없습니다.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## 인터페이스

### 키와 값

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int`는 고정 8바이트이며, `Common`(모든 Mode A 테이블 포함)은 버전화된 헤더 `tail_len | 125 | 1 | 127 | u16_be(len)`을 사용합니다.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT`에 따라 핸들과 값 마커를 추가할지 결정합니다. `IndexSpec::key_of`는 키만 인코딩하여 삭제 및 인덱스 덮어쓰기 시 재사용합니다.
- `IndexSpec`은 처음 사용 시 공유 키 접두사를 캐시하며, 이후 항목과 디코딩 시 레이아웃을 반복적으로 검증하지 않습니다.
- `IndexSpec::decode`: 키 열, `INCLUDE` 열 및 핸들을 복원합니다.
- `supports_tikv_index_pushdown`: `INCLUDE` 열이 존재할 경우 `false`를 반환합니다.

### 일부 인덱스 및 표현식 인덱스

- `ExprPlan`: `compile_expr`를 통해 디렉터리 내 바이트로부터 컴파일되며, `anydb_expr`의 플랫한 IR 평가를 재사용합니다.
- `Maintainer::on_update`: 술어가 `false/NULL <-> true` 간에 변경될 때 해당 항목만 추가 또는 삭제합니다.

### 벡터 인덱스

- `KvHnsw`: 이웃 행, 벡터 행, 툼스톤 행 및 병합 대기열의 키 범위를 관리하며, Mode A 스코프는 기본적으로 분리됩니다.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: 기록, 병합, 툼스톤 처리 및 검색을 수행합니다. 검색 시 희소 그래프에서 유계 이웃을 보충하므로 전체 벡터 스캔으로 저하되지 않습니다.
- `KvHnswIndex::with_logical_prefix`: 호출 측의 논리적 접두사로 SQL 물리적 테이블 접두사를 대체하여, Valkey Search와 같은 비 SQL 엔진이 독립적인 구성 및 회수
- `KvHnswIndex::with_hnsw_params`：최초 구성 행을 작성할 때 사용할 `M`과 `EF_CONSTRUCTION`을 지정합니다.
- `UpperLayerCache`：`BoundedLru` 기반 인접 행 읽기 전용 캐시; 히트 시 텀스톤 행을 추가 읽지 않으며, 병합 시 변경된 키만 무효화합니다.

### 온라인 백필

- `IndexState`：`Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`：상태에 따라 쓰기 및 삭제 유지 여부를 결정합니다.
- `write_reorg_batch`：하나의 TiKV 트랜잭션에서 유계 수의 히스토리 엔트리를 작성합니다; 1단계 커밋이 `one_pc_commit_ts`를 반환하면 즉시 종료하며 `Commit`을 추가로 발하지 않습니다. 2단계 커밋은 `min_commit_ts`와 `tso` 중 더 큰 값을 사용하며, 커밋 실패 시 잠금을 최대한 롤백합니다. `NULLS DISTINCT` 하향 엔트리에는 `Assertion::NotExist`를 더 이상 첨부하지 않으므로 중복 백필 시 고유 충돌을 오인하지 않습니다.
