<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB 멀티프로토콜 분산 데이터베이스를 체험하려면 클릭하세요" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB는 Rust로 완전히 작성된 멀티프로토콜 데이터베이스로, 통합된 키-값 스토리지 인터페이스, 단일 코어 공유 락프리 런타임, 로컬 고밀도 스토리지 엔진 위에 구축되었습니다.

통합 스토리지 엔진, 멀티테넌시, 사용량 계측 기반 위에 여러 프로토콜을 통합하여 서로 다른 엔진을 위해 별도 인스턴스를 유지할 필요가 없습니다. 수백만 개의 유휴 연결에 대한 부드러운 스케일링 및 탈수형 일시정지를 지원합니다.

독립적인 프라이머리 데이터베이스로 실행되는 것 외에도, AnyDB는 기존 PostgreSQL(PG) 또는 Valkey(Redis) 프라이머리의 리플리카로 직접 마운트되어 오프사이트 백업, 읽기 전용 분석 오프로딩, 증분 마이그레이션에 사용할 수 있습니다. MariaDB 및 Oracle에 대한 동등한 기능은 로드맵에 남아 있습니다.

## 프로토콜 지원

PostgreSQL과 Valkey는 서버에서 기본적으로 활성화되어 있으며, 필요 시 Cargo 기능 플래그를 통해 비활성화할 수 있습니다. MariaDB와 Oracle은 기본 기능 세트에 포함되지 않으므로 명시적으로 활성화해야 합니다. 각 프로토콜은 자체 포트에서 리스닝하며, 키스페이스 접두사를 통해 전용 데이터 범위를 격리하여 단일 인스턴스가 간섭 없이 여러 워크스페이스를 호스팅할 수 있습니다.

