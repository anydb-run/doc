# anydb_plpgsql

Kompilator, interpretor i silnik podtransakcji wyjątków PL/pgSQL w PostgreSQL 19.

Kompiluje `CREATE FUNCTION`, `CREATE PROCEDURE` oraz anonimowe bloki `DO` do indeksowanej reprezentacji pośredniej (IR), która jest uruchamiana na powiązanym reaktorze `hio`; sloty zmiennych są numerowane w czasie kompilacji, a w czasie wykonania odczytywane bezpośrednio według indeksu za pomocą `Vec<OwnedDatum>`, bez wyszukiwania po nazwie.

## Sposób użycia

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

  // Jeden bufor per rdzeń; przy trafieniu bezpośrednio ponownie wykorzystywana jest już skompilowana IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Rzeczywisty mechanizm wykonawczy łączy prepare/execute z transakcjami TiKV i katalogiem.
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

## Funkcjonalności

- Parametry i wartości zwracane: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalary, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Przepływ sterowania: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamiczne `EXECUTE ... USING`.
- Obsługa wyjątków: przy wejściu do bloku z `EXCEPTION` tworzony jest ukryty punkt zapisu; po przechwyceniu cofane są wyłącznie operacje zapisu i nowe blokady pesymistyczne wykonane w tym bloku, zmienne lokalne pozostają zachowane, transakcja pozostaje aktywna (nie przechodzi w stan `25P02`), a wypełniane są pola `GET STACKED DIAGNOSTICS`.
- Kontrola transakcji: jedynie wywołanie `CALL procedure()` na najwyższym poziomie, które nie jest atomowe, dopuszcza `COMMIT`/`ROLLBACK`; jawne transakcje, zwykłe funkcje, wyzwalacze i bloki `EXCEPTION` zwracają `2D000`. Kursor `FOR rec IN SELECT` rozciągający się przez `COMMIT` jest materializowany na początku pętli.
- Analiza inline dla `LANGUAGE sql`: `InlineEligibility` sprawdza zmienność, powtarzalność obliczeń, zgodność ze `STRICT`, `SECURITY DEFINER`, ustawienia `SET` na poziomie funkcji oraz cykle rekurencyjnych wywołań.

## Semantyka

- `DECLARE ... CONSTANT` musi posiadać wartość początkową; przypisanie do stałej jest odrzucane w czasie kompilacji; zapisanie `NULL` do zmiennej `NOT NULL` powoduje błąd `22004`.
- `GET CURRENT DIAGNOSTICS` akceptuje wyłącznie `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akceptuje pola wyjątków, a gdy nie ma aktywnej obsługi, rzucany jest błąd `0Z002`.
- `AND` / `OR` realizują skracanie ewaluacji zgodnie z trójwartościową logiką SQL, dlatego `false AND expr` nie oblicza `expr`.
- Przy wejściu do bloku resetowane są sloty zmiennych w nim zadeklarowanych; w bloku `DECLARE` wewnątrz pętli zmienne są puste na początku każdej iteracji.
- Etykieta `END` musi odpowiadać etykiecie bloku lub pętli, w której się znajduje; zagnieżdżone bloki muszą kończyć się średnikiem.
- Funkcja `RETURNS SETOF record` z parametrami `OUT` zwraca wiersze za pomocą `RETURN NEXT;`; funkcja skalarna z parametrami `OUT` zwraca wiersz wyjściowy po dotarciu do końca wykonania.

## Projekt

`PlSqlHost` to trait `!Send` o zerowym narzucie; wywołujący przekazuje go w ramach jednego rdzenia za pomocą dystrybucji statycznej. Interpreter przekazuje do hosta wyłącznie tekst SQL i parametry; wywołania funkcji oraz konwersje typów w wyrażeniach również są realizowane przez hosta, dzięki czemu ta warstwa nie zależy od katalogu ani operacji I/O typów.

`LoweredRoutine` to zamrożony punkt wejściowy po obniżeniu wyniku kompilacji do poziomu `anydb_sql_vm`: przechowuje nazwę procedury oraz blok wejściowy współdzielonej maszyny wirtualnej, a `run` wykonuje ją na wywołującym rdzeniu zgodnie z semantyką wyrażeń PostgreSQL. Reprezentacja kompilowana może być dalej rozwijana, podczas gdy wywołujący opiera się wyłącznie na tej jednej sygnaturze.

Głębokość punktów zapisu `EXCEPTION` jest udostępniana przez `PlSqlHost::savepoint_depth`; gdy głębokość jest większa od zera, `TableStore` opóźnia optymistyczne `kv_flush`, aby zapobiec zablokowaniu lokalnego usuwania trwale zapisanych kluczy.

Bufor funkcji jest indeksowany według OID lub hasha tekstu źródłowego, a lista LRU jest utrzymywana za pomocą inwazyjnej listy połączonej; wyszukiwanie, awansowanie i usuwanie z listy działają w czasie `O(1)`.
