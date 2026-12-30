# 설정 파일 참조

AnyDB는 [NestedText](https://nestedtext.org/)(`.nt`) 디렉터리 기반 구성을 사용하며, 모든 필드는 시작 시 strict mode 검증을 수행합니다. 철자 오류나 미지 필드는 시작을 직접 거부합니다.

구성 디렉터리 해석 우선순위는: 커맨드라인 `--conf-dir` > 환경 변수 `ANYDB_CONF_DIR` > 기본 경로 `/etc/anydb`.

디렉터리 내 `node.nt`는 필수 파일입니다. 그 외 `.nt` 파일은 필요 시 해당 파일을 배치하면 해당 역할을 활성화할 수 있으며, 파일 내에서 `enabled: false`를 명시적으로 작성하여 비활성화할 수도 있습니다.

## 필수: node.nt

`node.nt`는 노드 정체성, 리스닝 주소, 코어 수, 전송 보안, 컨센서스 위계 구조 및 공용 런타임 매개변수를 정의합니다.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

상위 레벨 일반 필드:

- `node_id`: 클러스터 내 고유 노드 식별자. `anydbd`는 음이 아닌 정수를 요구하며, `anydb-compactd`는 비어 있지 않은 텍스트도 지원합니다.
- `worker_core_cnt`: 워커 코어 수.
- `pin_cpu_li`: 선택 사항, 쉼표로 구분된 CPU 코어 바인딩 목록(예: `"1,2,3,4"`).
- `data_dir`: 로컬 데이터 및 메타데이터 저장 디렉터리.
- `keyspace_prefix`: 각 엔진이 공유하는 논리적 키스페이스 격리 접두사.
- `admin_listen`: HTTP 관리 및 프로브 리스닝 주소. `/livez`, `/healthz`, `/metrics` 및 관리 인터페이스를 제공합니다. 프로덕션 환경에서는 내부 네트워크 또는 로컬 주소에 바인딩하는 것을 권장합니다.
- `admin_uds`: 로컬 관리용 Unix 소켓 경로(초기화 및 복구 명령에 사용).
- `node_key`: 노드 HMAC 서명 키 파일 경로.
- `uds_dir`: 로컬 프로토콜용 Unix 소켓 디렉터리.
- `peer_listen`: 노드 간 QUIC 메인 리스닝 주소.
- `peer_listen_li`: 선택 사항, 추가 노드 간 리스닝 주소 목록(빈 값 또는 중복 불가).
- `advertise_endpoint_li`: 본 노드가 대외적으로 발표하는 다중 평면 엔드포인트 목록(항목별 `addr` 지원, 선택적 `net_class`(`private` 또는 `public`), 선택적 `planes`(`control` / `data` / `bulk` / `all`), 선택적 `nic_group`, 선택적 `weight`(기본값 `100`)). `endpoint_li`는 구버전 별칭이며, 두 필드는 충돌할 수 없습니다.
- `peer_endpoint_li`: 쉼표로 구분된 클러스터 피어 주소 문자열.
- `shutdown_grace_ms`: 정상 종료 시 드레인 대기 윈도우(밀리초).
- `kv_enabled`: `--roles`를 전달하지 않은 경우 KV 역할을 활성화할지 명시적으로 제어.
- `consensus_enabled`: `--roles`를 전달하지 않은 경우 컨센서스 역할을 활성화할지 명시적으로 제어.
- `kv_peer_li`: 노드 간 라우팅에 사용하는 KV 피어 주소 목록.
- `obj_peer_li`: 노드 간 라우팅에 사용하는 객체 저장소 피어 주소 목록.

전송 보안 필드 `tls`(각 프로토콜 모듈에서 상속하고 필요에 따라 오버라이드 가능):

- `tls.mode`: TLS 레벨. `disabled`, `allow` 또는 `require` 중 하나. 상위 레벨 `tls_mode`는 별칭이며, 두 필드는 충돌할 수 없습니다.
- `tls.cert`: PEM 인증서 체인 파일 경로. 상위 레벨 `tls_cert`는 별칭입니다.
- `tls.key`: PEM 개인 키 파일 경로. 상위 레벨 `tls_key`는 별칭입니다.
- `tls.peer_ca_cert`: 인증서 체인 검증용 CA 파일 경로(노드 간 QUIC 양방향 TLS에 사용).
- `tls.peer_cert`: 본 노드 간 통신에 사용하는 인증서 체인 파일 경로.
- `tls.peer_key`: 본 노드 간 통신에 사용하는 개인 키 파일 경로.
- 위 세 항목 `peer_*`는 모두 함께 설정하거나 모두 생략해야 하며, 일부 필드만 설정하거나 빈 값으로 두는 것은 금지됩니다. 공인 접근 가능한 발표 엔드포인트가 존재하고 검증이 활성화된 경우, 세 항목 모두 필수입니다.

컨센서스 및 샤딩 하위 섹션 `consensus`:

- `cluster_id`: 전역적으로 고유한 0이 아닌 클러스터 식별자.
- `seed_li`: 클러스터 시작 또는 가입 시 사용하는 시드 노드 주소 목록.
- `witness_li`: 증인(witness) 노드 주소 목록(`node_id@ip:port` 또는 `ip:port`).
- `consensus_peer_li`: 컨센서스 멤버 목록(`node_id@ip:port`).
- `learner`: 투표권이 없는 learner로 시작할지 여부.
- `lease_ttl_ms`: 프라임리 노드 리스 유효 기간(밀리초).
- `heartbeat_ms`: 컨센서스 하트비트 간격(밀리초).
- `election_timeout_ms`: 리더 선출 시간 초과(밀리초).
- `shard_count`: 부트스트랩 초기화 시 샤드 수.
- `init_shard_li`: 시작 시 명시적으로 담당할 샤드 번호 목록.

기타 선택 가능한 런타임 하위 섹션:

- `storage`: `data_dir`과 쉼표로 구분된 `peer_endpoint_li`를 포함.
- `autoid`: 자동 증가 ID 캐시 튜닝. `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms` 포함.
- `usage`: 미터링 디스크 기록 및 보존 정책. `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month` 포함.

## 객체 저장소: obj.nt

로컬 물리적 NVMe 경로, 초기 오류 수정 코딩(Erasure Coding) 저장 풀 및 원격 객체 노드 주소를 정의합니다.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

필드 설명:

- `enabled`: 객체 저장소 역할을 활성화할지 여부. 파일이 존재할 때 기본값은 `true`입니다.
- `nvme_li`: 로컬 물리적 NVMe 디렉터리 또는 원시 블록 디바이스 목록. 각 항목에는 필수 `path`와 선택적 `io_budget_cost`, `ec_k`, `ec_m`을 포함합니다(`ec_k`와 `ec_m`은 반드시 쌍으로 입력하거나 동시에 생략해야 하며, 생략 시 첫 저장 풀의 지오메트리 매개변수를 상속).
- `pool_li`: 초기 저장 풀 목록. 풀 이름은 빈 값 또는 중복 불가이며, 각 항목에는:
  - `name`: 저장 풀 이름.
  - `ec`: 오류 수정 코딩 비율 `K+M`(`K >= 1`, 단일 노드 직접 기록은 `1+0`). 기본 요구사항: `K + M <= 32`.
  - `allow_wide_ec`: 32 샤드를 초과하는 와이드 비율 오류 수정 코딩을 허용할지 여부(최대 `K + M <= 255`).
  - `stripe_byte`: 스트라이프 유닛 바이트 수. `0`보다 커야 하며, 기본값은 `65536`입니다.
  - `weight`: 쓰기 스케줄링 가중치. `0`보다 커야 하며, 기본값은 `100`입니다.
  - `tier`: 스토리지 계층 라벨. 비어 있을 수 없으며, 기본값은 `standard`입니다.
- `obj_peer_li`: 추가 원격 오브젝트 스토리지 노드 주소 목록.

## PostgreSQL 프로토콜: pg.nt

PostgreSQL 와이어 프로토콜 리스닝을 활성화합니다.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

필드 설명:

- `enabled`: PostgreSQL 게이트웨이 사용 여부. 파일이 존재하면 기본값은 `true`입니다.
- `plain_listen`: 평문 TCP 리스닝 주소.
- `tls_listen`: 독립 TLS 리스닝 주소. 구성 시 유효 TLS 모드가 `allow` 또는 `require`여야 하며 `cert`와 `key`가 필요합니다.
- `uds_dir`: `node.nt`의 Unix 소켓 디렉터리를 덮어씀.
- `tls`: 독립 TLS 오버라이드 섹션. `node.nt`의 `tls` 기본 구성을 상속합니다.
- `default_org_timeout`: 기본 구문 타임아웃 상한(밀리초).

## S3 오브젝트 스토리지 게이트웨이: s3.nt

S3 호환 오브젝트 스토리지 HTTP 게이트웨이를 활성화합니다.

```nt
enabled: true
listen: 0.0.0.0:9000
```

필드 설명:

- `enabled`: S3 게이트웨이 사용 여부. 파일이 존재하면 기본값은 `true`입니다.
- `listen`: S3 HTTP 리스닝 주소(`plain_listen`과 상호 별칭이며, 동시에 구성할 경우 충돌이 불가합니다).
- `plain_listen`: 명시적 평문 리스닝 주소.
- `virtual_host_domain_li`: 가상 호스트 모드 도메인 목록. 현재 내장 게이트웨이는 최대 1개의 비어 있지 않은 도메인을 지원합니다.

다음 필드는 구성 스키마 정의에 포함되었으나, 현재 내장 S3 게이트웨이는 아직 지원하지 않으며, 시작 시 비어 있지 않은 값을 입력하면 거부됩니다: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li`(하위 항목에 `name`, `pool`, `ec`, `allow_wide_ec` 포함).

## 백그라운드 컴팩션: compact.nt

상태 없는 백그라운드 LSM 병합 및 고아 파일 회수 역할을 활성화합니다.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

필드 설명:

- `enabled`: 컴팩션 역할 사용 여부. 파일이 존재하면 기본값은 `true`입니다.
- `work_dir`: 선택 사항. 로컬 서브 컴팩션 정렬 임시 디렉터리(입력 시 비어 있으면 안 됨).
- `poll_ms`: 작업 폴링 간격(밀리초). `0`보다 커야 하며, 기본값은 `1000`입니다.
- `heartbeat_ms`: 리스 하트비트 간격(밀리초). `0`보다 커야 하며, 기본값은 `2000`입니다.
- `lease_timeout_ms`: 리스 만료 시간(밀리초). `heartbeat_ms`보다 엄격하게 커야 하며, 기본값은 `10000`입니다.
- `gc_grace_ms`: 만료된 SST 안전 회수 그레이스 기한(밀리초). `0`보다 커야 하며, 기본값은 `60000`입니다.
- `max_job_cnt`: 1라운드당 최대 동시 컴팩션 작업 수. `0`보다 커야 하며, 기본값은 `4`입니다.
- `bottommost_level`: 컴팩션 대상 최하층 LSM 레벨. `0`보다 커야 하며, 기본값은 `6`입니다.

## 서버리스 함수 런타임: worker.nt

서버리스 함수 격리 인스턴스의 리소스 가드레일을 설정합니다.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

필드 설명:

- `enabled`: 함수 런타임 사용 여부. 파일이 존재하면 기본값은 `true`입니다.
- `max_workers`: 코어당 최대 동시 인스턴스 수. `0`보다 커야 하며, 기본값은 `8`입니다.
- `mem_limit_mb`: 인스턴스별 메모리 상한(MiB). `0`보다 커야 하며, 기본값은 `64`입니다.
- `timeout_ms`: 단일 실행 타임아웃 상한(밀리초). `0`보다 커야 하며, 기본값은 `30000`입니다.

## 예약 작업: cron.nt

분산 예약 작업 스케줄링 루프 매개변수를 설정합니다.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

필드 설명:

- `enabled`: 예약 스케줄러 사용 여부. 파일이 존재하면 기본값은 `true`입니다.
- `tick_ms`: 스케줄링 루프 체크 간격(밀리초). `0`보다 커야 하며, 기본값은 `1000`입니다.
- `max_concurrent`: 인스턴스별 최대 동시 트리거 작업 수. `0`보다 커야 하며, 기본값은 `16`입니다.

## 권위 도메인 리졸루션: dns.nt

내장 UDP/TCP 권위 도메인 리졸루션 서비스를 활성화합니다.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

필드 설명:

- `enabled`: 도메인 리졸루션 서비스 사용 여부. 파일이 존재하면 기본값은 `true`입니다.
- `listen_addr`: 리스닝 IP 주소.
- `listen_port`: 리스닝 포트.
- `max_udp_payload`: 최대 UDP 응답 페이로드 바이트 수.
- `rrl_per_sec`: 응답 속도 제한(초당).
- `cache_max_byte`: 캐시 메모리 상한(바이트).
- `soa_mname`: SOA 마스터 도메인 서버 이름.
- `soa_rname`: SOA 관리자 이메일 도메인.
- `soa_serial`: SOA 시리얼 번호.
- `soa_refresh`: SOA 리프레시 간격(초).
- `soa_retry`: SOA 재시도 간격(초).
- `soa_expire`: SOA 만료 시간(초).
- `soa_minimum`: SOA 네거티브 캐시 최소 생존 시간(초).
- `root_base`: 루트 도메인 기준 접두사.

## 메일 서비스: mail.nt

인바운드 수신, 아웃바운드 발송 및 포워딩 HTTP 인터페이스를 활성화합니다.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

필드 설명:

- `enabled`: 메일 서비스 사용 여부. 파일이 존재하면 기본값은 `true`입니다.
- `hostname`: 대외 공지 메일 호스트명.
- `port_li`: 리스닝 포트. 단일 문자열 또는 문자열 목록 지원(별칭 `ports`). 각 항목은 유효한 포트 번호여야 합니다.
- `max_msg_byte`: 단일 메일 최대 바이트 수.
- `auth_cache_ttl_ms`: 인증 캐시 유효 기간(밀리초).
- `auth_cache_max_byte`: 인증 캐시 상한(바이트).
- `outbound_concurrency`: 아웃바운드 전송 최대 동시 처리 수.
- `tls_cert_path`: 메일 서비스 TLS 인증서 경로.
- `tls_key_path`: 메일 서비스 TLS 개인 키 경로.
- `tls_enabled`: TLS 사용 여부(부울 문자열).
- `mem_budget_byte`: 메모리 예산 상한(바이트).
- `max_received_hops`: `Received` 헤더 최대 홉 수.
- `strict_dmarc_temp_err`：DMARC 일시 오류를 엄격 모드 기준으로 처리할지 여부(부울 문자열).
- `fbl_local_parts`：피드백 루프 로컬 주소 목록(단일 문자열 또는 문자열 목록 지원).
- `trusted_fbl_domains`：신뢰 피드백 루프 도메인 목록(단일 문자열 또는 문자열 목록 지원).
- `bucket_resource_id`：연관 스토리지 버킷의 리소스 번호.
- `forward_http_listen`：HTTP 포워딩 서비스 리스닝 주소(유효한 소켓 주소여야 함).
- `forward_http_trust_proxy`：HTTP 포워딩이 리버스 프록시 헤더를 신뢰할지 여부(부울 문자열).
- `public_base_url`：대외 공개 접근 기본 URL(`http://` 또는 `https://`으로 시작해야 함).

## 일반 환경 변수

- `ANYDB_CONF_DIR`：구성 디렉터리 경로를 지정합니다. 명령줄에서 `--conf-dir`를 전달하지 않으면 적용되며, 설정되지 않으면 기본적으로 `/etc/anydb`를 읽습니다.
- `ANYDB_POSTGRESQL_PASSWORD`：기본 PostgreSQL 슈퍼유저 비밀번호를 설정합니다.
- 관리 HTTP 인터페이스는 더 이상 정적 토큰 환경 변수를 읽지 않습니다. `anydb init` 또는 `anydb recover-root`에서 발급한 `adb1` 토큰을 `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` 헤더로 전달하세요.
