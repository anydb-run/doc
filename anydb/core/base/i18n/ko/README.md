# anydb_base

anydb 모든 계층에서 공유하는 기본 타입: 테넌트 및 객체 식별자, 권한 비트, 키 범위, 버전 타임스탬프, PostgreSQL 수치, 제로 복사 `Datum`, 열 기반 마이크로배치 및 통합 오류.

`anydb_int`에만 의존하며 IO를 수행하지 않습니다. 상위 계층에서 테넌트 격리, 키 공간 경계, 온라인 타입 및 실패 시맨틱을 설명하는 데 사용합니다.

`OwnedDatum`、`SqlDecimal` 및 타임스탬프 타입은 SQL 엔진, `core/tuple` 행 인코딩, `kv/tikv` 디코딩 경로에서 동시에 사용되므로 고정 소수점 십진수 및 시간 관련 기능은 crate 수준에서 공유하며 SQL 방언별로 기능 분리를 하지 않습니다.

## 사용법

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0번 테넌트는 시스템 디렉터리에 예약되어 있으며, 비즈니스 테넌트는 반드시 0이 아니어야 합니다.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // 반개방 구간 [prefix, strinc(prefix))이며, 0xFF로만 구성된 접두사는 키 공간 끝까지 확장됩니다.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric은 NaN 및 양/음의 무한대를 지원합니다.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 열 기반 마이크로배치는 고정 너비 열을 저장하며, 독립적인 비트맵으로 null 값을 기록합니다.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 인터페이스

### 식별자 및 권한

- `TenantId`: `u64` 테넌트 식별자. `SYS`는 0으로 시스템 디렉터리에 예약됩니다. `check_user`는 시스템 테넌트를 거부합니다.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: 4단계 네임스페이스 및 디렉터리 객체 식별자(`ScopeId`는 Mode A의 공유 템플릿 선행 격리에 사용되며, `ColId`는 Fory Tag ID로도 사용됩니다).
- `RoleScope`: 역할의 관리 범위. `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`로, 전체 저장소에서 유일하게 정의됩니다. `to_u8` / `from_u8`은 메타데이터 인코딩/디코딩에 사용됩니다.
- `StorageEpoch`: 스토리지 세대. `advance`는 O(1) 절단 및 이전 작업 격리에 사용됩니다.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` 권한 비트. 비트 연산 및 `ALL` 조합을 지원합니다.

### 스토리지 계층

- `StorageTier`: `Hot`, `Hybrid`, `Cold`. 핫 경로는 기본적으로 `Hot`입니다.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`의 계층 및 쓰기 정책. `HOT_ONLY`는 오버헤드 없는 기본값이며, `is_hot_only`와 `allows_write`는 `const fn`입니다. `Cold` 또는 `ReadOnly`는 모두 쓰기를 거부합니다.

### 키 범위

- `KeyBound`: `Unbounded`, `Included`, `Excluded` 세 가지 끝점.
- `KeyRange`: 반개방 구간 `[begin, end)`이며, `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, `fingerprint`를 제공합니다.
- `strinc`: 접두사의 바로 다음 값. 빈 접두사 또는 0xFF로만 구성된 접두사는 `None`을 반환합니다.

### 버전 및 키 공간

- `Tso`: TiKV PD가 할당하는 64비트 단조 증가 Timestamp Oracle(상위 46비트 물리적 밀리초 + 하위 18비트 논리 카운터). `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`를 제공합니다.
- `KeyspaceId`: TiKV API v2의 24비트 클러스터 keyspace ID를 검증합니다(최대값 `MAX_KEYSPACE_ID = 0x00FF_FFFF`). `api_v2_prefix`는 4바이트 `[b'x', b2, b1, b0]`를 출력하고, `api_v2_upper_bound`는 배타적 상한을 제공합니다. 마지막 keyspace는 TiKV의 비공백 `end_key` 규칙에 맞춰 `[b'y']`를 반환합니다.
- `KeyPrefix`: 인라인 스택에 저장되는 물리적 키 접두사(`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`). `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, `range`를 제공합니다.
- `RootScope`: TiKV 클러스터 수준의 루트 격리 영역. `Default`(`"anydb"`), `Named`(`named`로 생성하며 비공백이고 `'/'`를 포함하지 않음을 검증), `Id(KeyspaceId)`를 포함합니다.

### 수치 및 타입

