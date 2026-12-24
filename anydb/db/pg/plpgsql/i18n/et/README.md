# anydb_plpgsql

PostgreSQL 19-i PL/pgSQL-i kompilaator, interpreteerija ja erandite alamtransaktsioonimootor.

See kompileerib `CREATE FUNCTION`-i, `CREATE PROCEDURE`-i ja anonüümseid `DO`-blokke indekseeritud vaheesituseks (IR), mis töötab neile kuuluval `hio`-reaktoril; muutujate kohad numereeritakse kompilatsiooni ajal ja käitamisel loetakse need otse indeksi järgi `Vec<OwnedDatum>` kaudu, ilma nimeotsinguta.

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

  // Iga tuuma kohta üks vahemälu; tabamuse korral kasutatakse juba kompileeritud IR-i otse.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Tegelik täideviija ühendab prepare/execute TiKV-i transaktsioonide ja kataloogiga.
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

- Parameetrid ja tagastusväärtused: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarid, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollvoostruktuurid: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dünaamiline `EXECUTE ... USING`.
- Erandite käitlemine: `EXCEPTION`-iga blokki sisenedes lükatakse salvestuspunkt; püüdmise järel tagastatakse ainult selle bloki sees tehtud kirjutamistoimingud ja uued pessimistlikud lukud, kohalikud muutujad säilivad ning transaktsioon jääb kasutatavaks (ei sisene olekusse `25P02`), lisaks täidetakse `GET STACKED DIAGNOSTICS`.
- Transaktsioonide juhtimine: ainult ülemise taseme mitteatomiline `CALL procedure()` lubab `COMMIT`/`ROLLBACK`; eksplitsiitsed transaktsioonid, tavalised funktsioonid, käivitajad ja `EXCEPTION`-plokid tagastavad kõik `2D000`. Üle `COMMIT`-i ulatuv `FOR rec IN SELECT` kursor materjaliseeritakse tsükli alguses.
- `LANGUAGE sql` sisseehitatud analüüs: `InlineEligibility` kontrollib volatiilsust, korduvat arvutamist, `STRICT` vastavust, `SECURITY DEFINER`-it, funktsioonitaseme `SET`-i ning rekursiivsete kõnede tsükleid.

## Semantika

- `DECLARE ... CONSTANT` peab omama algväärtust; konstantidele väärtuse määramine lükatakse kompilatsiooni ajal tagasi; `NULL` kirjutamine `NOT NULL` muutujasse vallandab `22004`.
- `GET CURRENT DIAGNOSTICS` aktsepteerib ainult `ROW_COUNT`-i; `GET STACKED DIAGNOSTICS` aktsepteerib erandivälju ning kui aktiivset töötlejat pole, heitab `0Z002`.
- `AND` / `OR` järgivad SQL-i kolmeväärtuslikku loogikat ja lühendavad arvutust, mistõttu `false AND expr` ei arvuta `expr`-i.
- Blokki sisenedes lähtestatakse selle deklareeritud muutujate kohad; tsükli sees oleva `DECLARE` bloki muutujad on iga iteratsiooni alguses tühjad.
- `END` märgis peab vastama selle bloki või tsükli märgisele; pesastatud plokid peavad lõppema semikooloniga.
- `OUT` parameetritega `RETURNS SETOF record` funktsioon tagastab read `RETURN NEXT;` kaudu; `OUT` parameetritega skalarfunktsioon tagastab väljundrea, kui täideviimine jõuab lõppu.

## Disain

`PlSqlHost` on nullkulu `!Send` trait; kõneleja edastab selle ühe tuuma piires staatilise dispetšimise kaudu. Interpreteerija edastab hostile ainult SQL teksti ja parameetrid; väljendites esinevad funktsioonikõned ja tüübiümberehitused tehakse samuti hosti kaudu, mistõttu see kiht ei sõltu kataloogist ega tüüpide sisse- ja väljundist.

`LoweredRoutine` on külmutatud sisenemispunkt, mis saadakse kompilatsioonitulemuse redutseerimisel `anydb_sql_vm` tasemele: see salvestab protseduuri nime ja jagatud virtuaalmasina sisenemisploki ning `run` täidab selle kõneleval tuumal PostgreSQL väljendite semantika kohaselt. Kompilatsiooniesitus võib edasi areneda, samal ajal kui kõneleja tugineb ainult sellele ühele signatuurile.

`EXCEPTION` salvestuspunktide sügavust avaldab `PlSqlHost::savepoint_depth`; kui sügavus on suurem kui null, lükkab `TableStore` optimistliku `kv_flush` edasi, et vältida olukorda, kus juba püsivalt salvestatud võti ei saaks kohalikult loputada.

Funktsioonide vahemälu on indekseeritud OID või lähteteksti hashi järgi ning LRU loendit hoitakse invasiivse siduseloendiga; otsimine, tõstmine ja kõrvaldamine toimuvad kõik ajaga `O(1)`.
