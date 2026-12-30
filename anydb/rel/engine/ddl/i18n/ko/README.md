# anydb_ddl

anydb의 온라인 DDL 및 물화 뷰 새로고침 계층.

`DdlJob`은 `hash64(org_id)`에 따라 `SYS_DDL_JOB`의 여러 샤드로 분산되며, 각 조직의 `CREATE`, `ALTER`, `DROP`은 각자의 키를 사용하므로 전역 락도, 핫스팟 행도 없습니다.

`TRUNCATE`와 `DROP TABLE`은 단일 디렉터리 트랜잭션 내에서 물리적 테이블 번호 또는 스코프를 교환하고 테이블 설명을 제거하며, 기존 행 구간과 모든 인덱스 구간을 GC 큐에 기록합니다. 구간 파기는 Keyspace별 `GcCoordinator`가 주도하며, PD API v2의 GC 안전 지점과 서비스 안전 지점이 모두 `drop_ts`를 넘어야만 `unsafe_destroy_range`를 호출하므로, 프런트엔드 소요 시간은 테이블 크기와 무관합니다.

`CREATE INDEX`는 `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` 4단계로 진행됩니다. `WriteOnly`부터 새 쓰기에 인덱스를 유지하고, `WriteReorg` 구간에서는 경계가 있는 트랜잭션으로 기존 행을 백필하며, `Public` 단계에서만 옵티마이저에 노출됩니다. 각 단계의 진행 상황은 모두 `SYS_DDL_JOB`에 기록됩니다.

`ADD COLUMN DEFAULT <상수>`는 `ColumnMeta::default_val`만 갱신하고 `table_version`을 증가시킵니다. 읽기 측에서는 기본값으로 컬럼을 보충하므로 스캔이 필요하지 않습니다. `random()`, 시퀀스 등 변동 가능한 기본값은 경계가 있는 배치 단위로 백필하는 방식으로 전환됩니다.

`ALTER TABLE`은 디렉터리 설명과 OID 매핑만 재작성하며, 물리적 테이블 번호나 스코프 변경은 금지됩니다. 물리적 식별자를 변경하려면 반드시 `TRUNCATE`를 사용해야 합니다.

공유 Region의 Mode A 테이블은 `StaleRead(target_ts)`와 트랜잭션 차이 재쓰기를 사용하며 Region을 동결하지 않습니다. 물리적 테이블을 독점할 때만 관리자가 승인하고 `target_ts >= gc_safe_point`인 경우에 Region 레벨 flashback을 호출합니다.

물화 뷰는 원자적 테이블 교체 기반의 전체 새로고침과, 고유 키 외래 연결 기반의 병행 새로고침을 지원합니다. 병행 새로고침은 고유 키로 양측 스냅샷을 페이지 단위로 읽고, 경계가 있는 트랜잭션으로 최소 차이만 커밋하며, 어떤 스냅샷도 전체를 메모리에 로드하지 않습니다. CDC 증분 유지관리는 대수적으로 유지 가능한 쿼리만 허용하고, `SYS_IVM_LEASE` 단일 작성자 리스로 멀티노드 새로고침을 제어합니다.

모든 디렉터리 쓰기는 해당 `commit_ts`와 동일한 트랜잭션으로 커밋되며, CDC가 관측하는 스키마 변경과 DML은 커밋 순서대로 엄격하게 정렬됩니다.

## 사용

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // 동일 조직의 DDL은 직렬로 처리되며, 다른 샤드에는 영향을 미치지 않습니다.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## 인터페이스

### 샤드 큐

- `DdlQueue::new`, `shard_of`: 조직별 해시로 고정 샤드에 분산합니다.
- `DdlQueue::submit`, `next`, `pending`, `complete`: 샤드 내 작업의 쓰기, 읽기 및 삭제를 처리합니다.
- `DdlQueue::try_lease`: 단일 샤드를 임대합니다. 서로 다른 샤드는 동시에 임대할 수 있습니다.

### 테이블 재건 및 회수

