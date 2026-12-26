<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ko/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ko/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ko/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ko/mobile.24.svg" width="100%" alt="AnyDB 멀티프로토콜 분산 데이터베이스를 클릭해서 사용해보세요" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB는 Rust로 완전히 작성된 분산형 멀티프로토콜 데이터베이스입니다. [TiKV](https://github.com/tikv/tikv) 키

다양한 프로토콜을 통합된 분산 스토리지, 멀티테넌트 및 사용량 계측 기반 위에 하나로 통합하여 각 엔진별로 독립 클러스터를 관리할 필요가 없습니다. 매끄러운 수평 확장을 지원하며 수천만 규모까지 확장 가능하며, 수백만 개의 유휴 연결을 처리할 수 있습니다.

독립된 주 데이터베이스로 작동하는 것 외에도, AnyDB는 기존 PostgreSQL (PG) 또는 Valkey (Redis) 주 데이터베이스의 레플리카로 직접 마운트하여 원격 백업, 읽기 전용 분석 오프로드 및 증분 마이그레이션에 사용할 수 있습니다. MariaDB와 Oracle의 동등한 기능은 아직 로드맵에 남아 있습니다.

## 프로토콜 지원

PostgreSQL과 Valkey는 기본적으로 서버에서 활성화되며, Cargo 기능 플래그를 통해 필요에 따라 제거할 수 있습니다. MariaDB와 Oracle은 기본 기능 집합에 포함되지 않으며, 명시적으로 활성화해야 합니다. 각 프로토콜은 독립된 포트를 모니터링하고, 구성 가능한 접두사를 통해 전용 키 공간에서 격리되어 하나의 TiKV 클러스터가 여러 AnyDB 인스턴스를 상호 간섭 없이 호스팅할 수 있습니다.

