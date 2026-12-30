# anydb_base

`anydb` 각 레이어에서 공용으로 사용하는 기본 타입: 조직 및 객체 식별자, 권한 비트, 키 범위, 버전 타임스탬프, PostgreSQL 수치 타입, 제로-복제 `Datum`, 컬럼형 마이크로배치 및 통합 오류.

이 모듈은 `anydb_int`에만 의존하며 I/O 작업을 포함하지 않습니다. 상위 모듈에서는 이를 통해 조직 격리, 키스페이스 경계, 네트워크 전송 타입 및 실패 의미를 기술합니다.

`OwnedDatum`, `SqlDecimal` 및 타임스탬프 타입은 SQL 엔진, `core/tuple` 행 인코딩, `kv/tikv` 디코딩 경로에서 병렬로 사용됩니다. 따라서 고정밀 십진수 및 시간 관련 종속성은 crate 수준에서 공유를 유지하며 SQL 방언별로 다른 기능으로 분리되지 않습니다.

## 요청별 CPU 계량

`cpu::CpuMeter`는 비동기 작업의 시작 및 종료 시점에 스레드 CPU 시계를 읽습니다. 네트워크 및 잠금 대기 시간은 과금 대상이 아닙니다. 매니지드 서비스 기본 그룹의 요청당 CPU 한도는 1초입니다.

`UsageSlice`는 워크 코어가 수집기에 전달하는 고정 128바이트 레코드입니다. `user_id`는 인증 시점의 안정적인 데이터베이스 사용자 번호이며, 0은 미할당을 의미합니다. `cpu_ns`는 스레드 CPU 나노초를 보존하며, 사용자별로 합산한 후 환산합니다. 로그인 역할 및 마이크로초 단위 진단 카운트는 과금에 포함되지 않습니다.

## 사용 예시

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 조직 0은 시스템 카탈로그용으로 예약됨; 비즈니스 조직은 0이 아닌 값이어야 합니다.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 왼쪽 폐, 오른쪽 개 구간 [prefix, strinc(prefix)); 0xFF 전체 접두사는 키스페이스 끝까지 확장 가능합니다.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL 수치 타입은 NaN 및 양/음의 무한대를 지원합니다.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 컬럼형 마이크로배치는 고정 폭 컬럼을 저장하며, 독립된 비트맵으로 NULL 값을 기록합니다.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 인터페이스

### ID 및 권한

- `OrgId`: `u64` 타입의 조직 식별자; `SYS`는 0에 대응하며 시스템 카탈로그용으로 예약되어 있습니다. `check_user`는 시스템 조직을 거부합니다.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`: 4단계 네임스페이스 및 디렉터리 개체 식별자입니다.
- `RoleScope`: 역할의 관리 범위 — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. 이 정의는 전체 코드베이스에서 유일하며; 메타데이터 인코딩 및 디코딩을 위해 `to_u8` / `from_u8` 메서드를 제공합니다.
- `StorageEpoch`: 스토리지 에포크. `advance`는 O(1) 절
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`에 해당하는 권한 비트로, 비트 단위 연산 및 `ALL` 조합을 지원합니다.

### 저장소 계층

- `StorageTier`: `Hot`, `Hybrid`, `Cold`. 핫 패스는 기본적으로 `Hot`입니다.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`입니다.
- `TierPolicy`: `Copy`의 계층 및 쓰기 정책. `HOT_ONLY`는 오버헤드 없는 기본값이며, `is_hot_only`와 `allows_write`는 `const fn`입니다. `Cold` 또는 `ReadOnly`는 모두 쓰기를 거부합니다.

### 키 범위

- `KeyBound`: `Unbounded`, `Included`, `Excluded` 세 가지 엔드포인트 유형.
- `KeyRange`: 반개방 구간 `[begin, end)`. `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, `fingerprint`를 제공합니다.
- `strinc`: 접두사의 바로 다음 값. 빈 접두사 또는 전체 `0xFF` 접두사는 `None`을 반환합니다.

### 버전 및 키스페이스

- `Tso`: TiKV PD가 할당하는 64비트 단조 증가 타임스탬프 오라클(46비트 상위 물리적 밀리초 + 18비트 하위 논리 카운터). `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`를 제공합니다.
- `KeyspaceId`: TiKV API v2의 24비트 클러스터 키스페이스 ID를 검증합니다(상한 `MAX_KEYSPACE_ID = 0x00FF_FFFF`). `api_v2_prefix`는 4바이트 `[b'x', b2, b1, b0]`를 출력하고, `api_v2_upper_bound`는 배타적 상한을 반환하며, 마지막 키스페이스는 TiKV의 비공백 `end_key` 규칙에 따라 `[b'y']`를 반환합니다.
- `KeyPrefix`: 스택에 인라인 저장되는 물리적 키 접두사(`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`). `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, `range`를 제공합니다.
- `RootScope`: TiKV 클러스터 수준의 루트 격리 스코프로, `Default`(`"anydb"`), `named`으로 생성되며 비공백이고 `'/'`를 포함하지 않아야 하는 `Named`, 그리고 `Id(KeyspaceId)`를 포함합니다.

### 숫자 및 유형

- `PgNumeric`: 유한 소수 및 `NaN`, `Infinity`, `-Infinity`. 정렬은 PostgreSQL을 따르며, 파싱, 포맷팅 및 0 기준 반올림(반에서 떨어짐)을 지원합니다.
- `SqlType`: PostgreSQL 19 내장 유형, 부호 없는 유형 및 확장 유형(`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), 그리고 MariaDB와 Oracle의 `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`. `oid` / `from_oid`는 양방향 변환이 가능하며, 확장 유형은 순방향/역방향 배열 OID 매핑도 함께 제공합니다.
- `OidMap`: PostgreSQL 네이티브 OID 및 고정 확장 범위 `EXT_BASE`.