- `PgNumeric`: 유한 십진수에 `NaN`, `Infinity`, `-Infinity`를 지원하며 정렬은 PostgreSQL을 따릅니다. 파싱, 포맷팅 및 제로에서 떨어지는 방향으로 반올림을 지원합니다.
- `SqlType`: PostgreSQL 19 내장 타입, 부호 없는 및 고위폭 확장 타입(`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), 그리고 MariaDB 및 Oracle의 `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`. `oid` / `from_oid` 양방향 매핑을 제공하며, 확장 타입은 배열 OID의 정방향 및 역방향 매핑을 함께 제공합니다.
- `OidMap`: PostgreSQL 기본 OID와 고정 확장 구간 `EXT_BASE`.

### 데이터 모델

- `Datum<'a>`: 텍스트, 바이트열, 수치를 참조하여 제로 복사 디코딩. 이외에 `Date`(Unix 에포크 기준 일수), `Time` / `TimeTz`(마이크로초), `Interval`, `Vector`, `Oid`, `Jsonb`가 있습니다.
- `OwnedDatum`: 텍스트, 바이트열, 벡터를 소유하며, `Datum`으로 다시 참조할 수 있습니다.
- `PgInterval`: PostgreSQL `interval`의 월, 일, 마이크로초 3단위 표현. 월과 일은 고정된 시간 단위가 아닌 달력 기반 단위입니다.
- `RowSlice<'a>`: `SmallVec`에 16개 값을 인라인으로 포함하는 행입니다.
- `BatchChunk`: 고정 너비 열 버퍼, null 비트맵 및 `SelVec` 활성 행 선택을 처리합니다. `SelVec`은 전체 선택과 비트 마스크를 지원합니다.

### 시간 초과

- `TimeoutKind`: 문, 트랜잭션, 트랜잭션 내 유휴 상태, 잠금 대기 및 세션 유휴 상태 등 5가지 시간 초과입니다. `sqlstate`와 `message`는 PostgreSQL 19의 SQLSTATE 및 원문에 대응하며, `is_fatal`은 `ERROR`와 `FATAL`을 구분합니다.
- `TimeoutCeiling`: 테넌트, 데이터베이스 또는 역할 중 어느 한 계층에 적용되는 하드 상한입니다. `strict_multi_tenant`는 멀티 테넌트 격리에 대한 기본값을 제공합니다. `0`은 해당 계층에 제한이 없음을 의미합니다. `validate_child`는 상위 계층보다 느슨한 하위 계층 구성을 거부하며, `validate_explicit_set`은 상위 계층이 0이 아닐 때 경계를 초과하는 값과 명시적 `0`을 모두 거부하고 대신 `RESET`을 사용하여 상속하도록 합니다. `clamp_to`는 런타임에 상위 계층에 맞춰 기존 구성을 축소합니다.
- `TimeoutCfg`: 세션이 요청한 시간 초과 값으로, `0`은 요청하지 않았음을 의미하며 0이 아닌 상한을 우회할 수 없습니다.
- `EffectiveTimeout`: `resolve`는 세션 요청과 테넌트, 데이터베이스, 역할 등 4개 계층 중 가장 작은 0이 아닌 값을 가져옵니다. `lock_ttl_cap_ms`는 뒤의 3개 계층에 의해서만 결정되며 프로세스 수준 전역 상한은 존재하지 않습니다.
- `resolve_conn_limit`: 테넌트, 데이터베이스, 역할 3개 계층 중 가장 작은 유효 연결 상한을 가져옵니다. `0`과 음수는 해당 계층에 제한이 없거나 상속됨을 의미하며, 3개 계층 모두 제한을 설정하지 않으면 `0`을 반환합니다.
- `TimeoutBudget`: 문, 트랜잭션, 잠금 3개 그룹의 `Instant` 만료 시간을 제공합니다. `effective_deadline`, `remaining_ms`, `remaining_dur`, `expired_kind`를 지원합니다. 동점일 경우 잠금이 우선하며, 트랜잭션 시간 초과는 `FATAL` 우선순위로 먼저 보고됩니다.

### 오류 및 도구

- `Error`: 오류를 분류합니다. `sqlstate`는 PostgreSQL SQLSTATE에 매핑되고, `is_retryable`은 재시도 가능한 충돌을 표시하며, `to_pg_diag`는 온라인 진단 정보로 변환합니다.
- `PgDiag`: PostgreSQL v3 `ErrorResponse`의 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 필드를 매핑하며, `with_detail`, `with_hint`, `with_position`, `with_object` 및 빈번한 오류 생성자를 제공합니다.
- `pg_err`: `tool/pgErrSync.js`에서 PostgreSQL 19를 기반으로 생성된 269개 SQLSTATE 상수와 3603개 오류 템플릿입니다. `lookup_errmsg_sqlstate`는 리터럴 구간에 따라 메시지를 일치시켜 SQLSTATE를 반환합니다.
- `Result<T>`: `Error`를 고정적으로 사용하는 결과 별칭입니다.
- `crc32`, `now_us`: 무결성 확인 및 마이크로초 수준의 대략적인 클록을 기록합니다.
