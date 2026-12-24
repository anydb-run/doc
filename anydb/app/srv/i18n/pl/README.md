# anydbd

`anydbd` to demon usługowy anydb: wiąże nasłuchiwacz PostgreSQL na `N` rdzeniach roboczych; niezależny rdzeń Infra obsługuje catalog CDC, GC i rozliczenia, a jednocześnie udostępnia punkt końcowy Prometheus.

Jest przeznaczony do scenariuszy, w których na pojedynczej maszynie lub w kontenerze należy uruchomić usługi kompatybilne z PostgreSQL dla wielu organizacji. Każdy rdzeń roboczy jest powiązany z własnym gniazdem nasłuchującym `SO_REUSEPORT`; nie ma centralnej koordynacji. Każda sesja należy wyłącznie do jednego rdzenia.

Uruchomienie rzeczywistego klastra przebiega przez `server::run_topology`: `anydb::run_topology` tworzy topologię powiązań `N + 1` (rdzeń Infra + rdzenie robocze). Każdy rdzeń roboczy jest powiązany z własnym gniazdem nasłuchującym, a pierwszy rdzeń roboczy obsługuje jednocześnie interfejs administracyjny.

Przy jednoczesnym włączeniu wielu funkcji silników ten sam rdzeń roboczy, oprócz wiązania nasłuchiwacza PostgreSQL, wiąże również domyślne porty pozostałych silników zgodnie z deskryptorem `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); wszystkie protokoły współdzielą tę samą pętlę zdarzeń `hio`. Obsługa protokołów silników innych niż PostgreSQL zostanie w późniejszym etapie podłączona przez odpowiednie crate'y usługowe; obecna konfiguracja odpowiada za nasłuchiwanie, liczbę rdzeni roboczych i eleganckie wyłączenie.

Funkcja `pg` włącza jednocześnie usługę Wire i punkt końcowy administracyjny; gdy włączone jest tylko `mariadb`, `oracle` lub `valkey`, `serve` wiąże wyłącznie domyślny port odpowiedniego silnika, a punkt końcowy administracyjny jest niedostępny. Każda pojedyncza funkcja może być kompilowana niezależnie, bez wciągania niepowiązanych stosów protokołów.

## Zarządzanie organizacjami i grupy obliczeniowe

W dedykowanym wdrożeniu można ustawić `ANYDB_VALKEY_PLANE=sys`, aby udostępnić katalog organizacji, lub `usage`, aby udostępnić zapytania o zużycie bieżącej organizacji. Obie funkcje są wdrażane osobno, z niezależnymi przestrzeniami kluczy i poświadczeniami. Przy starcie musi być podane `ANYDB_VALKEY_PASSWORD`. Gdy cel nie jest ustawiony, zwykłe gniazdo nasłuchujące nie udostępnia tych poleceń. `SELECT` nie pozwala na zmianę celu. Szczegóły w [interfejsie administracyjnym](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Status dezaktywacji organizacji jest przechowywany w systemowej przestrzeni kluczy. Gdy katalog PostgreSQL i katalog systemowy są rozdzielone, węzły robocze dodatkowo subskrybują metadane organizacji i wznawiają subskrypcję zgodnie z własnym postępem. Valkey ponownie wykorzystuje strumień zmian systemowych. Po zatwierdzeniu dezaktywacji węzły zamykają stare połączenia dopiero po otrzymaniu powiadomienia. Konta administracyjne i konta do odczytu zużycia wdrożone oddzielnie wymagają osobnego cofnięcia uprawnień.

Prototyp wykorzystuje nowe formaty rekordów organizacji i baz danych. Przy zmianie wersji używana jest pusta przestrzeń kluczy; grupy obliczeniowe i uprawnienia kont są inicjalizowane od nowa. Usługa nie migruje automatycznie starych danych.

Należy jednocześnie ustawić `ANYDB_POLICY_SOCKET` i `ANYDB_POLICY_PASSWORD`, aby rdzenie robocze PostgreSQL i Valkey mogły odczytywać bibliotekę administracyjną przez gniazdo lokalne. Najpierw włącz konto tylko do odczytu usługi za pomocą `anydb_admin::AdminExt::set_policy_password`. Brak lub pusta wartość którejkolwiek zmiennej wywoła błąd. Gdy obie nie są ustawione, używana jest domyślna lokalna grupa, a limit CPU dla pojedynczego żądania wynosi 1 s.

Każdy rdzeń roboczy buforuje limity według organizacji i powiązanych użytkowników. Użytkownicy bez powiązania należą do grupy tylko do odczytu 1. Platforma konfiguruje hasz `group` za pomocą numerycznych identyfikatorów grup; konta organizacji mają uprawnienia tylko do odczytu. Przy pierwszym odczycie żądania współbieżne są łączone; przy trafieniu do bufora nie trzeba czekać na bibliotekę administracyjną. Aktywni użytkownicy po 2,5 s w buforze uruchamiają odświeżanie w tle, a po 5 s muszą uzyskać nową wartość. Użytkownicy bezczynni nie inicjują odpytywania.

Odczyt z grupy obejmuje kolejkę z maksymalnym czasem oczekiwania 2 s; czas oczekiwania nie jest wliczany do CPU usługi. Gdy nie ma ważnej polityki, wykonanie jest odrzucane, a PostgreSQL wycofuje otwartą transakcję. Rozpoczęte żądania nadal korzystają z pierwotnego budżetu. Konfiguracja grup nie zmienia uprawnień do bazy ani historycznego zużycia.

## Wtyczki niestandardowe

`ServerApp` domyślnie ładuje wszystkie wbudowane rozszerzenia włączone w bieżącej funkcji i umożliwia na nich nałożenie rozszerzeń niestandardowych. Wtyczki bezstanowe są automatycznie instalowane podczas uruchamiania przez `with_auto_plugin`, natomiast `with_plugin` jedynie rejestruje rozszerzenie i czeka na `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Przykład niestandardowego rozszerzenia")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Wtyczki przechowujące stan wewnętrzny rdzenia, np. za pomocą `Rc` lub `Cell`, używają `with_plugin_factory` lub `with_auto_plugin_factory`; domknięcie fabryki jest przekazywane między rdzeniami, a sama instancja wtyczki nie musi implementować `Send` – jest odtwarzana na każdym rdzeniu roboczym:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Pełny przykład znajduje się w `examples/custom_plugin.rs`.

