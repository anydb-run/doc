# anydb_cli

`anydb` je jednotné příkazové rozhraní pro anydb: představuje jak čistě rustový interaktivní klient pro PostgreSQL v3, tak nástroj pro správu organizací, databází, rolí, replikace a fakturace. Binární soubor se jmenuje `anydb`, crate se jmenuje `anydb_cli` a záměrně se vyhýbá závislosti na `app/embed`, aby jej bylo možné kompilovat souběžně s vestavěným enginem.

Protokolistická vrstva přímo využívá formát rámčků a přenos přes TLS z modulu [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) a také kódování a dekódování startovního balíčku, SCRAM-SHA-256, `RowDescription` a `DataRow` z modulu [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Funkční vlastnosti

- Při běhu na jednom jádře pomocí `hio` se připojení i TLS handshake zpracovávají na aktuálním jádře a jednotlivá vlákna si nevyměňují žádný stav.
- `clap_args` se stará o parsování příkazového řádku a podporuje automatické generování `--version` / `--help`; každý podpříkaz má vlastní stránku nápovědy.
- `serde_nt` se používá pro čtení konfigurace NestedText; prioritní pořadí je fixní: příkazový řádek > proměnné prostředí > soubor `.nt` > výchozí hodnoty.
- Autentizace podporuje plain, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` slouží k ovládání bezpečnosti přenosu; přitom `--no-tls` má nejvyšší prioritu.
- Výsledky se jednotně vypisují jako zarovnaná tabulka, CSV nebo JSON; v JSON se celá čísla, desetinná čísla a booleovské hodnoty zachovávají ve svém nativním typu, všechny ostatní hodnoty se vypisují jako řetězce.
- Pokud server vrátí `42501`, proces skončí nenulovým ukončovacím kódem a vypíše HINT s konkrétním pokynem k řešení.

## Sestavení a spuštění

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Lze také spustit přímo:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globální možnosti

- `--host <HOST>`: adresa PostgreSQL / anydbd, výchozí hodnota `127.0.0.1`
- `--port <PORT>`: port, výchozí hodnota `5432`
- `--user <USER>`: přihlašovací role, lze uvést ve tvaru `role@org`
- `--password <PASSWORD>`: heslo; pokud není uvedeno, přečte se z `PGPASSWORD`
- `--database <DATABASE>`: cílová databáze
- `--org <ORG>`: organizace relace; má přednost před organizací uvedenou v `role@org`
- `--keyspace-prefix <PREFIX>`: společný prefix klíčového prostoru pro všechny enginy, výchozí hodnota `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: vynutí přenos v nešifrované podobě a ignoruje `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; výchozí hodnota `table`
- `--config <PATH>`: načte konfigurační soubor `.nt`

Explicitně uvedený `--keyspace-prefix` se předá do anydbd jako startovní parametr `keyspace`.

Přihlašovací routování je v souladu s `pg/server`:

1. `--org` se předává startovacím parametrem `org` a přes `options=-c org=...`.
2. `--user role@org` předá složené jméno role přímo serveru k vyhodnocení.
3. TLS SNI používá `--host`; když certifikát pokrývá konvenci `<org>.domain`, server odvodí org z nejlévějšího štítku.

## Konfigurační soubory

Příklad konfigurace v NestedText:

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

`default_org_timeout` slouží jako záložní hodnota pro `statement_timeout` pouze tehdy, u `org create` / `org set-timeout` není explicitně zadaný parametr časového limitu. CLI nenastavuje globální tvrdý limit; efektivní omezení je nejnižší nenulová hodnota mezi úrovněmi org, databáze, role a relace.

## Podpříkazy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` lze používat opakovaně. V interaktivním režimu se dotazy ukončují `;`, `\q`, `quit` nebo `exit` ukončí relaci. Protokolová vrstva přímo parsuje `RowDescription` a `DataRow`; tabulkový režim sbírá řádky pro výpočet šířky sloupců; formáty CSV / JSON jsou rovněž podporovány.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` provede v aktuální relaci `SET anydb.org`, ale toto nastavení se po ukončení procesu nezachová; následující příkazy by měly explicitně předávat `--org acme`.

Parametry časového limitu podporují přípony `ms`, `s`, `m`, `h` a `d`, generují `CREATE ORG ... WITH (...)` nebo `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Pokud `SET` překročí stávající limit organizace nebo nastaví vnitřní limit organizace na `0`, server vrátí `42501`; CLI zobrazí tuto chybu bez úprav a doporučí snížení hodnoty nebo kontakt s `OrgAdmin`. `RESET` způsobí, že nižší úrovně znovu zdědí limit organizace.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role se ukládají do `SYS_META_ROLE` (fyzická tabulka 14) a jsou izolovány podle organizace; role se stejným názvem nejsou viditelné v jiných organizacích. `--conn-limit` i limity časových limitů jsou stejně podřízeny limitům organizace.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` provádí keyset stránkování pomocí `ORDER BY <pk>` (tj. `WHERE (pk...) > (last_pk...)`), s O(1) pamětí postupně po řádcích počítá 256bitovou deterministickou XOF hash (`ihash`). Každý blok srovnává počet řádků a hodnotu hash; při prvním zjištěném rozdílu vypíše počet ověřených řádků a vrátí nenulový ukončovací kód. `--sslmode` / `--no-tls` se aplikují na obou stranách.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Četby bez zápisu do `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. Je-li globální formát nastaven na `table`, `export` automaticky přejde na CSV; pomocí `--format json` lze exportovat do formátu JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Vypíše nakonfigurovaný prefix klíčového prostoru a vybraný engine (`--engine`) a při zapnutém `pg` ověří nešifrovanou dostupnost portu PostgreSQL a odpověď na `SSLRequest`. Pokud je hodnota `--engine` neplatná, detekce PostgreSQL selže nebo vyprší, nebo je požadovaný TLS odmítnut, vrátí nenulový výstupní kód; kompletní diagnostický výstup bude i tak vygenerován.

## Poznámky k TLS

- `disable`: Odešle pouze nešifrovanou zprávu `StartupMessage`.
- `allow`: Nejprve odešle nešifrovanou zprávu `StartupMessage`; pokud ji server odmítne (například vrátí `28000`), připojení se obnoví a pomocí `SSLRequest` přejde na TLS. Chování odpovídá libpq.
- `prefer`: Nejprve odešle `SSLRequest`; pokud ho server přijme, přejde na TLS, a pokud ho odmítne nebo dojde k selhání rukování, přejde zpět na nešifrované připojení.
- `require`: Přechod na TLS je povinný, certifikáty se však neověřují (sémantika odpovídá libpq).
- `verify-ca`: Ověří řetězec certifikátů, nikoli však hostitelské jméno; `verify-full`: Ověří řetězec certifikátů i hostitelské jméno. Nejprve se načte kořenový certifikát z `SSL_CERT_FILE`; pokud není nalezen, zkoušejí se postupně běžné systémové balíčky certifikátů (Debian, RHEL, Alpine a další cesty) a nakonec se přejde do adresáře `SSL_CERT_DIR`.

## Známá omezení

- `repl slot-status` vypisuje původní LSN z `pg_replication_slots`; end-to-end prodlevu mezi `pgoutput` a replikačními vodními značkami je nutné zjistit přímým dotazem na běh replikace na serveru.
- `doctor` ověřuje dostupnost uzlu, vyjednávání TLS a nastavení zapnutí/vypnutí enginu, ale neposkytuje informace o rozložení fragmentů na úrovni tabulek.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Rozsah testování:

- Parsování `clap_args`, priorita konfigurace `serde_nt`, formáty `--sslmode` / `--no-tls` a cílový formát `role@org`.
- Generování SQL, analýza délky trvání, formátování JSON/CSV a logika rozdělování do hashových bloků.
- Lehký simulátor odpovědí PG Wire založený na posluchači `pg/net`: podporuje nešifrované připojení a ověřování SCRAM-SHA-256, příkaz `shell -c`, `billing current`, ověření průchodu DDL `org create` a průchod portu `42501`.
- `sslmode=allow` po odmítnutí nešifrovaného připojení chybou `28000` obnoví připojení a přejde na TLS; připojení lze znovu použít i při chybě `hash_page`.
- Simuluje TCP endpoint PostgreSQL a `SSLRequest` a ověřuje, zda `doctor` vrátí nenulový výstupní kód, když je port nedostupný nebo je požadovaný TLS odmítnut.
