# anydb_cli

`anydb`는 anydb의 통합 명령줄 진입점입니다. PostgreSQL v3를 위한 순수 Rust 기반 대화형 클라이언트이자 조직, 데이터베이스, 역할, 복제 및 과금 관리를 위한 원스톱 운영 도구입니다. 바이너리 이름은 `anydb`, 크레이트 이름은 `anydb_cli`이며, 임베디드 엔진과 병렬로 빌드할 수 있도록 의도적으로 `app/embed`에 의존하지 않습니다.

프로토콜 계층은 [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)의 프레임 구성 및 TLS 전송을 그대로 재사용하며, 시작 패킷, SCRAM-SHA-256, `RowDescription` 및 `DataRow` 인코딩/디코딩은 [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)의 기능을 활용합니다. 키스페이스 및 상태 확인 명령은 PD HTTP API v2를 통해 액세스되며 TiKV 클라이언트 런타임을 시작할 필요가 없습니다.

## 기능

- 단일 코어 `hio` 런타임에서는 연결, TLS 및 PD HTTP 요청이 모두 현재 코어에서 처리되며, 스레드 간에 공유 상태가 없습니다.
- `clap_args`는 명령줄 파싱을 처리하며 `--version` / `--help`를 자동으로 지원합니다. 모든 하위 명령은 자체 전용 도움말 페이지를 가집니다.
- `serde_nt`는 NestedText 구성을 읽습니다. 우선순위는 명령줄 > 환경 변수 > `.nt` > 기본값 순으로 고정됩니다.
- 인증은 평문, MD5 및 SCRAM-SHA-256(RFC 5802 / 7677)을 지원합니다.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` 및 `--no-tls`는 전송 보안을 제어하며, `--no-tls`가 가장 높은 우선순위를 가집니다.
- 결과는 정렬된 테이블, CSV 또는 JSON 형식으로 일관되게 출력됩니다. JSON에서는 정수, 부동 소수점, 불리언 값이 원본 타입을 유지하며, 그 외 모든 값은 문자열로 출력됩니다.
- 서버에서 `42501`이 반환되면 프로세스는 0이 아닌 종료 코드로 종료되고 실행 가능한 HINT를 출력합니다.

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
| `--user <USER>` | 로그인 역할 (`role@org` 형식으로 지정 가능) |
| `--password <PASSWORD>` | 비밀번호. 제공되지 않으면 `PGPASSWORD` 환경 변수를 읽습니다 |
| `--database <DATABASE>` | 대상 데이터베이스 |
| `--org <ORG>` | 세션 조직 (`role@org`에 포함된 조직보다 우선 적용) |
| `--keyspace-prefix <PREFIX>` | API v2 키스페이스 접두사, 기본값 `anydb` |
| `--pd <PD>` | PD HTTP 주소, 기본값 `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode`를 무시하고 평문 연결을 강제합니다 |
| `--format <FORMAT>` | `table`, `json`, `csv`; 기본값은 `table`입니다 |
| `--config <PATH>` | `.nt` 구성 파일을 읽습니다 |

명시적으로 제공된 `--keyspace-prefix`는 anydbd에 `keyspace` 시작 매개변수로 전송되며, 동시에 `keyspace` / `doctor` 하위 명령이 PD API v2에 액세스하는 데 사용됩니다.

로그인 라우팅은 `pg/server`와 일치합니다:

1. `--org`는 `org` 시작 매개변수와 `options=-c org=...`를 통해 전달됩니다.
2. `--user role@org`는 복합 역할 이름을 서버에 직접 전달하여 해결합니다.
3. TLS SNI는 `--host`를 사용합니다. 인증서가 `<org>.domain` 규약을 재정의하는 경우, 서버는 가장 왼쪽 레이블에서 org를 해결합니다.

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

`default_org_timeout`는 `org create` / `org set-timeout`에서 타임아웃 매개변수가 명시적으로 지정되지 않은 경우에만 `statement_timeout`의 대체값으로 사용됩니다. CLI는 전역 하드 캡을 적용하지 않으며, 실제 제한값은 org, 데이터베이스, 역할 및 세션 계층에서 가장 작은 0이 아닌 값입니다.

## 하위 명령

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`는 반복적으로 사용할 수 있습니다. 대화형 모드에서는 세미콜론 `;`으로 문장이 종료되며, `\q`, `quit`, 또는 `exit`로 세션이 종료됩니다. `RowDescription` 및 `DataRow`는 프로토콜 계층에서 직접 파싱됩니다. 테이블 모드는 열 너비를 계산하기 위해 행을 수집하며, CSV / JSON도 지원합니다.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`는 기본적으로 로드 전용으로 실행됩니다. keyspace가 없는 경우 `--auto-create`를 추가하여 `POST /pd/api/v2/keyspaces` 요청을 보내십시오. `state`는 상태가 `ENABLED`가 아닐 경우 0이 아닌 종료 코드를 반환합니다.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`는 현재 세션에서 `SET anydb.org`를 실행하며, 프로세스 종료 후에는 유지되지 않습니다. 이후 명령에서는 `--org acme`를 명시적으로 전달해야 합니다.

