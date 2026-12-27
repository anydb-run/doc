# anydb

`anydb`는 AnyDB 임베디드 엔진 어셈블리 및 프로토콜 진입점 패키지입니다. `anydb_runtime`, `anydb_pg_engine`, `anydb_pg_server` 위에 순수 정적 디스패치의 `PgModule` 모듈 등록과 `PgProtocolServer` 프로토콜 서비스 어셈블리를 제공하여, 데몬 `anydb_srv`와 프로세스 내 호출자가 공유할 수 있게 합니다.

프로토콜과 무관한 5개 뷰 키스페이스, 제어면 카탈로그, CDC 무효화 구독, 과금 및 GC 안전점 조정은 `anydb_runtime`(`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`)이 담당합니다. PostgreSQL 19 엔진 컨텍스트, SQL 세션 및 논리 복제 백엔드는 `anydb_pg_engine`(`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`)이 담당하고, 스토리지 액세스는 모두 `anydb_spi_kv::KvStore` 정적 인터페이스를 통해 연결됩니다.

## 모듈 및 프로토콜 어셈블리

```rust
use std::{net::SocketAddr, rc::Rc};

use anydb::{
  PgModule, PgProtocolServer, module_addr, module_desc, open_protocol_server, server_module_set,
};
use anydb_pg_engine::{AnyDbConfig, EngineCtx, cdc_feed::BackgroundCdcFeed};
use anydb_pg_net::NetCfg;
use anydb_pg_server::ServerCfg;
use anydb_spi_kv::KvStore;

fn build_pg_server<B: KvStore + Clone + 'static>(
  store: B,
  base_addr: SocketAddr,
) -> Result<(SocketAddr, PgProtocolServer<B, BackgroundCdcFeed>), Box<dyn core::error::Error>> {
  let desc = module_desc::<PgModule>();
  let listen_addr = module_addr(base_addr, desc);
  let _modules = server_module_set();

  let engine = Rc::new(EngineCtx::from_backend(store, &AnyDbConfig::default())?);
  let srv = open_protocol_server::<B, BackgroundCdcFeed>(
    engine,
    None,
    ServerCfg::default(),
    NetCfg::default(),
  )?;
  Ok((listen_addr, srv))
}
```

## 핵심 내보내기

- `PgModule`: `anydb_pg_engine`에서 온 PostgreSQL 프로토콜 모듈 설명으로, 기본 포트는 `5432`이고 키스페이스 접미사는 `"pg"`입니다.
- `EngineModuleDesc`: `engine: EngineId`, `default_port: u16`, `keyspace_suffix: &'static str`를 포함하며, `module_desc::<M>()`로 투영하고 `module_li()`에서 현재 컴파일로 활성화된 모듈을 열거합니다.
- `module_addr`: 주어진 리스닝 주소 `base`의 IP와 `EngineModuleDesc::default_port`를 기반으로 모듈 리스닝 주소를 생성합니다.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` 기반의 정적 디스패치 프로토콜 서비스 타입으로, `anydb_spi_net::ProtocolServerSpi`를 구현합니다.
- `open_protocol_server`: `Rc<EngineCtx<B>>`, 선택적 기본 테넌트 `default_org`, `ServerCfg`, `NetCfg`로 `PgProtocolServer<B, C>`를 어셈블리합니다.
- `server_module_set`: `PgModule`을 포함하는 컴파일 시 정적 `ServerModuleSet`을 구성합니다.

## 기능 스위치

현재 패키지는 PostgreSQL 내장 확장 및 ABI 스위치만 노출합니다(기본 활성화 `default = ["builtin_all", "pg_abi"]`).

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext`를 동시에 활성화합니다.
- `pg_abi`: `anydb_pg_engine/pg_abi`를 그대로 전달하여 활성화합니다.

## 구성 및 스토리지 아키텍처

임베디드 및 런타임 구성 `AnyDbConfig`는 `anydb_runtime`(및 `anydb_pg_engine` 재내보내기)에서 정의하며, 로컬 데이터 디렉터리 `data_dir`, 다중 노드 피어 엔드포인트 `peer_endpoint_li`, 키스페이스 접두사 `keyspace`, 코어 스케줄링 `worker_core_cnt` / `pin_cpu_li`, 연산자 메모리 `work_mem` 및 페이징 창 `paging_min` / `paging_max`, 기본 타임아웃 템플릿 `default_org_timeout`, AutoID 캐시 `autoid`, `on_conflict_defer_autoid`, TLS 리스닝 정책(`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), 그리고 계량 플러시 파라미터 `usage_flush_interval_ms` / `usage_hourly_retention_day`를 포함합니다.

모든 키스페이스 뷰와 트랜잭션 읽기/쓰기는 `anydb_spi_kv::KvStore` 정적 제네릭을 통해 연결됩니다:

- 운영 데몬 프로세스에서는 `anydb_srv`가 샤드 리스와 객체 스토리지 링크(`ShardMgr` + `KvRpcClient` + `ObjStore`)를 통해 `KvStore` 어댑터를 구현합니다;
- 테스트 및 임베디드 검증에서는 `KvStore`를 구현한 스토리지 인스턴스(예: `anydb_mock_kv::spi::ScopedMemKvStore`)를 직접 전달하여 `EngineCtx::from_backend`, `SessionHandle` 또는 `AnyDbBuilder`와 함께 단일 코어 또는 다중 코어 토폴로지를 구축할 수 있습니다.

주요 구성 제약 사항:

- `default_org_timeout`는 `CREATE ORG`로 테넌트를 생성할 때의 기본 템플릿으로만 사용되며, 기본값 `0`은 제한 없음을 의미합니다. 세션 유효 타임아웃은 테넌트, 데이터베이스, 역할, 세션 4개 계층의 0이 아닌 구성값 중 가장 작은 값입니다.
- `tls_mode`의 기본값은 `TlsMode::Disabled`입니다. `tls_cert` / `tls_key` 인증서 쌍만 구성해도 TLS가 자동으로 켜지지 않으며, `TlsMode::Require`는 인증서와 개인 키를 모두 제공해야 합니다.
- `worker_core_cnt`는 `1` 이상이어야 하며, `paging_min`은 `paging_max`를 초과할 수 없습니다.
