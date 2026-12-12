# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kompiliatorius, interpretatorius ir išimčių potransakcinis variklis.

Jis kompiluoja `CREATE FUNCTION`, `CREATE PROCEDURE` ir anoniminius `DO` blokus į indeksuotą IR, kuris vykdomas atitinkamame `hio` reaktoriuje; kintamųjų lizdai suskaičiuojami kompiliavimo metu, o vykdymo metu tiesiogiai skaitomi pagal `Vec<OwnedDatum>` indeksą, be pavadinimų paieškos.

## Naudojimas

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

  // Kiekvienam branduoliui – po talpyklą; pataikius iškart pernaudojamas jau sukompiliuotas IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Tikrasis vykdytojas sujungia prepare/execute su TiKV transakcijomis ir katalogu.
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

## Galimybės

- Parametrai ir grąžinamosios reikšmės: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaliarinės reikšmės, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Valdymo srautas: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinaminis `EXECUTE ... USING`.
- Išimtys: patekus į bloką su `EXCEPTION` įdedamas neaiškus išsaugojimo taškas; sugavus išimtį atšaukiami tik šio bloko įrašai ir nauji pesimistiniai spynai, vietiniai kintamieji išsaugomi, o transakcija vėl tampa naudojama (ne per `25P02`), be to, užpildoma `GET STACKED DIAGNOSTICS` informacija.
- Transakcijų valdymas: tik aukščiausio lygio neatominis `CALL procedure()` leidžia `COMMIT`/`ROLLBACK`; aiškioje transakcijoje, paprastose funkcijose, trigeriuose ir `EXCEPTION` bloke grąžinama `2D000`. Per `COMMIT` tęsiamas `FOR rec IN SELECT` žymeklis jau materializuojamas prasidėjus ciklui.
- `LANGUAGE sql` integruotoji analizė: `InlineEligibility` tikrina kintamumą, pakartotinį vertinimą, `STRICT` suderinamumą, `SECURITY DEFINER`, funkcijos lygmens `SET` ir rekursyvių kvietimų ciklus.

## Semantika

- `DECLARE ... CONSTANT` privalo turėti pradinę reikšmę; priskyrimas konstantai atmetamas kompiliavimo metu; bandant į `NOT NULL` kintamąjį įrašyti `NULL` pranešama apie `22004`.
- `GET CURRENT DIAGNOSTICS` priima tik `ROW_COUNT`; `GET STACKED DIAGNOSTICS` priima išimties laukus, o neturint aktyvaus tvarkytojo pranešama apie `0Z002`.
- `AND` / `OR` trumpina vertinimą pagal SQL trivertę logiką, todėl `false AND expr` nevertina `expr`.
- Pradedant bloką, iš naujo nustatomi šio bloke deklaruoti lizdai; cikle esantys `DECLARE` blokai kiekvieną iteraciją pradeda nuo tuščių kintamųjų.
- `END` žyma turi sutapti su bloko arba ciklo žyma, o įdėtieji blokai turi baigtis kabliataškiu.
- Funkcija, grąžinanti `RETURNS SETOF record` ir turinti `OUT` parametrus, eilutes grąžina naudodama `RETURN NEXT;`; skaliarinė funkcija, turinti `OUT` parametrus, pasiekusi pabaigą grąžina išvesties eilutę.

## Projektavimas

`PlSqlHost` yra nulinio kašto `!Send` trait; kviečiantysis kodas jį perduoda statiniu būdu vieno branduolio ribose. Interpretatorius šeimininkui perduoda tik SQL tekstą ir parametrus, o funkcijų kvietimai bei tipų konvertavimai išraiškose taip pat perduodami šeimininkui, todėl čia nepriklauso nuo katalogo ir tipų I/O.

`LoweredRoutine` yra kompiliavimo rezultato, sumažinto iki `anydb_sql_vm`, užšaldytas įėjimo taškas: jis saugo procedūros pavadinimą ir bendro virtualiosios mašinos įėjimo bloką, o `run` vykdo jį kviečiančiame branduolyje pagal PostgreSQL išraiškų semantiką. Kompiliavimo atstovas gali toliau evoliucionuoti, o kviečiantysis kodas remiasi tik šiuo parašu.

`EXCEPTION` išsaugojimo taškų gylis atskleidžiamas per `PlSqlHost::savepoint_depth`; kai gylis didesnis už nulį, `TableStore` atidėlioja optimistinį `kv_flush`, kad jau diske esančių raktų negalėtų būti vietoje atšaukta.

Funkcijų talpykla indeksuojama pagal OID arba šaltinio teksto maišą, o LRU tvarkoma naudojant invazinį susietąjį sąrašą; paieška, pakėlimas ir pašalinimas atliekami per `O(1)`.
