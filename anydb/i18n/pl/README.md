<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pl/mobile.24.svg" width="100%" alt="Kliknij, aby wypróbować AnyDB – rozproszoną bazę danych obsługującą wiele protokołów" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB to baza danych obsługująca wiele protokołów, w całości napisana w języku Rust, zbudowana na zunifikowanym interfejsie magazynowania typu klucz–wartość, bezblokowym runtime współdzielonym na jednym rdzeniu oraz lokalnym silniku magazynowania o wysokiej gęstości.

Integruje wiele protokołów w zunifikowanym silniku magazynowania, wielodostępności oraz rozliczaniu zużycia – eliminując konieczność utrzymywania osobnych instancji dla każdego silnika. Obsługuje płynne skalowanie oraz zawieszenie (dehydration) milionów wolnych połączeń.

Oprócz pracy jako niezależna baza główna, AnyDB może być bezpośrednio podłączona jako replika istniejącej bazy głównej PostgreSQL (PG) lub Valkey (Redis), służąc do kopii zapasowych w odległych lokalizacjach, odciążania analiz tylko-do-odczytu oraz migracji przyrostowych. Analogiczne możliwości dla MariaDB i Oracle pozostają na etapie planowania.

## Obsługa protokołów

PostgreSQL i Valkey są domyślnie włączane po stronie serwera; można je wycinać za pomocą flag cech Cargo. MariaDB i Oracle nie należą do domyślnego zestawu cech i wymagają jawnego włączenia. Każdy protokół nasłuchuje na odrębnym porcie, a izolacja przedrostkiem przestrzeni kluczy gwarantuje, że dedykowane interwały danych pozostają rozdzielone, co pozwala jednej instancji hostować wiele przestrzeni roboczych bez wzajemnych interferencji.

- PostgreSQL (`pg`, domyślnie włączone, domyślny port `5432`): protokół PostgreSQL 19 oraz dwukierunkowa replikacja logiczna oparta na `pgoutput`.
- Valkey (`valkey`, domyślnie włączone, domyślny port `6379`): protokół Valkey 9.2 (domyślnie RESP2, uaktualniany do RESP3 przez `HELLO 3`), Lua 5.1/funkcje (domyślnie RESP2, RESP3 włączane przez `setresp(3)`) oraz replikacja `PSYNC2`/AOF.
- MariaDB (`mariadb`, domyślnie wyłączone, w mapie drogowej, domyślny port `3306`): protokół MariaDB 13.2 oraz dwukierunkowa replikacja Binlog.
- Oracle (`oracle`, domyślnie wyłączone, w mapie drogowej, domyślny port `1521`): semantyka oparta na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokół TNS oraz strumień zmian logicznych.

