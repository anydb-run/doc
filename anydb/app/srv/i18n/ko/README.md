# anydbd

`anydbd`는 anydb의 서비스 데몬 프로세스입니다. `N`개의 작업 코어에 PostgreSQL 리스너를 바인딩하고, 독립된 Infra 코어에서 catalog CDC, GC 및 과금을 처리하며, 동시에 Prometheus 관리 엔드포인트를 제공합니다.

단일 머신 또는 컨테이너 내 여러 조직의 PostgreSQL 호환 서비스를 실행해야 하는 시나리오를 대상으로 합니다. 각 작업 코어는 자체 `SO_REUSEPORT` 리스너에 바인딩되며 중앙 스케줄러가 없습니다. 각 세션은 단 하나의 코어에만 속합니다.

실제 클러스터 시작 시 `server::run_topology`를 경유합니다. `anydb::run_topology`이 `N + 1` 바인딩 토폴로지(Infra 코어 + 작업 코어)를 생성하며, 각 작업 코어는 자체 리스너에 바인딩되고 첫 번째 작업 코어는 관리 엔드포인트도 함께 처리합니다.

여러 엔진 기능을 동시에 활성화하면 동일한 작업 코어는 PostgreSQL 리스너에 바인딩하는 것 외에도 `EngineModuleSpi` 디스크립터에 따라 나머지 엔진의 기본 포트(MariaDB `3306`, Oracle `1521`, Valkey `6379`)를 바인딩합니다. 모든 프로토콜은 동일한 `hio` 이벤트 루프를 공유합니다. PostgreSQL이 아닌 엔진의 프로토콜 처리는 각 서비스 crate에서 나중에 연결되며, 현재 어셈블리는 리스닝, 작업 코어 수 및 정상 종료를 담당합니다.

`pg` 기능을 활성화하면 Wire 서비스와 관리 엔드포인트가 함께 활성화됩니다. `mariadb`, `oracle` 또는 `valkey`만 활성화하면 `serve`는 해당 엔진의 기본 포트만 바인딩하며 관리 엔드포인트는 사용할 수 없습니다. 각 단일 기능은 독립적으로 컴파일할 수 있으며, 관련 없는 프로토콜 스택을 함께 가져오지 않습니다.

## 조직 관리 및 컴퓨팅 그룹

