# anydb_cli

`anydb` je jednotný příkazový vstup pro anydb: slouží jako čistý Rustový interaktivní klient pro PostgreSQL v3 i jako komplexní operační nástroj pro organizace, databáze, role, replikaci a fakturaci. Binární soubor se jmenuje `anydb`, crate se jmenuje `anydb_cli` a záměrně se vyhýbá závislosti na `app/embed`, aby bylo možné ho paralelně sestavovat s vestavěným engine.

Protokolová vrstva přímo využívá rámcový formát a TLS přenos z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) oraz kódování/dekódování startovacího balíku, SCRAM-SHA-256, `RowDescription` a `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Příkazy pro klíčové prostory a kontrolu stavu jsou přístupné přes PD HTTP API v2 bez nutnosti spuštění TiKV klientského runtime.

## Funkční vlastnosti

- V jednojádrovém runtime `hio` se připojení, TLS i požadavky PD HTTP zpracovávají na aktuálním jádře; mezi vlákny se nesdílí žádný stav.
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

Můžete také spustit přímo:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globální možnosti

| Možnost | Popis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, výchozí `127.0.0.1` |
| `--port <PORT>` | Port, výchozí `5432` |
| `--user <USER>` | Přihlašovací role, lze zapsat ve formátu `role@org` |
| `--password <PASSWORD>` | Heslo; pokud není zadáno, čte se `PGPASSWORD` |
| `--database <DATABASE>` | Cílová databáze |
| `--org <ORG>` | Organizační kontext relace; má vyšší prioritu než organizace v `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefix klíčového prostoru pro API v2, výchozí `anydb` |
| `--pd <PD>` | Adresa PD HTTP, výchozí `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Vynutí nešifrovaný přenos, ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; výchozí `table` |
| `--config <PATH>` | Načte konfigurační soubor ve formátu `.nt` |

Explicitně zadaný `--keyspace-prefix` se předá anydbd jako startovací parametr `keyspace` a zároveň slouží podpříkazům `keyspace` / `doctor` pro přístup k PD API v2.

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
pd: 127.0.0.1:2379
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

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ve výchozím stavu provede pouze načtení; pokud klíčový prostor neexistuje, lze přidat `--auto-create` pro odeslání požadavku `POST /pd/api/v2/keyspaces`. Pokud stav není `ENABLED`, `state` vrátí nenulový ukončovací kód.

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

Postupně se zkontroluje verze PD, stav prostoru klíčů API v2, počet regionů, seznam úložišť (pokud PD poskytuje `slow_score`, zkontroluje se i ten) a také nešifrované připojení k portu PostgreSQL a odpověď na `SSLRequest`. Pokud se detekce PD, TiKV (počet regionů nebo stav úložišť) nebo PostgreSQL nezdaří, nebo pokud prostor klíčů chybí či je zakázán, úložiště je offline nebo označeno jako odstraněné, nebo `slow_score` překračuje hodnotu 1, program vrátí nenulový výstupní kód; kompletní diagnostický výstup však bude stále vygenerován.

## Poznámky k TLS

- `disable`: Odešle pouze nešifrovanou zprávu `StartupMessage`.
- `allow`: Nejprve odešle nešifrovanou zprávu `StartupMessage`; pokud ji server odmítne (například vrátí `28000`), připojení se obnoví a pomocí `SSLRequest` přejde na TLS. Chování odpovídá libpq.
- `prefer`: Nejprve odešle `SSLRequest`; pokud ho server přijme, přejde na TLS, a pokud ho odmítne nebo dojde k selhání rukování, přejde zpět na nešifrované připojení.
- `require`: Přechod na TLS je povinný, certifikáty se však neověřují (sémantika odpovídá libpq).
- `verify-ca`: Ověří řetězec certifikátů, nikoli však hostitelské jméno; `verify-full`: Ověří řetězec certifikátů i hostitelské jméno. Nejprve se načte kořenový certifikát z `SSL_CERT_FILE`; pokud není nalezen, zkoušejí se postupně běžné systémové balíčky certifikátů (Debian, RHEL, Alpine a další cesty) a nakonec se přejde do adresáře `SSL_CERT_DIR`.

## Známá omezení

- `repl slot-status` vrací původní LSN z `pg_replication_slots`; end-to-end prodlevu mezi `pgoutput` a `ResolvedTs` v TiKV lze zjistit pouze přímým připojením k běhovému prostředí TiKV/CDC, které tento CLI nevytváří.
- `doctor` hlásí stav PD, prostoru klíčů, celkového počtu regionů a úložišť (včetně hodnoty `slow_score` poskytované PD) a dostupnost portu PG; rozložení regionů na úrovni tabulek a detekce hotspotů vyžadují další statistická rozhraní PD.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Rozsah testování:

- Parsování `clap_args`, priorita konfigurace `serde_nt`, formáty `--sslmode` / `--no-tls` a cílový formát `role@org`.
- Generování SQL, analýza délky trvání, formátování JSON/CSV a logika rozdělování do hashových bloků.
- Lehký simulátor odpovědí PG Wire založený na posluchači `pg/net`: podporuje nešifrované připojení a ověřování SCRAM-SHA-256, příkaz `shell -c`, `billing current`, ověření průchodu DDL `org create` a průchod portu `42501`.
- `sslmode=allow` po odmítnutí nešifrovaného připojení chybou `28000` obnoví připojení a přejde na TLS; připojení lze znovu použít i při chybě `hash_page`.
- Simulují se koncové body PD a PG, aby se ověřilo, zda `doctor` vrátí nenulový výstupní kód, když je úložiště offline nebo přetížené, chybí počet regionů nebo je požadované TLS odmítnuto.
