# anydbd

`anydbd`는 anydb의 서비스 데몬 프로세스입니다. `N`개의 작업 코어에 PostgreSQL 리스너를 바인딩하고, 독립된 Infra 코어에서 catalog CDC, GC 및 과금을 처리하며, 동시에 Prometheus 관리 엔드포인트를 제공합니다.

단일 머신 또는 컨테이너 내에서 멀티테넌트 PostgreSQL 호환 서비스를 실행해야 하는 시나리오를 대상으로 합니다. 각 작업 코어는 자체 `SO_REUSEPORT` 리스너에 바인딩되며 중앙 스케줄러가 없습니다. 각 세션은 단 하나의 코어에만 속합니다.

실제 클러스터는 `server::run_topology`를 통해 시작됩니다. `anydb::run_topology`가 `N + 1` 바인딩 토폴로지(Infra 코어 + 작업 코어)를 생성하며, 각 작업 코어는 자체 리스너에 바인딩됩니다. 첫 번째 작업 코어는 관리 엔드포인트도 함께 담당합니다. `--mock` 구성은 여전히 단일 스레드 `serve`를 사용하며, 결정론적 테스트에서 직접 구동할 수 있습니다.

여러 엔진 기능을 동시에 활성화하면 동일한 작업 코어는 PostgreSQL 리스너에 바인딩하는 것 외에도 `EngineModuleSpi` 디스크립터에 따라 나머지 엔진의 기본 포트(MariaDB `3306`, Oracle `1521`, Valkey `6379`)를 바인딩합니다. 모든 프로토콜은 동일한 `hio` 이벤트 루프를 공유합니다. PostgreSQL이 아닌 엔진의 프로토콜 처리는 각 서비스 crate에서 나중에 연결되며, 현재 어셈블리는 리스닝, 작업 코어 수 및 정상 종료를 담당합니다.

`pg` 기능을 활성화하면 Wire 서비스와 관리 엔드포인트가 함께 활성화됩니다. `mariadb`, `oracle` 또는 `valkey`만 활성화하면 `serve`는 해당 엔진의 기본 포트만 바인딩하며 관리 엔드포인트는 사용할 수 없습니다. 각 단일 기능은 독립적으로 컴파일할 수 있으며, 관련 없는 프로토콜 스택을 함께 가져오지 않습니다.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock`은 프로세스 내 결정론적 클러스터를 사용하며 개발 및 통합 테스트에 적합합니다. 이 파라미터가 없으면 `--pd-endpoint-li`를 읽어 PD를 통해 keyspace를 분석하고 store를 발견한 후 실제 TiKV 클라이언트를 생성합니다.

프로세스를 중지하려면 `SIGTERM` 또는 `SIGINT`를 사용합니다. 서비스는 새로운 연결 수신을 중단하고, 유휴 연결은 `FATAL 57P01`을 받은 후 닫힙니다. 여전히 활성 상태인 세션은 최대 `--shutdown-grace-ms`만큼 대기하며, 시간 초과 시 중단 토큰을 통해 롤백하고 리소스를 회수합니다.

`/metrics`의 `anydb_conn{state="active"|"idle"}`은 각 `ServerStat`에서 가져온 값으로, 현재 세션 및 대기 중인 연결 수를 반영하며 문 실행 횟수를 나타내지 않습니다.

## 명령줄

- `--config <PATH>`: `.nt` 구성 파일을 읽습니다.
- `--keyspace <NAME>`: API v2 keyspace 이름. 기본값은 `anydb`입니다.
- `--keyspace-id <24-BIT>`: 명시적인 keyspace 식별자.
- `--auto-create-keyspace <true|false>`: keyspace가 없을 때 PD API v2를 통해 생성. 기본적으로 활성화되어 있으며, 명시적으로 `false`로 설정하면 기본값을 덮어씁니다.
- `--worker-core-cnt <N>`: SQL 작업 코어 수. 추가로 1개의 Infra 코어가 있습니다.
- `--pin-cpu-li <0,2,4>`: 명시적인 CPU 바인딩 목록.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` 생성 기간 템플릿. 기본값 `0`은 제한이 없음을 의미합니다.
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
- `--mock`: 프로세스 내 결정론적 클러스터를 사용합니다.

우선순위는 고정되어 있습니다: 명령줄 > `.nt` 파일 > 내장 기본값.

## 설정 파일

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries`와 `autoid.max_entry` 모두 사용 가능하며, 둘은 동등합니다.

`default_tenant_timeout`은 `CREATE TENANT`에서 명시적으로 한도를 지정하지 않았을 때의 생성 기간 템플릿에만 영향을 미치며, 런타임 시 하드 한계값이 아닙니다.

## 관리 인터페이스

- `GET /healthz`: 레디니스 체크, `ok` 반환.
- `GET /livez`: 라이브니스 체크, `ok` 반환.
- `GET /metrics`: Prometheus 텍스트 형식. 연결 수, TSO 지연 시간, TiKV `slow_score`, CDC 지연 시간, 과금 플러시, paging/bucket 롤백, 잠금 해석, Region 재시도 및 복제 지연 시간을 포함합니다. 연결 수와 요청 건수는 워커 코어의 실시간 카운터에서 가져오므로, 조회 후 즉시 변경됩니다.

각 관리 인터페이스 연결은 독립된 태스크에서 처리됩니다. 요청 헤더 읽기에는 타임아웃이 적용되며, 동시 연결 수에 상한이 있습니다. 느린 클라이언트가 `/metrics`, `/healthz`, `/livez`의 처리를 차단하지 않습니다.

## 네트워크 및 커널

리스너는 `SO_REUSEPORT`와 `TCP_DEFER_ACCEPT`를 활성화하고, 연결에 대해 keep-alive 및 최선을 다해 적용하는 `TCP_USER_TIMEOUT`을 설정합니다. `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl 자동 튜닝에만 의존하며 `SO_RCVBUF`를 제한하지 않아 수신 윈도우 자동 튜닝이 비활성화되는 것을 방지합니다.
