# anydb_cli

`anydb` je enotna ukazovrstniška vstopna točka za anydb: hkrati je interaktivni odjemalec PostgreSQL v3, implementiran povsem v Rustu, in celovito orodje za upravljanje najemnikov, baz podatkov, vlog, replikacije ter obračunavanja. Binarna datoteka se imenuje `anydb`, crate pa `anydb_cli`. Namenoma ni odvisen od `app/embed`, zato ga je mogoče graditi vzporedno z vgrajenim pogonom.

Protokolna plast neposredno ponovno uporablja razčlenjevanje okvirjev in TLS-prenos iz [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), začetne pakete, SCRAM-SHA-256 ter kodiranje in dekodiranje `RowDescription` in `DataRow` iz [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Do keyspacea in ukazov za pregled se dostopa prek PD HTTP API v2, zato ni treba zagnati izvedbenega okolja odjemalca TiKV.

## Značilnosti

- V enojedrnem okolju `hio` se povezave, TLS in zahtevki PD HTTP izvajajo na trenutnem jedru, brez skupnega stanja med nitmi.
- `clap_args` skrbi za razčlenjevanje ukazne vrstice in podpira samodejni prikaz `--version` / `--help`; vsak podukaz ima lastno pomožno stran.
- `serde_nt` bere konfiguracije v obliki NestedText; prednostni vrstni red je fiksiran: ukazna vrstica > okoljske spremenljivke > `.nt` > privzete vrednosti.
- Avtentikacija podpira cleartext, MD5 in SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` in `--no-tls` nadzorujeta varnost prenosa; `--no-tls` ima najvišjo prednost.
- Rezultati se enotno izpisujejo v obliki poravnane tabele, CSV-ja ali JSON-a; v JSON-u ohranijo izvorne tipe celih števil, realnih števil in logičnih vrednosti, preostali podatki pa se izpišejo kot nizi.
- Ko strežnik vrne `42501`, proces konča z neničelno izstopno kodo in izpiše uporabniški HINT.

## Gradnja in zagon

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Lahko ga tudi neposredno zaženete:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalne možnosti

| Možnost | Opis |
| --- | --- |
| `--host <HOST>` | Naslov PostgreSQL / anydbd, privzeto `127.0.0.1` |
| `--port <PORT>` | Vrata, privzeto `5432` |
| `--user <USER>` | Vloga za prijavo; lahko jo zapišete kot `role@tenant` |
| `--password <PASSWORD>` | Geslo; če ni podano, se prebere iz `PGPASSWORD` |
| `--database <DATABASE>` | Ciljna baza podatkov |
| `--tenant <TENANT>` | Najemnik seje; ima prednost pred najemnikom v `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Predpona keyspacea za API v2, privzeto `anydb` |
| `--pd <PD>` | Naslov PD HTTP, privzeto `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Prisili nešifriran prenos in prezre `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, privzeto `table` |
| `--config <PATH>` | Naloži datoteko konfiguracije `.nt` |

Izrecno podani `--keyspace-prefix` se kot začetni parameter `keyspace` pošlje anydbd, hkrati pa ga uporabljajo podukaza `keyspace` / `doctor` za dostop do PD API v2.

Usmerjanje prijav je usklajeno s `pg/server`:

1. `--tenant` se posreduje prek začetnega parametra `tenant` in `options=-c tenant=...`.
2. `--user role@tenant` sestavljeno ime vloge neposredno preda strežniku v razčlenitev.
3. TLS SNI uporablja `--host`; ko certifikat po dogovoru `<tenant>.domain` preseže, strežnik najemnik določi na podlagi najbolj levo postavljene oznake.

## Konfiguracijske datoteke

Primer konfiguracije NestedText:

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

`default_tenant_timeout` se uporabi kot rezervna vrednost za `statement_timeout` le, če pri `tenant create` / `tenant set-timeout` ni izrecno podan noben parameter časovne omejitve. CLI ne uvede nobene globalne trdne zgornje meje; končno omejitev določi najmanjša neničelna vrednost med najemnikom, bazo podatkov, vlogo in sejo.

## Podukazi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` je mogoče navesti večkrat. V interaktivnem načinu se stavki končajo z `;`, za izhod pa se uporabi `\q`, `quit` ali `exit`. `RowDescription` in `DataRow` neposredno razčleni protokolna plast; način tabele zbere vrstice za izračun širin stolpcev, podprta pa sta tudi CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` privzeto samo naloži; če keyspacea ni, se ob dodanem `--auto-create` izvede `POST /pd/api/v2/keyspaces`. `state` vrne izstopno kodo, ki ni nič, če stanje ni `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` v trenutni seji izvede `SET anydb.tenant`, vendar sprememba po koncu procesa ne ostane; naslednje ukaze zato izrecno podajte z `--tenant acme`.

Parameterji časovnih omejitev podpirajo priponke `ms`, `s`, `m`, `h` in `d` ter ustvarijo `CREATE TENANT ... WITH (...)` ali `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Če `SET` prekorači zgornjo mejo trenutnega najemnika ali notranjo mejo najemnika nastavi na `0`, strežnik vrne `42501`; CLI jo neposredno prikaže in priporoči zmanjšanje vrednosti ali stik z `TenantAdmin`. `RESET` povzroči, da podrejene plasti znova podedujejo zgornjo mejo najemnika.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Vloge so shranjene v `SYS_META_ROLE` (fizična tabela 14) in so izolirane po najemnikih; vloga z istim imenom v drugih najemnikih ni vidna. Tudi `--conn-limit` in časovne omejitve so podvržene zgornji meji najemnika.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` izvaja paginacijo s ključnim nizom po `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), vrstico za vrstico pretakanjsko izračunava 256-bitni deterministični XOF-haš (`ihash`), poraba pomnilnika pa znaša O(1). Vsak blok primerja število vrstic in haš; ob prvi razliki se izpiše število preverjenih vrstic in vrne neničelna koda izhoda. `--sslmode` / `--no-tls` hkrati veljata za oba konca.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Samo za branje so na voljo poizvedbe `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` in `pg_billing_usage_daily`. Ko je globalni format `table`, `export` samodejno preide na CSV; JSON je mogoče izvoziti z `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Zaporedoma se preverjajo različica PD, stanje keyspace-a API v2, število regij, seznam strežnikov (vključno s `slow_score`, če ga PD zagotavlja) ter nešifrirana dosegljivost na vratih PostgreSQL in odziv `SSLRequest`. Če zaznavanje PD, TiKV (število regij ali stanje strežnika) ali PostgreSQL ne uspe, če keyspace manjka, ni omogočen, je strežnik neaktiven, v tombstone stanju ali je `slow_score` višji od 1, se vrne neničelna koda izhoda; diagnosticni rezultati se kljub temu v celoti izpišejo.

## Pojasnilo o TLS

- `disable`: pošlje samo nešifrirani `StartupMessage`.
- `allow`: najprej pošlje nešifrirani `StartupMessage`; če strežnik zavrne (npr. `28000`), se znova poveže in prek `SSLRequest` nadgradi na TLS. V skladu s libpq.
- `prefer`: najprej pošlje `SSLRequest`; če ga strežnik sprejme, se nadgradi na TLS, če pa ga zavrne ali rokovanje ne uspe, se vrne k nešifrirani povezavi.
- `require`: nadgradnja na TLS je obvezna, potrdila pa se ne preverjajo (v skladu s semantiko libpq).
- `verify-ca`: preverja verigo potrdil, ne preverja pa imena gostitelja; `verify-full`: preverja verigo potrdil in ime gostitelja. Korenska potrdila se najprej iščejo v `SSL_CERT_FILE`, sicer po vrsti v pogostih sistemskih sklopih potrdil (poti za Debian, RHEL, Alpine itd.), nazadnje pa v imeniku `SSL_CERT_DIR`.

## Znane omejitve

- `repl slot-status` izpiše izvorni LSN iz `pg_replication_slots`; zakasnitev `pgoutput` od konca do konca in TiKV `ResolvedTs` zahtevata neposredno povezavo z izvajanjem TiKV/CDC, ta CLI te povezave ne vzpostavi.
- `doctor` poroča o PD, keyspace-u, skupnem številu regij, zdravju strežnikov (vključno s `slow_score`, ki ga razkriva PD) in dosegljivosti vrat PG; porazdelitev regij po tabelah in vroče točke zahtevajo dodatne statistične vmesnike PD.

## Testiranje

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokritost testov:

- Razčlenjevanje `clap_args`, prednostni red konfiguracije `serde_nt`, `--sslmode` / `--no-tls` in oblikovanje ciljev `role@tenant`.
- Generiranje SQL-ja, razčlenjevanje trajanja, oblikovanje JSON/CSV in logika razdeljevanja hašev na bloke.
- Lahek mock odzivnik PG Wire, zgrajen z ojačevalnikom `pg/net`: nešifrirana avtentikacija in avtentikacija SCRAM-SHA-256, `shell -c`, `billing current`, DDL `tenant create` z izvirnim preverjanjem ter prehod `42501`.
- `sslmode=allow` se po zavrnitvi nešifrirane povezave z `28000` znova poveže in nadgradi na TLS; po napaki v `hash_page` je povezavo še vedno mogoče ponovno uporabiti.
- Simulacija končnih točk PD in PG za preverjanje, da `doctor` vrne neničelno kodo izhoda, ko je strežnik neaktiven ali pod visoko obremenitvijo, ko manjka število regij ali ko se zahtevani TLS zavrne.
