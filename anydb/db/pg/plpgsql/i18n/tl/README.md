# anydb_plpgsql

Ang compiler, interpreter, at exception sub-transaction engine ng PL/pgSQL ng PostgreSQL 19.

Pinag-co-compile nito ang mga `CREATE FUNCTION`, `CREATE PROCEDURE`, at anonymous `DO` blocks tungo sa indexed IR, na pinipili sa nag-owning `hio` reactor; ang mga variable slots ay binubuklod sa compile time at binabasa nang direktang gamit ang index sa pamamagitan ng `Vec<OwnedDatum>` sa runtime, walang name lookup.

## Paggamit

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

  // Isang cache bawat core; sa pag-hits, ang pinag-co-compile na IR ay direkta nang ginagamit muli.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ang totoong executor ay kumokonekta ng prepare/execute sa mga TiKV transactions at catalog.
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

## Mga Kakayahan

- Mga parameter at returns: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalars, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- Mga exception: pagpasok ng isang block na may `EXCEPTION`, inilalagay ang isang implicit savepoint; pagkatapos ng catch, ang mga writes at bagong pessimistic locks na ginawa sa block na iyan lamang ang naa-rollback, ang mga local variable ay nananatiling nandyan, at ang transaction ay mananatiling gamitin (nang walang pagpasok sa `25P02`), at ang `GET STACKED DIAGNOSTICS` ay masasagana.
- Kontrol sa transaksyon: ang tanging top-level na hindi-atomic na `CALL procedure()` ang pumapayag sa `COMMIT`/`ROLLBACK`; ang eksplisitong transaksyon, karaniwang function, trigger, at `EXCEPTION` block ay nagbabalik ng `2D000`. Ang `FOR rec IN SELECT` cursor na lumalampas sa `COMMIT` ay ginagawang materialized noong nagsimula ang loop.
- Inline na pagsusuri ng `LANGUAGE sql`: sinusuri ng `InlineEligibility` ang volatility, muling pag-e-evaluate, pagkakasundo ng `STRICT`, `SECURITY DEFINER`, function-level na `SET`, at mga siklo ng recursive call.

## Semantika

- Kailangan ng `DECLARE ... CONSTANT` ng initial value; ang pag-assign sa isang constant ay tinatanggihan sa panahon ng pag-compile; ang pagpapaloob ng `NULL` sa isang `NOT NULL` variable ay nagpapataas ng `22004`.
- Ang `GET CURRENT DIAGNOSTICS` ay tinatanggap lamang ang `ROW_COUNT`; tinatanggap ng `GET STACKED DIAGNOSTICS` ang mga exception field at nagpapataas ng `0Z002` kapag walang active na handler.
- Ang `AND` / `OR` ay nagpapatigil nang maaga ayon sa three-valued logic ng SQL, kaya't ang `false AND expr` ay hindi na-e-evaluate ang `expr`.
- Ang pagpasok sa isang block ay ini-reset ang mga slot na idinagdag nito; ang `DECLARE` block sa loob ng loop ay nagsisimula nang may walang laman na variables sa bawat iteration.
- Ang label ng `END` ay dapat katumbas ng label ng kanyang block o loop; ang mga nested block ay dapat natapos sa semikolon.
- Ang `RETURNS SETOF record` function na may `OUT` parameters ay bumababalik ng mga row gamit ang `RETURN NEXT;`; ang scalar function na may `OUT` parameters ay bumababalik ng output row kapag naabot na ang dulo ng pag-eexecute.

## Disenyo

Ang `PlSqlHost` ay isang zero-overhead `!Send` trait; ang mga caller ay ipinapasa ito sa pamamagitan ng static dispatch sa loob ng isang core. Ang interpreter ay iniaabot lamang ang SQL text at mga parameter sa host, at ang mga function call at type conversion sa mga expression ay pumapas din sa host, kaya't ang layer na ito ay hindi nakadepende sa mga catalog o type I/O.

Ang `LoweredRoutine` ay ang frozen na entry point pagkatapos ma-lower ang compiled output sa `anydb_sql_vm`: iniaalam nito ang pangalan ng routine at ang entry block ng shared na virtual machine, at ang `run` ay gumaganap sa tumatawag na core gamit ang expression semantics ng PostgreSQL. Ang compilation representation ay maaaring magpatuloy na lumalago, habang ang mga caller ay nakadepende lamang sa isang signature na ito.

Ang savepoint depth para sa `EXCEPTION` ay ipinalalim sa pamamagitan ng `PlSqlHost::savepoint_depth`; kapag mas malaki sa zero ang depth, ang `TableStore` ay nagpapaliban ng optimistic na `kv_flush` upang maiwasan ang pagiging hindi-aaalis na local ng mga key na naiwan na.

Ang function cache ay na-index gamit ang OID o source-text hash at pinapanatili ang isang LRU list gamit ang intrusive linked list; ang mga lookup, promotion, at eviction ay lahat ay `O(1)`.
