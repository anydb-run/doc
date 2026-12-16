# anydb_cli

`anydb` je objedinjena ulazna točka za upravljanje anydb putem naredbenog retka: služi i kao interaktivni klijent isključivo napisan u Rustu za PostgreSQL v3 i kao sveobuhvatno operativno rješenje za organizacije, baze podataka, uloge, replikaciju i naplatu. Binarna datoteka nosi naziv `anydb`, naziv krate je `anydb_cli`, a namjerno ne ovisi o `app/embed` kako bi se mogla izgrađivati paralelno s ugrađenim mehanizmom.

Protokolni sloj izravno ponovno koristi formatiranje i TLS prijenos iz [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kao i pakete za pokretanje, SCRAM-SHA-256 te kodiranje i dekodiranje `RowDescription` i `DataRow` iz [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Naredbe za keyspace i provjeru ispravnosti dostupne su putem PD HTTP API-ja v2 i ne zahtijevaju pokretanje vremena izvršavanja klijenta TiKV.

## Značajke

- Na hio vremenu izvršavanja s jednom jezgrom veze, TLS i PD HTTP zahtjevi svi se obrađuju na trenutnoj jezgri, bez dijeljenog stanja između niti.
- `clap_args` upravlja analizom naredbenog retka i podržava automatske opcije `--version` / `--help`; svaka podnaredba ima vlastitu zasebnu stranicu s uputama.
- `serde_nt` učitava konfiguraciju NestedText; redoslijed prioriteta fiksiran je: naredbeni redak > varijable okruženja > `.nt` > zadane vrijednosti.
- Autentifikacija podržava otvoreni tekst, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` upravljaju sigurnošću prijenosa; `--no-tls` ima najveći prioritet.
- Rezultati se dosljedno izbacuju kao poravnate tablice, CSV ili JSON; u JSON-u cijelobrojne i decimalne vrijednosti te logičke vrijednosti zadržavaju svoje izvorne tipove, dok se sve ostale vrijednosti izbacuju kao nizovi znakova.
- Ako poslužitelj vrati `42501`, postupak se prekida s kodom različitim od nule i ispisuje praktičan HINT.

## Izgradnja i pokretanje

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Možete ga također izravno pokrenuti:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalne opcije

| Opcija | Opis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd-a, zadano `127.0.0.1` |
| `--port <PORT>` | Luka, zadano `5432` |
| `--user <USER>` | Prijava uloge, koja se može zapisati kao `role@org` |
| `--password <PASSWORD>` | Lozinka; ako nije navedena, čita se iz `PGPASSWORD` |
| `--database <DATABASE>` | Ciljna baza podataka |
| `--org <ORG>` | Organizacija sesije; ima prednost nad organizacijom u `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefiks keyspace-a za API v2, zadano `anydb` |
| `--pd <PD>` | PD HTTP adresa, zadano `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Prisiljava nešifriranu komunikaciju, zanemarujući `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; podrazumijevano `table` |
| `--config <PATH>` | Učitava `.nt` konfiguracijsku datoteku |

Izričito navedeni `--keyspace-prefix` šalje se anydbd-u kao početni parametar `keyspace`, a istodobno ga podnaredbe `keyspace` / `doctor` koriste za pristup PD API-ju v2.

Usmjeravanje prijavljivanja usklađeno je s `pg/server`:

1. `--org` prenosi se putem početnog parametra `org` i `options=-c org=...`.
2. `--user role@org` izravno prenosi složeno ime uloge poslužitelju radi rješavanja.
3. TLS SNI koristi `--host`; ako certifikat nadjašava konvenciju `<org>.domain`, poslužitelj određuje org iz najlijevije oznake.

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

`default_org_timeout` služi kao zamjenska vrijednost za `statement_timeout` samo kada u `org create` / `org set-timeout` nisu izričito navedeni parametri vremenskog ograničenja. CLI ne nameće globalni strogi gornji prag; stvarno ograničenje je najmanja nenulta vrijednost među razinama org-a, baze podataka, uloge i sesije.

## Podnaredbe

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` se može ponavljati. U interaktivnom načinu naredbe završavaju znakom `;`, a `\q`, `quit` ili `exit` prekidaju sesiju. `RowDescription` i `DataRow` izravno obrađuje sloj protokola; način tablice prikuplja retke radi izračunavanja širine stupaca; podržani su i CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` je podrazumijevano samo za učitavanje; ako keyspace ne postoji, dodajte `--auto-create` kako biste poslali zahtjev `POST /pd/api/v2/keyspaces`. `state` vraća kod izlaza različit od nule kada stanje nije `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` izvršava `SET anydb.org` u trenutačnoj sesiji i ta se postavka ne zadržava nakon završetka procesa; sljedeće naredbe trebaju izričito navesti `--org acme`.

Parametri vremenskog ograničenja podržavaju nastavke `ms`, `s`, `m`, `h` i `d`, generirajući `CREATE ORG ... WITH (...)` ili `ALTER ORG ... SET (...)`.

### `baza podataka`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ako `SET` premaši trenutni limit organizacije ili postavi unutarorganizacijski limit na `0`, poslužitelj vraća `42501`; CLI ga prikazuje bez izmjena i predlaže smanjenje vrijednosti ili kontaktiranje `OrgAdmina`. `RESET` uzrokuje da podređeni sloj ponovno naslijedi limit organizacije.

### `uloga`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Uloge su pohranjene u `SYS_META_ROLE` (fizička tablica 14) i izolirane su po organizaciji; uloga s istim imenom nevidljiva je u drugim organizacijama. `--conn-limit` i ograničenja vremenskog trajanja također su ograničena gornjim limitom organizacije.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` provodi paginaciju skupa ključeva putem `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), izračunavajući deterministički XOF-haš od 256 bitova (`ihash`) red po red uz O(1) memoriju. Svaki blok uspoređuje broj redaka i haš; pri prvoj neusklađenosti ispisuje se broj verificiranih redaka i vraća se kôd izlaza različit od nule. `--sslmode` / `--no-tls` primjenjuju se istodobno na oba kraja.

### `upotreba` / `fakturiranje`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Upiti samo za čitanje protiv `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. `export` automatski prelazi na CSV kada je globalni format `table`; za izvoz u formatu JSON upotrijebite `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Redom provjerava verziju PD-a, status keyspacea API-ja v2, broj regija, popis pohrana (uključujući `slow_score` ako ga PD dostavlja), te povezanost u običnom tekstu i odgovor na `SSLRequest` na PostgreSQLovom priključku. Vraća se kôd izlaza različit od nule kada PD, TiKV (broj regija ili status pohrane) ili PostgreSQLovi ispitnici ne uspiju, ili kada neki keyspace nedostaje ili je onesposobljen, kada je pohrana neaktivna ili povučena (tombstoned), ili kada `slow_score` premašuje 1; puni dijagnostički ispis i dalje se generira.

## Napomene o TLS-u

- `disable`: šalje samo poruku `StartupMessage` u običnom tekstu.
- `allow`: najprije šalje poruku `StartupMessage` u običnom tekstu; ako poslužitelj odbije (npr. kod `28000`), ponovno se povezuje i nadograđuje vezu na TLS putem `SSLRequest`. U skladu s libpq-om.
- `prefer`: najprije šalje `SSLRequest`; nadograđuje vezu na TLS ako poslužitelj prihvati, a u slučaju odbijanja ili neuspjeha rukovanja vraća se na običan tekst.
- `require`: nadogradnja na TLS obvezna je, ali certifikat se ne provjerava (u skladu s libpq semanticom).
- `verify-ca`: provjerava lanac certifikata, ali ne i naziv domene; `verify-full`: provjerava i lanac i naziv domene. Korijenski certifikat najprije se čita iz `SSL_CERT_FILE`; u suprotnom se redom provjeravaju uobičajeni sistemski spremnici (Debian, RHEL, Alpine i drugi putovi), a kao posljednje rješenje koristi se direktorij `SSL_CERT_DIR`.

## Poznata ograničenja

- `repl slot-status` izbacuje sirovi LSN iz `pg_replication_slots`; mjerenje ukupnog kašnjenja za `pgoutput` i TiKV `ResolvedTs` zahtijeva izravnu vezu s radnim okruženjem TiKV/CDC-a, koju ovaj CLI ne uspostavlja.
- `doctor` izvještava o PD-u, keyspaceu, ukupnom broju regija, stanju pohrana (uključujući `slow_score` koji PD objavljuje) i dostupnosti PG priključka; raspodjela regija po tablicama i otkrivanje vrućih točaka zahtijevaju dodatne interfejse PD statistike.

## Testovi

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokrivenost testova:

- parsiranje `clap_args`, prioritet konfiguracije `serde_nt`, `--sslmode` / `--no-tls` te formatiranje cilja `role@org`.
- generiranje SQL-a, parsiranje trajanja, formatiranje JSON-a/CSV-a i logika dijeljenja na hash-područja.
- lagani mock-odgovarač za PG Wire izgrađen na temelju `pg/net`-ovog slušatelja: autentikacija u otvorenom tekstu i SCRAM-SHA-256, provjera propuštanja DDL naredbi `shell -c`, `billing current` i `org create`, te propuštanje koda `42501`.
- `sslmode=allow` ponovno se povezuje i nadograđuje vezu na TLS nakon što je običan tekst odbijen kodom `28000`; veza ostaje ponovno upotrebljiva nakon pogreške `hash_page`.
- Simulira PD i PG krajnje točke kako bi provjerio vraća li `doctor` izlazni kod različit od nule kada je Store izvan mreže ili preopterećen, kada nedostaje broj regija ili kada je zahtijevani TLS odbijen.
