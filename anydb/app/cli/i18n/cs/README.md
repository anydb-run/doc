# anydb_cli

`anydb` je jednotné příkazové rozhraní pro anydb: představuje jak interaktivní klient PostgreSQL v3 implementovaný čistě v Rustu, tak komplexní nástroj pro správu tenantů, databází, rolí, replikace a fakturace. Binární soubor se jmenuje `anydb`, crate se jmenuje `anydb_cli` a záměrně nezávisí na `app/embed`, takže jej lze sestavovat souběžně s vestavěným enginem.

Protokolková vrstva přímo využívá segmentaci a TLS přenos z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), dále iniciační balíčky, SCRAM-SHA-256 a kódování `RowDescription` a `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Příkazy pro keyspace i kontrolu stavu se volají přes PD HTTP API v2, aniž by bylo nutné spouštět klient TiKV.

## Funkce

- V jednomukovém prostředí `hio` probíhají připojení, TLS i požadavky PD HTTP výhradně na aktuálním jádře, takže nedochází ke sdílení stavu mezi vlákny.
- `clap_args` zajišťuje analýzu příkazového řádku a podporuje automatické `--version` / `--help`; každý podřízený příkaz má vlastní stránku nápovědy.
- `serde_nt` načítá konfiguraci NestedText; priorita je pevně stanovena jako příkazový řádek > prostředí > `.nt` > výchozí hodnoty.
- Ověřování podporuje cleartext, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` řídí zabezpečení přenosu; `--no-tls` má nejvyšší prioritu.
- Výsledky se jednotně vypisují jako zarovnaná tabulka, CSV nebo JSON; v JSON zůstávají celočíselné hodnoty, čísla s plovoucí řádovou čárkou a logické hodnoty v původních typech, zatímco vše ostatné se vypisuje jako řetězec.
- Když server vrátí `42501`, proces ukončí běh s nenulovým kódem a vypíše použitelnou hlášku HINT.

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

| Možnost | Popis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, výchozí `127.0.0.1` |
| `--port <PORT>` | Port, výchozí `5432` |
| `--user <USER>` | Přihlašovací role, lze uvést jako `role@tenant` |
| `--password <PASSWORD>` | Heslo; pokud není uvedeno, přečte se z `PGPASSWORD` |
| `--database <DATABASE>` | Cílová databáze |
| `--tenant <TENANT>` | Tenant relace; má přednost před tenantem uvedeným v `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Předpona keyspace pro API v2, výchozí `anydb` |
| `--pd <PD>` | Adresa PD HTTP, výchozí `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Vynutí nešifrovaný přenos a ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, výchozí `table` |
| `--config <PATH>` | Načte konfigurační soubor `.nt` |

Explicitně uvedený `--keyspace-prefix` se jako parametr `keyspace` odešle do anydbd a zároveň jej mohou používat podřízené příkazy `keyspace` / `doctor` pro přístup k PD API v2.

Směrování přihlášení je sladěno s `pg/server`:

1. `--tenant` se předává prostřednictvím parametru `tenant` a `options=-c tenant=...`.
2. `--user role@tenant` předává složené jméno role přímo serveru k vyhodnocení.
3. TLS SNI používá `--host`; pokud certifikát podle konvence `<tenant>.domain` přepisuje předchozí hodnotu, server získá tenant podle nejlevější značky.

## Konfigurační soubor

Příklad konfigurace NestedText:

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

`default_tenant_timeout` se použije jako záložní `statement_timeout` pouze tehdy, pokud příkazy `tenant create` / `tenant set-timeout` explicitně nezadají žádný časový limit. CLI neukládá žádný globální pevný strop; konečný limit se určí jako nejmenší nenulová hodnota ze čtyř úrovní: tenant, databáze, role a relace.

## Podřízené příkazy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` lze uvést opakovaně. V interaktivním režimu se příkaz ukončí znakem `;` a ukončení proběhne pomocí `\q`, `quit` nebo `exit`. `RowDescription` a `DataRow` analyzuje přímo protokolková vrstva; tabulkový režim shromažďuje řádky, aby mohl vypočítat šířky sloupců. Stejně tak fungují formáty CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` výchoze pouze načte; pokud parametr chybí, přidá se `--auto-create` a provede se `POST /pd/api/v2/keyspaces`. Příkaz `state` vrátí nenulový kód ukončení, pokud stav není `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` provede v aktuální relaci `SET anydb.tenant`; po ukončení procesu se nastavení nezachová. Pro následující příkazy proto explicitně uveďte `--tenant acme`.

