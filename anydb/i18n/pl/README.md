<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknij, aby wypróbować rozproszoną bazę danych AnyDB obsługującą wiele protokołów" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB to wieloprotokołowa baza danych napisana w całości w języku Rust, zbudowana na ujednoliconym interfejsie pamięci klucz-wartość, jednordzeniowym środowisku wykonawczym wolnym od blokad oraz lokalnym silniku przechowywania o wysokiej gęstości.

Integruje wiele protokołów w ramach ujednoliconego silnika przechowywania, mechanizmu wielodostępności oraz rozliczania zużycia, eliminując potrzebę utrzymywania oddzielnych instancji dla różnych silników. Obsługuje płynne skalowanie oraz dezhydratacyjne zawieszanie milionów bezczynnych połączeń.

Ponadto, AnyDB może działać nie tylko jako samodzielna baza główna, ale również zostać zamontowana bezpośrednio jako replica istniejącej bazy głównej PostgreSQL (PG) lub Valkey (Redis) w celu tworzenia kopii zapasowych poza lokalizacją, odciążania analiz w trybie tylko do odczytu oraz migracji przyrostowej. Odpowiednie funkcje dla MariaDB i Oracle pozostają w planach rozwoju.

## Obsługa protokołów

PostgreSQL i Valkey są domyślnie włączone na serwerze i mogą być wyłączane na żądanie za pomocą flag funkcji Cargo. MariaDB i Oracle nie należą do domyślnego zestawu funkcji i wymagają jawnego włączenia. Każdy protokół nasłuchuje na własnym porcie i izoluje swój dedykowany zakres danych za pomocą prefiksów przestrzeni kluczy, co pozwala jednej instancji hostować wiele przestrzeni roboczych bez wzajemnych zakłóceń.

- PostgreSQL (`pg`, włączony domyślnie, domyślny port `5432`): protokół PostgreSQL 19 oraz dwukierunkowa replikacja logiczna oparta na `pgoutput`.
- Valkey (`valkey`, włączony domyślnie, domyślny port `6379`): protokół Valkey 9.2 (domyślnie RESP2, aktualizowany do RESP3 za pomocą `HELLO 3`), Lua 5.1/funkcje (domyślnie RESP2, RESP3 włączane za pomocą `setresp(3)`), a także replikacja `PSYNC2`/AOF.
- MariaDB (`mariadb`, wyłączony domyślnie, w planach rozwoju, domyślny port `3306`): protokół MariaDB 13.2 oraz dwukierunkowa replikacja Binlog.
- Oracle (`oracle`, wyłączony domyślnie, w planach rozwoju, domyślny port `1521`): semantyka oparta na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokół TNS oraz strumienie zmian logicznych.

