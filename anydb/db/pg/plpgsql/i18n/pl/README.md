# anydb_plpgsql

Kompilator, interpreter i silnik podtransakcji wyjątków PL/pgSQL w PostgreSQL 19.

Kompiluje `CREATE FUNCTION`, `CREATE PROCEDURE` oraz anonimowe bloki `DO` do opatrzonych indeksami IR, wykonując je na powiązanym reaktorze `hio`; sloty zmiennych są numerowane w fazie kompilacji, a w fazie wykonania odczytywane bezpośrednio przez indeks `Vec<OwnedDatum>`, bez wyszukiwania po nazwie.

## Użycie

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

  // Jeden bufor cache na rdzeń; po trafieniu bezpośrednio ponownie wykorzystywany jest skompilowany IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Rzeczywisty wykonawca podłącza prepare/execute do transakcji i katalogu TiKV.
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

## Możliwości

- Parametry i zwracanie: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Sterowanie przepływem: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamiczne `EXECUTE ... USING`.
- Wyjątki: przy wejściu do bloku z `EXCEPTION` wstawiany jest ukryty punkt kontrolny; po przechwyceniu wycofywane są jedynie zapisy bieżącego bloku oraz nowe blokady pesymistyczne, zmienne lokalne pozostają nienaruszone, a transakcja odzyskuje pełną funkcjonalność (bez przechodzenia w stan `25P02`), przy czym wypełniane są dane `GET STACKED DIAGNOSTICS`.
- Kontrola transakcji: tylko wywołanie `CALL procedure()` na najwyższym poziomie bez atomowości dopuszcza `COMMIT`/`ROLLBACK`; w transakcjach jawnych, zwykłych funkcjach, wyzwalaczach oraz wewnątrz bloków `EXCEPTION` zwracany jest kod `2D000`. Kursor `FOR rec IN SELECT` rozciągający się przez `COMMIT` jest materializowany przy wejściu do pętli.
- Analiza inline dla `LANGUAGE sql`: `InlineEligibility` sprawdza zmienność, wielokrotne obliczanie, zgodność z `STRICT`, `SECURITY DEFINER`, ustawienia na poziomie funkcji oraz cykle rekurencyjnych wywołań.

## Semantyka

- `DECLARE ... CONSTANT` musi mieć wartość początkową; przypisywanie do stałych jest odrzucane w fazie kompilacji; zapisanie `NULL` do zmiennej `NOT NULL` powoduje błąd `22004`.
- `GET CURRENT DIAGNOSTICS` akceptuje wyłącznie `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akceptuje pola wyjątków, a przy braku aktywnego obsługiwacza zwraca błąd `0Z002`.
- `AND` / `OR` działają z krótkim obliczaniem zgodnie z trójwartościową logiką SQL, dlatego `false AND expr` nie oblicza `expr`.
- Przy wejściu do bloku resetowane są sloty zadeklarowane w tym bloku; blok `DECLARE` wewnątrz pętli przy każdej iteracji rozpoczyna od pustego zbioru zmiennych.
- Etykieta `END` musi być zgodna z etykietą bloku lub pętli, a zagnieżdżone bloki muszą kończyć się średnikiem.
- Funkcja `RETURNS SETOF record` z parametrami `OUT` zwraca wiersze za pomocą `RETURN NEXT;`; funkcja skalarna z parametrami `OUT` zwraca wiersz wyjściowy po dotarciu do końca wykonania.

## Projekt

`PlSqlHost` to bezkosztowy trait `!Send`, przekazywany przez wywołującego w ramach jednego rdzenia za pomocą dystrybucji statycznej. Interpreter przekazuje hostowi wyłącznie tekst SQL i parametry; wywołania funkcji oraz konwersje typów w wyrażeniach również przechodzą przez hosta, stąd brak zależności od katalogu i I/O typów.

`LoweredRoutine` to zamrożony punkt wejścia, w którym wynik kompilacji jest redukowany do `anydb_sql_vm`: przechowuje nazwę rutyny oraz blok wejściowy współdzielonej maszyny wirtualnej, a `run` wykonuje ją na rdzeniu wywołującego zgodnie z semantyką wyrażeń PostgreSQL. Reprezentacja kompilacji może być dalej rozwijana, a wywołujący opiera się wyłącznie na tym jednym sygnaturze.

Głębokość punktu kontrolnego `EXCEPTION` jest udostępniana przez `PlSqlHost::savepoint_depth`; `TableStore` przy głębokości większej od zera opóźnia optymistyczne `kv_flush`, aby zapobiec sytuacji, w której trwale zapisane klucze nie mogłyby zostać lokalnie cofnięte.

Bufor cache funkcji jest indeksowany według OID lub haszu tekstu źródłowego; do utrzymania kolejki LRU używana jest inwazyjna lista połączona, przy czym wyszukiwanie, promowanie i usuwanie działają w czasie `O(1)`.
