# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kompilators, interpretators un izņēmumu apakšdarījumu dzinējs.

Tas kompilē `CREATE FUNCTION`, `CREATE PROCEDURE` un anonīmos `DO` blokus indeksētā IR formātā, kas tiek izpildīts attiecīgajā `hio` reaktorā; mainīgo slotes tiek numurētas kompilācijas laikā, un izpildlaikā tās tieši nolasa, izmantojot indeksus uz `Vec<OwnedDatum>`, neveicot vārdu meklēšanu.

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

  // Katram kodolam sava kešatmiņa; trāpījuma gadījumā tieši atkārtoti izmanto jau kompilēto IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Reālais izpildītājs piesaista prepare/execute TiKV darījumiem un katalogam.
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

## Iespējas

- Parametri un atgriešanas vērtības: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalāri, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrolplūsma: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamiskais `EXECUTE ... USING`.
- Izņēmumi: nonākot blokā ar `EXCEPTION`, tiek ielikts slēpts saglabāšanas punkts; pēc noķeršanas tiek atceltas tikai šajā blokā veiktās rakstīšanas un jaunās pesimistiskās bloķēšanas, lokālie mainīgie paliek, darījums turpina darboties (netiek sūtīts `25P02`), un tiek aizpildīti `GET STACKED DIAGNOSTICS` dati.
- Darījumu kontrole: tikai augstākā līmeņa neatomiskajam `CALL procedure()` ir atļauts `COMMIT`/`ROLLBACK`; skaidros darījumos, parastās funkcijās, trigeros un `EXCEPTION` blokos tiek atgriezts `2D000`. Pār `COMMIT` pastāvošais `FOR rec IN SELECT` kursors tiek materializēts, sākoties ciklam.
- `LANGUAGE sql` iekšējā analīze: `InlineEligibility` pārbauda mainīgumu, atkārtotu izvērtēšanu, `STRICT` atbilstību, `SECURITY DEFINER`, funkcijas līmeņa `SET` un rekursīvo izsaukumu ciklus.

## Semantika

- `DECLARE ... CONSTANT` obligāti jānorāda sākuma vērtība; piešķiršana konstantēm tiek noraidīta kompilācijas laikā; rakstot `NULL` mainīgajam ar `NOT NULL`, tiek ziņots par `22004`.
- `GET CURRENT DIAGNOSTICS` pieņem tikai `ROW_COUNT`; `GET STACKED DIAGNOSTICS` pieņem izņēmuma laukus, bet, ja nav aktīva apstrādātāja, ziņo par `0Z002`.
- `AND` / `OR` īsina izvērtēšanu saskaņā ar SQL trīsvērtu loģiku, tādēļ `false AND expr` neizvērtē `expr`.
- Ieejot blokā, tiek atiestatītas šajā blokā deklarētās slotes; cikla iekšienē esošs `DECLARE` bloks katrā iterācijā sākas ar tukšu mainīgo kopu.
- `END` atzīmei jābūt saskaņotai ar bloka vai cikla atzīmi, bet iekšējie bloki jābeidz ar semikolonu.
- Funkcija ar `OUT` parametriem un `RETURNS SETOF record` atgriež rindas, izmantojot `RETURN NEXT;`; skalāra funkcija ar `OUT` parametriem izpildes beigās atgriež izejas rindu.

## Arhitektūra

`PlSqlHost` ir bezizmaksu `!Send` traits; izsaukējs to nodod iekšpusē vienam kodolam, izmantojot statisku izplatīšanu. Interpretators saimniekam nodod tikai SQL tekstu un parametrus; arī izteiksmēs ietvertie funkciju izsaukumi un tipu pārveidojumi tiek apstrādāti saimnieka pusē, tādēļ šeit nav atkarības no kataloga vai tipu I/O.

`LoweredRoutine` ir kompilācijas rezultāta sasalstais ieejas punkts, kas reducēts līdz `anydb_sql_vm`: tas glabā rutīnas nosaukumu un kopīgā virtuālā datora ieejas bloku, un `run` to izpilda izsaukuma kodolā saskaņā ar PostgreSQL izteiksmju semantiku. Kompilācijas pārstāvums var tikt turpināts attīstīts, bet izsaukējs paļaujas tikai uz šo parakstu.

`EXCEPTION` saglabāšanas punktu dziļumu atklāj `PlSqlHost::savepoint_depth`; kad dziļums ir lielāks par nulli, `TableStore` atliek optimistisko `kv_flush`, lai izvairītos no situācijas, kad jau uz diska ierakstītas atslēgas nevar lokāli izņemt.

Funkciju kešatmiņa tiek indeksēta pēc OID vai avotteksta haša, un LRU uzturēšanai tiek izmantota intruzīva saistīta saraksta struktūra; meklēšana, pārcelšana augstākā vietā un izmešana visi darbojas `O(1)` laikā.
