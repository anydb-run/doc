# AnyDB

AnyDB는 순수 Rust로 작성된 분산 다중 프로토콜 데이터베이스로, [TiKV](https://github.com/tikv/tikv) 키값 저장소와 코어당 락 없는 스케줄링 기반으로 구축되었으며, PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) 및 Valkey(Redis) 4가지 프로토콜을 네이티브로 호환합니다.

여러 프로토콜을 동일한 분산 저장소, 멀티 테넌트 및 미터링 기반 위에 통합하여, 서로 다른 엔진에 대해 각각 클러스터를 유지 관리할 필요가 없으며, 동시에 천만 규모 이하의 무중단 수평 확장 및 백만 규모 유휴 연결 호스팅을 지원합니다.

독립형 프라이머리 DB로 실행하는 것 외에도, AnyDB는 기존 PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) 프라이머리 DB의 리플리카로 직접 마운트하여 이체 백업, 읽기 전용 분석 분산 및 점진적 마이그레이션에 사용할 수 있습니다.

## 프로토콜 지원

서버는 기본적으로 모든 프로토콜을 활성화하며, Cargo 기능 스위치로 필요에 따라 절감할 수 있습니다. 각 프로토콜은 독립 포트에서 수신하고, 구성 가능한 접두사로 각 Keyspace를 격리하므로, 단일 TiKV 클러스터가 서로 간섭하지 않는 여러 AnyDB 인스턴스를 실행할 수 있습니다.

