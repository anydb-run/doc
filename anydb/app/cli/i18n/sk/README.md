# anydb_cli

`anydb` je jednotné príkazové rozhranie pre anydb: slúži zároveň ako interaktívny klient v čisto Ruste pre PostgreSQL v3 a ako komplexný operačný nástroj na správu organizácií, databáz, rolí, replikácie a fakturácie. Binárny súbor sa volá `anydb`, balík `anydb_cli` a zámerne neobsahuje závislosť na `app/embed`, takže ho možno kompilovať paralelne so zabudovaným enginom.

Protokolová vrstva priamo využíva rámikovanie a transport cez TLS z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ako aj inicializačné balíky, SCRAM-SHA-256 a kódovanie/dekódovanie `RowDescription` a `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Príkazy pre kľúčový priestor a kontrolu stavu sa vykonávajú cez PD HTTP API v2 a nevyžadujú spustenie časového prostredia klienta TiKV.

## Funkcie

- Na jednojadrovom časovom prostredí `hio` sa pripojenia, TLS aj požiadavky PD HTTP spracúvajú výhradne na aktuálnom jadre, bez zdieľaného stavu medzi vláknami.
- `clap_args` zabezpečuje analýzu príkazového riadka a podporuje automatické `--version` / `--help`; každý podpríkaz má vlastnú stránku s pomocou.
- `serde_nt` načítava konfiguráciu NestedText; priorita je pevne daná ako príkazový riadok > premenné prostredia > `.nt` > predvolené hodnoty.
- Overovanie identity podporuje heslo v otvorenom tvare, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` riadia zabezpečenie transportu; `--no-tls` má najvyššiu prioritu.
- Výsledky sa jednotne vypisujú ako zarovnané tabuľky, CSV alebo JSON; v JSON si celé čísla, čísla s pohyblivou desatinnou čiarkou a logické hodnoty zachovávajú svoje natívne typy, zatiaľ čo všetky ostatné hodnoty sa uvádzajú ako reťazce.
- Ak server vráti `42501`, proces sa ukončí s nenulovým kódom a vypíše konkrétne HINT.

## Kompilácia a spustenie

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Môžete ho tiež spustiť priamo:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globálne možnosti

