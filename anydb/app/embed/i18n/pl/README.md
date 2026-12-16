# anydb

`anydb` to osadzony silnik (skrzynka) anydb: składa wewnątrz procesu „jeden rdzeń Infra/CDC/GC + N rdzeni roboczych SQL", wywołując bezpośrednio katalog, wykonawcę i klienta TiKV, omijając kodowanie/dekodowanie protokołu PostgreSQL Wire.

Rozwiązuje dwie kategorie problemów:

- Aplikacje lub testy muszą uruchomić prawdziwy wieloorganizacyjny silnik SQL w tym samym procesie, bez ponoszenia narzutu sieciowego lub protokołowego;
- Demon `anydbd` wymaga ponownie używalnej podstawy środowiska wykonawczego: wybór rdzeni, powiązania, rozsyłanie unieważnień między rdzeniami, agregacja rozliczeń oraz łagodne wyłączanie – wszystko to jest scentralizowane w tym miejscu.

## Szybki start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // dodaje 1 rdzeń Infra, łącznie 3 rdzenie
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` posiada pojedynczy slot instancji na wątek. Próba utworzenia duplikatu zwraca `Error::DuplicateInstance`; instancję można ponownie utworzyć po zwolnieniu pierwszej.

## Typy rdzeni

- `AnyDbInstance`: zarządza rdzeniem Infra oraz `worker_core_cnt` rdzeniami roboczymi; odpowiada za wybór rdzeni, uporządkowane rozsyłanie unieważnień CDC, rozliczenia oraz kolejki sterujące.
- `SessionHandle`: osadzony, nieprzesyłalny (`!Send`) uchwyt SQL powiązany z bieżącym reaktorem. Instrukcje są wykonywane w kolejności `anydb_parser -> anydb_plan -> anydb_exec`; tabele wirtualne są syntetyzowane przez `anydb_sysview`, a `EXPLAIN` renderowany przez `anydb_gen`. Obsługuje złączenia wielotabelowe, `WHERE`, agregacje, funkcje okienkowe, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transakcje jawne oraz rozszerzone parametry protokołu.
- `PgOrgAuth`: rozwiązywanie logowania i dopuszczanie połączeń na podstawie `OrgPlane`, kierowanie ruchem w kolejności: TLS SNI, parametr `org`, `user@org` oraz domyślna organizacja, a także egzekwowanie limitów połączeń na poziomach organizacji/bazy danych/roli za pomocą `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementuje `SqlSessionSpi`, umożliwiając `pg/server` bezpośrednie sterowanie nim przez połączenia PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` z `pg/repl`; sloty i znaczniki wodne migawek wykorzystują optymistyczne transakcje Percolator do atomowych operacji porównania i zapisu, a strumień zmian pochodzi z CDC tej samej przestrzeni kluczy.
- `UsageFlushMsg`: fragment rozliczeniowy typu `Copy` wysyłany z rdzeni roboczych do rdzenia Infra za pomocą `hio::chan`.

## Bramki funkcji

Właściwość `pg` włącza pełny łańcuch wykonania SQL, poziom Tier-2, wyszukiwanie pełnotekstowe oraz możliwości partycjonowania, wciągając zależności takie jak `sql/*`, `anydb_fts` i `anydb_partition`; `mariadb`, `oracle` i `valkey` obecnie rejestrują jedynie opisniki swojego odpowiedniego interfejsu `EngineModuleSpi`, bez wciągania stosu SQL.

Gdy potrzebny jest jedynie silnik inny niż PostgreSQL, użyj `--no-default-features --features valkey` (albo `mariadb`, `oracle`): warstwa osadzona eksponuje wówczas wyłącznie konfigurację, opisniki modułów, metryki czasu działania i wycinki rozliczeniowe, podczas gdy typy SQL takie jak `AnyDbInstance` i `EmbedSqlSession` są wykluczone z kompilacji.

## Konfiguracja

`AnyDbConfig` obejmuje keyspace, wybór rdzeni, work_mem, dostrojenie TiKV 9, kompresję gRPC, cache AutoID, TLS, spłukiwanie rozliczeń oraz placeholdery warstwy zimnej. Gdy `pd_endpoint_li` jest puste, używany jest deterministyczny mockowy klastier wewnątrzprocesowy; gdy niepuste, łączy się z PD, rozwiązuje lub tworzy keyspace, wykrywa store'y i ustanawia prawdziwego klienta TiKV.

`tls_mode_explicit` zapisuje, czy tryb został jawnie wskazany przez operatora: tylko tryb wywnioskowany jest podnoszony do `allow`, gdy certyfikaty są dostępne, natomiast jawne `disabled` pozostaje bez zmian. `auto_create_keyspace` kontroluje, czy tworzyć keyspace, gdy jest nieobecny.

Kluczowe ograniczenia:

- `default_org_timeout` jest wyłącznie szablonem na czas tworzenia dla `CREATE ORG`; wartość domyślna `0` oznacza brak limitu. Nie ma twardego globalnego limitu timeoutu w czasie wykonania.
- Timeout sesji jest ustalany jako najmniejsza nienułowa wartość na poziomach org, bazy danych, roli i sesji; `SET ... = 0` lub wartość przekraczająca limit nie mogą nadpisać nienułowego górnego ograniczenia wyższego poziomu.
- Domyślne wartości `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ma domyślnie wartość `None`.

## Semantyka wykonywania instrukcji

- `SimpleQuery` może zawierać wiele instrukcji: `execute_simple` wykonuje je kolejno w granicach wyznaczanych przez parser, zwraca wynik każdej instrukcji i zatrzymuje się po pierwszej porażce. Porażka wewnątrz jawnej transakcji wywołuje cofnięcie bieżącej transakcji i przejście w stan `Failed`. Instrukcje `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` utrzymują głębokość punktu zapisu w bieżącej transakcji; ich użycie poza transakcją zwraca kod `25P01`. Instrukcja `BEGIN ISOLATION LEVEL ...` rozpoczyna transakcję na żądanym poziomie izolacji; write-skew w transakcjach serializowalnych jest odrzucany w momencie zatwierdzania przez walidację predykatów i zwraca kod `40001`.
- Portal oczekujący materializuje i buforuje wszystkie wiersze przy pierwszym wywołaniu `Execute`; kolejne wywołania `Execute` jedynie wycinają przedział na podstawie przesunięcia i nie odtwarzają instrukcji DML. Przekroczenia limitu czasu są sprawdzane przed powiązaniem.
- CTE modyfikujące dane wykonują najpierw `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializują zwrócone wiersze do relacji `VALUES`, a następnie wykonują instrukcję główną; CTE modyfikujące bez klauzuli `RETURNING` nie są obsługiwane. W transakcjach niejawnych cała instrukcja jest zatwierdzana w ramach tej samej transakcji.
- Kursory SQL są materializowane w ramach transakcji za pomocą `DECLARE ... CURSOR FOR`. Instrukcje `FETCH`/`MOVE` obsługują kierunki `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` oraz `BACKWARD`. Instrukcja `CLOSE` zamyka pojedynczy kursor lub wszystkie kursory. Kursory nierezerwowane są zamykane przy zatwierdzeniu lub cofnięciu transakcji. Klauzula `WITH HOLD` zwraca kod `0A000`.
- Znaczniki czasu instrukcji, takie jak `now()` i `current_timestamp`, pozostają spójne dla wszystkich wierszy i wyrażeń w ramach tej samej instrukcji.
- Instrukcje DML bez klauzuli `RETURNING` nadal generują komunikaty `INSERT 0 N`, `UPDATE N` oraz `DELETE N` na podstawie rzeczywistej liczby zmienionych wierszy.
- Klauzula `ON CONFLICT DO UPDATE` nadpisuje wyłącznie kolumny z listy `SET` z wiersza wywołującego konflikt. Zarówno kolumny `EXCLUDED`, jak i kolumny tabeli docelowej mogą uczestniczyć w wyrażeniach. Gdy parametr `anydb.on_conflict_defer_autoid` jest włączony, konflikty klucza głównego i indeksów unikalnych są wykrywane przed przydzieleniem identyfikatora AutoID. Porażka zapisu wywołuje cofnięcie ostatniego przydziału AutoID. Drugie trafienie na ten sam obiekt konfliktu w ramach tej samej instrukcji zwraca kod `21000`. Instrukcje `DO UPDATE`, `DO SELECT` oraz `MERGE` posiadają własne, natywne komunikaty błędów PostgreSQL.

## Możliwości poziomu 2

`SessionHandle` przetwarza zestaw instrukcji rozszerzeń przed wywołaniem planisty:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` oraz `SELECT func()` bez parametrów są kompilowane i wykonywane przez `anydb_plpgsql`. Bieżący host wykonuje jedynie przepływ sterowania, przypisania, `RAISE` oraz wyrażenia. SQL osadzony w ciele funkcji zwraca `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` rejestruje deskryptory dla `anydb_trigger`. Przed i po `INSERT`/`UPDATE`/`DELETE` wyzwalacze na poziomie instrukcji `BEFORE`/`AFTER` uruchamiają się raz na zdarzenie. Prosty i rozszerzony protokół zapytań współdzielą tę samą ścieżkę wyzwalacza. Wyzwalacze na poziomie wiersza oraz tablicy przejściowej nadal wymagają potoku wierszy wykonawcy.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` tworzy katalog `anydb_partition`. `partition_for(table, key)` zwraca pasującą partycję fizyczną.
- `to_tsvector(...) @@ to_tsquery(...)` jest oceniane bezpośrednio przez `anydb_fts`. Parametry są dzielone według przecinków na najwyższym poziomie. Przecinki wewnątrz ciągów znaków nie są dzielone. `LISTEN`/`UNLISTEN`/`NOTIFY` są przekazywane przez tabelę nasłuchiwania sesji silnika. `take_notification_li()` pobiera i dostarcza powiadomienia. `NOTIFY` jest dostarczane wyłącznie przy zatwierdzeniu transakcji. Oczekujące elementy są odrzucane przy wycofaniu transakcji lub błędzie instrukcji. `rls_visible(table, cmd, ...)` określa widoczność wierszy za pomocą `RlsPolicy`/`RlsPlan`.

## Topologia i wyłączanie

`new()` wybiera rdzeń za pomocą `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Gdy `pin_cpu_li` nie jest pusty, używany jest `Placement::PinList`. Jeśli powiązanie z procesorem zostanie odrzucone w ograniczonym kontenerze, wybrany rdzeń jest zachowywany, a logowane jest jedno jawne ostrzeżenie.

`run_topology()` używa `hio::run_each` do uruchomienia faktycznych `N + 1` powiązanych wątków. Każdy wątek wewnętrznie wywołuje `pin_verify`. Rdzeń Infra zbiera `CoreState` ze wszystkich rdzeni roboczych, przekazuje punkty końcowe odbioru wyodrębnione z `ChangeWatcher` do odpowiednich rdzeni roboczych, finalizuje wycinki rozliczeniowe i przesuwa bezpieczne punkty GC w rzeczywistym klastrze. Każdy rdzeń roboczy buduje własny silnik i uruchamia pętlę pracy dostarczoną przez wywołującego.

Rdzeń Infra jest wyłącznym właścicielem potoku CDC uporządkowanego katalogu, koordynacji GC oraz finalizacji rozliczeń. Rdzenie robocze nie współdzielą zapisywalnego stanu biznesowego. `CdcPipeline` przekształca zatwierdzone zmiany w zwarte wpisy `InvalidationKey`. `ChangeWatcher` dostarcza je w kolejności zatwierdzeń do mechanizmów unieważniania katalogu, organizacji, AutoID i partycji każdego rdzenia roboczego. Gdy kolejka pierścieniowa rdzenia roboczego jest pełna, aktualizacje są łączone w jedno pełne unieważnienie i dostarczane po odzyskaniu, bez cichej utraty danych. Osadzony jednowątkowy moduł montujący oraz `run_topology` współdzielą te same punkty końcowe `ChangeWatcher`.

Slot singleton to atomarna flaga na poziomie procesu. Druga instancja w tym samym procesie zwraca `Error::DuplicateInstance`. Flaga jest zwalniana po zniszczeniu pierwszej instancji. `shutdown()` przestaje przyjmować zadania i zwalnia flagę. Nie powstają żadne pozostałe descriptory.
