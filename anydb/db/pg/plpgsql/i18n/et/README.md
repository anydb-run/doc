# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kordija, tõlgkaja ja erandisteenuse alamtransaktsioonimootor.

See kordib `CREATE FUNCTION`, `CREATE PROCEDURE` ja anoniimse `DO` blokid indekseeritud IR-iks, mis töötab omaniku `hio` reaktoril; muuttuvate pesad nummerdetakse kordamise ajal ja loetakse ajajooksul otse indeksi kaudu läbi `Vec<OwnedDatum>` ilma nimeotsinguta.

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

  // Üks cache tupe kohta; tabamusel kordib kasutatav IR otse.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Reaalne teostaja ühendab prepare/execute TiKV transaktsioonidega ja kaataloguga.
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

- Parameetrid ja naasuväärtused: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalaarid, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollvoostruktuurid: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dünaamiline `EXECUTE ... USING`.
- Erandid: bloki sisestamisel, kus on `EXCEPTION`, lükatakse impliitsne salvepunkt sisse; pärast püükamist veeretatakse tagasi ainult selles blokis tehtud kirjutamised ja uued pessimistlikud lukud, kohalikud muutujad säilivad, transaktsioon jääb kasutatuks (ilma `25P02` olekusse minekut), ja `GET STACKED DIAGNOSTICS` täidetakse.
- Tehingute kontroll: ainult ülemisel tasemel asuv mitteatomaarne `CALL procedure()` lubab `COMMIT`/`ROLLBACK`i; eksplliitsed tehingud, tavalised funktsioonid, tõstujad ja `EXCEPTION` blokid tagastavad veakoodi `2D000`. `FOR rec IN SELECT` kursor, mis ulatub üle `COMMIT`i, materialiseerub, kui tsükkel algab.
- `LANGUAGE sql` inline analüüs: `InlineEligibility` kontrollib volatiilsust, korduvat hindamist, `STRICT` vastavust, `SECURITY DEFINER`i, funktsioonitasandi `SET`i ja rekussiivseid kõnetüübe.

## Semantika

- `DECLARE ... CONSTANT` nõuab algväärtust; määramine konstandile on keelatud koodikontrolli ajal; `NULL` kirjutamine `NOT NULL` muutujale tekitab veakoodi `22004`.
- `GET CURRENT DIAGNOSTICS` aktsepteerib ainult `ROW_COUNT`i; `GET STACKED DIAGNOSTICS` aktsepteerib erindivälju ja tekitab veakoodi `0Z002`, kui aktiivset käitajat ei ole.
- `AND` / `OR` lühideldab vastavalt SQL kolmväärtuslikule loogikale, nii et `false AND expr` ei hinda avaldist `expr`.
- Blokki sisenemisel nullitakse selle deklareeritud paigad; `DECLARE` blokk tsükli sees algab iga iteratsiooni korral tühjade muutujatega.
- `END` silt peab sobituma selle bloki või tsükli siliga; sisestatud blokid peavad lõppema punktkäriga.
- `RETURNS SETOF record` funktsioon parameetritega `OUT` tagastab ridade `RETURN NEXT;` kaudu; skalaarne funktsioon parameetritega `OUT` tagastab väljundrida, kui teostamine jõuab lõpuni.

## Disain

`PlSqlHost` on nullikuluga `!Send` omadus; helistajad edastavad selle staatilise dispetscheeri kaudu ühel tuumal. Tõlkija edastab hostile ainult SQL teksti ja parameetrid, funktsioonikõned ja tüübitoisendused avaldistes käivad samuti hosti kaudu, seetõttu see kiht ei sõltu kaatalogidest ega tüübi I/O-st.

`LoweredRoutine` on külmunud sisepunkt pärast kompileeritud väljundi langetamist `anydb_sql_vm`-i: see salvestab rutiini nime ja jagatud virtuaalmasina siseploki, ning `run` täidetakse helistava tuumal PostgreSQL avaldiste semantikaga. Kompileerimise esitus võib jätkata arengut, samal ajal kui helistajad sõltuvad ainult sellest ühest allkirjast.

Salvestuspunkti sügavus `EXCEPTION`-i puhul on kättesaadav kaudu `PlSqlHost::savepoint_depth`; kui sügavus on suurem kui null, lükkab `TableStore` optimistliku `kv_flush` edasi, et juba püsikotis olevad võtmed ei muutuks kohalikult popimiseks sobimatuteks.

Funktsioonide puhver on indexitud OID-i või lähtetexti ritsme järgi ja säilitab LRU loendu sissetungilise ahela kaudu; otsingud, edutõstmised ja väljaviskad on kõik `O(1)`.
