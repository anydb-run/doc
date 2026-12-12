# anydb_cli

`anydb` jest zjednoczonym punktem wejścia wiersza poleceń anydb: zarówno interaktywnym klientem PostgreSQL v3 w całości zaimplementowanym w Rust, jak i kompleksowym narzędziem operacyjnym do obsługi dzierżawców, baz danych, ról, replikacji i rozliczeń. Nazwa pliku wykonywalnego to `anydb`, nazwa crate to `anydb_cli`; celowo nie zależy od `app/embed`, dzięki czemu można go budować równolegle z silnikiem osadzonym.

Warstwa protokołu bezpośrednio wykorzystuje fragmentowanie i transmisję TLS z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) oraz pakiety inicjalizacyjne, SCRAM-SHA-256 i kodowanie/dekodowanie `RowDescription` i `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Komendy keyspace i inspekcji są realizowane przez PD HTTP API v2, bez konieczności uruchamiania czasu wykonania klienta TiKV.

## Funkcje

- Środowisko uruchomieniowe `hio` o jednym rdzeniu — połączenia, TLS i żądania PD HTTP są obsługiwane na bieżącym rdzeniu, bez współdzielonego stanu między wątkami.
- `clap_args` odpowiada za parsowanie wiersza poleceń i obsługuje automatyczne `--version` / `--help`; każda podkomenda posiada własną stronę pomocy.
- `serde_nt` odczytuje konfiguracje NestedText; priorytety są stałe: wiersz poleceń > zmienne środowiskowe > `.nt` > wartości domyślne.
- Uwierzytelnianie obsługuje cleartext, MD5 oraz SCRAM-SHA-256 (RFC 5802 / 7677).
- Opcje `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` kontrolują bezpieczeństwo transmisji; `--no-tls` ma najwyższy priorytet.
- Wyniki są jednolicie wyświetlane jako wyrównana tabela, plik CSV lub JSON; w JSON liczby całkowite, zmiennoprzecinkowe i wartości logiczne zachowują natywne typy, pozostałe dane są wyświetlane jako ciągi znaków.
- Gdy serwer zwraca `42501`, proces kończy działanie niezerowym kodem i wypisuje operacyjny HINT.

## Budowanie i uruchamianie

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Można również uruchomić bezpośrednio:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcje globalne

| Opcja | Opis |
| --- | --- |
| `--host <HOST>` | Adres PostgreSQL / anydbd, domyślnie `127.0.0.1` |
| `--port <PORT>` | Port, domyślnie `5432` |
| `--user <USER>` | Rola logowania, można zapisać jako `role@tenant` |
| `--password <PASSWORD>` | Hasło; jeśli nie podano, odczytywane z `PGPASSWORD` |
| `--database <DATABASE>` | Docelowa baza danych |
| `--tenant <TENANT>` | Dzierżawca sesji; ma priorytet nad dzierżawcą z `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefiks keyspace dla API v2, domyślnie `anydb` |
| `--pd <PD>` | Adres PD HTTP, domyślnie `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Wymusza tekst jawny, ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, domyślnie `table` |
| `--config <PATH>` | Odczytuje plik konfiguracyjny `.nt` |

Jawnie podany `--keyspace-prefix` jest wysyłany do anydbd jako parametr inicjalizacyjny `keyspace` i jednocześnie udostępniany podkomendom `keyspace` / `doctor` do dostępu do PD API v2.

Routing logowania jest zgodny z `pg/server`:

1. `--tenant` jest przekazywany przez parametr inicjalizacyjny `tenant` oraz `options=-c tenant=...`.
2. `--user role@tenant` przekazuje złożoną nazwę roli bezpośrednio do serwera w celu analizy.
3. TLS SNI wykorzystuje `--host`; gdy certyfikat jest nadpisywany według konwencji `<tenant>.domain`, serwer pobiera dzierżawcę na podstawie etykiety najdalej z lewej.

## Plik konfiguracyjny

Przykład konfiguracji NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` służy jako wartość zapasowa dla `statement_timeout` tylko wtedy, gdy podczas `tenant create` / `tenant set-timeout` nie podano jawnie żadnego parametru czasu oczekiwania. CLI nie narzuca żadnego globalnego sztywnego limitu; ostateczne ograniczenie jest obliczane jako najmniejsza niezerowa wartość spośród czterech poziomów: dzierżawcy, bazy danych, roli i sesji.

## Podkomendy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` można podawać wielokrotnie. W trybie interaktywnym instrukcje kończy się znakiem `;`, a wyjście następuje po `\q`, `quit` lub `exit`. `RowDescription` i `DataRow` są analizowane bezpośrednio przez warstwę protokołu; tryb tabelaryczny zbiera wiersze w celu obliczenia szerokości kolumn; formaty CSV / JSON są również obsługiwane.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` domyślnie tylko ładuje; gdy zasób nie istnieje, dodanie `--auto-create` wykonuje `POST /pd/api/v2/keyspaces`. `state` zwraca niezerowy kod wyjścia, gdy stan nie wynosi `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` wykonuje w bieżącej sesji `SET anydb.tenant`; zmiana nie jest zachowywana po zakończeniu procesu; kolejne komendy powinny jawnie podawać `--tenant acme`.

