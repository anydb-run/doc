# anydb_plpgsql

A PostgreSQL 19 PL/pgSQL fordítója, értelmezője és kivételt kezelő résztransakciós motorja.

A `CREATE FUNCTION`, `CREATE PROCEDURE` és azonosítatlan `DO` blokkokat indexelt IR-re fordítja, amely a birtokló `hio` reaktoron fut; a változó slotok a fordítási időben számozódnak, a futásidőben pedig közvetlenül indexen keresztül, `Vec<OwnedDatum>`-ön keresztül olvashatók név-keresés nélkül.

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

  // Egy cache per mag; találat esetén az összeállított IR közvetlenül újrahasznosítódik.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// A valódi végrehajtó a prepare/execute műveleteket a TiKV transakciókhoz és a katalógushoz kapcsolja.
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

## Kapacitások

- Paraméterek és visszatérési értékek: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skálok, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Vezérlési áramlás: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamikus `EXECUTE ... USING`.
- Kivételek: egy `EXCEPTION`-t tartalmazó blokkba lépve implicit savepoint kerül pusholásra; a catch után csak az adott blokkban végrehajtott írások és az új pesszimista lockok kerülnek visszavonásra, a lokális változók megmaradnak, a transzakció továbbra is használható (anélkül, hogy `25P02` állapotba lépnénk), és a `GET STACKED DIAGNOSTICS` kitöltésre kerül.
- Tranzakciókezelés: csak a legfelső szintű, nem atomi `CALL procedure()` engedélyezi a `COMMIT`/`ROLLBACK` utasítást; az explicit tranzakciók, a szokványos függvények, a triggerek és az `EXCEPTION` blokkok `2D000` hibakódot adnak vissza. Egy `FOR rec IN SELECT` kurzor, amely egy `COMMIT`-et átfog, a hurok kezdetén anyagosodik.
- `LANGUAGE sql` inline elemzés: az `InlineEligibility` ellenőrzi a volatilitást, az ismételt kiértékelést, a `STRICT` illesztést, a `SECURITY DEFINER` beállítást, a függvényszintű `SET` utasítást és a rekurzív hívási ciklusokat.

## Szemantika

- Az `DECLARE ... CONSTANT` nyilvántartási utasításnak tartalmaznia kell kezdeti értéket; a konstanshoz való hozzárendelés fordítási időben elvetett; ha egy `NOT NULL` változóba `NULL`-t írnak, akkor `22004` hibát dob.
- A `GET CURRENT DIAGNOSTICS` kizárólag a `ROW_COUNT`-ot fogadja el; a `GET STACKED DIAGNOSTICS` kivételmező mezőket fogad el, és `0Z002` hibát dob, ha nem létezik aktív kivételkezelő.
- Az `AND` / `OR` rövidzárlat a SQL hármasértékű logika szerint működik, ezért a `false AND expr` nem értékeli ki az `expr`-t.
- A blokkba belépéskor a nyilvántartott slot-ok visszaállnak; egy hurokon belüli `DECLARE` blokk minden iterációnál üres változókkel indul.
- Az `END` címke egyeznie kell a hozzá tartozó blokk vagy hurok címkejével; az egymásba ágyazott blokkokat pontvesszővel kell lezárni.
- A `RETURNS SETOF record` függvény `OUT` paraméterekkel a sorokat a `RETURN NEXT;`-en keresztül adja vissza; a skalár függvény `OUT` paraméterekkel az eredményt sort akkor adja vissza, amikor a végrehajtás eléri a véget.

## Tervezés

A `PlSqlHost` egy nulla többletköltségű `!Send` trait; a hívó oldalak egyetlen magon belül statikus dispatch-on keresztül adják tovább. Az értelmező csak SQL-szöveget és paramétereket ad át a hostnak, a függvényhívások és a kifejezésekben lévő típuskonverziók szintén a hoston keresztül futnak, ezért ez a réteg nem függ a katalógusoktól vagy a típus-I/O-tól.

A `LoweredRoutine` a befagyasztott belépési pont a lefordított kimenet letisztázása után az `anydb_sql_vm`-be: tárolja a rutin nevét és a közös virtuális gép belépő blokkját, a `run` pedig a hívó magon fut PostgreSQL-kifejezési szemantikával. A fordítási reprezentáció továbbra is fejlődhet, míg a hívó oldalak kizárólag ezen az egy függvényaláírásen függnek.

Az `EXCEPTION` mentési pontjának mélysége a `PlSqlHost::savepoint_depth`-en keresztül érhető el; ha a mélység nagyobb, mint nulla, a `TableStore` elhalasztja az optimista `kv_flush`-t, hogy elkerülje, amikor a már tartósított kulcsokat helyben nem lehetne kihúzni.

A függvénypuffert OID vagy forrásszöveg-hash alapján indexel, és invazív összefüggő listán keresztül karbantart egy LRU listát; a keresések, előléptetések és kitörlések mind `O(1)` időben futnak.
