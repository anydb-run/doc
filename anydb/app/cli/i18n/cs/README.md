# anydb_cli

`anydb` je jednotné příkazové rozhraní pro anydb: představuje jak interaktivního klienta v čistém Rustu pro PostgreSQL v3, tak komplexní nástroj pro správu organizací, databází, rolí, replikace a fakturace. Binární soubor se jmenuje `anydb`, název crate je `anydb_cli` a záměrně nezávisí na `app/embed`, takže jej lze kompilovat souběžně se zabudovaným enginem.

Protokolová vrstva přímo využívá formátování a transport přes TLS z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) a inicializační pakety, SCRAM-SHA-256, `RowDescription` i kódování/dekódování `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Příkazy pro keyspace a kontrolu stavu jsou dostupné prostřednictvím PD HTTP API v2 a nevyžadují spuštění runtime klienta TiKV.

## Funkce

- Na jednomjádrovém runtime `hio` jsou připojení, TLS i požadavky PD HTTP zpracovávány na aktuálním jádře, bez sdíleného stavu mezi vlákny.
- `clap_args` zajišťuje analýzu příkazového řádku a podporuje automatické `--version` / `--help`; každá podkomanda má vlastní stránku nápovědy.
- `serde_nt` načítá konfiguraci NestedText; priorita je pevně stanovena jako příkazový řádek > proměnné prostředí > `.nt` > výchozí hodnoty.
- Autentizace podporuje prostý text, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` řídí zabezpečení transportu; `--no-tls` má nejvyšší prioritu.
- Výsledky jsou jednotně vypisovány jako zarovnané tabulky, CSV nebo JSON; v JSON si celá čísla, čísla s pohyblivou řádovou čárkou a logické hodnoty zachovávají své nativní typy, zatímco všechny ostatní hodnoty jsou vydány jako řetězce.
- Jestliže server vrátí `42501`, proces ukončí běh s nenulovým kódem a vypíše použitelnou radu HINT.

## Sestavení a spuštění

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Můžete jej také spustit přímo:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globální možnosti

| Možnost | Popis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, výchozí `127.0.0.1` |
| `--port <PORT>` | Port, výchozí `5432` |
| `--user <USER>` | Přihlašovací role, kterou lze zapsat jako `role@org` |
| `--password <PASSWORD>` | Heslo; pokud není uvedeno, přečte se z `PGPASSWORD` |
| `--database <DATABASE>` | Cílová databáze |
| `--org <ORG>` | Relační organizace; má přednost před organizací v `role@org` |
| `--keyspace-prefix <PREFIX>` | Předpona keyspace pro API v2, výchozí `anydb` |
| `--pd <PD>` | Adresa PD HTTP, výchozí `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Vynutí nešifrované spojení, přičemž se ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; výchozí hodnota `table` |
| `--config <PATH>` | Načte konfigurační soubor ve formátu `.nt` |

Explicitně zadaný parametr `--keyspace-prefix` je odeslán do anydbd jako startovací parametr `keyspace` a zároveň jej používají podpříkazy `keyspace` a `doctor` pro přístup k PD API v2.

Směrování přihlášení je sladěno s `pg/server`:

1. `--org` je předán prostřednictvím startovacího parametru `org` a možnosti `options=-c org=...`.
2. `--user role@org` předává složené jméno role přímo serveru k vyřešení.
3. TLS SNI používá `--host`; pokud certifikát přepíše konvenci `<org>.domain`, server určí org z nejlevějšího labelu.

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

`default_org_timeout` slouží jako záložní hodnota pro `statement_timeout` pouze tehdy, pokud nejsou v příkazech `org create` nebo `org set-timeout` explicitně zadány žádné parametry časového limitu. Příkazový řádek nezavádí žádné globální pevné omezení; skutečný limit je nejnižší nenulová hodnota napříč úrovněmi org, databáze, role a relace.

## Podpříkazy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` lze použít opakovaně. V interaktivním režimu se příkazy ukončují znakem `;` a relaci ukončí `\q`, `quit` nebo `exit`. Popisy řádků (`RowDescription`) a data řádků (`DataRow`) jsou přímo analyzovány vrstvou protokolu; tabulkový režim shromažďuje řádky za účelem výpočtu šířek sloupců; podporovány jsou také formáty CSV a JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Příkaz `load` ve výchozím režimu provádí pouze načtení; pokud keyspace neexistuje, přidejte `--auto-create` a odesílá se požadavek `POST /pd/api/v2/keyspaces`. Příkaz `state` vrátí nenulový výstupní kód, pokud stav není `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` provede v aktuální relaci příkaz `SET anydb.org`, ale změna není trvalá po ukončení procesu; následující příkazy proto musí explicitně používat `--org acme`.

