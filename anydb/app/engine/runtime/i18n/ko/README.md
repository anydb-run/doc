# anydb_runtime

각 코어가 공유하는 프로토콜 독립형 클러스터 런타임입니다. PostgreSQL, MariaDB, Oracle 및 Valkey 프론트엔드가 이 계층을 공용으로 사용하여 어느 프론트엔드도 다른 프로토콜 패키지에 역방향으로 의존하지 않도록 합니다.

## 어떤 문제를 해결하는가

컴퓨팅 노드의 각 코어는 Keyspace를 파싱하고, 디렉터리를 열고, 조직 및 사용량을 읽으며, 디렉터리 변경 사항을 구독하고, GC 안전 지점을 진행해야 합니다. 이러한 기능은 와이어 프로토콜과 무관하며, 프로토콜 패키지 내부에 두면 엔진 간 상호 의존을 초래합니다.

이 crate는 프로토콜 독립 부분만 유지합니다:

- 5개 뷰 Keyspace 파싱(`<prefix>_sys` 및 네 개의 `<prefix>_<engine>`)
- 디렉터리, 조직 평면 및 엔진 간 사용량 집계
- 순서 있는 디렉터리 변경 구독 및 코어 간 무효화 투영
- PD 안전 지점 등록 및 디렉터리 GC 큐 진행

## 사용 방법

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

실제 클러스터는 `CoreClusterRuntime::connect_real`을 사용하며, 나머지 인터페이스는 동일합니다.

## 특성

- 빈 특성: 실제 TiKV/PD 경로만 포함
- `mock`: 프로세스 내 TiKV/PD 시뮬레이터를 활성화하여 테스트 및 단일 머신 디버깅에 사용
- `sql`: 프로토콜 독립형 SQL 실행 환경 `SqlRuntimeEnv`를 포함하여 SQL 방언 프론트엔드에서 재사용 가능

`mock`은 릴리스 빌드에 포함되지 않으며, `sql`은 실행 컨텍스트, 방언, 토큰화, 파티션 및 튜플 키만 도입하고 프로토콜 파서를 전혀 도입하지 않습니다.
