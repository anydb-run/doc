# anydb_base

anydb의 모든 레이어에서 공유되는 기본 타입: org 및 객체 식별자, 권한 비트, 키 범위, 버전 스탬프, PostgreSQL 숫자형, 제로 카피 `Datum`, 컬럼 기반 마이크로 배치, 통합 오류.

`anydb_int`에만 의존하며 I/O를 수행하지 않음. 상위 레이어는 이를 사용하여 조직 격리, 키스페이스 경계, 와이어 타입, 실패 의미론을 기술함.

`OwnedDatum`, `SqlDecimal`, 타임스탬프 타입은 SQL 엔진, `core/tuple` 행 인코딩, `kv/tikv` 디코드 경로에서 동시에 사용됨. 따라서 고정밀도 십진수 및 시간 의존성은 크레이트 수준에서 공유되며 SQL 구문별 기능으로 분리되지 않음.

## 사용법

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 조직 0은 시스템 카탈로그에 예약되어 있으며, 비즈니스 조직은 0이 아니어야 합니다.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 반개방 구간 [prefix, strinc(prefix)); 모든 0xFF 접두사는 키스페이스 끝까지 확장됩니다.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL 숫자형은 NaN과 양/음의 무한대를 지원합니다.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 컬럼 기반 마이크로 배치는 고정 폭 컬럼을 저장하고, null을 기록하기 위해 별도의 비트맵을 사용합니다.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## 인터페이스

### 식별 및 권한

- `OrgId`: `u64` 조직 식별자; `SYS`는 0이며 시스템 카탈로그에 예약되어 있음. `check_user`는 시스템 조직을 거부함.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: 4단계 네임스페이스 및 카탈로그 객체 식별자 (`ScopeId`는 Mode A 공유 템플릿에 선행 격리를 제공하며, `ColId`는 Fory Tag ID로도 사용됨).
- `RoleScope`: 역할의 관리 범위 — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. 저장소 전체에서 단일 정의이며, `to_u8` / `from_u8`은 메타데이터 인코딩 및 디코딩을 위해 제공됨.
- `StorageEpoch`: 저장소 세대. `advance`는 O(1) 절단 및 만료된 작업 격리에 사용됨.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`에 대한 권한 비트로, 비트 연산 및 `ALL` 조합을 지원함.

### 저장소 계층

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; 핫 패스의 기본값은 `Hot`입니다.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`입니다.
- `TierPolicy`: `Copy`에 대한 계층화 및 쓰기 정책; `HOT_ONLY`는 제로 오버헤드 기본값입니다; `is_hot_only`와 `allows_write`는 `const fn`입니다; `Cold` 또는 `ReadOnly` 모두 쓰기를 거부합니다.

### 키 범위

- `KeyBound`: 세 가지 엔드포인트 유형 — `Unbounded`, `Included`, `Excluded`입니다.
- `KeyRange`: 반개간 `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, `fingerprint`를 제공합니다.
- `strinc`: 접두사의 즉각적 후속값; 빈 접두사 또는 전체 `0xFF` 접두사의 경우 `None`을 반환합니다.

### 버전 및 키스페이스

- `Tso`: TiKV PD가 할당하는 64비트 단조 타임스탬프 오라클(상위 46비트 물리 밀리초 + 하위 18비트 논리 카운터); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`를 제공합니다.
- `KeyspaceId`: TiKV API v2용 24비트 클러스터 키스페이스 ID를 검증합니다(상한 `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix`는 4바이트 `[b'x', b2, b1, b0]`를 출력합니다; `api_v2_upper_bound`는 배타적 상한을 반환하며, TiKV의 비공백 `end_key` 규칙에 맞추어 마지막 키스페이스의 경우 `[b'y']`를 반환합니다.
- `KeyPrefix`: 인라인 스택(`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`) 내 물리적 키 접두사; `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, `range`를 제공합니다.
- `RootScope`: TiKV 클러스터 레벨 루트 격리 스코프로, `Default`(`"anydb"`), `Named`(`named`를 통해 생성; 비공백 및 `'/'` 불포함 검증), `Id(KeyspaceId)`를 포함합니다.

### 숫자 및 유형

- `PgNumeric`: 유한 소수점 숫자 및 `NaN`, `Infinity`, `-Infinity`; 정렬은 PostgreSQL을 따릅니다; 파싱, 서식 지정, 제로 기준 절반올림을 지원합니다.
- `SqlType`: PostgreSQL 19 내장 유형, 부호 없는 및 와이드 확장 유형(`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), MariaDB 및 Oracle의 `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` 포함; `oid` / `from_oid`는 양방향이며, 확장 유형은 배열 OID 순방향/역방향 매핑도 함께 제공합니다.
- `OidMap`: PostgreSQL 네이티브 OID 및 고정 확장 범위 `EXT_BASE`입니다.

