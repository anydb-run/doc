# anydb_ddl

Warstwa online'owych operacji DDL i odświeżania widoków zmaterializowanych w anydb.

`DdlJob` jest rozproszony według `hash64(org_id)` na wiele fragmentów w `SYS_DDL_JOB`. Operacje `CREATE`, `ALTER` i `DROP` różnych organizacji korzystają z osobnych kluczy — bez globalnych blokad i gorących wierszy.

`TRUNCATE` i `DROP TABLE` w ramach jednej transakcji katalogowej wymieniają jedynie fizyczny numer tabeli lub zakres, usuwają opis tabeli i dodają stare przedziały wierszy oraz wszystkie przedziały indeksów do kolejki GC. Usunięcie przedziałów jest inicjowane przez `GcCoordinator` każdego Keyspace: `unsafe_destroy_range` jest wywoływane dopiero, gdy zarówno punkt bezpieczeństwa GC w PD API v2, jak i punkt bezpieczeństwa usługi przekroczą `drop_ts`, dzięki czemu czas wykonania po stronie klienta nie zależy od rozmiaru tabeli.

`CREATE INDEX` przebiega w czterech fazach: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. W fazie `WriteOnly` nowe zapisy zaczynają utrzymywać indeks; w fazie `WriteReorg` istniejące wiersze są uzupełniane w ramach transakcji o ograniczonym zakresie. Tylko faza `Public` jest widoczna dla optymalizatora, a postęp każdej fazy jest zapisywany w `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <stała>` aktualizuje jedynie `ColumnMeta::default_val` i zwiększa `table_version`; odczytujący uzupełniają kolumnę wartością domyślną bez skanowania. Zmienne wartości domyślne, takie jak `random()` czy sekwencje, są realizowane przez uzupełnianie w ograniczonych partiach.

`ALTER TABLE` przepisuje jedynie opis katalogu i mapowanie OID; zmiana fizycznego numeru tabeli lub zakresu jest zabroniona. Zmiana fizycznej tożsamości wymaga użycia `TRUNCATE`.

Tabele w trybie A współdzielące Region korzystają z `StaleRead(target_ts)` wraz z transakcyjnym zapisywaniem różnic, bez zamrażania Regionu. Flashback na poziomie Regionu jest wywoływany wyłącznie dla dedykowanej fizycznej tabeli, po autoryzacji administratora i gdy `target_ts >= gc_safe_point`.

Widoki zmaterializowane obsługują atomową wymianę tabel podczas pełnego odświeżania oraz współbieżne odświeżanie oparte na połączeniu zewnętrznym według klucza unikalnego. Współbieżne odświeżanie odczytuje migawki obu stron w partiach według klucza unikalnego i zatwierdza minimalne różnice w transakcjach o ograniczonym zakresie, bez wczytywania całej migawki do pamięci. Utrzymanie przyrostowe przez CDC akceptuje wyłącznie zapytania, które można utrzymywać algebraicznie, i wykorzystuje pojedynczy najem `SYS_IVM_LEASE` do ograniczenia odświeżania na wielu węzłach.

Wszystkie operacje zapisu do katalogu są zatwierdzane w tej samej transakcji co ich `commit_ts`; zmiany struktury i operacje DML obserwowane przez CDC są uporządkowane ściśle według kolejności zatwierdzenia.

## Użycie

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // Operacje DDL tej samej organizacji są wykonywane szeregowo; pozostałe fragmenty nie są dotknięte.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfejsy

### Kolejki fragmentów

- `DdlQueue::new`, `shard_of`: rozkładają zadania według organizacji na stałe fragmenty.
- `DdlQueue::submit`, `next`, `pending`, `complete`: zapisują, odczytują i usuwają zadania wewnątrz fragmentu.
- `DdlQueue::try_lease`: wynajmują pojedynczy fragment; różne fragmenty mogą być wynajmowane jednocześnie.

### Przebudowa i odzyskiwanie tabel

- `DdlExecutor::truncate_table`: w trybie B przydziela nowy fizyczny numer tabeli, w trybie A aktualizuje zakres i zwraca zadania GC dla starych przedziałów.
- `DdlExecutor::drop_table`: usuwa opis tabeli i mapowanie OID oraz rejestruje wszystkie przedziały.
- `DdlExecutor::alter_table`: zwiększa wersję tabeli i atomowo przepisuje jej opis oraz mapowanie OID; zmiana fizycznej tożsamości jest odrzucana.
- `DdlExecutor::create_index`: tworzy indeks online i zwraca ostateczny opis, liczbę uzupełnionych wierszy, `job_id` oraz fragment; w przypadku niepowodzenia zadanie jest oznaczane jako `Failed`, a zatwierdzone etapy można na tej podstawie wznowić.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: podczas zatwierdzania operacji `DROP` lub `TRUNCATE` zerują logiczną liczbę bajtów dla danej tabeli, dzięki czemu system rozliczeniowy nie musi czekać na wyrównanie różnic.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: usuwają przedziały dopiero po przekroczeniu `drop_ts` przez punkt bezpieczeństwa.
- `GcQueue::acquire_lease`: uzyskują lub przedłużają najem poprzez porównanie i zapis wierszy katalogowych; w przypadku współbieżnej rywalizacji sukces odnosi tylko jeden rdzeń, a wygasłe najmy są ograniczane przez wyższy `lease_epoch`.
- `prefix_next`, `table_range`: górne granice przedziałów bez przepełnienia; gdy wynosi `i64::MAX`, przedział kończy się na `b'u'`.

