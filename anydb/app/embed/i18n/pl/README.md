# anydb

`anydb` to wbudowany crate silnika anydb: wewnątrz procesu składa „jeden rdzeń Infra/CDC/GC + N rdzeni roboczych SQL", bezpośrednio wywołuje katalog, wykonawcę i klienata TiKV, omijając kodowanie/dekodowanie PostgreSQL Wire.

Rozwiązuje dwie kategorie problemów:

- Aplikacja lub test wymaga uruchomienia rzeczywistego wielodzierżawczego silnika SQL w tym samym procesie, bez kosztu sieciowego ani protokółowego;
- Demon `anydbd` wymaga ponownie używalnej bazy runtime: wybór rdzeni, wiązanie, propagowanie wygaszania między rdzeniami, agregowanie rozliczeń oraz eleganckie wyłączenie są tu scentralizowane.

## Szybki start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // dodanie 1 rdzenia Infra, łącznie 3 rdzenie
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` – na każdy wątek przypisany jest tylko jeden slot instancji. Powtórne utworzenie zwróci `Error::DuplicateInstance`; nowa instancja może być utworzona dopiero po zwolnieniu pierwszej.

## Typy rdzeni

- `AnyDbInstance`: posiada rdzeń Infra oraz `worker_core_cnt` rdzeni roboczych; odpowiada za wybór rdzeni, uporządkowaną propagację wygaszania CDC, rozliczenia oraz kolejkę sterującą.
- `SessionHandle`: wbudowany uchwyt SQL typu `!Send`, powiązany z bieżącym Reaktorem. Wyrażenia są wykonywane przez `anydb_parser -> anydb_plan -> anydb_exec`; tabele wirtualne są syntezowane przez `anydb_sysview`, a `EXPLAIN` renderowany przez `anydb_gen`. Obsługiwane są JOIN wielu tabel, `WHERE`, agregacje, funkcje okienkowe, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, jawne transakcje oraz parametry rozszerzonego protokołu.
- `PgOrgAuth`: analiza logowania i dopuszczenie połączeń oparta na `OrgPlane`; routing wg kolejności TLS SNI, parametru `org`, `user@org`, a następnie domyślnego najemcy, z egzekwowaniem limitów połączeń na poziomie najemcy/bazy/roli przez `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementuje `SqlSessionSpi`, umożliwiając bezpośrednie sterowanie połączeniem przez `pg/server` po PG Wire.
- `EmbedReplBackend`: implementuje `ReplBackend` z `pg/repl`; sloty i linie wodne kopia zapasowych realizują atomowe porównanie i ustawienie (CAS) za pomocą optymistycznych transakcji Percolator, a strumień zmian pochodzi z CDC tej samej przestrzeni kluczów.
- `UsageFlushMsg`: kopia rozliczeniowa `Copy` wysyłana z rdzeni roboczych do rdzenia Infra przez `hio::chan`.

## Przełączniki funkcji

Funkcja `pg` włącza pełny łańcuch wykonania SQL, Tier-2, wyszukiwanie pełnotekstowe i partycjonowanie, a także wprowadza zależności takie jak `sql/*`, `anydb_fts` i `anydb_partition`; `mariadb`, `oracle` i `valkey` na razie rejestrują jedynie własne deskryptory `EngineModuleSpi` i nie wprowadzają stosu SQL.

Gdy wymagany jest wyłącznie silnik inny niż PostgreSQL, użyj `--no-default-features --features valkey` (albo `mariadb`, `oracle`): w tym wariancie warstwa wbudowana ujawnia jedynie konfigurację, deskryptory modułów, metryki runtime i kopie rozliczeniowe, natomiast typy SQL takie jak `AnyDbInstance` i `EmbedSqlSession` nie zostaną skompilowane.

## Konfiguracja

`AnyDbConfig` obejmuje przestrzenie kluczów, wybór rdzeni, pamięć roboczą, tunowanie TiKV 9, kompresję gRPC, pamięć podręczną AutoID, TLS, wypłukiwanie rozliczeń oraz placeholder magazynu zimnego. Gdy `pd_endpoint_li` jest puste, używany jest deterministyczny symulowany klastr w procesie; gdy niepuste, nawiązywane jest połączenie z PD, parsowana lub tworzona jest przestrzeń kluczów, wykrywane są węzły magazynowe i budowany jest rzeczywisty klient TiKV.