Parametry časového limitu podporují přípony `ms`, `s`, `m`, `h` a `d` a generují příkazy `CREATE ORG ... WITH (...)` nebo `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Pokud `SET` překročí aktuální strop organizace nebo nastaví strop uvnitř organizace na `0`, server vrátí `42501`; CLI ji zobrazí beze změn a navrhuje snížit hodnotu nebo kontaktovat `OrgAdmin`. `RESET` způsobí, že podřízená vrstva znovu zdědí strop organizace.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role jsou uloženy v `SYS_META_ROLE` (fyzická tabulka 14) a jsou izolovány podle organizace; role se stejným názvem je v jiných organizacích neviditelná. `--conn-limit` a stropy časových limitů jsou rovněž omezeny stropem organizace.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` provádí stránkování pomocí klíčových sad prostřednictvím `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), průběžně vypočítává 256bitový deterministický XOF hash (`ihash`) řádek po řádku s paměťovou náročností O(1). Každý blok porovnává počet řádků a hash; při prvním nesouladu vypíše počet ověřených řádků a vrátí nenulový výstupní kód. `--sslmode` / `--no-tls` se současně vztahují na oba konce.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Dotazy pouze pro čtení proti `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. `export` automaticky přepadá do CSV, pokud je globální formát `table`; pro export do JSON použijte `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Postupně kontroluje verzi PD, stav keyspace API v2, počet Regionů, seznam Store (včetně `slow_score`, pokud ho poskytuje PD) a konektivitu v prostém textu včetně odpovědi `SSLRequest` na portu PostgreSQL. Nulový ukončovací kód se vrátí, když selžou sondy PD, TiKV (počet Regionů nebo stav Store) nebo PostgreSQL, nebo když chybí nebo je deaktivován keyspace, je Store offline nebo označen jako odstraněný, nebo `slow_score` překračuje 1; kompletní diagnostická zpráva se přesto vytvoří.

## Poznámky k TLS

- `disable`: Odesílá pouze zprávu `StartupMessage` v prostém textu.
- `allow`: Nejprve odesílá zprávu `StartupMessage` v prostém textu; pokud ji server odmítne (např. `28000`), znovu se připojí a přejde na TLS prostřednictvím `SSLRequest`. V souladu s libpq.
- `prefer`: Nejprve odesílá `SSLRequest`; přejde na TLS, pokud ho server přijme, a v případě odmítnutí nebo selhání handshake se vrátí k prostému textu.
- `require`: Přechod na TLS je povinný, certifikát však není ověřován (v souladu se sémantikou libpq).
- `verify-ca`: Ověřuje řetězec certifikátů, nikoli však hostitelské jméno; `verify-full`: ověřuje řetězec i hostitelské jméno. Kořenový certifikát se nejprve načte z `SSL_CERT_FILE`; jinak se postupně zkoušejí běžné systémové balíčky (Debian, RHEL, Alpine a další cesty), s posledním záložním nastavením na adresář `SSL_CERT_DIR`.

## Známá omezení

- `repl slot-status` vypisuje surovou hodnotu LSN z `pg_replication_slots`; end-to-end latence pro `pgoutput` a `ResolvedTs` v TiKV vyžaduje přímé připojení k běhovému prostředí TiKV/CDC, které tento CLI nástroj nevytváří.
- `doctor` hlásí stav PD, keyspace, celkový počet Regionů, zdravotní stav Store (včetně `slow_score` poskytovaného PD) a dosažitelnost portu PG; rozdělení Regionů podle tabulek a detekce hotspotů vyžadují další rozhraní statistik PD.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokrytí testy:

- Parsování `clap_args`, priorita konfigurace `serde_nt`, `--sslmode` / `--no-tls` a formátování cíle `role@org`.
- Generování SQL, parsování trvání, formátování JSON/CSV a logika rozdělování do hash úseků.
- Lehký mockovaný odpovědník PG Wire postavený na poslechači `pg/net`: autentizace v prostém textu a SCRAM-SHA-256, `shell -c`, `billing current`, validace DDL pass-through pro `org create` a propustování chyby `42501`.
- `sslmode=allow` se znovu připojí a přejde na TLS po odmítnutí prostého textu chybou `28000`; připojení zůstává znovu použitelné po chybě `hash_page`.
- Simuluje koncové body PD a PG, aby ověřil, že `doctor` vrátí nenulový výstupní kód, když je Store offline nebo přetížený, chybí počet oblastí nebo je zamítnut požadovaný TLS.