전용 배포 시 `ANYDB_VALKEY_PLANE=sys`로 설정하여 조직 디렉터리를 개방하거나, `usage`로 설정하여 해당 조직의 사용량 조회를 개방할 수 있습니다. 두 기능은 각각 독립적으로 배포되며 독립적인 키 공간과 자격 증명을 사용합니다. 시작 시 반드시 `ANYDB_VALKEY_PASSWORD`를 제공해야 합니다. 용도가 설정되지 않은 경우 일반 리스너는 이러한 명령을 제공하지 않습니다. `SELECT`로는 용도를 전환할 수 없습니다. 자세한 내용은 [관리 인터페이스](https://atomgit.com/anydb/anydb/tree/main/app/admin/api)를 참조하십시오.

조직 비활성화 상태는 시스템 키스페이스에 저장됩니다. PostgreSQL 디렉터리와 시스템 디렉터리가 분리된 경우, 워커 노드는 조직 메타데이터를 추가로 구독하고 각자의 진행도에 따라 구독을 복구합니다. Valkey는 시스템 변경 스트림을 재사용합니다. 비활성화 커밋 후 각 노드는 통지를 받은 후에야 기존 연결을 닫습니다. 독립 배포된 관리 계정과 사용량 읽기 계정은 별도로 권한을 취소해야 합니다.

프로토타입은 새로운 조직 및 데이터베이스 레코드 형식을 사용합니다. 버전 전환 시 빈 키스페이스를 사용하고 계산 그룹과 계정 권한을 다시 초기화합니다. 서비스는 기존 데이터를 자동으로 마이그레이션하지 않습니다.

`ANYDB_POLICY_SOCKET`과 `ANYDB_POLICY_PASSWORD`를 동시에 설정하여 PostgreSQL과 Valkey 워커 코어가 로컬 소켓을 통해 관리 DB를 읽도록 합니다. 먼저 `anydb_admin::AdminExt::set_policy_password`로 서비스 읽기 전용 계정을 활성화합니다. 변수가 하나라도 누락되거나 비어 있으면 오류가 발생합니다. 둘 다 미설정 시 로컬 기본 그룹을 사용하며, 단일 요청의 CPU 시간 제한은 1초입니다.

각 워커 코어는 조직별 및 바인딩된 사용자별 시간 제한을 캐시합니다. 미바인딩 사용자는 읽기 전용 그룹 1을 사용합니다. 플랫폼은 숫자 그룹 번호로 `group` 해시를 구성하며, 조직 계정은 읽기 전용입니다. 첫 읽기 시 동시 요청을 병합하고, 캐시 히트 시 관리 DB를 대기할 필요가 없습니다. 활성 사용자는 캐시가 2.5초 만료 시 백그라운드 리프레시를 트리거하고, 5초 만료 시 반드시 새 값을 가져와야 합니다. 유휴 사용자는 폴링을 트리거하지 않습니다.

그룹 읽기에는 최대 2초의 대기(큐잉)가 포함되며, 대기 시간은 비즈니스 CPU에 계산되지 않습니다. 유효한 정책이 없는 경우 실행을 거부하며, PostgreSQL은 열린 트랜잭션을 롤백합니다. 이미 시작된 요청은 기존 예산을 그대로 사용합니다. 그룹 설정 변경은 DB 권한이나 과거 사용량에 영향을 주지 않습니다.

## 사용자 정의 플러그인

`ServerApp`은 기본적으로 현재 활성화된 모든 내장 확장을 로드하며, 그 위에 사용자 정의 확장을 추가할 수 있습니다. 상태가 없는 플러그인은 `with_auto_plugin`에 의해 시작 시 자동으로 설치되며, `with_plugin`은 확장을 등록만 하고 `CREATE EXTENSION`을 기다립니다.

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "사용자 정의 확장 예시")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` 등 코어 내부 상태를 보유하는 플러그인은 `with_plugin_factory` 또는 `with_auto_plugin_factory`를 사용합니다. 팩토리 클로저는 코어 간에 전달되며, 플러그인 인스턴스 자체는 `Send`를 요구하지 않고 각 작업 코어에서 다시 생성됩니다.

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

전체 예시는 `examples/custom_plugin.rs`를 참조하십시오.

필요하지 않은 내장 확장은 `Cargo.toml`에서 제거하면서 필요한 엔진 기능은 유지할 수 있습니다.

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` 중에서 활성화하는 것만 포함됩니다. 활성화되지 않은 확장과 그 종속성은 바이너리에 포함되지 않습니다.

## 빌드 및 실행

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

먼저 PD와 TiKV를 시작합니다. `--pd-endpoint-li` 또는 구성 파일로 PD 주소를 지정합니다. 서비스는 PD를 통해 키스페이스를 해석하고 TiKV에 연결하며, 키스페이스를 처음 생성할 때 `--auto-create-keyspace`를 활성화해야 합니다.

프로세스를 중지하려면 `SIGTERM` 또는 `SIGINT`를 사용합니다. 서비스는 새로운 연결 수신을 중단하고, 유휴 연결은 `FATAL 57P01`을 받은 후 닫힙니다. 여전히 활성 상태인 세션은 최대 `--shutdown-grace-ms`만큼 대기하며, 시간 초과 시 중단 토큰을 통해 롤백하고 리소스를 회수합니다.

`/metrics`의 `anydb_conn{state="active"|"idle"}`은 각 `ServerStat`에서 가져온 값으로, 현재 세션 및 대기 중인 연결 수를 반영하며 문 실행 횟수를 나타내지 않습니다.

### 디버그 빌드

워크스페이스에서 `anydb_srv`의 개발 및 테스트 빌드는 1단계 최적화를 활성화하고 디버그 어설션과 예외 스택 언와인딩을 유지합니다. 이를 통해 전체 프로토콜 빌드의 스택 언와인딩 테이블 크기를 줄여 macOS 컴팩트 언와인딩 포맷의 오프셋 범위를 초과하는 것을 방지합니다.

`cargo build -p anydb_srv --all-features --bin anydbd`로 서버를 빌드한 후 `size -m target/debug/anydbd`를 실행하여 `__eh_frame` 크기를 확인할 수 있습니다.

## 명령줄

