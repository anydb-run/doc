# anydb_plpgsql

Com-pileadair, eadar-theachdaiche agus einnsean fo-iomairt airson mearachdan ann an PL/pgSQL de PostgreSQL 19.

Com-pileas e `CREATE FUNCTION`, `CREATE PROCEDURE` agus blocaichean gun ainm `DO` gu IR le clàr-amais, agus ruigeas e air an `hio` heap aig a bheil e; thèid slotan chaochladairean a àireamhachadh aig àm com-pileadh, agus aig àm ruith thèid an leughadh dìreach le clàr-amais `Vec<OwnedDatum>`, gun lorg ainmean.

## Cleachdadh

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

  // Aon tasgaidh gach cridhe; nuair a bhios buileachadh ann, ath-chleachdar an IR air a chom-pileadh sa bhad.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Bidh an t-easbhaidh fìor a' ceangal prepare/execute ri iomairt TiKV agus an catalog.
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

## Comasan

- Paramadairean agus toraidhean: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Sruth-smachd: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, agus `EXECUTE ... USING` dinimigeach.
- Mearachdan: Nuair a thèid a-ste
- Smachd transactain: chan eil `COMMIT`/`ROLLBACK` ceadaichte ach do `CALL procedure()` neo-atomach aig ìre as tice; thillear `2D000` taobh a-staigh transactain sònraichte, gnìomhan àbhaisteach, gineadairean is blocaichean `EXCEPTION`. Tha an cuairt `FOR rec IN SELECT` a tha a' dol thairis air `COMMIT` air a stèidheachadh nuair a thèir a-steach don lùib.
- Mion-sgrùdadh in-lìne `LANGUAGE sql`: nì `InlineEligibility` sgrùdadh air atharrachaidheachd, luachadh dùbailte, co-sheirm `STRICT`, `SECURITY DEFINER`, `SET` aig ìre a' ghnìomh, agus cearcallan gairmean ath-chuairteachail.

## Semantachd

- Feumaidh `DECLARE ... CONSTANT` luach tòiseachaidh a bhith aige; thèid luachadh do chunbhalach a dhiùltadh aig ùine compaileadh; nuair a sgrìobhar `NULL` gu caochladair `NOT NULL`, thèid `22004` a thilgeil.
- Chan eil `GET CURRENT DIAGNOSTICS` a' gabhail ach `ROW_COUNT`; gabhaidh `GET STACKED DIAGNOSTICS` ri fioladan euslaint, agus nuair nach eil pròiseasar gnìomhach ann, thèid `0Z002` a thilgeil.
- Tha `AND` / `OR` a' dèanamh gearradh goirid a rèir loidsig trì-luach SQL, agus mar sin cha tèid `expr` a luachadh ann an `false AND expr`.
- Thathar a' cur às do shuidheachaidhean a chaidh a mhìneachadh san bhlocaig nuair a thèir a-steach dha, agus bidh bloca `DECLARE` taobh a-staigh lùib a' tòiseachadh bho chreagan falamh aig gach ath-aithris.
- Feumaidh an comharra `END` a bhith co-ionann ris an comharra bloca no lùib, agus feumaidh blocaichean neadaichte deiread le cam.
- Bidh gnìomhan `RETURNS SETOF record` le paramadairean `OUT` a' tilleadh sreathan le `RETURN NEXT;`; bidh gnìomhan sgalarach le paramadairean `OUT` a' tilleadh sreath-taighe nuair a ruigeadh deireadh na crìochnachaidh.

## Dealbhadh

'S e feart `!Send` gun chosgais a th' ann an `PlSqlHost`, a thèid a phasadaidh le sgaoileadh staitigeach ann an niughlàir singilte. Chan urraidh an eadar-mhìneachair ach teacsa SQL is paramadairean don òstair; bidh gairmean gnìomhan is tionndachaidhean seòrsa ann an slat-ghlacadh a' dol tron òstair cuideachd, agus mar sin chan eil tuairmeachadh air catalog no I/O seòrsa an seo.

'S e fo-inbhe shèidh de phròiseact coimpiutaig gu `anydb_sql_vm` a th' ann an `LoweredRoutine`: 's e ainm na rootine is bloca ionnaidh a' mhacgnaidh cho-roinnte a tha a sàbhailte, agus bidh `run` a' cur an gnìomh seimiantach slat-glacadh PostgreSQL air an niughlàir gairme. Faodaidh riochd coimpiutaig leantainn a' fàs, ach chan eil an gairme an urra ach ris an fo-sgrìobhadh aon-ghin sin.

Thèir doimhneachd puing-sàbhail `EXCEPTION` a nochdadh tro `PlSqlHost::savepoint_depth`; nuair a tha doimhneachd nas motha na niallas, bidh `TableStore` a' cur dachaig air `kv_flush` so-mhaireach, gus seasmhachd cheug a sheachnadh nach fhaighear a ghluasad gu in-mhùthail.

Thèir còc gnìomhan a innseach le OID no hash teacsa-tùs, le cinn-lìosta in-inbhir a' cumail LRU; lorg, togail is cur às uile `O(1)`.
