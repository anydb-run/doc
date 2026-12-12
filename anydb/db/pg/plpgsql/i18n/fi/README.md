# anydb_plpgsql

PostgreSQL 19:n PL/pgSQL-kääntäjä, -tulkki ja poikkeusten alitapahtumamoottori.

Se kääntää `CREATE FUNCTION`-, `CREATE PROCEDURE`-lauseet sekä nimettömät `DO`-lohkot indeksoiduksi IR:ksi, joka suoritetaan niihin kuuluvaan `hio`-reaktoriin; muuttujapaikat numeroidaan käännösaikana, ja ajoaikana niitä luetaan suoraan `Vec<OwnedDatum>`-indeksillä ilman nimihakua.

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

  // Yksi välimuisti ydintä kohti; osuman jälkeen jo käännettyä IR:ää käytetään suoraan uudelleen.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Todellinen suoritin yhdistää prepare/execute-toiminnot TiKV:n transaktioihin ja hakemistoon.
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

- Parametrit ja palautusarvot: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaalari, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Ohjausvirta: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` sekä dynaaminen `EXECUTE ... USING`.
- Poikkeukset: `EXCEPTION`-lohkoon mentäessä pinnaan lisätään implisiittinen tallennuspiste; poikkeuksen käsittelyn jälkeen vain kyseisen lohkon kirjoitukset ja uudet pessimistiset lukot peruutetaan, paikalliset muuttujat säilyvät ja transaktio on jälleen käytettävissä (ei siirry `25P02`-tilaan), ja `GET STACKED DIAGNOSTICS` täytetään.
- Transaktiohallinta: vain ylimmän tason ei-atomisessa `CALL procedure()`-kutsussa sallitaan `COMMIT`/`ROLLBACK`; eksplisiittisissä transaktioissa, tavallisissa funktioissa, triggereissä ja `EXCEPTION`-lohkoissa palautetaan `2D000`. `COMMIT`-kutsun ylittävässä `FOR rec IN SELECT`-kursorissa rivityyppi materialisoidaan jo silmukkaan mentäessä.
- `LANGUAGE sql`-sisälinja-analyysi: `InlineEligibility` tarkistaa muuttuvuuden, toistuvan arvioinnin, `STRICT`-yhteensovituksen, `SECURITY DEFINER`-asetuksen, funktion tasoiset `SET`-määritykset sekä rekursiivisten kutsujen kierret.

## Semantiikka

- `DECLARE ... CONSTANT`-määrittelyssä on oltava alkuarvo; arvon antaminen vakiolle kielletään käännösaikana; `NULL`-arvon kirjoittaminen `NOT NULL`-muuttujaan aiheuttaa virheen `22004`.
- `GET CURRENT DIAGNOSTICS` hyväksyy vain `ROW_COUNT`-arvon; `GET STACKED DIAGNOSTICS` hyväksyy poikkeustiedot, mutta palauttaa virheen `0Z002`, jos aktiivista käsittelijää ei ole.
- `AND` / `OR` oikosulkevat SQL:n kolmen arvon logiikan mukaisesti, joten `false AND expr` ei arvioi `expr`-lauseketta.
- Lohkoon mentäessä sen määrittelemät paikat nollataan; silmukan sisällä oleva `DECLARE`-lohko alkaa jokaisella iteraatiolla tyhjistä muuttujista.
- `END`-tunnoksen on vastattava lohkon tai silmukan tunnusta, ja sisäkkäiset lohkot on päätettävä puolipisteellä.
- `OUT`-parametreja sisältävä `RETURNS SETOF record`-funktio palauttaa rivin `RETURN NEXT;`-lauseella; `OUT`-parametreja sisältävä skaarifunktio palauttaa tulostusrivin, kun suoritus etenee loppuun.

## Suunnittelu

`PlSqlHost` on nollakustannuksellinen `!Send`-trait, jonka kutsuja välittää yhden ytimen sisällä staattisella hajautuksella. Tulkki luovuttaa isännälle vain SQL-tekstin ja parametrit; myös ilmaisujen funktion kutsut ja tyyppimuunnokset ohjataan isännälle, joten tässä ei ole riippuvuutta hakemistoon tai tyyppien I/O:hon.

`LoweredRoutine` on käännöstuotteen `anydb_sql_vm`-tasolle alennettu jäätynyt sisäänkäyntipiste: se tallentaa routine-nimen ja jaetun virtuaalikoneen sisäänkäyntilohkon, ja `run` suorittaa sen kutsuytimellä PostgreSQL-ilmaisujen semantiikalla. Käännösesitys voi kehittyä jatkossakin, ja kutsuja luottaa ainoastaan tähän rajapintaan.

`EXCEPTION`-tallennuspisteiden syvyys paljastetaan `PlSqlHost::savepoint_depth`-ominaisuudella; kun syvyys on suurempi kuin nolla, `TableStore` lykkää optimistista `kv_flush`-toimintaa, jotta jo levylle kirjoitettuja avaimia ei tarvitse poistaa paikallisesti.

Funktioiden välimuisti on indeksoitu OID:n tai lähdekoodin hajautusarvon mukaan; LRU-hallinnassa käytetään invasiivista linkkilistaa, ja haku, nostaminen sekä poisto ovat kaikki `O(1)`-operaatioita.
