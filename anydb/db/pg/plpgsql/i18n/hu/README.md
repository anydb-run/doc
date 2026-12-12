# anydb_plpgsql

A PostgreSQL 19 PL/pgSQL-összeállítója, értelmezője és a kivétel-altranzakciós motorja.

A `CREATE FUNCTION`, a `CREATE PROCEDURE` és az anonim `DO` blokkokat indexelt IR-ké állítja össze, majd a hozzájuk tartozó `hio` veremben hajtja végre őket; a változósleceket már fordításkor számozza, futáskor pedig közvetlenül a `Vec<OwnedDatum>` indexén keresztül olvassa el, névkeresés nélkül.

## Használat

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

  // Maganként egy gyorsítótár; találat esetén közvetlenül az előre összeállított IR-t használja újra.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// A valódi végrehajtó a prepare/execute műveleteket a TiKV tranzakcióihoz és könyvtárához kapcsolja.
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

## Funkciók

- Paraméterek és visszatérési értékek: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skálárértékek, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Folyamirányítás: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, valamint dinamikus `EXECUTE ... USING`.
- Kivételek: Az `EXCEPTION` blokkba lépéskor implicit mentési pont kerül a veremre; a kivétel fognakor csak a blokk által írt adatokat és az új pesszimista zárolásokat hajtja végre visszavonást, a helyi változók megmaradnak, a tranzakció pedig újra használható állapotba kerül (nem áll be a `25P02` állapot), továbbá kitölti a `GET STACKED DIAGNOSTICS` mezőket.
- Tranzakciókezelés: Csak a legfelső szintű, nem atomos `CALL procedure()` engedélyezi a `COMMIT`/`ROLLBACK` műveletet; explicit tranzakciók, közönséges függvények, triggerek és `EXCEPTION` blokkok esetén `2D000` hibakód kerül visszaadásra. A `COMMIT`-eken átívelő `FOR rec IN SELECT` kurzor már a ciklus belépésekor materializálódik.
- `LANGUAGE sql` inline-elemzése: Az `InlineEligibility` ellenőrzi a változékonyságot, az ismételt kiértékelést, a `STRICT`-illeszkedést, a `SECURITY DEFINER` használatát, a függvényszintű `SET` beállításokat és a rekurzív hívások ciklusait.

## Szemantika

- A `DECLARE ... CONSTANT` deklarációnak kötelező kezdeti értéket adni; a konstansok módosítását fordításkor elutasítja; a `NOT NULL` változóba történő `NULL` beírás `22004` hibát jelez.
- A `GET CURRENT DIAGNOSTICS` kizárólag a `ROW_COUNT` értékét fogadja el; a `GET STACKED DIAGNOSTICS` a kivétellel kapcsolatos mezőket is elfogadja, aktivált kezelő hiányában azonban `0Z002` hibát jelez.
- Az `AND` / `OR` operátorok az SQL háromértékű logikája szerint rövidítik ki a kiértékelést, ezért a `false AND expr` esetén az `expr` nem kerül kiértékelésre.
- Blokkba lépéskor visszaállítja az adott blokkban deklarált sleceket; a cikluson belüli `DECLARE` blokkok minden iterációban üres változóállapotból indulnak.
- Az `END` címke-nek meg kell felelnie a blokk- vagy ciklcímkének, a beágyazott blokkokat pedig pontosvesszővel kell lezárni.
- Az `OUT` paraméterrel rendelkező `RETURNS SETOF record` függvények a `RETURN NEXT;` utasítással adják vissza a sorokat; az `OUT` paraméterrel rendelkező skaláris függvények a végrehajtás végén adják vissza a kimeneti sort.

## Tervezés

A `PlSqlHost` egy nulla költségű `!Send` trait, amelyet a hívó egyetlen magon belül statikus diszpécseléssel ad át. Az interpreter csak a SQL-szöveget és a paramétereket adja a gazdának; a kifejezésekben szereplő függvényhívások és típusátalakítások szintén a gazdán keresztül futnak, ezért itt nincs szükség könyvtár- és típusalapú I/O-ra.

A `LoweredRoutine` a fordítási eredmény `anydb_sql_vm`-re történő leegyszerűsítésének befagyasztott belépési pontja: megőrzi a rutin nevét és a megosztott virtuális gép belépési blokkját, a `run` pedig PostgreSQL-kifejezésszemantikával hajtja végre a hívó magon. A fordítási reprezentáció továbbfejlesztése továbbra is lehetséges, a hívó kizárólag ebből az egy alírásból függ.

Az `EXCEPTION` mentéspont-mélységét a `PlSqlHost::savepoint_depth` teszi elérhetővé; a `TableStore` nullnál nagyobb mélység esetén elhalasztja az optimista `kv_flush`-t, hogy elkerülje, a már lemezre írt kulcsok helyi visszavonásának lehetetlensége.

A függvénygyorsítótár OID vagy forrásszöveg-összeg alapján indexel, behatolási listával karbantartja az LRU-t; a keresés, az előmozdítás és az elvetés mindegyike `O(1)` időigényű.
