# anydb_pg_server

Maszyna stanów sesji PostgreSQL 19 w anydb: uwierzytelnianie i logowanie, rozdzielenie protokołów SQL i replikacji, pięć typów przekroczeń czasu oczekiwania oraz zatrzymanie nieaktywnych połączeń.

## Jaki problem rozwiązuje

`pg/net` odpowiada wyłącznie za przesyłanie i odbieranie bajtów oraz negocjację TLS; silnik udostępnia jedynie interfejs SQL i interfejs replikacji, a między nimi brakuje warstwy automatu stanów protokołu. Ten crate uzupełnia tę warstwę: interpretuje `StartupMessage` jako żądanie logowania, przeprowadza uwierzytelnianie SCRAM-SHA-256 po traserowaniu w ramach organizacji, a następnie według składni przekazuje kolejne komunikaty do `SqlSessionSpi` lub `ReplHandlerSpi`.

Sesja przez cały czas pozostaje na tym samym rdzeniu `hio`, który przyjął połączenie. W czasie wykonania nie występują blokady między rdzeniami, operacje atomowe ani współdzielony stan sesji; dla nieaktywnych połączeń nie są zachowywane nawet zadania ani timery.

## Architektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadane organizacji, baz danych i ról
      |
      +-- SqlSessionSpi      proste zapytania, rozszerzone zapytania, wykonanie i wycofanie
      +-- ReplHandlerSpi     polecenia replication=database oraz strumienie CopyBoth
```

`Server<S, R, A>` jest generyczny względem trzech SPI: `S` wykonuje SQL, `R` obsługuje replikację, a `A` analizuje metadane logowania i weryfikuje limity połączeń. Ponadto `SessionOpenSpi` tworzy instancje `S` i `R` po pomyślnym uwierzytelnieniu.

`Server::stat()` zwraca `ServerStat` dla danego rdzenia, w którym `active()` oznacza liczbę zarejestrowanych sesji, a `idle()` — liczbę zatrzymanych połączeń; obie wartości są licznikami typu `Cell` i mogą być odczytywane bezpośrednio przez komponent zarządzający działający na tym samym reaktorze.

## Łagodne wyłączenie

Po otrzymaniu `stop` zadanie akceptujące kończy działanie, a `Server::run` wykonuje następujące kroki:

1. pobiera każde połączenie z tabeli nieaktywnych, wysyła `FATAL 57P01` (`terminating connection due to administrator command`), a następnie zamyka je i zwalnia slot;
2. czeka przez `ServerCfg::shutdown_grace` (domyślnie 30 sekund), aż aktywne sesje zakończą działanie;
3. po przekroczeniu czasu oczekiwania wywołuje `CancelRegistry::abort_all` dla sesji, które nadal są zarejestrowane, aby zmusić wykonawcę do wycofania zmian;
4. sesje oczekujące pomiędzy dwiema klatkami również nasłuchują tokenów anulowania, dzięki czemu wyłączenie lub anulowanie może obudzić operację odczytu i najpierw wycofać zmiany; sesje, które nadal są zablokowane, są następnie anulowane przez obsłużnik zadań, co zapewnia, że wyłączenie nie będzie czekać w nieskończoność.

## Użycie

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstruowane raz na rdzeń; CancelCfg jest opcjonalny i służy do obsługi CancelRequest między rdzeniami.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener jest bindowany przez wywołującego za pomocą konfiguracji sieciowej; zobacz przykłady i testy integracyjne.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` przekształca `Disabled` w „brak certyfikatu, a na `SSLRequest` odpowiedź `N`"; w przypadku `Require` odrzucenie jest odkładane do etapu pakietu startowego, dzięki czemu klientowi można zwrócić `28000` zamiast od razu zrywać połączenie.

## Uruchamianie i logowanie

`StartupMessage` obsługuje `user`, `database`, `options`, `org` oraz `replication=database`.

Wersja główna musi wynosić 3; jeśli wersja podrzędna jest wyższa niż 3.2, następuje powrót do 3.2, a najpierw wysyłany jest `NegotiateProtocolVersion`. Nieznane parametry startowe zaczynające się od `_pq_.` są również zwracane za pomocą tego komunikatu, co pozwala klientowi określić, które rozszerzenia protokołu nie zostały zaakceptowane.

Źródło organizacji jest rozstrzygane według priorytetu:

1. nazwa `<org>.domain` z TLS SNI;
2. `options -c org=...` lub `-c anydb.org=...`;
3. złożona nazwa roli `<role>@<org>`;
4. domyślna organizacja dla wdrożenia jednoorganizacyjnego lub osadzonego.

