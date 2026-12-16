# AnyDB

AnyDB to rozproszona, wieloprotokołowa baza danych napisana w całości w języku Rust. Zbudowana w oparciu o magazyn klucz–wartość [TiKV](https://github.com/tikv/tikv) oraz bezblokowe planowanie zadań per rdzeń, obecnie oferuje PostgreSQL (PG) i Valkey (Redis) jako główną linię, jednocześnie stale wzmacniając wspólną infrastrukturę organizacji, katalogu, transakcji, indeksów i odśmiecania. Implementacje MariaDB (MySQL) i Oracle (IvorySQL) zachowują swój kod i testy, ale są domyślnie wyłączone i przeniesione do planu rozwoju.

Konsoliduje wiele protokołów w ramach jednej rozproszonej infrastruktury przechowywania, wielodostępności i rozliczeń, eliminując potrzebę utrzymywania osobnych klastrów dla różnych silników. Obsługuje również płynne skalowanie poziome do skali dziesiątek milionów i może obsługiwać miliony bezczynnych połączeń.

Oprócz działania jako samodzielna baza danych główna, AnyDB może być podłączona bezpośrednio jako replika istniejącej bazy głównej PostgreSQL (PG) lub Valkey (Redis) w celu tworzenia kopii zapasowych poza lokalizacją, odciążania analiz tylko do odczytu oraz migracji przyrostowej. Te same możliwości dla MariaDB i Oracle pozostają w planie rozwoju.

## Obsługa protokołów

PostgreSQL i Valkey są domyślnie włączone na serwerze i można je selektywnie wyłączyć za pomocą flag funkcji Cargo. MariaDB i Oracle nie należą do domyślnego zestawu funkcji i wymagają jawnego włączenia. Każdy protokół nasłuchuje na osobnym porcie i izoluje własną przestrzeń kluczy za pomocą konfigurowalnego prefiksu, co pozwala jednemu klastrowi TiKV hostować wiele instancji AnyDB bez wzajemnych zakłóceń.

| Protokół | Port domyślny | Flaga funkcji | Stan domyślny | Zakres kompatybilności i replikacji |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Włączony | Protokół PostgreSQL 19 i dwukierunkowa replikacja logiczna za pomocą `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Włączony | Protokół Valkey 9.2 (domyślnie RESP2, z możliwością przełączenia na RESP3 za pomocą `HELLO 3`), Lua 5.1/Funkcje (domyślnie RESP2, z możliwością włączenia RESP3 za pomocą `setresp(3)`) oraz replikacja `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Wyłączony, w planie rozwoju | Protokół MariaDB 11.8 i dwukierunkowa replikacja Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Wyłączony, w planie rozwoju | Semantyka oparta na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokół TNS oraz strumienie zmian logicznych |

Kompleksowe testy regresji obejmujące kompatybilność kluczowych scenariuszy z aplikacjami open-source i narzędziami administracyjnymi są dostępne w [compat](https://atomgit.com/anydb/compat).

## Repliki i kopie zapasowe poza lokalizacją

Dzięki pobieraniu natywnego strumienia replikacji każdego protokołu, AnyDB może synchronizować dane jako replika, nie modyfikując istniejących baz danych głównych ani kodu aplikacji:

- Kopia zapasowa odzyskiwania po awarii w innej lokalizacji: subskrybuj zmiany z nadrzędnej bazy głównej w innym centrum danych i przechowuj je centralnie w tym samym klastrze TiKV.
- Odciążenie odczytów i raportowania: obsługuj zapytania biznesowe tylko do odczytu, eksporty statystyczne oraz pobieranie kopii zapasowych, aby zmniejszyć obciążenie źródłowej bazy głównej.
- Zapobieganie pętlom dwukierunkowym i stopniowe przełączanie: wykorzystuj identyfikatory pochodzenia transakcji, aby zapobiec pętlom replikacji, z obsługą porównań podwójnego zapisu oraz prób przełączenia podczas migracji.

## Wielodostępność i zarządzanie

- Izolacja organizacji i baz danych: obsługuje identyfikatory organizacji `u64` oraz identyfikatory baz danych `u64`. Nieaktywna organizacja zużywa jedynie około 1 KB metadanych i nie otrzymuje dedykowanych wątków ani pustych regionów.
- Harmonogramowanie połączeń i odwodnienie: implementuje przypinanie do rdzeni oraz bezblokowe pętle zdarzeń sieciowych za pomocą [hio](https://crates.io/crates/hio). Stan nieaktywnych połączeń można odwodnić i zawiesić, aby utrzymać minimalny próg pamięci pod kontrolą.
- Czteropoziomowe zarządzanie przekroczeniem czasu: najmniejsza niezerowa wartość na poziomach organizacji, bazy danych, użytkownika i sesji jest używana jako limit czasu, zapewniając jednolite ograniczenia dla powolnych zapytań i długotrwałych transakcji.
- Mierzenie zużycia i alokacja kosztów: dostarcza statystyki w czasie rzeczywistym dotyczące odczytów i zapisów, zasobów obliczeniowych oraz pamięci masowej według organizacji, bazy danych i użytkownika, co ułatwia budowę systemu rozliczeń wieloorganizacyjnych.

## Kontenery na masową skalę i segmentacja słów w języku chińskim

- Przechowywanie setek milionów kontenerów: kontenery Hash, Set, ZSet, List, Stream i Bitmap w Valkey (Redis) są dzielone na wersjonowane podklucze i przechowywane w TiKV. Duże kontenery są usuwane poprzez przełączanie wersji w połączeniu z asynchronicznym sprzątaniem w tle, natomiast wybudzanie kolejek blokujących jest napędzane przez strumienie zmian i powiadomienia między rdzeniami.
- Segmentacja słów w języku chińskim i wyszukiwanie pełnotekstowe: zarówno wyszukiwanie pełnotekstowe w SQL, jak i Valkey Search wykorzystują [mcut](https://crates.io/crates/mcut) do segmentacji słów w języku chińskim oraz [lexf](https://crates.io/crates/lexf) do normalizacji form słów w celu budowania indeksów odwróconych.

## Plan rozwoju: MariaDB i Oracle

Zakres dostawy widoczny dla użytkownika w tej fazie obejmuje PostgreSQL, Valkey oraz wspólną bazę. Zestawy protokołu, dialektu, widoków systemowych, replikacji i kompatybilności dla MariaDB oraz Oracle pozostają w repozytorium i podlegają kontroli regresji, ale nie są częścią domyślnej dystrybucji:

- Domyślne funkcje Cargo w `app/srv` i `app/embed` zawierają wyłącznie `pg`, `valkey`, `builtin_all` oraz `pg_abi`; kompilacja MariaDB lub Oracle wymaga jawnego włączenia funkcji `mariadb` lub `oracle`.
- Konfiguracje kontenerowe i lokalne domyślnie ustawiają `mariadb.enabled` oraz `oracle.enabled` na `false`; dedykowane konfiguracje integracyjne mogą je ponownie włączyć.
- Karty zadań dotyczących tych komponentów znajdują się w `issue/next/`, pogrupowane według zestawu kompatybilności, administracji, replikacji, aplikacji ekosystemowych oraz wydajności. Obecna gałąź główna nie przydziela dla nich równoległych ścieżek.
- `./test.sh` i `./sh/clippy.sh` nadal używają `--all-features`, więc istniejące testy dla obu silników pozostają mechanizmem kontroli regresji, a nie obecnym celem akceptacji.

Ponowne włączenie wymaga uporządkowania kolejki zadań P0/P1 dla PostgreSQL, Valkey oraz wspólnej bazy, zapewnienia co najmniej jednej powtarzalnej ścieżki akceptacji opartej na rzeczywistej aplikacji oraz potwierdzenia, że komponenty te ponownie nie przejmą wspólnych ścieżek wykonawczych i protokołowych.

## Struktura modułów

| Katalog | Odpowiedzialność |
| --- | --- |
| `core/` | Typy niezależne od protokołu, kodowanie arytmetyczne, serializacja krotek oraz wektorowana ewaluacja wyrażeń |
| `codec/` | Narzędzia do kodowania binarnego i generowania kodu |
| `kv/` | Warstwa transportu gRPC TiKV, kontrola przepływu, obsługa Keyspace oraz koordynacja transakcji |
| `engine/` | Metadane katalogu, AutoID, indeksy, magazyn transakcyjny, DDL online, partycjonowanie oraz wyszukiwanie pełnotekstowe |
| `pg/` | Protokół sieciowy PostgreSQL, dostęp sieciowy, SPI, replikacja logiczna oraz serwer |
| `sql/` | Parsowanie SQL, optymalizator, generowanie planów wykonania, widoki systemowe, języki proceduralne oraz wyzwalacze |
| `plugin/` | Wbudowane wtyczki rozszerzeń oraz adaptery kompatybilności z ABI C dla PG |
| `app/` | Wbudowane środowisko uruchomieniowe, demon usługi oraz narzędzia wiersza poleceń |
| `tests/` | Podstawowe testy kompatybilności oraz kompleksowe przypadki testowe walidacji od początku do końca |

## Szybki start z kontenerami

Skopiuj samodzielne [repozytorium wdrożenia kontenerów AnyDB](https://github.com/anydb-run/docker), aby jednym kliknięciem uruchomić demonstracyjny klaster lub lokalne środowisko programistyczne z wbudowaną konsolą:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalny rdzeń klastra (trwałość danych zamontowana w ./data/pd i ./data/tikv)
./up.js

# Lub uruchom lokalne środowisko deweloperskie jednym kliknięciem z bezhasłowym pgAdmin 4 i konsolą phpMyAdmin
./dev.js
```

Dla sieci w Chinach kontynentalnych można zamiast tego użyć adresu AtomGit `https://atomgit.com/anydb/docker.git`; więcej informacji na temat opcji konfiguracji i parametrów można znaleźć w [docker](https://atomgit.com/anydb/docker).

## Budowanie i uruchamianie

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Pliki konfiguracyjne wykorzystują format [NestedText](https://nestedtext.org/) i są parsowane przez [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nazwa Keyspace w API v2.
- `auto_create_keyspace`: określa, czy w przypadku braku Keyspace ma zostać on automatycznie utworzony za pomocą PD.
- `worker_core_cnt`: liczba rdzeni roboczych. Jeden dodatkowy rdzeń infrastrukturalny jest automatycznie przydzielany dla CDC i GC.
- `plain_listen`: adres nasłuchu dla usług w tekście jawnym.
- `admin_listen`: adres nasłuchu dla interfejsu administracyjnego i metryk monitorujących.
- `default_org_timeout`: domyślny czas oczekiwania dla nowo utworzonych organizacji, w milisekundach (`0` oznacza brak limitu).
- `tls_mode`: tryb zabezpieczeń transportu; obsługiwane są wartości `disabled`, `allow` i `require`.
- `tikv.pd_endpoint_li`: lista adresów węzłów PD oddzielonych przecinkami.

Zobacz [bench](https://atomgit.com/anydb/bench), aby zapoznać się z testami obciążeniowymi i wynikami porównawczymi.
