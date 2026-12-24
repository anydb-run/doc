# anydb_plpgsql

Comhandóir, léiritheoir agus innlín fo-thrashmharú eisceabánach PL/pgSQL do PostgreSQL 19.

Cuíonn sé bloic `CREATE FUNCTION`, `CREATE PROCEDURE` agus bloic neamhainmneachtaithe `DO` ina léaráid idirmheánach innéacsaithe (IR), a ruitheann ar an ngné thagata `hio` uilíochta; uimhritear na slotanna athróg ag am an chomhadóireachta, agus léitear go díreach de réir innéise tríd an `Vec<OwnedDatum>` ag am an rith, gan díleabhuir ainmneacha.

## Úsáid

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

  // Cach amháin in aghaidh an chroí; nuair a mbuaítear, úsáidear an IR chomhchodaithe go díreach arís.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Cuíonn an réalaitheoir fíor prepare/execute le trasnmharú TiKV agus an catálog.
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

## Gnéithe

- Paraiméidí agus luachanna a fhilleann: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scálach, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Sreabhadh rialaithe: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinimiciúil `EXECUTE ... USING`.
- Láimhseáil eisceabán: nuair a bhreathnaítear bloic a bhfuil `EXCEPTION` uaipe, seolann pointe coimeádta impliuchtach; tar éis gloifne, ní athshreabhdhúnn ach na gníomhaíochtaí scríbhne a rinneadh laistigh den bhloc sin agus na glasanna pearsaíocha nua, coinnítear na hathróg áitiúla, fanann an trasnmharú inúsáidte (ní théann isteach i stádas `25P02`), agus líontar `GET STACKED DIAGNOSTICS`.
- Smár trasnmharú: ní cheadaítear `COMMIT`/`ROLLBACK` ach le `CALL procedure()` neamhthuaslarach ar an leibhéal uachtarach; tionlaíonn trasnmharú explicit, feidhmeanna ginearálta, treoluais agus bloic `EXCEPTION` `2D000`. Ábhartaítear an cuar `FOR rec IN SELECT` thar `COMMIT` ag tosú na leathach.
- Anailís inlíne `LANGUAGE sql`: seiceálann `InlineEligibility` athraitheas, athúscáil, alíniú `STRICT`, `SECURITY DEFINER`, `SET` ar leibhéal na feidhme, agus fáinní glaocha uathamhaithe.

## Semantacs

- Caithfidh `DECLARE ... CONSTANT` a bheith le luach tosaigh; dínealtaítear leithdháil do chónstant ag am an chomhadóireachta; spreagann scríobhadh `NULL` isteach in athróg `NOT NULL` an `22004`.
- Ní ghlacann `GET CURRENT DIAGNOSTICS` ach `ROW_COUNT`; glacann `GET STACKED DIAGNOSTICS` réimsí eisceabána, agus scaoileann `0Z002` nuair nach bhfuil láithreoir gníomhach ann。
- Leanann `AND` / `OR` loighic thríluachach SQL le haghaidh úscála ghearrthair, mar sin ní úscaíonn `false AND expr` ar `expr`.
- Athshocraítear na slotanna athróg a dháilítear sa bhloc nuair a théann isteach ann; in bhloc `DECLARE` laistigh de leathach, bíonn gach athróg folamh ag tosú gach aitéartha.
- Caithfidh an lipéad `END` a bheith ag comhgháireáil le lipéad an bhlóic nó an leathach ina bhfuil sé; caithfidh bloic nestithe a bheith ina n-deireadh le buntás.
- Fillear sraith le feidhm `RETURNS SETOF record` a bhfuil paraiméadar `OUT` uaipe trína `RETURN NEXT;`; fillear sraith aschuir ag deireadh feidhm scálach a bhfuil paraiméadar `OUT` uaipe nuair a shroichtear deireadh an rith.

## Dearadh

Is é `PlSqlHost` trait `!Send` gan chustas; seolann an glaochóir é trasna aon chroí amháin trí dhínáil statach. Ní sheolann an léiritheoir ach téacs SQL agus paraiméidí don oíche, agus déantar glaoch feidhme agus tiontú cineach i sleasán na slánbhraite le linn an chomhpháirtithe freisin, mar sin ní bhraitheann an chiseal seo ar chatálog ná ar I/O cineach.

Is é `LoweredRoutine` pointe tionscnaimh shostaithe tar éis amach a bheith álaghdaithe go dtí `anydb_sql_vm`: coimeádann sé ainm an chleachtáin agus bloc tionscnaimh an VM choiteann, agus rithítear `run` ar an gcroí glaoigh le séimintic slásanna PostgreSQL. Is féidir an léaráid chomhadóireachta leanúint a dhéanamh, agus ní bhraitheonn an glaochóir ach ar shín amháin seo.

Nochtar doimhneacht phointe coimeádta `EXCEPTION` trí `PlSqlHost::savepoint_depth`; nuair a bhíonn an doimhneacht níos mó ná nialas, moillíonn `TableStore` `kv_flush` optamach, chun a seachaint go mbeadh eochracha paraitéite ann nach féadfar a phópáil go áitiúil.

Innéacsáiltear cach feidhme de réir OID nó heascáin téacs foinse, agus coinnítear liosta LRU le sliabhán ionghabhálach; is `O(1)` iad coimhdeamh, ardú agus ascaireadh.