Niepotrzebne wbudowane rozszerzenia można usunąć w `Cargo.toml`, zachowując jednocześnie wymagane funkcje silników:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kompilowane są wyłącznie te z `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` i `hstore`, które zostały włączone; niewłączone rozszerzenia i ich zależności nie trafiają do pliku binarnego.

## Budowanie i uruchamianie

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Najpierw uruchom PD i TiKV. Określ adres PD za pomocą `--pd-endpoint-li` lub pliku konfiguracyjnego. Usługa za pośrednictwem PD rozstrzyga przestrzeń kluczy i łączy się z TiKV; przy pierwszym tworzeniu przestrzeni kluczy należy włączyć `--auto-create-keyspace`.

Zatrzymanie procesu odbywa się za pomocą `SIGTERM` lub `SIGINT`: usługa przestaje przyjmować nowe połączenia, a nieaktywne połączenia po otrzymaniu `FATAL 57P01` są zamykane; nadal aktywne sesje czekają maksymalnie `--shutdown-grace-ms`, a po przekroczeniu tego czasu są wycofywane za pomocą tokenów anulujących i odzyskiwane.

Wartości `anydb_conn{state="active"|"idle"}` z `/metrics` pochodzą z poszczególnych `ServerStat` i odzwierciedlają bieżącą liczbę sesji oraz oczekujących połączeń, a nie liczbę wykonanych instrukcji.

### Kompilacja debugowania

W obszarze roboczym kompilacje deweloperskie i testowe `anydb_srv` włączają optymalizację poziomu 1, zachowując asercje debugowania i rozwijanie wyjątków. Pozwala to zmniejszyć tabelę rozwijania stosu w kompilacji całego protokołu i uniknąć przekroczenia zakresu przesunięć w kompaktowym formacie rozwijania macOS.

Można skompilować serwer za pomocą `cargo build -p anydb_srv --all-features --bin anydbd`, a następnie uruchomić `size -m target/debug/anydbd`, aby sprawdzić rozmiar `__eh_frame`.

## Wiersz poleceń

