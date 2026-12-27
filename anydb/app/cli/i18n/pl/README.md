# anydb_cli

`anydb` to ujednolicony punkt wejścia wiersza poleceń dla anydb: jest zarówno interaktywnym klientem w czystym Rust dla PostgreSQL v3, jak i narzędziem operacyjnym do zarządzania organizacjami, bazami danych, rolami, replikacją i rozliczeniami. Plik binarny nosi nazwę `anydb`, crate nazywa się `anydb_cli` i celowo unika zależności od `app/embed`, aby umożliwić równoległe budowanie z silnikiem wbudowanym.

Warstwa protokołu bezpośrednio wykorzystuje format ramek i transmisję TLS z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), a także kodowanie/dekodowanie pakietu inicjalizacyjnego, SCRAM-SHA-256, `RowDescription` i `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Funkcje

- W środowisku uruchomieniowym `hio` z jednym rdzeniem zarówno połączenia, jak i uzgadnianie TLS są obsługiwane na bieżącym rdzeniu, a poszczególne wątki nie współdzielą stanu.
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

Można również uruchomić bezpośrednio:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opcje globalne

- `--host <HOST>`: adres PostgreSQL / anydbd, domyślnie `127.0.0.1`
- `--port <PORT>`: port, domyślnie `5432`
- `--user <USER>`: rola logowania, można podać w formie `role@org`
- `--password <PASSWORD>`: hasło; jeśli nie zostanie podane, odczytywane jest z `PGPASSWORD`
- `--database <DATABASE>`: baza docelowa
- `--org <ORG>`: organizacja sesji; ma priorytet nad organizacją podaną w `role@org`
- `--keyspace-prefix <PREFIX>`: wspólny dla wszystkich silników prefiks przestrzeni kluczy, domyślnie `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: wymusza transmisję w postaci jawnej, ignorując `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; domyślnie `table`
- `--config <PATH>`: odczytuje plik konfiguracyjny `.nt`

Jawnie podany `--keyspace-prefix` jest przekazywany do anydbd jako parametr startowy `keyspace`.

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

Raportuje skonfigurowany prefiks przestrzeni kluczy i wybrany silnik (`--engine`), a przy włączonym `pg` sprawdza łączność w postaci jawnej na porcie PostgreSQL oraz odpowiedź `SSLRequest`. Gdy `--engine` ma nieprawidłową wartość, wykrywanie PostgreSQL nie powiedzie się lub przekroczy limit czasu, albo żądane TLS zostanie odrzucone, zwracany jest niezerowy kod wyjścia; pełny output diagnostyczny i tak zostanie wygenerowany.

## Uwagi dotyczące TLS

- `disable`: wysyłany jest wyłącznie tekst jawny `StartupMessage`.
- `allow`: najpierw wysyłany jest tekst jawny `StartupMessage`; jeśli serwer odrzuci żądanie (np. zwracając `28000`), następuje ponowne połączenie i przejście na TLS przez `SSLRequest`. Zgodne z zachowaniem libpq.
- `prefer`: najpierw wysyłany jest `SSLRequest`; jeśli serwer go zaakceptuje, następuje przejście na TLS, a w przypadku odrzucenia lub niepowodzenia handshaku — powrót do połączenia w tekście jawnym.
- `require`: przejście na TLS jest wymagane, ale certyfikaty nie są weryfikowane (zgodnie ze semantyką libpq).
- `verify-ca`: weryfikowany jest łańcuch certyfikatów, ale nie nazwa hosta; `verify-full`: weryfikowane są zarówno łańcuch certyfikatów, jak i nazwa hosta. Najpierw odczytywane są certyfikaty korzeniowe z `SSL_CERT_FILE`; jeśli nie zostaną znalezione, kolejno próbowane są typowe systemowe pakiety certyfikatów (Debian, RHEL, Alpine i inne ścieżki), a ostatecznie następuje powrót do katalogu `SSL_CERT_DIR`.

## Znane ograniczenia

- `repl slot-status` wyświetla surowe LSN z `pg_replication_slots`; opóźnienie end-to-end dla `pgoutput` i poziomu wodnego replikacji należy sprawdzać bezpośrednio w czasie pracy replikacji serwera.
- `doctor` sprawdza dostępność węzłów, uzgadnianie TLS oraz konfigurację włączników silnika, ale nie dostarcza informacji o rozkładzie fragmentów na poziomie tabel.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Zakres testów:

- Analiza `clap_args`, priorytety konfiguracji `serde_nt`, `--sslmode` / `--no-tls` oraz format docelowy `role@org`.
- Generowanie SQL, analizowanie czasów trwania, formatowanie JSON/CSV oraz logika fragmentacji haszowej.
- Lekki symulator odpowiedzi PG Wire oparty na nasłuchiwaczu `pg/net`: obsługuje uwierzytelnianie w tekście jawnym i SCRAM-SHA-256, `shell -c`, `billing current`, weryfikację transparentnego przekazywania DDL `org create` oraz transparentne przekazywanie `42501`.
- `sslmode=allow`: po odrzuceniu połączenia w tekście jawnym z powodu błędu `28000` następuje ponowne połączenie i przejście na TLS; nawet w przypadku błędu `hash_page` połączenie może być ponownie wykorzystane.
- Symuluje punkty końcowe TCP PostgreSQL i `SSLRequest`, weryfikując, czy `doctor` zwraca niezerowy kod wyjścia, gdy port jest nieosiągalny lub wymagane TLS zostaje odrzucone.
