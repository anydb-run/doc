# anydb_plpgsql

Ang PL/pgSQL compiler, interpreter, at exception subtransaction engine ng PostgreSQL 19.

Ikinocompile nito ang `CREATE FUNCTION`, `CREATE PROCEDURE`, at mga anonymous na `DO` block sa may-index na IR, na ipinapatakbo sa kakaakalang `hio` reactor; ang mga variable slot ay binibigyan ng numero sa compile time, at sa runtime ay direktang binabasa gamit ang index ng `Vec<OwnedDatum>` nang walang name lookup.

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

  // Isang cache bawat core; kapag tumama ang cache, direktang muling ginagamit ang na-compile nang IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ikinokonekta ng aktwal na executor ang prepare/execute sa mga transaction at catalog ng TiKV.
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

- Mga parameter at return: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, at dynamic na `EXECUTE ... USING`.
- Exception: Kapag pumasok sa isang block na may `EXCEPTION`, nagpi-push ng isang implicit savepoint; pagkatapos ma-capture, ang mga isinulat at bagong pessimistic lock lamang ng block na iyon ang nire-rollback, habang nananatili ang mga local variable at nagiging available muli ang transaction (hindi pumapasok sa `25P02`), at pinupunan ang `GET STACKED DIAGNOSTICS`.
- Transaction control: Tanging ang top-level na non-atomic na `CALL procedure()` ang pinapayagang gumamit ng `COMMIT`/`ROLLBACK`; sa loob ng explicit transaction, ordinaryong function, trigger, at `EXCEPTION` block, nagre-return ng `2D000`. Ang cursor ng `FOR rec IN SELECT` na tumatawid sa `COMMIT` ay na-materialize na pagpasok sa loop.
- Pagsusuri sa inline ng `LANGUAGE sql`: Sinusuri ng `InlineEligibility` ang mutability, repeated evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, at recursion call cycle.

## Semantika

- Ang `DECLARE ... CONSTANT` ay dapat magdala ng initial value; ang pag-assign sa constant ay tinatanggihan sa compile time; ang pagsulat ng `NULL` sa isang `NOT NULL` na variable ay nagre-report ng `22004`.
- Ang `GET CURRENT DIAGNOSTICS` ay tumatanggap lamang ng `ROW_COUNT`; ang `GET STACKED DIAGNOSTICS` ay tumatanggap ng mga exception field, at nagre-report ng `0Z002` kapag walang aktibong handler.
- Ang `AND` / `OR` ay may SQL three-value logic short-circuit, kaya hindi kino-evaluate ng `false AND expr` ang `expr`.
- Pagpasok sa isang block, nire-reset ang mga slot na idineklara sa block na iyon; ang `DECLARE` block sa loob ng loop ay nagsisimula sa walang variable sa bawat iteration.
- Ang `END` label ay dapat tumugma sa label ng block o loop, at ang mga nested block ay dapat magtapos sa semicolon.
- Ang isang `RETURNS SETOF record` na function na may `OUT` parameter ay nagre-return ng row gamit ang `RETURN NEXT;`; ang isang scalar function na may `OUT` parameter ay nagre-return ng output row kapag umabot sa dulo ang execution.

## Disenyo

Ang `PlSqlHost` ay isang zero-overhead na `!Send` trait, kung saan ipinapasa ito ng caller sa pamamagitan ng static dispatch sa loob ng iisang core. Ipinapasa lamang ng interpreter ang SQL text at mga parameter sa host; ang mga function call at type conversion sa expression ay dumadaan din sa host, kaya hindi ito umaasa sa catalog o type I/O.

Ang `LoweredRoutine` ay isang frozen entry point na resulta ng pag-dimension down ng compile output para sa `anydb_sql_vm`: iniimbak nito ang pangalan ng routine at ang entry block ng shared VM, at ipinapatakbo ng `run` sa calling core gamit ang semantika ng ekspresyon ng PostgreSQL. Ang representasyon ng compilation ay maaaring patuloy na i-evolve, at ang caller ay umaasa lamang sa lagda na ito.

Ang lalim ng savepoint ng `EXCEPTION` ay inilalantad sa pamamagitan ng `PlSqlHost::savepoint_depth`; kapag mas malaki sa zero ang lalim, ipinagpapaliban ng `TableStore` ang optimistic na `kv_flush` upang maiwasan na hindi na ma-pop nang lokal ang mga key na naisulat na sa disk.

Ang function cache ay naka-index ayon sa OID o source-text hash, at gumagamit ng intrusive linked list para sa LRU; ang paghahanap, pag-promote, at pag-evict ay pawang `O(1)`.
