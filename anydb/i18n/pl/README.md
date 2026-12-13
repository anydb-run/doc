# AnyDB

AnyDB to rozproszona, wieloprotokołowa baza danych napisana w czystym Rust, oparta na magazynie klucz-wartość [TiKV](https://github.com/tikv/tikv) i bezblokowym harmonogramowaniu per rdzeń; natywnie kompatybilna z czterema protokołami: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) i Valkey(Redis).

Zbiega wiele protokołów na wspólnym fundamencie rozproszonego magazynu, wielodostępności i rozliczania, eliminując potrzebę utrzymywania osobnych klastrów dla różnych silników; jednocześnie wspiera płynną skalę horyzontalną poniżej skali dziesiątek milionów oraz obsługę milionów połączeń w stanie bezczynności.

Poza działaniem jako samodzielna baza główna, AnyDB może być również bezpośrednio podłączona jako replika istniejących baz głównych PostgreSQL(PG), MariaDB(MySQL), Oracle i Valkey(Redis) – do zdalnego tworzenia kopii zapasowych, rozdzielenia ruchu analizy tylko do odczytu oraz migracji progresywnej.

## Obsługa protokołów

Serwer domyślnie włącza wszystkie protokoły; można je wycinać za pomocą przełączników cech Cargo. Każdy protokół nasłuchuje na osobnym porcie i izoluje własną przestrzeń Keyspace za pomocą konfigurowalnego prefiksu, dzięki czemu pojedynczy klaster TiKV może obsługiwać wiele niezależnych instancji AnyDB.

| Protokół | Port domyślny | Przełącznik cechy | Zakres kompatybilności i replikacji |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protokół PostgreSQL 19 i dwukierunkowa replikacja logiczna `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protokół MariaDB 11.8 i dwukierunkowa replikacja Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semantyka zgodna z [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokół TNS i strumień zmian logicznych |
| Valkey(Redis) | `6379` | `valkey` | Protokół Valkey 9.2 (domyślnie RESP2, z obsługą aktualizacji do RESP3 przez `HELLO 3`), Lua 5.1/Function (domyślnie RESP2, z obsługą RESP3 przez `setresp(3)`) oraz replikacja `PSYNC2`/AOF |

Kompleksowe testy regresyjne kompatybilności głównego przepływu z aplikacjami open source i narzędziami administracyjnymi znajdują się w [compat](https://atomgit.com/anydb/compat).

## Repliki i zdalne kopie zapasowe

Dzięki integracji z natywnymi strumieniami replikacji poszczególnych protokołów AnyDB może synchronizować dane jako replika bez modyfikacji istniejącej bazy głównej ani kodu aplikacji:

- Zdalne odzyskiwanie po awarii i kopie zapasowe: subskrypcja zmian w bazie głównej w innej lokalizacji międzycentrowej i centralne utrwalanie w tym samym klastrze TiKV.
- Rozdzielenie ruchu do odczytu i raportów: obsługa zapytań tylko do odczytu, eksportu statystyk i pobierania kopii zapasowych, co zmniejsza obciążenie bazy źródłowej.
- Dwukierunkowa ochrona przed pętlami i przełączanie stopniowe: identyfikacja źródła transakcji zapobiega replikacji w pętli; umożliwia porównywanie podwójnych zapisów podczas migracji oraz ćwiczenia przełączania.

## Wielodostępność i zarządzanie

- Izolacja najemców i baz danych: obsługa identyfikatorów najemców i baz danych na poziomie `u64`; pusty najemca zajmuje jedynie ok. 1 KB metadanych, bez przydzielania osobnych wątków ani pustych regionów.
- Harmonogramowanie połączeń i desekowanie: na bazie [hio](https://crates.io/crates/hio) realizowane jest powiązanie per rdzeń i bezblokowy cykl zdarzeń sieciowych; stan połączeń w trybie bezczynności może być deskowany i zatrzymywany w celu kontrolowania minimalnego pułapu pamięci.
- Czteropoziomowe zarządzanie przekroczeniem czasu: na poziomach najemcy, bazy danych, użytkownika i sesji wybierana jest najmniejsza niezerowa wartość jako górna granica czasu, co jednolicie ogranicza powolne zapytania i długotrwałe transakcje.
- Rozliczanie zużycia: w czasie rzeczywistym statystykowane jest zużycie odczytu, zapisu, obliczeń i pamięci na poziomie najemcy, bazy danych i użytkownika, co ułatwia budowę systemu rozliczeń wielodostępnych.

## Masowe kontenery i tokenizacja języka chińskiego

- Przechowywanie kontenerów w skali setek milionów: Hash, Set, ZSet, List, Stream i Bitmap w Valkey(Redis) są dzielone na wersjonowane podklucze i przechowywane w TiKV; usuwanie dużych kontenerów odbywa się przez przełączanie wersji i asynchroniczne czyszczenie w tle, a kolejki blokujące są budzone za pomocą strumieni zmian i komunikacji między rdzeniami.
- Tokenizacja języka chińskiego i wyszukiwanie pełnotekstowe: wyszukiwanie pełnotekstowe w SQL i wyszukiwanie w Valkey współdzielą tokenizację chińską [mcut](https://crates.io/crates/mcut) oraz normalizację form słów [lexf](https://crates.io/crates/lexf) do budowania odwróconych indeksów.

## Struktura modułów

| Katalog | Odpowiedzialność |
| --- | --- |
| `core/` | Typy niezależne od protokołu, kodowanie arytmetyczne, serializacja krotek i ewaluacja wektorowa wyrażeń |
| `codec/` | Kodowanie binarne i narzędzia do generowania kodu |
| `kv/` | Warstwa transportowa gRPC TiKV, kontrola przepływu, uchwyt Keyspace i koordynacja transakcji |
| `engine/` | Metadane katalogów, AutoID, indeksy, magazyn transakcyjny, online DDL, partycjonowanie i wyszukiwanie pełnotekstowe |
| `pg/` | Protokół liniowy PostgreSQL, dostęp sieciowy, SPI, replikacja logiczna i serwer |
| `sql/` | Analiza SQL, optymalizator, generowanie planów wykonania, widoki systemowe, języki proceduralne i wyzwalacze |
| `plugin/` | Wbudowane wtyczki rozszerzeń i adaptacja zgodna z ABI C dla PG |
| `app/` | Osadzony czas wykonania, demon usług i narzędzia wiersza poleceń |
| `tests/` | Testy oceny podstawowej kompatybilności i przypadki walidacji end-to-end |

## Szybkie uruchamianie kontenera

Wystarczy sklonować niezależne [repozytorium wdrożenia kontenerów AnyDB](https://github.com/anydb-run/docker), aby jednym poleceniem wypróbować demonstracyjny klaster lub lokalne środowisko deweloperskie z wbudowaną konsolą:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalny klaster demonstracyjny (dane są trwale zapisywane w ./data/pd i ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Lub uruchom lokalne środowisko deweloperskie jednym poleceniem z konsolą pgAdmin bez hasła
cd dev && ./up.js
```

W sieci chińskiej można zamiast tego użyć adresu AtomGit `https://atomgit.com/anydb/docker.git`; więcej informacji o konfiguracji i parametrach znajduje się w [docker](https://atomgit.com/anydb/docker).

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

Plik konfiguracyjny ma format [NestedText](https://nestedtext.org/) (parsowany przez [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nazwa Keyspace w API v2.
- `auto_create_keyspace`: czy w przypadku braku Keyspace ma być on automatycznie tworzony przez PD.
- `worker_core_cnt`: liczba rdzeni roboczych; dodatkowo automatycznie przydzielany jest 1 rdzeń infrastrukturalny do obsługi CDC i GC.
- `plain_listen`: adres nasłuchiwania usługi w tekście jawnym.
- `admin_listen`: adres nasłuchiwania interfejsu administracyjnego i metryk monitorowania.
- `default_tenant_timeout`: domyślny szablon przekroczenia czasu dla nowych najemców (w ms; `0` oznacza brak ograniczenia).
- `tls_mode`: tryb bezpieczeństwa transmisji; obsługiwane wartości: `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: lista adresów węzłów PD oddzielonych przecinkami.

Wyniki testów obciążeniowych i porównawczych znajdują się w [bench](https://atomgit.com/anydb/bench).
