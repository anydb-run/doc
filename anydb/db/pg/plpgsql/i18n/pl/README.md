# anydb_plpgsql

Kompilator, interpreter i silnik subtransakcji obsługi wyjątków PL/pgSQL dla PostgreSQL 19.

Kompiluje instrukcje `CREATE FUNCTION`, `CREATE PROCEDURE` oraz anonimowe bloki `DO` do indeksowanego IR, który jest wykonywany na właściwym reaktorze `hio`; sloty zmiennych są numerowane w czasie kompilacji i odczytywane bezpośrednio po indeksie za pośrednictwem `Vec<OwnedDatum>` w czasie uruchomienia, bez wyszukiwania po nazwie.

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

  // Jedna pamięć podręczna na rdzeń; przy trafieniu skompilowany IR jest ponownie wykorzystywany bezpośrednio.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Prawdziwy wykonawca łączy prepare/execute z transakcjami TiKV i katalogiem.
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
- Wyjątki: wejście do bloku z klauzulą `EXCEPTION` wypycha niejawny punkt kontrolny; po przechwyceniu wyjątku wycofywane są wyłącznie operacje zapisu i nowe zamki pesymistyczne utworzone w tym bloku, zmienne lokalne są zachowywane, transakcja pozostaje użyteczna (bez wejścia w stan `25P02`), a `GET STACKED DIAGNOSTICS` jest wypełniony.
- Sterowanie transakcjami: wyłącznie nieatomowe wywołanie `CALL procedure()` na najwyższym poziomie dopuszcza `COMMIT`/`ROLLBACK`; jawne transakcje, zwykłe funkcje, triggery oraz bloki `EXCEPTION` zwracają kod `2D000`. Kursor `FOR rec IN SELECT` obejmujący instrukcję `COMMIT` jest materializowany w momencie rozpoczęcia pętli.
- Analiza inline dla `LANGUAGE sql`: `InlineEligibility` sprawdza zmienność, powtarzalność ewaluacji, zgodność z `STRICT`, `SECURITY DEFINER`, atrybut `SET` na poziomie funkcji oraz cykle wywołań rekursywnych.

## Semantyka

- `DECLARE ... CONSTANT` musi mieć wartość początkową; przypisanie do stałej jest odrzucane w czasie kompilacji; zapis `NULL` do zmiennej `NOT NULL` wywołuje kod `22004`.
- `GET CURRENT DIAGNOSTICS` akceptuje wyłącznie `ROW_COUNT`; `GET STACKED DIAGNOSTICS` akceptuje pola wyjątku i wywołuje kod `0Z002`, gdy nie ma aktywnego programu obsługi wyjątków.
- Operatory `AND` / `OR` działają z krótkim obcięciem (short-circuit) zgodnie z trzywartościową logiką SQL, więc `false AND expr` nie ewaluuje `expr`.
- Wejście do bloku resetuje zadeklarowane przez niego pola; blok `DECLARE` wewnątrz pętli rozpoczyna każdą iterację od pustych zmiennych.
- Etykieta `END` musi odpowiadać etykiecie bloku lub pętli; zagnieżdżone bloki muszą kończyć się średnikiem.
- Funkcja `RETURNS SETOF record` z parametrami `OUT` zwraca wiersze za pomocą `RETURN NEXT;`; funkcja skalarowa z parametrami `OUT` zwraca wiersz wyjściowy, gdy wykonanie osiągnie koniec.

## Projekt

`PlSqlHost` to cecha (trait) `!Send` o zerowym narzucie; wywołujący przekazują ją przez statyczne rozdzielanie w obrębie pojedynczego rdzenia. Interprikator przekazuje hostowi wyłącznie tekst SQL i parametry, a wywołania funkcji oraz konwersje typów w wyrażeniach również odbywają się przez hosta, więc ta warstwa nie zależy od katalogów ani I/O typów.

`LoweredRoutine` to zamrożony punkt wejścia po obniżeniu skompilowanego wyniku do `anydb_sql_vm`: przechowuje nazwę rutyny oraz blok wejściowy współdzielonej maszyny wirtualnej, a `run` wykonuje się na rdzeniu wywołującym z semantyką wyrażeń PostgreSQL. Przedstawienie kompilacyjne może dalej ewoluować, podczas gdy wywołujący polegają wyłącznie na tym jednym sygnaturze.

Głębokość savepoint dla `EXCEPTION` jest udostępniana przez `PlSqlHost::savepoint_depth`; gdy głębokość jest większa od zera, `TableStore` odracza optymistyczne `kv_flush`, aby nie utrudnić lokalnego pobierania już utrwalonych kluczy.

Bufor funkcji jest indeksowany po OID lub haš tekstu źródłowego i utrzymuje listę LRU za pomocą listy intruzywnej; odczyty, promowanie i ewikcja są wszystkie `O(1)`.
