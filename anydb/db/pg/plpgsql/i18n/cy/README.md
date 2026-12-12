# anydb_plpgsql

Cyfieithydd, dehonglydd ac peiriant is-drafodion eithriadau PL/pgSQL ar gyfer PostgreSQL 19.

Mae'n cyfieithu `CREATE FUNCTION`, `CREATE PROCEDURE` a blociau `DO` anonymaidd yn IR â mynegai, ac yn ei weithredu ar y reactor `hio` perthnasol; rhifir slytiau newid yn ystod y cyfieithu, ac yn ystod gweithredu darperir eu gwerthoedd yn uniongyrchol drwy fynegai ar `Vec<OwnedDatum>`, heb chwilio enwau.

## Defnydd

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

  // Un casgliad ar gyfer pob craidd; ar ôl cyfatebiad, aildefnyddir yr IR a gyfieithwyd yn syth.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Mae'r gweithredydd gwirioneddol yn cysylltu prepare/execute â thrafodion a chatalog TiKV.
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

## Galluoedd

- Paramedrau a gwerthoedd dychwelyd: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, sgalarau, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Llif rheoli: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, a `EXECUTE ... USING` ddeinamig.
- Eithriadau: Wrth fynd i mewn i floc sydd ag `EXCEPTION`, caiff pwynt cadw cudd ei bwyntio; ar ôl dal yr eithriad, dim ond y newidiadau a wnaed yn y bloc hwn a'r cloiau pesimistaidd newydd y caiff eu dadwneud, tra chadwir newidynnau lleol a gall y drafodion barhau (heb fynd i `25P02`), a llenwir `GET STACKED DIAGNOSTICS`.
- Rheolaeth trafodion: Dim ond `CALL procedure()` haen uchaf nad yw'n atomig sy'n caniatáu `COMMIT`/`ROLLBACK`; mae trafodion mynegiadol, ffwythiannau arferol, ysgogwyr a blociau `EXCEPTION` yn dychwelyd `2D000`. Mae cwrs `FOR rec IN SELECT` sy'n ymestyn dros `COMMIT` eisoes wedi'i fateroli wrth fynd i mewn i'r cylch.
- Dadansoddiad mewn-linell `LANGUAGE sql`: Mae `InlineEligibility` yn gwirio newidioldeb, gwerthuso ailadroddol, cyd-aliniad `STRICT`, `SECURITY DEFINER`, `SET` ar lefel ffwythiant a chylchoedd galw ailadroddol.

## Semanteg

- Mae `DECLARE ... CONSTANT` yn gofyn am werth cychwynnol; gwrthodir neilltuo gwerthoedd i gysonion yn ystod y cyfieithu; pan fyddir yn ysgrifennu `NULL` i newidyn `NOT NULL`, caiff `22004` ei adrodd.
- Mae `GET CURRENT DIAGNOSTICS` yn derbyn `ROW_COUNT` yn unig; mae `GET STACKED DIAGNOSTICS` yn derbyn meysydd eithriad, ac os nad oes proseswr gweithredol, mae'n adrodd `0Z002`.
- Mae `AND` / `OR` yn defnyddio logig tri-gwerth SQL gyda chryno, felly ni werthir `expr` pan fydd `false AND expr`.
- Wrth fynd i mewn i floc, caiff slytiau a ddatganwyd yn y bloc hwnnw eu hailosod; mae blociau `DECLARE` o fewn cylchoedd yn dechrau o newidynnau gwag ym mhob iteriad.
- Rhaid i label `END` gyfateb i label y bloc neu'r cylch, a rhaid i flociau nythog orffen â phuntog.
- Mae ffwythiant `RETURNS SETOF record` ag argymhellion `OUT` yn dychwelyd rhesi drwy `RETURN NEXT;`; mae ffwythiant sgalar ag argymhellion `OUT` yn dychwelyd y rhes allbwn pan fydd yn cyrraedd diwedd y gweithrediad.

## Dyluniad

Mae `PlSqlHost` yn nodiant `!Send` heb gost ychwanegol, ac mae'r galwyr yn ei basio drwy ddosbarthu statig o fewn un craidd. Dim ond testun SQL a pharamedrau y mae'r dehonglydd yn eu trosglwyddo i'r gwesteiwr; mae galwadau ffwythiant a thrawsnewidiadau mathau mewn mynegiadau hefyd yn mynd drwy'r gwesteiwr, felly nid yw hyn yn dibynnu ar y catalog na'r I/O mathau.

Mae `LoweredRoutine` yn fynedfa rewedig sy'n lleihau cynnyrch y cyfieithiad i `anydb_sql_vm`: mae'n cadw enw'r weithdrefn a'r bloc mynediad ar gyfer y peiriant rhithwir a rennir, ac mae `run` yn ei weithredu ar y craidd galw yn unol â semanteg mynegiadau PostgreSQL. Gall y cynrychioliad cyfieithu barhau i ddatblygu, ac mae'r galwyr yn dibynnu ar y sain hon yn unig.

Mae dyfnder y pwyntiau cadw ar gyfer `EXCEPTION` yn cael ei ddatgelu drwy `PlSqlHost::savepoint_depth`; pan fydd y dyfnder yn fwy na sero, mae `TableStore` yn ohirio `kv_flush` optimistaidd er mwyn osgoi methu â dileu'n lleol allweddau sydd eisoes wedi'u sgrifennu i ddisg.

Mae casgliad ffwythiannau wedi'i fynegai gan OID neu grynhoi testun ffynhonnell, ac mae'n defnyddio rhestr gysylltiedig ymyriadol i gynnal LRU; mae chwilio, codi a thynnu allan i gyd yn `O(1)`.