Testy regresyjne typu end-to-end obejmujące kompatybilność z podstawowymi przepływami pracy aplikacji open-source oraz narzędzi do zarządzania; szczegóły znajdują się w [compat](https://atomgit.com/anydb/compat).

## Replikacja i kopie zapasowe poza lokalizacją

Dzięki pobieraniu natywnych strumieni replikacji każdego protokołu, AnyDB może synchronizować dane jako replika bez modyfikacji istniejących baz danych źródłowych ani kodu aplikacji:

- Rekuperacja po awarii międzycentrowa: Subskrybuj zmiany w nadrzędnych bazach danych źródłowych w różnych centrach danych i zapisuj je w zunifikowanym magazynie klucz-wartość.
- Odciążenie dla odczytów i raportowania: Obsługuj zapytania biznesowe typu read-only, eksporty statystyk oraz pobieranie kopii zapasowych, aby zmniejszyć obciążenie źródłowej bazy danych.
- Zapobieganie pętlom dwukierunkowym i stopniowe przełączanie: Używaj identyfikatorów źródła transakcji, aby zapobiegać pętlom replikacji, wspierając porównywanie podwójnych zapisów oraz testy przełączenia podczas migracji.

## Wielodostępność i zarządzanie

- Izolacja organizacji i baz danych: Obsługuje identyfikatory organizacji `u64` oraz identyfikatory baz danych `u64`. Nieaktywna organizacja zużywa około 1 KB metadanych i nie alokuje dedykowanych wątków ani aren.
- Harmonogramowanie połączeń i desydratacja stanu: Wiązanie na poziomie rdzeni oraz bezblokowe pętle zdarzeń sieciowych są zaimplementowane za pomocą [hio](https://crates.io/crates/hio). Stan nieaktywnych połączeń może być desydratowany i wstrzymywany, aby utrzymać bazowe zużycie pamięci w rozsądnych granicach.
- Czteropoziomowe zarządzanie limitami czasu: Najmniejsza niezerowa wartość spośród poziomów organizacji, bazy danych, użytkownika i sesji stanowi górny limit czasu, narzucając jednolite ograniczenie dla wolnych zapytań i długotrwałych transakcji.
- Mierzenie zużycia i alokacja kosztów: Zużycie odczytu/zapisu, zasobów obliczeniowych i pamięci masowej jest śledzone w czasie rzeczywistym dla każdej organizacji, bazy danych i użytkownika, co ułatwia tworzenie systemów rozliczeniowych dla wielu organizacji.

## Ultra-wielkie kontenery i segmentacja słów w języku chińskim

- Przechowywanie kontenerów na skalę setek milionów: Kontenery Hash, Set, ZSet, List, Stream i Bitmap w Valkey (Redis) są rozkładane na wersjonowane podklucze i przechowywane w magazynie klucz-wartość. Duże kontenery są usuwane poprzez przełączanie wersji w połączeniu z asynchronicznym czyszczeniem w tle, natomiast wybudzanie kolejek blokujących jest inicjowane przez strumienie zmian i powiadomienia między rdzeniami.
- Segmentacja słów w języku chińskim i wyszukiwanie pełnotekstowe: Zarówno wyszukiwanie pełnotekstowe w SQL, jak i Valkey Search wykorzystują [mcut](https://crates.io/crates/mcut) do segmentacji słów w języku chińskim oraz [lexf](https://crates.io/crates/lexf) do lematyzacji w celu budowania indeksów odwróconych.

## Mapa drogowa: MariaDB i Oracle

Zakres dostaw skierowany do użytkownika w tej fazie obejmuje PostgreSQL, Valkey oraz wspólną infrastrukturę. Protokoły, dialekty, widoki systemowe, replikacja oraz zestawy kompatybilności dla MariaDB i Oracle pozostają w bazie kodu i bramach testów regresyjnych, ale nie są uwzględnione w domyślnej dystrybucji:

- Domyślne funkcje Cargo dla `app/srv` i `app/embed` obejmują wyłącznie `pg`, `valkey`, `builtin_all` oraz `pg_abi`; kompilacja MariaDB lub Oracle wymaga jawnego włączenia funkcji `mariadb` lub `oracle`.
- Konfiguracje kontenerowe i lokalne środowiska programistyczne domyślnie ustawiają `mariadb.enabled` oraz `oracle.enabled` na `false`; dedykowane profile integracyjne mogą je ponownie włączyć.
- Powiązane karty zadań znajdują się w `issue/next/`, pogrupowane według kategorii, takich jak zestawy kompatybilności, administracja, replikacja, aplikacje ekosystemowe i wydajność. Na obecnej gałęzi głównej nie przypisano im żadnych równoległych ścieżek rozwoju.
- `./test.sh` i `./sh/clippy.sh` nadal używają `--all-features`, dlatego istniejące testy dla obu silników pozostają bramami testów regresyjnych, a nie aktualnymi kryteriami akceptacji.

Aby je ponownie włączyć, należy najpierw ukończyć pozycje z kolejki P0/P1 dotyczące PostgreSQL, Valkey i wspólnej infrastruktury, dostarczyć co najmniej jedną powtarzalną ścieżkę akceptacji opartą na rzeczywistej aplikacji oraz potwierdzić, że nie będą one ponownie konkurować o wspólne wykonawcy ani ścieżki protokołowe.

## Struktura modułów

- `core/`: Protokołowo niezależne typy prymitywne, kodowanie arytmetyczne, serializacja krotek, infrastruktura wyszukiwania pełnotekstowego oraz wektorowana ewaluacja wyrażeń.
- `net/`: Wspólne prymitywy sieciowe i składanie nasłuchiwaczy dla różnych protokołów.
- `kv/`: Zjednoczony interfejs pamięci masowej (`spi`), kompaktowe formaty, lokalny silnik LSM, transakcje MVCC, routing fragmentów, RPC oraz asynchroniczna kompresja.
- `engine/`: Metadane katalogu, AutoID, indeksy, pamięć transakcyjna, DDL online, partycjonowanie, wyszukiwanie pełnotekstowe, katalog organizacji, rozliczanie zużycia oraz przechwytywanie zmian danych.
- `sql/`: Dialekty SQL, reprezentacja pośrednia, optymalizacja planów, wykonawca, maszyna wirtualna i wyzwalacze.
- `db/pg/`: Protokół PostgreSQL, parsowanie, wiązanie, dostęp sieciowy, silnik, widoki systemowe i replikacja logiczna.
- `db/valkey/`: Protokół Valkey, pamięć masowa, serwer, replikacja, kolejki, Lua, JSON i wyszukiwanie.
- `db/mariadb/`, `db/oracle/`: Implementacje protokołów MariaDB i Oracle zaplanowane w harmonogramie.
- `plugin/`: Wbudowane wtyczki rozszerzeń oraz adaptery zgodne z PG C ABI.
- `app/`: Osadzony czas wykonania, demony usługowe, interfejsy zarządzania i narzędzia wiersza poleceń.
- `dev/`: Szkielety testów i pomocnicze środowiska uruchomieniowe do rozwoju.
- `tests/`: Podstawowe przypadki testowe do oceny kompatybilności oraz weryfikacji end-to-end.

## Szybki start z kontenerami

Sklonuj niezależne [repozytorium wdrożeń kontenerów AnyDB](https://github.com/anydb-run/docker), aby jednym poleceniem uruchomić lokalne środowisko deweloperskie z pojedynczym węzłem lub wbudowaną konsolą:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalna usługa z pojedynczym węzłem (dane zapisywane w ./data/anydb)
./up.js

# Lub uruchom lokalne środowisko deweloperskie jednym kliknięciem, które zawiera konsole pgAdmin 4, phpMyAdmin i DbGate bez konieczności wprowadzania hasła
./dev.js
```

W przypadku sieci w Chinach kontynentalnych można zamiast tego użyć adresu AtomGit `https://atomgit.com/anydb/docker.git`; więcej informacji na temat opcji konfiguracji i parametrów znajduje się w [docker](https://atomgit.com/anydb/docker).

## Budowanie i uruchamianie

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Uruchamianie testów

Uruchom `./test.sh` w głównym katalogu repozytorium, aby włączyć wszystkie funkcje, przeprowadzić standardowe testy i podsumować niepowodzenia. Podczas programowania użyj `-p`, aby wybrać pakiety, oraz `--test`, aby wybrać grupy testów, unikając kompilacji niezwiązanych z nimi przypadków. Na końcu można podać fragment nazwy konkretnego przypadku testowego.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Przypadki testowe Valkey dotyczące uprawnień, poleceń, sieci, potoków i pamięci masowej znajdują się odpowiednio w katalogach `access`, `command`, `network`, `pipeline` i `storage`. Nowe przypadki testowe należy umieszczać w odpowiednich katalogach, a moduły rejestrować w `main.rs`. Testy wymagające niezależnego globalnego alokatora pamięci muszą być kompilowane oddzielnie.

Interfejs zarządzania posiada własne środowisko robocze; uruchom `./app/admin/test.sh`, aby zweryfikować lokalne uprawnienia oraz operacje odczytu i zapisu. Dodanie `--all` pozwala również zweryfikować faktyczne tworzenie baz danych, grup obliczeniowych i przepływów rozliczeniowych, ale najpierw należy zbudować `anydbd`.

### Konfiguracja

Pliki konfiguracyjne wykorzystują format [NestedText](https://nestedtext.org/) i są parsowane przez [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: Prefiks przestrzeni kluczy współdzielony przez wszystkie silniki.
- `node_id`: Globalnie unikalny identyfikator węzła.
- `auto_create_keyspace`: Określa, czy przestrzeń kluczy ma być automatycznie tworzona, jeśli nie istnieje.
- `worker_core_cnt`: Liczba rdzeni roboczych. System automatycznie przydziela dodatkowy rdzeń infrastrukturalny dla CDC i GC.
- `admin_listen`: Adres nasłuchu interfejsu zarządzania oraz metryk monitorujących.
- `default_org_timeout`: Domyślny szablon czasu oczekiwania dla nowo utworzonych organizacji, wyrażony w milisekundach (`0` oznacza nieograniczony czas).
- `tls_mode`: Tryb zabezpieczeń transportu; obsługiwane są wartości `disabled`, `allow` i `require`, przy czym dwie ostatnie wymagają skonfigurowania zarówno `tls_cert`, jak i `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Niezależne sekcje konfiguracji dla każdego silnika; `enabled` określa, czy nasłuchiwacz jest włączony, a `plain_listen` konfiguruje adres nasłuchu dla połączeń w postaci jawnej.
- `valkey.inline_value_max_byte`: Maksymalny rozmiar wartości dołączanych inline; wartości przekraczające ten limit są przekazywane do ścieżki z fragmentami.

## Wydania prekompilowane i kompilacje wieloplatformowe

W momencie przesłania znacznika `pg-v*` przepływ pracy równolegle kompiluje pakiety wydawnicze dla sześciu celów na systemach Linux, macOS i Windows (MSVC) w kontenerze Linux (`anydb.pg-<os>-<arch>.tar.zst` oraz `SHA256SUMS.txt`) i publikuje je w GitHub Releases.

Lokalny proces budowania w trybie próbnym, weryfikacji i wydawania jednym kliknięciem:

```bash
# Skompiluj i zweryfikuj lokalnie wszystkie cele za pomocą Dockera (domyślnie wykorzystuje źródło lustrzane ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Podgląd lub wykonanie wydania jednym kliknięciem (zaktualizuj VERSION, zatwierdź, oznacz znacznikiem i prześlij na GitHub przez SSH)
./dist.js --dry-run
./dist.js
```

Aby zapoznać się ze zmiennymi środowiskowymi warstwowymi (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), zaplanowanymi aktualizacjami obrazów oraz dokumentacją skryptów przepływu pracy, zobacz [Wydania wieloplatformowe i ciągła integracja](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Aby zapoznać się z wynikami testów obciążeniowych i porównawczych, zobacz [bench](https://atomgit.com/anydb/bench).
