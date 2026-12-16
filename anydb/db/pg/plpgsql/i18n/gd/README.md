# anydb_plpgsql

Còmaidair, mìneachair, agus innle fo-thasg-obrach eadar-dhealachaidh PL/pgSQL airson PostgreSQL 19.

Còmaid eisean `CREATE FUNCTION`, `CREATE PROCEDURE`, agus blocaichean `DO` gun ainm gu IR le innleag, a tha a' ruith air reactor `hio` an eileach; tha slaidean caochlaidh air an àireamhadh aig ùine còmaidh agus air an leughadh gu dìreach leis an innleag tro `Vec<OwnedDatum>` aig ùine ruith, gun lorgainm.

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

  // Aon chlàsm gach cridhe; nuair a bhios buail, thathar a' cleachdadh an IR còmaichte gu dìreach a-rithist.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Tha an seirbheicheadair fìor a' ceangal prepare/execute ri tasg-obraichean TiKV agus an catalag.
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

- Paramaidean is air ais: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, sgalaran, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Sruth smachd: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamach.
- Eadar-dhealachaidhean: nuair a thèid a-steach do bhloc le `EXCEPTION`, thathar a' bualadh puing-sàbhail chunnta; às dèidh ghabhail, chan eil ach sgrìobhadhean agus crìochan phaisimeach ùra a chaidh a dhèanamh anns a' bhloc sin air an toirt air ais, thèid caochladairean ionadail a chumail, tha an tasg-obrach fhathain cinneasach (gun a bhith a' dol a-steach do `25P02`), agus thathar a' lìonadh `GET STACKED DIAGNOSTICS`.
- Smachd transachaidh: chan eil ach `CALL procedure()` neo-atomic aig an ìre as a' mhadhainn a ceadaicheas `COMMIT`/`ROLLBACK`; till transachaidhean soilleir, foinksan àbhaisteach, trùigearan, agus blocaichean `EXCEPTION` an còd `2D000`. Ma tha cursar `FOR rec IN SELECT` a' leum thairis air `COMMIT`, thèid a dhèanamh stuthach nu a bhios a' luath a' tòiseachadh.
- Anailis `LANGUAGE sql` sa mhàidheadh: tha `InlineEligibility` a' sgrùdadh neo-choisrigteachd, meacnaichidh aithriseil, co-sheòladh `STRICT`, `SECURITY DEFINER`, `SET` aig ìre foincsein, agus cearcallan gairm ath-ghnàthach.

## Semantig

- Feumaidh `DECLARE ... CONSTANT` luach tùsail a bhith aige; thèid suidheachadh do chuanstann a dhiùltadh aig àm co-dhèanamh; ma sgrìobhas tu `NULL` do chaoineal `NOT NULL`, thèid `22004` a thogail.
- Ghabhaidh `GET CURRENT DIAGNOSTICS` ri `ROW_COUNT` a-mhàin; gabhaidh `GET STACKED DIAGNOSTICS` raointean earràidh agus thogaidh `0Z002` nu a tha làimhseachair gnìomhach anns an eile.
- Nì `AND` / `OR` giorr-thomhas a rèir lgig trì-luach SQL, mar sin chan eil `false AND expr` a' meacnaich `expr`.
- A' tòiseachadh bloca ath-shuidhicheas na slochdan a dh'fhaighinn a-mach e; tòisicheas bloca `DECLARE` taobh a-staigh luath le caoinealan falamh air gach atharrais.
- Feumaidh label `END` a bhith co-ionann ris an label aig a bhaile no a' luath; feumaidh blocaichean neachaichte crìoch a chur le semicolan.
- Till foincsean `RETURNS SETOF record` le pàrantan `OUT` reultan tro `RETURN NEXT;`; till foincsean sgalar le pàrantan `OUT` an t-seòrsa a-mach nu a bhios an ruith a' ruighinn na deire.

## Deallhadh

Is e feart `!Send` le neo-chosgaisean a th' air `PlSqlHost`; bidh gairmeadairean ga phasgadh tro sgaoileadh staitigeach taobh a-staigh aon chruth. Cha bheir an eadar-theangaiche ach teacsa SQL agus pàrantan dhan oidhche, agus tha gairmean foincsein agus tionndachaidhean seòrsa ann an abairtean a' dol tron oidhche cuideachd, mar sin chan eil an sgrìob air seo an urra ri cataigealachan no I/O seòrsa.

Is e `LoweredRoutine` an t-àite tùsail reòta às dèidh buaidh co-dhèanamh a thoilleadh gu `anydb_sql_vm`: tha e a' ghlacadh ainm na h-àidh agus am bloc tuairg aig a' mheacanaidh bhiorail cho-roinnte, agus `run` a' ruith air a' chruth a tha a' gairm le seantachas abairtean PostgreSQL. Faodaidh riochdachadh an co-dhèanamh leanmhnas a bhith ag adhartas, ach tha gairmeadairean an urra ris an t-siognatairean aon-seòrsach seo a-mhàin.

Tha doimhneachd puing-sàbhail `EXCEPTION` air a nochdadh tro `PlSqlHost::savepoint_depth`; nu a tha an doimhneachd nas motha na neoni, maireicheas `TableStore` `kv_flush` optimistic gus an urair gun urrainn e don aonaichean a tha mu thràth air a shàbhaladh a bhith air an toirt air falbh gu àiteach.

Tha cache foincsein air a innseachadh le OID no hash teacsa-tùs agus a' cumail liosta LRU tro liosta ceangail teann; tha lorgan, adhartasan, agus toirt air falbh uile `O(1)`.
