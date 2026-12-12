# anydb_pg_engine

프로세스 내 PostgreSQL 19 엔진입니다. 디렉터리, 세션, DDL, DML, 루틴, 2계층 상태 및 로직 복제를 조합하여 라인 프로토콜 서버가 구동할 수 있는 정적 모듈로 구성합니다.

## 어떤 문제를 해결하는가

PostgreSQL의 실행 스택은 라인 프로토콜 자체보다 훨씬 큽니다. 엔진과 프로토콜 서버를 하나의 애플리케이션 계층 패키지에 혼합하면 다른 엔진이 이 파서와 실행기에 강제로 연결되어야 하며, 애플리케이션 계층이 검토하기 어려울 정도로 비대해집니다.

이 crate는 PostgreSQL 엔진 부분만 유지합니다.

- 디렉터리 영속화, 테넌트 디렉터리 및 디스크립터 캐시
- 세션이 `parser -> plan -> exec -> sysview -> gen` 전체 경로를 실행
- DDL, DML, 파티션, 인덱스, 트리거 및 PL/pgSQL 루틴
- 2계층 상태(HNSW, GIN, 전체 텍스트 검색, 스플래시)
- 양방향 로직 복제 및 플러그인 확장 호스트

프로토콜과 무관한 Keyspace, 디렉터리 변경 구독, GC 및 구성은 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)에서 제공되며, 라인 프로토콜 서버는 `anydb_pg_server`에서 제공됩니다.

## 사용 방법

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`은 실제 테넌트 인증, 수신 복제, `pgoutput` 송신 및 라인 프로토콜 서버 유형을 바인딩하며, 애플리케이션 계층에서 플레이스홀더 구현 없이 직접 등록할 수 있습니다.

## 기능

- 기본 기능: 엔진 본체
- `mock`: 프로세스 내 TiKV/PD 시뮬레이터를 활성화하여 테스트 및 단일 머신 디버깅에 사용합니다
- `pg_abi`: 네이티브 C 확장 호스트에 연결합니다
- `builtin_all` 및 개별 확장 기능(`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): 내장 확장을 활성화합니다

`mock`은 릴리스 빌드에 포함되지 않습니다.
