# anydb_plpgsql

Ang PL/pgSQL compiler, interpreter, at exception subtransaction engine ng PostgreSQL 19.

Kinocompile nito ang `CREATE FUNCTION`, `CREATE PROCEDURE`, at mga anonymous na `DO` block tungo sa isang indexed intermediate representation (IR), na pinapatakbo sa kauukong `hio` reactor; ang mga variable slot ay binibigyan ng numero sa panahon ng compilation, at sa runtime ay direktang binabasa ayon sa index gamit ang `Vec<OwnedDatum>`, nang hindi nangangailangan ng name lookup.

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

  // Isang cache bawat core; kapag may hit, direktang muling ginagamit ang na-compile nang IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ang aktwal na executor ay ikinakabit ang prepare/execute sa mga transaction at directory ng TiKV.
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

## Mga tampok

- Mga parameter at return value: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- Pangangasiwa ng exception: kapag pumasok sa isang block na may `EXCEPTION`, nagpu-push ng isang implicit savepoint; pagkatapos ma-capture, ang mga write operation at bagong pessimistic lock na isinagawa lamang sa loob ng block na iyon ang nire-rollback, habang nananatili ang mga local variable at nananatiling available ang transaction (hindi ito papasok sa estado na `25P02`), at pinupunan ang `GET STACKED DIAGNOSTICS`.
- Pangangasiwa ng transaction: tanging ang top-level na non-atomic na `CALL procedure()` ang pinapayagang gumamit ng `COMMIT`/`ROLLBACK`; ang mga explicit transaction, ordinaryong function, trigger, at `EXCEPTION` block ay lahat nagbabalik ng `2D000`. Ang cursor na `FOR rec IN SELECT` na tumatawid sa `COMMIT` ay nagma-materialize sa simula ng loop.
- Pagsusuri ng inline na `LANGUAGE sql`: sinusuri ng `InlineEligibility` ang mutability, repeated evaluation, pagkakatugma ng `STRICT`, `SECURITY DEFINER`, function-level `SET`, at mga recursive call cycle.

## Semantika

- Ang `DECLARE ... CONSTANT` ay dapat may initial value; ang pag-assign sa isang constant ay tinatanggihan sa panahon ng compilation; ang pagsulat ng `NULL` sa isang `NOT NULL` na variable ay nagti-trigger ng `22004`.
- Ang `GET CURRENT DIAGNOSTICS` ay tumatanggap lamang ng `ROW_COUNT`; ang `GET STACKED DIAGNOSTICS` ay tumatanggap ng mga exception field, at naglalabas ng `0Z002` kapag walang aktibong processor.
- Ang `AND` / `OR` ay sumusunod sa three-valued logic ng SQL para sa short-circuit evaluation, kaya hindi kino-evaluate ang `expr` sa `false AND expr`.
- Kapag pumasok sa isang block, nire-reset ang mga variable slot na idineklara nito; sa mga `DECLARE` block sa loob ng loop, walang laman ang mga variable sa simula ng bawat iteration.
- Ang `END` label ay dapat tumugma sa label ng block o loop kung saan ito naroroon; ang mga nested block ay dapat magtapos sa semicolon.
- Ang isang `RETURNS SETOF record` na function na may `OUT` parameter ay nagbabalik ng mga row gamit ang `RETURN NEXT;`; ang isang scalar function na may `OUT` parameter ay nagbabalik ng output row kapag umabot na sa dulo ang execution.

## Disenyo

Ang `PlSqlHost` ay isang zero-overhead na `!Send` trait; ipinapasa ito ng caller sa pamamagitan ng static dispatch sa loob ng iisang core. Ipinapasa lamang ng interpreter ang SQL text at mga parameter sa host; ang mga function call at type conversion sa mga expression ay isinasagawa rin sa pamamagitan ng host, kaya hindi umaasa ang layer na ito sa directory o type I/O.

Ang `LoweredRoutine` ay isang frozen entry point matapos i-lower ang output ng compilation sa `anydb_sql_vm`: iniimbak nito ang pangalan ng routine at ang entry block ng shared virtual machine, at pinagaganap ng `run` ang execution sa tinawag na core gamit ang PostgreSQL expression semantics. Maaaring patuloy na umunlad ang compiled representation, habang umaasa lamang ang caller sa iisang signature na ito.

Ang savepoint depth ng `EXCEPTION` ay inilalantad sa pamamagitan ng `PlSqlHost::savepoint_depth`; kapag mas mataas sa zero ang depth, ipinagpapaliban ng `TableStore` ang optimistic `kv_flush` upang maiwasan na hindi na ma-pop nang lokal ang mga key na na-persist na.

Ang function cache ay naka-index ayon sa OID o source-text hash, at pinapanatili ang LRU list gamit ang isang intrusive linked list; ang paghahanap, pag-promote, at pag-eject ay lahat `O(1)`.
