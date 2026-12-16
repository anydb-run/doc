# anydb_plpgsql

PostgreSQL 19의 PL/pgSQL 컴파일러, 인터프리터, 예외 하위 트랜잭션 엔진입니다.

`CREATE FUNCTION`, `CREATE PROCEDURE`, 비명명 `DO` 블록을 인덱싱된 IR로 컴파일하며, 해당 IR는 소유 `hio` 리액터에서 실행됩니다. 변수 슬롯은 컴파일 시 번호가 지정되고, 런타임에 이름 조회 없이 `Vec<OwnedDatum>`을 통해 인덱스로 직접 읽습니다.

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

  // 코어당 캐시 하나; 캐시 매시 컴파일된 IR를 직접 재사용합니다.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 실제 실행기는 prepare/execute를 TiKV 트랜잭션 및 카탈로그에 연결합니다.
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

- 파라미터 및 반환: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, 스칼라, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- 제어 흐름: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, 동적 `EXECUTE ... USING`.
- 예외: `EXCEPTION` 블록에 진입하면 암묵적 세이브포인트가 푸시됩니다. 캐치 후, 해당 블록 내에서 수행된 쓰기 및 신규 비관적 잠금만 롤백되며, 로컬 변수는 보존되고, 트랜잭션은 계속 사용 가능한 상태(`25P02` 진입 없이)를 유지하며, `GET STACKED DIAGNOSTICS`에 값이 설정됩니다.
- 거래 제어: 최상위 비자바트믹 `CALL procedure()`에서만 `COMMIT`/`ROLLBACK`이 허용되며, 명시적 트랜잭션, 일반 함수, 트리거, `EXCEPTION` 블록에서는 `2D000`이 반환된다. `COMMIT`에 걸친 `FOR rec IN SELECT` 커서는 루프 시작 시에 물리화된다.
- `LANGUAGE sql` 인라인 분석: `InlineEligibility`는 변동성, 반복 평가, `STRICT` 정렬, `SECURITY DEFINER`, 함수 레벨 `SET`, 재귀 호출 사이클을 검사한다.

## 의미론

- `DECLARE ... CONSTANT`에는 반드시 초기값이 있어야 하며, 상수로의 할당은 컴파일 시에 거부된다. `NOT NULL` 변수에 `NULL`을 할당하면 `22004`가 발생한다.
- `GET CURRENT DIAGNOSTICS`는 `ROW_COUNT`만 허용하며, `GET STACKED DIAGNOSTICS`는 예외 필드를 허용하고 활성 핸들러가 없으면 `0Z002`를 발생시킨다.
- `AND` / `OR`은 SQL 삼값 논리에 따라 단락 평가를 수행하므로, `false AND expr`의 경우 `expr`이 평가되지 않는다.
- 블록에 진입하면 해당 블록이 선언한 슬롯이 초기화되며, 루프 내의 `DECLARE` 블록은 매 반복마다 빈 변수 상태로 시작한다.
- `END` 라벨은 해당 블록 또는 루프의 라벨과 일치해야 하며, 중첩된 블록은 세미콜론으로 종료해야 한다.
- `OUT` 매개변수가 있는 `RETURNS SETOF record` 함수는 `RETURN NEXT;`를 통해 행을 반환하며, `OUT` 매개변수가 있는 스칼라 함수는 실행이 끝에 도달하면 출력 행을 반환한다.

## 설계

`PlSqlHost`는 제로 오버헤드 `!Send` 트레이트이며, 호출 측은 단일 코어 내에서 정적 디스패치를 통해 전달한다. 인터프리터는 호스트에 SQL 텍스트와 매개변수만 전달하며, 표현식 내 함수 호출과 형식 변환도 호스트를 통해 이루어지므로 이 레이어는 카탈로그나 형식 I/O에 의존하지 않는다.

`LoweredRoutine`은 컴파일 결과를 `anydb_sql_vm`으로 로우어링한 후의 고정된 진입점이다: 루틴 이름과 공유 가상 머신의 진입 블록을 저장하고, `run`은 PostgreSQL 표현식 의미론으로 호출 측 코어에서 실행된다. 컴파일 표현은 계속 진화할 수 있지만, 호출 측은 이 하나의 서명에만 의존한다.

`EXCEPTION`에 대한 세이브포인트 깊이는 `PlSqlHost::savepoint_depth`를 통해 노출되며, 깊이가 0보다 클 경우 `TableStore`는 이미 영속화된 키를 로컬에서 팝할 수 없게 되는 것을 방지하기 위해 낙관적 `kv_flush`를 지연시킨다.

함수 캐시는 OID 또는 소스 텍스트 해시로 인덱싱되며, intrusive 연결 리스트를 통해 LRU 리스트를 유지한다. 조회, 승격, 제척 모두 `O(1)`이다.
