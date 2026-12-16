# AnyDB

AnyDB는 Rust로 완전히 구현된 분산 멀티 프로토콜 데이터베이스입니다. [TiKV](https://github.com/tikv/tikv) 키-값 스토리지와 로크프리(per-core) 스케줄링 기반으로 구축되어, 현재 PostgreSQL(PG)과 Valkey(Redis)를 메인 라인으로 제공하며 공유 org, 카탈로그, 트랜잭션, 인덱스, 가비지 컬렉션 기반을 지속적으로 강화하고 있습니다. MariaDB(MySQL)와 Oracle(IvorySQL)은 구현과 테스트를 유지하되 기본적으로 비활성화되어 로드맵으로 이관되었습니다.

여러 프로토콜을 단일 분산 스토리지, 멀티테넌시, 미터링 기반 위에 통합하여 다양한 엔진에 대한 별도 클러스터 유지보수를 불필요하게 합니다. 또한 수천만 규모까지의 원활한 수평 확장을 지원하며 수백만 개의 idle(대기) 연결을 수용할 수 있습니다.

스탠드얼론 프라이머리 데이터베이스로 실행하는 것 외에도, AnyDB는 기존 PostgreSQL(PG) 또는 Valkey(Redis) 프라이머리 데이터베이스의 레플리카로 직접 연결하여 오프사이트 백업, 읽기 전용 분석 오프로딩, 증분 마이그레이션을 수행할 수 있습니다. MariaDB와 Oracle에 대한 동일한 기능은 로드맵에 남아 있습니다.

## 프로토콜 지원

PostgreSQL과 Valkey는 기본적으로 서버에서 활성화되며, Cargo 기능 플래그를 사용하여 선택적으로 제거할 수 있습니다. MariaDB와 Oracle은 기본 기능 세트에 포함되지 않으며 명시적 옵트인이 필요합니다. 각 프로토콜은 개별 포트에서 리스닝하며, 구성 가능한 접두사를 사용하여 자체 키스페이스를 격리하므로 단일 TiKV 클러스터가 간섭 없이 여러 AnyDB 인스턴스를 호스팅할 수 있습니다.

| 프로토콜 | 기본 포트 | 기능 플래그 | 기본 상태 | 호환성 및 복제 범위 |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | 활성화 | `pgoutput`을 통한 PostgreSQL 19 프로토콜 및 양방향 논리 복제 |
| Valkey(Redis) | `6379` | `valkey` | 활성화 | Valkey 9.2 프로토콜(기본 RESP2, `HELLO 3`으로 RESP3 업그레이드 가능), Lua 5.1/Function(기본 RESP2, `setresp(3)`으로 RESP3 활성화 가능), `PSYNC2`/AOF 복제 |
| MariaDB(MySQL) | `3306` | `mariadb` | 비활성, 로드맵 | MariaDB 11.8 프로토콜 및 양방향 Binlog 복제 |
| Oracle(IvorySQL) | `1521` | `oracle` | 비활성, 로드맵 | [IvorySQL](https://github.com/IvorySQL/IvorySQL) 기반 의미론, TNS 프로토콜, 논리 변경 스트림 |

오픈소스 애플리케이션 및 관리 도구와의 핵심 워크플로 호환성을 커버하는 엔드투엔드 회귀 테스트는 [compat](https://atomgit.com/anydb/compat)에서 사용할 수 있습니다.

## 레플리카 및 오프사이트 백업

각 프로토콜의 네이티브 복제 스트림을 직접 처리함으로써 AnyDB는 기존 기본 데이터베이스나 애플리케이션 코드를 수정하지 않고도 복제본으로서 데이터를 동기화할 수 있습니다:

- 원격 재해 복구 백업: 여러 데이터 센터에 걸쳐 있는 상위 기본 데이터베이스의 변경 사항을 구독하고, 이를 동일한 TiKV 클러스터 내에 중앙 집중식으로 저장합니다.
- 읽기 전용 및 보고 오프로딩: 읽기 전용 비즈니스 쿼리, 통계 내보내기, 백업 가져오기 작업을 처리하여 소스 기본 데이터베이스의 부하를 줄입니다.
- 양방향 루프 방지 및 단계적 전환: 트랜잭션 원본 식별자를 사용하여 복제 루프를 방지하며, 마이그레이션 중 이중 쓰기 비교 및 전환 테스트를 지원합니다.

## 멀티테넌시 및 거버넌스

- 조직 및 데이터베이스 격리: `u64` 조직 식별자와 `u64` 데이터베이스 식별자를 지원합니다. 유휴 조직은 약 1 KB의 메타데이터만 소비하며 전용 스레드나 빈 Region이 할당되지 않습니다.
- 연결 스케줄링 및 비활성화: [hio](https://crates.io/crates/hio)를 사용하여 코어별 고정 및 락이 없는 네트워크 이벤트 루프를 구현합니다. 유휴 연결 상태는 비활성화하여 보관함으로써 메모리 기본 수준을 제어할 수 있습니다.
- 4단계 타임아웃 거버넌스: 조직, 데이터베이스, 사용자, 세션 수준에서 가장 작은 0이 아닌 값을 타임아웃 제한으로 사용하여 느린 쿼리와 장시간 실행되는 트랜잭션에 일관된 제약을 제공합니다.
- 사용량 측정 및 비용 할당: 조직, 데이터베이스, 사용자별 읽기/쓰기, 컴퓨팅 및 스토리지 사용량에 대한 실시간 통계를 제공하여 멀티 조직 과금 시스템을 쉽게 구축할 수 있습니다.

## 대규모 컨테이너 및 중국어 단어 분할

- 수억 개의 컨테이너를 위한 스토리지: Valkey(Redis)의 Hash, Set, ZSet, List, Stream, Bitmap 컨테이너는 버전별 하위 키로 분할되어 TiKV에 저장됩니다. 대규모 컨테이너는 버전 전환과 비동기 백그라운드 정리 작업을 결합하여 삭제되며, 블로킹 큐의 깨우기 작업은 변경 스트림과 코어 간 알림을 통해 처리됩니다.
- 중국어 단어 분할 및 전체 텍스트 검색: SQL 전체 텍스트 검색과 Valkey Search는 모두 [mcut](https://crates.io/crates/mcut)을 사용하여 중국어 단어를 분할하고, [lexf](https://crates.io/crates/lexf)를 사용하여 단어 형태를 정규화함으로써 역색인을 구축합니다.

## 로드맵: MariaDB 및 Oracle

이 단계에서 사용자가 확인할 수 있는 배포 범위는 PostgreSQL, Valkey 및 공유 기반입니다. MariaDB와 Oracle의 프로토콜, 방언, 시스템 뷰, 복제 및 호환성 스위트는 저장소와 회귀 테스트 게이트에 유지되지만 기본 배포판의 일부는 아닙니다:

- `app/srv` 및 `app/embed`의 기본 Cargo 기능에는 `pg`, `valkey`, `builtin_all`, `pg_abi`만 포함됩니다. MariaDB 또는 Oracle 빌드를 위해서는 명시적인 `mariadb` 또는 `oracle` 기능이 필요합니다.
- 컨테이너 및 로컬 개발 구성에서 `mariadb.enabled`와 `oracle.enabled`는 기본적으로 `false`로 설정됩니다. 전용 통합 구성을 통해 다시 활성화할 수 있습니다.
- 해당 작업 카드는 `issue/next/` 아래에 호환성 스위트, 관리, 복제, 생태계 애플리케이션, 성능별로 그룹화되어 있습니다. 현재 메인 라인에서는 이를 위한 병렬 작업 라인을 할당하지 않습니다.
- `./test.sh`와 `./sh/clippy.sh`는 계속 `--all-features`를 사용하므로 두 엔진에 대한 기존 테스트는 현재 수용 대상이 아닌 회귀 방지 게이트로 유지됩니다.

다시 활성화하려면 PostgreSQL, Valkey 및 공유 기반의 P0/P1 백로그를 소진하고, 최소 하나 이상의 재현 가능한 실アプリケーション 수용 경로를 제공하며, 공유 실행기나 프로토콜 경로를 다시 점유하지 않는다는 점을 확인해야 합니다.

## 모듈 구조

| 디렉터리 | 책임 |
| --- | --- |
| `core/` | 프로토콜 비의존적 타입, 산술 코딩, 튜플 직렬화 및 벡터화된 표현식 평가 |
| `codec/` | 바이너리 인코딩 및 코드 생성 도구 |
| `kv/` | TiKV gRPC 전송 계층, 흐름 제어, Keyspace 핸들 및 트랜잭션 조정 |
| `engine/` | 카탈로그 메타데이터, AutoID, 인덱스, 트랜잭션 스토리지, 온라인 DDL, 파티셔닝 및 전체 텍스트 검색 |
| `pg/` | PostgreSQL 와이어 프로토콜, 네트워크 인그레스, SPI, 논리적 복제 및 서버 |
| `sql/` | SQL 파싱, 최적화기, 실행 계획 생성, 시스템 뷰, 절차형 언어 및 트리거 |
| `plugin/` | 내장 확장 플러그인 및 PG C ABI 호환성 어댑터 |
| `app/` | 임베디드 런타임, 서비스 데몬 및 명령줄 도구 |
| `tests/` | 핵심 호환성 평가 및 종단 간 검증 테스트 케이스 |

## 컨테이너를 이용한 빠른 시작

독립형 [AnyDB 컨테이너 배포 저장소](https://github.com/anydb-run/docker)를 클론하여 원클릭으로 데모 클러스터 또는 내장 콘솔이 포함된 로컬 개발 환경을 실행할 수 있습니다:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 최소 코어 클러스터 (데이터 영속성은 ./data/pd 및 ./data/tikv에 마운트됨)
./up.js

# 또는 비밀번호 없는 pgAdmin 4 및 phpMyAdmin 콘솔이 포함된 원클릭 로컬 개발 환경을 실행할 수 있습니다
./dev.js
```

중국 본토의 네트워크 환경에서는 AtomGit URL `https://atomgit.com/anydb/docker.git`을 대신 사용할 수 있습니다. 구성 옵션 및 매개변수에 대한 자세한 내용은 [docker](https://atomgit.com/anydb/docker)를 참조하세요.

## 빌드 및 실행

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

구성 파일은 [NestedText](https://nestedtext.org/) 형식을 사용하며 [serde_nt](https://crates.io/crates/serde_nt)에 의해 파싱됩니다.

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 키스페이스 이름입니다.
- `auto_create_keyspace`: 키스페이스가 없는 경우 PD를 통해 자동으로 생성할지 여부를 나타냅니다.
- `worker_core_cnt`: 워커 코어 수입니다. CDC 및 GC를 위해 추가 인프라 코어 1개가 자동으로 할당됩니다.
- `plain_listen`: 평문 서비스의 리스닝 주소입니다.
- `admin_listen`: 관리 인터페이스 및 모니터링 지표의 리스닝 주소입니다.
- `default_org_timeout`: 새로 생성된 조직의 기본 시간 제한 템플릿으로, 밀리초 단위입니다(`0`은 제한 없음 의미).
- `tls_mode`: 전송 보안 모드로, `disabled`, `allow`, `require`를 지원합니다.
- `tikv.pd_endpoint_li`: 쉼표로 구분된 PD 노드 주소 목록입니다.

성능 스트레스 테스트 및 비교 결과는 [bench](https://atomgit.com/anydb/bench)를 참조하세요.
