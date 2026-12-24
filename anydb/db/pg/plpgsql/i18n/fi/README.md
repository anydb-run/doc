# anydb_plpgsql

PostgreSQL 19:n PL/pgSQL-kääntäjä, -tulkki ja poikkeusosatransaktiomoottori.

Se kääntää `CREATE FUNCTION`-, `CREATE PROCEDURE`-lauseet sekä nimettömät `DO`-lohkot indeksoiduksi väliesitykseksi (IR), joka ajetaan sen omassa `hio`-reaktorissa; muuttujan paikat numeroidaan käännösaikana ja luetaan ajoaikana suoraan indeksin perusteella `Vec<OwnedDatum>`-rakenteesta ilman nimenhakua.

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

  // Jokaiselle ytimelle oma välimuisti; osuman sattuessa jo käännetty IR otetaan suoraan uudelleenkäyttöön.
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
- Ohjauksen hallinta: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynaaminen `EXECUTE ... USING`.
- Poikkeusten käsittely: `EXCEPTION`-lohkoon mentäessä lisätään implisiittinen tallennuspiste; poikkeuksen kaappauksen jälkeen vain kyseisen lohkon sisällä tehdyt kirjoitukset ja uudet pessimistiset lukitukset kääntyvät takaisin, paikalliset muuttujat säilyvät, transaktio pysyy käytettävissä (eikä siirry `25P02`-tilaan), ja `GET STACKED DIAGNOSTICS` täytetään.
- Transaktioiden hallinta: vain ylimmän tason ei-atomisessa `CALL procedure()` -kutsussa sallitaan `COMMIT`/`ROLLBACK`; eksplisiittiset transaktiot, tavalliset funktiot, triggert ja `EXCEPTION`-lohkot palauttavat kaikki `2D000`. `COMMIT`-kutsun ylittävä `FOR rec IN SELECT`-kursori materialisoidaan silmukan alussa.
- `LANGUAGE sql`-sijoitettujen funktioiden analyysi: `InlineEligibility` tarkistaa muuttuvuuden, toistuvan arvioinnin, `STRICT`-yhteensopivuuden, `SECURITY DEFINER`-asetuksen, funktion tasoiset `SET`-käskyt sekä rekursiivisten kutsujen kiertoja.

## Semantiikka

- `DECLARE ... CONSTANT` -määrittelylle on annettava alkuarvo; konstanttien muuttaminen hylätään käännösaikana; `NULL`-arvon kirjoittaminen `NOT NULL`-muuttujaan laukaisee `22004`.
- `GET CURRENT DIAGNOSTICS` hyväksyy vain `ROW_COUNT`-kentän; `GET STACKED DIAGNOSTICS` hyväksyy poikkeuskentät ja laukaisee `0Z002`, jos aktiivista käsittelijää ei ole.
- `AND` / `OR` noudattavat SQL:n kolmen arvon logiikkaa ja käyttävät oikosulkuarviointia, joten `false AND expr` ei arvioi `expr`:ää.
- Lohkoon mentäessä sen määrittelemät muuttujapaikat nollataan; silmukan sisällä olevissa `DECLARE`-lohkoissa muuttujat ovat tyhjiä jokaisen iteraation alussa.
- `END`-tunnisteen on vastattava sen lohkon tai silmukan tunnista; sisäkkäiset lohkot on päätettävä piste-erottimeen.
- `OUT`-parametreja sisältävä `RETURNS SETOF record`-funktio palauttaa rivin `RETURN NEXT;`-lauseella; `OUT`-parametreja sisältävä skalari palauttaa ulostulorivin, kun suoritus saavuttaa funktion lopun.

## Suunnittelu

`PlSqlHost` on nollakustannuksellinen `!Send`-trait; kutsuja välittää sen yhdellä ytimellä staattisen hajautuksen avulla. Tulkki välittää isännälle vain SQL-tekstin ja parametrit; myös lausekeissa olevat funktiokutsut ja tyyppimuunnokset toteutetaan isännän kautta, joten tämä kerros ei riipu hakemistosta tai tyyppien I/O:sta.

`LoweredRoutine` on käännöstuloksen `anydb_sql_vm`-tasolle madallettu, jäädytetty sisäänkäyntipiste: se tallentaa routine-nimen ja jaetun virtuaalikoneen sisäänkäyntilohkon, ja `run` suorittaa kutsuytimellä PostgreSQL-ilmausten semantiikalla. Käännösesitys voi kehittyä edelleen, kun taas kutsuja luottaa ainoastaan tähän yhteen merkintään.

`EXCEPTION`-tallennuspisteiden syvyys paljastetaan `PlSqlHost::savepoint_depth`-ominaisuuden kautta; kun syvyys on suurempi kuin nolla, `TableStore` viivästyttää optimistista `kv_flush`-toimintoa, jotta jo pysyvöityjä avaimia ei jouduta poistamaan paikallisesti.

Funktioiden välimuisti on indeksoitu OID:n tai lähdekoodin hajautusarvon perusteella, ja LRU-listaa ylläpidetään invasiivisella linkitetyllä listalla; etsintä, nostaminen listan kärkeen ja syrjäyttäminen ovat kaikki `O(1)`-toimintoja.