Testy regresyjne end-to-end obejmujące zgodność z kluczowymi workflow otwartego oprogramowania i narzędzi administracyjnych – szczegóły w [compat](https://atomgit.com/anydb/compat).

## Replikacja i kopie zapasowe w odległych lokalizacjach

Poprzez pobieranie natywnych strumieni replikacji poszczególnych protokołów, AnyDB synchronizuje dane w trybie replikacji bez konieczności modyfikacji istniejącej bazy głównej ani kodu aplikacji:

- Kopia zapasowa awaryjna w innym regionie: subskrypcja zmian z nadrzędnego węzła w innym centrum danych i ich trwałe zapisanie do zunifikowanego magazynu kluczo-wartości.
- Odciążanie obciążeń tylko-do-odczytu i raportów: przetwarzanie zapytań biznesowych tylko-do-odczytu, eksportu statystyk oraz pobierania kopii zapasowych w celu odciążenia źródlowej bazy głównej.
- Zapobieganie pętlom dwukierunkowym i przełączanie etapowe: identyfikatory źródła transakcji zapobiegają pętlom replikacji, a także umożliwiają porównywanie podwójnych zapisów i ćwiczenia przełączenia podczas migracji.

## Wielodostępność i zarządzanie

- Izolacja organizacji i baz danych: obsługa identyfikatora organizacji typu `u64` oraz identyfikatora bazy danych typu `u64`. Nieaktywna organizacja zużywa jedynie ok. 1 KB metadanych – nie przydziela się dla niej dedykowanego wątku ani pustej przestrzeni.
- Harmonogram połączeń i odwadnianie stanu: dzięki [hio](https://crates.io/crates/hio) – wiązanie do rdzenia i beblokadowa pętla zdarzeń sieciowych. Stan nieaktywnych połączeń może być odwodniony i wstrzymany, co pozwala utrzymać bazowy poziom pamięci w rozsądnych granicach.
- Czteropoziomowe zarządzanie timeoutami: najmniejsza wartość niezerowa na poziomach organizacji, bazy danych, użytkownika i sesji stanowi górną granicę timeoutu, narzucając jednolite ograniczenia dla wolnych zapytań i długich transakcji.
- Metrykowanie zużycia i rozliczanie kosztów: bieżące statystyki odczytu, zapisu, obliczeń i zużycia pamięci dla organizacji, baz danych i użytkowników, co ułatwia budowę systemów rozliczeniowych dla wielu organizacji.

## Kontenery danych ultradużej skali i tokenizacja języka chińskiego

- Magazynowanie setek milionów kontenerów: kontenery Hash, Set, ZSet, List, Stream i Bitmap w Valkey (Redis) są rozkładane na wersjonowane podklucza i przechowywane w magazynie kluczo-wartości. Usuwanie dużych kontenerów odbywa się poprzez przełączanie wersji w połączeniu z asynchronicznym sprzątaniem w tle, a wybudzanie blokowanych kolejek jest napędzane przez strumień zmian i powiadomienia międzyrdzeniowe.
- Tokenizacja chińska i wyszukiwanie pełnotekstowe: zarówno wyszukiwanie pełnotekstowe SQL, jak i Valkey Search wykorzystują [mcut](https://crates.io/crates/mcut) do tokenizacji języka chińskiego oraz [lexf](https://crates.io/crates/lexf) do normalizacji form leksykalnych w celu budowania indeksów odwróconych.

## Mapa drogowa: MariaDB i Oracle

Zakres dostawy użytkowniczej w tej fazie obejmuje PostgreSQL, Valkey oraz wspólne komponenty bazowe. Protokoły, dialekty, widoki systemowe, replikacja i zestawy zgodności dla MariaDB i Oracle pozostają w repozytorium oraz bramkach testów regresyjnych, lecz nie są częścią domyślnego wydania:

- Domyślne cechy Cargo dla `app/srv` i `app/embed` obejmują wyłącznie `pg`, `valkey`, `builtin_all` i `pg_abi`; budowanie MariaDB lub Oracle wymaga jawnego włączenia cechy `mariadb` lub `oracle`.
- Konfiguracje kontenerów i lokalnego środowiska deweloperskiego domyślnie ustawiają `mariadb.enabled` i `oracle.enabled` na `false`; dedykowane konfiguracje integracyjne mogą je ponownie aktywować.
- Odpowiednie karty zadań znajdują się w katalogu `issue/next/`, pogrupowane według kategorii: zestawy zgodności, administracja, replikacja, aplikacje ekosystemu i wydajność. Bieżąca gałąź główna nie przypisała im równoległych kanałów deweloperskich.
- `./test.sh` i `./sh/clippy.sh` nadal używają `--all-features`, dlatego istniejące testy dla obu silników pełnią rolę bramek testów regresyjnych, a nie bieżącego celu akceptacyjnego.

Aby je ponownie aktywować, należy najpierw ukończyć zaległe zadania P0/P1 dla PostgreSQL, Valkey i wspólnych komponentów bazowych, zapewnić co najmniej jedną powtarzalną ścieżkę akceptacji dla rzeczywistej aplikacji oraz potwierdzić, że nie będą ponownie wykorzystywać wspólnego wykonawcy ani ścieżki protokołu.

## Struktura modułów

- `core/`: podstawowe typy niezależne od protokołu, kodowanie arytmetyczne, serializacja krotków, struktury wyszukiwania pełnotekstowego oraz wektorowane obliczanie wyrażeń.
- `net/`: współdzielone prymitywy sieciowe między protokołami i składanie nasłuchiwaczy.
- `kv/`: zunifikowany interfejs magazynowania (`spi`), formaty kompaktowe, lokalny silnik LSM, transakcje MVCC, routing partycji, RPC i asynchroniczna kompresja.
- `engine/`: metadane katalogu, AutoID, indeksy, magazynowanie transakcji, DDL online, partycjonowanie, wyszukiwanie pełnotekstowe, katalog organizacji, rozliczanie zużycia i przechwytywanie zmian.
- `sql/`: dialekt SQL, pośrednia postać (IR), optymalizacja planów, wykonawca, maszyna wirtualna i wyzwalacze.
- `db/pg/`: protokół PostgreSQL, analiza składniowa, wiązanie, dostęp sieciowy, silnik, widoki systemowe i replikacja logiczna.
- `db/valkey/`: protokół Valkey, magazynowanie, serwer, replikacja, kolejki, Lua, JSON i wyszukiwanie.
- `db/mariadb/`, `db/oracle/`: protokoły i implementacje MariaDB oraz Oracle w mapie drogowej.
- `plugin/`: wbudowane rozszerzenia (pluginy) i adapter kompatybilny z PG C ABI.
- `app/`: osadzony runtime, procesy serwisowe, interfejs administracyjny i narzędzia linii komend.
- `dev/`: dwójniki testowe i runtime pomocnicze do celów deweloperskich.
- `tests/`: oceny zgodności rdzenia oraz testy przypadków weryfikacji ukończonego cyklu (end-to-end).

## Szybki start z kontenerami

Sklonuj osobne [repozytorium wdrażania kontenerowego AnyDB](https://github.com/anydb-run/docker), aby w jednym kroku uruchomić lokalny węzeł pojedynczy lub środowisko deweloperskie z wbudowaną konsolą:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalny serwis pojedynczego węzła (trwałe dane zamontowane w ./data/anydb)
./up.js

# lub uruchom jednoklikowe lokalne środowisko deweloperskie, zawierające bezhasłowe konsole pgAdmin 4, phpMyAdmin i DbGate
./dev.js
```

W przypadku sieci w Chinach kontynentalnych można zamiast tego użyć adresu AtomGit `https://atomgit.com/anydb/docker.git`; więcej informacji o opcjach konfiguracji i parametrach znajduje się w [docker](https://atomgit.com/anydb/docker).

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

W katalogu głównym repozytorium uruchom `./test.sh`, aby włączyć wszystkie funkcje, wykonać standardowe testy i podsumować niepowodzenia. Podczas prac programistycznych używaj `-p` do wyboru pakietu i `--test` do wyboru grupy testów, aby uniknąć kompilowania niepowiązanych testów. Na końcu można dodać fragment nazwy przypadku testowego.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Przypadki testowe uprawnień, poleceń, sieci, potoków i przechowywania dla Valkey znajdują się odpowiednio w katalogach `access`, `command`, `network`, `pipeline` i `storage`. Nowe przypadki testowe umieszczaj w odpowiednich katalogach i rejestruj moduły w `main.rs`. Testy wymagające niezależnego globalnego alokatora kompiluj osobno.

Interfejsy zarządzania mają osobny obszar roboczy; uruchom `./app/admin/test.sh`, aby sprawdzić lokalne uprawnienia oraz odczyt i zapis zużycia. Dodanie `--all` pozwala jednocześnie zweryfikować rzeczywiste otwieranie baz danych, grupy obliczeniowe i procesy pomiarowe; wymaga to wcześniejszego zbudowania `anydbd`.

### Konfiguracja

Pliki konfiguracyjne są w formacie [NestedText](https://nestedtext.org/) i są parsowane przez [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: przedrostek przestrzeni kluczy wspólny dla wszystkich silników.
- `node_id`: globalnie unikalny numer węzła.
- `auto_create_keyspace`: czy automatycznie utworzyć przestrzeń kluczy, jeśli nie istnieje.
- `worker_core_cnt`: Liczba rdzeni roboczych. System automatycznie przydzieli dodatkowy rdzeń infrastrukturalny do obsługi CDC i GC.
- `admin_listen`: Adres nasłuchu interfejsu zarządzania i metryk monitorowania.
- `default_org_timeout`: Domyślny szablon limitu czasu dla nowo utworzonych organizacji, w milisekundach (`0` oznacza brak limitu).
- `tls_mode`: Tryb bezpieczeństwa transmisji; obsługiwane są `disabled`, `allow` i `require`, przy czym dwa ostatnie wymagają jednoczesnej konfiguracji `tls_cert` i `tls_key`.
- `pg`、`mariadb`、`oracle`、`valkey`: Niezależne sekcje konfiguracyjne poszczególnych silników; `enabled` steruje włączaniem nasłuchu, a `plain_listen` konfiguruje adres nasłuchu dla połączeń niezaszyfrowanych.
- `valkey.inline_value_max_byte`: Maksymalny rozmiar wartości przechowywanej inline; po jego przekroczeniu dane trafiają do ścieżki fragmentowanej.

## Prekompilowane wydanie i budowa międzyplatformowa

Przy każdym wypuszczeniu etykiety `pg-v*` workflow w kontenerze Linux równolegle buduje pakiety wydania dla sześciu konfiguracji celowych (Linux, macOS i Windows/MSVC: `anydb.pg-<os>-<arch>.tar.zst` oraz `SHA256SUMS.txt`) i publikuje je w GitHub Releases.

Lokalna symulacja budowy, weryfikacja i proces wydania jednym kliknięciem:

```bash
# Lokalne krzyżowe kompilowanie w Dockerze i weryfikacja wszystkich celów (domyślnie repozytorium obrazów z ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Podgląd lub wykonanie wydania jednym kliknięciem (aktualizacja VERSION, commit, tag i push do GitHub przez SSH)
./dist.js --dry-run
./dist.js
```

Opisy warstwowych zmiennych środowiskowych (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), regularnego odświeżania obrazów oraz skryptów workflow znajdziesz w [Wydanie międzyplatformowe i ciągła integracja](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Informacje o testach obciążeniowych i wynikach porównawczych można znaleźć w [bench](https://atomgit.com/anydb/bench).