`EngineAuthSpi` zwraca izolowane na poziomie organizacji role, bazy danych i limity czasowe w kluczu `(org_id, name)`; następnie weryfikuje `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, a w przypadku przekroczenia zwraca `53300`.

Do uwierzytelniania stosuje się wyłącznie SCRAM-SHA-256; dane weryfikacyjne pochodzą z `OrgRole.credential` danej roli. Gdy `rolvaliduntil` roli (`OrgRole.valid_until_us`) wygasło, połączenie jest również odrzucane z kodem `28P01`, a klient nie jest w stanie na tej podstawie odróżnić błędnego hasła od wygasłych poświadczeń. Po pomyślnym uwierzytelnieniu, zgodnie z kolejnością PG 19, wysyłane są kolejno `server_version=19.0`, `server_version_num=190000`, kodowanie, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` i `is_superuser`, a następnie `BackendKeyData` oraz pierwszy `ReadyForQuery`.

`SessionIdentity` jest zapisywany jednorazowo podczas uwierzytelniania, a jego instancja `Rc<SessionIdentity>` jest współdzielona między sesjami aktywnymi i zatrzymanymi; nazwa bazy danych zawarta w tym obiekcie jest nazwą bez prefiksu i odpowiada wartości `pg_database.datname` w katalogu.

## Protokół zapytań

Proste zapytania są dzielone według średników na najwyższym poziomie przy użyciu leksykalizera `anydb_parser`, dzięki czemu średniki w cudzysłowie, odwołaniach dolarowych, komentarzach i ciągach ucieczkowych nie są błędnie traktowane jako separatory. Błąd w jednym poleceniu powoduje zatrzymanie przetwarzania kolejnych instrukcji.

Rozszerzone zapytania obsługują `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` i `Sync`. Po wystąpieniu błędu komunikaty są ignorowane aż do `Sync`; jeśli `Execute` osiągnie `max_row`, zwracany jest `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` poza blokiem transakcyjnym zwraca `25001`, a wewnątrz transakcji przekazuje żądanie do wykonawcy w celu powiązania migawki obejmującej cały klaster.

## Rozdzielenie replikacji

