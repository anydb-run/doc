# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kompiliatorius, interpretatorius ir išimčių subtransakcijų variklis.

Jis kompiluoja `CREATE FUNCTION`, `CREATE PROCEDURE` ir anoniminius `DO` blokus į indeksuotą tarpinę reprezentaciją (IR), kuri vykdoma jai priklausančiame `hio` reaktoriuje; kintamųjų lizdai priskiriami numerius kompiliavimo metu, o vykdymo metu tiesiogiai skaitomi pagal indeksą naudojant `Vec<OwnedDatum>`, todėl pavadinimų paieškos nereikia.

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

  // Kiekvienam branduoliui – po talpyklą; pataikius tiesiogiai pernaudojama jau sukompiliuota IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Faktinis vykdytojas susieja prepare/execute su TiKV transakcijomis ir katalogu.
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

## Funkcinės savybės

- Parametrai ir grąžinamosios reikšmės: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaliarinės reikšmės, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Valdymo srautas: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinaminis `EXECUTE ... USING`.
- Išimčių apdorojimas: patekus į bloką su `EXCEPTION` įdedamas neakivaizdinis išsaugojimo taškas; sulaikius išimtį atšaukiami tik šiame bloke atlikti įrašymai ir nauji pesimistiniai spynos, o vietiniai kintamieji išsaugomi, transakcija išlieka naudojama (ji nepatenka į `25P02` būseną) ir užpildomas `GET STACKED DIAGNOSTICS`.
- Transakcijų valdymas: tik aukščiausio lygio neatominiams `CALL procedure()` leidžiama naudoti `COMMIT`/`ROLLBACK`; aiškios transakcijos, paprastos funkcijos, trigeriai ir `EXCEPTION` blokai grąžina `2D000`. Per `COMMIT` išliekantis `FOR rec IN SELECT` žymeklis materializuojamas ciklo pradžioje.
- `LANGUAGE sql` įterptinė analizė: `InlineEligibility` tikrina kintamumą, pakartotinį vertinimą, `STRICT` atitikimą, `SECURITY DEFINER`, funkcijos lygmens `SET` ir rekursyvių kvietai ciklus.

## Semantika

- `DECLARE ... CONSTANT` privalo turėti pradinę reikšmę; bandymas priskirti reikšmę konstantai atmetamas kompiliavimo metu; bandymas į `NOT NULL` kintamąjį įrašyti `NULL` sukelia `22004`.
- `GET CURRENT DIAGNOSTICS` priima tik `ROW_COUNT`; `GET STACKED DIAGNOSTICS` priima išimties laukus, o kai nėra aktyvaus apdorojimo, išmeta `0Z002`.
- `AND` / `OR` vadovaujasi SQL trivale logika ir taiko trumpinamąjį vertinimą, todėl `false AND expr` nevertina `expr`.
- Patekus į bloką iš naujo nustatomi jame deklaruoti kintamųjų lizdai; ciklo viduje esančio `DECLARE` bloko kintamieji kiekvieno iteracijos pradžioje yra tušti.
- `END` žyma turi sutapti su jos bloko arba ciklo žyma; įdėtieji blokai turi baigtis taškasečiu.
- Funkcija, grąžinanti `RETURNS SETOF record` ir turinti `OUT` parametrus, grąžina eilutes naudodama `RETURN NEXT;`; skaliarinė funkcija, turinti `OUT` parametrus, pasiekusi vykdymo pabaigą grąžina išvesties eilutę.

## Dizainas

`PlSqlHost` yra nulinio našumo `!Send` traitas; kviečiantysis kodas perduoda jį statiniu dispečerizavimu vienoje branduolyje. Interpretatorius perduoda priimančiajai sistemai tik SQL tekstą ir parametrus, o funkcijų kvietimai bei tipų konvertavimai išraiškose taip pat atliekami per priimančiąją sistemą, todėl šis sluoksnis nepriklauso nuo katalogo ar tipų įvesties/išvesties.

`LoweredRoutine` yra užšaldyta įėjimo vieta, gaunama sukompiliuotą rezultatą supaprastinus iki `anydb_sql_vm`: ji saugo procedūros pavadinimą ir bendro virtualaus mašinos įėjimo bloką, o `run` ją vykdo kviečiančiame branduolyje pagal PostgreSQL išraiškų semantiką. Kompiliacijos reprezentacija gali toliau tobulėti, o kviečiantysis kodas remiasi tik šiuo vienu signatūru.

`EXCEPTION` išsaugojimo taškų gylis atskleidžiamas per `PlSqlHost::savepoint_depth`; kai gylis didesnis už nulį, `TableStore` atidėlioja optimistinį `kv_flush`, kad jau išsaugotų raktų negalėtų būti pašalinta iš vietinės talpyklos.

Funkcijų talpykla indeksuojama pagal OID arba šaltinio teksto maišą, o LRU sąrašas palaikomas naudojant invazinę susietąją sąrašo struktūrą; paieška, pakėlimas į viršų ir išstūmimas atliekami per `O(1)`.