- PostgreSQL(`pg`, 기본적으로 활성화됨, 기본 포트 `5432`): `pgoutput` 기반 PostgreSQL 19 프로토콜 및 양방향 논리 복제.
- Valkey(`valkey`, 기본적으로 활성화됨, 기본 포트 `6379`): Valkey 9.2 프로토콜(기본적으로 RESP2, `HELLO 3`으로 RESP3 업그레이드), Lua 5.1/함수(기본적으로 RESP2, `setresp(3)`으로 RESP3 활성화), `PSYNC2`/AOF 복제.
- MariaDB(`mariadb`, 기본적으로 비활성화됨, 로드맵, 기본 포트 `3306`): MariaDB 13.2 프로토콜 및 양방향 Binlog 복제.
- Oracle(`oracle`, 기본적으로 비활성화됨, 로드맵, 기본 포트 `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) 기반 의미론, TNS 프로토콜, 논리적 변경 스트림.

오픈 소스 애플리케이션 및 관리 도구의 핵심 워크플로우와의 호환성을 검증하는 엔드투엔드 회귀 테스트이며, 자세한 내용은 [compat](https://atomgit.com/anydb/compat)을 참조하세요.

## 복제 및 오프사이트 백업

각 프로토콜의 네이티브 복제 스트림을 수집함으로써 AnyDB는 기존 운영 중인 기본 데이터베이스나 애플리케이션 코드를 수정하지 않고도 복제본으로서 데이터를 동기화할 수 있습니다:

- 데이터 센터 간 재해 복구 백업: 여러 데이터 센터에 분산된 업스트림 기본 데이터베이스의 변경 사항을 구독하여 통합 키-값 저장소에 영구 저장합니다.
- 읽기 전용 및 리포팅 오프로드: 읽기 전용 비즈니스 쿼리, 통계 내보내기, 백업 추출을 처리하여 원본 기본 데이터베이스의 부하를 줄입니다.
- 양방향 루프 방지 및 단계적 전환: 트랜잭션 출처 식별자를 활용해 복제 루프를 방지하며, 마이그레이션 중 이중 쓰기 비교와 전환 리허설을 지원합니다.

## 멀티테넌시 및 거버넌스

- 조직 및 데이터베이스 격리: `u64` 조직 식별자와 `u64` 데이터베이스 식별자를 지원합니다. 유휴 조직은 약 1KB의 메타데이터만 소비하며 전용 스레드나 아레나를 할당하지 않습니다.
- 연결 스케줄링 및 상태 디하이드레이션: 코어별 바인딩과 락 없는 네트워크 이벤트 루프는 [hio](https://crates.io/crates/hio)를 통해 구현됩니다. 유휴 연결 상태는 디하이드레이션 및 일시 중단하여 메모리 기본 사용량을 합리적인 수준으로 유지할 수 있습니다.
- 4단계 타임아웃 거버넌스: 조직, 데이터베이스, 사용자, 세션 수준 중 가장 작은 0이 아닌 값이 타임아웃 상한으로 적용되어 느린 쿼리와 장기 실행 트랜잭션에 일관된 제약을 부과합니다.
- 사용량 계량 및 비용 배분: 읽기/쓰기, 컴퓨팅, 스토리지 사용량을 조직, 데이터베이스, 사용자 단위로 실시간 추적하여 다중 조직 과금 시스템을 지원합니다.

## 초대형 컨테이너 및 중국어 단어 분할

- 수억 개 규모의 컨테이너 저장: Valkey(Redis)의 Hash, Set, ZSet, List, Stream, Bitmap 컨테이너는 버전이 지정된 하위 키로 분해되어 키-값 저장소에 저장됩니다. 대형 컨테이너는 버전 전환과 비동기 백그라운드 정리를 조합하여 삭제되며, 블로킹 큐의 깨우기는 변경 스트림과 코어 간 알림으로 구동됩니다.
- 중국어 단어 분할 및 전체 텍스트 검색: SQL 전체 텍스트 검색과 Valkey Search 모두 중국어 단어 분할에 [mcut](https://crates.io/crates/mcut)을, 표제어 추출에 [lexf](https://crates.io/crates/lexf)를 사용하여 역색인을 구축합니다.

## 로드맵: MariaDB 및 Oracle

이 단계의 사용자 대상 제공 범위에는 PostgreSQL, Valkey 및 공유 인프라가 포함됩니다. MariaDB 및 Oracle의 프로토콜, 방언, 시스템 뷰, 복제 및 호환성 스위트는 코드베이스와 회귀 테스트 게이트에 남아 있지만 기본 배포에는 포함되지 않습니다:

- `app/srv` 및 `app/embed`의 기본 Cargo 피처에는 `pg`, `valkey`, `builtin_all`, `pg_abi`만 포함됩니다; MariaDB 또는 Oracle을 빌드하려면 `mariadb` 또는 `oracle` 피처를 명시적으로 활성화해야 합니다.
- 컨테이너 및 로컬 개발 구성은 `mariadb.enabled`와 `oracle.enabled`의 기본값을 `false`로 설정합니다; 전용 통합 프로필을 통해 다시 활성화할 수 있습니다.
- 관련 작업 카드는 `issue/next/` 아래에 있으며, 호환성 스위트, 관리, 복제, 생태계 애플리케이션, 성능 등의 범주로 그룹화되어 있습니다. 현재 메인라인에서는 이들에 어떤 병렬 개발 트랙도 할당되지 않았습니다.
- `./test.sh` 및 `./sh/clippy.sh`는 여전히 `--all-features`를 사용하므로, 두 엔진에 대한 기존 테스트는 현재 수용 기준이 아니라 회귀 테스트 게이트로 유지됩니다.

이들을 다시 활성화하려면 PostgreSQL, Valkey 및 공유 인프라에 대한 P0/P1 백로그 항목이 먼저 완료되어야 하고, 최소 하나의 재현 가능한 실제 애플리케이션 수용 경로가 제공되어야 하며, 공유 실행기나 프로토콜 경로를 다시 두고 경쟁하지 않을 것임이 확인되어야 합니다.

## 모듈 구조

- `core/`: 프로토콜에 독립적인 기본 타입, 산술 인코딩, 튜플 직렬화, 전체 텍스트 인프라 및 벡터화된 표현식 평가.
- `net/`: 프로토콜 전반에 걸친 공유 네트워크 기본 기능 및 리스너 조립.
- `kv/`: 통합 스토리지 인터페이스(`spi`), 컴팩트 형식, 로컬 LSM 엔진, MVCC 트랜잭션, 샤드 라우팅, RPC 및 비동기 압축.
- `engine/`: 카탈로그 메타데이터, AutoID, 인덱스, 트랜잭션 스토리지, 온라인 DDL, 파티셔닝, 전체 텍스트 검색, 조직 디렉터리, 사용량 계량 및 변경 데이터 캡처.
- `sql/`: SQL 방언, 중간 표현, 계획 최적화, 실행기, 가상 머신 및 트리거.
- `db/pg/`: PostgreSQL 프로토콜, 파싱, 바인딩, 네트워크 액세스, 엔진, 시스템 뷰 및 논리적 복제.
- `db/valkey/`: Valkey 프로토콜, 스토리지, 서버, 복제, 큐, Lua, JSON 및 검색.
- `db/mariadb/`, `db/oracle/`: 로드맵상의 MariaDB 및 Oracle 프로토콜과 구현.
- `plugin/`: 내장 확장 플러그인 및 PG C ABI 호환 어댑터.
- `app/`: 임베디드 런타임, 서비스 데몬, 관리 인터페이스 및 명령줄 도구.
- `dev/`: 테스트 스텁 및 개발 지원 런타임.
- `tests/`: 핵심 호환성 평가 및 종단 간 검증 테스트 케이스.

## 컨테이너를 이용한 빠른 시작

독립형 [AnyDB 컨테이너 배포 리포지토리](https://github.com/anydb-run/docker)를 클론하여 한 번의 명령어로 로컬 단일 노드 또는 내장 콘솔 개발 환경을 구축할 수 있습니다:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 최소 단일 노드 서비스(데이터는 ./data/anydb에 영구 저장)
./up.js

# 또는 비밀번호 없는 pgAdmin 4, phpMyAdmin, DbGate 콘솔이 포함된 원클릭 로컬 개발 환경을 시작
./dev.js
```

중국 본토 네트워크에서는 대신 AtomGit 주소 `https://atomgit.com/anydb/docker.git`를 사용할 수 있으며, 구성 옵션 및 매개변수에 대한 자세한 내용은 [docker](https://atomgit.com/anydb/docker)를 참조하세요.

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

리포지토리 루트에서 `./test.sh`를 실행하면 모든 기능이 활성화되고 일반 테스트가 실행되며 실패 사항이 요약됩니다. 개발 중에는 `-p`로 패키지를, `--test`로 테스트 그룹을 선택하여 관련 없는 테스트의 컴파일을 피할 수 있습니다. 마지막에 테스트 케이스 이름 일부를 추가할 수 있습니다.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey의 권한, 명령, 네트워크, 파이프라인 및 스토리지 테스트 케이스는 각각 `access`, `command`, `network`, `pipeline`, `storage` 디렉터리에 있습니다. 새 테스트 케이스를 해당 디렉터리에 추가하고 `main.rs`에 모듈을 등록하세요. 독립적인 전역 할당자가 필요한 테스트는 별도로 컴파일해야 합니다.

관리 인터페이스는 자체 작업 공간을 가집니다. `./app/admin/test.sh`를 실행하여 로컬 권한 및 사용량 읽기/쓰기를 검증하세요. `--all`을 추가하면 실제 데이터베이스 생성, 컴퓨팅 그룹 및 계량 워크플로도 검증되지만, 먼저 `anydbd`를 빌드해야 합니다.

### 구성

구성 파일은 [NestedText](https://nestedtext.org/) 형식을 사용하며 [serde_nt](https://crates.io/crates/serde_nt)에 의해 파싱됩니다.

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
```

- `keyspace_prefix`: 여러 엔진 간에 공유되는 키스페이스 접두사.
- `node_id`: 전역적으로 고유한 노드 식별자.
- `auto_create_keyspace`: 키스페이스가 존재하지 않을 경우 자동으로 생성할지 여부.
- `worker_core_cnt`: 워커 코어 수. 시스템은 CDC 및 GC를 위해 추가 인프라 코어를 자동으로 할당합니다.
- `admin_listen`: 관리 인터페이스 및 모니터링 메트릭의 리슨 주소.
- `default_org_timeout`: 새로 생성된 조직에 대한 기본 시간 초과 템플릿(밀리초 단위, `0`은 무제한을 의미함).
- `tls_mode`: 전송 보안 모드. `disabled`, `allow`, `require`를 지원하며, 후자 두 모드는 `tls_cert`와 `tls_key`가 모두 구성되어야 함.
- 각 엔진별 독립적인 구성 섹션. `enabled`는 리스너 활성화 여부를 제어하고, `plain_listen`은 평문 리스닝 주소를 구성함.
- `valkey.inline_value_max_byte`: 값을 인라인으로 저장할 수 있는 최대 크기. 이 한도를 초과하는 값은 청크화된 경로로 이동함.

## 사전 컴파일된 릴리스 및 크로스 플랫폼 빌드

`pg-v*` 태그가 푸시될 때마다 워크플로우는 Linux 컨테이너에서 Linux, macOS, Windows(MSVC)의 6개 타겟에 대한 릴리스 패키지를 병렬로 빌드(`anydb.pg-<os>-<arch>.tar.zst` 및 `SHA256SUMS.txt`)하고 GitHub Releases에 게시함.

로컬 드라이런 빌드, 검증 및 원클릭 릴리스 프로세스:

```bash
# Docker를 사용하여 모든 타겟을 로컬에서 크로스 컴파일 및 검증(기본적으로 ci/env/local.env 미러 소스 사용)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# 원클릭 릴리스 미리보기 또는 실행(VERSION 업데이트, 커밋, 태그 생성 후 SSH를 통해 GitHub에 푸시)
./dist.js --dry-run
./dist.js
```

계층화된 환경 변수(`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), scheduled 이미지 업데이트 및 워크플로 스크립트 문서는 [크로스 플랫폼 릴리스 및 지속적 통합](https://atomgit.com/anydb/anydb/blob/main/ci/README.md)을 참조하십시오.

성능 스트레스 테스트 및 비교 결과는 [bench](https://atomgit.com/anydb/bench)를 참조하십시오.