### Kolumny i odzyskiwanie

- `DdlExecutor::add_column`: stałe wartości domyślne są zapisywane bezpośrednio w katalogu; zmienne wartości domyślne zwracają `BackfillJob`.
- `DdlExecutor::run_backfill`: dzieli zadania skanowania na podstawie lokalnej pamięci podręcznej Regionu i przepisuje istniejące wiersze w partiach. Żądania zawierają flagę `not_fill_cache` oraz źródło `internal_ddl`; w przypadku konfliktów zapisu partia jest zmniejszana i operacja jest ponawiana, a między iteracjami wątek oddaje kontrolę planerowi. Całość jest ograniczona przez `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: skanuje za pomocą `StaleRead` i zapisuje różnice; wiersze oraz wszystkie indeksy drugorzędne są przywracane w tej samej transakcji, bez zamrażania Regionu.
- `DdlExecutor::flashback_isolated`: po sprawdzeniu autoryzacji administratora i punktu bezpieczeństwa wywołuje `RegionFlashbackHook`.
- `load_table`: odczytuje najnowszy opis tabeli na podstawie klucza obiektu katalogowego.

### Widoki zmaterializowane i utrzymanie przyrostowe

- `MatView`: identyfikator widoku, nazwa, widoczna fizyczna tabela, monotonicznie rosnąca algebra odświeżania, informacja o wypełnieniu oraz lista kandydujących indeksów unikalnych; `MatView::new` tworzy widok wypełniony, a `MatView::new_without_data` — niewypełniony.
- `UniqueIndex`, `UniqueIndexSpec`: opis indeksu unikalnego wymagany do współbieżnego odświeżania; do dopasowywania różnic można wykorzystać jedynie ważne, nieczęściowe, nieopóźnione i niebędące wyrażeniami proste indeksy unikalne oparte na kolumnach.
- `validate_concurrent`: odrzuca współbieżne odświeżanie dla niewypełnionych widoków lub widoków bez odpowiedniego indeksu unikalnego i zwraca `55000`.
- `refresh_full`: atomowo wymienia `phys_table_id`, przekazuje przedziały starej tabeli do opóźnionego odzyskiwania przez `DestroyHost` i zwiększa algebrę odświeżania.
- `refresh_concurrently`: odczytuje stare i nowe migawki w stronach według unikalnego klucza i zatwierdza minimalną różnicę w ramach ograniczonej transakcji; `begin_refresh` najpierw rezerwuje barierę odświeżania powiązaną z widokiem, a drugie równoległe odświeżanie natychmiast otrzymuje `RefreshEpochChanged`; w przypadku awarii w trakcie przetwarzania bariera jest zwalniana, a widok oznaczany jako wymagający pełnego przeładowania, aby zapobiec pozostawieniu widocznej tabeli w nieoznakowanym stanie częściowego odświeżenia.
- `MatViewHost`: rola hosta odpowiedzialna za zamianę tabeli, współdzielony znacznik czasu odczytu, skanowanie migawek w stronach, stosowanie różnic w pojedynczej transakcji, rezerwację bariery odświeżania oraz jej zwalnianie w razie błędu; stosowanie różnic wymaga weryfikacji `expected_phys_table_id` i `expected_refresh_epoch`.
- `ViewShape`, `action_for`: określają, czy zapytanie można utrzymywać przyrostowo; filtrowanie i projekcja dla pojedynczej tabeli, ograniczone połączenie wewnętrzne klucza głównego z kluczem obcym oraz `COUNT`/`SUM`/`AVG` generują `Delta`, a w pozostałych przypadkach następuje powrót do pełnego odświeżenia.
- `ivm_lease_key`: dzierżawa utrzymania przyrostowego znajduje się w `SYS_IVM_LEASE`, a klucz składa się z organizacji, bazy danych i widoku.
- `acquire`, `renew`, `mark_applied`, `release`: utrzymują dzierżawę za pomocą operacji porównania i zapisu; `acquire` odrzuca strażnika o zerowym właścicielu (zwraca `22023`), wygasłą dzierżawę przejmują operacje o wyższym epoch, a poprzedni piszący zostaje zablokowany przez barierę przy następnym zapisie.
