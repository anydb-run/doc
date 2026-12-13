# anydb_pg_server

anydb의 PostgreSQL 19 세션 상태 머신: 인증 로그인, SQL 및 복제 프로토콜 분기, 5가지 타임아웃 유형, 유휴 연결 보관.

## 해결하는 문제

`pg/net`은 바이트 송수신 및 TLS 핸드셰이크만 담당하고, 엔진은 SQL 및 복제 인터페이스만 노출합니다. 이 둘 사이에는 프로토콜 상태 머신 계층이 하나 더 필요합니다. 이 crate는 이 계층을 보완합니다. `StartupMessage`를 로그인 요청으로 파싱하고, 테넌트 라우팅을 거쳐 SCRAM-SHA-256 인증을 완료한 후, 후속 메시지를 구문에 따라 `SqlSessionSpi` 또는 `ReplHandlerSpi`로 분기합니다.

세션은 항상 연결을 수락한 `hio` 코어에 머무릅니다. 실행 시 코어 간 락, 원자적 카운터 또는 공유 세션 상태가 없으며, 유휴 연결은 태스크와 타이머조차 유지하지 않습니다.

## 아키텍처

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> 테넌트, 데이터베이스, 역할 메타데이터
      |
      +-- SqlSessionSpi      단순 쿼리, 확장 쿼리, 실행 및 롤백
      +-- ReplHandlerSpi     replication=database 명령 및 CopyBoth 스트림
```

`Server<S, R, A>`는 세 가지 SPI 제네릭을 가집니다. `S`는 SQL을 실행하고, `R`은 복제를 처리하며, `A`는 로그인 메타데이터를 파싱하고 연결 할당량을 검증합니다. 또한 `SessionOpenSpi`가 인증 성공 후 `S`와 `R` 인스턴스를 생성합니다.

`Server::stat()`은 해당 코어의 `ServerStat`을 반환합니다. 여기서 `active()`는 등록된 세션 수, `idle()`은 보관된 연결 수입니다. 둘 다 `Cell` 카운터이므로 동일한 reactor 상의 관리 도구가 직접 읽을 수 있습니다.

## 우아한 종료

`stop`이 적용되면 수락 태스크가 종료됩니다. `Server::run`은 다음 순서로 처리합니다:

1. 유휴 테이블에서 각 연결을 꺼내 `FATAL 57P01`(`terminating connection due to administrator command`)을 보낸 후 연결을 닫고 슬롯을 해제합니다;
2. `ServerCfg::shutdown_grace`(기본 30초) 동안 활성 세션이 완료되기를 기다립니다;
3. 타임아웃 후 여전히 등록된 세션에 대해 `CancelRegistry::abort_all`을 호출하여 실행기가 롤백하도록 합니다;
4. 세션이 두 프레임 사이에서 대기할 때도 중단 토큰을 감시하므로, 종료 또는 취소 시 읽기를 깨워 먼저 롤백할 수 있습니다. 여전히 차단된 세션은 태스크 핸들로 취소되어 종료가 무한 대기하지 않도록 보장합니다.

## 사용법

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// 각 코어당 한 번 생성합니다. CancelCfg는 선택 사항이며, 코어 간 CancelRequest에 사용됩니다.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener는 호출 측에서 net으로 설정하여 바인딩합니다. examples 및 통합 테스트를 참조하세요.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg`는 `Disabled`를 "인증서 없음, `SSLRequest`에 `N`으로 응답"으로 변환하고, `Require`의 거부를 시작 패킷 단계로 지연시켜 클라이언트에 직접 연결을 끊는 대신 `28000`을 반환할 수 있도록 합니다.

## 시작 및 로그인

`StartupMessage`는 `user`, `database`, `options`, `tenant` 및 `replication=database`를 지원합니다.

메인 버전은 반드시 3이어야 합니다. 부 버전이 3.2보다 높으면 3.2로 하향 조정하고 먼저 `NegotiateProtocolVersion`을 보냅니다. `_pq_.`로 시작하는 알 수 없는 시작 파라미터도 이 메시지를 통해 응답하며, 클라이언트는 이를 통해 어떤 프로토콜 확장이 수락되지 않았는지 판단할 수 있습니다.

테넌트 소스는 우선순위에 따라 파싱됩니다:

