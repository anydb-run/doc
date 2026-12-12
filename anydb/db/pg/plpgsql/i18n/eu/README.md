# anydb_plpgsql

PostgreSQL 19ren PL/pgSQL konpilatzailea, interpretatzailea eta salbuespenen azpitransakzio-motorra.

`CREATE FUNCTION`, `CREATE PROCEDURE` eta izenik gabeko `DO` blokeak indizekatutako IR bihurtzen ditu, eta dagokion `hio` erreaktorean exekutatzen ditu; aldagai-atzalak konpilazioan zenbatzen dira, eta exekuzioan zuzenean irakurtzen dira `Vec<OwnedDatum>`-ren azpiindizeen bidez, izenik bilatu gabe.

## Erabilera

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

  // Nukleo bakoitzeko cache bat; jaurtiketa egonean, dagoeneko konpilatutako IRa zuzenean berrerabiltzen da.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Benetako exekutzaileak prepare/execute TiKVko transakzioetara eta direktoriora bideratzen ditu.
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

## Gaitasunak

- Parametroak eta itzulpenak: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, eskalarra, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Fluxu-kontrola: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, eta `EXECUTE ... USING` dinamikoa.
- Salbuespenak: `EXCEPTION` duen bloke batera sartzean, gordeleku inplizitu bat pilatzen da; harrapatu ondoren, bloke horren idazketak eta blokeo pentsakor berriak soilik atzera egiten dira; aldagai lokalak mantentzen dira, eta transakzioa berrabiarazteko prest geratzen da (`25P02`-ra sartu gabe), eta `GET STACKED DIAGNOSTICS` betetzen da.
- Transakzio-kontrola: goi-mailako `CALL procedure()` atomiko ezek soilik onartzen dute `COMMIT`/`ROLLBACK`; transakzio agerikoetan, funtzio arruntean, triggerritan eta `EXCEPTION` blokeetan `2D000` itzultzen da. `COMMIT`-en artean zehar doan `FOR rec IN SELECT` kurtsoreak, zikloa hastean, dagoeneko materializatuta daude.
- `LANGUAGE sql`-ren lerroarteko analisia: `InlineEligibility`-k egiaztatzen ditu aldakortasuna, berriz ebaluazioa, `STRICT`-ren lerrokatzea, `SECURITY DEFINER`, funtzio-mailako `SET` eta errekurtsio-deien zirkuluak.

## Semantika

- `DECLARE ... CONSTANT`-ek hasierako balioa izan behar du; konstanteei balioa esleitzea konpilazioan ukatzen da; `NOT NULL` aldagai bati `NULL` idaztean `22004` erroreak ematen du.
- `GET CURRENT DIAGNOSTICS`-ek `ROW_COUNT` soilik onartzen du; `GET STACKED DIAGNOSTICS`-ek salbuespen-eremuak onartzen ditu, eta aktibatutako tratatzailerik ez dagoenean `0Z002` ematen du.
- `AND` / `OR` SQLko hiru balioen logikaren arabera laburtzen dira; beraz, `false AND expr`-k ez du `expr` ebaluatzen.
- Bloke batera sartzean, bloke horretan deklaraturiko atzak berrezarri egiten dira; ziklo barruko `DECLARE` blokeek, berriz, aldagai huts batetik hasten dute iterazio bakoitza.
- `END` etiketa blokearen edo zikloaren etiketarekin bat etorri behar da; bloke nestatuak puntu eta komarekin amaitu behar dira.
- `OUT` parametroak dituen `RETURNS SETOF record` funtzioek `RETURN NEXT;` erabiltzen dute erregistroak itzultzeko; `OUT` parametroak dituzten funtzio eskalarrek, exekuzioa amaitzean, irteera-erregistroa itzultzen dute.

## Diseinua

`PlSqlHost` zero-kostuko `!Send` trait bat da; deitzaileak nukleo bakarrean estatiko bidez pasatzen du. Interpretatzaileak SQL testua eta parametroak soilik ematen dizkio ostalariari; adierazpenetako funtzio-deiak eta mota-eraldaketak ere ostalariaren bidez egiten dira, eta, beraz, hemen ez da direktorioaren edo moten I/Oren mende egoten.

`LoweredRoutine` konpilazio-produktuaren `anydb_sql_vm`-ra baxatutako sarrera izoztua da: prozeduraren izena eta VM partekatutako sarrera-blokea gordetzen ditu, eta `run`-ek PostgreSQLko adierazpenen semantika erabiliz deitzailearen nukloan exekutatzen du. Konpilazio-adierazpenak etorkizunean garatu daiteke; deitzaileak sinadura honen mende baino ez dago.

`EXCEPTION`-en gordeleku-sakonera `PlSqlHost::savepoint_depth` bidez agerian jartzen da; `TableStore`-k, sakonera zero baino handiagoa denean, `kv_flush` optimistaren exekuzioa atzeratzen du, diskoan idatzitako giltzak bertatik ezabatu ezin izatearen aurrean.

Funtzio-cachea OIDaren edo iturburu-testuaren hasharen arabera indizatzen da, eta zerrenda lotu intrusibo baten bidez LRU mantentzen da; bilaketa, igoera eta kanporatzea `O(1)` dira.