Parametry časového limitu podporují přípony `ms`, `s`, `m`, `h` a `d` a generují `CREATE TENANT ... WITH (...)` nebo `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Pokud `SET` překročí strop aktuálního tenantu nebo nastaví strop uvnitř tenantu na `0`, server vrátí `42501`; CLI zobrazí kód beze změny a doporučí hodnotu snížit nebo kontaktovat `TenantAdmin`. Příkaz `RESET` způsobí, že podřízená vrstva opět převezme strop tenantu.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role jsou uloženy v `SYS_META_ROLE` (fyzická tabulka 14) a izolovány podle tenantu; role se stejným názvem nejsou v jiných tenantech viditelné. `--conn-limit` i limity časového omezení rovněž podléhají stropu tenantu.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` provádí keysetové stránkování podle `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), po jednom řádku streamově vypočítává 256bitový deterministický XOF hash (`ihash`), přičemž paměťová náročnost je O(1). U každého bloku se porovnává počet řádků a hash; při prvním rozdílu se vypíše počet ověřených řádků a vrátí se nenulový výstupní kód. `--sslmode` / `--no-tls` platí současně pro obě strany.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Vykonává pouze read-only dotazy na `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. Příkaz `export` při globálním formátu `table` automaticky přepne na CSV; pomocí `--format json` lze exportovat JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Postupně ověřuje verzi PD, stav keyspace API v2, počet Regionů, seznam Store (včetně `slow_score`, pokud ho PD poskytuje) a nešifrovanou konektivitu na port PostgreSQL i odpověď na `SSLRequest`. Pokud selže průzkum PD, TiKV (počet Regionů nebo stav Store) nebo PostgreSQL, nebo pokud keyspace chybí, není aktivní, Store je offline, má stav tombstone nebo `slow_score` překračuje 1, vrátí se nenulový výstupní kód; diagnostické výsledky se i tak kompletně vypíší.

## Poznámka k TLS

- `disable`: odesílá pouze nešifrovaný `StartupMessage`.
- `allow`: nejprve odešle nešifrovaný `StartupMessage`; pokud ho server odmítne (např. kód `28000`), znovu se připojí a přes `SSLRequest` přejde na TLS. Chování odpovídá libpq.
- `prefer`: nejprve odešle `SSLRequest`; pokud ho server přijme, přejde na TLS, v případě odmítnutí nebo selhání handshake se vrátí k nešifrované komunikaci.
- `require`: vyžaduje přechod na TLS, ale neověřuje certifikát (sémanticky shodné s libpq).
- `verify-ca`: ověřuje řetězec certifikátů, nikoli hostitelské jméno; `verify-full`: ověřuje řetězec certifikátů i hostitelské jméno. Kořenový certifikát se nejprve načte z `SSL_CERT_FILE`; pokud neexistuje, postupně se vyzkoušejí běžné systémové balíčky (cesty pro Debian, RHEL, Alpine atd.) a nakonec se použije adresář `SSL_CERT_DIR`.

## Známá omezení

- `repl slot-status` vypisuje syrové LSN z `pg_replication_slots`; pro odhad end-to-end zpoždění `pgoutput` a `ResolvedTs` v TiKV je nutné přímé připojení k běhovému prostředí TiKV/CDC, které tento CLI nevytváří.
- `doctor` uvádí stav PD, keyspace, celkový počet Regionů, zdraví Store (včetně `slow_score` exponovaného PD) a dosažitelnost portu PG; rozdělení Regionů napříč jednotlivými tabulkami a informace o horkých bodech vyžadují další statistická rozhraní PD.

## Testování

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokrytí testy:

- Parsování `clap_args`, priorita konfigurace `serde_nt`, formátování cíle `--sslmode` / `--no-tls` a `role@tenant`.
- Generování SQL, analýza trvání, formátování JSON/CSV a logika rozdělování hashů do bloků.
- Lehký mock PG Wire responder postavený na listeneru `pg/net`: autentizace cleartext a SCRAM-SHA-256, `shell -c`, `billing current`, doslovné ověření DDL `tenant create` a průchod chybového kódu `42501`.
- `sslmode=allow` se po odmítnutí nešifrované komunikace kódem `28000` znovu připojí a přejde na TLS; po chybě v `hash_page` lze připojení i nadále znovu použít.
- Simulují se koncové body PD a PG; ověřuje se, že `doctor` vrátí nenulový výstupní kód při offline nebo přetíženém Store, chybějícím počtu Regionů nebo odmítnutí povinného TLS.