`tls_mode_explicit` służy do oznaczenia, czy tryb został jawnie wskazany przez operatora: gdy certyfikat jest dostępny, jedynie wywnioskowany tryb zostanie podniesiony do `allow`, a jawnie wskazane `disabled` pozostanie bez zmian. `auto_create_keyspace` kontroluje, czy przestrzeń kluczów ma być automatowo tworzona, gdy jej brakuje.

Ograniczenia kluczy:

- `default_org_timeout` służy wyłącznie jako szablon podczas tworzenia przez `CREATE ORG`; domyślna wartość `0` oznacza brak ograniczenia. W runtime nie istnieje sztywny globalny limit timeoutu.
- Timeout sesji jest określany przez najmniejsze niezerową wartość na poziomach organizacji, bazy danych, roli i sesji; `SET ... = 0` lub nadmiernie duża wartość nie może nadpisać niezerowego limitu z wyższego poziomu.
- Wartości domyślne `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` domyślnie ma wartość `None`.

## Semantyka wykonywania instrukcji

- `SimpleQuery` może zawierać wiele wyrażeń: `execute_simple` wykonuje je pojedynczo zgodnie z granicami podanymi przez parser, zwraca wynik każdego wyrażenia i zatrzymuje się przy pierwszym niepowodzeniu. Niepowodzenie wewnątrz jawnej transakcji powoduje cofnięcie bieżącej transakcji i przejście w stan `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` utrzymuje głębokość punktów zapasowych w ramach bieżącej transakcji; użycie ich poza transakcją zwróci `25P01`. `BEGIN ISOLATION LEVEL ...` rozpoczyna transakcję z żądanym poziomem izolacji; rozbieżność zapisów w transakcji serializowalnej jest odrzucona podczas commitu przez weryfikację predykatu i zwraca `40001`.
- Portal oczekujący materializuje i buforuje wszystkie wiersze przy pierwszym `Execute`; kolejne wywołania `Execute` jedynie wycinają wynik według przesunięcia, nie odtwarzając DML. Timeout jest sprawdzany przed związaniem.
- CTE modyfikujące dane najpierw wykonuje `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializuje zwrócone wiersze jako relację `VALUES`, a następnie wykonuje wyrażenie główne; CTE modyfikujące bez `RETURNING` nie jest obsługiwane. W transakcji implicit całość jest commitowana w jednej transakcji.
- Kursory SQL są materializowane wewnątrz transakcji za pomocą `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` obsługuje `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` oraz `BACKWARD`. `CLOSE` zamyka pojedynczy kursor lub wszystkie kursory. Kursory nieutrwalane są zamykane przy zatwierdzaniu lub cofnięciu. `WITH HOLD` zwraca `0A000`.
- Znaczniki czasu polecenia (np. `now()` i `current_timestamp`) pozostają spójne we wszystkich wierszach i wyrażeniach w ramach tego samego polecenia.
- Polecenia DML bez `RETURNING` nadal generują `INSERT 0 N`, `UPDATE N` i `DELETE N` na podstawie faktycznej liczby dotkniętych wierszy.
- `ON CONFLICT DO UPDATE` nadpisuje wyłącznie kolumny w klauzuli `SET` wartościami z wiersza konfliktowego. Zarówno `EXCLUDED`, jak i kolumny tabeli docelowej mogą brać udział w obliczeniach wyrażeń. Po włączeniu `anydb.on_conflict_defer_autoid` najpierw wykrywane są kolizje kluczy podstawowych i indeksów unikalnych, a następnie przydzielany jest AutoID. Nieudane zapisanie wywołuje cofnięcie ostatniego przydziału AutoID. Drugi konflikt z tym samym celem w ramach tej samej komendy zwraca `21000`. `DO UPDATE`, `DO SELECT` i `MERGE` zawierają natywne komunikaty błędów PostgreSQL.

## Funkcjonalności drugiego poziomu

`SessionHandle` przetwarza zestaw rozszerzonych poleceń przed planistą:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` oraz `SELECT func()` bez argumentów są kompilowane i wykonywane przez `anydb_plpgsql`. Bieżący host obsługuje wyłącznie sterowanie przepływem, przypisania, `RAISE` oraz wyrażenia. SQL osadzone w ciele funkcji zwracają `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` rejestrują deskryptor w `anydb_trigger`. Przed i po `INSERT`/`UPDATE`/`DELETE` wyzwalacze na poziomie polecenia `BEFORE`/`AFTER` aktywują się raz na zdarzenie. Prostego i rozszerzonego protokołu zapytań wspólnie obsługiwana jest ta sama ścieżka wyzwalaczy. Wyzwalacze na poziomie wiersza oraz wyzwalacze tabel przejściowych wymagają nadal wsparcia potoku wierszy w wykonawcy.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` tworzy katalog `anydb_partition`. `partition_for(table, key)` zwraca odpowiadającą partycję fizyczną.
- `to_tsvector(...) @@ to_tsquery(...)` jest bezpośrednio obliczane przez `anydb_fts`. Parametry są rozdzielane po przecinkach najwyższego poziomu; przecinki wewnątrz łańcuchów nie rozdzielają argumentów. `LISTEN`/`UNLISTEN`/`NOTIFY` są rozsyłane przez tablicę nasłuchiwania sesji silnika. `take_notification_li()` pobiera i dostarcza powiadomienie. `NOTIFY` jest dostarczane wyłącznie przy zatwierdzeniu transakcji. Cofnięcie lub niepowodzenie polecenia powoduje porzucenie oczekujących elementów. `rls_visible(table, cmd, ...)` wykorzystuje `RlsPolicy`/`RlsPlan` do określania widoczności wierszy.

## Topologia i wygaszanie

`new()` wybiera rdzenie za pomocą `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Gdy `pin_cpu_li` nie jest pusty, stosowane jest `Placement::PinList`. Jeśli przypisanie do CPU zostanie odrzucone w ograniczonym kontenerze, zachowane zostają wybrane rdzenie, a w logu rejestrowane jest wyraźne ostrzeżenie.

