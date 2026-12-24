# anydb

`anydb`는 anydb의 임베디드 엔진 crate입니다. 프로세스 내에서 "Infra/CDC/GC 코어 1개 + N개의 SQL 작업 코어"를 구성하고, 디렉터리, 실행기 및 TiKV 클라이언트를 직접 호출하여 PostgreSQL Wire의 인코딩/디코딩을 우회합니다.

두 가지 범주의 문제를 해결합니다:

- 애플리케이션 또는 테스트에서 동일한 프로세스 내에서 실제 멀티테넌트 SQL 엔진을 실행해야 하며, 네트워크 또는 프로토콜 오버헤드를 감수할 필요가 없는 경우입니다.
- `anydbd` 데몬 프로세스는 재사용 가능한 런타임 기반이 필요합니다. 코어 선택, 바인딩, 코어 간 장애 브로드캐스트, 과금 집계 및 정상적인 종료가 모두 여기에 집중됩니다.

## 빠른 시작

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra 코어 1개를 추가하여 총 3개의 코어로 설정
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`는 스레드당 하나의 인스턴스 슬롯만 가집니다. 중복 생성 시 `Error::DuplicateInstance`가 반환되며, 첫 번째 인스턴스가 해제된 후에만 다시 생성할 수 있습니다.

## 핵심 타입

- `AnyDbInstance`: Infra 코어와 `worker_core_cnt`개의 작업 코어를 보유합니다. 코어 선택, 순차적인 CDC 장애 브로드캐스트, 과금 및 제어 큐를 담당합니다.
- `SessionHandle`: 현재 Reactor에 바인딩된 `!Send` 임베디드 SQL 핸들입니다. 문은 `anydb_parser -> anydb_plan -> anydb_exec`를 통해 실행됩니다. 가상 테이블은 `anydb_sysview`에 의해 생성되며, `EXPLAIN`은 `anydb_gen`에 의해 렌더링됩니다. 다중 테이블 JOIN, `WHERE`, 집계, 창 함수, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, 명시적 트랜잭션 및 확장 프로토콜 매개변수를 지원합니다.
- `PgOrgAuth`: `OrgPlane` 기반의 로그인 파싱 및 연결 승인 기능으로, TLS SNI, `org` 매개변수, `user@org`, 기본 테넌트 순서로 라우팅하며, `SYS_CONN_LEASE`를 통해 테넌트/데이터베이스/역할 수준에서 연결 제한을 강제합니다.
- `EmbedSqlSession`: `SqlSessionSpi`를 구현하여 `pg/server`가 PG Wire를 통해 직접 연결하여 구동할 수 있도록 합니다.
- `EmbedReplBackend`: `pg/repl`의 `ReplBackend`를 구현합니다. 슬롯 및 스냅샷 수위는 낙관적 Percolator 트랜잭션을 사용하여 원자적 비교 및 설정(CAS)을 구현하며, 변경 스트림은 동일한 키 공간의 CDC에서 비롯됩니다.
- `UsageFlushMsg`: 작업 코어가 `hio::chan`을 통해 Infra 코어로 보내는 `Copy` 과금 슬라이스입니다.

## 기능 스위치

`pg` 기능은 전체 SQL 실행 체인, Tier-2, 전체 텍스트 검색 및 파티션 기능을 활성화하며, `sql/*`, `anydb_fts`, `anydb_partition` 등의 종속성을 도입합니다. 반면 `mariadb`, `oracle`, `valkey`는 현재 각자의 `EngineModuleSpi` 디스크립터만 등록하며 SQL 스택을 도입하지 않습니다.

PostgreSQL이 아닌 엔진만 필요한 경우 `--no-default-features --features valkey`(또는 `mariadb`, `oracle`)를 사용하십시오. 이 경우 임베디드 계층은 구성, 모듈 디스크립터, 런타임 지표 및 과금 슬라이스만 노출하며, `AnyDbInstance` 및 `EmbedSqlSession`과 같은 SQL 유형은 컴파일되지 않습니다.

## 구성

`AnyDbConfig`는 키 공간, 코어 선택, 작업 메모리, TiKV 9 튜닝, gRPC 압축, AutoID 캐시, TLS, 과금 플러시 및 콜드 스토리지 플레이스홀더를 포함합니다. `pd_endpoint_li`가 비어 있으면 프로세스 내 결정론적 시뮬레이션 클러스터를 사용하며, 비어 있지 않으면 PD에 연결하여 키 공간을 파싱하거나 생성하고, 스토리지 노드를 발견한 후 실제 TiKV 클라이언트를 구축합니다.

`tls_mode_explicit`는 해당 모드가 운영자에 의해 명시적으로 지정되었는지 기록하는 데 사용됩니다. 인증서가 있는 경우 추론된 모드만 `allow`로 승격되며, 명시적으로 지정된 `disabled`는 변경되지 않습니다. `auto_create_keyspace`는 키 공간이 없을 때 자동으로 생성할지 제어하는 데 사용됩니다.

키 제약 조건:

- `default_org_timeout`은 `CREATE ORG` 생성 시 템플릿으로만 사용됩니다. 기본값 `0`은 제한이 없음을 의미합니다. 런타임에는 전역적인 하드 타임아웃 상한이 없습니다.
- 세션 타임아웃은 조직, 데이터베이스, 역할 및 세션 각 계층에서 0이 아닌 값 중 가장 작은 값으로 결정됩니다. `SET ... = 0` 또는 너무 큰 값은 0이 아닌 상위 계층의 상한을 덮어쓸 수 없습니다.
- `autoid` 기본값: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store`는 기본값이 `None`입니다.

## 문 실행 시맨틱

- `SimpleQuery`는 여러 문장을 포함할 수 있습니다. `execute_simple`은 파서가 제공하는 경계에 따라 이러한 문장을 하나씩 실행하고 각 문장의 출력을 반환하며, 첫 번째 실패 시 중단됩니다. 명시적 트랜잭션 내의 실패는 현재 트랜잭션을 롤백하고 `Failed` 상태로 들어갑니다. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT`는 현재 트랜잭션 내에서 저장점 깊이를 유지하며, 트랜잭션 외부에서 사용하면 `25P01`을 반환합니다. `BEGIN ISOLATION LEVEL ...`은 요청된 격리 수준으로 트랜잭션을 시작합니다. 직렬화 가능한 트랜잭션의 쓰기 편향은 커밋 시 술어 검사를 통해 거부되며 `40001`을 반환합니다.
- 처리 대기 중인 포털은 첫 번째 `Execute` 시 모든 행을 구체화하여 캐시합니다. 이후 `Execute` 호출은 오프셋에 따라 결과만 잘라내며 DML을 다시 실행하지 않습니다. 타임아웃은 바인딩 전에 확인됩니다.
- 데이터 수정 CTE는 먼저 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`를 실행하여 반환된 행을 `VALUES` 관계로 구체화한 후 주 문장을 실행합니다. `RETURNING`이 없는 수정형 CTE는 지원되지 않습니다. 암시적 트랜잭션 하에서는 전체 문장이 동일한 트랜잭션 내에서 커밋됩니다.
- SQL 커서는 `DECLARE ... CURSOR FOR`를 통해 트랜잭션 내에서 구체화됩니다. `FETCH`/`MOVE`는 `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, `BACKWARD`를 지원합니다. `CLOSE`는 단일 커서 또는 모든 커서를 닫습니다. 커서를 소유하지 않은 커서는 커밋 또는 롤백 시 닫힙니다. `WITH HOLD`는 `0A000`을 반환합니다.
- 문장 타임스탬프(예: `now()`, `current_timestamp`)는 동일한 문장 내의 모든 행과 표현식 간에 일관되게 유지됩니다.
- `RETURNING`이 없는 DML도 실제로 영향을 받은 행 수에 따라 `INSERT 0 N`, `UPDATE N`, `DELETE N`을 생성합니다.
- `ON CONFLICT DO UPDATE`는 충돌한 행의 값으로만 `SET` 절의 열을 덮어씁니다. `EXCLUDED`와 대상 테이블의 열 모두 표현식 계산에 참여할 수 있습니다. `anydb.on_conflict_defer_autoid`를 활성화하면 먼저 기본 키 및 고유 인덱스 충돌을 감지한 후 AutoID를 할당합니다. 쓰기 실패 시 직전 AutoID 할당이 롤백됩니다. 동일한 명령 내에서 동일한 충돌 대상에 두 번째로 도달하면 `21000`을 반환합니다. `DO UPDATE`, `DO SELECT`, `MERGE`는 각각 PostgreSQL 고유의 오류 메시지를 포함합니다.

## 2차 기능

`SessionHandle`은 플래너 이전에 일련의 확장 문장을 처리합니다:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` 및 매개변수 없는 `SELECT func()`은 `anydb_plpgsql`에 의해 컴파일 및 실행됩니다. 현재 호스트는 제어 흐름, 대입, `RAISE` 및 표현식만 실행합니다. 함수 본문에 포함된 SQL은 `0A000`을 반환합니다.
- `CREATE TRIGGER`/`DROP TRIGGER`는 `anydb_trigger`에 디스크립터를 등록합니다. `INSERT`/`UPDATE`/`DELETE` 전후에서 문장 수준 `BEFORE`/`AFTER` 트리거는 각 이벤트당 한 번씩 발화됩니다. 단순 쿼리 프로토콜과 확장 쿼리 프로토콜은 동일한 트리거 경로를 공유합니다. 행 수준 트리거 및 전환 테이블 트리거는 여전히 실행기의 행 파이프라인 지원이 필요합니다.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`은 `anydb_partition` 디렉터리를 생성합니다. `partition_for(table, key)`는 일치하는 물리적 파티션을 반환합니다.
- `to_tsvector(...) @@ to_tsquery(...)`는 `anydb_fts`에 의해 직접 평가됩니다. 매개변수는 최상위 쉼표로 구분되며, 문자열 내의 쉼표는 구분되지 않습니다. `LISTEN`/`UNLISTEN`/`NOTIFY`는 엔진의 세션 리스닝 테이블을 통해 분배됩니다. `take_notification_li()`는 알림을 검색하여 전달합니다. `NOTIFY`는 트랜잭션 커밋 시에만 전달됩니다. 롤백 또는 문장 실패 시 대기 중인 항목은 폐기됩니다. `rls_visible(table, cmd, ...)`는 `RlsPolicy`/`RlsPlan`을 사용하여 행 가시성을 판단합니다.

## 토폴로지와 종료

`new()`는 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`를 통해 코어를 선택합니다. `pin_cpu_li`가 비어 있지 않으면 `Placement::PinList`를 사용합니다. 제한된 컨테이너에서 CPU 바인딩이 거부되면 선택된 코어를 유지하고 명확한 경고 로그를 기록합니다.

`run_topology()`는 `hio::run_each`를 사용하여 실제 `N + 1`개의 바인딩 스레드를 시작합니다. 각 스레드 내부에서 `pin_verify`를 호출합니다. Infra 코어는 모든 워크 코어에서 `CoreState`를 수집하고, `ChangeWatcher`에서 분리된 수신 엔드포인트를 해당하는 워크 코어에 전달하며, 과금 슬라이스를 완료하고, 실제 클러스터에서 GC 안전 지점을 진행합니다. 각 워크 코어는 자체 엔진을 구축하고 호출자가 제공한 워크 루프를 실행합니다.

Infra 코어는 순서가 지정된 디렉터리 CDC 파이프라인, GC 조정 및 과금 정산을 독점적으로 처리합니다. 워크 코어 간에는 쓸 수 있는 비즈니스 상태가 공유되지 않습니다. `CdcPipeline`은 커밋된 변경 사항을 압축된 `InvalidationKey` 항목으로 투영합니다. `ChangeWatcher`는 커밋 순서에 따라 항목을 각 워크 코어의 디렉터리, 조직, AutoID 및 파티션 무효화 프로세서에 분배합니다. 특정 워크 코어의 링 큐가 가득 차면 업데이트는 전체 무효화 알림으로 병합되어 복구 후 전달되며, 조용히 손실되지 않습니다. 임베디드 단일 스레드 어셈블리는 `run_topology`와 동일한 `ChangeWatcher` 엔드포인트를 공유합니다.

단일 인스턴스 슬롯은 프로세스 수준의 원자 플래그입니다. 동일한 프로세스에서 두 번째 인스턴스를 생성하면 `Error::DuplicateInstance`가 반환됩니다. 첫 번째 인스턴스가 해제되면 해당 플래그도 해제됩니다. `shutdown()`은 작업 수신을 중지하고 해당 플래그를 해제하며, 어떠한 잔여 핸들도 남기지 않습니다.
