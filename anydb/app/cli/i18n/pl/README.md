# anydb_cli

`anydb` to jednolity punkt wejścia wiersza poleceń anydb: pełni zarówno rolę interaktywnego klienta w czystym Rust dla PostgreSQL v3, jak i kompleksowego narzędzia operacyjnego do zarządzania organizacjami, bazami danych, rolami, replikacją i rozliczeniami. Plik binarny nosi nazwę `anydb`, crate — `anydb_cli`; celowo uniknięto zależności od `app/embed`, aby umożliwić równoległą budowę z silnikiem osadzonym.

Warstwa protokołu bezpośrednio wykorzystuje format ramek i transmisję TLS z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) oraz kodowanie/decodowanie pakietu startowego, SCRAM-SHA-256, `RowDescription` i `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Dostęp do

## Funkcje

- W jednordzeniowym runtime `hio` połączenia, TLS oraz żądania HTTP PD są przetwarzane na bieżącym rdzeniu; między wątkami nie ma współdzielenia stanu.
- `clap_args` obsługuje analizę argumentów wiersza poleceń i automatycznie udostępnia `--version` / `--help`; każda podkomenda ma własną stronę pomocy.
- `serde_nt` służy do odczytu konfiguracji NestedText; priorytet jest stały: wiersz poleceń > zmienne środowiskowe > plik `.nt` > wartości domyślne.
- Uwierzytelnianie obsługuje jawny tekst, MD5 oraz SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` służą do sterowania bezpieczeństwem transmisji; `--no-tls` ma najwyższy priorytet.
- Wyniki są zawsze wyprowadzane jako wyrównana tabela, CSV lub JSON; w JSON liczby całkowite, zmiennoprzecinkowe i wartości logiczne zachowują rodzimy typ, wszystkie pozostałe wartości są wyprowadzane jako ciągi znaków.
- Gdy serwer zwróci `42501`, proces zakończy się niez zerowym kodem wyjścia i wypisze konkretną wskazówkę HINT.

## Budowanie i uruchamianie

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Można też uruchomić bezpośrednio:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcje globalne

| Opcja | Opis |
| --- | --- |
| `--host <HOST>` | Adres PostgreSQL / anydbd, domyślnie `127.0.0.1` |
| `--port <PORT>` | Port, domyślnie `5432` |
| `--user <USER>` | Rola logowania, można zapisać w formacie `role@org` |
| `--password <PASSWORD>` | Hasło; jeśli nie podano, odczytywane z `PGPASSWORD` |
| `--database <DATABASE>` | Docelowa baza danych |
| `--org <ORG>` | Organizacja sesji; ma wyższy priorytet niż organizacja w `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefiks przestrzeni kluczy API v2, domyślnie `anydb` |
| `--pd <PD>` | Adres PD HTTP, domyślnie `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Wymusza transmisję jawą, ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; domyślnie `table` |
| `--config <PATH>` | Odczytuje plik konfiguracyjny `.nt` |

Jawnie podany `--keyspace-prefix` jest przekazywany do anydbd jako parametr startowy `keyspace`, a jednocześnie służy podkomendom `keyspace` / `doctor` do dostępu do PD API v2.

Trasowanie logowania jest spójne z `pg/server`:

1. `--org` jest przekazywany za pomocą parametru startowego `org` oraz `options=-c org=...`.
2. `--user role@org` przekazuje złożoną nazwę roli bezpośrednio do serwera do zanalizowania.
3. TLS SNI używa `--host`; gdy certyfikat pokrywa konwencję `<org>.domain`, serwer wyodrębni org z lewej etykiety hosta.

## Pliki konfiguracyjne

Przykład konfiguracji w formacie NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` służy jako wartość zapasowa dla `statement_timeout` tylko wtedy, gdy w `org create` / `org set-timeout` nie jawnie podano parametru timeoutu. CLI nie ustawia globalnego górnego limitu; realnie obowiązującym ograniczeniem jest najmniejsza wartość różna od zera spośród poziomów org, bazy danych, roli i sesji.

## Podkomendy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` można używać wielokrotnie. W trybie interaktywnym zdania kończą się `;`, a `\q`, `quit` lub `exit` zamykają sesję. `RowDescription` i `DataRow` są analizowane bezpośrednio na poziomie protokołu; tryb tabeli zbiera wiersze do obliczenia szerokości kolumn; formaty CSV / JSON są również obsługiwane.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` domyślnie wykonuje tylko operację ładowania; jeśli przestrzeń kluczy nie istnieje, można dodać `--auto-create`, aby wysłać żądanie `POST /pd/api/v2/keyspaces`. Gdy stan różni się od `ENABLED`, `state` zwraca niez zerowy kod wyjścia.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` wykonuje `SET anydb.org` w bieżącej sesji, ale ustawienie to nie jest zachowywane po zakończeniu procesu; w kolejnych poleceniach należy jawnie przekazać `--org acme`.