`run_topology()` uruchamia faktyczne `N + 1` przypiętych wątków za pomocą `hio::run_each`. Wewnątrz każdego wątku wywoływane jest `pin_verify`. Rdzeń Infra zbiera `CoreState` ze wszystkich rdzeni roboczych, przekazuje końcówki odbiorcze wyodrębnione przez `ChangeWatcher` odpowiadającym rdzeniom roboczym, finalizuje wycinki rozliczeniowe oraz przesuwa punkty bezpieczne GC w rzeczywistym klastrze. Każdy rdzeń roboczy buduje własny silnik i uruchamia pętlę roboczą dostarczoną przez wywołującego.

Rdzeń Infra ma wyłączny dostęp do uporządkowanego potoku CDC katalogu, koordynacji GC oraz rozliczania. Między rdzeniami roboczymi nie jest współdzielony żaden zapisywany stan biznesowy. `CdcPipeline` projekuje zatwierdzone zmiany na kompaktowe wpisy `InvalidationKey`. `ChangeWatcher` dystrybuje wpisy w kolejności zatwierdzeń do procesorów nieaktualizacji katalogu, organizacji, AutoID oraz partycji w każdym rdzeniu roboczym. Gdy kolejka pierścieniowa danego rdzenia roboczego się zapełni, aktualizacje są łączone w jedno powiadomienie o pełnej nieaktualizacji i dostarczane po odzyskaniu, bez cichego utracenia. Osadzona jednowątkowa implementacja współdzieli ten sam punkt końcowy `ChangeWatcher` co `run_topology`.

Slot pojedynczego wystąpienia jest atomową flagą poziomu procesu. Stworzenie drugiego wystąpienia w tym samym procesie zwraca `Error::DuplicateInstance`. Po zwolnieniu pierwszego wystąpienia flaga jest automatycznie uwalniana. `shutdown()` przestaje przyjmować zadania i zwalnia tę flagę, nie pozostawiając żadnych pozostałych uchwytów.
