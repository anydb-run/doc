# anydb_parser

PostgreSQL 19 SQL 프런트엔드: 단일 패스 DFA 렉서, 플랫 `AstArena`, 재귀 하강 파서.

쿼리, DML, DDL, 권한, 트랜잭션, 진단 문, 다중 조직 확장, 논리적 복제 명령을 지원하며 `i8`..`u128` 확장 정수 타입과 `$n` / `:name` 파라미터를 포함합니다.

식별자와 리터럴은 소스에서 직접 참조하며, 키워드는 컴파일 타임 `phf` 테이블로 분류됩니다. 문, 표현식, 절 노드는 `StmtId`, `ExprAstId`, `NodeList`로 주소 지정되는 연속 노드 풀에 위치하며, 개별 노드가 `Box` 또는 중첩 `Vec`을 할당하지 않습니다.

## 사용법

쿼리를 파싱하고 CTE 및 집합 연산을 검사합니다:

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

DML을 파싱하고 충돌 처리 및 `RETURNING`을 검사합니다:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 다중 행 VALUES, ON CONFLICT, RETURNING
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

표현식만 파싱할 때는 `parse_expression`을 사용합니다:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 확장 타입 및 이름 지정 파라미터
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

- `SELECT`: `WITH [RECURSIVE]`, 집합 연산, 그룹화 세트, 윈도우, `ORDER BY`/`LIMIT`/`FETCH`, 행 잠금, `FROM` 함수, `WITH ORDINALITY`, `ROWS FROM`.
- 벡터 연산자 `<->`, `<=>`, `<#>`, `<+>`는 일반 연산자 우선순위로 파싱되며 대상 열, `WHERE`, `ORDER BY`에 나타날 수 있습니다.
- `INSERT`: multi-row `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` 문법 게이트: `RETURNING` 누락, 조정 대상 누락, 또는 `RETURNING WITH` 별칭 충돌은 모두 파싱 시점에 `42601`을 반환합니다. 한쪽만 재작성된 경우, 다른쪽의 기본 `old`/`new`와 충돌하는 명시적 별칭도 오류를 발생시킵니다.
- `UPDATE`: `SET` 할당, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, 조인 소스, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/경로/`PROGRAM`, 쿼리 소스, 및 모든 옵션 형태.

DDL 및 권한:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, 그리고 `SET`/`SHOW`/`RESET`를 통한 `org`와 같은 세션 매개변수.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- 컬럼 제약조건, 테이블 제약조건, 기본키/외래키, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`를 포함하는 `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, 및 아이덴티티 컬럼.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, 부분 인덱스, 및 액세스 방법을 포함한 `INDEX`, 여기에는 `hnsw`/`ivfflat`용 `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` 연산자 클래스도 포함됩니다.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (컬럼 목록 및 `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: 연결 문자열, 발행 목록, `REFRESH`, `ENABLE`/`DISABLE`, 및 옵션.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- 행 수준 보안: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

제어 및 진단:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, `FORMAT` 옵션을 사용한 `EXPLAIN`, 그리고 `DO $$ ... $$`.
- 유틸리티 문장: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL에서 개별적으로 모델링되지 않은 문장(예: `REINDEX`)은 괄호 매칭 검증을 통과한 후에도 키워드와 범위를 `Stmt::Generic`으로 유지하며, 알려지지 않은 단어 또는 숫자로 시작하는 잘못된 문장은 오류로 거부됩니다.

walsender 텍스트 복제 프로토콜은 SQL lexer를 우회하는 전용 진입점을 통해 파싱되며, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `START_REPLICATION`을 지원합니다.

## 인터페이스

### 진입점

- `parse`: 세미콜론(`;`)으로 구분된 여러 문장을 파싱하여 `Parsed`(`AstArena`와 최상위 `StmtId` 목록)를 반환합니다.
- `parse_with`: `ParseOpt`에 따라 여러 문장을 파싱하며, 재귀 깊이 제한을 낮출 수 있습니다.
- `parse_expression`: 단일 식을 파싱하여 아레나와 `ExprAstId`를 반환합니다.
- `parse_expression_with`: `ParseOpt`에 따라 단일 식을 파싱합니다.
- `parse_replication_cmd`: walsender 복제 명령을 파싱하여 `ReplicationCmd`를 반환합니다.
- `Lexer`: `Token`을 하나씩 순차적으로 출력합니다.
- `lookup`: 컴파일 타임 키워드 테이블을 조회합니다.

### 노드 풀

- `AstArena`: 단일 노드 풀과 하위 노드 링크 풀; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` 인덱스 핸들; `Span`은 바이트 범위를 기록합니다.
- `NodeList`: 연속된 하위 노드 범위; `list_slice`와 `list_iter`는 할당이 필요 없습니다.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, `Generic`.

### 식

- `Expr`: 컬럼 참조, 리터럴, 매개변수, 단항/이항 연산, `IS` 계열 조건자, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, 형 변환, 인덱스 접근, 필드 선택, 함수 호출, `CASE`, 배열, 행 생성자, 서브쿼리, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: 한정 이름, 타입 수식어, 배열 차원, 파싱된 `SqlType`.

### 진단

- `Error`: 카테고리, 메시지, 줄, 열, 바이트 오프셋; `sqlstate`는 `42601`, `54001`, `22025`를 반환하며, `to_pg_diag`에는 입력 내 위치가 포함됩니다.
- 중첩 깊이가 `ParseOpt::max_depth`를 초과하면(기본값 192; 0 값은 기본값으로 복원) `stack depth limit exceeded`가 반환됩니다.

## 회귀 테스트 게이트

통합 테스트는 `tool/pg_manifest.json`에서 모든 Tier-1 스위트를 로드하고 `pg/src/test/regress/sql`의 모든 문을 개별적으로 파싱합니다.

`expected`에서 오류로 표시된 부정적 예제와 서버로 전혀 전송되지 않는 픽스처 조각(예: psql 변수 확장(`:name`), `\p`/`\r` 쿼리 버퍼 명령)만 건너뜁니다. 나머지 모든 Tier-1 문은 실패 없이 파싱되어야 합니다.
