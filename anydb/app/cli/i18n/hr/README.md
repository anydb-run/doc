# anydb_cli

`anydb` je jedinstveni ulazni bod za upravljanje anydb-om putem naredbenog retka: služi i kao interaktivni klijent isključivo napisan u Rustu za PostgreSQL v3, i kao sveobuhvatno alatno rješenje za operacije nad organizacijama, bazama podataka, ulogama, replikacijom i naplatom. Izvršna datoteka nazvana je `anydb`, crate `anydb_cli`, a namjerno se izbjegava ovisnost o `app/embed` kako bi se mogao izgrađivati paralelno s ugrađenim mehanizmom.

Protokolni sloj izravno ponovno koristi format okvira i TLS prijenos iz [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kao i kodiranje/dekodiranje paketa za pokretanje, SCRAM-SHA-256, `RowDescription` i `DataRow` iz [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Naredbe za prostor ključeva i provjeru ispravnosti pristupaju se putem PD HTTP API v2, bez potrebe za pokretanjem izvršnog okruženja TiKV klijenta.

## Značajke

- U `hio` izvršnom okruženju s jednim jezgrom, veze, TLS i zahtjevi PD HTTP-a obrađuju se na trenutnoj jezgri; stanje se ne dijeli između niti.
- `clap_args` zadužen je za parsiranje naredbenog retka i automatski pruža `--version` / `--help`; svaka podnaredba ima zasebnu stranicu s pomoći.
- `serde_nt` služi za čitanje konfiguracija u formatu NestedText; prioriteti su fiksno postavljeni ovako: naredbeni redak > varijable okruženja > datoteka `.nt` > zadane vrijednosti.
- Autentifikacija podržava običan tekst, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` služe za upravljanje sigurnošću prijenosa; pri tome `--no-tls` ima najviši prioritet.
- Rezultati se dosljedno izbacuju u obliku poravnate tablice, CSV-a ili JSON-a; u JSON-u cijeli brojevi, brojevi s pomičnim zarezom i booleanske vrijednosti zadržavaju svoje izvorne tipove, dok se sve ostale vrijednosti izbacuju kao nizovi znakova.
- Ako poslužitelj vrati `42501`, proces se prekida s kodom izlaza različitim od nule i ispisuje se djelotvoran HINT.

## Izgradnja i pokretanje

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Također možete izravno pokrenuti:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalne opcije

| Opcija | Opis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd-a, zadano `127.0.0.1` |
| `--port <PORT>` | Luka, zadano `5432` |
| `--user <USER>` | Uloga za prijavu, može se zapisati u obliku `role@org` |
| `--password <PASSWORD>` | Lozinka; ako nije navedena, čita se iz `PGPASSWORD` |
| `--database <DATABASE>` | Ciljna baza podataka |
| `--org <ORG>` | Organizacija sesije; ima viši prioritet od organizacije u `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefiks prostora ključeva za API v2, zadano `anydb` |
| `--pd <PD>` | PD HTTP adresa, zadano `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Prisiljava običan prijenos i zanemaruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; zadano `table` |
| `--config <PATH>` | Učitava `.nt` konfiguracijsku datoteku |

Eksplicitno navedeni `--keyspace-prefix` proslijeđuje se anydbd-u kao parametar za pokretanje `keyspace`, a podnaredbe `keyspace` / `doctor` koriste ga za pristup PD API v2.

Usmjeravanje prijave ostaje u skladu s `pg/server`:

1. `--org` proslijeđuje se putem parametra za pokretanje `org` i `options=-c org=...`.
2. `--user role@org` izravno proslijeđuje složeno ime uloge poslužitelju radi obrade.
3. TLS SNI koristi `--host`; kada certifikat pokriva konvenciju `<org>.domain`, poslužitelj iz najlijeve oznake izdvaja org.

## Konfiguracijske datoteke

Primjer konfiguracije NestedText:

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

`default_org_timeout` služi kao rezervna vrijednost za `statement_timeout` samo kada se u `org create` / `org set-timeout` ne navede parametar vremenskog ograničenja. CLI ne postavlja globalni apsolutni gornji prag; stvarno primjenjivo ograničenje najmanja je nenulta vrijednost među razinama organizacije, baze podataka, uloge i sesije.

## Podnaredbe

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` se može ponavljati. U interaktivnom načinu naredbe završavaju znakom `;`, a `\q`, `quit` ili `exit` mogu prekinuti sesiju. `RowDescription` i `DataRow` izravno parsira protokolni sloj; način rada s tablicom prikuplja retke radi izračunavanja širine stupaca; podržani su i formati CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` zadano izvršava samo operaciju učitavanja; ako keyspace ne postoji, možete dodati `--auto-create` kako biste poslali zahtjev `POST /pd/api/v2/keyspaces`. Ako stanje nije `ENABLED`, `state` vraća kod izlaza različit od nule.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` u trenutnoj sesiji izvršava `SET anydb.org`, ali ta postavka ne ostaje sačuvana nakon izlaska procesa; sljedeće naredbe trebaju eksplicitno navesti `--org acme`.

Parametri vremenskog ograničenja podržavaju nastavke `ms`, `s`, `m`, `h` i `d` te generiraju `CREATE ORG ... WITH (...)` ili `ALTER ORG ... SET (...)`.

### `baza podataka`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ako `SET` prekorači trenutni prag organizacije ili ako se unutarnji prag organizacije postavi na `0`, poslužitelj vraća `42501`; CLI taj pogrešku prikazuje bez izmjena i preporučuje smanjenje vrijednosti ili kontaktiranje `OrgAdmin`. `RESET` omogućuje podrazinama da ponovno naslijede prag organizacije.

### `uloga`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Uloge su pohranjene u `SYS_META_ROLE` (fizička tablica 14) i izolirane po organizacijama; uloge s istim imenom nisu vidljive u drugim organizacijama. `--conn-limit` i gornji pragovi vremena također su podložni ograničenjima organizacije.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` provodi straniciranje skupa ključeva pomoću `ORDER BY <pk>` (odnosno `WHERE (pk...) > (last_pk...)`), red po red izračunavajući 256-bitni deterministički XOF heš (`ihash`) uz O(1) memorije. Za svaki blok uspoređuje broj redaka i heš; pri prvom otkrivenom razliku ispisuje broj provjerenih redaka i vraća kod izlaza različit od nule. `--sslmode` / `--no-tls` primjenjuju se na oba kraja veze.

### `upotreba` / `fakturiranje`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Upiti samo za čitanje na `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. Kada je globalni format `table`, `export` se automatski vraća na CSV; izvoz u JSON omogućuje `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Redom se provjeravaju verzija PD-a, stanje prostora ključeva API-ja v2, broj regija, popis Storeova (a ako PD pruža `slow_score`, provjerava se i on) te nešifrirana veza na PostgreSQLovu priključku i odgovor na `SSLRequest`. Kada detekcija PD-a, TiKV-a (broj regija ili stanje Storeova) ili PostgreSQLa ne uspije, ili kada je prostor ključeva nedostaje/isključen, Store je neaktivan/označen za uklanjanje, ili `slow_score` prelazi 1, program vraća kôd izlaska različit od nule; potpuni dijagnostički izlaz ipak se generira.

## Napomene o TLS-u

- `disable`: šalje se isključivo nešifrirani `StartupMessage`.
- `allow`: prvo se šalje nešifrirani `StartupMessage`; ako poslužitelj odbije (npr. vrati `28000`), veza se ponovno uspostavlja i nadograđuje na TLS putem `SSLRequest`. Ponašanje odgovara libpq-u.
- `prefer`: prvo se šalje `SSLRequest`; ako poslužitelj prihvati, veza se nadograđuje na TLS, a ako ga odbije ili ako rukovanje ne uspije, vrati se na nešifriranu vezu.
- `require`: nadogradnja na TLS obvezna je, ali certifikati se ne provjeravaju (usklađeno sa semantikom libpq-a).
- `verify-ca`: provjerava se lanac certifikata, ali ne i naziv domene; `verify-full`: provjeravaju se i lanac certifikata i naziv domene. Prvo se korijenski certifikati čitaju iz `SSL_CERT_FILE`; ako se ne pronađu, redom se pokušavaju uobičajeni sustavni paketi certifikata (Debian, RHEL, Alpine i drugi putovi), a na kraju se kao zadnja mogućnost koristi direktorij `SSL_CERT_DIR`.

## Poznata ograničenja

- `repl slot-status` ispisuje izvorni LSN iz `pg_replication_slots`; ukupno kašnjenje od kraja do kraja između `pgoutput`-a i TiKV-ova `ResolvedTs` zahtijeva izravnu vezu s izvršnim okruženjem TiKV-a/CDC-a, koju ovaj CLI ne uspostavlja.
- `doctor` izvještava o PD-u, prostoru ključeva, ukupnom broju regija, zdravstvenom stanju Storeova (uključujući `slow_score` koji PD pruža) te dostupnosti PG priključka; distribucija regija na razini tablica i otkrivanje vrućih točaka zahtijevaju dodatne statističke interfejse PD-a.

## Testovi

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokrivenost testovima:

- Analiza `clap_args`, prioritet konfiguracije `serde_nt`, `--sslmode` / `--no-tls` te format cilja `role@org`.
- Generiranje SQL-a, analiza trajanja, formatiranje JSON-a/CSV-a i logika dijeljenja u hash blokove.
- Lagani PG Wire simulacijski odgovornik izgrađen na `pg/net` poslušniku: podržava nešifriranu i SCRAM-SHA-256 provjeru autentičnosti, `shell -c`, `billing current`, provjeru DDL propuštanja za `org create` te propuštanje `42501`.
- `sslmode=allow` ponovno uspostavlja vezu i nadograđuje je na TLS nakon što se nešifrirana veza odbije zbog pogreške `28000`; veza ostaje upotrebljiva čak i ako dođe do pogreške `hash_page`.
- Simuliraju se krajnje točke PD-a i PG-a kako bi se provjerilo vraća li `doctor` kôd izlaska različit od nule kada je Store neaktivan ili preopterećen, kada nedostaje broj regija ili kada je traženi TLS odbijen.
