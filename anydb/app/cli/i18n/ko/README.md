# anydb_cli

`anydb`는 anydb의 통합 명령줄 입구입니다. 순수 Rust로 구현된 PostgreSQL v3 대화형 클라이언트이자 테넌트, 데이터베이스, 역할, 복제 및 과금의 원스톱 운영 도구입니다. 바이너리 이름은 `anydb`이고 crate 이름은 `anydb_cli`이며, 의도적으로 `app/embed`에 의존하지 않아 임베디드 엔진과 병렬로 빌드할 수 있습니다.

프로토콜 계층은 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)의 프레임 분할 및 TLS 전송, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)의 시작 패키지, SCRAM-SHA-256, `RowDescription` 및 `DataRow` 인코딩/디코딩을 직접 재사용합니다. keyspace 및 점검 명령은 PD HTTP API v2를 통해 액세스하므로 TiKV 클라이언트 런타임을 시작할 필요가 없습니다.

## 기능

- 단일 코어 `hio` 런타임에서 연결, TLS 및 PD HTTP 요청은 모두 현재 코어 내에서 처리되며 스레드 간 공유 상태가 없습니다.
- `clap_args`가 명령줄 파싱을 담당하며 자동 `--version` / `--help`를 지원합니다. 각 하위 명령은 독립적인 도움말 페이지를 가집니다.
- `serde_nt`는 NestedText 구성을 읽습니다. 우선순위는 명령줄 > 환경 변수 > `.nt` > 기본값으로 고정됩니다.
- 인증은 cleartext, MD5 및 SCRAM-SHA-256(RFC 5802 / 7677)을 지원합니다.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` 및 `--no-tls`로 전송 보안을 제어합니다. `--no-tls`가 가장 높은 우선순위를 가집니다.
- 결과는 정렬된 테이블, CSV 또는 JSON으로 통일하여 출력합니다. JSON에서 정수, 부동소수점 및 불리언 값은 원시 유형을 유지하고 나머지는 문자열로 출력합니다.
- `42501`이 서버 측에서 반환되면 프로세스는 0이 아닌 코드로 종료되고 실행 가능한 HINT를 출력합니다.

## 빌드 및 실행

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

직접 실행할 수도 있습니다.

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## 전역 옵션

| 옵션 | 설명 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd 주소, 기본값 `127.0.0.1` |
| `--port <PORT>` | 포트, 기본값 `5432` |
| `--user <USER>` | 로그인 역할, `role@tenant` 형식으로 작성 가능 |
| `--password <PASSWORD>` | 비밀번호; 미지정 시 `PGPASSWORD`에서 읽음 |
| `--database <DATABASE>` | 대상 데이터베이스 |
| `--tenant <TENANT>` | 세션 테넌트; `role@tenant`의 테넌트보다 우선함 |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace 접두사, 기본값 `anydb` |
| `--pd <PD>` | PD HTTP 주소, 기본값 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | 평문 전송 강제, `sslmode` 무시 |
| `--format <FORMAT>` | `table`, `json`, `csv`, 기본값 `table` |
| `--config <PATH>` | `.nt` 구성 파일 읽기 |

명시적으로 제공된 `--keyspace-prefix`는 시작 매개변수 `keyspace`로 anydbd에 전송되며, 동시에 `keyspace` / `doctor` 하위 명령이 PD API v2에 액세스하는 데 사용됩니다.

로그인 라우팅은 `pg/server`와 일치합니다.

1. `--tenant`는 시작 매개변수 `tenant`와 `options=-c tenant=...`를 통해 전달됩니다.
2. `--user role@tenant`는 복합 역할 이름을 서버 측에 직접 전달하여 파싱합니다.
3. TLS SNI는 `--host`를 사용합니다. 인증서가 `<tenant>.domain` 규약에 따라 덮어쓰여질 경우, 서버 측에서 가장 왼쪽 레이블 기준으로 테넌트를 가져옵니다.

## 구성 파일

NestedText 구성 예시:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout`은 `tenant create` / `tenant set-timeout`에서 타임아웃 매개변수가 명시적으로 제공되지 않을 경우에만 `statement_timeout`의 최종 보충값으로 사용됩니다. CLI는 전역 하드 한계를 적용하지 않으며, 최종 제한은 테넌트, 데이터베이스, 역할, 세션 4개 계층에서 0이 아닌 최솟값을 채택합니다.

## 하위 명령

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`는 반복 사용 가능합니다. 대화형 모드에서는 `;`로 문을 종료하고 `\q`, `quit`, `exit`로 종료합니다. `RowDescription`과 `DataRow`는 프로토콜 계층에서 직접 파싱하며, 테이블 모드는 행을 수집하여 열 너비를 계산합니다. CSV / JSON도 동일하게 지원합니다.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`는 기본적으로 로드만 수행하며, 누락 시 `--auto-create`를 추가하여 `POST /pd/api/v2/keyspaces`를 실행합니다. `state`는 상태가 `ENABLED`가 아닐 경우 0이 아닌 종료 코드를 반환합니다.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use`는 현재 세션에서 `SET anydb.tenant`를 실행하며, 프로세스 종료 후에는 유지되지 않습니다. 이후 명령에서는 `--tenant acme`를 명시적으로 전달해야 합니다.

타임아웃 매개변수는 `ms`, `s`, `m`, `h`, `d` 접미사를 지원하며 `CREATE TENANT ... WITH (...)` 또는 `ALTER TENANT ... SET (...)`을 생성합니다.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`이 현재 테넌트의 상한을 초과하거나 테넌트 내 상한을 `0`으로 설정할 경우 서버 측에서 `42501`을 반환합니다. CLI는 이를 그대로 표시하고 수치를 낮추거나 `TenantAdmin`에게 문의하라고 안내합니다. `RESET`은 하위 계층이 테넌트 상한을 다시 상속하도록 합니다.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

