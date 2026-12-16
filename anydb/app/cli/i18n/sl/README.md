# anydb_cli

`anydb` je poenotena ukazno-vrstična vhodna točka za anydb: hkrati predstavlja interaktivni odjemalec v čistem Rustu za PostgreSQL v3 in celovito orodje za upravljanje organizacij, podatkovnih baz, vlog, replikacije ter obračunavanja. Izvedljiva datoteka se imenuje `anydb`, imenik pa `anydb_cli`. Namenoma ne uporablja odvisnosti od `app/embed`, zato ga je mogoče graditi vzporedno z vgrajenim pogonom.

Protokolarna plast neposredno ponovno uporablja oblikovanje paketov in prenos prek TLS iz [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), začetne pakete, SCRAM-SHA-256 ter kodiranje in dekodiranje `RowDescription` in `DataRow` pa iz [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Ukazi za ključevni prostor in preverjanje stanja so dostopni prek PD HTTP API v2 in ne zahtevajo zagona časa izvrševanja odjemalca TiKV.

## Značilnosti

- V okolju `hio` z enim jedrom se povezave, TLS in zahtevki PD HTTP obdelujejo na trenutnem jedru, brez skupnega stanja med nitmi.
- `clap_args` skrbi za razčlenjevanje ukazne vrstice in podpira samodejno prikaz `--version` / `--help`; vsak podukaz ima svojo namensko stran s pomočjo.
- `serde_nt` bere nastavitve NestedText; prednostni vrstni red je fiksno določen kot ukazna vrstica > spremenljivke okolja > `.nt` > privzete vrednosti.
- Pristopanje podpira nešifrirano besedilo, MD5 in SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` in `--no-tls` nadzorujeta varnost prenosa; `--no-tls` ima najvišjo prednost.
- Rezultati se dosledno izpisujejo kot poravnane tabele, CSV ali JSON; v formatu JSON ohranjajo cela števila, števila s plavajočo vejico in logične vrednosti svoje izvorne tipe, vse druge vrednosti pa se izpišejo kot nizi.
- Ko strežnik vrne `42501`, postopek konča z neničkovo kodo in izpiše uporabniški HINT.

## Gradnja in zagon

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Program lahko zaženete tudi neposredno:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalne možnosti

| Možnost | Opis |
| --- | --- |
| `--host <HOST>` | Naslov PostgreSQL / anydbd, privzeto `127.0.0.1` |
| `--port <PORT>` | Vrata, privzeto `5432` |
| `--user <USER>` | Prijavna vloga, ki jo je mogoče zapisati kot `role@org` |
| `--password <PASSWORD>` | Geslo; če ni navedeno, se prebere iz `PGPASSWORD` |
| `--database <DATABASE>` | Ciljna podatkovna baza |
| `--org <ORG>` | Organizacija seje; ima prednost pred organizacijo v `role@org` |
| `--keyspace-prefix <PREFIX>` | Predpona ključevnega prostora za API v2, privzeto `anydb` |
| `--pd <PD>` | Naslov PD HTTP, privzeto `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Prisili uporabo nešifrirane povezave, pri čemer se prezre `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; privzeto `table` |
| `--config <PATH>` | Naloži konfiguracijsko datoteko `.nt` |

Eksplicitno podan `--keyspace-prefix` se pošlje sistemu anydbd kot zagonni parameter `keyspace` in se hkrati uporablja v podukazih `keyspace` / `doctor` za dostop do PD API v2.

Usmerjanje prijave je usklajeno s `pg/server`:

1. `--org` se posreduje prek zagonnega parametra `org` in `options=-c org=...`.
2. `--user role@org` sestavljeno ime vloge neposredno posreduje strežniku za razreševanje.
3. TLS SNI uporablja `--host`; ko certifikat odstopa od konvencije `<org>.domain`, strežnik organizacijo razreši na podlagi najbolj leve oznake.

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

`default_org_timeout` služi kot rezervna vrednost za `statement_timeout` le, če v `org create` / `org set-timeout` niso eksplicitno podani parametri časovnih omejitev. Vmesnik CLI ne določa globalne stroge zgornje meje; dejanska omejitev je najmanjša neničelna vrednost med ravnmi organizacije, podatkovne zbirke, vloge in seje.

## Podukazi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` je mogoče ponoviti. V interaktivnem načinu se navodila končajo s `;`, sejo pa končajo `\q`, `quit` ali `exit`. `RowDescription` in `DataRow` neposredno razčlenjuje sloj protokola; tabečni način zbira vrstice za izračun širin stolpcev; podprta sta tudi CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` privzeto izvaja samo nalaganje; če keyspace ne obstaja, dodajte `--auto-create`, da se pošlje zahteva `POST /pd/api/v2/keyspaces`. `state` vrne neničelno kodo izhoda, kadar stanje ni `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` v trenutni seji izvrši `SET anydb.org`, vendar sprememba ni trajna po koncu postopka; naslednji ukazi morajo eksplicitno podati `--org acme`.

Parametri časovnega omejevanja podpirajo priponke `ms`, `s`, `m`, `h` in `d` ter ustvarjajo `CREATE ORG ... WITH (...)` ali `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Če `SET` preseže trenutno omejitev organizacije ali notranjo omejitev organizacije nastavi na `0`, strežnik vrne `42501`; CLI ga prikaže v nespremenjeni obliki in predlaga znižanje vrednosti ali stik z `OrgAdmin`. `RESET` povzroči, da podrejena plast znova podeduje omejitev organizacije.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Vloge so shranjene v `SYS_META_ROLE` (fizična tabela 14) in so izolirane po organizacijah; vloga z istim imenom je v drugih organizacijah nevidna. Tudi omejitev `--conn-limit` in časovnih omejitev sta omejeni s stropom organizacije.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` izvaja paginacijo po ključih prek `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) ter pretokovno izračunava 256-bitni deterministični XOF-haš (`ihash`) po vrstice z O(1) pomnilnika. Vsak blok primerja število vrstic in haš; ob prvi neujemanju prikaže število preverjenih vrstic in vrne neničelno kodo izhoda. `--sslmode` / `--no-tls` se hkrati uporabljata na obeh koncih.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Poizvedbe samo za branje po `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` in `pg_billing_usage_daily`. `export` samodejno preklopi na CSV, ko je globalna oblika `table`; za izvoz v JSON uporabite `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Zaporedoma preverja različico PD, stanje keyspace-a API v2, število regij, seznam trgov (vključno z `slow_score`, če ga zagotavlja PD) ter povezljivost v ravnem besedilu in odziv `SSLRequest` na pristanišču PostgreSQL. Če zaznave PD, TiKV (število regij ali stanje trgov) ali PostgreSQL ne uspejo, če manjka ali je onemogočen keyspace, če je trgov neaktiven ali označen kot odstranjen oziroma če `slow_score` preseže 1, se vrne neničelna koda izhoda; celoten diagnostični izpis se kljub temu ustvari.

## Opombe o TLS

- `disable`: Pošlje samo sporočilo `StartupMessage` v ravnem besedilu.
- `allow`: Najprej pošlje sporočilo `StartupMessage` v ravnem besedilu; če ga strežnik zavrne (npr. `28000`), se znova poveže in prek `SSLRequest` preklopi na TLS. Skladno s knjižnico libpq.
- `prefer`: Najprej pošlje `SSLRequest`; če strežnik sprejme, preklopi na TLS, če pa ga zavrne ali če ročni stisk ne uspe, se vrne v ravnem besedilu.
- `require`: Preklop na TLS je obvezen, potrdilo pa ni potrjeno (skladno s semantiko libpq).
- `verify-ca`: Potrdi verigo potrdil, ne pa tudi domenskega imena; `verify-full`: potrdi tako verigo kot domensko ime. Koreninsko potrdilo se najprej prebere iz `SSL_CERT_FILE`; sicer se zaporedoma preverijo pogosti sistemski sklopi potrdil (Debian, RHEL, Alpine in druge poti), kot zadnja možnost pa se uporabi imenik `SSL_CERT_DIR`.

## Znane omejitve

- Ukaz `repl slot-status` izpiše surovo vrednost LSN iz `pg_replication_slots`; zakasnitev od konca do konca za `pgoutput` in `ResolvedTs` v TiKV zahteva neposredno povezavo z izvajalnim okoljem TiKV/CDC, ki ta ukazni vmesnik ne vzpostavi.
- Ukaz `doctor` poroča o PD, keyspace-u, skupnem številu regij, zdravju trgov (vključno z `slow_score`, ki ga razkriva PD) in dosegljivosti pristanišča PG; porazdelitev regij po tabelah in zaznavanje vročih točk zahtevata dodatne vmesnike za statistiko PD.

## Testi

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Pokritost testov:

- Razčlenjevanje `clap_args`, prednost nastavitev `serde_nt`, možnosti `--sslmode` / `--no-tls` in oblikovanje ciljev v obliki `role@org`.
- Ustvarjanje SQL-ov, razčlenjevanje trajanj, oblikovanje JSON/CSV in logika razdeljevanja v hashe.
- Lažji simulirani odzivnik PG Wire, zgrajen na poslušalcu `pg/net`: avtentikacija v ravnem besedilu in SCRAM-SHA-256, `shell -c`, preverjanje posredovanja DDL za `billing current` in `org create` ter posredovanje `42501`.
- Ob `sslmode=allow` se povezava po zavrnitvi ravnega besedila s `28000` znova vzpostavi in preklopi na TLS; povezava ostane ponovno uporabna tudi po napaki `hash_page`.
- Simulira končne točke PD in PG, da preveri, ali `doctor` vrne izhodno kodo, ki ni nič, kadar je shramba neaktivna ali preobremenjena, ko manjka število regij ali ko je zahtevani TLS zavrnjen.
