# anydb_cli

`anydb`는 anydb의 통합 커맨드라인 진입점입니다: PostgreSQL v3용 순수 Rust 인터랙티브 클라이언트이자, 조직·데이터베이스·역할·복제·과금을 위한 종합 운영 도구입니다. 해당 바이너리는 `anydb`로 명명되고, crate는 `anydb_cli`로 명명되며, `app/embed` 의존을 의도적으로 피하여 임베디드 엔진과 병렬 빌드가 가능하도록 구성되었습니다.

프로토콜 레이는 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)의 프레임 형식과 TLS 전송을 직접 재사용하며, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)의 스타트업 패킷, SCRAM-SHA-256, `RowDescription`, `DataRow`의 인코딩/디코딩도 재사용합니다. 키스페이스 및 헬스체크 명령은 PD HTTP API v2를 통해 접근하며, TiKV 클라이언트 런타임 기동이 불필요합니다.

## 기능 특성

- 싱글 코어 `hio` 런타임에서 연결, TLS 및 PD HTTP 요청은 모두 현재 코어에서 처리되며, 스레드 간에 상태를 공유하지 않습니다.
- `clap_args`가 커맨드라인 파싱을 담당하며 `--version` / `--help`를 자동으로 제공합니다. 각 서브커맨드는 독립된 도움말 페이지를 가집니다.
- `serde_nt`는 NestedText 설정을 읽는 데 사용되며, 우선순위는 고정되어 있습니다: 커맨드라인 > 환경변수 > `.nt` 파일 > 기본값.
- 인증에는 평문, MD5 및 SCRAM-SHA-256(RFC 5802 / 7677)을 지원합니다.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full`과 `--no-tls`는 전송 보안을 제어하는 데 사용되며, 이 중 `--no-tls`의 우선순위가 가장 높습니다.
- 결과는 정렬된 테이블, CSV 또는 JSON 형식으로 통합 출력됩니다. JSON에서 정수, 실수 및 부울 값은 기본 타입을 유지하고, 그 외 모든 값은 문자열로 출력됩니다.
- 서버가 `42501`을 반환하면 프로세스는 0이 아닌 종료 코드로 종료되며, 실행 가능한 HINT 메시지를 출력합니다.

## 빌드 및 실행

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

직접 실행해도 됩니다:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## 전역 옵션

| 옵션 | 설명 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd 주소, 기본값 `127.0.0.1` |
| `--port <PORT>` | 포트, 기본값 `5432` |
| `--user <USER>` | 로그인 역할을 지정하며 `role@org` 형태로 작성 가능 |
| `--password <PASSWORD>` | 비밀번호; 미지정 시 `PGPASSWORD`를 읽음 |
| `--database <DATABASE>` | 대상 데이터베이스 |
| `--org <ORG>` | 세션 조직; `role@org` 내 조직보다 우선순위가 높음 |
| `--keyspace-prefix <PREFIX>` | API v2 키스페이스 접두사, 기본값 `anydb` |
| `--pd <PD>` | PD HTTP 주소, 기본값 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | 평문 전송을 강제하여 `sslmode` 무시 |
| `--format <FORMAT>` | `table`, `json`, `csv`; 기본값 `table` |
| `--config <PATH>` | `.nt` 구성 파일을 읽습니다 |

명시적으로 지정된 `--keyspace-prefix`는 `keyspace` 스타트업 파라미터로 anydbd에 전달되며, `keyspace` / `doctor` 서브커맨드가 PD API v2에 접근할 때에도 사용됩니다.

로그인 라우팅은 `pg/server`와 일치합니다:

1. `--org`는 `org` 스타트업 파라미터 및 `options=-c org=...`로 전달됩니다.
2. `--user role@org`는 복합 역할명을 서버에 직접 전달하여 파싱되도록 합니다.
3. TLS SNI에 `--host`를 사용합니다. 인증서가 `<org>.domain` 규칙을 충족할 경우, 서버는 가장 왼쪽 라벨에서 org를 파싱합니다.

## 구성 파일

NestedText 구성 예시:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout`은 `org create` / `org set-timeout`에서 타임아웃 파라미터를 명시적으로 지정하지 않은 경우에만 `statement_timeout`의 폴백 값으로 사용됩니다. CLI에는 전역 하드 상한이 없으며, 실제 적용되는 제한은 org, 데이터베이스, 역할, 세션 각 레벨 중 가장 작은 0이 아닌 값입니다.

## 하위 명령

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`는 반복 사용이 가능합니다. 인터랙티브 모드에서는 문장이 `;`로 끝나며, `\q`, `quit` 또는 `exit`로 세션을 종료할 수 있습니다. `RowDescription`과 `DataRow`는 프로토콜 레이가 직접 파싱하며, 테이블 모드는 열 너비를 계산하기 위해 행을 수집합니다. CSV / JSON 형식도 지원됩니다.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`는 기본적으로 로드 작업만 수행합니다. keyspace가 존재하지 않는 경우 `--auto-create`를 추가하여 `POST /pd/api/v2/keyspaces` 요청을 보낼 수 있습니다. 상태가 `ENABLED`가 아닌 경우, `state`는 0이 아닌 종료 코드를 반환합니다.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`는 현재 세션에서 `SET anydb.org`를 실행하지만, 이 설정은 프로세스 종료 후 유지되지 않습니다. 이후 명령에서는 `--org acme`를 명시적으로 전달해야 합니다.

타임아웃 파라미터에는 `ms`, `s`, `m`, `h`, `d` 접미사가 지원되며, `CREATE ORG ... WITH (...)` 또는 `ALTER ORG ... SET (...)`가 생성됩니다.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`이 현재 조직 상한을 초과하거나 조직 내부 상한을 `0`으로 설정하면, 서버는 `42501`을 반환합니다. CLI는 해당 오류를 그대로 표시하고, 수치를 낮추거나 `OrgAdmin`에 문의할 것을 권장합니다. `RESET`은 하위 레이어가 조직 상한을 재상속하도록 합니다.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

