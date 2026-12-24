# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kompilators, interpretators un izņēmumu apakšdarījumu dzinējs.

Tā `CREATE FUNCTION`, `CREATE PROCEDURE` un anonīmos `DO` blokus kompilē indeksētā starpformā (IR), kas darbojas attiecīgajā `hio` reaktorā; mainīgo slotes tiek numurētas kompilācijas laikā, un izpildlaikā tās tieši nolasāmas pēc indeksa, izmantojot `Vec<OwnedDatum>`, bez nosaukumu meklēšanas.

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

  // Katram kodolam — viens kešatmiņas bloks; trāpījuma gadījumā tiek tieši atkārtoti izmantots jau kompilētais IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Faktiskais izpildītājs sasaista prepare/execute ar TiKV darījumiem un katalogu.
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

## Funkcionālās iespējas

- Parametri un atgriežamās vērtības: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skāleri, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontroles plūsma: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamisks `EXECUTE ... USING`.
- Izņēmumu apstrāde: ieejot blokā ar `EXCEPTION`, tiek izveidots slēpts saglabāšanas punkts; pēc noķeršanas tiek atceltas tikai šajā blokā veiktās rakstīšanas darbības un jaunās pesimistiskās bloķēšanas, lokālie mainīgie tiek saglabāti, darījums paliek izmantojams (netiek sasniegts stāvoklis `25P02`), un tiek aizpildīta informācija ar `GET STACKED DIAGNOSTICS`.
- Darījumu vadība: tikai augstākā līmeņa neatomišķajai `CALL procedure()` ir atļauts izmantot `COMMIT`/`ROLLBACK`; eksplicītie darījumi, parastās funkcijas, trigeri un `EXCEPTION` bloki atgriež `2D000`. Pār `COMMIT` pastāvīgs `FOR rec IN SELECT` kursors tiek materializēts cikla sākumā.
- `LANGUAGE sql` iekšējā analīze: `InlineEligibility` pārbauda mainīgumu, atkārtotu izvērtēšanu, `STRICT` atbilstību, `SECURITY DEFINER`, funkcijas līmeņa `SET` un rekursīvo izsaukumu ciklus.

## Semantika

- `DECLARE ... CONSTANT` obligāti jābūt sākotnējai vērtībai; piešķiršana konstantei tiek noraidīta kompilācijas laikā; `NULL` pierakstīšana mainīgajam ar `NOT NULL` izraisa `22004`.
- `GET CURRENT DIAGNOSTICS` pieņem tikai `ROW_COUNT`; `GET STACKED DIAGNOSTICS` pieņem izņēmuma laukus un, ja nav aktīva apstrādātāja, izraisa `0Z002`.
- `AND` / `OR` īsteno SQL trīsvērtu loģiku ar īsās ceļa izvērtēšanu, tādēļ `false AND expr` neizvērtē `expr`.
- Ieejot blokā, tajā deklarēto mainīgo slotes tiek atiestatītas; ciklā esošajā `DECLARE` blokā mainīgie katra iterācijas sākumā ir tukši.
- `END` atzīmei jāatbilst tās bloka vai cikla atzīmei; iekšēji ierakstītiem blokiem jābeidzas ar semikolonu.
- Funkcija ar `OUT` parametriem un `RETURNS SETOF record` atgriež rindas ar `RETURN NEXT;`; skālerfunkcija ar `OUT` parametriem izpildes beigās atgriež izvades rindu.

## Dizains

`PlSqlHost` ir bezizmaksu `!Send` traits; izsaukējs to pārraida viena kodola ietvaros, izmantojot statisko dispečeru. Interpretators saimniekam pārraida tikai SQL tekstu un parametrus; arī izteiksmēs ietvertos funkciju izsaukumus un tipu pārveidojumus veic saimnieks, tādēļ šis slānis nav atkarīgs no kataloga vai tipu I/O.

`LoweredRoutine` ir iesaldēts ieejas punkts, kas iegūts, kompilācijas rezultātu reducējot līdz `anydb_sql_vm`: tas glabā procedūras nosaukumu un kopīgā virtuālā datora ieejas bloku, bet `run` to izpilda izsaukuma kodolā saskaņā ar PostgreSQL izteiksmju semantiku. Kompilācijas reprezentācija var turpināt attīstīties, bet izsaukējs ir atkarīgs tikai no šī viena paraksta.

`EXCEPTION` saglabāšanas punktu dziļums tiek atklāts ar `PlSqlHost::savepoint_depth`; ja dziļums ir lielāks par nulli, `TableStore` atliek optimistisko `kv_flush`, lai izvairītos no situācijas, kad jau pastāvīgi saglabātas atslēgas vairs nevar lokāli noņemt.

Funkciju kešatmiņa tiek indeksēta pēc OID vai avotteksta haša, un LRU saraksts tiek uzturēts ar intruzīvu saistīto sarakstu; meklēšana, paaugstināšana un izspiešana visas tiek veiktas laikā `O(1)`.