- `--config <PATH>`: odczytuje plik konfiguracyjny `.nt`.
- `--keyspace <NAME>`: nazwa keyspace dla API v2, domyślnie `anydb`.
- `--keyspace-id <24-BIT>`: jawny identyfikator keyspace.
- `--auto-create-keyspace <true|false>`: tworzy keyspace za pomocą PD API v2, jeśli go brakuje; domyślnie włączone; jawne `false` nadpisuje wartość domyślną.
- `--worker-core-cnt <N>`: liczba rdzeni roboczych SQL; dodatkowo 1 rdzeń Infra.
- `--pin-cpu-li <0,2,4>`: jawna lista przypisań do procesorów.
- `--default-org-timeout <MS>`: szablon limitu na czas tworzenia dla `CREATE ORG`; domyślnie `0` oznacza brak limitu.
- `--tls-mode <disabled|allow|require>`: tryb bezpieczeństwa transmisji; jawne `disabled` nie zostanie zmienione przez parę certyfikatów na `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certyfikat i klucz prywatny serwera.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresy nasłuchiwania dla połączeń w tekście jawnym i niezależnego TLS; oba mogą być aktywne jednocześnie.
- `--admin-listen <ADDR>`: adres punktu końcowego administracyjnego, domyślnie `127.0.0.1:9187`.
- `--pg-port <PORT>`: port w nazwie pliku lokalnego gniazda.
- `--uds-dir <DIR>`: katalog lokalnych gniazd; po ustawieniu dodatkowo nasłuchiwane jest `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: okres karencji przy wyłączaniu, domyślnie `30000`.
- `--grpc-compression <none|gzip>` oraz `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: kompresja gRPC w TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: pamięć podręczna AutoID.
- `--pd-endpoint-li <A,B>`: adresy PD oddzielone przecinkami.

Priorytet jest ustalony następująco: wiersz poleceń > plik `.nt` > domyślne ustawienia wbudowane.

## Plik konfiguracyjny

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Dostępne są zarówno `autoid.max_entries`, jak i `autoid.max_entry` — oba parametry są równoważne.

`default_org_timeout` wpływa wyłącznie na szablon limitu tworzenia, gdy `CREATE ORG` nie podaje jawnego limitu; nie jest to sztywny limit w czasie działania.

## Masowe zapisy zużycia

`usage.flush_interval_ms` kontroluje odstęp między zapisami zużycia do TiKV w tle; domyślnie 60 s. Zapytania sprawdzają limit CPU w czasie rzeczywistym według grupy obliczeniowej. Obie konfiguracje działają niezależnie.

Baza usługowa agreguje nanosekundy CPU wątków według stabilnych identyfikatorów użytkowników; użytkowników nierozpoznanych umieszcza w osobnym wierszu. Przechowywanie jest obliczane na podstawie lokalnej zmiany netto w każdym procesie; co minutę sprawdzane jest, czy przyrost lub spadek osiągnął 128 MB, a nadwyżka jest zatwierdzana o pełnej godzinie UTC. Katalog organizacji i dedykowana baza do zapytań o zużycie nie są podłączane do kolejki rozliczeniowej. Statystyki diagnostyczne wyświetlane w panelu administracyjnym według ról nie są już zapisywane do bazy rozliczeniowej.

Ten sam kolektor łączy przyrosty z różnych organizacji i rozpoczyna odliczanie po otrzymaniu pierwszego wpisu. Ciągłe zapytania nie opóźniają zatwierdzenia. W stanie bezczynności zużycie nie jest zapisywane; każdy węzeł każdego silnika aktualizuje i zatwierdza postęp tylko o pełnej godzinie. Przedwczesną próbę zatwierdzenia podejmuje się, gdy liczba oczekujących wpisów osiągnie połowę pojemności, podczas jawnego odświeżenia lub normalnego wyłączenia. Jedno odświeżanie jest dzielone na bloki według docelowej przestrzeni kluczy; po niepowodzeniu wdraża się ten sam numer partii i ponawia próbę.

Usługa PostgreSQL z pojedynczą pętlą zdarzeń co 10 s zbiera przyrosty wraz z sygnałem serca i sprawdza, czy nadszedł termin. Przy domyślnej konfiguracji przyrost, który właśnie przegapił sygnał serca, może czekać na zapis około 70 s. Usługa wielordzeniowa budzi kolektor w momencie otrzymania przyrostu.

Przy wyłączaniu wielordzeniowego PostgreSQL czeka, aż rdzenie robocze zakończą pracę i odeślą pozostałe przyrosty. Valkey przed nasłuchem usługowym czeka na rejestrację strony zapisującej; przy normalnym wyłączeniu czeka maksymalnie 1 s na opróżnienie kolejki. Po przekroczeniu limitu nadal próbuje zatwierdzić otrzymane dane i zachowuje status braku raportu. Nieprawidłowe zakończenie procesu może spowodować utratę niezatwierdzonych przyrostów. Skrócenie odstępu zmniejsza okno ryzyka w normalnym działaniu, ale zwiększa liczbę zapisów.

## Publikowanie zużycia per baza

Zaufany proces w tle wywołuje `server::ledger::publish_database`, przekazując magazyn zużycia przestrzeni kluczy usługowej, połączenie z bazą rozliczeniową, potwierdzenie otwarcia bazy zweryfikowane przez katalog oraz `end_hour`. Każdą bazę obsługuje jedno zadanie publikacji w kolejności chronologicznej. Zwykłe zapytania nie łączy się z bazą rozliczeniową.

- `end_hour` to godzina końcowa wykluczona z statystyk. Zużycie jest sumowane według kalendarzowego miesiąca UTC; północ pierwszego dnia następnego miesiąca służy do zamknięcia rozliczenia poprzedniego miesiąca.
- Postęp węzłów jest automatycznie odczytywany ze migawki TiKV silnika usługowego. Weryfikacji uczestniczą węzły w trakcie rejestracji, aktywne oraz zgłaszające brak raportu. Publikacja jest odrzucana, gdy godzina końcowa żądania przekracza czas potwierdzenia najwolniejszego węzła. Do diagnostyki służy `TiKvUsageStore::source_progress`. Automatyczne planowanie w tle i naprawa brakujących raportów pozostają jeszcze do wdrożenia.
- Użytkownicy domyślni zachowują wartość zero nawet w stanie bezczynności. Zużycie nieprzypisane jest umieszczane w osobnym wierszu dla użytkownika o identyfikatorze zero. Agregacja całej bazy i szczegółowe pozycje pochodzą z tego samego odczytu; nie można ich rozliczać podwójnie. W przypadku niepowodzenia publikacji najpierw ponawia się próbę dla tej samej partii.

Uruchom w głównym katalogu repozytorium `./app/admin/test.sh --ledger`. Wymagane są: obraz testowy Docker, `valkey-server` oraz `valkey-cli`. Ścieżkę do programu można określić za pomocą `VALKEY_SERVER`. Skrypt uruchamia tymczasowe instancje TiKV i Valkey, a następnie weryfikuje odtwarzanie w klastrze dwuwęzłowym, pojemność przekraczającą granicę miesiąca, odrzucanie brakujących zgłoszeń oraz zapytania tylko do odczytu; po zakończeniu wykonuje czyszczenie. Ustawienie `ANYDB_TEST_PD` spowoduje ponowne wykorzystanie zewnętrznego klastra testowego z zachowaniem znajdujących się w nim danych testowych.

## Weryfikacja tłoowego odzyskiwania przez Valkey

Uruchom `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, aby sprawdzić, czy po ponownym uruchomieniu zaległe zadania zostaną wyczyszczone, czy po osiągnięciu limitu w danej rundzie przetwarzanie może być natychmiast kontynuowane oraz czy w stanie bezczynności skanowanie zostaje wstrzymane. Dane w małym zakresie są usuwane klucz po kluczu, a dane w dużym zakresie mogą być odzyskiwane zbiorczo. Test weryfikuje kolejkę oczekującą do odzyskiwania; nie można wywnioskować liczby przetworzonych zadań ani zużycia pamięci na podstawie liczby usuniętych przedziałów.