| Možnosť | Popis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, predvolene `127.0.0.1` |
| `--port <PORT>` | Port, predvolene `5432` |
| `--user <USER>` | Prihlasovacia rola, ktorú možno uviesť ako `role@org` |
| `--password <PASSWORD>` | Heslo; ak nie je uvedené, prečíta sa z `PGPASSWORD` |
| `--database <DATABASE>` | Cieľová databáza |
| `--org <ORG>` | Relačná organizácia; má prednosť pred organizáciou v `role@org` |
| `--keyspace-prefix <PREFIX>` | Predpona kľúčového priestoru pre API v2, predvolene `anydb` |
| `--pd <PD>` | Adresa PD HTTP, predvolene `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Núti nešifrované spojenie a ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; predvolene `table` |
| `--config <PATH>` | Načíta konfiguračný súbor `.nt` |

Explicitne zadaný parameter `--keyspace-prefix` sa odosiela do anydbd ako štartovací parameter `keyspace` a zároveň ho podpríkazy `keyspace` / `doctor` používajú na prístup k PD API v2.

Presmerovanie prihlásenia je v súlade s `pg/server`:

1. `--org` sa odovzdáva prostredníctvom štartovacieho parametra `org` a možnosti `options=-c org=...`.
2. `--user role@org` odovzdáva zložené meno úlohy priamo serveru na vyriešenie.
3. TLS SNI používa `--host`; keď certifikát prepíše konvenciu `<org>.domain`, server určí org z najľavejšej značky.

## Konfiguračné súbory

Príklad konfigurácie NestedText:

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

`default_org_timeout` slúži ako záložná hodnota pre `statement_timeout` iba vtedy, ak sa v príkazoch `org create` / `org set-timeout` explicitne neuviedli žiadne parametre časového limitu. CLI nekladie žiadny globálny pevný strop; účinný limit je najmenšia nenulová hodnota medzi úrovňami org, databázy, úlohy a relácie.

## Podpríkazy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` možno uviesť viackrát. V interaktívnom režime sa príkazy končia znakom `;` a `\q`, `quit` alebo `exit` ukončia reláciu. `RowDescription` a `DataRow` priamo spracúva vrstva protokolu; tabuľkový režim zhromažďuje riadky, aby vypočítal šírky stĺpcov; podporované sú aj formáty CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` predvolene vykonáva iba načítanie; ak keyspace chýba, pridajte `--auto-create`, aby sa odoslala požiadavka `POST /pd/api/v2/keyspaces`. `state` vráti nenulový výstupný kód, ak stav nie je `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` vykoná v aktuálnej relácii príkaz `SET anydb.org`, ale po ukončení procesu sa zmena neuchová; ďalšie príkazy musia explicitne použiť `--org acme`.

Parametre časového limitu podporujú prípony `ms`, `s`, `m`, `h` a `d` a generujú príkazy `CREATE ORG ... WITH (...)` alebo `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ak príkaz `SET` prekročí aktuálny limit organizácie alebo nastaví vnútroorganizáciu limit na `0`, server vráti chybu `42501`; CLI ju zobrazí bez úprav a navrhne znížiť hodnotu alebo kontaktovať `OrgAdmin`. Príkaz `RESET` spôsobí, že podriadená vrstva znovu zdedí limit organizácie.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roly sú uložené v `SYS_META_ROLE` (fyzická tabuľka 14) a sú izolované podľa organizácie; rola s rovnakým menom je v iných organizáciách neviditeľná. `--conn-limit` a limity časového limitu sú rovnako obmedzené hornou hranicou organizácie.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Príkaz `verify-sync` vykonáva stránkovanie množiny kľúčov pomocou `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) a postupne vypočítava 256-bitový deterministický tok XOF hasa (`ihash`) riadok po riadku s pamäťou O(1). Každý blok porovnáva počet riadkov a haš; pri prvom nesúlade vypíše počet overených riadkov a vráti nenulový ukončovací kód. `--sslmode` / `--no-tls` sa vzťahujú súčasne na obe strany.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Príliš na čítanie dotazy na `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. Príkaz `export` automaticky prepne na CSV, ak je globálny formát nastavený na `table`; na export do formátu JSON použite `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Postupne skontroluje verziu PD, stav keyspace API v2, počet regiónov, zoznam úložísk (vrátane `slow_score`, ak ho poskytuje PD), konektivitu v nešifrovanom režime a odpoveď `SSLRequest` na porte PostgreSQL. Nenulový výstupný kód sa vráti, keď zlyhajú skúšky PD, TiKV (počet regiónov alebo stav úložiska) alebo PostgreSQL, alebo keď chýba alebo je neaktívny keyspace, úložisko je offline alebo odstránené, prípadne `slow_score` prekročí hodnotu 1; kompletný diagnostický výstup sa napriek tomu vygeneruje.

## Poznámky k TLS

- `disable`: Odošle iba nešifrovanú správu `StartupMessage`.
- `allow`: Najprv odošle nešifrovanú správu `StartupMessage`; ak ju server odmietne (napr. kódom `28000`), znovu sa pripojí a prejde na TLS pomocou `SSLRequest`. V súlade s libpq.
- `prefer`: Najprv odošle `SSLRequest`; prejde na TLS, ak ho server prijme, a v prípade odmietnutia alebo zlyhania dohodnutia sa vráti k nešifrovanému spojeniu.
- `require`: Prechod na TLS je povinný, certifikát sa však neoveruje (v súlade so sémantikou libpq).
- `verify-ca`: Overí reťaz certifikátov, ale nie názov hostiteľa; `verify-full`: overí reťaz aj názov hostiteľa. Koreňový certifikát sa najprv načíta z `SSL_CERT_FILE`; v opačnom prípade sa postupne skontrolujú bežné systémové balíčky (Debian, RHEL, Alpine a ďalšie cesty) a nakoniec sa použije záloha na adresár `SSL_CERT_DIR`.

## Známe obmedzenia

- `repl slot-status` vypisuje surovú hodnotu LSN z `pg_replication_slots`; end-to-end oneskorenie pre `pgoutput` a `ResolvedTs` v TiKV vyžaduje priame spojenie s prevádzkovým prostredím TiKV/CDC, ktoré tento CLI nástroj nevytvára.
- `doctor` hlási stav PD, keyspace, celkový počet regiónov, zdravie úložísk (vrátane hodnoty `slow_score` poskytovanej PD) a dostupnosť portu PG; rozloženie regiónov podľa tabuliek a detekcia horúcich bodov vyžadujú ďalšie rozhrania štatistík PD.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokrytie testami:

- Parsovanie `clap_args`, priorita konfigurácie `serde_nt`, `--sslmode` / `--no-tls` a formátovanie cieľa `role@org`.
- Generovanie SQL, parsovanie trvania, formátovanie JSON/CSV a logika rozdelenia na hashovacie bloky.
- Ľahký mockový odpoveďač PG Wire založený na poslucháči `pg/net`: overovanie v nešifrovanom režime a SCRAM-SHA-256, `shell -c`, prenosové overenie DDL `billing current` a `org create` a prenos kódu `42501`.
- `sslmode=allow` sa po odmietnutí nešifrovaného spojenia kódom `28000` znovu pripojí a prejde na TLS; spojenie zostáva opakovane použiteľné aj po chybe `hash_page`.
- Simuluje koncové body PD a PG s cieľom overiť, či `doctor` vráti nenulový výstupný kód, keď je úložisko offline alebo preťažené, chýba počet oblastí alebo je odmietnuté požadované TLS.
