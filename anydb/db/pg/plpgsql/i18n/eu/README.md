# anydb_plpgsql

PostgreSQL 19ko PL/pgSQL konpilatzailea, interpretatzailea eta salbuespen azpi-transakzio motorra.

`CREATE FUNCTION`, `CREATE PROCEDURE` eta `DO` izen gabeak IR indizeatua konpilatu egiten du, jabea den `hio` erraktorean exekutatzen dena; aldaue tokiek konpilazioan zenbakitzen dira eta runtime-ean `Vec<OwnedDatum>` bidez zuzenean indizez irakurtzen dira, izen-bilaketa gabe.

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

  // Cache bat nukleoko; erasoan, konpilatutako IR zuzenean bererabiltzen da.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Exekutatzeko benetakoa prepare/execute TiKV transakzioetan eta katalagan lotzen du.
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

## Ahalmenak

- Parametroak eta itzulpenak: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, eskalarak, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Fluxu-kontrola: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamikoa.
- Salbuespenak: `EXCEPTION` duen blokean sartzean, savepoint ezpikua bultzatzen da; ekarpenaren ondoren, blokean eginiko idazketak eta blokeo pesimisto berriak soilik itzultzen dira, aldaue lokalak gordetzen dira, transakzioa erabilgarria mantentzen du (`25P02` sartu gabe), eta `GET STACKED DIAGNOSTICS` betetzen da.
- Transakzioaren kontrola: soilik goi-mailako ez-atomiko `CALL procedure()`-k baimentzen ditu `COMMIT`/`ROLLBACK`; transakzio esplizituak, funtzio arraroak, trigger-ak eta `EXCEPTION` blokeek `2D000` itzultzen dute. `COMMIT` baten gain zehar doan `FOR rec IN SELECT` kursora biraren hasieran materializatzen da.
- `LANGUAGE sql` inline-azterketa: `InlineEligibility` bolatutasuna, balorazio errepikakorra, `STRICT` lerrokatzea, `SECURITY DEFINER`, funtzio-mailako `SET` eta deitu errekurtsibo zikloak egiaztatzen ditu.

## Semantika

- `DECLARE ... CONSTANT`-k balio hasiera bat eduki behar du; konstantei egindako esleipena konpilatu-denboran berdezitatu egiten da; `NOT NULL` aldagaian `NULL` idazteak `22004` izaten dio.
- `GET CURRENT DIAGNOSTICS`-k `ROW_COUNT` bakarrik onartzen du; `GET STACKED DIAGNOSTICS`-ek bateratze-eremuak onartzen ditu eta `0Z002` izaten du tratatzaile aktiborik ez dagoenean.
- `AND` / `OR` tarte-bidetzen dute SQL-ren balio-hiruko logikaren arabera, beraz `false AND expr` ez du `expr` baloratzen.
- Bloke bat sartzean deklaratutako hutsuneak berrezarritzen ditu; bira barneko `DECLARE` blokeak bira bakoitzean aldagaia hutsegileekin hasten du.
- `END` etiketak bere bloke edo biraren etiketarekin bat etorri behar du; bloke sartutuek puntu eta komarekin amaitu behar dute.
- `OUT` parametroak dituen `RETURNS SETOF record` funtzioak lerroak `RETURN NEXT;` bidez itzultzen ditu; `OUT` parametroak dituen funtzio eskalarra exekuzioak amaierara iritsi denean irteera-lerroa itzultzen du.

## Diseinua

`PlSqlHost` gehikuntza-kostu zeroko `!Send` ezaugarria da; deitzaileek nukleo bakarrean bidalketa estatiko bidez pasatzen dute. Interpretatzaileak SQL testua eta parametroak bakarrik ematen dizkio ostalariari, eta adierazpenetako funtzio deituak eta mota-bihurketak ere ostalariaren bidez pasatzen dira, beraz geruza honek ez du kataloguetan edo mota I/O-an oinarritzen.

`LoweredRoutine` konpilatu-irteera `anydb_sql_vm`-ra jaitsitakoan gero sortzen den sarrera-puntu izoztua da: rutinaren izena eta bitarteko virtual partekatuko sarrera-blokea gordetzen ditu, eta `run` deitzen duen nukloan exekutatzen da PostgreSQL adierazpen-semantikarekin. Konpilazio-azterpenak jarraitzeko garatzen daiteke, baina deitzaileek izen-sinada horretan bakarrik oinarritzen dira.

`EXCEPTION`-erako gordetze-puntura sakonerak `PlSqlHost::savepoint_depth` bidez eskuratzen da; sakonerak zero baino handiagoa denean, `TableStore`-k optimista `kv_flush` atzerarazten du, jaio dagoen gak lokal pop egin ezinezgabetzea saihesteko.

Funtzio-cachea OID edo iturri-testuaren hash bidez indexatzen da, eta LRU zerrenda bat mantentzen du zehaztu zerrenda batekin; bilaketak, bultzadak eta kanpora-ketuek guztiek `O(1)` dira.
