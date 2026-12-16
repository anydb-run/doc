# anydb_pg_err

PostgreSQL 19 진단 정보, SQLSTATE 디렉터리, 그리고 `db/pg/*` 하위의 공유 타입 및 내장 함수 메타데이터.

## 모듈 구조

- `pg_err`: `PgDiag`은 PostgreSQL 연결의 진단 페이로드로, 공유 `anydb_base::SqlDiag`의 별칭입니다.
- `pg_err_gen`: 생성된 SQLSTATE 상수, 조건 이름, 메시지 템플릿을 포함하며 `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, `lookup_errmsg_sqlstate`를 노출합니다.
- `oid`: `OidMap`은 `pg_type`의 OID와 배열 OID를 유지 관리하며, 전체 워크스페이스에서 PostgreSQL 타입 번호의 단일 소스 역할을 합니다.
- `pg_type`: `PgTypeMeta`는 각 타입의 `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, `typelem`을 일관되게 제공하며, 확장 타입 이름 매핑 및 타입 이름 해결 기능도 제공합니다.
- `builtin`: 바인더, 디파서, `pg_proc` 딕셔너리가 공유하는 내장 함수 이름의 전체 레지스트리.

## 기능

기본적으로 활성화된 기능은 없습니다. `errmsg-lookup`은 도구나 테스트가 SQLSTATE로 PostgreSQL 메시지 템플릿을 역조회해야 할 경우에만 활성화됩니다. 프로덕션 이미지는 기본적으로 이 테이블을 포함하지 않습니다.

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 타입 메타데이터

`OidMap`과 `PgTypeMeta`는 `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, `db/pg/sysview`에서 공유됩니다. `pg_type` 디렉터리 행 및 행 설명의 `typlen` 값과 논리적 복제용 확장 타입 고지는 모두 여기서 가져오며, 각 계층이 자체 숫자 테이블을 유지 관리하는 것을 방지합니다.

확장 타입은 `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`을 포함합니다. 스칼라 및 1차원 배열의 OID는 모두 `OidMap::EXT_BASE` 이후의 예약 범위 내에 있습니다.