### 데이터 모델

- `Datum<'a>`: 텍스트, 바이트 문자열, 숫자 값을 차용하여 제로-복사 디코딩을 수행합니다; `Date`(Unix epoch 기준 일수), `Time` / `TimeTz`(마이크로초), `Interval`, `Vector`, `Oid`, `Jsonb`도 포함합니다.
- `OwnedDatum`: 텍스트, 바이트 문자열, 벡터를 소유하며 `Datum`으로 재차용 가능합니다.
- `PgInterval`: PostgreSQL `interval`을 개월, 일, 마이크로초 단위의 세 구성 요소로 표현하며, 개월과 일은 고정된 기간이 아닌 달력 기반의 양입니다.
- `RowSlice<'a>`: `SmallVec` 내에 16개의 값을 인라인으로 포함하는 행입니다.
- `BatchChunk`: 고정 너비의 컬럼 버퍼, 널 비트맵, 그리고 활성 행 선택을 위한 `SelVec`입니다. `SelVec`은 전체 선택 및 비트 마스크를 지원합니다.

### 시간 초과

- `TimeoutKind`: 문, 트랜잭션, 트랜잭션 내 유휴, 잠금 대기, 세션 유휴 등 다섯 가지 시간 초과 범주입니다. `sqlstate`와 `message`는 PostgreSQL 19의 SQLSTATE 및 원본 메시지 텍스트에 매핑되며, `is_fatal`은 `ERROR`와 `FATAL`을 구분합니다.
- `TimeoutCeiling`: 조직, 데이터베이스 또는 역할 수준에서 적용되는 절대 상한입니다. `strict_multi_org`는 다중 조직 격리의 기본값을 제공합니다. `0`은 해당 수준에서 제한이 없음을 의미합니다. `validate_child`는 부모보다 느슨한 하위 수준 설정을 거부합니다. `validate_explicit_set`은 범위를 벗어난 값과 부모가 0이 아닐 때 명시적으로 지정된 `0`을 모두 거부합니다(대신 `RESET`을 사용하여 상속해야 합니다). `clamp_to`는 런타임에 기존 설정을 부모의 상한으로 조이게 합니다.
- `TimeoutCfg`: 세션에서 요청한 시간 초과 값입니다. `0`은 요청되지 않았음을 의미하며, 0이 아닌 상한을 우회할 수 없습니다.
- `EffectiveTimeout`: `resolve`는 세션 요청, 조직, 데이터베이스, 역할의 네 계층에 걸쳐 가장 작은 0이 아닌 값을 선택합니다. `lock_ttl_cap_ms`는 후자의 세 계층에 의해서만 결정되며, 프로세스 수준의 전역 상한은 없습니다.
- `resolve_conn_limit`: 조직, 데이터베이스, 역할 계층 중 가장 작은 유효 연결 상한을 선택합니다. `0` 또는 음수는 해당 계층에서 제한이 없거나 상속됨을 의미합니다. 세 계층 중 어느 것도 제한을 설정하지 않은 경우 `0`을 반환합니다.
- `TimeoutBudget`: 문, 트랜잭션, 잠금에 대한 세 세트의 `Instant` 마감기한으로, `effective_deadline`, `remaining_ms`, `remaining_dur`, `expired_kind`를 노출합니다. 동점 시 잠금 시간 초과가 우선하며, 트랜잭션 시간 초과는 `FATAL`이므로 가장 먼저 표시됩니다.

### 오류 및 유틸리티

- `Error`: 분류된 오류입니다. `sqlstate`는 PostgreSQL SQLSTATE에 매핑되고, `is_retryable`은 재시도 가능한 충돌을 플래그하며, `to_pg_diag`는 네트워크 전송용 진단 정보로 변환합니다.
- `PgDiag`: PostgreSQL v3 `ErrorResponse`의 `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` 필드를 매핑합니다. `with_detail`, `with_hint`, `with_position`, `with_object` 및 일반적인 오류 사례에 대한 생성자를 제공합니다.
- `pg_err`: `tool/pgErrSync.js`를 통해 PostgreSQL 19에서 생성된 269개의 SQLSTATE 상수와 3,603개의 오류 메시지 템플릿; `lookup_errmsg_sqlstate`는 문자열 조각을 기반으로 메시지를 일치시켜 SQLSTATE를 반환합니다.
- `Result<T>`: 항상 `Error`를 사용하는 결과 별칭입니다.
- `crc32`, `now_us`: 마이크로초 해상도의 기록 체크섬과 대략적인 시계입니다.
