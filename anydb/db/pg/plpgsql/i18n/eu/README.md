# anydb_plpgsql

PostgreSQL 19ren PL/pgSQL konpilatzailea, interpretatzailea eta salbuespenen azpitransakzio-motorra.

`CREATE FUNCTION`, `CREATE PROCEDURE` eta izenik gabeko `DO` blokeak adierazpen bitarteko indizkatu batera (IR) konpilatzen ditu; IR hori dagokion `hio` erreaktorean exekutatzen da. Aldagaien atalak konpilazioan zenbatzen dira, eta exekuzioan zehar `Vec<OwnedDatum>` bidez zuzenean irakurtzen dira indizearen arabera, izenen bilaketarik egin gabe.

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

  // Cache bat nukleo bakoitzeko; ukituaren kasuan, dagoeneko konpilatutako IRa zuzenean berrerabiltzen da.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Exekutzaile errealak prepare/execute operazioak TiKVren transakzio eta katalogoarekin lotzen ditu.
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

## Ezaugarriak

- Parametroak eta balio itzulitukoak: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, eskalarra, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT` eta `RETURN QUERY`.
- Fluxu-kontrola: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamikoa.
- Salbuespenen kudeaketa: `EXCEPTION` duen bloke batera sartzean, gordeleku inplizitu bat bidaltzen da; salbuespena harrapatu ondoren, bloke horren barruan egindako idazketa-eragiketak eta blokeo pentsakor berriak soilik desegiten dira; aldagai lokalak gordetzen dira, transakzioa erabilgarri geratzen da (ez da `25P02` egoerara igarotzen), eta `GET STACKED DIAGNOSTICS` betetzen da.
- Transakzioen kontrola: goi-mailako `CALL procedure()` ez-atomikoek soilik onartzen dituzte `COMMIT`/`ROLLBACK`; transakzio agerikoek, funtzio arruntek, pizgarriek eta `EXCEPTION` blokeek `2D000` itzultzen dute. `COMMIT` baten zehar erabiltzen den `FOR rec IN SELECT` kurtsorea zikloaren hasieran materializatzen da.
- `LANGUAGE sql` barruko analisia: `InlineEligibility` egiaztatzen du aldakortasuna, berriz ebaluatzeko aukera, `STRICT` lerrokatzea, `SECURITY DEFINER`, funtzio-mailako `SET` eta errekurtsio-deien zikloak.

## Semantika

- `DECLARE ... CONSTANT` deklaratuek hasierako balioa izan behar dute; konstanteei balioa esleitzea konpilazioan baztertzen da; `NOT NULL` aldagai bati `NULL` idazteak `22004` aktibatzen du.
- `GET CURRENT DIAGNOSTICS`-ek `ROW_COUNT` soilik onartzen du; `GET STACKED DIAGNOSTICS`-ek salbuespen-eremuak onartzen ditu, eta prozesatzaile aktiborik ez dagoenean `0Z002` jaurtitzen du.
- `AND`/`OR` operadoreek SQLko hiru balioen logikari jarraitzen diote laburketa-ebaluazioan; beraz, `false AND expr` kasuan, `expr` ez da ebaluatzen.
- Bloke batera sartzean, bertan deklaratutako aldagai-atalak berrezarri egiten dira; ziklo baten barruko `DECLARE` blokeetan, aldagaiak hutsik daude iterazio bakoitzaren hasieran.
- `END` etiketak blokearen edo zikloaren etiketarekin bat etorri behar du; bloke nestatuek puntu eta komarekin amaitu behar dute.
- `OUT` parametroak dituen `RETURNS SETOF record` funtzioek `RETURN NEXT;` bidez itzultzen dituzte lerroak; `OUT` parametroak dituzten funtzio eskalarrek, exekuzioa amaitzean, irteera-lerroa itzultzen dute.

## Diseinua

`PlSqlHost` zero-kostuko `!Send` trait bat da; deitzaileak nukleo bakar baten barruan deialdi estatikoaren bidez transmititzen du. Interpretatzaileak SQL testua eta parametroak soilik ematen dizkio ostalariari; adierazpenetako funtzio-deialdiak eta mota-eraldaketak ere ostalariaren bidez egiten dira; horrenbestez, geruza horrek ez du katalogoaren edo moten I/Oaren mende.

`LoweredRoutine` konpilazioaren emaitza `anydb_sql_vm`-era murriztu ondoren sortutako sarrera-puntu izoztu bat da: prozeduraren izena eta birtualeko partekatutako VMaren sarrera-blokea gordetzen ditu, eta `run` funtzioak PostgreSQLko adierazpenen semantika erabiliz exekutatzen du deialdiaren nukloan. Konpilazio-adierazpenak garatzen jarrai dezake, eta deitzaileak sinadura bakarraren mende egoten da.

`EXCEPTION` blokearen gordeleku-sakonera `PlSqlHost::savepoint_depth` bidez eskuragarri jartzen da; sakonera zero baino handiagoa denean, `TableStore`-ek `kv_flush` optimistaren exekuzioa atzeratzen du, dagoeneko diskoan gordetako giltzak tokian bertan kentzea eragotz ez dezan.

Funtzio-cachea OIDaren edo iturburu-testuaren hasharen arabera indizatzen da, eta LRU zerrenda zerrenda intrusibo baten bidez mantentzen da; bilaketa, igoera eta kanporatzea `O(1)` dira.
