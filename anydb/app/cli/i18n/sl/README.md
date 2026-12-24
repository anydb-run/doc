# anydb_cli

`anydb` je enoten ukazno-vrstični vstop za anydb: gre tako za interaktivnega odjemalca, pisana povsem v Rustu, za PostgreSQL v3, kot za celovito orodje za upravljanje organizacij, podatkovnih baz, vlog, repliciranja in obračunavanja. Izvedljiva datoteka se imenuje `anydb`, crate pa `anydb_cli`; zavestno se izogiba odvisnosti od `app/embed`, da se lahko gradi vzporedno z vgrajenim pogonom.

Protokolna plast neposredno ponovno uporablja obliko okvirjev in TLS-prenos iz [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ter kodiranje in dekodiranje začetnih paketov, SCRAM-SHA-256, `RowDescription` in `DataRow` iz [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Prostor ključev in ukazi za preverjanje stanja so dostopni prek PD HTTP API v2, brez zagona izvedenega okolja odjemalca TiKV.

## Značilnosti

- V okolju `hio` z enim jedrom se povezave, TLS in zahtevki PD HTTP obdelujejo na trenutnem jedru; med nitmi se stanje ne deli.
- `clap_args` skrbi za razčlenjevanje ukazne vrstice in samodejno zagotavlja `--version` / `--help`; vsak podukaz ima svojo pomožno stran.
- `serde_nt` se uporablja za branje konfiguracij NestedText; prednostni vrstni red je fiksno določen: ukazna vrstica > spremenljivke okolja > datoteka `.nt` > privzete vrednosti.
- Avtentikacija podpira navadno besedilo, MD5 in SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` in `--no-tls` nadzorujeta varnost prenosa; `--no-tls` ima najvišjo prednost.
- Rezultati se enotno izpišejo v obliki poravnane tabele, CSV-ja ali JSON-ja; v JSON-ju se celoštevilske, plavajoče in booleve vrednosti ohranijo v izvornih tipih, vse ostale vrednosti pa se izpišejo kot nizi.
- Ko strežnik vrne `42501`, se postopek konča z netičelno izstopno kodo in izpiše operativno opombo HINT.

## Gradnja in zagon

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Lahko tudi neposredno zaženete:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalne možnosti

| Možnost | Opis |
| --- | --- |
| `--host <HOST>` | Naslov PostgreSQL / anydbd, privzeto `127.0.0.1` |
| `--port <PORT>` | Vrata, privzeto `5432` |
| `--user <USER>` | Vloga za prijavo, ki jo je mogoče zapisati v obliki `role@org` |
| `--password <PASSWORD>` | Geslo; če ni navedeno, se prebere iz `PGPASSWORD` |
| `--database <DATABASE>` | Ciljna podatkovna baza |
| `--org <ORG>` | Organizacija seje; ima prednost pred organizacijo v `role@org` |
| `--keyspace-prefix <PREFIX>` | Predpona prostora ključev za API v2, privzeto `anydb` |
| `--pd <PD>` | Naslov PD HTTP, privzeto `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Prisili uporabo nešifriranega prenosa in prezre `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; privzeto `table` |
| `--config <PATH>` | Naloži konfiguracijsko datoteko `.nt` |

Eksplicitno navedena `--keyspace-prefix` se kot začetni parameter `keyspace` posreduje anydbd, hkrati pa jo podukaza `keyspace` / `doctor` uporabita za dostop do PD API v2.

Usmerjanje prijave je skladno s `pg/server`:

1. `--org` se posreduje prek začetnega parametra `org` in `options=-c org=...`.
2. `--user role@org` sestavljeno ime vloge neposredno posreduje strežniku v razčlenitev.
3. TLS SNI uporablja `--host`; ko certifikat ustreza konvenciji `<org>.domain`, strežnik iz najlevjega označevalca razčleni org.

## Konfiguracijske datoteke

Primer konfiguracije NestedText:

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

`default_org_timeout` se kot rezervna vrednost za `statement_timeout` uporabi le, če pri `org create` / `org set-timeout` eksplicitno ni naveden časovni parameter. CLI ne določa globalne stroge zgornje meje; dejansko veljavna omejitev je najmanjša netičelna vrednost med ravnmi organizacije, podatkovne baze, vloge in seje.

## Podukazi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` je mogoče uporabiti večkrat. V interaktivnem načinu se stavki končajo z `;`, sejo pa lahko prekinejo `\q`, `quit` ali `exit`. `RowDescription` in `DataRow` neposredno razčlenjuje protokolni sloj; način tabele zbira vrstice za izračun širin stolpcev; podprta sta tudi formati CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` privzeto izvaja samo nalaganje; če prostor ključev ne obstaja, lahko dodate `--auto-create`, da se pošlje zahtevek `POST /pd/api/v2/keyspaces`. Če stanje ni `ENABLED`, `state` vrne netičelno izstopno kodo.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` v trenutni seji izvede `SET anydb.org`, vendar ta nastavitev po koncu postopka ni ohranjena; nadaljnja ukaza morajo eksplicitno navesti `--org acme`.

Parameter časovne omejitve podpira priponke `ms`, `s`, `m`, `h` in `d` ter ustvari `CREATE ORG ... WITH (...)` ali `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ko `SET` preseže trenutno zgornjo mejo organizacije ali ko se notranja zgornja meja organizacije nastavi na `0`, strežnik vrne `42501`; CLI napako izpiše nespremenjeno in priporoči zmanjšanje vrednosti ali stik z `OrgAdmin`. `RESET` povzroči, da podravni nivo znova podeduje zgornjo mejo organizacije.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Vloge so shranjene v `SYS_META_ROLE` (fizična tabela 14) in ločene po organizacijah; vloga z istim imenom v drugih organizacijah ni vidna. Tudi `--conn-limit` in časovne zgornje meje so podvržene zgornjim mejam organizacije.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` z `ORDER BY <pk>` (tj. `WHERE (pk...) > (last_pk...)`) izvaja strančenje s ključevim sklopom ter z O(1) pomnilnika po vrsticah pretaka in izračunava 256-bitni deterministični XOF-haš (`ihash`). Vsak blok primerja število vrstic in haš; ob prvi odkriti razliki izpiše število potrjenih vrstic in vrne netičelno izstopno kodo. `--sslmode` / `--no-tls` se uporabi na obeh koncih.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Samo za branje poizvedbe za `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` in `pg_billing_usage_daily`. Ko je globalni format `table`, se `export` samodejno vrne na CSV; z `--format json` ga lahko izvozite v JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Zaporedoma preverite različico PD, stanje ključnega prostora API v2, število regij, seznam trgov (če PD zagotavlja `slow_score`, ga preverite tudi) ter nešifrirano povezavo na vrati PostgreSQL in odziv `SSLRequest`. Če zaznavanje PD, TiKV (število regij ali stanje trgov) ali PostgreSQL ne uspe, ali če ključni prostor manjka ali je onemogočen, trgov neaktiven ali v stanju groba (tombstone), ali `slow_score` preseže 1, bo program vrnil nestandardno izstopno kodo; celovit diagnostični izpis pa bo vseeno ustvarjen.

## Pojasnila o TLS

- `disable`: pošlje samo nešifrirano `StartupMessage`.
- `allow`: najprej pošlje nešifrirano `StartupMessage`; če strežnik zahtevo zavrne (npr. vrne `28000`), se znova poveže in prek `SSLRequest` nadgradi na TLS. V skladu z obnašanjem libpq.
- `prefer`: najprej pošlje `SSLRequest`; če strežnik sprejme, se nadgradi na TLS, če pa zavrne ali uskladitev ne uspe, se vrne na nešifrirano povezavo.
- `require`: nadgradnja na TLS je obvezna, vendar se potrdil ne preverjajo (v skladu s semantiko libpq).
- `verify-ca`: preveri verigo potrdil, vendar ne preveri imena gostitelja; `verify-full`: preveri tako verigo potrdil kot ime gostitelja. Najprej iz `SSL_CERT_FILE` naloži korenska potrdila; če jih ne najde, po vrsti poskusi s pogostimi sistetskimi paketi potrdil (Debian, RHEL, Alpine in druge poti), nazadnje pa se vrne na imenik `SSL_CERT_DIR`.

## Znane omejitve

- `repl slot-status` izpisuje izvirni LSN iz `pg_replication_slots`; medkončna zakasnitev med `pgoutput` in TiKV `ResolvedTs` zahteva neposredno povezavo s TiKV/CDC izvedenim okoljem, tega pa ta CLI ne vzpostavlja.
- `doctor` poroča o PD, ključnem prostoru, skupnem številu regij, zdravju trgov (vključno s `slow_score`, ki ga zagotavlja PD) ter dostopnosti vrat PG; porazdelitev regij na ravni tabel in zaznavanje vročih točk zahtevata dodatne statistične vmesnike PD.

## Testi

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokritost testiranja:

- Razčlenjevanje `clap_args`, prednostni vrstni red nastavitev `serde_nt`, `--sslmode` / `--no-tls` ter oblika cilja `role@org`.
- Ustvarjanje SQL, razčlenjevanje trajanj, oblikovanje JSON/CSV in logika delitve v bloke po vrstni vrednosti (hash).
- Lahek simulirani odzivnik PG Wire, zgrajen na poslušalcu `pg/net`: podpira nešifrirano in SCRAM-SHA-256 preverjanje pristnosti, `shell -c`, `billing current`, preverjanje neposrednega posredovanja DDL `org create` ter neposredno posredovanje napake `42501`.
- `sslmode=allow` se po zavrnitvi nešifrirane povezave zaradi napake `28000` znova poveže in nadgradi na TLS; povezavo je mogoče ponovno uporabiti tudi ob napaki `hash_page`.
- Simulirana končna točka PD in PG za preverjanje, ali `doctor` vrne nestandardno izstopno kodo, ko je trgov neaktiven ali preobremenjen, ko manjka število regij ali ko je zahtevani TLS zavrnjen.