### 데이터 모델

- `Datum<'a>`: 텍스트, 바이트열 및 수치 값을 빌려 제로 카피 디코딩을 구현합니다. `Date`(Unix 에포크 기준 일수), `Time` / `TimeTz`(마이크로초), `Interval`, `Vector`, `Oid` 및 `Jsonb`도 포함합니다.
- `OwnedDatum`: 텍스트, 바이트열 및 벡터를 소유하며, 이를 `Datum`으로 다시 빌려올 수 있습니다.
- 월, 일, 마이크로초 세 구성 요소로 표현되는 PostgreSQL `interval` 타입입니다. 여기서 월과 일은 고정 길이의 값이 아닌 달력을 기준으로 한 시간량입니다.
- 하나의 `SmallVec`에 16개 값을 직접 인라인으로 포함하는 행 구조입니다.
- 고정 너비 열 버퍼, 널 비트맵 및 활성 행 선택에 사용되는 `SelVec`을 포함합니다. `SelVec`은 전체 선택과 비트 마스크를 지원합니다.

### 시간 초과

- 문장, 트랜잭션, 트랜잭션 내 유휴 상태, 잠금 대기, 세션 유휴 상태 등 다섯 가지 타임아웃 유형입니다. `sqlstate`와 `message`는 PostgreSQL 19의 SQLSTATE 및 원본 메시지 텍스트에 해당하며, `is_fatal`은 `ERROR`와 `FATAL`을 구분하는 데 사용됩니다.
- 조직, 데이터베이스 또는 역할 수준에서 적용되는 하드 제한입니다. `strict_multi_org`는 다중 조직 격리를 위한 기본값을 제공합니다. `0`은 해당 수준에 제한이 없음을 의미합니다. `validate_child`는 부모보다 느슨한 자식 설정을 거부합니다. `validate_explicit_set`은 범위를 벗어난 값 및 부모가 0이 아닐 때 명시적으로 설정된 `0`(상속하려면 `RESET` 사용)을 거부합니다. `clamp_to`는 런타임에 기존 설정을 부모의 제한에 맞게 조정합니다.
- 세션에서 요청한 타임아웃 값입니다. `0`은 요청되지 않았음을 의미하며, 0이 아닌 모든 제한을 우회할 수 없습니다.
- `resolve`는 세션 요청, 조직, 데이터베이스, 역할 네 가지 수준에서 가장 작은 0이 아닌 값을 선택합니다. `lock_ttl_cap_ms`는 뒤의 세 수준에만 의해 결정되며, 프로세스 수준 전역 제한은 설정하지 않습니다.
- `resolve_conn_limit`: 조직, 데이터베이스, 역할 수준에서 가장 작은 유효한 연결 수 제한을 선택합니다. `0` 또는 음수 값은 해당 수준에 제한이 없거나 상위 수준을 상속함을 의미합니다. 세 수준 모두 제한이 설정되지 않은 경우 `0`을 반환합니다.
- 문장, 트랜잭션, 잠금 세 그룹의 `Instant` 마감 시간을 포함하며 `effective_deadline`, `remaining_ms`, `remaining_dur`, `expired_kind`를 제공합니다. 동시 발생 시 잠금 타임아웃이 우선합니다. 트랜잭션 타임아웃이 먼저 발생하는데, 그 수준이 `FATAL`이기 때문입니다.

### 오류 및 유틸리티

- 분류된 오류입니다. `sqlstate`는 PostgreSQL SQLSTATE에 해당하며, `is_retryable`은 재시도 가능한 충돌을 표시합니다. `to_pg_diag`는 이를 네트워크 전송용 진단 정보로 변환합니다.
- PostgreSQL v3 `ErrorResponse`의 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 필드를 매핑합니다. `with_detail`, `with_hint`, `with_position`, `with_object` 및 일반적인 오류 시나리오용 생성자를 제공합니다.
- `pg_err`: `tool/pgErrSync.js`에서 PostgreSQL 19로부터 생성된 269개의 SQLSTATE 상수와 3,603개의 오류 메시지 템플릿입니다. `lookup_errmsg_sqlstate`는 리터럴 구문 조각을 메시지와 일치시켜 SQLSTATE를 반환합니다.
- `Result<T>`: 항상 `Error`를 사용하는 결과 별칭입니다.
- `crc32`, `now_us`: 체크섬 및 마이크로초 정밀도를 가진 조밀한 정밀도 클록을 기록합니다.
