# anydb_plpgsql

Compiléir, abhruitheoir agus innleabhair fo-mhalartais eisceipte PL/pgSQL do PostgreSQL 19.

Aitreoidear bloic `CREATE FUNCTION`, `CREATE PROCEDURE` agus bloic anaonamacha `DO` go IR innéacsaithe, a rithtear ar an imoibrí `hio` atá sa cheann; uimhritear sleoibhdí athruga ag am an aitreóire agus léitear díreacha de réir innéics trí `Vec<OwnedDatum>` ag am an rith, gan aon chuardach ainm.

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

  // Ceadán amháin in aghaidh an chuairn; ar bua, úsáidtear an IR aitreodha go díreach.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ceanglaíonn an gníomhaíochtaí fíor ullmhú/rith le mallartais TiKV agus an chatalóg.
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

## Cumais

- Paraiméid agus filleadh: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scálacha, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Sreabhadh rialaithe: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinimiciúil `EXECUTE ... USING`.
- Eisceiptí: nuair a thagann leacht isteach i mbloc le `EXCEPTION`, luascannar puncta sábháilte neamhshuntasach; i ndiaidh glacadh, ní dhíorthaítear ach scríobhanna agus claonna imníochta nua a rinneadh sa bhloc sin, coimeádta athruga áitiúla, fanann an mhalartas inúsáidte (gan dul isteach i `25P02`), agus líontar `GET STACKED DIAGNOSTICS`.
- Rialú trasghearrtha: ní cheadaíonn ach `CALL procedure()` neamh-atamaíoch leibhéal uachtarach `COMMIT`/`ROLLBACK`; filltear `2D000` as trasghearrthaí gonta, feidhmeanna coitianta, tréigheoirí, agus bloic `EXCEPTION`. Déanaimh cúrsóir `FOR rec IN SELECT` a thrasnaíonn `COMMIT` nuair a thosaíonn an lúib.
- Anailís inléine `LANGUAGE sql`: seiceálann `InlineEligibility` inchealaíocht, luachú athráite, aontú `STRICT`, `SECURITY DEFINER`, `SET` leibhéal feidhme, agus ciorcail athghlaocha.

## Semantacs

- Ní mór luach tosaigh a bheith ag `DECLARE ... CONSTANT`; diúltaithear do shocruithe do thearnán amach ar amhradhadh; éiríonn `22004` nuair a scríobhtar `NULL` i bhéiritheach `NOT NULL`.
- Glacann `GET CURRENT DIAGNOSTICS` le `ROW_COUNT` amháin; glacann `GET STACKED DIAGNOSTICS` réimsí eisceaváin agus éiríonn `0Z002` nuair nach bhfuil láimhneach gníomhach ann.
- Géilleann `AND` / `OR` chun lógic thrí-uimheach SQL, mar sin ní luachóidh `false AND expr` an `expr`.
- Nuair a thagann blóc isteach, athshocraíonn sé na slotaí a d'ghlaoigh sé; tosúann blóc `DECLARE` laistigh de lúib le hathrghaí folama ar gach aghaidhe.
- Ní mór leibhéal `END` comhoiriúnú le leibhéal a bhloic nó a lúibe; ní mór do bhloic inaonaithe críochnú le cinnéim.
- Filleann feidhm `RETURNS SETOF record` le paraiméadair `OUT` rónnaí trí `RETURN NEXT;`; filleann feidhm scálaireach le paraiméadair `OUT` an t-úrlar amach nuair a shroicheann ríon an deireadh.

## Dearadh

Is airí `!Send` gan chostas atá `PlSqlHost`; caitheann glaoitheoirí é trí sheachadadh staiticiúil laistigh de núicell amháin. Ní thugann an t-eintirpreitáir ach téacs SQL agus paraiméadair don óst, agus glaocha feidhme agus tiontaithe cineálacha i ngarsonaí tríd an óst freisin, mar sin ní bhraitheann an tsraith seo ar ghatláigh nó ar I/O cineálacha.

Is pointe iontrála reoite atá `LoweredRoutine` tar éas an aschur compháirgthe a ísliú isteach i `anydb_sql_vm`: stóráiltear ainm an ghnáimh agus bloc iontrála na maioine fíochúla roinnte ann, agus ríonann `run` ar an núicell glaochóir le semántic shloinsúcháin PostgreSQL. Is féidir léiriú compháirgthe leanúnach a fhorbairt, ach ní bhraitheann glaoitheoirí ach ar an gcomhartha amháin seo.

Taispeántar doimhneacht shábháilphointe do `EXCEPTION` trí `PlSqlHost::savepoint_depth`; nuair a bhíonn an doimhneacht níos mó ná nialas, dhílaineoidh `TableStore` `kv_flush` otimistiúil chun seachaint na n-eochracha atá sábháilte cheana a bheith míchumais chun iad a bhaint go áitiúil.

Tá an taisce ghnáimh innéadaithe de réir OID nó heas téacs-foinse agus coinníonn liosta LRU trí liosta nascata ag ionramhála; tá comhairgí, ardaithe, agus ascheithe `O(1)` uile.
