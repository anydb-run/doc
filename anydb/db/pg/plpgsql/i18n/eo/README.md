# anydb_plpgsql

La PL/pgSQL-kompililo, interpretanto kaj subtranzacia ekscepta motoro de PostgreSQL 19.

Ĝi kompilas `CREATE FUNCTION`, `CREATE PROCEDURE` kaj anonimajn `DO`-blokojn al indeksita IR, plenumata sur la apartena `hio`-reaktoro; variabloj estas numeritaj dum kompilado kaj dum funkciado rekte legeblaj per subskriboj de `Vec<OwnedDatum>`, sen nomserĉo.

## Uzo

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

  // Unu bufero por ĉiu kerno; post trafado, reu la jam kompilitan IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// La reala plenumilo ligas prepare/execute al la tranzacioj kaj katalogo de TiKV.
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

## Kapabloj

- Parametroj kaj revenvaloroj: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalaraj, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flukontrolo: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamika `EXECUTE ... USING`.
- Eksceptoj: enirante blokon kun `EXCEPTION`, oni metas implicitan konservpunkton; post kaptado, nur la skriboj kaj novaj pesimismaj ŝlosiloj de tiu bloko estas reruligitaj; la lokaj variabloj restas, la tranzacio povas plu funkcii (sen eniri `25P02`), kaj `GET STACKED DIAGNOSTICS` estas plenigita.
- Tranzacia regado: nur la plej supra neatoma `CALL procedure()` permesas `COMMIT`/`ROLLBACK`; en ekspl
- `LANGUAGE sql` enskriva analizo: `InlineEligibility` kontrolas ŝanĝeblecon, ripetitan taksadon, kongruecon kun `STRICT`, `SECURITY DEFINER`, `SET` je funkcia nivelo kaj rekursiajn vokociklojn.

## Semantiko

- `DECLARE ... CONSTANT` devas havi komenzan valoron; asigno al konstanto estas rifuzata en kompilfazo; skribo de `NULL` al variablo kun `NOT NULL` raportas `22004`.
- `GET CURRENT DIAGNOSTICS` akceptas nur `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akceptas erarkampojn kaj, kiam ne ekzistas aktiva pritraktanto, raportas `0Z002`.
- `AND` / `OR` mallongcirkvite laŭ la tri-valora logiko de SQL, do `false AND expr` ne taksas `expr`.
- Enirante blokon oni restarigas la fendojn deklaratitajn en tiu bloko; bloko `DECLARE` ene de ciklo ĉiiteracie komencas kun malplenaj variabloj.
- La etikedo `END` devas kongrui kun la etikedo de la bloko aŭ ciklo; nestitaj blokoj devas finiĝi per punktokomato.
- Funkcio kun `OUT`-parametroj kaj `RETURNS SETOF record` redonas vicojn per `RETURN NEXT;`; skala funkcio kun `OUT`-parametroj, kiam ekzekuto atingas la finon, redonas la elirajn vicojn.

## Dezajno

`PlSqlHost` estas senkosta `!Send`-trajto, kiun la vokanto transdonas per statika distribuado ene de unu kerno. La interpretanto aldonas al la gastiganto nur la SQL-tekston kaj la parametrojn; ankaŭ funkcivokoj kaj tipŝanĝoj en esprimoj trapasas la gastiganton, do ĉi-tie ne ekzistas dependeco de katalogo aŭ tipa I/O.

`LoweredRoutine` estas frostigita enirpunkto, per kiu la kompilaĵo reduktiĝas al `anydb_sql_vm`: ĝi konservas la rutinan nomon kaj la eniran blokon de la komuna virtuala maŝino; `run` plenumas ĝin sur la vok-kerno laŭ la esprimsinteno de PostgreSQL. La kompila reprezento povas plu evolui; la vokanto dependas nur de ĉi tiu subskribo.

La profundo de konservopunktoj de `EXCEPTION` estas elmontrata per `PlSqlHost::savepoint_depth`; `TableStore`, kiam la profundo estas pli granda ol nulo, prokrantas la optimisman `kv_flush`, por eviti ke jam surdiskigitaj ŝlosiloj ne povu esti loke forigitaj.

La funkcipugno estas indeksita laŭ OID aŭ laŭ la haso de la fontoteksto; ĝi uzas invadan ĉenliston por administri LRU; serĉo, antaŭenigo kaj forpelo ĉiuj estas `O(1)`.