1. TLS SNI의 `<tenant>.domain`;
2. `options -c tenant=...` 또는 `-c anydb.tenant=...`;
3. 복합 역할명 `<role>@<tenant>`;
4. 단일 테넌트 또는 임베디드 배포 설정의 기본 테넌트.

`EngineAuthSpi`는 `(tenant_id, name)`에 따라 테넌트 격리된 역할, 데이터베이스 및 타임아웃 상한을 반환합니다. 그 후 `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`를 검증하여 초과 시 `53300`을 반환합니다.

인증은 항상 SCRAM-SHA-256을 사용하며, 검증 서브는 역할의 `TenantRole.credential`에서 가져옵니다. 역할의 `rolvaliduntil`(`TenantRole.valid_until_us`)이 만료된 경우에도 `28P01`로 거부하며, 클라이언트는 이를 통해 비밀번호 오류와 자격 증명 만료를 구별할 수 없습니다. 성공하면 PG 19 순서에 따라 `server_version=19.0`, `server_version_num=190000`, 인코딩, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings`, `is_superuser`를 보내고, 이어서 `BackendKeyData`와 첫 번째 `ReadyForQuery`를 보냅니다.

`SessionIdentity`는 인증 시 한 번만 작성되며, `Rc<SessionIdentity>`로 활성 세션과 보관 세션 간에 공유됩니다. 여기에 포함된 데이터베이스 이름은 디렉터리의 `pg_database.datname`과 일치하는 순수한 이름입니다.

## 쿼리 프로토콜

단순 쿼리는 최상위 세미콜론으로 분할되며, 분할 시 `anydb_parser`의 어휘 분석기를 사용하므로 따옴표, 달러 리터럴, 주석 및 이스케이프 문자열 내의 세미콜론이 잘못 분할되지 않습니다. 단일 문장에서 오류가 발생하면 후속 문장은 중단됩니다.

확장 쿼리는 `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush`, `Sync`를 지원합니다. 오류 발생 후 `Sync`까지의 메시지는 무시됩니다. `Execute`가 `max_row`에 도달하면 `PortalSuspended`를 반환합니다.

`SET TRANSACTION SNAPSHOT '<id>'`는 트랜잭션 블록 외부에서 `25001`을 반환하고, 트랜잭션 내부에서는 실행기에 전달하여 전체 클러스터 스냅샷과 연결합니다.

## 복제 분기

`replication=database` 연결은 전체를 복제 계층으로 전달하지 않습니다. 각 단순 쿼리 조각은 먼저 복제 명령인지 판단합니다. `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` 등은 `ReplHandlerSpi`로 전달되고, 나머지는 여전히 SQL입니다. 동일한 연결에서 `BEGIN`, `COPY ... TO STDOUT`, `START_REPLICATION`을 순차 실행할 수 있으며, PG 19의 `CreateSubscription` 및 tablesync에 대응합니다.

`START_REPLICATION`이 반환하는 스트림은 `CopyBothResponse`, `CopyData`, `CopyDone`, `CommandComplete`로 인코딩되며, 동시에 구독 측에서 보내는 `StandbyStatusUpdate`를 읽습니다.

## 시간 초과

5개 GUC는 모두 `EffectiveTimeout::resolve(session, tenant, database, role)`로 계산되며, 각 계층에서 0이 아닌 최솟값을 취합니다. `0`은 해당 계층에 미설정임을 의미할 뿐, 상위 계층의 상한을 비활성화할 수 없습니다. 전역 실행 시점의 절대 상한은 없습니다.

| GUC | SQLSTATE | 레벨 |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, 실제 락 대기 기간에만 타이머를 가동하며, statement와 동시에 만료되면 우선 적용 |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

시간 초과, 취소, 연결 끊김 시 모두 먼저 `AbortToken`을 트리거한 뒤 `abort_and_rollback()`을 호출하여 비관적 락과 미커밋 트랜잭션을 해제합니다.

테넌트, 데이터베이스, 역할의 상한은 로그인 시 변경 불가능한 `SessionIdentity`에 기록됩니다. 각 `SET` 후 이러한 상한에 따라 다시 계산됩니다. 인증된 연결이 사후 하향 조정된 메타데이터 상한을 반영하려면 재로그인이 필요합니다.

세션은 `anydb.on_conflict_defer_autoid`(기본값 `on`)도 노출하며, `SET`, `SHOW`, `RESET`으로 직접 응답합니다.

## 유휴 연결

세션이 `ReadyForQuery('I')` 상태이고 읽기/쓰기 버퍼가 비어 있으면 탈수 처리됩니다:

- 소켓과 간결한 `PgIdleSession`이 함께 `anydb_net::IdleConnPool`에 정박됩니다. 이 구조는 112바이트 이내이며, 인증 정보는 `Rc<SessionIdentity>`로 공유되어 신원 복제가 없습니다.
- 정박된 연결은 실행기 태스크, 타이머, 활성 취소 등록을 유지하지 않으며, `IdleCancel`에서만 중단 소스와 고정 길이 키를 유지합니다.
- `GucDelta`와 `PrepTable`은 `Box`로 필요 시에만 보유합니다. 깊은 휴면 시 `DehydratedOverlay`로 직렬화하고, 복원 시 다시 디코딩합니다.
- 초당 한 번씩 `idle_session_timeout`을 대략적으로 스캔하며, 조건에 해당하면 연결을 다시 가져오고 `FATAL 57P05`를 전송합니다.
- 연결이 다시 읽을 수 있게 되면 유휴 집합에서 가져와 실행기를 다시 열고, GUC와 명명된 준비 문을 복원한 뒤 메시지 처리를 계속합니다. 가져오기 및 종료 경로는 리스너의 `StreamCfg`를 그대로 사용하며 기본 구성으로 되돌아가지 않습니다.

로컬 소켓은 정박 경로가 없으므로 `ServerCfg.idle_park`가 자동으로 비활성화되고 세션은 활성 상태를 유지합니다.

## 취소

활성 연결은 `CancelRegistry`에 키의 고정 길이 MAC을 저장합니다. 프로토콜 3.0은 4바이트 키를, 프로토콜 3.2는 파생된 16바이트 키를 사용하며, 모든 검증은 상수 시간으로 수행됩니다.

유휴 연결은 `CancelRegistry` 항목을 유지하지 않고, 중단 소스와 고정 길이 키를 포함하는 정박 항목만 유지합니다. `CancelRequest`가 도착하면 `pid`, `conn_epoch`, 프로토콜 버전을 기반으로 다시 파생하여 비교합니다. 취소는 `CancelHub`를 통해 연결이 속한 코어로 전달되어 대기 중인 문을 깨웁니다. 정박된 연결은 다음 스캔 시 `57014`를 받고 종료됩니다.

## 전송 보안

- `Disabled`: 인증서 없음, `SSLRequest`에 `N`으로 회신, 평문 허용.
- `Allow`: 동일한 리스너에서 평문과 TLS를 동시에 허용하며, PG 17의 직접 TLS `0x16` 시작 및 커널 TLS 오프로딩을 지원합니다.
- `Require`: 평문으로 시작하면 `28000` 반환; 테넌트의 `require_tls`도 `28000` 반환.

SNI는 전송 통합 측에서 `serve_conn` 시 전달합니다. `pg/net`의 현재 리스너는 SNI를 노출하지 않으므로, 프로덕션 진입점에서는 기본 테넌트 또는 `options`/복합 역할명으로 라우팅을 수행합니다. 테스트 시에는 SNI를 직접 전달하여 우선순위를 덮어씁니다.

## 테스트

통합 테스트는 실제 루프백 TCP 및 TLS 연결을 사용하며, 세 가지 SPI의 모의 실행기를 구현합니다:

- 시작, 파라미터 급증, `user@tenant`, `options`, SNI, SCRAM 및 `28P01`;
- 다중 문장 오류 시 중단, 전체 `ErrorResponse` 필드, 확장 쿼리 `'E'` 상태 및 `Sync` 복원, `PortalSuspended`;
- `replication=database` 동일 연결에서 SQL과 복제 명령 혼합;
- 5가지 시간 초과, 테넌트 상한 및 0값 우회, FATAL 종료;
- `CancelRequest`의 활성 및 정박 두 경로, 잘못된 키, 3.0 및 3.2;
- `IdleTcpSet` 정박/가져오기, GUC 및 준비 문 복원, 깊은 휴면 페이지 직렬화;
- TLS 업그레이드, 직접 TLS 및 `Disabled` 시 `N` 회신.

실행:

```text
cargo nextest run -p anydb_pg_server
```
