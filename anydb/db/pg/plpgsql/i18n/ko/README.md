# anydb_plpgsql

PostgreSQL 19의 PL/pgSQL 컴파일러, 인터프리터 및 예외 하위 트랜잭션 엔진.

`CREATE FUNCTION`, `CREATE PROCEDURE` 및 익명 `DO` 블록을 인덱싱된 IR로 컴파일하여 소속 `hio` 리액터에서 실행합니다. 변수 슬롯은 컴파일 시점에 번호가 매겨져 실행 시 `Vec<OwnedDatum>` 인덱스로 직접 읽으며 이름 조회를 하지 않습니다.

## 사용

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // 코어당 하나의 캐시; 히트 시 이미 컴파일된 IR을 바로 재사용.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 실제 실행기는 prepare/execute를 TiKV 트랜잭션 및 카탈로그에 연결.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## 기능

- 매개변수 및 반환: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, 스칼라, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- 제어 흐름: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, 동적 `EXECUTE ... USING`.
- 예외: `EXCEPTION` 블록에 진입할 때 암시적 세이브포인트를 푸시; 포착 후 해당 블록의 쓰기와 신규 비관적 잠금만 롤백하고 지역 변수는 유지되며 트랜잭션은 복원되어 사용 가능(`25P02`로 진입하지 않음), `GET STACKED DIAGNOSTICS`에 정보를 채웁니다.
- 트랜잭션 제어: 최상위 비원자적 `CALL procedure()`에서만 `COMMIT`/`ROLLBACK` 허용; 명시적 트랜잭션, 일반 함수, 트리거 및 `EXCEPTION` 블록 내에서는 `2D000` 반환. `COMMIT`을 가로지르는 `FOR rec IN SELECT` 커서는 루프 진입 시 이미 물리화됨.
- `LANGUAGE sql` 인라인 분석: `InlineEligibility`가 가변성, 중복 평가, `STRICT` 정합성, `SECURITY DEFINER`, 함수 수준 `SET` 및 재귀 호출 사이클을 검사.

## 의미론

- `DECLARE ... CONSTANT`는 반드시 초기값을 지정해야 하며, 상수への 할당은 컴파일 시 거부되고, `NOT NULL` 변수에 `NULL`을 쓰면 `22004`가 보고됨.
- `GET CURRENT DIAGNOSTICS`는 `ROW_COUNT`만 허용하며, `GET STACKED DIAGNOSTICS`는 예외 필드를 허용하되 활성 처리기가 없는 경우 `0Z002`를 보고.
- `AND` / `OR`는 SQL 3값 논리에 따라 단락 평가되므로 `false AND expr`에서 `expr`은 평가되지 않음.
- 블록에 진입할 때 해당 블록이 선언
- `END` 태그는 블록 또는 루프 태그와 일치해야 하며, 중첩 블록은 세미콜론으로 끝나야 합니다.
- `OUT` 매개변수를 가진 `RETURNS SETOF record` 함수는 `RETURN NEXT;`로 행을 반환하며, `OUT` 매개변수를 가진 스칼라 함수는 실행이 끝에 도달하면 출력 행을 반환합니다.

## 설계

`PlSqlHost`는 오버헤드가 없는 `!Send` 트레이트로, 호출 측에서 단일 코어 내 정적 분배 방식으로 전달됩니다. 인터프리터는 SQL 텍스트와 매개변수만 호스트에 넘기며, 표현식 내 함수 호출과 타입 변환도 호스트를 거치므로 여기서는 디렉터리와 타입 I/O에 의존하지 않습니다.

`LoweredRoutine`은 컴파일 산물을 `anydb_sql_vm`으로 축소하는 동결된 진입점입니다. 루틴 이름과 공유 가상 머신의 진입 블록을 저장하며, `run`은 PostgreSQL 표현식 의미론에 따라 호출 코어에서 실행됩니다. 컴파일 표현식은 계속 발전할 수 있고, 호출 측은 오직 이 시그니처에만 의존합니다.

`EXCEPTION`의 세이브포인트 깊이는 `PlSqlHost::savepoint_depth`를 통해 노출됩니다. `TableStore`는 깊이가 0보다 클 때 낙관적 `kv_flush`를 지연시켜, 이미 디스크에 기록된 키를 로컬에서 팝할 수 없는 상황을 방지합니다.

함수 캐시는 OID 또는 소스 텍스트 해시로 인덱싱되며, 침입형 연결 리스트를 사용해 LRU를 유지합니다. 검색, 승격 및 퇴출 모두 `O(1)`입니다.
