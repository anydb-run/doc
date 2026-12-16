# anydb_plpgsql

PostgreSQL 19:n PL/pgSQL-kääntäjä, tulkki ja poikkeusten alitransaktiomoottori.

Kääntää `CREATE FUNCTION`-, `CREATE PROCEDURE`- ja nimettömät `DO`-lohkot indexoiduksi IR:ksi, joka suorittuu omistavan `hio`-reaktorin päällä; muuttujapaikat numeroidaan käännösaikana ja luetaan ajonaikana suoraan indeksoilla `Vec<OwnedDatum>`-rakenteen kautta ilman nimen etsintää.

## Käyttö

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

  // Yksi välimuisti ydintä kohti; osumassa käänetty IR toistetaan suoraan.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Todellinen suorittaja yhdistää prepare/execute-operaatiot TiKV-transaktioihin ja hakemistoon.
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

## Ominaisuudet

- Parametrit ja paluuarvot: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaalarit, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Ohjauksen hallinta: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynaaminen `EXECUTE ... USING`.
- Poikkeukset: lohkon, jossa on `EXCEPTION`-lauseke, sijoittaminen työntää implisiittisen tallennuspisteen; ottomisen jälkeen vain kyseisessä lohkossa tehdyt kirjoitukset ja uudet pesimistiset lukot kumotaan, paikalliset muuttujat säilytetään, transaktio pysyy käytettävissä (ilman siirtymistä virhetilaan `25P02`), ja `GET STACKED DIAGNOSTICS` täytetään.
- Transaktiokontrolli: vain ylimpitasoisen ei-atomisen `CALL procedure()` kutsun yhteydessä sallitaan `COMMIT`/`ROLLBACK`; eksplisiittiset transaktiot, tavalliset funktiot, triggerit ja `EXCEPTION`-lohkot palauttavat koodin `2D000`. `FOR rec IN SELECT`-kursori, joka ulottuu yli `COMMIT`-komennon, materialisoituu silmukan alkaessa.
- `LANGUAGE sql` -inline-analyysi: `InlineEligibility` tarkistaa volatiliteetin, toistuvan evaluoinnin, `STRICT`-sopivuuden, `SECURITY DEFINER`-määrityksen, funktiotason `SET`-asetukset ja rekursiiviset kutsusykli.

## Semantiikka

- `DECLARE ... CONSTANT` on annettava alkuarvo; vakioon muuttaminen hylätään käännösaikana; `NULL`in kirjoittaminen `NOT NULL`-muuttujaan aiheuttaa virheen `22004`.
- `GET CURRENT DIAGNOSTICS` hyväksyy vain kentän `ROW_COUNT`; `GET STACKED DIAGNOSTICS` hyväksyy poikkeuskentät ja aiheuttaa virheen `0Z002`, kun aktiivista käsittelijää ei ole.
- `AND` / `OR` -operaattorit toteuttavat lyhenteen SQL:n kolmiarvoisen logiikan mukaisesti, joten `false AND expr` ei evaluoi lauseketta `expr`.
- Lohkoon siirtyessä nollataan sen julistamat slotit; silmukan sisäinen `DECLARE`-lohko alkaa tyhjin muuttujin jokaisella kierroksella.
- `END`-nimi on vastattava sen lohkon tai silmukan nimeä; sisennetyt lohkot on lopetettava puolipisteellä.
- `RETURNS SETOF record`-funktio, jossa on `OUT`-parametreja, palauttaa rivit komennon `RETURN NEXT;` kautta; skalaarifunktio, jossa on `OUT`-parametreja, palauttaa tulorivin, kun suoritus saavuttaa lopun.

## Suunnittelu

`PlSqlHost` on nollakuluinen `!Send`-traiti; kutsujat välittävät sen staattisella dispatchilla yhden ydin sisällä. Tulkki siirtää vain SQL-tekstin ja parametrit isännälle, ja funktiokutsut sekä tyyppimuunnokset lausekkeissa käyvät myös isännän kautta, joten tämä kerros ei riipu katalogeista eikä tyyppien I/O:sta.

`LoweredRoutine` on jäädytetty sisäänpääsykohta sen jälkeen, kun käännetyt tulokset on laskettu alas `anydb_sql_vm`:n muotoon: se tallentaa rutsiinin nimen ja jakan virtuaalikoneen alokuslohkon, ja `run` suorittaa kutsuva ydin PostgreSQL-lausekkeiden semantiikalla. Käännösten edustukset voivat edelleen kehittyä, kun taas kutsujat riippuvat vain tästä yhdestä signatuurista.

`EXCEPTION`-lohkon savepoint-syvyys paljastetaan metodilla `PlSqlHost::savepoint_depth`; kun syvyys on suurempi kuin nolla, `TableStore` viivästyttää optimistista `kv_flush`-operaatiota, jotta jo persistoituja avaimia ei tehdä mahdottomiksi popata paikallisesti.

Funktiovalmiiksi-cacheindeksi perustuu OID-tunnisteeseen tai lähdetekstin hash-arvoon ja ylläpitää LRU-listaa invasiivisen linkitetyn listan avulla; hakut, nostot ja poistot ovat kaikki `O(1)`.
