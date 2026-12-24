# anydb_store

anydb의 행 저장 및 트랜잭션 라우팅.

행 데이터는 TiKV Row Format v2로 인코딩되며 CRC32 검증이 함께 첨부됩니다. `values`에는 태그가 제거된 v2 페이로드가 포함됩니다(정수는 최소 너비의 리틀 엔디안, 부동소수점은 8바이트 비교 가능 인코딩, 텍스트와 벡터는 원시 바이트). 이는 TiKV의 `write_v2_as_datum`과 정렬되며, 검증 바이트는 `encode_for_checksum`의 `i64_le`, `u64_le`, `u32_le(len) || raw` 규격에 따라 계산됩니다. 검증은 원시 페이로드 슬라이스에 대해 직접 재계산하며, 일부 열 프로젝션 시 요청되지 않은 열은 디코딩하거나 복사하지 않습니다. 읽기 시에는 열 마스크에 따라 프로젝션하며, 누락된 열은 자동으로 `ColumnMeta::default_val`을 가져오므로 `ADD COLUMN DEFAULT <상수>`는 기존 행을 다시 쓸 필요가 없습니다.

Mode A에서 공유 테이블의 모든 읽기/쓰기 키에는 `_scope_id`가 붙으며, 스캔 범위는 `[0x04 || scope, 0x04 || (scope + 1))` 내로 제한되어 조직 간에 데이터가 교차 읽기되지 않습니다.

트랜잭션 계층은 비관적, 낙관적, 파이프라인 세 가지 형태를 통합적으로 구동합니다. 단일 키 점 락은 `WakeUpModeForceLock`을, 다중 키 배치 락은 `WakeUpModeNormal`을 사용합니다. `FOR SHARE` / `FOR KEY SHARE`는 TiKV 9 공유 락으로, `FOR UPDATE` / `FOR NO KEY UPDATE`는 배타적 락으로 매핑되며, 모두 `NOWAIT`와 `SKIP LOCKED`를 지원합니다.

`READ COMMITTED`에서는 기본적으로 `RcCheckTs`를 활성화합니다. 충돌 시 `TimeoutBudget` 내에서 제한된 횟수만큼 재

`SAVEPOINT`는 로컬 오버레이 계층에서 깊이별로 쓰기, `NOTIFY`, 각 키의 잠금 강도를 저장합니다. 하위 트랜잭션을 롤백하면 해당 계층에서 새로 추가된 행 잠금만 해제됩니다. 해당 계층이 외부 계층의 공유 잠금을 배타적 잠금으로 업그레이드한 경우, 롤백 시 공유 잠금으로 하강하며 외부 계층의 잠금은 변경되지 않습니다. 해제 대상 잠금은 해시 집합으로 중복을 제거하고, 롤백 비용은 해당 계층의 잠금 수에 비례합니다.

`SERIALIZABLE`는 점독 키의 `Mutation::Lock`과 테이블 수준 `SYS_SSI_EPOCH` 버전 행 검증을 통해 커밋 시 동시 쓰기 편향을 거부하고 `40001`을 반환합니다. 읽기 집합 잠금과 에포크 행 사전 기록 모두 `DoConstraintCheck`를 포함하여 TiKV 9가 버전 충돌 검사를 건너뛰는 것을 방지합니다. `SqlTxn::scan*`를 직접 호출할 때는 구간 접두사에 따라 에포크를 등록합니다. 부호 없는 또는 공용 핸들 기본 키와 Mode A 스코프는 바이트 수준에서 구별할 수 없으므로, 스코프 없는 에포크와 후보 스코프 에포크를 동시에 등록하여 Mode B 스캔이 테이블 수준 고스트 리드를 놓치는 것을 방지합니다. 동일 테이블 또는 스코프의 에포크는 한 번만 읽습니다.

## 사용

다음 예시는 `mock` 기능을 활성화하여 프로세스 내 시뮬레이션 클러스터를 직접 구동합니다.

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // 쓰기는 로컬 오버레이 계층에 남아 있다가 커밋 시점에야 TiKV로 들어갑니다.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## 인터페이스

### 행 저장