역할은 `SYS_META_ROLE`(물리 테이블 14)에 저장되며 조직별로 격리됩니다. 동일한 이름의 역할은 다른 조직에서 볼 수 없습니다. `--conn-limit`과 타임아웃 상한도 조직 상한에 의해 제약됩니다.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`는 `ORDER BY <pk>`(즉, `WHERE (pk...) > (last_pk...)`)를 통해 키셋 페이지네이션을 수행하며, O(1) 메모리로 행 단위 스트리밍 방식으로 256비트 결정론적 XOF 해시(`ihash`)를 계산합니다. 각 블록마다 행 수와 해시값을 비교하며, 처음 불일치가 발견되면 검증된 행 수를 출력하고 0이 아닌 종료 코드를 반환합니다. `--sslmode` / `--no-tls`는 양쪽에 동시에 적용됩니다.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, `pg_billing_usage_daily`에 대한 읽기 전용 쿼리입니다. 전역 형식이 `table`일 때 `export`는 자동으로 CSV로 대체됩니다. `--format json`을 사용하면 JSON으로 내보낼 수 있습니다.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD 버전, API v2 키스페이스 상태, Region 수, Store 목록(PD가 `slow_score`를 제공하는 경우 함께 확인) 및 PostgreSQL 포트의 평문 연결과 `SSLRequest` 응답을 순차적으로 확인합니다. PD, TiKV(Region 수 또는 Store 상태) 또는 PostgreSQL 탐지가 실패하거나, 키스페이스가 누락/비활성화되었거나, Store가 오프라인/묘비화되었거나, `slow_score`가 1을 초과하면 프로그램은 0이 아닌 종료 코드를 반환하지만, 전체 진단 출력은 여전히 생성됩니다.

## TLS 관련 설명

- `disable`: 평문 `StartupMessage`만 전송합니다.
- `allow`: 먼저 평문 `StartupMessage`를 전송합니다. 서버가 거부하면(예: `28000` 반환) 다시 연결하고 `SSLRequest`를 통해 TLS로 업그레이드합니다. libpq 동작과 일치합니다.
- `prefer`: 먼저 `SSLRequest`를 전송합니다. 서버가 수락하면 TLS로 업그레이드하고, 거부되거나 핸드셰이크가 실패하면 평문 연결로 대체합니다.
- `require`: TLS로 업그레이드해야 하지만 인증서는 검증하지 않습니다(libpq 의미와 일치).
- `verify-ca`: 인증서 체인은 검증하지만 호스트명은 검증하지 않습니다. `verify-full`: 인증서 체인과 호스트명을 모두 검증합니다. 먼저 `SSL_CERT_FILE`에서 루트 인증서를 읽고, 찾지 못하면 일반적인 시스템 인증서 번들(Debian, RHEL, Alpine 및 기타 경로)을 차례로 시도한 후, 최종적으로 `SSL_CERT_DIR` 디렉터리로 대체합니다.

## 알려진 제한 사항

- `repl slot-status`는 `pg_replication_slots`의 원시 LSN을 출력합니다. `pgoutput`과 TiKV `ResolvedTs`의 종단 간 지연 시간은 TiKV/CDC 런타임에 직접 연결해야 하지만, 본 CLI는 이러한 연결을 설정하지 않습니다.
- `doctor`는 PD, 키스페이스, 총 Region 수, Store 상태(PD가 제공하는 `slow_score` 포함) 및 PG 포트 도달성을 보고합니다. 테이블 수준의 Region 분포와 핫스팟 감지에는 추가적인 PD 통계 인터페이스가 필요합니다.

## 테스트

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

테스트 범위:

- `clap_args` 파싱, `serde_nt` 구성 우선순위, `--sslmode` / `--no-tls` 및 `role@org` 대상 형식.
- SQL 생성, 시간 파싱, JSON/CSV 포맷팅 및 해시 청킹 로직.
- `pg/net` 리스너를 기반으로 구축된 경량 PG Wire 모의 응답기: 평문 및 SCRAM-SHA-256 인증, `shell -c`, `billing current`, `org create` DDL 투과 검증 및 `42501` 투과를 지원합니다.
- `sslmode=allow`는 평문 연결이 `28000` 오류로 거부된 후 다시 연결하여 TLS로 업그레이드합니다. `hash_page` 오류가 발생하더라도 연결은 재사용할 수 있습니다.
- Store가 오프라인이거나 과부하 상태일 때, Region 수가 누락되었을 때, 또는 필요한 TLS가 거부되었을 때 `doctor`가 0이 아닌 종료 코드를 반환하는지 검증하기 위해 PD 및 PG 엔드포인트를 시뮬레이션합니다.
