# anydb_autoid

anydb의 적응형 자동 증가 ID 할당 및 유한 메모리 윈도우.

각 시퀀스는 메모리에 이미 확보한 ID 구간을 유지하며, 일반 INSERT는 TiKV에 접근하지 않는다. 윈도우가 소진될 때만 조건부 업데이트 한 번으로 다음 구간을 확보한다. 스텝은 8에서 시작하며, 1분 안에 소진되면 2배로 증가하고, 대기 초과 시 실제 사용량에 따라 축소하여 배치 INSERT의 RPC 횟수를 최소화하는 한편 재시작 또는 추방 후의 빈 자리를 극소화한다.

윈도우는 고정 용량의 LRU에 저장되며, 단일 코어에서 최대 `65536`개 시퀀스가 상주하므로 테넌트 수 증가가 힙 메모리를 높이지 않는다.

## 사용

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 충돌 재시도 시 미소비된 마지막 ID는 해당 위치에서 회수하며 빈 자리를 남기지 않는다.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 다중행 INSERT는 연속 구역을 한 번에 확보한다.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms`는 호출자가 전달하며, 테스트에서 TTL 경계를 정밀하게 제어할 수 있고, 프로덕션에서는 단조 밀리초 시계를 사용한다.

## 인터페이스

### 윈도우와 스텝

- `AutoIdKey`: `AutoIdKey::system(kind, tenant_id, db_id)` 또는 `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`로 생성하며, 열 시퀀스는 31비트 테이블 번호와 32비트 열 번호를 `seq_id`에 인코딩하고, 시스템 식별 영역은 최상위 비트로 표시한다. `from_raw(tenant_id, db_id, seq_id)`는 `SYS_AUTOID`에서 해석된 3요소로 동일한 키를 재구성한다.
- `AutoIdKind`: `Int2` / `Int4` / `Int8`은 SQL 시퀀스에 대응하고, `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob`은 클러스터 전역 식별 영역에 대응한다.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- 콜드 스타트 시 `step = 8`; 윈도우가 TTL 내 소진되면 `step = (step * 2).min(max_step)`.
- TTL 만료되었으나 윈도우가 미소진 시 남은 ID를 폐기: 미소비 또는 대기 2개 TTL 초과 시 8로 리셋; 절반 이상 소비 시 원 스텝 유지하여 임계값 부근 진동 방지; 그 외 `used.next_power_of_two()`로 한 단계 축소.
- 매 확보 시 `type_max - current`로 클램핑하여 열 유형 상한을 절대 초과하지 않음; 완전히 소진 시 `AutoIdErr::Overflow` 반환, SQLSTATE는 `22003`.

### 유한 캐시

- `BoundedAutoIdCache`: `hio_slab::Slab` 슬롯, 침입형 `u32` 이중 연결 리스트, `ihash::HashMap` 인덱스; 매칭, 삽입, 추방 모두 O(1).
- `hio::try_register_reclaim` 등록으로 메모리 압박 시 반 용량으로 트리밍; `reclaim(target_cnt)`로 능동적 트리밍 가능.
- `sweep_expired(now_ms)`로 대기 윈도우 정리; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)`는 DROP 및 원격 DDL 무효화에 사용, `clear()`는 전체 캐시 초기화.
- 동일 핫 키의 동시 할당은 로컬 `SingleFlight`로 하나의 스토리지 RPC로 병합되며, 대기자는 신규 윈도우를 공유한다.

### 배치와 라이프사이클

- `alloc_batch(key, kind, count, now_ms)`: 캐시 잔여량이 충분하면 바로 분할; 부족 시 `step.max(count.next_power_of_two()).max(count)`로 한 번에 확보하여 연속 구간 반환 및 엄격한 증가 보장; 유형 잔여량 부족 시 `Overflow` 반환 및 캐시 잔여 ID를 단행 할당용으로 유지.
- `try_rollback_last(key, allocated_id)`: 해당 ID가 로컬 윈도우의 마지막 전달된 값일 때만 `next`를 롤백하며, `ON CONFLICT` 재시도에 사용.
- `rebase(key, kind, min_next_val, now_ms)`: 스토리지 워터마크를 단조로 전진시키고 반환된 워터마크로 로컬 윈도우를 동기화; 명시적 `INSERT`, `setval`, `RESTART` 이후에 충돌하지 않음. 로컬 윈도우 끝을 워터마크로 동기 높이고, 유형 상한 도달 시 불필요한 스토리지 요청을 중단.

### 스토리지

- 키는 `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: `SYS_AUTOID`에서 동일 `start_ts`로 읽기 후 쓰기, 부재 행은 `Assertion::NotExist`, 존재 행은 `Assertion::Exist` 사용; 충돌 시 1–16ms 유계 지터 백오프로 재시도, 최대 16라운드, 소진 시 `40001` 반환.
- `AutoIdStore::fetch_add_budget`: 호출자의 스테이트먼트 `TimeoutBudget`을 읽기, 예치 및 커밋에 전달, 매 라운드 시작 전 마감 시간 확인, 초과 시 `57014` 반환.
- `MemAutoIdStore`: 단일 스레드 인메모리 구현으로 테스트 및 단일 노드 운영에 사용; `pause_next_fetch()`는 인메모리 구현에서만 노출하는 결정적 테스트 후크.
- `SysIdAllocator`: 동일 적응형 윈도우 캐시 위에서 테이블, 스키마, 뷰, 시퀀스, OID, 행 번호, GIN 문서 번호, GC 작업 번호 및 DDL 작업 번호 할당을 제공; 모든 상태리스 노드가 동일한 워터마크 행을 공유.
