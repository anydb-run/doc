# anydb_plpgsql

La PL/pgSQL-kompililo, interpretanto kaj subtranzacia ekscepta motoro de PostgreSQL 19.

Ĝi kompilas `CREATE FUNCTION`, `CREATE PROCEDURE` kaj anonimajn `DO`-blokojn al indeksita meza reprezento (IR), kiu rulas sur la apartenanta `hio`-reagilo; la variablaj fendoj estas numeritaj dum kompilado kaj dum funkciado ili estas rekte legeblaj laŭ indekso per `Vec<OwnedDatum>`, sen nomserĉo.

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

  // Unu bufero por ĉiu kerno; ĉe trafo oni reuzas la jam kompilitan IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// La reala ekzekutanto ligas prepare/execute al la TiKV-tranzacioj kaj katalogo.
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

## Funkciaj ecoj

- Parametroj kaj revenvaloroj: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalaroj, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Flukontrolo: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamika `EXECUTE ... USING`.
- Eksceptoprovizado: Enirante blokon kun `EXCEPTION`, oni puŝas implicitan konservpunkton; post kaptado, nur la skribaj operacioj kaj novaj pesimismaj ŝlosiloj plenumitaj en tiu bloko estas revokataj, la lokaj variabloj restas konservitaj, la tranzacio restas uzebla (ne eniras la staton `25P02`), kaj `GET STACKED DIAGNOSTICS` estas plenigita.
- Tranzacia regado: Nur la plej supra neatoma `CALL procedure()` permesas `COMMIT`/`ROLLBACK`; eksplicitaj tranzacioj, ordinaraj funkcioj, stimuloj kaj `EXCEPTION`-blokoj ĉiuj revenigas `2D000`. Kurziloj de tipo `FOR rec IN SELECT` trans `COMMIT` estas konkretigitaj ĉe la komenco de la ciklo.
- Enlinia analizo de `LANGUAGE sql`: `InlineEligibility` kontrolas ŝanĝemon, ripetatan taksadon, kongruecon kun `STRICT`, `SECURITY DEFINER`, agordojn sur funkcio-nivelo kaj rekursiajn vokociklojn.

## Semantiko

- `DECLARE ... CONSTANT` devas havi komencaŭton; asignado al konstanto estas rifuzata dum kompilado; skribado de `NULL` al variablo kun `NOT NULL` estigas `22004`.
- `GET CURRENT DIAGNOSTICS` akceptas nur `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akceptas eksceptajn kampojn, kaj ĉe manko de aktiva prilaboranto ĝi estigas `0Z002`.
- `AND` / `OR` sekvas la trivaloran SQL-logikon por mallonga taksado, do `false AND expr` ne taksas `expr`.
- Enirante blokon, oni resetas la deklaritan variablajn fendojn; `DECLARE`-blokoj ene de ciklo havas malplenajn variablojn ĉe la komenco de ĉiu iteracio.
- La etikedo de `END` devas kongrui kun la etikedo de la bloko aŭ ciklo, en kiu ĝi troviĝas; nestitaj blokoj devas finiĝi per punktokomo.
- Funkcio kun `OUT`-parametroj kaj `RETURNS SETOF record` revenigas vicojn per `RETURN NEXT;`; skalaro kun `OUT`-parametroj revenigas la eliran vicon kiam la ekzekuto atingas la finon.

## Dezajno

`PlSqlHost` estas senkosta `!Send`-trajto; la vokanto transdonas ĝin per statika distribuado ene de unu kerno. La interpretanto transdonas al la gastiganto nur la SQL-tekston kaj parametrojn; funkcivokoj kaj tipaj konvertoj en esprimoj ankaŭ estas plenumataj per la gastiganto, do tiu tavolo ne dependas de katalogo aŭ tipo-I/O.

`LoweredRoutine` estas frostigita enirpunkto post kiam la kompilaĵo estas reduktita al `anydb_sql_vm`: ĝi konservas la nomon de la proceduro kaj la enirblokon de la komuna virtuala maŝino; `run` plenumas ĝin sur la vokanta kerno laŭ la semantiko de PostgreSQL-esprimoj. La kompila reprezento povas plu evolui, dum la vokanto dependas nur de ĉi tiu unuopa subskribo.

La profundo de la konservpunktoj de `EXCEPTION` estas elmontrata per `PlSqlHost::savepoint_depth`; kiam la profundo estas pli granda ol nulo, `TableStore` prokrastas la optimisman `kv_flush`, por eviti ke jam persistitaj ŝlosiloj ne plu povu esti lokaĵe forigitaj.

La funkcikaŝejo estas indeksita laŭ OID aŭ laŭ la heso de la fontoteksto, kaj ĝi tenas LRU-liston per invada ĉenligita listo; serĉo, levo kaj forpelo ĉiuj estas `O(1)`.
