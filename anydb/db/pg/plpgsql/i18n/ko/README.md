# anydb_plpgsql

PostgreSQL 19의 PL/pgSQL 컴파일러, 인터프리터 및 예외 하위 트랜잭션 엔진.

`CREATE FUNCTION`, `CREATE PROCEDURE` 및 익명 `DO` 블록을 인덱싱된 중간 표현(IR)으로 컴파일하며, 이 IR은 소속된 `hio` 리액터에서 실행됩니다. 변수 슬롯은 컴파일 시점에 번호가 매겨지고, 런타임에는 `Vec<OwnedDatum>`을 통해 인덱스로 직접 읽어 이름 조회가 필요 없습니다.

## 사용법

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

  // 코어당 하나의 캐시를 사용합니다. 캐시 히트 시 이미 컴파일된 IR을 바로 재사용합니다.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 실제 실행기는 prepare/execute를 TiKV 트랜잭션 및 디렉터리에 연결합니다.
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

- 매개변수 및 반환값: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, 스칼라, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- 제어 흐름: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, 동적 `EXECUTE ... USING`.
- 예외 처리: `EXCEPTION`이 있는 블록에 진입할 때 암시적 세이브포인트를 푸시합니다. 예외를 포착한 후에는 해당 블록 내에서 실행된 쓰기 작업과 새로운 비관적 잠금만 롤백하며, 지역 변수는 보존되고 트랜잭션은 사용 가능한 상태를 유지합니다(`25P02` 상태로 진입하지 않음). 또한 `GET STACKED DIAGNOSTICS`를 채웁니다.
- 트랜잭션 제어: 최상위 수준의 비원자적 `CALL procedure()`에서만 `COMMIT`/`ROLLBACK`이 허용됩니다. 명시적 트랜잭션, 일반 함수, 트리거 및 `EXCEPTION` 블록은 모두 `2D000`을 반환합니다. `COMMIT`을 가로지르는 `FOR rec IN SELECT` 커서는 루프 시작 시점에 구체화됩니다.
- `LANGUAGE sql` 인라인 분석: `InlineEligibility`는 가변성, 중복 평가, `STRICT` 정렬, `SECURITY DEFINER`, 함수 수준 `SET` 및 재귀 호출 순환을 검사합니다.

## 의미론

- `DECLARE ... CONSTANT`는 반드시 초기값을 가져야 합니다. 상수에 대한 할당은 컴파일 시 거부됩니다. `NOT NULL` 변수에 `NULL`을 쓰면 `22004`가 발생합니다.
- `GET CURRENT DIAGNOSTICS`는 `ROW_COUNT`만 허용합니다. `GET STACKED DIAGNOSTICS`는 예외 필드를 허용하며, 활성 처리기가 없을 경우 `0Z002`를 발생시킵니다.
- `AND` / `OR`은 SQL 3값 논리에 따라 단락 평가를 수행하므로, `false AND expr`는 `expr`을 평가하지 않습니다.
- 블록에 진입할 때 해당 블록에서 선언된 변수 슬롯이 재설정됩니다. 루프 내의 `DECLARE` 블록은 각 반복 시작 시 변수가 모두 비어 있는 상태가 됩니다.
- `END` 레이블은 해당 블록 또는 루프의 레이블과 일치해야 합니다. 중첩된 블록은 반드시 세미콜론으로 끝나야 합니다.
- `OUT` 매개변수를 가진 `RETURNS SETOF record` 함수는 `RETURN NEXT;`를 통해 행을 반환합니다. `OUT` 매개변수를 가진 스칼라 함수는 실행이 끝날 때 출력 행을 반환합니다.

## 설계

`PlSqlHost`는 오버헤드가 없는 `!Send` 트레이트입니다. 호출 측은 단일 코어 내에서 정적 분산을 통해 전달합니다. 인터프리터는 SQL 텍스트와 매개변수만 호스트에 전달하며, 표현식 내의 함수 호출 및 타입 변환도 호스트를 통해 수행됩니다. 따라서 이 계층은 디렉터리나 타입 I/O에 의존하지 않습니다.

`LoweredRoutine`은 컴파일 출력을 `anydb_sql_vm`으로 저하시킨 후의 고정된 진입점입니다. 루틴 이름과 공유 가상 머신의 진입 블록을 저장하며, `run`은 호출 코어에서 PostgreSQL 표현식 의미론에 따라 실행됩니다. 컴파일 표현식은 계속 발전할 수 있지만, 호출 측은 이 단일 시그니처에만 의존합니다.

`EXCEPTION`의 세이브포인트 깊이는 `PlSqlHost::savepoint_depth`를 통해 노출됩니다. 깊이가 0보다 클 경우, `TableStore`는 이미 영속화된 키가 로컬에서 팝되지 못하는 상황을 피하기 위해 낙관적 `kv_flush`를 지연시킵니다.

함수 캐시는 OID 또는 소스 텍스트 해시로 인덱싱되며, 침입형 연결 리스트를 통해 LRU 리스트를 유지합니다. 조회, 승격 및 퇴출은 모두 `O(1)`입니다.
