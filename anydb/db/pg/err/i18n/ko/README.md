# anydb_pg_err

PostgreSQL 19 진단, SQLSTATE 디렉터리 및 `db/pg/*`에서 공유하는 타입과 내장 함수 메타데이터.

## 모듈 구조

- `pg_err`: `PgDiag`은 PostgreSQL 라인 진단 페이로드이며, 공유 `anydb_base::SqlDiag`에 별칭으로 연결됩니다.
- `pg_err_gen`: 생성된 SQLSTATE 상수, 조건명 및 메시지 템플릿으로, 대외적으로 `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, `lookup_errmsg_sqlstate`를 노출합니다.
- `oid`: `OidMap`은 `pg_type`의 OID와 배열 OID를 관리하며, 워크스페이스 전체에서 유일한 PostgreSQL 타입 번호 출처입니다.
- `pg_type`: `PgTypeMeta`는 각 타입의 `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, `typelem`을 일관되게 제공하며, 확장 타입명 매핑과 타입명 해석도 함께 제공합니다.
- `builtin`: 내장 함수명 전체 목록으로, 바인더, 역파싱기 및 `pg_proc` 딕셔너리가 함께 조회합니다.

## 기능

기본 기능은 비어 있습니다. `errmsg-lookup`은 도구나 테스트에서 SQLSTATE 기준으로 PostgreSQL 메시지 템플릿을 역조회해야 할 때만 활성화되며, 프로덕션 이미지는 기본적으로 해당 테이블을 포함하지 않습니다:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 타입 메타데이터

`OidMap`과 `PgTypeMeta`는 `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, `db/pg/sysview`에서 공유합니다. `pg_type` 디렉터리 행, 행 설명의 `typlen`, 논리 복제의 확장 타입 공지는 모두 여기서 값을 가져오므로 각 계층이 개별적으로 숫자 테이블을 유지하지 않습니다.

확장 타입은 `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`를 포함하며, 스칼라와 1차원 배열의 OID는 모두 `OidMap::EXT_BASE` 이후의 예약된 범위에 속합니다.
