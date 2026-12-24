# anydb_cli

`anydb` on anydb ühtne käsurea sisendus: see on nii PostgreSQL v3 puhtalt Rust-is kirjutatud interaktiivne klient kui ka organisatsioonide, andmebaaside, rollide, replikatsiooni ja arvestuse jaoks mõeldud komplekne administreerimistööriist. Binaari nimi on `anydb`, crate'i nimi on `anydb_cli` ja see on teadlikult loodud sõltumatuks `app/embed`-ist, et suuteks sisseehitatud mootoriga paralleelselt kompileerida.

Protokollikihis kasutatakse otse [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) raamivormingut ja TLS-liiglust ning [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) käivituspakette, SCRAM-SHA-256, `RowDescription` ja `DataRow` kodeerimist/dekodeerimist. Keyspace ja tervisekontrolli käsuruud on saadaval PD HTTP API v2 kaudu, TiKV kliendi runtime käivitamine pole vajalik.

## Funktsionaalsused

- Ühetuumal `hio` runtime-is töödeldakse ühendusi, TLS-i ja PD HTTP taotlusi kehtiva tuuma peal; lõikude vahel pole ühist olekut.
- `clap_args` vastutab käsurea analüüsi eest ja toetab automaatse `--version` / `--help` pakkumist; igal alamkäsul on omaette abileht.
- `serde_nt` kasutatakse NestedText seadete lugemiseks; prioriteet on fikseeritud: käsurea > keskkonnamuutujad > `.nt` fail > vaikimisi väärtused.
- Autentimine toetab selget teksti, MD5-d ja SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ja `--no-tls` juhitavad liiglusturvalisust; `--no-tls` prioriteet on kõrgeim.
- Tulemused väljastatakse ühtlaselt joondatud tabelina, CSV või JSON formaadis; JSON-is säilivad täisarvud, ujukomaarvud ja booleanid oma natiivse tüübina, kõik teised väärtused väljastatakse sõnadena.
- Kui server tagastab `42501`, lõpetab protsess nullist erineva lõpukoodiga ja printib rakendatava HINT vihje.

## Ehitamine ja käivitamine

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Saate käivitada ka otse:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Üldised valikud

| Valik | Kirjeldus |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd aadress, vaikimisi `127.0.0.1` |
| `--port <PORT>` | Port, vaikimisi `5432` |
| `--user <USER>` | Logiirull, võib kirjutada kujul `role@org` |
| `--password <PASSWORD>` | Parool; kui ei ole antud, loetakse `PGPASSWORD` |
| `--database <DATABASE>` | Sihtandmebaas |
| `--org <ORG>` | Seansi organisatsioon; selle prioriteet on kõrgem `role@org` organisatsioonist |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace eesliide, vaikimisi `anydb` |
| `--pd <PD>` | PD HTTP aadress, vaikimisi `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Sündib selget teksti liiglust, `sslmode` eiratakse |
| `--format <FORMAT>` | `table`, `json`, `csv`; vaikimisi `table` |
| `--config <PATH>` | Loeb `.nt` konfigureerimisfaili |

Eksplitsiitvalt antud `--keyspace-prefix` edastatakse `keyspace` käivituspäratuna anydbd'le ning kasutatakse ka `keyspace` / `doctor` alamkäsuruude jaoks PD API v2 ligipääsuks.

Sisselogimissuunamine on kooskõlas `pg/server`-iga:

1. `--org` edastatakse `org` käivituspäratuna ja `options=-c org=...` kaudu.
2. `--user role@org` edastab kombineeritud rollinim otse serverile töötlemiseks.
3. TLS SNI kasutab `--host`-i; kui sertifikaat katteb `<org>.domain` kokkuleppe, tuvastab server orgi vasakpoolseimast märgist.

## Konfigureerimisfailid

NestedTexti konfigureerimise näide:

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

`default_org_timeout` toimib `statement_timeout` tagaväärtusena ainult siis, kui `org create` / `org set-timeout` pole eksplitsiitvalt määranud aegumisaega. CLI-s ei ole globaalne kõva piir määratletud; tegelikult kehtiv piirang on orgi, andmebaasi, rolli ja seansi tasanditel kõige väiksem nullist erinev väärtus.

## Alamkäsklused

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` on korduvkasutatav. Interaktiivses režiimis lõppevad laused `;`-iga, `\q`, `quit` või `exit` lõpetavad seansi. `RowDescription` ja `DataRow` tööteldakse otse protokollikihis; tabelirežiim kogub reidu veergulahuse arvutamiseks; CSV / JSON formaate toetatakse samamoodi.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` teeb vaikimisi ainult laadimist; kui keyspace puudub, saab lisada `--auto-create`, et saata `POST /pd/api/v2/keyspaces` taotluse. Kui olek ei ole `ENABLED`, tagastab `state` nullist erineva lõpukoodi.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` teostab käesolevas sessioonis `SET anydb.org`, kuid see seade ei säili pärast protsessi lõppu; järgmised käsuruud peaksid eksplitsiitvalt edastama `--org acme`.