| 프로토콜 | 기본 포트 | 기능 플래그 | 기본 상태 | 호환성 및 레플리케이션 범위 |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | 활성화됨 | PostgreSQL 19 프로토콜 및 `pgoutput` 기반 양방향 논리 레플리케이션 |
| Valkey(Redis) | `6379` | `valkey` | 활성화됨 | Valkey 9.2 프로토콜(기본 RESP2, `HELLO 3`으로 RESP3 업그레이드), Lua 5.1/함수(기본 RESP2, `setresp(3)`으로 RESP3 활성화) 및 `PSYNC2`/AOF 레플리케이션 |
| MariaDB(MySQL) | `3306` | `mariadb` | 비활성화, 로드맵 | MariaDB 13.2 프로토콜 및 양방향 Binlog 레플리케이션 |
| Oracle(IvorySQL) | `1521` | `oracle` | 비활성화, 로드맵 | [IvorySQL](https://github.com/IvorySQL/IvorySQL) 기반 의미론, TNS 프로토콜 및 논리 변경 스트림 |

오픈소스 애플리케이션 및 관리 도구의 핵심 워크플로우 호환성을 검증하는 엔드투엔드 회귀 테스트에 대해서는 [compat](https://atomgit.com/anydb/compat)을 참조하세요.

## 레플리카 및 원격 백업

각 프로토콜의 네이티브 레플리케이션 스트림을 취사함으로써 AnyDB는 기존 주 데이터베이스나 앱 코드를 수정하지 않고도 레플리카 방식으로 데이터를 동기화할 수 있습니다:

- 원격 재해복구 백업: 데이터센터 간 상위 주 데이터베이스의 변경 사항을 구독하고 동일한 TiKV 클러스터에 집중적으로 영속화합니다.
- 읽기 전용 및 리포트 워크로드 분산: 읽기 전용 비즈니스 쿼리, 통계 내보내기 및 백업 가져오기를 처리하여 소스 주 데이터베이스의 부하를 줄입니다.
- 양방향 루프 방지 및 단계별 전환: 트랜잭션 출처 식별자를 사용하여 레플리케이션 루프를 방지하고, 마이그레이션 중 이중 쓰기 비교 및 전환 훈련을 지원합니다.

## 멀티 테넌트 및 거버넌스

- 조직 및 데이터베이스 격리: `u64` 조직 식별자와 `u64` 데이터베이스 식별자를 지원합니다. 유휴 조직은 약 1 KB의 메타데이터만 소비하며, 전용 스레드나 빈 Region을 배정하지 않습니다.
- 연결 스케줄링 및 상태 탈수: [hio](https://crates.io/crates/hio)를 활용하여 코어당 바인딩 및 무경합 네트워크 이벤트 루프를 구현합니다. 유휴 연결 상태는 탈수되어 중단될 수 있으며, 이를 통해 메모리 베이스라인을 합리적인 수준으로 유지합니다.
- 4단계 타임아웃 거버넌스: 조직, 데이터베이스, 사용자, 세션 레벨 중 가장 작은 0이 아닌 값을 타임아웃 상한으로 적용하여 느린 쿼리와 긴 트랜잭션에 일관된 제약을 가합니다.
- 사용량 계측 및 비용 분담: 조직, 데이터베이스, 사용자별로 읽기/쓰기, 컴퓨트 및 스토리지 사용량을 실시간으로 집계하여 멀티조직 과금 시스템 구축에 활용합니다.

## 초대형 컨테이너 및 중국어 단어 분할

- 수억 규모 컨테이너 스토리지: Valkey (Redis)의 Hash, Set, ZSet, List, Stream 및 Bitmap 컨테이너는 버전을 가진 서브키로 분할되어 TiKV에 저장됩니다. 대형 컨테이너는 버전 전환과 비동기 백그라운드 청소를 결합하여 삭제되며, 블로킹 큐의 웨이크업은 변경 스트림과 코어 간 알림으로 구동됩니다.
- 중국어 단어 분할 및 전문 검색: SQL 전문 검색과 Valkey Search 모두 [mcut](https://crates.io/crates/mcut)을 사용하여 중국어 단어 분할을 수행하고, [lexf](https://crates.io/crates/lexf)를 사용하여 형태소 정규화를 통해 역색인 인덱스를 구축합니다.

## 로드맵: MariaDB 및 Oracle

이 단계의 사용자 대상 납품 범위는 PostgreSQL, Valkey 및 공용 기반 구성 요소입니다. MariaDB와 Oracle의 프로토콜, 방언, 시스템 뷰, 레플리케이션 및 호환성 스위트는 여전히 코드베이스와 회귀 테스트 게이트에 유지되지만 기본 릴리스에는 포함되지 않습니다:

- `app/srv`와 `app/embed`의 기본 Cargo 기능은 `pg`, `valkey`, `builtin_all`, `pg_abi`만 포함합니다. MariaDB 또는 Oracle을 빌드하려면 `mariadb` 또는 `oracle` 기능을 명시적으로 활성화해야 합니다.
- 컨테이너 및 로컬 개발 설정에서는 기본적으로 `mariadb.enabled`와 `oracle.enabled`가 `false`로 설정됩니다. 전용 통합 설정에서 이를 다시 활성화할 수 있습니다.
- 관련 작업 카드는 `issue/next/` 디렉토리에 위치하며, 호환성 스위트, 관리, 레플리케이션, 생태계 앱 및 성능 등 카테고리로 그룹화됩니다. 현재 메인라인은 이들에 병렬 개발 채널을 배정하지 않았습니다.
- `./test.sh`와 `./sh/clippy.sh`는 여전히 `--all-features`를 사용하므로, 두 엔진에 대한 기존 테스트는 현재 수용 목표가 아닌 회귀 테스트 게이트로 기능합니다.

이들을 다시 활성화하려면, 먼저 PostgreSQL, Valkey 및 공용 기반 구성 요소의 P0/P1 백로그 작업을 완료하고, 재현 가능한 실제 앱 수용 경로를 최소 한 가지 제공하며, 공용 실행기나 프로토콜 경로를 다시 차지하지 않는지 확인해야 합니다.

## 모듈 구조

| 디렉터리 | 책임 |
| --- | --- |
| `core/` | 프로토콜 무관 타입, 프레임 인/디코딩, 산술 코딩, 튜플 직렬화, 전문 기본 구조 및 벡터화 식 평가 |
| `net/` | 프로토콜 간 공용 네트워크 원시 및 리스너 조립 |
| `kv/` | TiKV gRPC 전송 레이어, 코프로세서, 트래픽 제어, Keyspace 핸들 및 트랜잭션 조정 |
| `engine/` | 디렉터리 메타데이터, AutoID, 인덱스, 트랜잭션 스토리지, 온라인 DDL, 파티셔닝, 전문 검색, 조직 디렉터리, 사용량 계측 및 변경 캡처 |
| `sql/` | SQL 방언, 중간 표현, 계획 최적화, 실행기, 가상 머신 및 트리거 |
| `db/pg/` | PostgreSQL 프로토콜, 파싱, 바인딩, 네트워크 액세스, 엔진, 시스템 뷰 및 논리 복제 |
| `db/valkey/` | Valkey 프로토콜, 스토리지, 서버, 복제, 큐, Lua, JSON 및 검색 |
| `db/mariadb/`, `db/oracle/` | 로드맵에 포함된 MariaDB 및 Oracle 프로토콜과 구현 |
| `plugin/` | 내장 확장 플러그인 및 PG C ABI 호환 어댑터 |
| `app/` | 임베디드 런타임, 서비스 데몬, 관리 인터페이스 및 명령줄 도구 |
| `dev/` | 테스트 스텁 및 개발 지원 런타임 |
| `tests/` | 핵심 호환성 평가 및 엔드투엔드 검증 테스트 케이스 |

## 컨테이너를 사용한 빠른 시작

독립적인 [AnyDB 컨테이너 배포 리포지토리](https://github.com/anydb-run/docker)를 클론하면 원클릭으로 데모 클러스터 또는 내장 콘솔이 포함된 로컬 개발 환경을 시작할 수 있습니다：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 최소 핵심 클러스터(데이터 영속성은 ./data/pd 및 ./data/tikv에 마운트)
./up.js

# 또는 원클릭 로컬 개발 환경을 통해 시작할 수 있으며, 이 환경에는 비밀번호가 없는 pgAdmin 4 및 phpMyAdmin 콘솔이 포함됩니다
./dev.js
```

중국 본토 지역의 네트워크에서는 AtomGit 주소 `https://atomgit.com/anydb/docker.git`을 대체로 사용할 수 있습니다. 구성 옵션 및 매개변수에 대한 자세한 내용은 [docker](https://atomgit.com/anydb/docker)를 참조하십시오.

## 빌드 및 실행

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### 테스트 실행

리포지토리 루트 디렉터리에서 `./test.sh`를 실행하면 모든 기능이 활성화되고 일반 테스트가 실행되며 실패 항목이 요약됩니다. 개발 시에는 `-p`로 패키지를, `--test`로 테스트 그룹을 선택하여 관련 없는 테스트의 컴파일을 방지할 수 있습니다. 마지막에 테스트 케이스 이름 조각을 추가할 수 있습니다.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey의 권한, 명령, 네트워크, 파이프라인 및 스토리지 테스트 케이스는 각각 `access`, `command`, `network`, `pipeline`, `storage` 디렉터리 아래에 있습니다. 새로운 테스트 케이스는 해당 디렉터리에 넣고 `main.rs`에 모듈을 등록하십시오. 독립적인 전역 할당기가 필요한 테스트는 별도로 컴파일해야 합니다.

관리 인터페이스는 독립적인 작업 공간을 가지며, `./app/admin/test.sh`를 실행하여 로컬 권한 및 사용량 읽기/쓰기를 확인할 수 있습니다. `--all`을 추가하면 실제 데이터베이스 열기, 계산 그룹 및 과금 프로세스를 동시에 검증할 수 있으며, 이를 위해서는 먼저 `anydbd`를 빌드해야 합니다.

### 구성

구성 파일은 [NestedText](https://nestedtext.org/) 형식을 사용하며 [serde_nt](https://crates.io/crates/serde_nt)에 의해 파싱됩니다：

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: 각 엔진이 공유하는 API v2 키스페이스 접두사.
- `node_id`: 전역적으로 고유한 계산 노드 번호.
- `auto_create_keyspace`: 키스페이스가 존재하지 않을 경우 PD를 통해 자동으로 생성할지 여부.
- `worker_core_cnt`: 작업 코어 수. 시스템은 CDC 및 GC를 위해 추가로 하나의 인프라 코어를 자동으로 할당합니다.
- `admin_listen`: 관리 인터페이스 및 모니터링 지표의 리스닝 주소.
- `default_org_timeout`: 새로 생성된 조직의 기본 시간 초과 템플릿, 단위는 밀리초(`0`은 제한 없음).
- `tls_mode`: 전송 보안 모드. `disabled`, `allow`, `require`를 지원하며, 후자의 두 옵션은 `tls_cert`와 `tls_key`를 함께 구성해야 합니다.
- `pg`, `mariadb`, `oracle`, `valkey`: 각 엔진의 독립적인 구성 섹션. `enabled`는 리스닝 스위치를 제어하고, `plain_listen`은 평문 리스닝 주소를 구성합니다.
- `valkey.inline_value_max_byte`: 값 인라인 저장 최대 크기. 이 크기를 초과하면 분할 경로로 전환됩니다.
- `tikv.pd_endpoint_li`: PD 노드 주소의 쉼표로 구분된 목록.

## 사전 컴파일 배포 및 크로스 플랫폼 빌드

`pg-v*` 태그가 푸시될 때마다 워크플로우는 Linux 컨테이너에서 Linux, macOS, Windows(MSVC) 6개 타겟의 배포 패키지(`anydb.pg-<os>-<arch>.tar.zst` 및 `SHA256SUMS.txt`)를 병렬로 빌드하여 GitHub Releases에 배포합니다.

로컬 빌드 미리 보기, 검증 및 원클릭 배포 프로세스:

```bash
# 로컬 Docker에서 모든 타겟을 크로스 컴파일하고 검증합니다(기본적으로 ci/env/local.env 이미지 소스 사용)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# 원클릭 배포를 미리 보거나 실행합니다(VERSION 업데이트, 커밋, 태그 생성 및 SSH로 GitHub 푸시)
./dist.js --dry-run
./dist.js
```

계층별 환경 변수(`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), 정기 이미지 업데이트 및 워크플로우 스크립트 설명은 [크로스 플랫폼 배포 및 지속적 통합](https://atomgit.com/anydb/anydb/blob/main/ci/README.md)을 참조하세요.

성능 부하 테스트 및 비교 결과에 대해서는 [bench](https://atomgit.com/anydb/bench)를 참조하십시오.
