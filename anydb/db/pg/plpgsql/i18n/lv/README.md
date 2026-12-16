# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kompilētājs, interpretētājs un izņēmumu apakštransakciju dzinējs.

Tas kompilē `CREATE FUNCTION`, `CREATE PROCEDURE` un anonīmos `DO` blokus indeksētā IR, kas darbojas uz saistošā `hio` reaktora; mainīgo sloti tiek numurēti kompilācijas laikā un lasīti tieši pēc indeksa caur `Vec<OwnedDatum>` izpildes laikā, bez vārda meklēšanas.

## Lietošana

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

  // Viena kešatmiņa uz kodolu; pie trāpījuma kompilētais IR tiek atkārtoti izmantots tieši.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Istabais izpildītājs savieno prepare/execute ar TiKV transakcijām un katalogu.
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

## Spējas

- Parametri un atgrieztie tipi: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarie tipi, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontroles plūsma: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamisks `EXECUTE ... USING`.
- Izņēmumi: ieejot blokā ar `EXCEPTION`, tiek ievietots implīcijā savepoint; pēc izņēmuma noķeršanas atpakaļizvirzīti tiek tikai rakstīšanas darbības un jaunās pesimistiskās bloķēšanas, kas veiktas šajā blokā; lokālie mainīgie tiek saglabāti, transakcija paliek izmantojama (neienākot `25P02`), un `GET STACKED DIAGNOSTICS` tiek aizpildīts.
- Darbības kontrole: tikai augstākā līmeņa neatomārais `CALL procedure()` pieļauj `COMMIT`/`ROLLBACK`; skaidras darbības, parastās funkcijas, izpildnieki un `EXCEPTION` bloki atgriež `2D000`. `FOR rec IN SELECT` kursors, kas šķērso `COMMIT`, tiek materializēts, kad cikls sākas.
- `LANGUAGE sql` iebūvētā analīze: `InlineEligibility` pārbauda maināmību, atkārtoto novērtēšanu, `STRICT` saskaņu, `SECURITY DEFINER`, funkcijas līmeņa `SET` un rekursīvu izsaukumu ciklus.

## Semantika

- `DECLARE ... CONSTANT` ir jābūt ar sākotnējo vērtību; piešķiršana konstantei tiek noraidīta kompilācijas laikā; `NULL` ierakstīšana `NOT NULL` mainīgajā izraisa `22004`.
- `GET CURRENT DIAGNOSTICS` pieņem tikai `ROW_COUNT`; `GET STACKED DIAGNOSTICS` pieņem izņēmumu laukus un izraisa `0Z002`, ja aktīvs apstrādātājs neeksistē.
- `AND` / `OR` veic saīsināto novērtēšanu saskaņā ar SQL trīs vērtību loģiku, tāpēc `false AND expr` neizvērtē `expr`.
- Ieiegājot blokā, tiek atiestatītas tam deklarētās vietas; `DECLARE` bloks iekš cikla katrā iterācijā sākas ar tukšiem mainīgajiem.
- `END` apzīmējumam ir jāatbilst tā bloka vai cikla apzīmējumam; iekļauti bloki ir jānoslēdz ar punktu ar komatu.
- `RETURNS SETOF record` funkcija ar `OUT` parametriem atgriež rindiņas ar `RETURN NEXT;`; skalāra funkcija ar `OUT` parametriem atgriež izvades rindiņu, kad izpilde sasniedz galu.

## Dizains

`PlSqlHost` ir nulle-izdevuma `!Send` traits; izsaukēji to pārraida ar statisko dispečēšanu viena kodola ietvaros. Interpretējs nodod hostam tikai SQL tekstu un parametrus, un funkciju izsaukumi un tipu pārvēršes izteiksmēs arī notiek caur hostu, tāpēc šis slānis nav atkarīgs no katalogiem vai tipu I/O.

`LoweredRoutine` ir fiksēts ieejas punkts pēc kompilēta izlases pazemināšanas `anydb_sql_vm`: tas saglabā rutīnas nosaukumu un kopīgās virtuālās mašinas ieejas bloku, un `run` izpilda izsaukuma kodolā ar PostgreSQL izteiksmju semantiku. Kompilācijas attēlojums var turpināt attīstīties, savukārt izsaukēji ir atkarīgi tikai no šīs vienas signatūras.

Izglabāpunkta dziļums `EXCEPTION` tiek publicēts caur `PlSqlHost::savepoint_depth`; kad dziļums ir lielāks par nulli, `TableStore` atliek optimistisko `kv_flush`, lai izvairītos no tā, ka jau saglabātās atslēgas kļūst neiespējami dzēst lokāli.

Funkciju kešatmiņa ir indeksēta ar OID vai avota teksta hēšu un uztur LRU sarakstu ar invazīva saistīta saraksta palīdzību; meklēšanas, promovēšanas un izsvīšanas ir visas `O(1)`.
