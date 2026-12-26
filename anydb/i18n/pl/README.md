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

AnyDB to rozproszona baza danych wieloprotołowa pisana w całości w Rust. Opiera się na kluczach [TiKV](https://github.com/tikv/tikv)

Integruje wiele protokołów w ujednoliconej, rozproszonej warstwie przechowywania, wielodzierżawczej i metryczno-pomiarowej, eliminując konieczność utrzymania niezależnych klastrów dla poszczególnych silników. Obsługuje płynne skalowanie poziome do dziesiątek milionów i pozwala utrzymywać miliony nieaktywnych połączeń.

Oprócz pracy jako niezależna baza główna, AnyDB może być bezpośrednio podłączona jako replika istniejącej bazy głównej PostgreSQL (PG) lub Valkey (Redis), służąc do kopii zapasowych w odległych lokalizacjach, odciążania analiz tylko-do-odczytu oraz migracji przyrostowych. Analogiczne możliwości dla MariaDB i Oracle pozostają na etapie planowania.

## Obsługa protokołów

PostgreSQL i Valkey są domyślnie włączone po stronie serwera, a ich zakres można dostosować za pomocą znaczników cech Cargo. MariaDB i Oracle nie należą do domyślnego zbioru cech i wymagają jawnego włączenia. Każdy protokół nasłuchuje na dedykowanym porcie, a jego własną przestrzeń kluczy izoluje konfigurowalny prefiks, dzięki czemu pojedynczy klast TiKV może obsługiwać wiele instancji AnyDB bez wzajemnych interferencji.

| Protokół | Port domyślny | Znacznik cechy | Domyślny stan | Zakres zgodności i replikacji |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Włączony | Protokół PostgreSQL 19 oraz dwukierunkowa replikacja logiczna oparta na `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Włączony | Protokół Valkey 9.2 (domyślnie RESP2, uaktualnienie do RESP3 przez `HELLO 3`), Lua 5.1/funkcje (domyślnie RESP2, RESP3 włączane przez `setresp(3)`) oraz replikacja `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Wyłączony, w planach | Protokół MariaDB 13.2 oraz dwukierunkowa replikacja Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Wyłączony, w planach | Semantyka oparta na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokół TNS oraz logiczny strumień zmian |

Testy regresyjne end-to-end obejmujące zgodność z kluczowymi workflow otwartego oprogramowania i narzędzi administracyjnych – szczegóły w [compat](https://atomgit.com/anydb/compat).

## Replikacja i kopie zapasowe w odległych lokalizacjach

Poprzez pobieranie natywnych strumieni replikacji poszczególnych protokołów, AnyDB synchronizuje dane w trybie replikacji bez konieczności modyfikacji istniejącej bazy głównej ani kodu aplikacji:

- Kopia zapasowa DR w odległej lokalizacji: subskrypcja zmian z bazami głównymi w różnych centrach danych i ich scentralizowane utrwalanie w tym samym klastrze TiKV.
- Odciążanie obciążeń tylko-do-odczytu i raportów: przetwarzanie zapytań biznesowych tylko-do-odczytu, eksportu statystyk oraz pobierania kopii zapasowych w celu odciążenia źródlowej bazy głównej.
- Zapobieganie pętlom dwukierunkowym i przełączanie etapowe: identyfikatory źródła transakcji zapobiegają pętlom replikacji, a także umożliwiają porównywanie podwójnych zapisów i ćwiczenia przełączenia podczas migracji.

## Wielodostępność i zarządzanie

- Izolacja organizacji i baz danych: obsługa identyfikatorów organizacji `u64` i identyfikatorów baz danych `u64`. Nieaktywna organizacja zużywa jedynie ok. 1 KB metadanych i nie przypisuje dedykowanych wątków ani pustych Regionów.
- Harmonogram połączeń i odwadnianie stanu: dzięki [hio](https://crates.io/crates/hio) – wiązanie do rdzenia i beblokadowa pętla zdarzeń sieciowych. Stan nieaktywnych połączeń może być odwodniony i wstrzymany, co pozwala utrzymać bazowy poziom pamięci w rozsądnych granicach.
- Czteropoziomowe zarządzanie timeoutami: najmniejsza wartość niezerowa na poziomach organizacji, bazy danych, użytkownika i sesji stanowi górną granicę timeoutu, narzucając jednolite ograniczenia dla wolnych zapytań i długich transakcji.
- Metrykowanie zużycia i rozliczanie kosztów: bieżące statystyki odczytu, zapisu, obliczeń i zużycia pamięci dla organizacji, baz danych i użytkowników, co ułatwia budowę systemów rozliczeniowych dla wielu organizacji.

## Kontenery danych ultradużej skali i tokenizacja języka chińskiego

- Przechowywanie kontenerów na poziomie setek milionów: kontenery Hash, Set, ZSet, List, Stream i Bitmap w Valkey (Redis) są rozkładane na wersjonowane podklucza i zapisywane w TiKV. Usuwanie dużych kontenerów odbywa się przez przełączanie wersji w połączeniu z asynchronicznym sprzątaniem w tle, a wybudzanie blokowanych kolejek jest sterowane przez strumienie zmian i powiadomienia międzyrdzeniowe.
- Tokenizacja chińska i wyszukiwanie pełnotekstowe: zarówno wyszukiwanie pełnotekstowe SQL, jak i Valkey Search wykorzystują [mcut](https://crates.io/crates/mcut) do tokenizacji języka chińskiego oraz [lexf](https://crates.io/crates/lexf) do normalizacji form leksykalnych w celu budowania indeksów odwróconych.

## Mapa drogowa: MariaDB i Oracle

Zakres dostawy użytkowniczej w tej fazie obejmuje PostgreSQL, Valkey oraz wspólne komponenty bazowe. Protokoły, dialekty, widoki systemowe, replikacja i zestawy zgodności dla MariaDB i Oracle pozostają w repozytorium oraz bramkach testów regresyjnych, lecz nie są częścią domyślnego wydania:

- Domyślne cechy Cargo dla `app/srv` i `app/embed` obejmują wyłącznie `pg`, `valkey`, `builtin_all` i `pg_abi`; budowanie MariaDB lub Oracle wymaga jawnego włączenia cechy `mariadb` lub `oracle`.
- Konfiguracje kontenerów i lokalnego środowiska deweloperskiego domyślnie ustawiają `mariadb.enabled` i `oracle.enabled` na `false`; dedykowane konfiguracje integracyjne mogą je ponownie aktywować.
- Odpowiednie karty zadań znajdują się w katalogu `issue/next/`, pogrupowane według kategorii: zestawy zgodności, administracja, replikacja, aplikacje ekosystemu i wydajność. Bieżąca gałąź główna nie przypisała im równoległych kanałów deweloperskich.
- `./test.sh` i `./sh/clippy.sh` nadal używają `--all-features`, dlatego istniejące testy dla obu silników pełnią rolę bramek testów regresyjnych, a nie bieżącego celu akceptacyjnego.

Aby je ponownie aktywować, należy najpierw ukończyć zaległe zadania P0/P1 dla PostgreSQL, Valkey i wspólnych komponentów bazowych, zapewnić co najmniej jedną powtarzalną ścieżkę akceptacji dla rzeczywistej aplikacji oraz potwierdzić, że nie będą ponownie wykorzystywać wspólnego wykonawcy ani ścieżki protokołu.

## Struktura modułów

| Katalog | Odpowiedzialność |
| --- | --- |
| `core/` | Typy niezależne od protokołu, kodowanie i dekodowanie ramek, kodowanie arytmetyczne, serializacja krotek, struktury bazowe wyszukiwania pełnotekstowego i wektoryzowana ewaluacja wyrażeń |
| `net/` | Wspólne prymitywy sieciowe między protokołami i składanie nasłuchiwarek |
| `kv/` | Warstwa transportu gRPC TiKV, współprocesory, kontrola przepływu, uchwyty Keyspace i koordynacja transakcji |
| `engine/` | Metadane katalogów, AutoID, indeksy, przechowywanie transakcyjne, online DDL, partycjonowanie, wyszukiwanie pełnotekstowe, katalogi organizacji, metrykowanie zużycia i przechwytywanie zmian |
| `sql/` | Dialekty SQL, reprezentacja pośrednia, optymalizacja planów, wykonawca, maszyna wirtualna i wyzwalacze |
| `db/pg/` | Protokół PostgreSQL, parsowanie, wiązanie, dostęp sieciowy, silnik, widoki systemowe i replikacja logiczna |
| `db/valkey/` | Protokół Valkey, przechowywanie, serwer, replikacja, kolejki, Lua, JSON i wyszukiwanie |
| `db/mariadb/`、`db/oracle/` | Protokoły i implementacje MariaDB oraz Oracle z mapy drogowej |
| `plugin/` | Wbudowane wtyczki rozszerzające i adaptery zgodne z PG C ABI |
| `app/` | Osadzone środowisko uruchomieniowe, demony usług, interfejsy zarządzania i narzędzia wiersza poleceń |
| `dev/` | Testowe atrapy i pomocnicze środowisko uruchomieniowe do prac programistycznych |
| `tests/` | Przypadki testowe oceny zgodności rdzenia i weryfikacji end-to-end |

## Szybki start z kontenerami

Sklonuj niezależne [repozytorium wdrożenia kontenerowego AnyDB](https://github.com/anydb-run/docker), aby jednym poleceniem uruchomić klaster demonstracyjny lub lokalne środowisko programistyczne z wbudowanymi konsolami:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalny klaster rdzeniowy (dane trwale montowane w ./data/pd i ./data/tikv)
./up.js

# Lub uruchomienie jednym poleceniem lokalnego środowiska programistycznego, które zawiera konsole pgAdmin 4 i phpMyAdmin bez konieczności podawania hasła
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Wspólny dla wszystkich silników prefiks przestrzeni kluczy API v2.
- `node_id`: Globalnie unikalny identyfikator węzła obliczeniowego.
- `auto_create_keyspace`: Czy w przypadku braku przestrzeni kluczy automatycznie utworzyć ją przez PD.
- `worker_core_cnt`: Liczba rdzeni roboczych. System automatycznie przydzieli dodatkowy rdzeń infrastrukturalny do obsługi CDC i GC.
- `admin_listen`: Adres nasłuchu interfejsu zarządzania i metryk monitorowania.
- `default_org_timeout`: Domyślny szablon limitu czasu dla nowo utworzonych organizacji, w milisekundach (`0` oznacza brak limitu).
- `tls_mode`: Tryb bezpieczeństwa transmisji; obsługiwane są `disabled`, `allow` i `require`, przy czym dwa ostatnie wymagają jednoczesnej konfiguracji `tls_cert` i `tls_key`.
- `pg`、`mariadb`、`oracle`、`valkey`: Niezależne sekcje konfiguracyjne poszczególnych silników; `enabled` steruje włączaniem nasłuchu, a `plain_listen` konfiguruje adres nasłuchu dla połączeń niezaszyfrowanych.
- `valkey.inline_value_max_byte`: Maksymalny rozmiar wartości przechowywanej inline; po jego przekroczeniu dane trafiają do ścieżki fragmentowanej.
- `tikv.pd_endpoint_li`: Lista adresów węzłów PD oddzielonych przecinkami.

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