Połączenie `replication=database` nie jest w całości przekazywane do warstwy replikacji. Każdy prosty fragment zapytania jest najpierw sprawdzany pod kątem tego, czy jest poleceniem replikacji: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` itp. trafiają do `ReplHandlerSpi`, a pozostałe pozostają jako SQL. To samo połączenie może kolejno wykonywać `BEGIN`, `COPY ... TO STDOUT` oraz `START_REPLICATION`, co zapewnia zgodność z `CreateSubscription` i tablesync w PG 19.

Strumień zwracany przez `START_REPLICATION` jest kodowany jako `CopyBothResponse`, `CopyData`, `CopyDone` i `CommandComplete`, jednocześnie odczytując `StandbyStatusUpdate` wysyłane przez stronę subskrypcji.

## Przekroczenie czasu oczekiwania

Wszystkie pięć parametrów GUC jest obliczanych przez `EffectiveTimeout::resolve(session, org, database, role)`; na każdym poziomie brana jest najmniejsza wartość niezerowa. `0` oznacza jedynie, że dany poziom nie ma ustawionej wartości, i nie wyłącza limitu wyższego poziomu; nie istnieje globalny sztywny limit w czasie działania.

| GUC | SQLSTATE | Poziom |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; czas mierzony jest tylko podczas faktycznego oczekiwania na blokadę, a w przypadku jednoczesnego upływu terminu z instrukcją ma pierwszeństwo |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Przekroczenie czasu oczekiwania, anulowanie i rozłączenie najpierw wyzwalają `AbortToken`, a następnie wywołują `abort_and_rollback()`, aby zwolnić pesymistyczne blokady i niezatwierdzone transakcje.

Limity organizacji, bazy danych i roli są zapisywane w niezmiennym `SessionIdentity` podczas logowania; po każdej operacji `SET` są ponownie obliczane z uwzględnieniem tych limitów. Aby uwierzytelnione połączenie zauważyło późniejsze obniżenie limitów w metadanych, musi wykonać ponowne logowanie.

Sesja udostępnia również parametr `anydb.on_conflict_defer_autoid` (domyślnie `on`), na który bezpośrednio odpowiadają polecenia `SET`, `SHOW` i `RESET`.

## Połączenia bezczynne

Sesja przechodzi w stan odwodniony, gdy otrzymuje `ReadyForQuery('I')`, a bufory odczytu i zapisu są puste:

- gniazdo wraz z kompaktową strukturą `PgIdleSession` jest umieszczane w `anydb_net::IdleConnPool`; struktura ta ma maksymalny rozmiar 112 bajtów, a informacje uwierzytelniające są współdzielone za pomocą `Rc<SessionIdentity>`, bez kopiowania tożsamości;
- połączenia w stanie spoczynku nie zachowują zadań wykonawcy, timerów ani zarejestrowanych anulowań aktywności; w `IdleCancel` pozostawiane są jedynie źródło anulowania i klucz o stałej długości;
- `GucDelta` i `PrepTable` są utrzymywane w `Box` na żądanie; podczas głębokiego uśpienia są serializowane do `DehydratedOverlay`, a przy przywracaniu ponownie dekodowane;
- co sekundę wykonywane jest przybliżone skanowanie sprawdzające `idle_session_timeout`; po znalezieniu dopasowania połączenie jest ponownie pobierane i wysyłany jest komunikat `FATAL 57P05`;
- gdy połączenie ponownie staje się gotowe do odczytu, jest pobierane z kolekcji połączeń bezczynnych, ponownie otwierany jest wykonawca, przywracane są parametry GUC i nazwane instrukcje przygotowane, a następnie kontynuowane jest przetwarzanie komunikatów. Ścieżki pobierania i zamykania nadal wykorzystują `StreamCfg` z nasłuchiwacza, nie wracając do domyślnej konfiguracji.

lokalne gniazda nie mają ścieżki umieszczania w puli, dlatego `ServerCfg.idle_park` jest dla nich automatycznie wyłączone, a sesje pozostają aktywne.

## Anulowanie

Aktywne połączenia przechowują w `CancelRegistry` MAC o stałej długości dla klucza. Protokół 3.0 używa 4-bajtowego klucza, a protokół 3.2 — wygenerowanego 16-bajtowego klucza; weryfikacja zawsze odbywa się w stałym czasie.

Połączenia bezczynne nie przechowują wpisów w `CancelRegistry`, a jedynie wpis o stanie spoczynku zawierający źródło anulowania i klucz o stałej długości: po otrzymaniu `CancelRequest` klucz jest ponownie generowany i porównywany na podstawie `pid`, `conn_epoch` oraz wersji protokołu. Anulowanie jest dostarczane przez `CancelHub` do rdzenia, do którego należy połączenie, budząc oczekującą instrukcję; połączenia w stanie spoczynku podczas następnego skanowania otrzymują kod `57014` i są zamykane.

## Bezpieczeństwo transmisji

- `Disabled`: brak certyfikatu; na `SSLRequest` odpowiadane jest `N` i akceptowany jest tekst jawny.
- `Allow`: ten sam nasłuchiwacz akceptuje zarówno tekst jawny, jak i TLS, obsługując początek `0x16` dla bezpośredniego TLS w PG 17 oraz offloading TLS na poziomie jądra.
- `Require`: uruchomienie w trybie jawnym (bez szyfrowania) zwraca `28000`; ustawienie `require_tls` w organizacji również zwraca `28000`.

SNI jest przekazywane przez komponent integrujący warstwę transportową podczas wywoływania `serve_conn`. Obecny nasłuchiwacz w `pg/net` nie udostępnia SNI; w środowisku produkcyjnym punkty wejściowe dokonują trasowania za pomocą domyślnej organizacji lub `options`/złożonej nazwy roli; w testach SNI jest przekazywane bezpośrednio, nadpisując priorytety.

## Testy

Testy integracyjne wykorzystują rzeczywiste połączenia TCP i TLS przez pętlę zwrotną oraz implementują symulowane wykonawce dla trzech interfejsów SPI:

- uruchomienie, nagłe żądania parametrów, `user@org`, `options`, SNI, SCRAM oraz `28P01`;
- zatrzymanie na błędzie przy wielu instrukcjach, pełne pola `ErrorResponse`, stan rozszerzonego zapytania `'E'` i odzyskiwanie po `Sync`, `PortalSuspended`;
- mieszanie SQL i poleceń replikacji w tym samym połączeniu z `replication=database`;
- pięć limitów czasowych, limity organizacji i omijanie wartości zerowych, zamknięcie z FATAL;
- dwie ścieżki `CancelRequest` — aktywnej i spoczynkowej, nieprawidłowe klucze, protokoły 3.0 i 3.2;
- umieszczanie/pobieranie z `IdleTcpSet`, przywracanie parametrów GUC i instrukcji przygotowanych, serializacja stron podczas głębokiego uśpienia;
- aktualizacja TLS, bezpośredni TLS oraz odpowiedź `N` dla `Disabled`.

Uruchomienie:

```text
cargo nextest run -p anydb_pg_server
```
