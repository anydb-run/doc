# anydb_plpgsql

Compiléir, míreachtóir agus inneall fo-thrannas eisceipte do PL/pgSQL i nPostgreSQL 19.

Cuimiltear `CREATE FUNCTION`, `CREATE PROCEDURE` agus bloic `DO` neamhainmniúchta ina IR innéiseáilte, agus ritear iad ar an meaisín `hio` atá i gceist; uimhritear sláta athróg ag am comhairlen, agus léitear go díreach trí onaiséid `Vec<OwnedDatum>` ag am rith, gan cuardach ar ainm a dhéanamh.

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

  // Glactha amháin in aghaidh an choin; tar éis bhua, athúsáidtear an IR comhairilte go díreach.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ceanglaíonn an rithneach fíor prepare/execute le thrannais TiKV agus le catálg.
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

## Comas

- Paraiméadarsí agus filleadh: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalach, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Sruth rialaithe: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinimiciúil.
- Eisceipthe: nuair a théar isteach i mbloc le `EXCEPTION`, cuitear sábháilphointe impléiritheach; tar éis gafa, athghaibhtear scríbhinní an bloigh féin agus na gclaonta pessimistic nua amháin, coinnítear na hathróga áitiúla, tá athchóiriú trannais ar fáil (ní téar isteach i `25P02`), agus líontar `GET STACKED DIAGNOSTICS`.
- Riailt trannais: ní cheadaítear `COMMIT`/`ROLLBACK` ach do `CALL procedure()` neamhathaimiciúil ar an leibhéal uachtaraigh; filleadh `2D000` i dtrannais soiléire, i ngnáthfheidhmeacha, i mbruaigh agus i mboic `EXCEPTION`. Tá curcáis `FOR rec IN SELECT` a thrasnaíonn `COMMIT` ábharaithe ag bpointe dul isteach sa fhrithimhíonn.
- Anailís inlíne do `LANGUAGE sql`: seiceáiltear athraíocht, athluacháil, ailíniú `STRICT`, `SECURITY DEFINER`, `SET` ag leibhéal feidhme agus timthimpeall gairimí uathfheidhmíocha ag `InlineEligibility`.

## Semántacha

- Ní mór luach tosaigh a bheith ag `DECLARE ... CONSTANT`; diúltaíonn an comhailt le heisghníomhú ar thairiseach ag am comhairlen; arsaítear `22004` nuair a scríobhtar `NULL` i n-athróg `NOT NULL`.
- Ní ghlacann `GET CURRENT DIAGNOSTICS` ach `ROW_COUNT`; glacann `GET STACKED DIAGNOSTICS` le réimsí eisceipte, agus arsaítear `0Z002` nuair nach bhfuil láimhseálach gníomhach ann.
- Gairideann `AND` / `OR` de réir lógach tríluachach SQL, mar sin ní luacaítear `expr` i `false AND expr`.
- Nuair a théar isteach i mbloc, athshocraítear na sláta a dhíscríobhann an bloc sin; tosaíonn bloic `DECLARE` laistigh de fhrithimhíonn le hathróga folama ar gach amlú.
- Ní mór don lipéad `END` a bheith comhréireach le lipéad an bhlóigh nó den fhrithimhíonn; ní mór do bhloic níos a chríochnú le nódán.
- Úsáideann feidhmeanna `RETURNS SETOF record` le paraiméid `OUT` `RETURN NEXT;` chun línte a fhilleadh; filleann feidhmeanna scalach le paraiméid `OUT` an líne aschuir nuair a bhíonn an gníomhú ag an deireadh.

## Dearadh

Is minic trait `!Send` gan chostas é `PlSqlHost`; cuireann gairmitheoir i ngníomh trí sheoladh staiticiúil laistigh de choin amháin. Ní thugann an míreachtóir ach an téacs SQL agus na paraiméid don óstach; téann gairmithe fheidhmeanna agus tionóiriú cineálacha i nslonnaí freisin tríd an óstach, mar sin ní bhraitheann sé ar chátálg ná ar I/O cineálacha anseo.

Is é pointe isteach íon `LoweredRoutine` nuair a íonfhaighitear toradh comhairlen isteach i `anydb_sql_vm`: coinníonn sé ainm na gnáthnóiméada agus bloc isteach na VM roinnte, ritear `run` ar an coinn gairmithe le semántic slonnaí PostgreSQL. Is féidir an comhartha comhairlen a fhorbairt ar aghaidh; ní bhraitheann gairmitheoirí ach ar an gcomhartha amháin seo.

Nochtar doimhneacht sábháilphointe `EXCEPTION` trí `PlSqlHost::savepoint_depth`; má tá an doimhneacht níos mó ná nialas, déanann `TableStore` móráil ar `kv_flush` optimistic, chun a sheachaint go mbeadh eochracha atá scriosta ar dhís mí-inlíne áitiúil.

Innéiseáiltear an glactha fheidhmeanna de réir OID nó hasáigh an téacs fhoinse, coinnítear LRU le slabhra liosta ionfuitheach, agus is `O(1)` iad cuardach, ardú agus scrios.
