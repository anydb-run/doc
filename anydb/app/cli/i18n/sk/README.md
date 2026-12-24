# anydb_cli

`anydb` je jednotný príkazový vstup pre anydb: slúži ako čistý Rustový interaktívny klient pre PostgreSQL v3 aj ako komplexný prevádzkový nástroj pre organizácie, databázy, role, replikáciu a fakturáciu. Binárny súbor má názov `anydb`, crate má názov `anydb_cli` a zámerné sa vyhnúva závislosti od `app/embed`, aby bolo možné budovať paralelne s embedded engineom.

Protokollová vrstva priamo používa formát rámcov a TLS prenos z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ako aj kódovanie a dekódovanie štartovacích paketov, SCRAM-SHA-256, `RowDescription` a `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Príkazy kľúčových priestorov a kontrola stavu sa vykonávajú cez PD HTTP API v2 bez potreby spustiť TiKV klientsky runtime.

## Funkcie

- V jednojadrovom runtime `hio` sa pripojenia, TLS a požiadavky PD HTTP spracúvajú na aktuálnom jadre; medzi vláknam nie je zdieľaný stav.
- `clap_args` zabezpečuje analýzu príkazového riadka a podporuje automatické zobrazenie `--version` / `--help`; každý podpríkaz má vlastnú stránku s pomocou.
- `serde_nt` slúži na čítanie konfigurácie NestedText; priorita je pevná: príkazový riadok > environmentálne premenné > súbor `.nt` > predvolené hodnoty.
- Autentifikácia podporuje plain, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` slúžia na riadenie bezpečnosti prenosu; `--no-tls` má najvyššiu prioritu.
- Výsledky sa jednotne vykazujú v zarovnanom tabuľkovom formáte, CSV alebo JSON; v JSON sa celé čísla, desatinné čísla a logické hodnoty uchovávajú v natívnom type, všetky ostatné hodnoty sa vypisujú ako reťazce.
- Ak server vráti `42501`, proces skončí s nenulovým ukončovacím kódom a vypíše akčnú informáciu HINT.

## Kompilácia a spustenie

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Môžete ho spustiť aj priamo:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globálne možnosti

| Možnosť | Popis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, predvolene `127.0.0.1` |
| `--port <PORT>` | Port, predvolene `5432` |
| `--user <USER>` | Prihlasovacia rola, možno zapísať v tvare `role@org` |
| `--password <PASSWORD>` | Heslo; ak nie je zadané, načíta sa `PGPASSWORD` |
| `--database <DATABASE>` | Cieľová databáza |
| `--org <ORG>` | Organizácia relácie; jej priorita je vyššia než organizácia v `role@org` |
| `--keyspace-prefix <PREFIX>` | Predpona kľúčového priestora API v2, predvolené `anydb` |
| `--pd <PD>` | Adresa PD HTTP, predvolene `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Vynútenie textového prenosu, ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; predvolené `table` |
| `--config <PATH>` | Načíta konfiguračný súbor `.nt` |

Explicitne zadaný `--keyspace-prefix` sa predošle ako štartovací parameter `keyspace` do anydbd a zároveň sa používa podpríkazmi `keyspace` / `doctor` na prístup k PD API v2.

Smerovanie prihlásenia je konzistentné s `pg/server`:

1. `--org` sa prenosí prostredníctvom štartovacieho parametera `org` a `options=-c org=...`.
2. `--user role@org` predošle zložené meno role priamo serveru na spracovanie.
3. TLS SNI používa `--host`; keď certifikát pokrúva dohodu `<org>.domain`, server vyextrahuje org z ľavého štítku.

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

`default_org_timeout` sa používa ako záloha pre `statement_timeout` len vtedy, ak pri `org create` / `org set-timeout` nie je explicitne zadaný parameter časového limitu. CLI nenastavuje globálny tvrdý limit; efektívny limit je najmenšia nenulová hodnota v úrovniach org, databáza, rola a relácia.

## Podpríkazy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` je opakovateľné. V interaktívnom režime sa sentencie zakončujú znakom `;`, `\q`, `quit` alebo `exit` ukončia reláciu. `RowDescription` a `DataRow` sa analyzujú priamo protokollovou vrstvou; tabuľkový režim zbiera riadky pre výpočet šírky stĺpcov; formáty CSV / JSON sú tiež podporované.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` predvolene vykonáva len načítanie; ak kľúčový priestor neexistuje, pridanie `--auto-create` vysloží požiadavku `POST /pd/api/v2/keyspaces`. Ak stav nie je `ENABLED`, `state` vráti nenulový ukončovací kód.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` vykoná `SET anydb.org` v aktuálnej relácii, ale toto nastavenie sa po ukončení procesu neudrží; nasledujúce príkazy by mali explicitne predať `--org acme`.