- `--config <PATH>`: `.nt` 구성 파일을 읽습니다.
- `--keyspace <NAME>`: API v2 keyspace 이름. 기본값은 `anydb`입니다.
- `--keyspace-id <24-BIT>`: 명시적인 keyspace 식별자.
- `--auto-create-keyspace <true|false>`: keyspace가 없을 때 PD API v2를 통해 생성. 기본적으로 활성화되어 있으며, 명시적으로 `false`로 설정하면 기본값을 덮어씁니다.
- `--worker-core-cnt <N>`: SQL 작업 코어 수. 추가로 1개의 Infra 코어가 있습니다.
- `--pin-cpu-li <0,2,4>`: 명시적인 CPU 바인딩 목록.
- `--default-org-timeout <MS>`: `CREATE ORG` 생성기 템플릿으로, 기본값 `0`은 제한 없음을 의미합니다.
- `--tls-mode <disabled|allow|require>`: 전송 보안 모드. 명시적으로 `disabled`로 설정하면 인증서 쌍에 의해 `allow`로 변경되지 않습니다.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: 서버 측 인증서 및 개인 키.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: 평문 및 독립 TLS 리스닝 주소. 둘 다 동시에 활성화됩니다.
- `--admin-listen <ADDR>`: 관리 엔드포인트 주소. 기본값은 `127.0.0.1:9187`입니다.
- `--pg-port <PORT>`: 로컬 소켓 파일명에 포함되는 포트.
- `--uds-dir <DIR>`: 로컬 소켓 디렉터리. 설정 시 `.s.PGSQL.<port>`를 추가로 리스닝합니다.
- `--shutdown-grace-ms <MS>`: 종료 유예 기간. 기본값은 `30000`입니다.
- `--grpc-compression <none|gzip>` 및 `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC 압축.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID 캐시.
- `--pd-endpoint-li <A,B>`: 쉼표로 구분된 PD 주소.

우선순위는 고정되어 있습니다: 명령줄 > `.nt` 파일 > 내장 기본값.

## 설정 파일

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries`와 `autoid.max_entry` 모두 사용 가능하며, 둘은 동등합니다.

`default_org_timeout`은 `CREATE ORG`에서 한도를 명시하지 않은 경우의 생성기 템플릿에만 영향을 주며, 런타임 하드 상한선이 아닙니다.

## 사용량 배치 쓰기

`usage.flush_interval_ms`는 백그라운드에서 TiKV에 사용량을 쓰는 간격을 제어하며, 기본값은 60초입니다. 쿼리는 계산 그룹별로 CPU 시간 제한을 실시간으로 검사합니다. 두 설정은 독립적입니다.

비즈니스 DB는 안정된 사용자 ID 기준으로 스레드 CPU 나노초를 집계하며, 식별 불가능한 사용자는 별도 항목으로 나열합니다. 스토리지는 각 프로세스의 로컬 순수 변경량으로 계산하며, 매 분마다 증감치가 128 MB에 도달했는지 확인하고 나머지는 UTC 정각에 커밋합니다. 조직 디렉터리와 사용량 쿼리 전용 DB는 과금 큐에 연결되지 않습니다. 관리 콘솔에서 역할별 표시하는 진단 통계는 더 이상 과금 DB에 기록되지 않습니다.

동일한 콜렉터가 각 조직의 증분을 병합하며, 첫 항목을 수신한 시점부터 계시합니다. 지속 쿼리는 커밋을 지연시키지 않습니다. 유휴 시에는 DB 사용량을 쓰지 않으며, 각 엔진의 각 노드는 정각에만 커밋 진행을 갱신합니다. 쓰기 대기 항목이 용량의 절반에 도달하거나, 명시적 플러시 또는 정상 종료 시에는 미리 커밋을 시도합니다. 한 번의 플러시는 대상 키스페이스별로 청크를 나누며, 실패 시 배치 번호를 재사용하여 재시도합니다.

단일 이벤트 루프 PostgreSQL 서비스는 10초 간격의 하트비트와 함께 증분을 수집하고 기한 도래 여부를 확인합니다. 기본 구성에서 하트비트를 방금 놓친 증분은 약 70초 후야 쓰기가 시작될 수 있습니다. 멀티코어 서비스는 증분을 수신하면 콜렉터를 깨웁니다.