Aegumisaegade paratused toetavad liite `ms`, `s`, `m`, `h` ja `d`, genereerides `CREATE ORG ... WITH (...)` või `ALTER ORG ... SET (...)`.

### `andmebaas`

```bash
anydb andmebaas loo rakendus --avalduse-ajapiirang 2s --maksimaalne-ühendusi 20
anydb andmebaas muuda rakendus --luku-ajapiirang 500ms
anydb andmebaas muuda rakendus --reset kõik
anydb andmebaas loetle
```

Kui `SET` ületab kehtiva organisatsiooni limiidi või organisatsiooni sisemine limiit on määratud väärtusega `0`, tagastab server `42501`; CLI näitab seda viga originaalses kuus ja soovitab väärtust vähendada või võtta ühendust `OrgAdmin`-iga. `RESET` lubab alamkihil uuesti pärida organisatsiooni limiiti.

### `roll`

```bash
anydb roll loo alice --login --ühenduste-piirang 5 --rolli-parool salajane
anydb roll muuda alice --avalduse-ajapiirang 1s
anydb roll muuda alice --reset seisva-sessiooni
anydb roll loetle
anydb roll kustuta alice
```

Rollid salvestatakse `SYS_META_ROLE` (füüsiline tabel 14) ja on organiseeritud organisatsiooni järgi; sama nimega rollid teistes organisatsioonides ei ole nähtavad. `--conn-limit` ja aegumise limiidid on samuti organisatsiooni limiitidega piiratud.

### `replikatsioon`

```bash
anydb replikatsioon avalda-loetle
anydb replikatsioon telli-loetle
anydb replikatsioon pesa-seisund
anydb replikatsioon kontrolli-sünkroonimine --tabel public.orders --pk id --tükk 2000 \
  --target-host replica.internal --target-password salajane
```

`verify-sync` kasutab `ORDER BY <pk>` (st `WHERE (pk...) > (last_pk...)`) võtmejahepageerimist, et arvutada O(1) mäluvajadusega rida kaupa 256-bitist deterministlikku XOF-latti (`ihash`). Iga bloki korral võrreldakse reidera arvu ja latti; esimese erinevuse korral väljastatakse verifitseeritud reidera arv ja tagastatakse nullist erinev lõpukood. `--sslmode` / `--no-tls` rakendatakse mõlemas otsas.

### `kasutus` / `arveldus`

```bash
anydb usage org
anydb usage database --org-id 1
anydb arveldus praegune --vorming json
anydb arveldus tunnihaaval --piirang 24
anydb arveldus eksport --liik päevane --väljastus daily.csv
```