Parametre časových limitov podporujú záverečné prípony `ms`, `s`, `m`, `h` a `d`, čím generujú `CREATE ORG ... WITH (...)` alebo `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ak `SET` prekročí aktuálny strop organizácie, alebo sa interný strop organizácie nastaví na `0`, server vráti `42501`; CLI chybu zobrazí v nezmenenej podobe a odporúča znížiť hodnotu alebo kontaktovať `OrgAdmin`. `RESET` spôsobí, že podriadené úrovne znova dedičia strop organizácie.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role sú uložené v `SYS_META_ROLE` (fyzická tabuľa 14) a izolované podľa organizácie; rola s rovnakým menom nie je viditeľná v iných organizáciách. `--conn-limit` a limity časových limitov sú tiež obmedzené stropom organizácie.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` vykonáva klíčové stránkovanie cez `ORDER BY <pk>` (t. j. `WHERE (pk...) > (last_pk...)`), pričom v O(1) pamäti postupne riadok po riadku vypočítava 256-bitový deterministický XOF hash (`ihash`). Každý blok porovnáva počet riadkov a hodnotu hashu; pri prvom zistení rozdielu vypíše počet overených riadkov a vráti nenulový ukončovací kód. `--sslmode` / `--no-tls` sa uplatní na oboch koncoch.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Čítacie dotazy na `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. Keď je globálny formát nastavený na `table`, `export` automaticky prejde na CSV; pomocou `--format json` možno exportovať do formátu JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Postupne sa kontroluje verzia PD, stav kľúčového priestoru API v2, počet regiónov, zoznam úložísk (ak PD poskytuje `slow_score`, kontroluje sa aj ten) a tiež nešifrované pripojenie k portu PostgreSQL a odpoveď na `SSLRequest`. Ak zlyhá zisťovanie stavu PD, TiKV (počet regiónov alebo stav úložísk) alebo PostgreSQL, prípadne ak kľúčový priestor chýba alebo je zakázaný, úložisko je offline alebo označené ako odstránené alebo `slow_score` prekročí hodnotu 1, program vráti nenulový výstupný kód; kompletný diagnostický výstup sa však stále vygeneruje.

## Pokyny týkajúce sa TLS

- `disable`: Odošle sa iba nešifrovaná správa `StartupMessage`.
- `allow`: Najprv sa odošle nešifrovaná správa `StartupMessage`; ak ju server odmietne (napríklad vráti `28000`), pripojenie sa obnoví a prejde na TLS pomocou `SSLRequest`. Chovanie je zhodné s libpq.
- `prefer`: Najprv sa odošle `SSLRequest`; ak ho server prijme, prejde sa na TLS, ak ho odmietne alebo dôjde k zlyhaniu dohodnutia, prejde sa späť na nešifrované pripojenie.
- `require`: Prechod na TLS je povinný, no certifikáty sa neoverujú (sémantika je zhodná s libpq).
- `verify-ca`: Overí sa reťaz certifikátov, ale nie názov hostiteľa; `verify-full`: Overí sa reťaz certifikátov aj názov hostiteľa. Najprv sa načítajú koreňové certifikáty z `SSL_CERT_FILE`; ak sa nenájdu, postupne sa skúsia bežné balíky systémových certifikátov (Debian, RHEL, Alpine a ďalšie cesty) a napokon sa prejde na priečinok `SSL_CERT_DIR`.

## Známe obmedzenia

- `repl slot-status` vypisuje pôvodnú hodnotu LSN z `pg_replication_slots`; end-to-end oneskorenie medzi `pgoutput` a `ResolvedTs` v TiKV si vyžaduje priame pripojenie k bežiacej inštancii TiKV/CDC, ktoré tento CLI nevytvára.
- `doctor` hlási stav PD, kľúčových priestorov, celkového počtu regiónov a úložísk (vrátane hodnoty `slow_score` poskytovanej PD), ako aj dostupnosť portu PG; rozloženie regiónov na úrovni tabuľky a detekcia horúcich bodov si vyžadujú ďalšie štatistické rozhrania PD.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Rozsah testovania:

- Rozbor `clap_args`, priorita konfigurácie `serde_nt`, formáty `--sslmode` / `--no-tls` a cieľového formátu `role@org`.
- Generovanie SQL, analýza trvania, formátovanie JSON/CSV a logika rozdelenia na hashovacie bloky.
- Ľahký simulátor odpovedí PG Wire založený na načúvači `pg/net`: podporuje nešifrovanú autentifikáciu a SCRAM-SHA-256, `shell -c`, `billing current`, overenie priameho prenosu DDL `org create` a prenos `42501`.
- `sslmode=allow` po odmietnutí nešifrovaného pripojenia chybou `28000` obnoví pripojenie a prejde na TLS; pripojenie možno znovu použiť aj v prípade chyby `hash_page`.
- Simulujú sa koncové body PD a PG, aby sa overilo, či `doctor` vráti nenulový výstupný kód, keď je úložisko offline alebo preťažené, chýba počet regiónov alebo je požadovaný TLS odmietnutý.
