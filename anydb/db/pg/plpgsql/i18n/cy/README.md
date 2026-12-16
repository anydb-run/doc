# Gwrthgyfreithiwr, dehonglwyydd a chynjyn is-ddartrasiad eithriadau PL/pgSQL ar gyfer PostgreSQL 19.

Gwrthgyfreithiwr, dehonglydd a einjin cyn-ddartrasiad eithriadau PL/pgSQL PostgreSQL 19.

Mae'n gwrthgyfreithio blocoedd `CREATE FUNCTION`, `CREATE PROCEDURE` a `DO` enwog i IR ffugluniedig sy'n gweithredu ar y cynnyrch `hio` sy'n berchen arno; rhifir slotiau newidynnau amser gwrthgyfreithio a'u darllenir yn uniongyrchol drwy ffugluniad drwy `Vec<OwnedDatum>` ar amser gweithrediad, heb chwiliad enw.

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

  // Un cyfluchrau fesul craidd; ar gwrthdarpar, mae'r IR a gwrthgyfreithiwyd yn cael ei ailddefnyddio'n uniongyrchol.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Mae'r gweithredydd gwirioneddol yn cysylltu paratoi/gweithredu â darthasau TiKV a'r catalog.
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

- Paramau a gwybodaeth ad-dro: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, sgalaraidd, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Llif rheolydd: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dynaidd.
- Eithriadau: mae myned i floc gyda `EXCEPTION` yn gysylltu cynnil yn anghyffredinol; ar ôl dal eithriad, dim ond ysgrifennu a chyfeirio pessimistig newydd a wnaethpwyd yn y floc hwnnw sy'n cael eu dychwelyd, mae newidynnau lleol yn cael eu cadw, mae'r dartrasiad yn parhau'n defnyddiol (heb fynedu `25P02`), a `GET STACKED DIAGNOSTICS` yn cael ei lenwi.
- Rheolaeth trafodion: dim ond `CALL procedure()` an-atomig ar lefel uchaf sy'n caniatáu `COMMIT`/`ROLLBACK`; mae trafodion esboniol, ffwythiannau arferol, trigwyr, a chloci `EXCEPTION` yn dychwelyd `2D000`. Mae cyrsor `FOR rec IN SELECT` sy'n ymestyn dros `COMMIT` yn cael ei deillio pan mae'r dolenn yn dechrau.
- Dadansoddeg ar-lein `LANGUAGE sql`: mae `InlineEligibility` yn gwirio hewdrusedd, gwerthusiad ailadroddus, cydlynu `STRICT`, `SECURITY DEFINER`, `SET` ar lefel ffwythiad, a sylchoedd alwau ailgyfunol.

## Semegoleg

- Rhaid i `DECLARE ... CONSTANT` gael gwerth cychwynnol; gwrthodir dynodi at gysonyn ar amser cympilo; mae ysgrifennu `NULL` i newidyn `NOT NULL` yn codi `22004`.
- Mae `GET CURRENT DIAGNOSTICS` yn derbyn `ROW_COUNT` yn unig; mae `GET STACKED DIAGNOSTICS` yn derbyn meidd eithriadau ac yn codi `0Z002` pan na bodola gweithredydd gweithredol.
- Mae `AND` / `OR` yn cael eu cortio yn fyr yn ôl lloeg tri-gwerth SQL, felly nid yw `false AND expr` yn gwerthusio `expr`.
- Wrth fewnolcloch, ailosodir y sleotiau a ddatgelwyd gan y bloc; mae bloc `DECLARE` mewn dolenn yn dechrau gydag newidynnau gwag ar bob ailadroddiad.
- Rhaid i label `END` gyfateb â label ei bloc neu ei dolenn; rhaid i blociau nythiedig orffen â rhysym.
- Mae ffwythiant `RETURNS SETOF record` gyda pharamedrau `OUT` yn dychwelyd rhain trwy `RETURN NEXT;`; mae ffwythiant sgwlar gyda pharamedrau `OUT` yn dychwelyd y rhes allbwn pan mae gweithrediad yn cyrraedd y diwedd.

## Dyluniad

Mae `PlSqlHost` yn nodwedd `!Send` dim tanioff; mae alwyr yn ei basio trwy darparhau statig o fewn un craidd. Mae'r dehonglydd yn pasio testun SQL a pharamedrau yn unig i'r gwesteiwr, ac mae alwau ffwythiannau a throsglwyddiadau math mewn dychryniadau hefyd yn mynd trwy'r gwesteiwr, felly nid yw'r haen hon yn dibynnu ar gatalogau na I/O math.

Mae `LoweredRoutine` yn bwynt mewnfae osod ar ôl gostwng allbawn cyflwynedig i `anydb_sql_vm`: mae'n storio enw'r rhithop a'r bloc mewnfae o'r peiriant gryl cyfrannol, a mae `run` yn gweithredu ar y craidd alw gydag ystyrion dychryniad PostgreSQL. Gall yr gynrychiolaeth gyflwyno barhau i ddatblygu, tra bod alwyr yn dibynnu ar y llofnod unigol hwn yn unig.

Mae dwf y pwynt cadw ar gyfer `EXCEPTION` yn cael ei ddarganfod trwy `PlSqlHost::savepoint_depth`; pan fo'r dwf yn fwy na sero, mae `TableStore` yn oedi `kv_flush` optimeistaidd i osgoi gwneud allweddau cadwedig yn amhosib eu gwystranu'n lleol.

Mae'r cyflwynadur ffwythiant wedi'i asnod trwy OID neu hash testun ffynhonnell ac yn cadw rhestr LRU trwy rhestr gysylltiedig gwrthrymaidd; mae chwiliadau, cynyddu, ac tynnu i gyd `O(1)`.
