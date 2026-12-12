# anydb_cli

`anydb` je jednotný príkazový vstup pre anydb: interaktívny klient PostgreSQL v3 napísaný čisto v Ruste a zároveň komplexný operátorský nástroj na správu tenantov, databáz, rolí, replikácie a fakturácie. Binárny súbor sa volá `anydb`, názov crate je `anydb_cli` a zámerne nezávisí na `app/embed`, takže ho možno kompilovať paralelne so vstavaným engine.

Protokolková vrstva priamo využíva segmentáciu a TLS prenos z [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ako aj inicializačné balíčky, SCRAM-SHA-256, kódovanie a dekódovanie `RowDescription` a `DataRow` z [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Prístup ku keyspace a diagnostické príkazy sa realizujú cez PD HTTP API v2, bez potreby spúšťania klientskeho prostredia TiKV.

## Funkcionality

- Jednojadrový runtime `hio` – pripojenia, TLS aj požiadavky PD HTTP sa spracúvajú na aktuálnom jadre, bez zdieľaného stavu medzi vláknami.
- `clap_args` zabezpečuje analýzu príkazového riadka, podporuje automatické `--version` / `--help`; každý podpríkaz má samostatnú pomocnú stránku.
- `serde_nt` načítava konfigurácie NestedText; priorita je pevne daná: príkazový riadok > environmentálne premenné > `.nt` > predvolené hodnoty.
- Autentifikácia podporuje cleartext, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` riadia zabezpečenie prenosu; `--no-tls` má najvyššiu prioritu.
- Výsledky sa jednotne vypisujú ako zarovnaná tabuľka, CSV alebo JSON; v JSON sa celočíselné, desatinné a logické hodnoty zachovávajú ako pôvodné typy, ostatné sa vypisujú ako reťazce.
- Keď server vráti `42501`, proces sa ukončí s nenulovým kódom a vypíše použiteľný HINT.

## Kompilácia a spustenie

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Možno tiež priamo spustiť:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globálne možnosti

| Možnosť | Popis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, predvolene `127.0.0.1` |
| `--port <PORT>` | Port, predvolene `5432` |
| `--user <USER>` | Prihlasovacia rola, možno uviesť ako `role@tenant` |
| `--password <PASSWORD>` | Heslo; ak nie je uvedené, prečíta sa z `PGPASSWORD` |
| `--database <DATABASE>` | Cieľová databáza |
| `--tenant <TENANT>` | Tenant relácie; má prednosť pred tenantom v `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Predpona keyspace pre API v2, predvolene `anydb` |
| `--pd <PD>` | Adresa PD HTTP, predvolene `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Vynúti nešifrovaný prenos, ignoruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, predvolene `table` |
| `--config <PATH>` | Načíta konfiguračný súbor `.nt` |

Explicitne uvedený `--keyspace-prefix` sa ako parameter spustenia `keyspace` odošle do anydbd a zároveň ho môžu podpríkazy `keyspace` / `doctor` použiť na prístup k PD API v2.

Smerovanie prihlásenia je v súlade s `pg/server`:

1. `--tenant` sa odovzdáva prostredníctvom parametra spustenia `tenant` a `options=-c tenant=...`.
2. `--user role@tenant` odovzdáva zložené meno roly priamo serveru na spracovanie.
3. TLS SNI používa `--host`; ak certifikát prepíše názov podľa dohody `<tenant>.domain`, server získa tenant podľa najľavejšej značky.

## Konfiguračné súbory

Príklad konfigurácie NestedText:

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

`default_tenant_timeout` sa použije ako záložná hodnota `statement_timeout` iba vtedy, ak sa pri `tenant create` / `tenant set-timeout` explicitne neuvedie žiadny časový limit. CLI neuplatňuje žiadny globálny pevný strop; konečné obmedzenie je určené nenulovou minimálnou hodnotou zo štyroch úrovní: tenant, databáza, rola a relácia.

## Podpríkazy

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` možno uviesť viackrát. V interaktívnom režime sa výrok končí znakom `;` a príkazy `\q`, `quit` alebo `exit` reláciu ukončia. `RowDescription` a `DataRow` analyzuje priamo protokolková vrstva; tabuľkový režim zhromažďuje riadky na výpočet šírky stĺpcov. Rovnaká podpora platí aj pre CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` v predvolenom režime iba načíta; ak keyspace chýba, po pridaní `--auto-create` sa volá `POST /pd/api/v2/keyspaces`. `state` vráti nenulový kód ukončenia, ak stav nie je `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` vykoná v aktuálnej relácii `SET anydb.tenant`; po ukončení procesu sa nastavenie nezachová. Nasledujúce príkazy preto musia explicitne použiť `--tenant acme`.

Parametre časových limitov podporujú prípony `ms`, `s`, `m`, `h` a `d` a generujú `CREATE TENANT ... WITH (...)` alebo `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ak `SET` prekročí strop aktuálneho tenantu alebo nastaví strop v rámci tenantu na `0`, server vráti `42501`; CLI ho zobrazí bez úprav a odporučí znížiť hodnotu alebo kontaktovať `TenantAdmin`. `RESET` spôsobí, že podriadená vrstva opätovne prevezme strop tenantu.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roly sú uložené v `SYS_META_ROLE` (fyzická tabuľka 14) a sú izolované podľa tenantu; rola s rovnakým menom nie je viditeľná v iných tenantoch. `--conn-limit` aj časové limity podliehajú stropu tenantu.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` vykonáva keysetové stránkovanie podľa `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), po riadkoch v streame výpočet 256-bitového deterministického XOF hasia (`ihash`), s pamäťovou náročnosťou O(1). Pri každom bloku sa porovnáva počet riadkov a hash; pri prvom rozdieli sa vypíše počet overených riadkov a vráti sa nenulový exit kód. `--sslmode` / `--no-tls` platí pre obe strany súčasne.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Čitateľné dotazy na `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. Ak je globálny formát `export` nastavený na `table`, automaticky sa použije CSV; export JSON je dostupný cez `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Postupne sa overuje verzia PD, stav keyspaceu API v2, počet Regionov, zoznam Store (vrátane `slow_score`, ak ho PD poskytuje) a nešifrovaná konektivita na port PostgreSQL s odpoveďou na `SSLRequest`. Ak zlyhá zisťovanie stavu PD, TiKV (počet Regionov alebo stav Store) alebo PostgreSQL, alebo je keyspace chýba, nie je povolený, Store je offline, má status tombstone, alebo `slow_score` presahuje 1, vráti sa nenulový exit kód; diagnostické výsledky sa však stále vypíšu úplne.

## Vysvetlenie TLS

- `disable`: odosiela sa iba nešifrovaný `StartupMessage`.
- `allow`: najprv sa odosiela nešifrovaný `StartupMessage`; ak ho server odmietne (napr. kód `28000`), prepojenie sa obnoví a TLS sa aktivuje cez `SSLRequest`. Chovanie je zhodné s libpq.
- `prefer`: najprv sa odošle `SSLRequest`; ak ho server prijme, aktivuje sa TLS, pri odmietnutí alebo zlyhaní dohodnutia sa prejde späť na nešifrované spojenie.
- `require`: aktivácia TLS je povinná, no certifikáty sa neoverujú (sémantika zhodná s libpq).
- `verify-ca`: overuje sa reťaz certifikátov, nie však názov hostiteľa; `verify-full`: overuje sa reťaz certifikátov aj názov hostiteľa. Ako koreňový certifikát sa najprv skúsi premenná `SSL_CERT_FILE`, následne sa postupne vyhľadajú bežné systémové balíky certifikátov (cesty pre Debian, RHEL, Alpine atď.) a napokon sa použije adresár `SSL_CERT_DIR`.

## Známe obmedzenia

- `repl slot-status` vypisuje pôvodný LSN z `pg_replication_slots`; end-to-end oneskorenie `pgoutput` a `ResolvedTs` v TiKV vyžadujú priame prepojenie s bežiacim TiKV/CDC, ktoré tento CLI nevytvára.
- `doctor` poskytuje informácie o stave PD, keyspace, celkovom počte Regionov, zdraví Store (vrátane `slow_score` exponovaného PD) a dostupnosti portu PG; na rozloženie Regionov a horúce body pre jednotlivé tabuľky sú potrebné ďalšie štatistické rozhrania PD.

## Testovanie

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testy pokrývajú:

- Riasenie `clap_args`, priorita konfigurácie `serde_nt` a formátovanie cieľa pre `--sslmode` / `--no-tls` a `role@tenant`.
- Generovanie SQL, analýza dĺžky trvania, formátovanie JSON/CSV a logika rozdelenia hasia na bloky.
- Lehký mock PG Wire responder postavený na listenere `pg/net`: nešifrovaná a SCRAM-SHA-256 autentifikácia, `shell -c`, `billing current`, DDL `tenant create` s overením presného tvaru a prenos kódu `42501`.
- `sslmode=allow` po odmietnutí nešifrovaného spojenia kódom `28000` obnoví prepojenie a aktivuje TLS; po chybe v `hash_page` možno prepojenie naďalej opätovne použiť.
- Simuláciou koncových bodov PD a PG sa overuje, že `doctor` vráti nenulový exit kód pri offline alebo preťaženom Store, chýbajúcom počte Regionov alebo odmietnutí požadovaného
