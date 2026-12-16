# anydb_cli

`anydb` to zunifikowany punkt wejścia wiersza poleceń dla anydb: jest zarówno interaktywnym klientem w czystym Rust dla PostgreSQL v3, jak i kompleksowym narzędziem operacyjnym do zarządzania organizacjami, bazami danych, rolami, replikacją i rozliczeniami. Plik binarny nazywa się `anydb`, crate nosi nazwę `anydb_cli` i celowo unika zależności od `app/embed`, aby można go było kompilować równolegle z silnikiem osadzonym.

Warstwa protokołu bezpośrednio wykorzystuje formatowanie i transport TLS z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) oraz pakiety inicjalizacyjne, SCRAM-SHA-256, kodowanie/dekodowanie `RowDescription` i `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Polecenia dotyczące keyspace i sprawdzania stanu są dostępne przez PD HTTP API v2 i nie wymagają uruchamiania środowiska wykonawczego klienta TiKV.

## Funkcje

- W środowisku wykonawczym `hio` z jednym rdzeniem połączenia, TLS i żądania PD HTTP są obsługiwane na bieżącym rdzeniu, bez współdzielonego stanu między wątkami.
- `clap_args` obsługuje parsowanie wiersza poleceń i automatycznie generuje `--version` / `--help`; każda podkomenda ma własną dedykowaną stronę pomocy.
- `serde_nt` odczytuje konfigurację NestedText; priorytet jest ustalony następująco: wiersz poleceń > zmienne środowiskowe > `.nt` > wartości domyślne.
- Uwierzytelnianie obsługuje tekst jawny, MD5 oraz SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` oraz `--no-tls` kontrolują zabezpieczenia transportu; `--no-tls` ma najwyższy priorytet.
- Wyniki są jednolicie wyświetlane jako wyrównane tabele, pliki CSV lub JSON; w formacie JSON liczby całkowite, zmiennoprzecinkowe i wartości logiczne zachowują swoje natywne typy, podczas gdy wszystkie pozostałe wartości są emitowane jako ciągi znaków.
- Gdy serwer zwróci `42501`, proces kończy działanie z kodem różnym od zera i wyświetla praktyczną podpowiedź HINT.

## Budowanie i uruchamianie

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Można go również uruchomić bezpośrednio:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcje globalne

| Opcja | Opis |
| --- | --- |
| `--host <HOST>` | Adres PostgreSQL / anydbd, domyślnie `127.0.0.1` |
| `--port <PORT>` | Port, domyślnie `5432` |
| `--user <USER>` | Rola logowania, którą można podać w formacie `role@org` |
| `--password <PASSWORD>` | Hasło; jeśli nie zostanie podane, odczytuje `PGPASSWORD` |
| `--database <DATABASE>` | Docelowa baza danych |
| `--org <ORG>` | Organizacja sesji; ma pierwszeństwo przed organizacją w `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefiks keyspace dla API v2, domyślnie `anydb` |
| `--pd <PD>` | Adres PD HTTP, domyślnie `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Wymuś przesyłanie danych w postaci jawnej, ignorując `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; domyślnie `table` |
| `--config <PATH>` | Odczytuje plik konfiguracyjny `.nt` |

Jawnie podany parametr `--keyspace-prefix` jest przekazywany do anydbd jako parametr startowy `keyspace` i jednocześnie używany przez podkomendy `keyspace` / `doctor` do uzyskiwania dostępu do PD API v2.

Routing logowania jest zgodny z `pg/server`:

1. Parametr `--org` jest przekazywany za pomocą parametru startowego `org` oraz `options=-c org=...`.
2. `--user role@org` przekazuje złożoną nazwę roli bezpośrednio do serwera w celu jej rozstrzygnięcia.
3. TLS SNI wykorzystuje `--host`; gdy certyfikat nadpisuje konwencję `<org>.domain`, serwer identyfikuje organizację na podstawie lewostronnej etykiety.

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

`default_org_timeout` służy jako wartość zapasowa dla `statement_timeout` wyłącznie wtedy, gdy w poleceniach `org create` / `org set-timeout` nie określono jawnie żadnych parametrów czasu oczekiwania. Wiersz poleceń nie narzuca globalnego sztywnego limitu; faktyczna granica jest określana przez najmniejszą niezerową wartość spośród warstw organizacji, bazy danych, roli i sesji.

## Podkomendy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Opcja `-c` może być używana wielokrotnie. W trybie interaktywnym instrukcje kończą się znakiem `;`, a polecenia `\q`, `quit` lub `exit` kończą sesję. `RowDescription` i `DataRow` są parsowane bezpośrednio przez warstwę protokołu; tryb tabelaryczny zbiera wiersze w celu obliczenia szerokości kolumn; obsługiwane są również formaty CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Polecenie `load` domyślnie wykonuje jedynie operację ładowania; jeśli przestrzeń kluczy nie istnieje, należy dodać `--auto-create`, aby wysłać żądanie `POST /pd/api/v2/keyspaces`. Polecenie `state` zwraca kod wyjścia różny od zera, gdy stan nie wynosi `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Polecenie `org use` wykonuje instrukcję `SET anydb.org` w bieżącej sesji i nie zachowuje ustawienia po zakończeniu procesu; kolejne polecenia powinny jawnie określać `--org acme`.

