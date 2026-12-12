# anydb_cli

`anydb` je jedinstveni ulaz za upravljanje anydbom putem naredbenog retka: istodobno interaktivni klijent za PostgreSQL v3 potpuno implementiran u Rustu te sveobuhvatno alatno rješenje za upravljanje najamnicima, bazama podataka, ulogama, replikacijom i naplatom. Binarna datoteka nosi naziv `anydb`, crate naziv `anydb_cli`; namjerno ne ovisi o `app/embed`, pa se može izgrađivati paralelno s ugrađenim mehanizmom.

Protokolni sloj izravno ponovno koristi razdjeljivanje na okvire i TLS prijenos iz [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kao i paket pokretanja, SCRAM-SHA-256 te kodiranje i dekodiranje `RowDescription` i `DataRow` iz [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace i naredbe za provjere pristupaju se putem PD HTTP API v2, bez potrebe za pokretanjem izvršnog okruženja klijenta TiKV.

## Značajke

- U jednojezgrenom `hio` izvršnom okruženju sve veze, TLS i PD HTTP zahtjevi obavljaju se na istoj jezgri, bez dijeljenja stanja između niti.
- `clap_args` zadužen je za parsiranje naredbenog retka, s automatskom podrškom za `--version` / `--help`; svaka podnaredba ima zasebnu stranicu s uputama.
- `serde_nt` čita konfiguracije u formatu NestedText; prioriteti su fiksno postavljeni kao naredbeni redak > okruženjske varijable > `.nt` > zadane vrijednosti.
- Autentifikacija podržava cleartext, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` upravljaju sigurnošću prijenosa; `--no-tls` ima najviši prioritet.
- Rezultati se dosljedno izbacuju kao poravnata tablica, CSV ili JSON; u JSON-u cijeli brojevi, razlomci s pomičnim zarezom i booleanske vrijednosti ostaju izvornih tipova, a sve ostalo izbacuje se kao niz znakova.
- Kada poslužitelj vrati `42501`, proces izlazi s kodom različitim od nule i ispisuje HINT koji omogućuje poduzimanje radnje.

## Izgradnja i pokretanje

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Moguće je i izravno pokrenuti:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalne opcije

| Opcija | Opis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQLa / anydbd-a, zadano `127.0.0.1` |
| `--port <PORT>` | Luka, zadano `5432` |
| `--user <USER>` | Uloga za prijavu, može se napisati kao `role@tenant` |
| `--password <PASSWORD>` | Lozinka; ako nije navedena, čita se iz `PGPASSWORD` |
| `--database <DATABASE>` | Ciljna baza podataka |
| `--tenant <TENANT>` | Zakupac sesije; ima prednost nad zakupcem iz `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefiks keyspacea za API v2, zadano `anydb` |
| `--pd <PD>` | PD HTTP adresa, zadano `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Prisiljava nešifriranu komunikaciju, zanemaruje `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, zadano `table` |
| `--config <PATH>` | Učitava konfiguracijsku datoteku `.nt` |

Eksplicitno navedeni `--keyspace-prefix` šalje se anydbd-u kao pokretački parametar `keyspace`, a ujedno služi podnaredbama `keyspace` / `doctor` za pristup PD API v2.

Usmjeravanje prijave usklađeno je s `pg/server`:

1. `--tenant` prenosi se putem pokretačkog parametra `tenant` i `options=-c tenant=...`.
2. `--user role@tenant` izravno predaje složeno ime uloge poslužniku na rješavanje.
3. TLS SNI koristi `--host`; kada se certifikat prema konvenciji `<tenant>.domain` prepiše, poslužnik određuje zakupca na temelju najlijevije oznake.

## Konfiguracijska datoteka

Primjer konfiguracije NestedText:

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

`default_tenant_timeout` služi kao rezervna vrijednost za `statement_timeout` samo kada se pri `tenant create` / `tenant set-timeout` eksplicitno ne navede nijedan parametar vremenskog ograničenja. CLI ne nameće nikakav globalni strogi gornji prag; konačno ograničenje određuje se kao najmanja nenulta vrijednost među četiri razine: zakupac, baza, uloga i sesija.

## Podnaredbe

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` se može ponavljati. U interaktivnom načinu naredbe se završavaju znakom `;`, a izlaz je moguć putem `\q`, `quit` ili `exit`. `RowDescription` i `DataRow` izravno analizira sloj protokola; način prikaza tablice prikuplja retke radi izračuna širine stupaca. CSV / JSON također su podržani.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` se zadano samo učitava; ako nedostaje, dodajte `--auto-create` kako bi se izvršilo `POST /pd/api/v2/keyspaces`. `state` vraća kôd izlaza različit od nule kada stanje nije `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` u trenutačnoj sesiji izvršava `SET anydb.tenant`, ali promjena se ne zadržava nakon završetka procesa; za daljnje naredbe eksplicitno navedite `--tenant acme`.

Parametri vremenskog ograničenja podržavaju nastavke `ms`, `s`, `m`, `h` i `d`, te generiraju `CREATE TENANT ... WITH (...)` ili `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ako `SET` prekorači gornji prag trenutačnog zakupca ili postavi gornji prag unutar zakupca na `0`, poslužnik vraća `42501`; CLI ga prikazuje bez izmjena i preporučuje smanjenje vrijednosti ili kontaktiranje `TenantAdmin`. `RESET` omogućuje podrazinama da ponovno naslijede gornji prag zakupca.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Uloge su pohranjene u `SYS_META_ROLE` (fizička tablica 14) i izolirane po zakupcu; uloge istog imena nisu vidljive u drugim zakupcima. `--conn-limit` i gornji pragovi vremena također su podložni gornjem pragu zakupca.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` izvodi keyset paginaciju prema `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), redom u toku izračunava 256-bitni deterministički XOF heš (`ihash`), uz memorijsku potrošnju O(1). Svaki blok uspoređuje broj redaka i heš; prva razlika ispisuje broj provjerenih redaka i vraća kôd izlaza različit od nule. `--sslmode` / `--no-tls` istodobno se primjenjuju na oba kraja.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ispituje samo za čitanje `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` i `pg_billing_usage_daily`. Kada je globalni format `export` postavljen na `table`, automatski se koristi CSV; JSON se može izvesti s `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Redom provjerava verziju PD-a, stanje keyspacea API-ja v2, broj regija, popis storeova (uključujući `slow_score`, ako ga PD pruža) te nešifriranu povezanost s PostgreSQLovom lukom i odgovor na `SSLRequest`. Ako detekcija PD-a, TiKV-a (broj regija ili stanje storea) ili PostgreSQLa ne uspije, ili ako keyspace nedostaje, nije omogućen, store je izvan mreže, ima status grobnice ili je `slow_score` veći od 1, vraća se kôd izlaza različit od nule, ali se dijagnostički rezultati i dalje u cijelosti ispisuju.

## Objašnjenje TLS-a

- `disable`: šalje samo nešifrirani `StartupMessage`.
- `allow`: najprije šalje nešifrirani `StartupMessage`; ako ga poslužitelj odbije (primjerice kodom `28000`), ponovno se povezuje i nadograđuje vezu na TLS putem `SSLRequest`. U skladu je s libpq-om.
- `prefer`: najprije šalje `SSLRequest`; ako ga poslužitelj prihvati, nadograđuje vezu na TLS, a ako ga odbije ili rukovanje ne uspije, vraća se na nešifriranu vezu.
- `require`: TLS se mora nadograditi, ali certifikati se ne provjeravaju (u skladu sa značenjem libpq-a).
- `verify-ca`: provjerava lanac certifikata, ali ne provjerava naziv domene; `verify-full`: provjerava i lanac certifikata i naziv domene. Korijenski certifikat najprije se čita iz `SSL_CERT_FILE`, a ako on ne postoji, redom se traže uobičajeni sistemski paketi (putevi za Debian, RHEL, Alpine i dr.), nakon čega se kao posljednja opcija koristi direktorij `SSL_CERT_DIR`.

## Poznate granice

- `repl slot-status` ispisuje izvorni LSN iz `pg_replication_slots`; za end-to-end latenciju `pgoutput` i TiKV-ov `ResolvedTs` potrebna je izravna veza s radnim okruženjem TiKV/CDC, a ovaj CLI tu vezu ne uspostavlja.
- `doctor` prikazuje stanje PD-a, keyspacea, ukupni broj regija i storeova (uključujući `slow_score` koji izlaže PD) te dostupnost PG-ove luke; raspodjela regija po tablicama i informacije o vrućim točkama zahtijevaju dodatne PD-ove interfejse za statistiku.

## Testiranje

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokrivenost testiranja:

- Parsiranje `clap_args`, prioriteti konfiguracije `serde_nt`, `--sslmode` / `--no-tls` te formatiranje cilja `role@tenant`.
- Generiranje SQL-a, parsiranje trajanja, formatiranje JSON-a/CSV-a i logika dijeljenja hešova na blokove.
- Lagani mock odgovarač PG Wirea postavljen pomoću `pg/net` listenera: nešifrirana i SCRAM-SHA-256 autentifikacija, `shell -c`, `billing current`, provjera DDL-ova `tenant create` u izvornom obliku, kao i prosljeđivanje `42501`.
- `sslmode=allow` ponovno se povezuje i nadograđuje vezu na TLS nakon što se nešifrirani zahtjev odbije kodom `28000`; veza se i dalje može ponovno upotrijebiti nakon pogreške u `hash_page`.
- Simuliraju se krajnje točke PD-a i PG-a kako bi se provjerilo vraća li `doctor` kôd izlaza različit od nule kada su storeovi izvan mreže ili preopterećeni, kada nedostaje broj regija ili kada je obvezna TLS nadogradnja odbijena.
