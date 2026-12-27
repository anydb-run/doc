# anydb_cli

`anydb` je jednotné príkazové rozhranie pre anydb: je to interaktívny klient napísaný výlučne v Ruste pre PostgreSQL v3, ako aj nástroj na správu organizácií, databáz, rolí, replikácie a fakturácie. Tento binárny súbor sa volá `anydb`, crate sa volá `anydb_cli` a zámerne sa vyhýba závislosti na `app/embed`, aby ho bolo možné zostavovať paralelne so zabudovaným enginom.

Protokolová vrstva priamo opätovne využíva formát rámcov a prenos cez TLS z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ako aj kódovanie a dekódovanie štartovacieho balíka, SCRAM-SHA-256, `RowDescription` a `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Funkcie

- Pri behu na jednom jadre s `hio` sa pripojenie aj TLS handshake spracúvajú na aktuálnom jadre a jednotlivé vlákna si nezdieľajú stav.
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

Možno tiež spustiť priamo:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globálne možnosti

- `--host <HOST>`: adresa PostgreSQL / anydbd, predvolene `127.0.0.1`
- `--port <PORT>`: port, predvolene `5432`
- `--user <USER>`: prihlasovacia rola, možno uviesť v tvare `role@org`
- `--password <PASSWORD>`: heslo; ak nie je uvedené, prečíta sa z `PGPASSWORD`
- `--database <DATABASE>`: cieľová databáza
- `--org <ORG>`: organizácia relácie; má prednosť pred organizáciou v `role@org`
- `--keyspace-prefix <PREFIX>`: spoločná predpona priestoru kľúčov pre všetky enginy, predvolene `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: vynúti prenos v nešifrovanej podobe a ignoruje `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; predvolene `table`
- `--config <PATH>`: načíta konfiguračný súbor `.nt`

Explicitne uvedený `--keyspace-prefix` sa ako štartovací parameter `keyspace` odovzdá do anydbd.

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

Vypisuje nakonfigurovanú predponu priestoru kľúčov a vybraný engin (`--engine`) a pri zapnutom `pg` overuje dostupnosť portu PostgreSQL v nešifrovanej podobe a odpoveď na `SSLRequest`. Ak je hodnota `--engine` neplatná, detekcia PostgreSQL zlyhá alebo prekročí časový limit, alebo je požadovaný TLS odmietnutý, vráti nenulový výstupný kód; kompletná diagnostická výstupná správa sa napriek tomu vygeneruje.

## Pokyny týkajúce sa TLS

- `disable`: Odošle sa iba nešifrovaná správa `StartupMessage`.
- `allow`: Najprv sa odošle nešifrovaná správa `StartupMessage`; ak ju server odmietne (napríklad vráti `28000`), pripojenie sa obnoví a prejde na TLS pomocou `SSLRequest`. Chovanie je zhodné s libpq.
- `prefer`: Najprv sa odošle `SSLRequest`; ak ho server prijme, prejde sa na TLS, ak ho odmietne alebo dôjde k zlyhaniu dohodnutia, prejde sa späť na nešifrované pripojenie.
- `require`: Prechod na TLS je povinný, no certifikáty sa neoverujú (sémantika je zhodná s libpq).
- `verify-ca`: Overí sa reťaz certifikátov, ale nie názov hostiteľa; `verify-full`: Overí sa reťaz certifikátov aj názov hostiteľa. Najprv sa načítajú koreňové certifikáty z `SSL_CERT_FILE`; ak sa nenájdu, postupne sa skúsia bežné balíky systémových certifikátov (Debian, RHEL, Alpine a ďalšie cesty) a napokon sa prejde na priečinok `SSL_CERT_DIR`.

## Známe obmedzenia

- `repl slot-status` vypisuje pôvodné LSN z `pg_replication_slots`; koncovú latenciu medzi `pgoutput` a úrovňou replikácie je potrebné zisťovať priamo z prevádzkových údajov replikácie servera.
- `doctor` overuje dostupnosť uzla, dohodu TLS a nastavenie zapnutia enginu, no neposkytuje informácie o distribúcii fragmentov na úrovni tabuľky.

## Testy

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Rozsah testovania:

- Rozbor `clap_args`, priorita konfigurácie `serde_nt`, formáty `--sslmode` / `--no-tls` a cieľového formátu `role@org`.
- Generovanie SQL, analýza trvania, formátovanie JSON/CSV a logika rozdelenia na hashovacie bloky.
- Ľahký simulátor odpovedí PG Wire založený na načúvači `pg/net`: podporuje nešifrovanú autentifikáciu a SCRAM-SHA-256, `shell -c`, `billing current`, overenie priameho prenosu DDL `org create` a prenos `42501`.
- `sslmode=allow` po odmietnutí nešifrovaného pripojenia chybou `28000` obnoví pripojenie a prejde na TLS; pripojenie možno znovu použiť aj v prípade chyby `hash_page`.
- Simuluje TCP koncový bod PostgreSQL a `SSLRequest` a overuje, či `doctor` vráti nenulový výstupný kód, keď je port nedostupný alebo je požadovaný TLS odmietnutý.
