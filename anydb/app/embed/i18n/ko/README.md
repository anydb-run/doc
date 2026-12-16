# anydb

`anydb`은 anydb의 내장 엔진 크레이트입니다. 프로세스 내에서 "Infra/CDC/GC 코어 1개 + SQL 워커 코어 N개"를 조립하여 카탈로그, 실행기, TiKV 클라이언트를 직접 호출하고, PostgreSQL Wire 인코딩/디코딩을 우회합니다.

두 가지 범주의 문제를 해결합니다:

- 애플리케이션이나 테스트가 네트워크 또는 프로토콜 오버헤드 없이 같은 프로세스에서 실제 멀티-org SQL 엔진을 실행해야 하는 경우;
- `anydbd` 데몬에 재사용 가능한 런타임 기반 구조가 필요합니다. 코어 선택, 바인딩, 크로스-코어 무효화 브로드캐스트, 과금 집계, 정상 종료 처리가 모두 여기에 중앙 집중됩니다.

## 빠른 시작

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra 코어 1개 추가, 총 3개 코어
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`는 스레드당 단일 인스턴스 슬롯을 가집니다. 중복 생성 시 `Error::DuplicateInstance`를 반환하며, 최초 인스턴스가 드롭된 후 재생성이 가능합니다.

## 핵심 타입

- `AnyDbInstance`: Infra 코어와 `worker_core_cnt`개의 워커 코어를 소유하며, 코어 선택, 순서 기반 CDC 무효화 브로드캐스트, 과금, 제어 큐를 담당합니다.
- `SessionHandle`: 현재 리액터에 바인딩된 `!Send` 내장 SQL 핸들입니다. 문장은 `anydb_parser -> anydb_plan -> anydb_exec` 경로를 통해 실행되며, 가상 테이블은 `anydb_sysview`에서 합성되고 `EXPLAIN`은 `anydb_gen`에서 렌더링됩니다. 다중 테이블 JOIN, `WHERE`, 집합 함수, 윈도우 함수, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, 명시적 트랜잭션, 확장 프로토콜 파라미터를 지원합니다.
- `PgOrgAuth`: `OrgPlane` 기반 로그인 해석 및 연결 승인, TLS SNI → `org` 파라미터 → `user@org` → 기본 org 순서로 라우팅하며, `SYS_CONN_LEASE`를 통해 org/데이터베이스/역할 레벨에서 연결 제한을 강제합니다.
- `EmbedSqlSession`: `SqlSessionSpi`를 구현하여 `pg/server`가 PG Wire 연결을 통해 직접 구동할 수 있게 합니다.
- `EmbedReplBackend`: `pg/repl`의 `ReplBackend`를 구현하며, 슬롯과 스냅샷 워터마크는 원자적 비교-치환을 위해 낙관적 Percolator 트랜잭션을 사용하고, 변경 스트림은 동일 키스페이스의 CDC에서 가져옵니다.
- `UsageFlushMsg`: `hio::chan`을 통해 워커 코어에서 Infra 코어로 전송되는 `Copy` 과금 슬라이스입니다.

## 기능 게이트

`pg` 기능은 전체 SQL 실행 체인, Tier-2, 전체 텍스트 검색 및 파티셔닝 기능을 활성화하고 `sql/*`, `anydb_fts`, `anydb_partition` 등의 종속성을 포함합니다. `mariadb`, `oracle`, `valkey`는 현재 각자 자신의 `EngineModuleSpi` 디스크립터만 등록할 뿐 SQL 스택을 포함하지 않습니다.

PostgreSQL이 아닌 엔진만 필요한 경우 `--no-default-features --features valkey`(또는 `mariadb`, `oracle`)를 사용하십시오. 이 경우 임베디드 계층은 구성, 모듈 디스크립터, 런타임 지표 및 과금 슬라이스만 노출하며 `AnyDbInstance`, `EmbedSqlSession`과 같은 SQL 유형은 컴파일에서 제외됩니다.

## 구성

`AnyDbConfig`는 키스페이스, 코어 선택, work_mem, TiKV 9 튜닝, gRPC 압축, AutoID 캐시, TLS, 과금 플러시 및 콜드 티어 플레이스홀더를 포함합니다. `pd_endpoint_li`가 비어 있으면 인프로세스 결정론적 모크 클러스터를 사용하며, 비어 있지 않으면 PD에 연결하여 키스페이스를 확인하거나 생성하고 스토어를 검색한 후 실제 TiKV 클라이언트를 설정합니다.

`tls_mode_explicit`는 모드가 운영자에 의해 명시적으로 지정되었는지 여부를 기록합니다. 인증서가 사용 가능한 경우에만 추론된 모드가 `allow`로 승격되며, 명시적으로 지정된 `disabled`는 변경되지 않습니다. `auto_create_keyspace`는 키스페이스가 없을 때 생성할지 여부를 제어합니다.

주요 제약 조건:

- `default_org_timeout`은 `CREATE ORG`의 생성 시점 템플릿일 뿐이며, 기본값 `0`은 제한이 없음을 의미합니다. 런타임에 전역 타임아웃 하드 캡은 없습니다.
- 세션 타임아웃은 org, 데이터베이스, 역할, 세션 수준 중 0이 아닌 값의 최솟값을 취하여 결정됩니다. `SET ... = 0` 또는 과도하게 큰 값으로 0이 아닌 상위 수준 캡을 재정의할 수 없습니다.
- `autoid` 기본값: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store`의 기본값은 `None`입니다.

## 문 실행 시맨틱

- `SimpleQuery`에는 여러 문이 포함될 수 있습니다. `execute_simple`는 파서가 제공하는 경계에서 각 문을 순차적으로 실행하고, 각 문의 출력을 반환하며, 첫 번째 실패 시 중단합니다. 명시적 트랜잭션 내부의 실패는 현재 트랜잭션을 롤백하고 `Failed` 상태로 전환합니다. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT`는 현재 트랜잭션 내에서 세이브포인트 깊이를 유지합니다. 트랜잭션 외부에서 사용하면 `25P01`이 반환됩니다. `BEGIN ISOLATION LEVEL ...`는 요청된 격리 수준으로 트랜잭션을 시작합니다. 직렬화 가능한 트랜잭션에서 쓰기 편차는 커밋 시 술어 검증을 통해 거부되고 `40001`이 반환됩니다.
- 대기 중인 포털은 첫 번째 `Execute` 시 모든 행을 실체화하고 캐시합니다. 이후의 `Execute` 호출은 오프셋에 따라 슬라이싱만 수행하며 DML을 다시 실행하지 않습니다. 타임아웃은 바인딩 전에 확인됩니다.
- 데이터 수정 CTE는 먼저 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`를 실행한 후, 반환된 행을 `VALUES` 관계로 실체화하고, 그다음 메인 문을 실행합니다. `RETURNING`이 없는 수정 CTE는 지원되지 않습니다. 암시적 트랜잭션에서는 전체 문이 동일한 트랜잭션 내에서 커밋됩니다.
- SQL 커서는 `DECLARE ... CURSOR FOR`를 통해 트랜잭션 내에서 실체화됩니다. `FETCH`/`MOVE`는 `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, `BACKWARD`를 지원합니다. `CLOSE`는 단일 커서 또는 모든 커서를 닫습니다. 홀드되지 않은 커서는 커밋 또는 롤백 시 닫힙니다. `WITH HOLD`는 `0A000`을 반환합니다.
- `now()` 및 `current_timestamp`와 같은 문 타임스탬프는 동일한 문 내에서 모든 행과 표현식 간에 일관된 값을 유지합니다.
- `RETURNING`이 없는 DML도 실제 영향받은 행 수를 기반으로 `INSERT 0 N`, `UPDATE N`, `DELETE N`을 생성합니다.
- `ON CONFLICT DO UPDATE`는 충돌 행의 `SET` 열만 덮어씁니다. `EXCLUDED`와 대상 테이블 열 모두 표현식에 참여할 수 있습니다. `anydb.on_conflict_defer_autoid`가 활성화된 경우, AutoID 할당 전에 먼저 기본 키 및 고유 인덱스 충돌을 감지합니다. 쓰기 실패 시 마지막 AutoID 할당이 롤백됩니다. 동일한 명령 내에서 동일한 충돌 대상에 대한 두 번째 충돌은 `21000`을 반환합니다. `DO UPDATE`, `DO SELECT`, `MERGE`는 각각 자체의 PostgreSQL 네이티브 오류 메시지를 가집니다.

## 2단계 기능

`SessionHandle`은 플래너 실행 전에 확장 문 세트를 처리합니다:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` 및 매개변수 없는 `SELECT func()`은 `anydb_plpgsql`에 의해 컴파일 및 실행됩니다. 현재 호스트는 제어 흐름, 할당, `RAISE` 및 표현식만 실행합니다. 함수 본문에 포함된 SQL은 `0A000`을 반환합니다.
- `CREATE TRIGGER`/`DROP TRIGGER`는 `anydb_trigger`에 대한 디스크립터를 등록합니다. `INSERT`/`UPDATE`/`DELETE` 전후에 문장 수준 `BEFORE`/`AFTER` 트리거는 이벤트당 한 번씩 실행됩니다. 단순 및 확장 쿼리 프로토콜은 동일한 트리거 경로를 공유합니다. 행 수준 및 전환 테이블 트리거는 여전히 실행기의 행 파이프라인이 필요합니다.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`은 `anydb_partition` 디렉터리를 생성합니다. `partition_for(table, key)`는 일치하는 물리적 파티션을 반환합니다.
- `to_tsvector(...) @@ to_tsquery(...)`는 `anydb_fts`에 의해 직접 평가됩니다. 매개변수는 최상위 쉼표에서 분할됩니다. 문자열 내부의 쉼표는 분할되지 않습니다. `LISTEN`/`UNLISTEN`/`NOTIFY`는 엔진의 세션 리스닝 테이블을 통해 전달됩니다. `take_notification_li()`는 알림을 검색하여 전달합니다. `NOTIFY`는 트랜잭션 커밋 시에만 전달됩니다. 보류 중인 항목은 롤백 또는 문장 실패 시 폐기됩니다. `rls_visible(table, cmd, ...)`는 `RlsPolicy`/`RlsPlan`을 사용하여 행 가시성을 결정합니다.

## 토폴로지 및 종료

`new()`는 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`를 통해 코어를 선택합니다. `pin_cpu_li`가 비어 있지 않으면 `Placement::PinList`가 사용됩니다. 제한된 컨테이너에서 CPU 바인딩이 거부되면 선택된 코어가 유지되고 단일 명시적 경고가 기록됩니다.

`run_topology()`는 `hio::run_each`를 사용하여 실제 `N + 1`개의 바인딩된 스레드를 시작합니다. 각 스레드는 내부적으로 `pin_verify`를 호출합니다. Infra 코어는 모든 워커 코어에서 `CoreState`를 수집하고, `ChangeWatcher`에서 분할된 수신 엔드포인트를 해당 워커 코어에 전달하며, 청구 슬라이스를 마무리하고, 실제 클러스터의 GC 안전 지점을 진행합니다. 각 워커 코어는 자체 엔진을 구축하고 호출자가 제공한 작업 루프를 실행합니다.

인프라 코어는 순서형 카탈로그 CDC 파이프라인, GC 조정 및 청구 최종화를 독점적으로 관리합니다. 워커 코어는 쓰기 가능한 비즈니스 상태를 공유하지 않습니다. `CdcPipeline`은 커밋된 변경 사항을 압축된 `InvalidationKey` 항목으로 변환합니다. `ChangeWatcher`는 이를 커밋 순서대로 각 워커 코어의 카탈로그, 조직, AutoID 및 파티션 무효화 핸들러에 전달합니다. 워커 코어의 링 큐가 가득 차면 업데이트는 단일 전체 무효화로 통합되어 복구 후 전달되며, 조용한 데이터 손실 없이 처리됩니다. 임베디드 단일 스레드 어셈블리와 `run_topology`는 동일한 `ChangeWatcher` 엔드포인트를 공유합니다.

싱글톤 슬롯은 프로세스 레벨의 원자적 플래그입니다. 동일한 프로세스에서 두 번째 인스턴스를 생성하면 `Error::DuplicateInstance`를 반환합니다. 이 플래그는 첫 번째 인스턴스가 드롭된 이후에 해제됩니다. `shutdown()`은 작업 수락을 중단하고 플래그를 해제합니다. 잔여 핸들은 생성되지 않습니다.
