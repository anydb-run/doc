# anydb_plpgsql

A PostgreSQL 19 PL/pgSQL fordulója, értelmezője és kivételkezelő altranszakciós motorja.

A `CREATE FUNCTION`, a `CREATE PROCEDURE` és az anonim `DO` blokkokat indexelt közbeeső reprezentációvá (IR) fordítja, amely a hozzá tartozó `hio` reaktorban fut; a változóhelyeket már fordításkor megszámolja, futás közben pedig közvetlenül index alapján olvassa le a `Vec<OwnedDatum>` segítségével, név szerinti keresés nélkül.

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

  // Minden mag számára egy gyorsítótár; találat esetén közvetlenül az előre fordított IR-t használja újra.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// A tényleges végrehajtó a prepare/execute műveleteket a TiKV tranzakcióihoz és katalógusához kapcsolja.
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

- Paraméterek és visszatérési értékek: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaláris értékek, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Vezérlési áramlás: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamikus `EXECUTE ... USING`.
- Kivételkezelés: egy `EXCEPTION` blokkba lépéskor implicit mentési pont kerül betolásra; a kivétel fogásakor csak az adott blokkon belül végrehajtott írásokat és az új pesszimista zárolásokat visszavonják, a helyi változók megmaradnak, a tranzakció pedig használható marad (nem lép át `25P02` állapotba), és kitölti a `GET STACKED DIAGNOSTICS` adatokat.
- Tranzakciókezelés: csak a legfelső szintű, nem atomos `CALL procedure()` engedélyezi a `COMMIT`/`ROLLBACK` műveletet; az explicit tranzakciók, a közönséges függvények, a triggerek és az `EXCEPTION` blokkok mind `2D000` kódot adnak vissza. A `COMMIT`-en átívelő `FOR rec IN SELECT` kurzorokat a ciklus kezdetén materializálják.
- `LANGUAGE sql` inline elemzés: az `InlineEligibility` ellenőrzi az oldalhatásokat, az ismételt kiértékelést, a `STRICT`-illeszkedést, a `SECURITY DEFINER`-t, a függvényszintű `SET` beállításokat és a rekurzív hívási ciklusokat.

## Szemantika

- A `DECLARE ... CONSTANT` deklarációnak kötelező kezdeti értéket kell rendelkeznie; a konstansok módosítását fordításkor elutasítják; a `NOT NULL` változóba történő `NULL` beírás `22004` hibát vált ki.
- A `GET CURRENT DIAGNOSTICS` kizárólag a `ROW_COUNT` értékét fogadja el; a `GET STACKED DIAGNOSTICS` a kivétellel kapcsolatos mezőket is elfogadja, és ha nincs aktív kezelő, `0Z002` hibát dob.
- A `AND` / `OR` operátorok az SQL háromértékű logikáját követve rövidítik ki az értékelést, így a `false AND expr` nem értékeli ki az `expr` kifejezést.
- Blokkba lépéskor visszaállítják a benne deklarált változóhelyeket; a cikluson belüli `DECLARE` blokkok változói minden iteráció kezdetén üresek.
- A `END` címkének meg kell egyeznie az azt tartalmazó blokk vagy ciklus címkéjével; a beágyazott blokkokat pontosvesszővel kell zárni.
- A(z) `OUT` paraméterekkel rendelkező `RETURNS SETOF record` függvények a `RETURN NEXT;` utasítással adnak vissza sorokat; a(z) `OUT` paraméterekkel rendelkező skaláris függvények pedig a végrehajtás végén adják vissza a kimeneti sorokat.

## Tervezés

A `PlSqlHost` egy nulla többletköltségű, `!Send` trait; a hívó fél egyetlen magon belül statikus diszpécsereléssel adja át. Az értelmező csak az SQL-szöveget és a paramétereket továbbítja a gazdának; a kifejezésekben szereplő függvényhívásokat és típusátalakításokat szintén a gazda végzi, ezért ez a réteg nem támaszkodik katalógushoz vagy típus I/O-hoz.

A `LoweredRoutine` a fordított kimenet `anydb_sql_vm` szintjére történő lealacsonyításával létrehozott, befagyasztott belépési pont: tárolja a rutin nevét és a megosztott virtuális gép belépési blokkját, a `run` pedig a hívó magon hajtja végre a végrehajtást PostgreSQL-kifejezési szemantika szerint. A fordított reprezentáció továbbfejleszthető, miközben a hívó fél kizárólag erre az egyetlen aláírástól függ.

Az `EXCEPTION` mentési pontjainak mélységét a `PlSqlHost::savepoint_depth` teszi elérhetővé; ha a mélység nagyobb nullánál, a `TableStore` késlelteti az optimista `kv_flush` műveletet, hogy a már rögzített kulcsok ne váljanak helyileg eltávolíthatatlanná.

A függvénygyorsítótár OID vagy forrásszöveg-hash alapján indexel, LRU-listáját pedig behatolós linkelt listával tartja fenn; a keresés, az előmozdítás és a kiszorítás egyaránt `O(1)` időigényű.
