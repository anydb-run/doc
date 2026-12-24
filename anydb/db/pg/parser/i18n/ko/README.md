# anydb_parser

PostgreSQL 19 SQL 프런트엔드: 단일 패스 DFA 어휘 분석기, 플랫 `AstArena` 및 재귀 하강 파서.

쿼리, DML, DDL, 권한, 트랜잭션, 진단 문, 다중 조직 확장 및 로직 복제 명령을 다루며, `i8`에서 `u128`까지의 확장 정수 유형과 `$n` / `:name` 매개변수를 지원합니다.

식별자와 리터럴은 소스 코드에서 직접 빌로우하며, 키워드는 컴파일 타임 `phf` 테이블을 통해 분류됩니다. 문, 표현식 및 절 노드는 연속적인 노드 풀에 상주하며 `StmtId`, `ExprAstId` 및 `NodeList`를 통해 주소 지정됩니다. 단일 노드에는 `Box`나 중첩된 `Vec`가 할당되지 않습니다.

## 사용법

쿼리를 파싱하고 CTE 및 집합 연산을 검사합니다.

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // 재귀 CTE 파싱
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

DML을 파싱하고 충돌 처리 및 `RETURNING`을 검사합니다.

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 여러 행의 VALUES, ON CONFLICT 및 RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

표현식만 파싱할 때는 `parse_expression`을 사용합니다.

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 확장 유형 및 이름 지정 매개변수
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## 문 지원 범위

쿼리 및 데이터 조작:

- `SELECT`: `WITH [RECURSIVE]`, 집합 연산, 그룹화 집합, 윈도우, `ORDER BY`/`LIMIT`/`FETCH`, 행 잠금, `FROM` 함수, `WITH ORDINALITY` 및 `ROWS FROM`.
- 벡터 연산자 `<->`, `<=>`, `<#>`, `<+>`는 일반 연산자 우선순위에 따라 파싱되며, 대상 열, `WHERE` 및 `ORDER BY`에 나타날 수 있습니다.
- `INSERT`: multi-row `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` 구문 게이트: `RETURNING` 누락, 중재 대상 누락 또는 `RETURNING WITH` 별칭 충돌 시 파싱 단계에서 `42601`을 반환합니다. 한쪽만 재작성할 때 다른 쪽의 기본 `old`/`new`와 충돌하는 명시적 별칭 역시 오류를 유발합니다.
- `UPDATE`: `SET` 할당, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, 조인 소스, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/경로/`PROGRAM`, 쿼리 데이터 소스 및 모든 옵션 형식.

DDL 및 권한:

- `CREATE/ALTER/DROP ORG`, `USE ORG` 및 `SET`/`SHOW`/`RESET`을 통해 설정하는 세션 매개변수(예: `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- 열 제약 조건, 테이블 제약 조건, 기본 키/외래 키, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`이 있는 `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` 및 식별 열.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`가 있는 `INDEX`, 부분 인덱스 및 액세스 방법(`hnsw`/`ivfflat`의 `vector_l2_ops`, `vector_cosine_ops` 및 `vector_ip_ops` 연산자 클래스 포함).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE`(열 목록 및 `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: 연결 문자열, 게시 목록, `REFRESH`, `ENABLE`/`DISABLE` 및 옵션.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- 행 수준 보안: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

제어 및 진단:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` 및 `FORMAT` 옵션이 있는 `EXPLAIN` 및 `DO $$ ... $$`.
- 유틸리티 문: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

별로 모델링되지 않은 PostgreSQL 문(예: `REINDEX`)은 괄호 일치 검증을 거친 후 키워드와 스코프를 유지한 채 `Stmt::Generic`으로 보존됩니다. 알 수 없는 단어 또는 숫자로 시작하는 잘못된 문은 오류로 거부됩니다.

walsender 텍스트 복제 프로토콜은 SQL 어휘 분석기를 우회하는 전용 진입점을 통해 파싱되며, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` 및 `START_REPLICATION`을 포함합니다.

## 인터페이스

### 진입점

- `parse`: `;`로 구분된 여러 문을 파싱하여 `AstArena`와 최상위 `StmtId` 목록을 포함하는 `Parsed`를 반환합니다.
- `parse_with`: `ParseOpt`에 따라 여러 문을 파싱하며, 재귀 깊이 제한을 낮출 수 있습니다.
- `parse_expression`: 단일 표현식을 파싱하여 아레나와 `ExprAstId`를 반환합니다.
- `parse_expression_with`: `ParseOpt`에 따라 단일 표현식을 파싱합니다.
- `parse_replication_cmd`: walsender 복제 명령을 파싱하여 `ReplicationCmd`를 반환합니다.
- `Lexer`: `Token`을 하나씩 출력합니다.
- `lookup`: 컴파일 타임 키워드 테이블을 조회합니다.

### 노드 풀

- `AstArena`: 단일 노드 풀과 자식 노드 링크 풀을 제공하며, `push`, `push_expr`, `push_stmt`, `push_list` 메서드를 제공합니다.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` 인덱스 핸들이며, `Span`은 바이트 범위를 기록합니다.
- `NodeList`: 연속적인 자식 노드 범위이며, `list_slice`와 `list_iter`은 메모리 할당이 필요 없습니다.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` 및 `Generic`.

### 식

- `Expr`: 열 참조, 리터럴, 매개변수, 단항/이항 연산, `IS` 계열 술어, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, 형식 변환, 인덱스, 필드 선택, 함수 호출, `CASE`, 배열, 행 생성자, 하위 쿼리, `EXISTS`, `COLLATE`, `AT TIME ZONE` 및 `DEFAULT`.
- `TypeName`: 한정된 이름, 형식 수정자, 배열 차원 및 파싱된 `SqlType`.

### 진단

- `Error`: 분류, 메시지, 줄 번호, 열 번호 및 바이트 오프셋; `sqlstate`는 `42601`, `54001` 또는 `22025`를 반환합니다. `to_pg_diag`에는 위치 정보가 포함됩니다.
- 중첩 깊이가 `ParseOpt::max_depth`(기본값 192, 0일 경우 기본값으로 복귀)를 초과하면 `stack depth limit exceeded`를 반환합니다.

## 회귀 게이트

통합 테스트는 `tool/pg_manifest.json`에서 모든 1단계 테스트 스위트를 로드하고 `pg/src/test/regress/sql`에 있는 각 문을 순차적으로 파싱합니다.

`expected`에서 오류로 표시된 부정적 예시와 서버로 전송되지 않는 픽스처 조각(예: psql 변수 확장(`:name`) 및 `\p`/`\r` 쿼리 버퍼 명령)만 건너뜁니다. 나머지 모든 1단계 문은 반드시 성공적으로 파싱되어야 하며, 실패는 허용되지 않습니다.
