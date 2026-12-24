# anydb_plpgsql

Com-pilidhe, eadar-theangaiche agus einnsean fo-iomairt mearachdan PL/pgSQL airson PostgreSQL 19.

Tha e a' com-pileadh `CREATE FUNCTION`, `CREATE PROCEDURE` agus blocaichean `DO` gun ainm gu riochd eadar-mheadhanach clàraichte (IR), a thèid a ruith air an fhreagair `hio` ris an eil i ceangailte; thèid slotan nan caochladairean a àireamhachadh aig àm com-pilidh, agus aig àm ruith thèid an leughadh gu dìreach a rèir innacsachaidh tro `Vec<OwnedDatum>`, gun lorg ainmean a dhìth.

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

  // Cache airson gach cridhe; nuair a bhios buile ann, ath-chleachdar an IR air a chom-pileadh mu thràth gu dìreach.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Bidh an t-einnsean ruith fìor a' ceangal prepare/execute ri iomairtean agus clàr TiKV.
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

## Feartan

- Paramadairean agus luachan tilleadh: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Sruth smachd: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamach.
- Stiùireadh mearachdan: nuair a thèid a dhol a-steach do bhloc le `EXCEPTION`, cuirtear puing-sàbhalaidh amhaich; às dèidh glacadh, cha tèid ach na h-obraichean sgrìobhaidh agus na glasaidhean pesimisteach ùra a chaidh a dhèanamh taobh a-staigh a' bhloc sin a thilleadh air ais, cumaidh caochladairean pàirtail an cuid luachan, agus fuirichidh an iomairt rim faighinn (cha tèid i gu staid `25P02`), agus lìbhrigear `GET STACKED DIAGNOSTICS`.
- Smachd iomairt: chan fhaodar `COMMIT`/`ROLLBACK` ach aig an ìre as àirde airson `CALL procedure()` nach eil atamach; airson iomairtean follaiseach, gnìomhan àbhaisteach, triggeran agus blocaichean `EXCEPTION`, thèid `2D000` a tilleadh. Thèid cursor `FOR rec IN SELECT` a tha a' sìneadh thar `COMMIT` a mhatamataigeadh aig toiseach na cuairte.
- Anailis in-lìne `LANGUAGE sql`: bidh `InlineEligibility` a' sgrùdadh invariability, ath-mheasadh, co-sheirm `STRICT`, `SECURITY DEFINER`, `SET` aig ìre a' ghnìomh agus cearcallan ghairmean ath-chùrsach.

## Semantig

- Feumaidh `DECLARE ... CONSTANT` luach tùsail a bhith aige; thèid toirt luach do chunbhalach a dhiùltadh aig àm com-pilidh; ma thèid `NULL` a sgrìobhadh gu caochladair `NOT NULL`, thèid `22004` a thilgeil.
- Chan eil `GET CURRENT DIAGNOSTICS` a' gabhail ach `ROW_COUNT`; gabhaidh `GET STACKED DIAGNOSTICS` ri fheartan mearachd, agus ma chan eil pròiseasar gnìomhach ann, thèid `0Z002` a thilgeil.
- Tha `AND` / `OR` a' leantainn loidsig trì-luach SQL airson luachadh goirid; mar sin, cha tèid `expr` a luachadh ann an `false AND expr`.
- Thèid slotan nan caochladairean a dh'ainmichear ann am bloc a ath-shuidheachadh nuair a thèid a dhol a-steach don bhloc; ann am bloc `DECLARE` taobh a-staigh cuairte, bidh na caochladairean uile falamh aig toiseach gach cuairteachaidh.
- Feumaidh leubail `END` a bhith a' freagairt ri leubail a' bhloc no na cuairte anns a bheil e; feumaidh blocaichean nestichte crìochnachadh le semicolon.
- Tha gnìomh `RETURNS SETOF record` le paramadairean `OUT` a' tilleadh loidhnichean tro `RETURN NEXT;`; tha gnìomh scalar le paramadairean `OUT` a' tilleadh an loidhne toraidh nuair a ruigeas an t-ruith aig a cheann thall.

## Deallhadh

Tha `PlSqlHost` na trait `!Send` gun chosgais; bidh an neach-gairm ga phasgadh tro phasgadh statigeach taobh a-staigh aon chridhe. Chan eil an t-eadar-theangaiche a' cur ach teacsa SQL agus paramadairean chun an t-òstair; thèid gairmean gnìomh agus tionndaidhean seòrsa ann am foirmlean a dhèanamh tron òstair cuideachd, agus mar sin chan eil an t-sreath seo an urra ri clàr no I/O seòrsa.

Tha `LoweredRoutine` na phuing-tòiseachaidh reòite às dèidh toradh a' chom-pilidh a lùghdachadh gu `anydb_sql_vm`: stòras e ainm a' mhodail agus am bloc-tòiseachaidh airson a' mheamaid bhirtuail cho-roinnte; bidh `run` ga ruith air an cridhe gairm a rèir seantansan abairtean PostgreSQL. Faodaidh riochd a' chom-pilidh leantainn air adhart ag atharrachadh, agus chan eil an neach-gairm an urra ach ris an aon shoidhne seo.

Tha doimhneachd nam puingean-sàbhalaidh airson `EXCEPTION` air a nochdadh tro `PlSqlHost::savepoint_depth`; nuair a tha an doimhneachd nas motha na neoni, leanaidh `TableStore` air adhart le `kv_flush` dòchasach gus casg a chur air iuchraichean a chaidh a chruadhachadh bho bhith rim faighinn tuilleadh gu h-ionadail.

Tha cache nan gnìomhan clàraichte a rèir OID no has a' thùs-teacsa, agus cumaidh e liosta LRU tro shreath chonaltraidh ionnsaigheach; tha lorg, àrdachadh agus cur a-mach uile `O(1)`.