Lugemispäringud tabelite `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ja `pg_billing_usage_daily` kohta. Kui üleilmne vorming on `table`, lülitub `export` automaatselt CSV-le; JSON-i eksportimiseks kasutage `--format json`.

### `arst`

```bash
anydb arst
anydb --keyspace-prefix anydb arst --vorming json
```

Kontrollige järjest PD versiooni, API v2 võtmearvude olekut, piirkondade arvu, Store’ide loendit (kui PD pakub `slow_score`-i, kontrollige ka seda) ning PostgreSQL pordi selgekirjaühendust ja `SSLRequest`-i vastust. Kui PD, TiKV (piirkondade arv või Store’ide olek) või PostgreSQL tuvastamine ebaõnnestub, või kui võtmearv puudub / on keelatud, Store on võrgust väljas või tombstone’i märgistatud, `slow_score` ületab 1, tagastab programm nullist erineva väljumiskoodi; täielik diagnostikaväljund luuakse siiski.

## TLS-iga seotud selgitused

- `disable`: saadetakse ainult selgekirjas `StartupMessage`.
- `allow`: saadetakse esmalt selgekirjas `StartupMessage`; kui server lükkab selle tagasi (nt tagastab `28000`), looge ühendus uuesti ja uuendage TLS-ile läbi `SSLRequest`-i. Käitumine on kooskõlas libpq-ga.
- `prefer`: saadetakse esmalt `SSLRequest`; kui server aktsepteerib, uuendatakse TLS-ile, kui see lükatakse tagasi või käsitlus ebaõnnestub, tagastatakse selgekirjaühendusele.
- `require`: TLS-ile uuendamine on kohustuslik, kuid sertifikaati ei kontrollita (semantika on kooskõlas libpq-ga).
- `verify-ca`: kontrollitakse sertifikaatide ahelat, kuid mitte hosti nime; `verify-full`: kontrollitakse nii sertifikaatide ahelat kui ka hosti nime. Esmalt laaditakse juursertifikaadid failist `SSL_CERT_FILE`; kui seda ei leita, proovitakse järjest tavalisi süsteemseid sertifikaadipakette (Debian, RHEL, Alpine ja muud asukohad), lõpuks tagastatakse kataloogile `SSL_CERT_DIR`.

## Teadaolevad piirangud

- `repl slot-status` väljundiks on `pg_replication_slots`-i algne LSN; `pgoutput`-i ja TiKV `ResolvedTs` otsast-otsa viivituse mõõtmiseks on vaja otseühendust TiKV/CDC käituskeskkonnaga, mida see CLI ei loo.
- `doctor` teatab PD, võtmearvude, piirkondade koguarvu, Store’ide tervise (sealhulgas PD pakutav `slow_score`) ning PG pordi kättesaadavuse kohta; tabelitaseme piirkondade jaotuse ja kuumade punktide tuvastamiseks on vaja täiendavaid PD statistika liideseid.

## Testid

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testide katteulatus:

- `clap_args` parsimine, `serde_nt` konfiguratsiooni prioriteedid, `--sslmode` / `--no-tls` ning `role@org` sihtmärgi vorming.
- SQL-i genereerimine, kestuse parsimine, JSON/CSV vormindamine ja mähisblokkide loogika.
- Kergekaaluline PG Wire simulatsioonivastur, ehitatud `pg/net` kuulaja põhjal: toetab selgekirja ja SCRAM-SHA-256 autentimist, `shell -c`-i, `billing current`-i, `org create` DDL-i läbipaistvat edastamist ja kontrollimist ning `42501` läbipaistvat edastamist.
- `sslmode=allow` loob pärast selgekirjaühenduse tagasilükkamist `28000` vea tõttu uue ühenduse ja uuendab TLS-ile; isegi `hash_page` vea korral on ühendust võimalik taaskasutada.
- Simuleerige PD ja PG lõpppunktid, et kontrollida, kas `doctor` tagastab nullist erineva väljumiskoodi, kui Store on võrgust väljas või ülekoormatud, piirkondade arv puudub või nõutud TLS lükkatakse tagasi.
