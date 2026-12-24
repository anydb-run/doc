# anydb_pg_err

PostgreSQL 19 진단 정보, SQLSTATE 디렉터리 및 `db/pg/*` 아래의 공유 타입과 내장 함수 메타데이터.

## 모듈 구조

- `pg_err`: `PgDiag`는 PostgreSQL 연결의 진단 페이로드이며, 공유되는 `anydb_base::SqlDiag`의 별칭입니다.
- `pg_err_gen`: 생성된 SQLSTATE 상수, 조건 이름 및 메시지 템플릿. `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` 및 `lookup_errmsg_sqlstate`를 제공합니다.
- `oid`: `OidMap`은 `pg_type`에서 가져온 OID와 배열 OID를 유지 관리하며, 전체 작업 공간에서 PostgreSQL 타입 번호의 유일한 소스 역할을 합니다.
- `pg_type`: `PgTypeMeta`는 각 타입의 `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` 및 `typelem`을 통합적으로 제공하며, 확장 타입 이름 매핑과 타입 이름 파싱도 제공합니다.
- `builtin`: 바인더, 역파싱기 및 `pg_proc` 딕셔너리가 공유하는 내장 함수 이름의 전체 등록부.

## 기능

기본적으로 어떤 기능도 활성화되지 않습니다. `errmsg-lookup`은 도구나 테스트에서 SQLSTATE를 통해 PostgreSQL 메시지 템플릿을 역으로 찾아야 할 경우에만 활성화됩니다. 프로덕션 이미지는 기본적으로 이 테이블을 포함하지 않습니다.

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 타입 메타데이터

`OidMap`과 `PgTypeMeta`는 `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` 및 `db/pg/sysview`에서 공유됩니다. `pg_type` 디렉터리 행과 행 설명의 `typlen` 값, 그리고 로직 복제의 확장 타입 선언은 모두 여기서 가져오며, 이를 통해 각 계층이 개별적으로 수치 테이블을 유지 관리하는 것을 방지합니다.

확장 타입에는 `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` 및 `clob`이 포함됩니다. 스칼라와 1차원 배열의 OID는 모두 `OidMap::EXT_BASE` 이후의 예약된 범위에 위치합니다.
