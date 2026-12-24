# anydb_pg_engine

임베디드 PostgreSQL 19 엔진. 이는 디렉터리, 세션, DDL, DML, 루틴, 보조 상태 및 논리적 복제를 라인 프로토콜 서버가 구동하는 단일 정적 모듈로 통합합니다.

## 해결된 문제

PostgreSQL의 실행 스택은 라인 프로토콜 자체보다 훨씬 방대합니다. 엔진과 프로토콜 서버를 동일한 애플리케이션 레이어 crate에 혼합하면 다른 엔진도 이 파서와 실행기에 링크해야 하므로, 애플리케이션 레이어가 계속 비대해지고 감사하기 어려워집니다.

이 crate는 PostgreSQL 엔진 부분만 유지합니다:

- 디렉터리 영속화, 디렉터리 구성 및 디스크립터 캐시
- 세션 실행: 전체 `parser -> plan -> exec -> sysview -> gen` 파이프라인
- DDL, DML, 파티션, 인덱스, 트리거 및 PL/pgSQL 루틴
- 보조 상태(HNSW, GIN, 전체 텍스트 검색, 스플)
- 양방향 논리적 복제 및 플러그인 확장 호스트

프로토콜과 무관한 Keyspace, 디렉터리 변경 구독, GC 및 구성은 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)에서 제공되며; 라인 프로토콜 서버는 `anydb_pg_server`에서 제공됩니다.

## 사용법

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`은 실제 조직 인증, 수신 복제, `pgoutput` 송신 및 라인 프로토콜 서버 유형에 연결됩니다; 애플리케이션 레이어는 스텁 코드 없이 직접 등록할 수 있습니다.

## 기능

- 특성 미활성화: 엔진 코어
- `mock`: 임베디드 TiKV/PD 에뮬레이터를 활성화하여 테스트 및 단일 노드 디버깅에 사용
- `pg_abi`: 네이티브 C 확장 호스트 연결
- `builtin_all` 및 개별 확장 특성(`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): 내장 확장 활성화

`mock`은 릴리스 빌드에서 제외됩니다.