- `TableStore::new`: 테이블 기술과 기본 키 열을 바인딩하고, 물리적 테이블 번호와 Mode A 스코프를 검증합니다.
- `TableStore::row_key`, `row_range`: 스코프가 포함된 행 키와 구간입니다.
- `TableStore::get`, `batch_get`, `scan`: 열 마스크로 읽으며 누락 열은 카탈로그 기본값으로 채웁니다. `batch_get`은 먼저 트랜잭션 오버레이 계층을 조회하고, 나머지 키는 스냅샷 일괄 읽기 한 번으로 병합하여 `BatchPointGet`과 `IndexLookUp`의 테이블 회귀 조회에 사용합니다.
- `TableStore::scan_index`: 보조 인덱스를 스캔합니다. `SERIALIZABLE`에서는 동시에 테이블 수준 술어 버전을 등록합니다. 키 구간은 `Included` / `Excluded` 끝점을 반개방 스캔 경계로 변환합니다.
- `TableStore::put_row`, `insert`, `update`, `delete`: 쓰기 및 보조 인덱스 유지. `put_row`은 인덱스를 유지하지 않습니다. `tier_policy`가 쓰기를 거부하면 `Error::ReadOnlyTier`(`25006`)를 반환합니다. `insert`는 기본 행 키와 비하강 `NULL` 고유 인덱스 키에 `Assertion::NotExist`를 부착하며, 중복 삽입은 사전 기록에서 거부됩니다. 삭제와 업데이트는 이미 읽어온 원본 행의 길이를 재사용하고, 삭제 시에는 키와 술어에 필요한 열만 디코딩합니다. 커버링 인덱스 삭제 시에는 `IndexSpec::key_of`만으로 키를 구성하므로 `INCLUDE` 열을 삭제 투영에 포함할 필요가 없습니다.
- `TableStore::prepare_backfill`: 온라인 인덱스 생성을 위해 재사용 가능한 인덱스 사양을 생성하여 DDL 백필이 행별로 재사용합니다.
- `encode_row`, `decode_row`: Row v2 인코딩/디코딩. 페이로드에서 태그를 제거하고, `decode_row`는 TiKV 사양에 따라 원본 페이로드의 CRC32를 재계산합니다.

### 트랜잭션

- `SqlTxn::begin_mock`, `begin_tikv`: 트랜잭션을 생성하며, `SqlTxnCfg`로 격리 수준, 동시성 모드, `txn_source`, 타임아웃 예산을 지정합니다. `begin_mock`은 `mock` 기능을 활성화했을 때만 컴파일됩니다. 프로덕션 빌드에서는 기본적으로 프로세스 내 시뮬레이션 클러스터를 포함하지 않습니다.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: 점독은 먼저 오버레이 계층을 조회한 뒤 TiKV 스냅샷을 읽습니다. `batch_get`은 오버레이 계층에 적중하지 않은 키만 일괄 스냅샷 읽기 한 번에 보냅니다. 스캔은 페이징으로 읽고 로컬 쓰기와 병합하며, 로컬 삭제로 인해 결과가 `limit` 미만으로 줄어지지 않습니다. 파이프라인 플러시 이후의 범위 스캔은 지원하지 않음을 반환합니다.
- `SqlTxn::lock_key_li`, `get_for_update`: `LockStrength`와 `LockWait`에 따라 잠금을 겁니다. `NoWait`는 `55P03`을 반환하고, `SkipLocked`는 충돌 키를 건너뜁니다.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: 하위 트랜잭션 쓰기 및 알림 버퍼. 기본 깊이는 오버레이 상위 계층의 언두 로그를 기록하지 않으며, `RELEASE`와 `ROLLBACK TO`는 하위 트랜잭션 로그를 직접 분리하여 상위 계층에 병합하므로 키별로 복제를 하지 않습니다.
- `SqlTxn::flush_chunk`: 비관적 잠금과 세이브포인트가 없는 경우에만 파이프라인 플러시를 활성화합니다. 플러시 이후 `ROLLBACK TO SAVEPOINT`는 거부됩니다.
- `SqlTxn::commit`, `rollback`: 커밋 전에 SSI 검증을 수행하며, 롤백 시 모든 잠금을 즉시 해제합니다. 실제 TiKV는 `start_ts`의 `RcCheckTs` 포인트 읽기 세트로 동시 커밋을 한 번에 감지하여 PD 타임스탬프를 추가로 요청하지 않습니다. 시뮬레이터는 로컬 버전 테이블을 쿼리합니다.
- `SqlTxn::attach_schema_validator`: 노드 로컬 임대 증명을 연결합니다. 임대가 유효하고 버전이 일치하는 경우 커밋 시 디렉터리 읽기를 생략하며, 만료되거나 버전이 일치하지 않으면 권위 있는 디렉터리 펜스 검사로 폴백합니다.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: 세이브포인트 깊이에 따라 `UsageDelta`(행 바이트, 인덱스 바이트, 쓰기 행 수)를 기록합니다. `RELEASE` 시 병합하고 `ROLLBACK TO` 시 폐기하며, `COMMIT`의 `TxnOutcome.usage`에서만 최종 집계합니다.

### 상태 및 오류

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`. 실패 후에는 롤백만 허용되며, 오류 코드는 `25P02`입니다.
- `Error::sqlstate`: `40001` 직렬화 실패, `55P03` 잠금 사용 불가, `57014` 문구 시간 초과, `25P04` 트랜잭션 시간 초과, `25P03` 트랜잭션 내 유휴 시간 초과, `25006` 읽기 전용 계층, `0A000` 미지원. 래핑된 디렉터리 및 인덱스 오류는 자체 SQLSTATE를 그대로 사용하며 `to_pg_diag().sqlstate`와 일치합니다.