역할은 `SYS_META_ROLE`(물리적 테이블 14)에 저장되며 테넌트별로 격리됩니다. 동일한 이름의 역할이라도 다른 테넌트에서는 보이지 않습니다. `--conn-limit` 및 타임아웃 상한도 테넌트의 상한제약을 받습니다.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`는 `ORDER BY <pk>` 기준으로 keyset 페이징(`WHERE (pk...) > (last_pk...)`)을 수행하며, 행 단위로 스트리밍하여 256비트 결정론적 XOF 해시(`ihash`)를 계산합니다. 메모리 사용량은 O(1)입니다. 각 블록에서 행 수와 해시를 비교하며, 첫 불일치 지점에서 검증된 행 수를 출력하고 0이 아닌 종료 코드를 반환합니다. `--sslmode` / `--no-tls`는 양쪽 모두에 동시에 적용됩니다.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, `pg_billing_usage_daily`에 대한 읽기 전용 쿼리를 수행합니다. `export`는 전체 형식이 `table`인 경우 자동으로 CSV로 전환되며, `--format json`으로 JSON을 내보낼 수 있습니다.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD 버전, API v2 keyspace 상태, Region 수, Store 목록(`slow_score` 포함, PD가 제공하는 경우), PostgreSQL 포트의 평문 연결 가능성 및 `SSLRequest` 응답을 순차적으로 확인합니다. PD, TiKV(Region 수 또는 Store 상태) 또는 PostgreSQL 탐지 실패, keyspace 누락, 비활성화, Store 오프라인, 톰스톤 또는 `slow_score`가 1보다 큰 경우 0이 아닌 종료 코드를 반환하지만, 진단 결과는 전체적으로 출력됩니다.

## TLS 설명

- `disable`: 평문 `StartupMessage`만 보냅니다.
- `allow`: 먼저 평문 `StartupMessage`를 보냅니다. 서버가 거부(예: `28000`)하면 재연결하여 `SSLRequest`로 TLS를 업그레이드합니다. libpq와 일치합니다.
- `prefer`: 먼저 `SSLRequest`를 보냅니다. 서버가 수락하면 TLS로 업그레이드하고, 거부하거나 핸드셰이크 실패 시 평문으로 롤백합니다.
- `require`: 반드시 TLS로 업그레이드해야 하지만 인증서는 검증하지 않습니다(libpq 의미론과 일치).
- `verify-ca`: 인증서 체인은 검증하지만 호스트명은 검증하지 않습니다. `verify-full`: 인증서 체인과 호스트명을 모두 검증합니다. 루트 인증서는 우선 `SSL_CERT_FILE`에서 읽고, 그렇지 않으면 Debian, RHEL, Alpine 등 일반적인 시스템 번들 경로를 순차적으로 탐색한 뒤, 마지막으로 `SSL_CERT_DIR` 디렉터리로 fallback합니다.

## 알려진 한계

- `repl slot-status`는 `pg_replication_slots`의 원시 LSN을 출력합니다. `pgoutput`의 엔드투엔드 지연 시간과 TiKV `ResolvedTs`는 TiKV/CDC 런타임에 직접 연결해야 하며, 이 CLI는 해당 연결을 생성하지 않습니다.
- `doctor`는 PD, keyspace, 총 Region 수, Store 상태(PD가 노출한 `slow_score` 포함) 및 PG 포트 도달 가능성을 제공합니다. 테이블별 Region 분포와 핫스팟에는 추가적인 PD 통계 인터페이스가 필요합니다.

## 테스트

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

테스트 범위:

- `clap_args` 파싱, `serde_nt` 구성 우선순위, `--sslmode` / `--no-tls` 및 `role@tenant` 대상 포맷팅.
- SQL 생성, 시간 측정값 파싱, JSON/CSV 포맷팅 및 해시 청크 로직.
- `pg/net` 리스너로 구축한 경량 mock PG Wire 응답기: cleartext 및 SCRAM-SHA-256 인증, `shell -c`, `billing current`, `tenant create` DDL 원본 검증, 그리고 `42501` 투명 전달.
- `sslmode=allow`의 평문 연결이 `28000`에 의해 거부되면 재연결하여 TLS로 업그레이드; `hash_page` 오류 후에도 연결을 재사용할 수 있음.
- PD 및 PG 엔드포인트를 시뮬레이션하여, 오프라인 또는 고부하 Store, 누락 Region 수, 필수 TLS 거부 시 `doctor`가 0이 아닌 종료 코드를 반환하는지 검증.
