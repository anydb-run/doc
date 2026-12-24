# anydb_plpgsql

Kompilator, interpretator in motor podtransakcij za izjeme PL/pgSQL za PostgreSQL 19.

Kompilira `CREATE FUNCTION`, `CREATE PROCEDURE` in anonimne bloke `DO` v indeksirano vmesno predstavo (IR), ki se izvaja v pripadajočem odzivniku `hio`; reže za spremenljivke se dodelijo z indeksi že med kompilacijo, med izvajanjem pa se neposredno berejo po indeksu prek `Vec<OwnedDatum>`, brez iskanja po imenih.

## Uporaba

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

  // En predpomnilnik na jedro; ob zadetku se neposredno ponovno uporabi že skompilirani IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Dejanski izvrševalec poveže prepare/execute s transakcijami in katalogom TiKV.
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

## Funkcionalne značilnosti

- Parametri in povratne vrednosti: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarji, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Krmiljenje toka: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamično `EXECUTE ... USING`.
- Obdelava izjem: ob vstopu v blok z `EXCEPTION` se doda implicitna točka ohranjanja; po zajemu se razveljavi samo zapisi in nove pesimistične zaklepanje, izvedeni znotraj tega bloka, lokalne spremenljivke pa se ohranijo, transakcija ostane uporabna (ne preide v stanje `25P02`) in se napolni `GET STACKED DIAGNOSTICS`.
- Nadzor transakcij: samo neatomarni `CALL procedure()` na najvišji ravni dovoljuje `COMMIT`/`ROLLBACK`; eksplicitne transakcije, običajne funkcije, sprožilci in bloki `EXCEPTION` vrnejo `2D000`. Vrstičnik `FOR rec IN SELECT`, ki sega čez `COMMIT`, se materializira ob začetku vsake iteracije.
- Analiza vstavljanja `LANGUAGE sql`: `InlineEligibility` preverja spremenljivost, ponovno ovrednotenje, ujemanje `STRICT`, `SECURITY DEFINER`, nastavitve na ravni funkcije in kroge rekurzivnih klicev.

## Semantika

- `DECLARE ... CONSTANT` mora imeti začetno vrednost; dodelitve konstantam se zavrnejo že med kompilacijo; zapis `NULL` v spremenljivko `NOT NULL` sproži `22004`.
- `GET CURRENT DIAGNOSTICS` sprejema samo `ROW_COUNT`; `GET STACKED DIAGNOSTICS` sprejema polja izjem in ob odsotnosti aktivnega obdelovalca vrže `0Z002`.
- `AND` / `OR` upoštevata SQL-ovo logiko s tremi vrednostmi in izvajata kratko ovrednotenje, zato `false AND expr` ne ovrednoti `expr`.
- Ob vstopu v blok se ponastavijo reže za spremenljivke, deklarirane v njem; spremenljivke v bloku `DECLARE` znotraj zanke so ob začetku vsake iteracije prazne.
- Oznaka `END` se mora ujemati z oznako bloka ali zanke, v kateri se nahaja; gnezdeni bloki se morajo končati s točko z vejico.
- Funkcija `RETURNS SETOF record` s parametri `OUT` vrača vrstice prek `RETURN NEXT;`; skalarska funkcija s parametri `OUT` ob koncu izvajanja vrne izhodno vrstico.

## Zasnova

`PlSqlHost` je lastnost `!Send` brez dodatnih stroškov; klicalec jo prenaša prek statične razporeditve znotraj enega jedra. Interpretator gostitelju posreduje samo besedilo SQL in parametre; funkcionalne klice in pretvorbe tipov znotraj izrazov prav tako izvede gostitelj, zato ta plast ni odvisna od kataloga ali vhodno-izhodnega upravljanja tipov.

`LoweredRoutine` je zamrznjena vhodna točka, dobljena z znižanjem kompiliranega izida na `anydb_sql_vm`: shranjuje ime rutine in vhodni blok skupne navidezne strojnice, `run` pa jo izvrši na kličujočem jedru v skladu s semantiko izrazov PostgreSQL. Kompilirana predstava se lahko še razvija, klicalec pa je odvisen samo od tega podpisa.

Globina točk ohranjanja za `EXCEPTION` je na voljo prek `PlSqlHost::savepoint_depth`; ko je globina večja od nič, `TableStore` odloži optimistični `kv_flush`, da se prepreči, da bi bilo že trajno shranjene ključe nemogoče lokalno odstraniti.

Predpomnilnik funkcij je indeksiran po OID-ju ali hešu izvornega besedila, seznam LRU pa se vzdržuje z invazivno povezanim seznamom; iskanje, dvig na vrh in izrinjanje imajo vsi zahtevanost `O(1)`.