타임아웃 매개변수는 `ms`, `s`, `m`, `h`, `d` 접미사를 지원하며 `CREATE ORG ... WITH (...)` 또는 `ALTER ORG ... SET (...)`을 생성합니다.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` 명령이 현재 org의 상한을 초과하거나 org 내 상한을 `0`으로 설정할 경우, 서버는 `42501`을 반환합니다. CLI는 해당 코드를 그대로 표시하고 값을 낮추거나 `OrgAdmin`에 문의할 것을 제안합니다. `RESET`을 실행하면 하위 레이어가 org 상한을 다시 상속받게 됩니다.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

역할은 `SYS_META_ROLE`(물리적 테이블 14)에 저장되며 org별로 격리됩니다. 동일한 이름의 역할은 다른 org에서는 표시되지 않습니다. `--conn-limit` 및 타임아웃 상한도 org 상한선에 의해 동일하게 제한됩니다.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`는 `ORDER BY <pk>`(`WHERE (pk...) > (last_pk...)`)를 통해 키셋 페이징을 수행하며, 256비트 결정론적 XOF 해시(`ihash`)를 행 단위로 스트리밍하여 O(1) 메모리로 계산합니다. 각 블록에서 행 수와 해시를 비교하며, 첫 불일치 시 검증된 행 수를 출력하고 0이 아닌 종료 코드를 반환합니다. `--sslmode` / `--no-tls`는 양쪽 끝에 동시에 적용됩니다.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, `pg_billing_usage_daily`에 대한 읽기 전용 쿼리입니다. `export`는 전역 형식이 `table`인 경우 자동으로 CSV로 전환되며, JSON 형식으로 내보내려면 `--format json`을 사용하세요.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD 버전, API v2 키스페이스 상태, 리전 수, 스토어 목록(PD에서 제공하는 경우 `slow_score` 포함), PostgreSQL 포트에서의 평문 연결성 및 `SSLRequest` 응답을 순차적으로 확인합니다. PD, TiKV(리전 수 또는 스토어 상태) 또는 PostgreSQL 프로브가 실패하거나, 키스페이스가 누락 또는 비활성화되었거나, 스토어가 오프라인 또는 tombstone 상태이거나, `slow_score`가 1을 초과하는 경우 0이 아닌 종료 코드가 반환됩니다. 전체 진단 출력은 계속 생성됩니다.

## TLS 참고 사항

- `disable`: 평문 `StartupMessage`만 전송합니다.
- `allow`: 먼저 평문 `StartupMessage`를 전송합니다. 서버가 이를 거부하는 경우(예: `28000`), 다시 연결하여 `SSLRequest`를 통해 TLS로 업그레이드합니다. libpq와 일관됩니다.
- `prefer`: 먼저 `SSLRequest`를 전송합니다. 서버가 수락하면 TLS로 업그레이드하고, 거부되거나 핸드셰이크가 실패하면 평문으로 폴백합니다.
- `require`: TLS 업그레이드는 필수적이지만 인증서는 검증하지 않습니다(libpq 의미론과 일치).
- `verify-ca`: 인증서 체인은 검증하지만 호스트명은 검증하지 않습니다. `verify-full`: 체인과 호스트명을 모두 검증합니다. 루트 인증서는 먼저 `SSL_CERT_FILE`에서 읽어 오며, 그렇지 않으면 일반적인 시스템 번들(Debian, RHEL, Alpine 및 기타 경로)을 순차적으로 탐색하고, 최종 폴백으로 `SSL_CERT_DIR` 디렉터리를 사용합니다.

## 알려진 제한 사항

- `repl slot-status`는 `pg_replication_slots`에서 원시 LSN을 출력합니다. `pgoutput` 및 TiKV `ResolvedTs`의 종단 간 지연 시간은 TiKV/CDC 런타임에 대한 직접 연결이 필요하며, 이 CLI는 이를 설정하지 않습니다.
- `doctor`는 PD, 키스페이스, 총 리전 수, 스토어 상태(PD에서 노출하는 `slow_score` 포함) 및 PG 포트 도달 가능성을 보고합니다. 테이블별 리전 분포 및 핫스팟 감지에는 추가적인 PD 통계 인터페이스가 필요합니다.

## 테스트

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

테스트 범위:

- `clap_args` 파싱, `serde_nt` 구성 우선순위, `--sslmode` / `--no-tls`, `role@org` 대상 포맷팅.
- SQL 생성, 지속 시간 파싱, JSON/CSV 포맷팅 및 해시 청킹 로직.
- `pg/net` 리스너 기반으로 구축된 경량 모의 PG Wire 응답기: 평문 및 SCRAM-SHA-256 인증, `shell -c`, `billing current`, `org create` DDL 통과 검증, `42501` 패스스루.
- `sslmode=allow`는 평문이 `28000`으로 거부된 후 다시 연결하여 TLS로 업그레이드합니다. `hash_page` 오류 발생 후에도 연결은 재사용 가능합니다.
- Store가 오프라인 상태이거나 과부하 상태일 때, Region 수가 누락되었을 때, 또는 필수 TLS가 거부되었을 때 `doctor`가 0이 아닌 종료 코드를 반환하는지 확인하기 위해 PD 및 PG 엔드포인트를 시뮬레이션합니다.