## Interfejs administracyjny

- `GET /healthz`: sprawdzenie gotowości, zwraca `ok`.
- `GET /livez`: sprawdzenie aktywności, zwraca `ok`.
- `GET /metrics`: dane w formacie tekstowym Prometheus, obejmujące liczbę połączeń, opóźnienie TSO, `slow_score` w TiKV, opóźnienie CDC, rozliczenia i zapisy, wycofywanie paginga/bucketów, analizę blokad, ponowienia prób dla Regionów oraz opóźnienia replikacji. Liczba połączeń i żądań pochodzi z liczników czasu rzeczywistego rdzeni roboczych i zmienia się natychmiast po wykonaniu zapytania.

Każde połączenie z interfejsem administracyjnym jest obsługiwane w osobnym zadaniu. Odczyt nagłówków podlega przekroczeniu czasu oczekiwania, a liczba jednoczesnych połączeń jest ograniczona. Powolni klienci nie blokują żądań do `/metrics`, `/healthz` ani `/livez`.

## Sieć i jądro

Nasłuchiwacz włącza `SO_REUSEPORT` oraz `TCP_DEFER_ACCEPT`, a dla połączeń konfiguruje keep-alive oraz, w miarę możliwości, `TCP_USER_TIMEOUT`. Polega wyłącznie na automatycznej optymalizacji za pomocą ustawień sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, nie ograniczając wartości `SO_RCVBUF`, aby uniknąć wyłączenia automatycznej optymalizacji okna odbioru.
