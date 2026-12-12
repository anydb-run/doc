# anydb_parser

PostgreSQL 19 SQL 프론트엔드: 단일 스캔 DFA 토크나이저, 플랫 `AstArena` 및 재귀 하강 파서.

쿼리, DML, DDL, 권한, 트랜잭션, 진단 문, 멀티테넌트 확장 및 로직 복제 명령을 지원하고, `i8`..`u128` 확장 정수 타입, `$n` 및 `:name` 파라미터를 제공합니다.

식별자와 리터럴은 소스 코드를 직접 참조하며，키워드는 컴파일 타임 `phf` 테이블로 분류；문、표현식과 절 노드는 연속 노드 풀에 저장되고，`StmtId`、`ExprAstId` 및 `NodeList`로 주소 지정하며，단일 노드는 `Box` 또는 중첩 `Vec`을 생성하지 않습니다。

## 사용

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
  // 다중 VALUES, ON CONFLICT 및 RETURNING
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

- `SELECT`: `WITH [RECURSIVE]`, 집합 연산, 그룹화 집합, 윈도우, `ORDER BY`/`LIMIT`/`FETCH`, 행 잠금, `FROM` 함수, `WITH ORDINALITY` 및 `ROWS FROM`.
- 벡터 연산자 `<->`, `<=>`, `<#>`, `<+>`는 일반 연산자 우선순위로 파싱되며, 목표 열, `WHERE`, `ORDER BY`에 사용할 수 있습니다.
- `INSERT`: 다중 `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` 문법 게이트: `RETURNING` 누락, 중재 대상 누락 또는 `RETURNING WITH` 별명 충돌은 모두 파싱 단계에서 `42601`을 반환합니다. 한쪽만 수정할 때 명시적 별명이 다른쪽의 기본값인 `old`/`new`와 중복되는 경우에도 오류가 발생합니다.
- `UPDATE`: `SET` 대입, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, 조인
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/경로/`PROGRAM`、쿼리 소스와 전체 옵션 형식。

DDL 및 권한：

- `CREATE/ALTER/DROP TENANT`、`USE TENANT`，그리고 `SET`/`SHOW`/`RESET`의 `tenant` 등 세션 매개변수。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 열 제약 조건、테이블 제약 조건、기본 키 및 외래 키、`CHECK`、`DEFAULT`、`GENERATED ... AS (...)`의 `STORED`/`VIRTUAL`、`UNIQUE NULLS [NOT] DISTINCT`、식별 열。
- `INDEX`의 `UNIQUE`、`CONCURRENTLY`、`INCLUDE`、부분 인덱스 및 접근 방법，`hnsw`/`ivfflat`의 `vector_l2_ops`、`vector_cosine_ops`、`vector_ip_ops` 연산자 클래스 포함。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（열 목록 및 `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：연결 문자열、게시 목록、`REFRESH`、`ENABLE`/`DISABLE` 및 옵션。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 행 수준 보안：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

제어 및 진단：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `EXPLAIN`의 `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` 및 `FORMAT` 옵션，그리고 `DO $$ ... $$`。
- 구조화 도구 문：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

개별적으로 모델링되지 않은 PostgreSQL 문(`REINDEX` 등)은 괄호 쌍 검사 통과 후 `Stmt::Generic`으로 키워드와 범위를 유지합니다. 알 수 없는 단어 또는 숫자로 시작하는 잘못된 문은 즉시 오류를 반환합니다.

walsender 복제 텍스트 프로토콜은 독립된 진입점에서 파싱되며 SQL 토큰화기를 거치지 않습니다. `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `START_REPLICATION`을 지원합니다.

## 인터페이스

### 진입점

- `parse`: `;`로 구분된 여러 문을 파싱하여 `Parsed`(`AstArena` 및 최상위 `StmtId` 목록)를 반환합니다.
- `parse_with`: `ParseOpt`에 따라 여러 문을 파싱하며 재귀 깊이 상한을 낮출 수 있습니다.
- `parse_expression`: 단일 표현식을 파싱하여 arena와 `ExprAstId`를 반환합니다.
- `parse_expression_with`: `ParseOpt`에 따라 단일 표현식을 파싱합니다.
- `parse_replication_cmd`: walsender 복제 명령 하나를 파싱하여 `ReplicationCmd`를 반환합니다.
- `Lexer`: `Token`을 하나씩 출력합니다.
- `lookup`: 컴파일 시점 키워드 테이블을 조회합니다.

### 노드 풀

- `AstArena`: 단일 노드 풀 및 하위 노드 링크 풀. `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` 인덱스 핸들. `Span`은 바이트 구간을 기록합니다.
- `NodeList`: 연속된 하위 노드 구간으로, `list_slice`, `list_iter`은 할당이 필요 없습니다.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` 및 `Generic`.

### 표현식

- `Expr`: 열 참조, 리터럴, 매개변수, 단항/이항 연산, `IS` 계열 술어, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, 강제 변환, 인덱스, 필드 선택, 함수 호출, `CASE`, 배열, 행 구성, 하위 쿼리, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: 한정 이름, 타입 수식어, 배열 차원 및 파싱된 `SqlType`.

### 진단

- `Error`: 분류, 메시지, 행, 열 및 바이트 오프셋. `sqlstate`는 `42601`, `54001` 또는 `22025`를 반환하고, `to_pg_diag`는 인라인 위치를 함께 제공합니다.
- 중첩 깊이가 `ParseOpt::max_depth`(기본값 192, 0이면 기본값으로 복귀)를 초과하면 `stack depth limit exceeded`를 반환합니다.

## 회귀 테스트 게이트

통합 테스트는 `tool/pg_manifest.json`의 모든 Tier-1 세트를 읽어 `pg/src/test/regress/sql`의 문을 하나씩 파싱합니다.

`expected`가 오류로 표시된 부정 예시, psql 변수 확장(`:name`), `\p`/`\r` 쿼리 버퍼 등 서버로 전송되지 않는 픽스처 조각만 건너뛰며, 나머지 모든 Tier-1 문은 파싱 실패 없이 처리됩니다.