Parametry timeoutu obsługują sufiksy `ms`, `s`, `m`, `h` i `d`, generując `CREATE ORG ... WITH (...)` lub `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Gdy `SET` przekroczy bieżący limit organizacji lub wewnętrzny limit organizacji zostanie ustawiony na `0`, serwer zwraca `42501`; CLI wyświetla ten błąd bez zmian i sugeruje zmniejszenie wartości lub kontakt z `OrgAdmin`. `RESET` sprawia, że niższe poziomy ponownie dziedziczą limit organizacji.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role są przechowywane w `SYS_META_ROLE` (fizyczna tabela 14) i są izolowane per organizacja; role o tej samej nazwie są niewidoczne w innych organizacjach. `--conn-limit` i limity timeoutu są również ograniczone przez limit organizacji.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` wykonuje paginację klucza za pomocą `ORDER BY <pk>` (czyli `WHERE (pk...) > (last_pk...)`), obliczając 256-bitową deterministyczną wartość XOF (`ihash`) strumieniowo, wiersz po wierszu, przy stałej pamięci O(1). Każdy blok porównuje liczbę wierszy i wartość hash; przy pierwszym wykryciu rozbieżności wypisuje liczbę zweryfikowanych wierszy i zwraca niez zerowy kod wyjścia. `--sslmode` / `--no-tls` jest stosowane po obu stronach.

### `użycie` / `rozliczenia`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Zapytania tylko do odczytu na `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. Gdy globalny format to `table`, `export` automatycznie przełącza się na CSV; użycie `--format json` powoduje eksport do formatu JSON.

### `doktor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kolejno sprawdzane elementy: wersja PD, stan przestrzeni kluczy API v2, liczba Regionów, lista Store'ów (jeśli PD udostępnia `slow_score`, sprawdzany jest również), a także połączenie w tekście jawnym i odpowiedź `SSLRequest` dla portu PostgreSQL. Gdy detekcja PD, TiKV (liczba Regionów lub stan Store'ów) lub PostgreSQL zakończy się niepowodzeniem, albo gdy przestrzeń kluczy jest nieobecna/wyłączona, Store jest offline/tombstonowany, a `slow_score` przekracza 1, program zwróci kod wyjścia różny od zera; pełny output diagnostyczny zostanie jednak wygenerowany.

## Uwagi dotyczące TLS

- `disable`: wysyłany jest wyłącznie tekst jawny `StartupMessage`.
- `allow`: najpierw wysyłany jest tekst jawny `StartupMessage`; jeśli serwer odrzuci żądanie (np. zwracając `28000`), następuje ponowne połączenie i przejście na TLS przez `SSLRequest`. Zgodne z zachowaniem libpq.
- `prefer`: najpierw wysyłany jest `SSLRequest`; jeśli serwer go zaakceptuje, następuje przejście na TLS, a w przypadku odrzucenia lub niepowodzenia handshaku — powrót do połączenia w tekście jawnym.
- `require`: przejście na TLS jest wymagane, ale certyfikaty nie są weryfikowane (zgodnie ze semantyką libpq).
- `verify-ca`: weryfikowany jest łańcuch certyfikatów, ale nie nazwa hosta; `verify-full`: weryfikowane są zarówno łańcuch certyfikatów, jak i nazwa hosta. Najpierw odczytywane są certyfikaty korzeniowe z `SSL_CERT_FILE`; jeśli nie zostaną znalezione, kolejno próbowane są typowe systemowe pakiety certyfikatów (Debian, RHEL, Alpine i inne ścieżki), a ostatecznie następuje powrót do katalogu `SSL_CERT_DIR`.

## Znane ograniczenia

- `repl slot-status` zwraca surowy LSN z `pg_replication_slots`; opóźnienie end-to-end dla `pgoutput` i TiKV `ResolvedTs` wymaga bezpośredniego połączenia ze środowiskiem uruchomieniowym TiKV/CDC, a ten CLI nie ustanawia takiego połączenia.
- `doctor` raportuje stan PD, przestrzeni kluczy, całkowitą liczbę Regionów, stan zdrowia Store'ów (w tym `slow_score` dostarczany przez PD) oraz dostępność portu PG; wykrywanie rozkładu Regionów na poziomie tabeli i hotspotów wymaga dodatkowych interfejsów statystycznych PD.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Zakres testów:

- Analiza `clap_args`, priorytety konfiguracji `serde_nt`, `--sslmode` / `--no-tls` oraz format docelowy `role@org`.
- Generowanie SQL, analizowanie czasów trwania, formatowanie JSON/CSV oraz logika fragmentacji haszowej.
- Lekki symulator odpowiedzi PG Wire oparty na nasłuchiwaczu `pg/net`: obsługuje uwierzytelnianie w tekście jawnym i SCRAM-SHA-256, `shell -c`, `billing current`, weryfikację transparentnego przekazywania DDL `org create` oraz transparentne przekazywanie `42501`.
- `sslmode=allow`: po odrzuceniu połączenia w tekście jawnym z powodu błędu `28000` następuje ponowne połączenie i przejście na TLS; nawet w przypadku błędu `hash_page` połączenie może być ponownie wykorzystane.
- Symulowane są punkty końcowe PD i PG w celu zweryfikowania, czy `doctor` zwraca kod wyjścia różny od zera, gdy Store jest offline lub przeciążony, brakuje informacji o liczbie Regionów albo wymagane TLS zostaje odrzucone.
