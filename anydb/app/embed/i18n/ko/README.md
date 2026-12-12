# anydb

`anydb`는 anydb의 임베디드 엔진 crate입니다. 프로세스 내에 「Infra/CDC/GC 코어 1개 + N개 SQL 워커 코어」를 구성하고, catalog, 실행기 및 TiKV 클라이언트를 직접 호출하여 PostgreSQL Wire 인코딩/디코딩을 우회합니다.

두 가지 유형의 문제를 해결합니다.

- 애플리케이션 또는 테스트에서 네트워크 및 프로토콜 오버헤드를 추가하지 않고 동일 프로세스 내에서 실제 멀티테넌트 SQL 엔진을 실행해야 하는 경우.
- 데몬 `anydbd`는 재사용 가능한 런타임 기반이 필요합니다. 코어 선택, 바인딩, 교차 코어 무효화 브로드캐스트, 과금 집계 및 정상 종료 처리가 모두 여기에 집중됩니다.

## 빠른 시작

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra 코어 1개를 추가하여 총 3개 코어
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`는 현재 스레드에 인스턴스 슬롯이 하나만 있습니다. 중복 생성 시 `Error::DuplicateInstance`를 반환하며, 첫 번째 인스턴스가 소멸된 후 다시 생성할 수 있습니다.

## 핵심 유형

- `AnyDbInstance`: Infra 코어와 `worker_core_cnt`개 워커 코어를 보유하며, 코어 선택, 순차 CDC 무효화 브로드캐스트, 과금 및 제어 큐를 담당합니다.
- `SessionHandle`: `!Send` 임베디드 SQL 핸들로 현재 리액터에 바인딩됩니다. 문은 `anydb_parser -> anydb_plan -> anydb_exec` 경로를 통해 실행되며, 가상 테이블은 `anydb_sysview`가 생성하고 `EXPLAIN`은 `anydb_gen`이 렌더링합니다. 다중 테이블 JOIN, `WHERE`, 집계, 윈도우 함수, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, 명시적 트랜잭션 및 확장 프로토콜 매개변수를 지원합니다.
- `PgTenantAuth`: `TenantPlane` 기반 로그인 분석 및 연결 승인 기능으로, TLS SNI → `tenant` 매개변수 → `user@tenant` → 기본 테넌트 순서로 라우팅하며, `SYS_CONN_LEASE`를 통해 테넌트/DB/역할 3개 계층에서 연결 수 상한을 적용합니다.
- `EmbedSqlSession`: `SqlSessionSpi`를 구현하여 `pg/server`가 PG Wire 연결에서 직접 구동할 수 있게 합니다.
- `EmbedReplBackend`: `pg/repl`의 `ReplBackend`를 구현합니다. 슬롯 및 스냅샷 수위는 낙관적 Percolator 트랜잭션을 통해 원자적 compare-and-put으로 처리하며, 변경 스트림은 동일한 keyspace의 CDC에서 유입됩니다.
- `UsageFlushMsg`: `Copy` 과금 슬라이스로, `hio::chan`을 통해 워커 코어에서 Infra 코어로 전달됩니다.

## 기능 게이트

`pg` 기능은 완전한 SQL 실행 체인, Tier-2, 전체 텍스트 검색 및 파티셔닝 기능을 활성화하고 `sql/*`, `anydb_fts`, `anydb_partition` 등 종속성을 가져옵니다. `mariadb`, `oracle`, `valkey`는 현재 각자의 `EngineModuleSpi` 디스크립터만 등록하며 SQL 스택을 도입하지 않습니다.

PostgreSQL이 아닌 엔진만 필요한 경우 `--no-default-features --features valkey`(또는 `mariadb`, `oracle`)를 사용할 수 있습니다. 이 경우 임베디드 계층은 구성, 모듈 디스크립터, 런타임 지표 및 과금 슬라이스만 노출하며 `AnyDbInstance`, `EmbedSqlSession` 등 SQL 유형은 컴파일에서 제외됩니다.

## 구성

`AnyDbConfig`는 keyspace, 코어 선택, work_mem, TiKV 9 튜닝, gRPC 압축, AutoID 캐시, TLS, 과금 플러시 및 콜드 스토어 플레이스홀더를 포괄합니다. `pd_endpoint_li`가 비어 있으면 프로세스 내 결정론적 mock 클러스터를 사용하며, 비어 있지 않으면 PD에 연결하여 keyspace를 분석하거나 생성하고 store를 탐색한 뒤 실제 TiKV 클라이언트를 구축합니다.

`tls_mode_explicit`는 모드가 운영자에 의해 명시적으로 지정되었는지 기록합니다. 추론된 모드만 인증서가 완비되었을 때 `allow`로 승격되며, 명시적으로 `disabled`로 설정된 모드는 유지됩니다. `auto_create_keyspace`는 keyspace가 부재할 때 생성 여부를 제어합니다.

주요 제약 사항:

- `default_tenant_timeout`은 `CREATE TENANT`의 생성기 템플릿일 뿐이며, 기본값 `0`은 제한이 없음을 의미합니다. 실행기에는 전역 타임아웃 하드 상한이 없습니다.
- 세션 타임아웃은 테넌트, DB, 역할, 세션 4개 계층에서 0이 아닌 최솟값을 취하며, `SET ... = 0` 또는 극대값을 설정해도 상위 계층의 0이 아닌 상한을 초과할 수 없습니다.
- `autoid` 기본값: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` 기본값은 `None`입니다.

## 문 실행 시맨틱

- `SimpleQuery` 한 건에는 여러 문이 포함될 수 있습니다. `execute_simple`는 파서가 제공하는 문 경계에 따라 각 문을 순차 실행하고, 각 문의 출력을 반환하며, 첫 번째 실패 지점에서 중단합니다. 명시적 트랜잭션 내 실패는 현재 트랜잭션을 롤백하고 `Failed` 상태로 전환합니다. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT`는 현재 트랜잭션 내에서 세이브포인트 깊이를 유지하며, 트랜잭션 외부에서 사용 시 `25P01`을 반환합니다. `BEGIN ISOLATION LEVEL ...`은 요청된 격리 수준으로 트랜잭션을 시작하며, 직렬화 트랜잭션의 쓰기 편향은 커밋 시 술어 검증을 통해 거부되고 `40001`을 반환합니다.
- 보류 중인 Portal은 첫 번째 `Execute` 시 모든 행을 구체화하여 캐시합니다. 이후 `Execute`는 오프셋 슬라이스만 수행하며 DML을 재실행하지 않습니다. 타임아웃은 바인딩 전에 검사됩니다.
- 데이터 수정형 CTE는 먼저 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`를 실행하여 반환된 행을 `VALUES` 관계로 구체화한 뒤 본문을 실행합니다. `RETURNING`이 없는 수정형 CTE는 지원하지 않습니다. 암시적 트랜잭션에서는 전체 문이 동일한 트랜잭션 내에서 커밋됩니다.
- SQL 커서는 `DECLARE ... CURSOR FOR`에 의해 트랜잭션 내에서 구체화되며, `FETCH`/`MOVE`는 `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` 및 `BACKWARD`를 지원합니다. `CLOSE`는 단일 또는 모든 커서를 닫습니다. 커밋 또는 롤백 시 보유하지 않은 커서를 닫고, `WITH HOLD`는 `0A000`을 반환합니다.
- `now()`、`current_timestamp` 등의 문장 시간은 동일한 문장 내 모든 행과 표현식 사이에 걸쳐 일관되게 유지됩니다.
- `RETURNING`이 없는 DML도 실제 영향 행 수에 따라 `INSERT 0 N`、`UPDATE N`、`DELETE N`을 생성합니다.
- `ON CONFLICT DO UPDATE`는 충돌 행에서 출발하여 `SET` 열만 덮어쓰며, `EXCLUDED`와 대상 테이블 열이 동시에 표현식에 참여할 수 있습니다. `anydb.on_conflict_defer_autoid`를 활성화하면 먼저 기본키 및 고유 인덱스 충돌을 탐지한 뒤 AutoID를 할당하고, 쓰기 실패 시 마지막 할당을 되돌립니다. 동일 명령 내에서 동일 충돌 대상에 두 번째로 부딪히면 `21000`을 반환하며, `DO UPDATE`、`DO SELECT` 및 `MERGE`는 각각 PostgreSQL 원문 메시지를 포함합니다.

## Tier-2 기능

`SessionHandle`은 플래너 이전에 일련의 확장 문장을 처리합니다.

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` 및 매개변수 없는 `SELECT func()`은 `anydb_plpgsql`에서 컴파일 및 실행됩니다. 현재 호스트는 제어 흐름、할당、`RAISE` 및 표현식만 실행하며, 함수 본문에 포함된 SQL은 `0A000`을 반환합니다.
- `CREATE TRIGGER` / `DROP TRIGGER`는 `anydb_trigger` 디스크립터를 등록하며, `INSERT`/`UPDATE`/`DELETE` 전후로 이벤트별로 문장 수준 `BEFORE`/`AFTER` 트리거가 각각 한 번씩 발화됩니다. 단순 쿼리와 확장 쿼리 프로토콜은 동일한 트리거 경로를 따르며, 행 수준 및 transition table 트리거는 여전히 실행기 행 파이프라인이 필요합니다.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`은 `anydb_partition` 카탈로그를 생성하며, `partition_for(table, key)`는 해당하는 물리적 파티션을 반환합니다.
- `to_tsvector(...) @@ to_tsquery(...)`는 `anydb_fts`에서 직접 평가되며, 매개변수는 최상위 쉼표로 분할되고 문자열 내 쉼표는 분리되지 않습니다. `LISTEN`/`UNLISTEN`/`NOTIFY`는 엔진 내 세션 리스닝 테이블을 통해 분배되고, `take_notification_li()`가 이를 꺼내 전달합니다. `NOTIFY`는 트랜잭션 커밋 시에만 전달되며, 롤백 또는 문장 실패 시 임시 항목은 폐기됩니다. `rls_visible(table, cmd, ...)`는 `RlsPolicy`/`RlsPlan`을 사용하여 행 가시성을 판단합니다.

## 토폴로지 및 종료

`new()`는 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`로 코어를 선택합니다. `pin_cpu_li`가 비어 있지 않으면 `Placement::PinList`를 사용합니다. 제한된 컨테이너에서 CPU 바인딩이 거부되면 선택된 코어를 유지하고 명확한 경고를 한 번 기록합니다.

`run_topology()`는 `hio::run_each`를 사용하여 실제 `N + 1`개의 바인딩 스레드를 시작합니다. 각 스레드 내부에서 `pin_verify`를 호출하고, Infra 코어는 각 작업 코어의 `CoreState`를 수집하며, `ChangeWatcher`에서 분리된 수신 엔드포인트를 해당 작업 코어에 전달하고, 과금 슬라이드를 확정하며, 실제 클러스터에서 GC 안전 지점을 진행합니다. 각 작업 코어는 엔진을 생성하고 호출자가 제공한 작업 루프를 실행합니다.

Infra 코어는 순서 있는 catalog CDC 파이프라인、GC 조정 및 과금 확정을 독점적으로 처리하며, 작업 코어 간에는 쓰기 가능한 비즈니스 상태를 공유하지 않습니다. `CdcPipeline`은 커밋된 변경 사항을 압축된 `InvalidationKey`로 투영하고, `ChangeWatcher`는 커밋 순서에 따라 각 작업 코어의 catalog、테넌트、AutoID 및 파티션 무효화 프로세서에 전달합니다. 작업 코어의 원형 큐가 가득 차면 한 번의 전체 무효화로 병합하고, 복구 후 다시 전달하여 조용한 패킷 유실을 방지합니다. 임베디드 단일 스레드 어셈블리와 `run_topology`는 동일한 `ChangeWatcher` 엔드포인트 세트를 사용합니다.

싱글턴 슬롯은 프로세스 수준의 원자 플래그입니다. 동일 프로세스의 두 번째 인스턴스는 `Error::DuplicateInstance`를 반환하고, 첫 번째 인스턴스가 소멸한 후 해제됩니다. `shutdown()`은 작업 수신을 중단하고 해당 플래그를 해제하며, 잔여 핸들은 남기지 않습니다.