멀티코어 PostgreSQL이 종료될 때는 워커 코어 완료와 남은 증분 수신을 대기합니다. Valkey는 비즈니스 리스닝 전에 작성자 측 등록을 대기하며, 정상 종료 시 최대 1초까지 큐를 비웁니다. 타임아웃에도 수신된 데이터를 커밋하는 시도를 하되 미보고 상태를 유지합니다. 프로세스 비정상 종료 시 미커밋 증분이 손실될 수 있습니다. 간격을 줄이면 정상 작동 중 리스크 윈도우를 줄일 수 있으나 쓰기 횟수도 증가합니다.

## DB별 사용량 게시

신뢰 백그라운드가 `server::ledger::publish_database`를 호출하며, 비즈니스 키스페이스의 사용량 스토리지, 과금 DB 연결, 디렉터리로 검증된 DB 개설 영수증, `end_hour`를 전달합니다. 각 DB는 하나의 게시 작업이 시간순으로 처리합니다. 일반 쿼리는 과금 DB에 연결하지 않습니다.

- `end_hour`은 통계에 포함되지 않는 마감 시간입니다. UTC 달 기준으로 누적하며, 익월 1일 0시를 전월 마감에 사용합니다.
- 비즈니스 엔진의 TiKV 스냅샷에서 노드 진행도를 자동으로 읽습니다. 등록 중, 활성, 미보고 노드 모두 대조에 참여합니다. 요청의 마감 시각이 가장 느린 노드의 확인 시각을 초과하면 게시를 거부합니다. `TiKvUsageStore::source_progress`로 문제를 추적합니다. 백그라운드 자동 스케줄링 및 미보고 보정은 아직 연동되지 않았습니다.
- 기본 사용자는 유휴 상태에서도 0값을 유지합니다. 미귀속 사용량은 사용자 ID 0으로 별도 나열합니다. DB 전체 집계와 내역은 동일 한 번의 읽기에서 가져오므로 중복 과금할 수 없습니다. 게시 실패 시 먼저 동일 배치를 재시도합니다.

저장소 루트 디렉터리에서 `./app/admin/test.sh --ledger`를 실행합니다. Docker 테스트 이미지, `valkey-server`, `valkey-cli`가 필요합니다. `VALKEY_SERVER`로 프로그램 경로를 지정할 수 있습니다. 스크립트는 임시 TiKV와 Valkey를 시작하여 이중 노드 재실행, 월 초월 용량, 누락 보고서 거부, 읽기 전용 쿼리를 검증한 후 종료 시 정리합니다. `ANYDB_TEST_PD`를 지정하면 외부 테스트 클러스터를 재사용하고 해당 클러스터의 테스트 데이터를 유지합니다.

## Valkey 백그라운드 정리 검증

`cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`를 실행하여 재시작 후 밀린 작업이 모두 처리되는지, 각 라운드가 상한에 도달한 후 즉시 계속되는지, 유휴 상태일 때 스캔이 중단되는지 확인합니다. 소규모 데이터는 키별로 하나씩 삭제하고, 대규모 데이터는 통합하여 정리할 수 있습니다. 테스트 시 정리 대기 큐를 확인해야 하며, 전체 구간에서 삭제된 횟수로 처리된 작업 수나 저장 공간 사용량을 추산해서는 안 됩니다.

## 관리 인터페이스

- `GET /healthz`: 레디니스 체크, `ok` 반환.
- `GET /livez`: 라이브니스 체크, `ok` 반환.
- `GET /metrics`: Prometheus 텍스트 형식. 연결 수, TSO 지연 시간, TiKV `slow_score`, CDC 지연 시간, 과금 플러시, paging/bucket 롤백, 잠금 해석, Region 재시도 및 복제 지연 시간을 포함합니다. 연결 수와 요청 건수는 워커 코어의 실시간 카운터에서 가져오므로, 조회 후 즉시 변경됩니다.

각 관리 인터페이스 연결은 독립된 태스크에서 처리됩니다. 요청 헤더 읽기에는 타임아웃이 적용되며, 동시 연결 수에 상한이 있습니다. 느린 클라이언트가 `/metrics`, `/healthz`, `/livez`의 처리를 차단하지 않습니다.

## 네트워크 및 커널

리스너는 `SO_REUSEPORT`와 `TCP_DEFER_ACCEPT`를 활성화하고, 연결에 대해 keep-alive 및 최선을 다해 적용하는 `TCP_USER_TIMEOUT`을 설정합니다. `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl 자동 튜닝에만 의존하며 `SO_RCVBUF`를 제한하지 않아 수신 윈도우 자동 튜닝이 비활성화되는 것을 방지합니다.