Parametry czasu oczekiwania obsługują przyrostki `ms`, `s`, `m`, `h`, `d`, generując `CREATE TENANT ... WITH (...)` lub `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Gdy `SET` przekracza limit bieżącego dzierżawcy lub ustawia limit wewnętrzny dzierżawcy na `0`, serwer zwraca `42501`; CLI wyświetla go bez zmian i sugeruje zmniejszenie wartości lub skontaktowanie się z `TenantAdmin`. `RESET` powoduje, że podpoziom ponownie dziedziczy limit dzierżawcy.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role są przechowywane w `SYS_META_ROLE` (fizyczna tabela 14) i izolowane według dzierżawcy; role o tej samej nazwie są niewidoczne w innych dzierżawcach. `--conn-limit` oraz limity czasu oczekiwania również podlegają górnemu limitowi dzierżawcy.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` wykonuje paginację keyset na podstawie `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), obliczając strumieniowo po wierszu 256-bitowy deterministyczny skrót XOF (`ihash`) przy zużyciu pamięci rzędu O(1). W każdym bloku porównywana jest liczba wierszy i skrót; w pierwszej rozbieżności wypisywana jest liczba zweryfikowanych wierszy i zwracany kod wyjścia różny od zera. Opcje `--sslmode` / `--no-tls` działają jednocześnie na obu końcach.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Zapytania tylko do odczytu: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` oraz `pg_billing_usage_daily`. Gdy globalny format `export` to `table`, dane są automatycznie eksportowane w formacie CSV; do eksportu JSON można użyć `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kolejno sprawdza wersję PD, stan keyspace w API v2, liczbę Regionów, listę Store (w tym `slow_score`, jeśli PD go udostępnia) oraz połączenie w czystym tekście z portem PostgreSQL i odpowiedź na `SSLRequest`. W przypadku niepowodzenia testu PD, TiKV (liczba Regionów lub stan Store) lub PostgreSQL, a także gdy keyspace nie istnieje, nie jest włączony, Store jest offline, ma status tombstone lub `slow_score` przekracza 1, program zwraca kod wyjścia różny od zera, ale wypisuje pełny wynik diagnostyczny.

## Informacje o TLS

- `disable`: wysyła wyłącznie komunikat `StartupMessage` w czystym tekście.
- `allow`: najpierw wysyła komunikat `StartupMessage` w czystym tekście; gdy serwer go odrzuci (np. kodem `28000`), ponownie nawiązuje połączenie i dokonuje aktualizacji do TLS za pomocą `SSLRequest`. Zachowanie zgodne z libpq.
- `prefer`: najpierw wysyła `SSLRequest`; gdy serwer go zaakceptuje, dokonuje aktualizacji do TLS, a w przypadku odrzucenia lub niepowodzenia uzgadniania wraca do czystego tekstu.
- `require`: aktualizacja do TLS jest obowiązkowa, ale certyfikaty nie są weryfikowane (zgodnie ze semantyką libpq).
- `verify-ca`: weryfikuje łańcuch certyfikatów, ale nie sprawdza nazwy hosta; `verify-full`: weryfikuje zarówno łańcuch certyfikatów, jak i nazwę hosta. Certyfikat korzeniowy jest odczytywany najpierw z `SSL_CERT_FILE`, a następnie z typowych systemowych zestawów certyfikatów (ścieżki dla Debian, RHEL, Alpine itp.), wreszcie z katalogu wskazanego przez `SSL_CERT_DIR`.

## Znane ograniczenia

- `repl slot-status` wypisuje surowe LSN z `pg_replication_slots`; pomiar opóźnienia end-to-end `pgoutput` oraz `ResolvedTs` w TiKV wymaga bezpośredniego połączenia z środowiskiem uruchomieniowym TiKV/CDC, którego ten CLI nie nawiązuje.
- `doctor` przedstawia informacje o PD, keyspace, całkowitej liczbie Regionów, kondycji Store (w tym `slow_score` udostępnianym przez PD) oraz dostępności portu PG; szczegółowy rozkład Regionów na poszczególne tabele oraz informacje o gorących punktach wymagają dodatkowych interfejsów statystycznych PD.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Zakres testów:

- Parsowanie `clap_args`, priorytety konfiguracji `serde_nt`, formatowanie opcji `--sslmode` / `--no-tls` oraz celu w formacie `role@tenant`.
- Generowanie SQL, parsowanie czasu trwania, formatowanie JSON/CSV oraz logika dzielenia danych na bloki pod kątem skrótu.
- Lekki mock-odpowiadacz protokołu PG Wire zbudowany na nasłuchiwaczu `pg/net`: uwierzytelnianie w czystym tekście i SCRAM-SHA-256, polecenie `shell -c`, `billing current`, weryfikacja DDL `tenant create` bez zmian oraz przekazywanie kodu `42501`.
- `sslmode=allow` po odrzuceniu jawnego połączenia kodem `28000` ponownie nawiązuje połączenie i eskaluje do TLS; po błędzie `hash_page` połączenie nadal można ponownie wykorzystać.
- Symuluje punkty końcowe PD i PG, weryfikując, że `doctor` zwraca niezerowy kod wyjścia w przypadku odłączonego lub przeciążonego Store, braku regionów lub odrzucenia wymaganego TLS.
