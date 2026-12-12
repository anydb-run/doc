# anydb

`anydb` to crate wbudowanego silnika anydb: wewnątrz procesu składa „jeden rdzeń Infra/CDC/GC + N rdzeni roboczych SQL", wywołuje bezpośrednio katalog, wykonawcę i klienta TiKV, omijając kodowanie/dekodowanie PostgreSQL Wire.

Rozwiązuje dwa rodzaje problemów:

- aplikacja lub test musi uruchomić w tym samym procesie rzeczywisty wielodostępny silnik SQL, bez narzutu sieciowego i protokołowego;
- daemon `anydbd` potrzebuje ponownie wykorzystywalnej podstawy czasu wykonania: wybór rdzenia, przypisanie, międzyrdzeniowe rozgłaszanie wyłączenia, agregowanie rozliczeń i eleganckie wyłączenie są tu scentralizowane.

## Szybki start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // dodaje jeszcze 1 rdzeń Infra, łącznie 3 rdzenie
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ma w bieżącym wątku tylko jedno gniazdo instancji. Powtórne utworzenie zwróci `Error::DuplicateInstance`; po zniszczeniu pierwszej instancji można utworzyć nową.

## Główne typy

- `AnyDbInstance`: posiada rdzeń Infra i `worker_core_cnt` rdzeni roboczych; odpowiada za wybór rdzenia, uporządkowane rozgłaszanie wyłączenia CDC,
- `SessionHandle`: wbudowany uchwyt SQL typu `!Send`, powiązany z bieżącym reaktorem. Instrukcje są wykonywane w kolejności `anydb_parser -> anydb_plan -> anydb_exec`; wirtualne tablice są syntezowane przez `anydb_sysview`, a `EXPLAIN` jest renderowane przez `anydb_gen`; obsłużone są JOIN wielu tabel, `WHERE`, agregacja, funkcje okienkowe, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, jawne transakcje oraz parametry protokołu rozszerzonego.
- `PgTenantAuth`: analiza logowania i kontrola dostępu do połączeń oparta na `TenantPlane`; routing odbywa się w kolejności: TLS SNI, parametr `tenant`, `user@tenant`, domyślny tenant, a limity liczby połączeń na trzech poziomach (tenant/baza/rola) są egzekwowane przez `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementacja `SqlSessionSpi`, umożliwiająca `pg/server` bezpośrednie sterowanie połączeniem PG Wire.
- `EmbedReplBackend`: implementacja `ReplBackend` z `pg/repl`; pozycja slotu i poziom migawki są aktualizowane atomowo metodą compare-and-put w ramach optymistycznych transakcji Percolator, a strumień zmian pochodzi z CDC tego samego keyspace.
- `UsageFlushMsg`: fragment rozliczenia operacji `Copy`, przesyłany z rdzenia roboczego do rdzenia Infra za pomocą `hio::chan`.

## Kontrola dostępności funkcji

Funkcja `pg` włącza pełny łańcuch wykonania SQL, Tier-2, wyszukiwanie pełnotekstowe oraz możliwości partycjonowania i pociąga za sobą zależności takie jak `sql/*`, `anydb_fts`, `anydb_partition`; `mariadb`, `oracle` i `valkey` na razie rejestrują jedynie własne deskryptory `EngineModuleSpi`, nie wprowadzając stosu SQL.

Jeśli wymagane są wyłącznie silniki inne niż PostgreSQL, można użyć `--no-default-features --features valkey` (lub `mariadb`, `oracle`): warstwa osadzona udostępnia jedynie konfigurację, opisy modułów, metryki czasu wykonania i fragmenty rozliczeń; typy SQL, takie jak `AnyDbInstance` czy `EmbedSqlSession`, nie są włączane do kompilacji.

## Konfiguracja

`AnyDbConfig` obejmuje keyspace, wybór rdzenia, work_mem, optymalizacje TiKV 9, kompresję gRPC, pamięć podręczną AutoID, TLS, zapisywanie danych rozliczeń oraz miejsce na zimną warstwę. Jeśli `pd_endpoint_li` jest puste, używany jest deterministyczny mock klastra wewnątrz procesu; gdy jest niepuste, nawiązywane jest połączenie z PD, analizowane lub tworzone keyspace, wykrywany store oraz ustanawiany rzeczywisty klient TiKV.

`tls_mode_explicit` odnotowuje, czy tryb został jawnie podany przez operatora: tylko tryb wywnioskowany zostanie podniesiony do `allow`, gdy certyfikaty są kompletne; jawne `disabled` pozostaje bez zmian. `auto_create_keyspace` steruje, czy keyspace ma zostać utworzony w przypadku jego braku.

Kluczowe ograniczenia:

- `default_tenant_timeout` jest jedynie szablonem na czas tworzenia w `CREATE TENANT`; domyślna wartość `0` oznacza brak ograniczenia; w czasie wykonania nie obowiązuje żaden globalny, sztywny limit czasu.
- Limit czasu sesji jest ustalany jako najmniejsza niezerowa wartość spośród czterech poziomów (tenant, baza danych, rola, sesja); `SET ... = 0` ani nadmiernie duża wartość nie pozwalają przekroczyć niezerowego limitu na wyższym poziomie.
- Domyślne wartości `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` domyślnie ma wartość `None`.

## Semantyka wykonania instrukcji

- Jedna instrukcja `SimpleQuery` może zawierać wiele poleceń: `execute_simple` wykonuje je pojedynczo, zgodnie z granicami poleceń określonymi przez parser, zwracając wynik każdego polecenia i zatrzymując się przy pierwszym błędzie. Błąd w ramach jawnej transakcji powoduje wycofanie bieżącej transakcji i przejście do stanu `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` utrzymują głębokość punktów zapisu w ramach bieżącej transakcji; użycie poza transakcją zwraca `25P01`. `BEGIN ISOLATION LEVEL ...` rozpoczyna transakcję z żądanym poziomem izolacji; w transakcjach serializacyjnych write skew jest odrzucane podczas zatwierdzania przez weryfikację predykatów i zwracany jest kod `40001`.
- Zwieszony Portal podczas pierwszego wywołania `Execute` materializuje wszystkie wiersze i buforuje je; kolejne wywołania `Execute` pobierają jedynie wycinki według przesunięcia i nie ponawiają operacji DML. Przekroczenie czasu jest sprawdzane przed powiązaniem.
- CTE modyfikujące dane: najpierw wykonuje się `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, zwrócone wiersze są materializowane jako relacja `VALUES`, a następnie wykonywana jest główna instrukcja; CTE modyfikujące bez `RETURNING` nie są obsługiwane. W transakcji niejawnej cała instrukcja jest zatwierdzana w ramach tej samej transakcji.
- Kursor SQL jest materializowany w ramach transakcji za pomocą `DECLARE ... CURSOR FOR`; polecenia `FETCH`/`MOVE` obsługują `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` i `BACKWARD`; `CLOSE` zamyka pojedynczy lub wszystkie kursory. Po zatwierdzeniu lub wycofaniu transakcji zamykane są kursory nieposiadane, a `WITH HOLD` zwraca `0A000`.
- Czas zwracany przez `now()`, `current_timestamp` i podobne wyrażenia jest spójny dla wszystkich wierszy i wyrażeń w tej samej instrukcji.
- Instrukcje DML bez `RETURNING` nadal generują komunikaty `INSERT 0 N`, `UPDATE N` i `DELETE N` zgodnie z rzeczywistą liczbą dotkniętych wierszy.
- Instrukcja `ON CONFLICT DO UPDATE` na podstawie wiersza konfliktu aktualizuje wyłącznie kolumny z `SET`; w wyrażeniu mogą jednocześnie uczestniczyć kolumny z `EXCLUDED` oraz tabeli docelowej. Po włączeniu `anydb.on_conflict_defer_autoid` najpierw wykrywane są konflikty kluczy głównych i unikalnych indeksów, a następnie przydzielany jest AutoID; niepowodzenie zapisu powoduje wycofanie ostatniego przydziału. Drugie trafienie w ten sam cel konfliktu w ramach tej samej komendy zwraca `21000`, a `DO UPDATE`, `DO SELECT` i `MERGE` zawierają własne oryginalne komunikaty PostgreSQL.

## Możliwości poziomu Tier-2

`SessionHandle` przetwarza przed planerem zestaw rozszerzonych instrukcji:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` oraz `SELECT func()` bez parametrów są kompilowane i wykonywane przez `anydb_plpgsql`. Bieżący host wykonuje jedynie przepływ sterowania, przypisania, `RAISE` i wyrażenia; SQL osadzony w ciele funkcji zwraca `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` rejestruje deskryptory `anydb_trigger`. Przed i po operacjach `INSERT`/`UPDATE`/`DELETE` dla każdego zdarzenia uruchamiany jest instrukcyjny wyzwalacz `BEFORE`/`AFTER` po jednym razie. Proste zapytania i rozszerzony protokół zapytań przechodzą tą samą ścieżką wyzwalaczy, natomiast wyzwalacze na poziomie wierszy i tablic przejściowych wymagają jeszcze potokowego przetwarzania wierszy w silniku wykonawczym.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` tworzy katalog `anydb_partition`, a `partition_for(table, key)` zwraca fizyczną partycję, do której trafił klucz.
- `to_tsvector(...) @@ to_tsquery(...)` jest obliczane bezpośrednio przez `anydb_fts`; parametry są dzielone według przecinków na najwyższym poziomie, a przecinki wewnątrz ciągów znaków nie powodują podziału. Polecenia `LISTEN`/`UNLISTEN`/`NOTIFY` są dystrybuowane za pośrednictwem tabeli nasłuchu sesji w silniku, a `take_notification_li()` pobiera i dostarcza powiadomienia. `NOTIFY` jest dostarczane tylko po zatwierdzeniu transakcji; wycofanie lub niepowodzenie instrukcji powoduje odrzucenie tymczasowo zapisanych pozycji. `rls_visible(table, cmd, ...)` określa widoczność wierszy na podstawie `RlsPolicy`/`RlsPlan`.

## Topologia i wyłączanie

`new()` wybiera rdzenie za pomocą `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; gdy `pin_cpu_li` nie jest puste, używany jest `Placement::PinList`. Jeśli ograniczony kontener odrzuca przypisanie do CPU, wybrany rdzeń jest zachowany, a rejestrowane jest jedno jawne ostrzeżenie.

`run_topology()` uruchamia za pomocą `hio::run_each` rzeczywiste `N + 1` powiązanych wątków: każdy wątek wewnętrznie wywołuje `pin_verify`; rdzeń Infra zbiera `CoreState` wszystkich rdzeni roboczych, przekazuje punkty odbiorcze wyodrębnione przez `ChangeWatcher` do odpowiednich rdzeni roboczych, kompresuje wycinki rozliczeniowe i przesuwa punkty bezpieczeństwa GC w rzeczywistym klastrze. Każdy rdzeń roboczy tworzy własny silnik i uruchamia pętlę roboczą dostarczoną przez wywołującego.

Rdzeń Infra samodzielnie zarządza uporządkowanym potokiem CDC katalogu, koordynacją GC i kompresją rozliczeń; rdzenie robocze nie współdzielą zapisywalnego stanu biznesowego. `CdcPipeline` przekształca zatwierdzone zmiany w zwarte `InvalidationKey`, a `ChangeWatcher` dostarcza je w kolejności zatwierdzeń do procesorów unieważnień katalogu, dzierżawy, AutoID i partycji w każdym rdzeniu roboczym. Gdy kolejkę okrężną rdzenia roboczego zapełni, zmiany są łączone w jedno pełne unieważnienie i dostarczane po wznowieniu działania — bez cichego odrzucania pakietów. Osadzona konfiguracja jednowątkowa oraz `run_topology` używają tego samego zestawu punktów końcowych `ChangeWatcher`.

Pojedynczy slot jest atomową flagą na poziomie procesu: druga instancja w tym samym procesie zwraca `Error::DuplicateInstance`, a po zniszczeniu pierwszej instancji flaga jest zwalniana. `shutdown()` zatrzymuje przyjmowanie zadań i zwalnia tę flagę; nie pozostawia żadnych zawieszonych deskryptorów.
