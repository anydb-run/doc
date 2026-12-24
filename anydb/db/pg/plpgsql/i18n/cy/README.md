# Gwrthgyfreithiwr, dehonglwyydd a chynjyn is-ddartrasiad eithriadau PL/pgSQL ar gyfer PostgreSQL 19.

Cyfieithydd, dehonglydd a phwiriant is-drafodaeth eithriadau PL/pgSQL ar gyfer PostgreSQL 19.

Mae'n cyfieithu `CREATE FUNCTION`, `CREATE PROCEDURE` a blociau anenwedig `DO` i gynrychioliad canolradd (IR) mynegadwy, a redegir ar y reactor `hio` perthnasol; rhifir lleoedd newid yn ystod y cyfieithu, ac yn ystod gweithredu darperir eu cynnwys yn uniongyrchol yn ôl mynegiad drwy `Vec<OwnedDatum>`, heb angen chwilio enwau.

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

  // Un storfa gach fesul craidd; pan fydd yn taro, defnyddir yr IR a gyfieithwyd eisoes yn uniongyrchol.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Mae'r gweithredydd gwirioneddol yn cysylltu prepare/execute â thrafodaethau a chatalog TiKV.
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

## Nodweddion

- Paramedrau a gwerthoedd dychwelyd: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, sgalarau, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Llif rheolydd: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dynaidd.
- Delio ag eithriadau: wrth fynd i mewn i floc sydd ag `EXCEPTION`, cyhoeddir pwynt cadw cudd; ar ôl dal yr eithriad, dim ond y gweithrediadau ysgrifennu a'r cloeon pesimistaidd newydd a gynhaliwyd o fewn y bloc hwnnw y caiff eu dadwneud, gan gadw newidynnau lleol a chadw'r drafodaeth ar gael (heb fynd i'r cyflwr `25P02`), a llenwi `GET STACKED DIAGNOSTICS`.
- Rheolyd traffodaeth: dim ond `CALL procedure()` haen uchaf nad yw'n atomig sy'n caniatáu `COMMIT`/`ROLLBACK`; mae traffodaethau mynegiadol, ffwythiannau cyffredin, ysgogwyr a blociau `EXCEPTION` i gyd yn dychwelyd `2D000`. Mae cwrsoriau `FOR rec IN SELECT` sy'n ymestyn ar draws `COMMIT` yn cael eu materoli ar ddechrau pob cylch.
- Dadansoddiad mewnosodedig `LANGUAGE sql`: mae `InlineEligibility` yn gwirio amrywioldeb, ailwerthuso, cyd-aliniad `STRICT`, `SECURITY DEFINER`, `SET` ar lefel ffwythiant a chylchoedd galw ailadroddol.

## Semegoleg

- Mae angen i `DECLARE ... CONSTANT` gael gwerth cychwynnol; gwrthodir neilltuo gwerthoedd i gysonion yn ystod y cyfieithu; mae ysgrifennu `NULL` i newidyn `NOT NULL` yn achosi `22004`.
- Mae `GET CURRENT DIAGNOSTICS` yn derbyn `ROW_COUNT` yn unig; mae `GET STACKED DIAGNOSTICS` yn derbyn meysydd eithriad, ac os nad oes proseswr gweithredol ar hyn o bryd, mae'n taflu `0Z002`.
- Mae `AND` / `OR` yn dilyn rhesymeg tri-gwerth SQL ar gyfer gwerthu byr, felly ni werthir `expr` pan fydd `false AND expr`.
- Wrth fynd i mewn i floc, caiff ei leoedd newidyn datganiadol eu hailosod; mewn blociau `DECLARE` o fewn cylchoedd, mae'r newidynnau'n wag ar ddechrau pob iteriad.
- Mae'n rhaid i label `END` gyfateb i label y bloc neu'r cylch lle mae'n sefyll; rhaid i flociau nythog ddod i ben â phuntog.
- Mae ffwythiant `RETURNS SETOF record` â pharamedrau `OUT` yn dychwelyd rhesi drwy `RETURN NEXT;`; mae ffwythiant sgalar â pharamedrau `OUT` yn dychwelyd y rhes allbwn pan fydd gweithredu'n cyrraedd y diwedd.

## Dyluniad

Mae `PlSqlHost` yn nodwedd `!Send` heb gost; mae'r galwyr yn ei basio drwy ddosbarthu statig o fewn un craidd. Dim ond testun SQL a pharamedrau y mae'r dehonglydd yn eu pasio i'r gwesteiwr; caiff galwadau ffwythiant a thrawsnewidiadau mathau mewn mynegiadau hefyd eu cwblhau drwy'r gwesteiwr, felly nid yw'r haen hon yn dibynnu ar gatalog na mynediad i fathau.

Mae `LoweredRoutine` yn bwynt mynedo wedi'i rewi ar ôl gostwng allbwn y cyfieithiad i `anydb_sql_vm`: mae'n storio enw'r weithdrefn a'r bloc mynediad ar gyfer y peiriant rhithwir a rennir, ac mae `run` yn ei gweithredu ar y craidd galw yn ôl semanteg mynegiadau PostgreSQL. Gall y cynrychioliad cyfieithu barhau i ddatblygu, tra bod y galwyr yn dibynnu ar y sain hon yn unig.

Mae `PlSqlHost::savepoint_depth` yn datgelu dyfnder y pwyntiau cadw o `EXCEPTION`; pan fydd y dyfnder yn fwy na sero, mae `TableStore` yn oedi `kv_flush` optimistaidd i osgoi gwneud i allweddi a ddarostyngwyd yn barod beidio â gallu cael eu tynnu'n lleol.

Mae storfa gach ffwythiannau yn cael ei mynegadu gan OID neu grynhoi testun ffynhonnell, ac mae'n cadw rhestr LRU drwy gysylltiad mewnosodedig; mae chwilio, codi a chael eu taflu allan i gyd yn `O(1)`.