Parametry przekroczenia czasu obsługują przyrostki `ms`, `s`, `m`, `h` i `d`, generując `CREATE ORG ... WITH (...)` lub `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Gdy polecenie `SET` przekracza bieżący limit organizacji lub ustawia limit wewnątrzorganizacyjny na `0`, serwer zwraca kod `42501`; CLI wyświetla go bez zmian i sugeruje obniżenie wartości lub skontaktowanie się z `OrgAdmin`. Polecenie `RESET` powoduje, że warstwa podrzędna ponownie odziedziczy limit organizacji.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role są przechowywane w `SYS_META_ROLE` (tabela fizyczna 14) i izolowane według organizacji; rola o tej samej nazwie jest niewidoczna w innych organizacjach. Ograniczenia `--conn-limit` oraz limity czasu są również ograniczone przez gór

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` wykonuje paginację zbioru kluczy za pomocą `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), obliczając strumieniowo hasz XOF o długości 256 bitów (`ihash`) wiersz po wierszu, zużywając pamięć O(1). Każdy blok porównuje liczbę wierszy i hasz; przy pierwszej rozbieżności wyświetla liczbę zweryfikowanych wierszy i zwraca kod wyjścia różny od zera. Opcje `--sslmode` / `--no-tls` są stosowane jednocześnie po obu stronach.

### `użycie` / `rozliczenia`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Zapytania tylko do odczytu wobec `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. Polecenie `export` automatycznie przełącza się na format CSV, gdy globalny format to `table`; użyj `--format json`, aby eksportować jako JSON.

### `doktor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kolejno sprawdza wersję PD, status przestrzeni kluczy API v2, liczbę Regionów, listę Store (w tym `slow_score`, jeśli jest dostarczany przez PD) oraz łączność w postaci zwykłego tekstu i odpowiedź `SSLRequest` na porcie PostgreSQL. Kod wyjścia różny od zera jest zwracany, gdy testy PD, TiKV (liczba Regionów lub status Store) albo PostgreSQL nie powiodą się, lub gdy przestrzeń kluczy nie istnieje albo jest wyłączona, Store jest offline lub oznaczony jako usunięty, albo `slow_score` przekracza 1; pełny wynik diagnostyczny jest nadal generowany.

## Uwagi dotyczące TLS

- `disable`: Wysyła wyłącznie `StartupMessage` w postaci zwykłego tekstu.
- `allow`: Najpierw wysyła `StartupMessage` w postaci zwykłego tekstu; jeśli serwer go odrzuci (np. kod `28000`), ponownie nawiązuje połączenie i przechodzi na TLS za pomocą `SSLRequest`. Zgodne z libpq.
- `prefer`: Najpierw wysyła `SSLRequest`; przechodzi na TLS, jeśli serwer go zaakceptuje, a w przypadku odrzucenia lub niepowodzenia uzgadniania wraca do postaci zwykłego tekstu.
- `require`: Przejście na TLS jest obowiązkowe, ale certyfikat nie jest weryfikowany (zgodnie z semantyką libpq).
- `verify-ca`: Weryfikuje łańcuch certyfikatów, ale nie nazwę hosta; `verify-full`: weryfikuje zarówno łańcuch, jak i nazwę hosta. Certyfikat korzeniowy jest najpierw odczytywany z `SSL_CERT_FILE`; w przeciwnym razie kolejno sprawdzane są standardowe pakiety systemowe (Debian, RHEL, Alpine i inne ścieżki), a ostatecznie stosowany jest katalog `SSL_CERT_DIR`.

## Znane ograniczenia

- `repl slot-status` zwraca surowe LSN z `pg_replication_slots`; opóźnienie end-to-end dla `pgoutput` oraz `ResolvedTs` w TiKV wymaga bezpośredniego połączenia z runtime TiKV/CDC, którego to narzędzie wiersza poleceń nie nawiązuje.
- `doctor` raportuje stan PD, przestrzeni kluczy, całkowitą liczbę Regionów, kondycję Store (w tym `slow_score` udostępniane przez PD) oraz dostępność portu PG; rozkład Regionów na poziomie poszczególnych tabel i wykrywanie punktów krytycznych wymagają dodatkowych interfejsów statystyk PD.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Zasięg testów:

- Parsowanie `clap_args`, priorytet konfiguracji `serde_nt`, opcje `--sslmode` / `--no-tls` oraz formatowanie celu w postaci `role@org`.
- Generowanie SQL, parsowanie czasu trwania, formatowanie JSON/CSV oraz logika dzielenia na fragmenty haszujące.
- Lekki mockowy odpowiednik protokołu PG Wire zbudowany na nasłuchiwaczu `pg/net`: uwierzytelnianie w postaci zwykłego tekstu i SCRAM-SHA-256, polecenie `shell -c`, walidacja przepustowa DDL `billing current` i `org create` oraz przepuszczenie kodu `42501`.
- `sslmode=allow` ponownie nawiązuje połączenie i przechodzi na TLS po odrzuceniu zwykłego tekstu kodem `28000`; połączenie pozostaje wielokrotnego użytku po wystąpieniu błędu `hash_page`.
- Symuluje punkty końcowe PD i PG w celu zweryfikowania, czy `doctor` zwraca kod wyjścia różny od zera, gdy Store jest niedostępny lub przeciążony, brakuje informacji o liczbie regionów lub żądane TLS jest odrzucane.
