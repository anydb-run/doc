# anydb_cli

`anydb` on anydb-i ühtne käsurea sissepääs: see on nii puhtalt Rustis realiseeritud PostgreSQL v3 interaktiivne klient kui ka ühekordne haldustööriist rentnikkude, andmebaaside, rollide, replikatsiooni ja arveldamise jaoks. Binaarse faili nimi on `anydb`, crate'i nimi on `anydb_cli` ning see ei sõltu teadlikult `app/embed`-ist, mistõttu saab seda ehitada paralleelselt sisseehitatud mootoriga.

Protokollikiht kasutab otse [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) raamistusprotokolli ja TLS edastust ning [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) käivituspakette, SCRAM-SHA-256-d, `RowDescription`-i ja `DataRow`-i kodeerimist/dkodeerimist. Keyspace'i ja kontrollkäsklusi käsitletakse PD HTTP API v2 kaudu, ilma et peaks käivitama TiKV kliendi käituskeskkonda.

## Omadused

- Ühetuumalise `hio` käituskeskkonnas lõpetatakse ühendused, TLS ja PD HTTP päringud samal tuumal, ilma et eri lõimede vahel oleks jagatud olekut.
- `clap_args` vastutab käsurea argumentide tõlgenduse eest ja toetab automaatseid `--version` / `--help` valikuid; igal alamkäsklusel on oma eraldi abileht.
- `serde_nt` loeb NestedText-i konfiguratsiooni; prioriteedijärk on fikseeritud: käsurea argumendid > keskkonnamuutujad > `.nt` > vaikeväärtused.
- Autentimine toetab selget teksti (cleartext), MD5-d ja SCRAM-SHA-256-d (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ja `--no-tls` määravad edastuse turvalisuse; `--no-tls` on kõrgeima prioriteediga.
- Tulemused väljastatakse ühtselt joondatud tabelina, CSV-na või JSON-ina; JSON-is säilitavad täisarvud, komaarvud ja boolväärtused oma algseid tüüpe, ülejäänu väljastatakse stringidena.
- Kui server tagastab koodi `42501`, lõpetab protsess mitt-nulliga ja kuvab teostatava HINT-i.

## Ehitamine ja käivitamine

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Seda saab ka otse käivitada:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Üldvalikud

| Valik | Kirjeldus |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd aadress, vaikeväärtus `127.0.0.1` |
| `--port <PORT>` | Port, vaikeväärtus `5432` |
| `--user <USER>` | Sisselogimise roll, mille võib kirjutada kujul `role@tenant` |
| `--password <PASSWORD>` | Parool; puudumise korral loetakse väärtus `PGPASSWORD`-ist |
| `--database <DATABASE>` | Sihtandmebaas |
| `--tenant <TENANT>` | Seansi rentnik; eelistub `role@tenant`-is sisalduvale rentnikule |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace'i eesliide, vaikeväärtus `anydb` |
| `--pd <PD>` | PD HTTP aadress, vaikeväärtus `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Sunnib selget teksti ja eirab `sslmode`-i |
| `--format <FORMAT>` | `table`, `json`, `csv`, vaikeväärtus `table` |
| `--config <PATH>` | Loeb `.nt` konfiguratsioonifaili |

Selgesõnaliselt antud `--keyspace-prefix` saadetakse käivitamisparameetrina `keyspace` anydbd-le ning on samal ajal kättesaadav alamkäsklustele `keyspace` / `doctor` PD API v2 kasutamiseks.

Sisselogimise suunamine vastab `pg/server`-ile:

1. `--tenant` edastatakse käivitamisparameetrina `tenant` ja `options=-c tenant=...` kaudu.
2. `--user role@tenant` edastab kombineeritud rollinime otse serverile tõlgendamiseks.
3. TLS SNI puhul kasutatakse `--host`-i; kui sertifikaat katteb lepingu kohaselt `<tenant>.domain`-i, määrab server rentniku kõige vasakpoolseima märgistuse põhjal.

## Konfiguratsioonifailid

NestedText-i konfiguratsiooni näide:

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

`default_tenant_timeout` kasutatakse `statement_timeout`-i varuvaruna ainult siis, kui `tenant create` / `tenant set-timeout` puhul ei ole selgesõnaliselt määratud ühtegi ajapiirangut. CLI ei kehti mingit üleüldist jäigat üleriba; lõplik piirang määratakse rentniku, andmebaasi, rolli ja seansi nelja taseme seast väikseima nullist erineva väärtuse järgi.

## Alamkäsklused

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` võib esineda korduvalt. Interaktiivses režiimis lõpetatakse lause semikooloniga `;`; väljumiseks kasutatakse `\q`, `quit` või `exit`. `RowDescription` ja `DataRow` tõlgendatakse otse protokollikihiga; tabelirežiim kogub read veergude laiuse arvutamiseks, samuti toetakse CSV / JSON-i.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` laeb vaikimisi ainult; puudumisel lisatakse `--auto-create`, et teostada `POST /pd/api/v2/keyspaces`. Kui olek ei ole `ENABLED`, tagastab `state` mitt-nulli lõpetamiskoodi.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` täidab praeguses seansis `SET anydb.tenant`; pärast protsessi lõpetamist seadistus ei säili. Järgmistes käsklustes tuleb `--tenant acme` selgesõnaliselt edastada.

Ajapiirangute puhul toetatakse lisanäitajaid `ms`, `s`, `m`, `h` ja `d`, mis genereerivad `CREATE TENANT ... WITH (...)` või `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kui `SET` ületab praeguse rentniku ülemmäära või seatakse rentniku sisemine ülemmäär väärtusele `0`, tagastab server koodi `42501`; CLI kuvab selle muutumatuna ja soovitab väärtust vähendada või võtta ühendust `TenantAdmin`-iga. `RESET` paneb alamkihi rentniku ülemmäära uuesti pärima.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollid salvestatakse tabelisse `SYS_META_ROLE` (füüsiline tabel 14) ja isoleeritakse rentniku kaupa; samanimelised rollid teistes rentnikutes ei ole nähtavad. Ka `--conn-limit` ja ajapiirangute ülemmäärad alluvad rentniku kehtestatud ülempiiridele.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` teeb keyset-leheküljestamise vastavalt `ORDER BY <pk>`-le (`WHERE (pk...) > (last_pk...)`), arvutab rida kaupa vooluvalt 256-bitise deterministliku XOF-haši (`ihash`) ning kasutab O(1) mälu. Iga bloki puhul võrreldakse ridade arvu ja haši; esimese erisuse korral väljastatakse kontrollitud ridade arv ning tagastatakse nullist erinev väljumiskood. `--sslmode` / `--no-tls` kehtib mõlema lõpu jaoks.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ainult lugemine: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ja `pg_billing_usage_daily`. Kui `export` globaalne vorming on `table`, lülitub see automaatselt CSV-le; JSON-eksportimiseks kasutatakse `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Järjekorras kontrollitakse PD versiooni, API v2 keyspace'i olekut, Regionide arvu, Store'ide loendit (kaasa arvatud `slow_score`, kui PD seda pakub) ning PostgreSQL'i pordi selgetekstiühenduse ja `SSLRequest` vastust. Nullist erinev väljumiskood tagastatakse PD, TiKV (Regionide arv või Store olek) või PostgreSQL tuvastuse ebaõnnestumise, keyspace puudumise, lubamata oleku, offline-oleku, tombi või `slow_score` väärtuse üle 1 korral; diagnostikatulemused väljastatakse siiski täielikult.

## TLS-i selgitus

- `disable`: saadetakse ainult selgeteksti `StartupMessage`.
- `allow`: saadetakse esmalt selgeteksti `StartupMessage`; kui server lükkab selle tagasi (nt `28000`), loodakse uus ühendus ja uuendatakse TLS `SSLRequest` kaudu. Ühildub libpq-ga.
- `prefer`: saadetakse esmalt `SSLRequest`; kui server aktsepteerib, uuendatakse TLS, vastasel juhul või TLS käsitluse tõrke korral tagastatakse selgetekst.
- `require`: TLS uuendamine on kohustuslik, kuid sertifikaati ei kontrollita (semantika on kooskõlas libpq-ga).
- `verify-ca`: kontrollitakse sertifikaadiahelat, kuid mitte võrgunime; `verify-full`: kontrollitakse nii sertifikaadiahelat kui ka võrgunime. Juursertifikaadid laaditakse eelistatult `SSL_CERT_FILE`-st; muidu otsitakse järjest levinud süsteemipakette (Debian, RHEL, Alpine jne teed) ja lõpuks kasutatakse varuna `SSL_CERT_DIR` kataloogi.

## Tuntud piirangud

- `repl slot-status` väljastab `pg_replication_slots` algse LSN-i; `pgoutput` otsast otsani viivitus ja TiKV `ResolvedTs` nõuavad otseühendust TiKV/CDC käituskonnaga, kuid see CLI sellist ühendust ei loo.
- `doctor` annab ülevaate PD-st, keyspace-st, Regionide koguarvust, Store tervisest (kaasa arvatud PD poolt avaldatud `slow_score`) ning PG pordi kättesaadavusest; tabelipõhise Regionide jaotuse ja kuumade punktide kohta on vaja täiendavaid PD statistika liideseid.

## Testid

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testikate:

- `clap_args` analüüs, `serde_nt` konfiguratsiooni prioriteet, `--sslmode` / `--no-tls` ning `role@tenant` sihtmärgi vormindamine.
- SQL-i genereerimine, kestuse analüüs, JSON/CSV vormindamine ja haši plokkideks jaotamise loogika.
- `pg/net` kuulaja põhjal ehitatud kerge mock PG Wire vastaja: selgeteksti ja SCRAM-SHA-256 autentimine, `shell -c`, `billing current`, `tenant create` DDL sõna-sõnaline kontroll ning `42501` läbipääs.
- `sslmode=allow` loob pärast selgeteksti tagasilükkamist koodiga `28000` uue ühenduse ja uuendab TLS-i; pärast `hash_page` vea tekkimist saab ühendust endiselt taaskasutada.
- Simuleeritakse PD ja PG lõpppunkte ning kontrollitakse, et offline-oleku või suure koormusega Store, puuduvate Regionide arvu või nõutava TLS-i tagasilükkamise korral tagastaks `doctor` nullist erineva väljumiskoodi.