| 프로토콜 | 기본 포트 | 기능 스위치 | 호환 및 복제 범위 |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 프로토콜 및 `pgoutput` 양방향 논리 복제 |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 프로토콜 및 Binlog 양방향 복제 |
| Oracle(IvorySQL) | `1521` | `oracle` | [IvorySQL](https://github.com/IvorySQL/IvorySQL) 의미, TNS 프로토콜 및 논리 변경 스트림 참조 |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 프로토콜(기본 RESP2, `HELLO 3`으로 RESP3 업그레이드 지원), Lua 5.1/Function(기본 RESP2, `setresp(3)`으로 RESP3 활성화 지원) 및 `PSYNC2`/AOF 복제 |

메인 플로우 호환성 및 오픈소스 애플리케이션, 관리 도구 end-to-end 회귀 테스트는 [compat](https://atomgit.com/anydb/compat)에 있습니다.

## 리플리카 및 이체 백업

각 프로토콜의 네이티브 복제 스트림을 활용하여, AnyDB는 기존 비즈니스 프라이머리 DB와 애플리케이션 코드를 변경하지 않고 리플리카로서 데이터를 동기화할 수 있습니다:

- 이체 재해 복구 백업: 데이터 센터 간에서 업스트림 프라이머리 DB의 변경 사항을 구독하고, 동일한 TiKV 클러스터에 집중적으로 영구 저장합니다.
- 읽기 전용 및 리포트 분산: 비즈니스 읽기 전용 쿼리, 통계 내보내기 및 백업 가져오기를 처리하여 소스 프라이머리 DB의 부하를 줄입니다.
- 양방향 루프 방지 및 그라데이션 전환: 트랜잭션 소스 식별자를 통해 루프 복제를 방지하고, 마이그레이션 기간 중 이중 쓰기 비교 및 전환 훈련을 지원합니다.

## 멀티 테넌트 및 거버넌스

- 테넌트 및 데이터베이스 격리: `u64` 레벨 테넌트와 `u64` 레벨 데이터베이스 식별자를 지원합니다. 유휴 테넌트는 약 1 KB의 메타데이터만 사용하며, 독립 스레드나 빈 Region을 할당하지 않습니다.
- 연결 스케줄링 및 탈수: [hio](https://crates.io/crates/hio) 기반 코어당 바인딩 및 락 없는 네트워크 이벤트 루프를 구현하여, 유휴 연결 상태를 탈수하여 대기시켜 메모리 하한을 제어합니다.
- 4단계 타임아웃 거버넌스: 테넌트, 데이터베이스, 사용자, 세션 4계층에서 최소 비영 값을 타임아웃 상한으로 사용하여, 느린 쿼리와 긴 트랜잭션을 일관되게 제약합니다.
- 사용량 정산: 테넌트별, 데이터베이스별, 사용자별로 읽기/쓰기, 계산 및 저장 사용량을 실시간으로 집계하여 멀티 테넌트 요금제 체계를 구축하기 쉽게 합니다.

## 대량 컨테이너 및 중국어 분사

- 1억 개 컨테이너 저장: Valkey(Redis)의 Hash, Set, ZSet, List, Stream, Bitmap을 버전화된 서브키로 분할하여 TiKV에 저장하고, 대용량 컨테이너 삭제는 버전 전환과 백그라운드 비동기 청소를 통해 완료되며, 차단 큐는 변경 스트림과 코어 간 알림으로 깨웁니다.
- 중국어 분사 및 전체 텍스트 검색: SQL 전체 텍스트 검색과 Valkey 검색은 [mcut](https://crates.io/crates/mcut) 중국어 분사 및 [lexf](https://crates.io/crates/lexf) 어형 통합으로 역인덱스를 공동으로 구축합니다.

## 모듈 구조

| 디렉터리 | 책임 |
| --- | --- |
| `core/` | 프로토콜과 무관한 타입, 부호 인코딩, 튜플 직렬화 및 벡터화 표현식 평가 |
| `codec/` | 바이너리 인코딩 및 코드 생성 도구 |
| `kv/` | TiKV gRPC 전송 계층, 스트림 제어, Keyspace 핸들 및 트랜잭션 조정 |
| `engine/` | 디렉터리 메타데이터, AutoID, 인덱스, 트랜잭션 저장, 온라인 DDL, 파티션 및 전체 텍스트 검색 |
| `pg/` | PostgreSQL 와이어 프로토콜, 네트워크 접근, SPI, 논리 복제 및 서버 |
| `sql/` | SQL 구문 분석, 최적화기, 실행 계획 생성, 시스템 뷰, 프로시저 언어 및 트리거 |
| `plugin/` | 내장 확장 플러그인 및 PG C ABI 호환 어댑터 |
| `app/` | 임베디드 런타임, 서비스 데몬 및 커맨드라인 도구 |
| `tests/` | 핵심 호환성 평가 및 end-to-end 검증 케이스 |

## 컨테이너 빠른 시작

독립된 [AnyDB 컨테이너 배포 저장소](https://github.com/anydb-run/docker)를 클론하면 한 번의 클릭으로 데모 클러스터 또는 내장 콘솔이 포함된 로컬 개발 환경을 바로 체험할 수 있습니다:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 최소 데모 클러스터(데이터 영속성 마운트: ./data/pd 및 ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# 또는 비밀번호가 필요 없는 pgAdmin 콘솔을 갖춘 로컬 원클릭 개발 환경 시작
cd dev && ./up.js
```

중국 내 네트워크의 경우 AtomGit 주소 `https://atomgit.com/anydb/docker.git`를 사용하면 됩니다. 추가 구성 및 매개변수 설명은 [docker](https://atomgit.com/anydb/docker)에서 확인하세요.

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

설정 파일은 [NestedText](https://nestedtext.org/) 형식을 사용하며([serde_nt](https://crates.io/crates/serde_nt)로 분석):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspaces`: API v2 Keyspace 이름.
- `auto_create_keyspaces`: Keyspace가 없을 때 PD를 통해 자동 생성할지 여부.
- `worker_core_cnt`: 워커 코어 수, 추가로 1개의 인프라스트럭처 코어가 CDC와 GC를 담당하도록 자동 할당됩니다.
- `plain_listen`: 평문 서비스 수신 주소.
- `admin_listen`: 관리 및 모니터링 지표 수신 주소.
- `default_tenant_timeout`: 신규 테넌트 기본 타임아웃 템플릿(밀리초, `0`은 제한 없음).
- `tls_mode`: 전송 보안 모드, `disabled`, `allow`, `require` 지원.
- `tikv.pd_endpoint_li`: 쉼표로 구분된 PD 노드 주소 목록.

성능 부하 테스트 및 비교 결과는 [bench](https://atomgit.com/anydb/bench)에서 확인할 수 있습니다.