- `DdlExecutor::truncate_table`: Mode B에서는 새 물리적 테이블 번호를 할당하고, Mode A에서는 스코프를 진행하며, 기존 구간에 해당하는 GC 작업을 반환합니다.
- `DdlExecutor::drop_table`: 테이블 설명과 OID 매핑을 제거하고 모든 구간을 등록합니다.
- `DdlExecutor::alter_table`: 테이블 버전을 증가시키고 설명과 OID 매핑을 원자적으로 재작성합니다. 물리적 식별자 변경은 거부됩니다.
- `DdlExecutor::create_index`: 온라인 인덱스 생성을 수행하여 최종 설명, 백필 행 수, `job_id` 및 샤드를 반환합니다. 실패 시 작업을 `Failed`로 표시하여 이미 커밋된 단계에서 재개할 수 있습니다.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP`, `TRUNCATE`가 커밋될 때 해당 테이블의 논리적 바이트 카운트를 제로화하므로, 과금 측에서 드리프트 정산을 기다릴 필요가 없습니다.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: 안전 지점이 `drop_ts`를 넘어선 후에만 구간을 삭제합니다.
- `GcQueue::acquire_lease`: 디렉터리 행의 비교-쓰기(CAS)를 통해 리스를 획득하거나 갱신합니다. 동시 경쟁 시 하나의 코어만 성공하고, 만료된 리스는 더 높은 `lease_epoch`로 제어됩니다.
- `prefix_next`, `table_range`: 오버플로우 없는 구간 상한값으로, `i64::MAX`인 경우 `b'u'`에서 종료됩니다.

### 컬럼 및 복구

- `DdlExecutor::add_column`: 상수 기본값은 디렉터리에 직접 기록하고, 변동 가능한 기본값은 `BackfillJob`을 반환합니다.
- `DdlExecutor::run_backfill`: 로컬 Region 캐시를 따라 스캔 작업을 분할하고 배치 단위로 기존 행을 재작성합니다. 요청에는 `not_fill_cache`와 `internal_ddl` 소스가 포함되며, 쓰기 충돌 시 배치 크기를 축소하여 재시도하고, 루프 간에 협조적으로 스케줄링을 양보하며, 전체 과정은 `TimeoutBudget`의 제약을 받습니다.
- `DdlExecutor::flashback_shared`: `StaleRead` 스캔과 차이 재쓰기를 사용하며, 행과 모든 보조 인덱스를 동일한 트랜잭션에서 복구하므로 Region을 동결하지 않습니다.
- `DdlExecutor::flashback_isolated`: 관리자 권한과 안전 지점을 확인한 후 `RegionFlashbackHook`를 호출합니다.
- `load_table`: 디렉터리 객체 키를 기준으로 최신 테이블 설명을 읽습니다.

### 물화 뷰 및 증분 유지관리

- `MatView`: 뷰 식별자, 이름, 참조 가능한 물리적 테이블, 단조 증가하는 새로고침 대수, 데이터 채움 여부 및 후보 고유 인덱스 목록을 포함합니다. `MatView::new`는 데이터가 채워진 뷰를 생성하고, `MatView::new_without_data`는 데이터가 채워지지 않은 뷰를 생성합니다.
- `UniqueIndex`, `UniqueIndexSpec`: 병행 새로고침에 필요한 고유 인덱스 설명입니다. 유효하고, 부분적이 아닌, 지연되지 않은, 표현식이 아닌 단순 컬럼 고유 인덱스만 차이 매칭에 사용할 수 있습니다.
- `validate_concurrent`: 데이터가 채워지지 않은 뷰나 적절한 고유 인덱스가 없는 병행 새로고침을 거부하고 `55000`을 반환합니다.
- `refresh_full`: `phys_table_id`를 원자적으로 교체하고, 기존 테이블 구간을 `DestroyHost`에 넘겨 지연 회수하며, 새로고침 대수를 진행시킵니다.
- `refresh_concurrently`：유니크 키 기준으로 페이지 단위로 신규 및 기존 스냅샷을 읽고, 유계 트랜잭션으로 최소 차이를 커밋한다; `begin_refresh`는 먼저 뷰별 리프레시 펜스를 선점하며, 두 번째 동시 리프레시는 즉시 `RefreshEpochChanged`를 수신하고, 중간 실패 시 펜스를 해제하고 뷰에 전체 리로드가 필요하다고 마킹하여 가시성 테이블이 마킹되지 않은 반 리프레시 상태에 머무르는 것을 방지한다.
- `MatViewHost`：테이블 교체, 공유 읽기 타임스탬프, 페이지 단위 스냅샷 스캔, 단일 트랜잭션 차이 적용, 리프레시 펜스 선점 및 실패 해제의 호스트 역할; 차이 적용 시 `expected_phys_table_id`와 `expected_refresh_epoch`를 반드시 검증한다.
- `ViewShape`、`action_for`：쿼리가 증분 유지 가능한지 판정; 단일 테이블 필터링 투사, 유계 주-외래 키 내부 연결 및 `COUNT`/`SUM`/`AVG`는 `Delta`를 생성하고, 그 외의 경우 전체 리프레시로 폴백한다.
- `ivm_lease_key`：증분 유지 리스는 `SYS_IVM_LEASE`에 위치하며, 키는 조직, 데이터베이스, 뷰로 구성된다.
- `acquire`、`renew`、`mark_applied`、`release`：비교 후 작성(CAS) 방식으로 리스를 유지; `acquire`는 제로 소유자 센티넬을 거부하고(`22023` 반환), 만료된 리스는 더 높은 에폭으로 인수하며, 기존 작성자는 다음 쓰기 시 펜스에 갇힌다.
