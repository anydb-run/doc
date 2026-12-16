# anydb_pg_engine

인프로세스 PostgreSQL 19 엔진입니다. 카탈로그, 세션, DDL, DML, 루틴, 2단계 상태 및 논리적 복제를 와이어 프로토콜 서버에 의해 구동되는 정적 모듈로 통합합니다.

## 해결하는 문제

PostgreSQL의 실행 스택은 와이어 프로토콜 자체보다 훨씬 큽니다. 엔진과 프로토콜 서버를 단일 애플리케이션 레이어 크레이트로 통합하면 다른 엔진들이 이 파서와 실행기를 링크해야 하므로 애플리케이션 레이어가 비대해져 감사하기 어려워집니다.

이 크레이트는 PostgreSQL 엔진 부분만 유지합니다:

- 카탈로그 영속성, 조직 카탈로그 및 디스크립터 캐시
- 세션 실행: 전체 `parser -> plan -> exec -> sysview -> gen` 파이프라인
- DDL, DML, 파티셔닝, 인덱스, 트리거 및 PL/pgSQL 루틴
- 2단계 상태(HNSW, GIN, 전체 텍스트 검색, 스플)
- 양방향 논리적 복제 및 플러그인 확장 호스트

프로토콜에 무관한 Keyspace, 카탈로그 변경 구독, GC 및 구성은 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)에서 제공되며, 와이어 프로토콜 서버는 `anydb_pg_server`에서 제공합니다.

## 사용법

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`은 실제 조직 인증, 인바운드 복제, `pgoutput` 아웃바운드 및 와이어 프로토콜 서버 유형을 연결합니다. 애플리케이션 레이어는 이를 직접 등록하므로 플레이스홀더 스텁이 필요 없습니다.

## 기능

- 기능 없음: 엔진 코어
- `mock`: 테스트 및 단일 노드 디버깅을 위한 인프로세스 TiKV/PD 시뮬레이터 활성화
- `pg_abi`: 네이티브 C 확장 호스트 연결
- `builtin_all` 및 개별 확장 기능(`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): 내장 확장 활성화

`mock`은 릴리스 빌드에서 제외됩니다.
