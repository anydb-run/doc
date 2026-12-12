# anydb_plpgsql

PostgreSQL 19-i PL/pgSQL-i kompilaator, interpreteerija ja erandite alamtehingu mootor.

See kompileerib `CREATE FUNCTION`-i, `CREATE PROCEDURE`-i ja anonüümse `DO`-bloki indekseeritud IR-iks ning täidab seda vastava `hio` reaktori peal; muutujate pesad numbristatakse kompilatsiooni ajal ja käitusajal loetakse neid otse `Vec<OwnedDatum>` indeksiga, ilma nimeotsinguta.

## Kasutamine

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

  // Iga tuuma kohta üks vahemälu; tabamuse korral kasutatakse kohe uuesti juba kompileeritud IR-i.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Tegelane täideviija ühendab prepare/execute TiKV tehingute ja kataloogiga.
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

## Võimalused

- Parameetrid ja tagastused: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarid, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Juhtimisvool: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dünaamiline `EXECUTE ... USING`.
- Erandid: `EXCEPTION`-iga blokki sisenedes pannakse virnasse vaikimisi salvestuspunkt; pärast püüdmist tagastatakse ainult selle bloki kirjutised ja uued pessimistlikud lukud, lokaalsed muutujad säilivad ning tehing on jätkatav (ei jõuta seisundisse `25P02`), lisaks täidetakse `GET STACKED DIAGNOSTICS`.
- Tehingukontroll: ainult ülemisel tasemel mitte-atomarne `CALL procedure()` lubab `COMMIT`/`ROLLBACK`-i; eksplitsiitsetes tehingutes, tavalistes funktsioonides, käivitajates ja `EXCEPTION`-blokkides tagastatakse `2D000`. Üle `COMMIT`-i ulatuv `FOR rec IN SELECT` kursor on tsükli sissepääsul juba materialiseeritud.
- `LANGUAGE sql` sisselülitatud analüüs: `InlineEligibility` kontrollib muutuvust, korduvat arvutamist, `STRICT`i vastavust, `SECURITY DEFINER`i, funktsioonitaseme `SET`i ja rekursiivsete kutsete ringe.

## Semantika

- `DECLARE ... CONSTANT` peab saama algväärtuse; konstantidele väärtuse määramine lükatakse kompilatsiooni ajal tagasi; `NULL`i kirjutamine `NOT NULL` muutujasse tekitab vea `22004`.
- `GET CURRENT DIAGNOSTICS` aktsepteerib ainult `ROW_COUNT`i; `GET STACKED DIAGNOSTICS` aktsepteerib erandivälju ning tekitab aktiivse käsitleja puudumisel vea `0Z002`.
- `AND` / `OR` kasutavad SQL kolmeväärtusliku loogika lühisemist, seega `false AND expr` ei arvuta `expr`i.
- Blokkki sisenedes lähtestatakse selles deklareeritud pesad; tsükli sees olev `DECLARE`-blokk algab igal iteratsioonil tühjade muutujatega.
- `END` silt peab vastama bloki või tsükli sildile; põimitud blokid peavad lõppema semikolooniga.
- `OUT` parameetritega `RETURNS SETOF record` funktsioon tagastab rea `RETURN NEXT;` abil; `OUT` parameetritega skalarfunktsioon tagastab lõpuni jõudmisel väljundrea.

## Disain

`PlSqlHost` on nullkulu `!Send`i trait, mille kutsuja edastab ühe tuuma piires staatilise jaotusega. Interpreteerija annab võõrustajale ainult SQL teksti ja parameetrid; väljendites esinevad funktsioonikutsed ja tüüpide teisendused läbivad samuti võõrustaja, mistõttu see ei sõltu kataloogist ega tüüpide I/O-st.

`LoweredRoutine` on kompilatsioonitulemuse külmutatud sisenemispunkt, mis on redutseeritud `anydb_sql_vm`i tasemele: see salvestab rutiini nime ja jagatud virtuaalmasina sisenemisploki ning `run` täidab seda PostgreSQLi väljendite semantikaga kutsuva tuuma peal. Kompilatsiooniesindus võib edasi areneda, kuid kutsuja tugineb ainult sellele ühele signatuurile.

`EXCEPTION`i salvestuspunkti sügavust avaldatakse `PlSqlHost::savepoint_depth` kaudu; `TableStore` lükkab sügavuse olles suurem kui null optimismilist `kv_flush`i edasi, et vältida olukorda, kus juba kettale kirjutatud võtit ei saa kohapealselt eemaldada.

Funktsioonide vahemälu on indekseeritud OID-i või lähteteksti häši järgi ning kasutab LRU hoidmiseks invasiivset seotud loendit; otsimine, tõstmine ja kõrvaldamine toimuvad kõik ajaga `O(1)`.
