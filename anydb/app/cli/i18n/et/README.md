# anydb_cli

`anydb` on anydb ühtne käsurea sisendus punkt: see on nii puhtas Rustis kirjutatud interaktiivne klient PostgreSQL v3 jaoks kui ka kõikehulgaline operatsioonitööriist organisatsioonide, andmebaaside, rollide, replikatsiooni ja arvelduse haldamiseks. Binaari nimi on `anydb`, karbi nimi on `anydb_cli` ja see vältib meelega sõltuvust `app/embed`-i järel, et seda saaks ehitada paralleelselt sisseehitatud mootoriga.

Protokollikiht taaskasutab otseselt raamimise ja TLS transpordi moodulist [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ning alguspaketeid, SCRAM-SHA-256, `RowDescription` ja `DataRow` kodeerimise/dekodeerimise moodulist [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace'i ja tervisekontrolli käsud on kättesaadavad PD HTTP API v2 kaudu ega nõua TiKV kliendi käitumiskestva käivitamist.

## Omadused

- Ühetuumalise `hio` käitumiskesta puhul töödeldakse ühendused, TLS ja PD HTTP päringud kõiki praegusel tuumal, ilma lõimede vahelise jagatud olekuta.
- `clap_args` töötleb käsurea analüüsi ja toetab automaatset `--version` / `--help`; igal alamkäsul on oma eraldiseisuv abileht.
- `serde_nt` loeb NestedTexti konfiguratsiooni; prioriteet on fikseeritud kujul: käsurea > keskkonnamuutujad > `.nt` > vaikimisi väärtused.
- Autentimine toetab selget teksti, MD5-d ja SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ja `--no-tls` reguleerivad transporditurvalisust; `--no-tls` on kõige suurema prioriteediga.
- Tulemused väljastatakse ühtlaselt joondatud tabelitena, CSV-na või JSON-na; JSON-is säilitavad täisarvud, murdarvud ja booldid oma algset tüüpi, samas kui kõik muud väärtused väljastatakse stringidena.
- Kui server tagastab `42501`, lõpetab protsess nullist erineva koodiga ja kuvab teostatava HINT-i.

## Ehitamine ja käivitamine

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Seda saab käivitada ka otse:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Üldised valikud

| Valik | Kirjeldus |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd aadress, vaikimisi `127.0.0.1` |
| `--port <PORT>` | Port, vaikimisi `5432` |
| `--user <USER>` | Sisselogimise roll, mida saab kirjutada kujul `role@org` |
| `--password <PASSWORD>` | Parool; kui puudub, loeb `PGPASSWORD` |
| `--database <DATABASE>` | Sihtandmebaas |
| `--org <ORG>` | Seansi organisatsioon; on prioriteetsem kui `role@org`-is sisalduv organisatsioon |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace'i eesliide, vaikimisi `anydb` |
| `--pd <PD>` | PD HTTP aadress, vaikimisi `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Sundib selget teksti, eirates `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; vaikimisi `table` |
| `--config <PATH>` | Loeb `.nt` konfigureerimisfaili |

Selgitult määratletud `--keyspace-prefix` saadetakse anydbd-le `keyspace` käivitamisparameetrina ja seda kasutatakse samaaegselt `keyspace` / `doctor` alamkäskluses PD API v2 ligipääsuks.

Sisselogimise suunamine vastab `pg/server`-ile:

1. `--org` edastatakse `org` käivitamisparameetri ja `options=-c org=...` kaudu.
2. `--user role@org` edastab kombineeritud rollinime otse serverile lahendamiseks.
3. TLS SNI kasutab `--host`-i; kui sertifikaat eirab `<org>.domain` konventsiooni, lahendab server org-i vasakpoolseimast sildist.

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

`default_org_timeout` toimib `statement_timeout` varunähtemana ainult siis, kui `org create` / `org set-timeout` käskluses pole ajapiirangu parameetreid selgitult määratletud. CLI ei kehtesta üleüldist piiri; tegelik limiit on väikseim nullist erinev väärtus org-i, andmebaasi, rolli ja seansi tasanditel.

## Alamkäsklused

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` on korduv. Interaktiivses režiimis lõpevad laused semikooloniga `;` ning `\q`, `quit` või `exit` lõpetavad seansi. `RowDescription` ja `DataRow` töötlemine toimub otse protokollikihil; tabelirežiim kogub read veergude laiuste arvutamiseks; toetatud on ka CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` teeb vaikimisi ainult laadimise; kui keyspace puudub, lisage `--auto-create`, et esitada `POST /pd/api/v2/keyspaces` päring. `state` tagastab nullist erineva väljumiskoodi, kui olek ei ole `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` täidab praeguses seansis käsu `SET anydb.org` ja ei säili pärast protsessi lõppu; järgmised käsklused peavad selgitult edastama `--org acme`.

Ajapiirangute parameetrid toetavad liiteid `ms`, `s`, `m`, `h` ja `d`, genereerides `CREATE ORG ... WITH (...)` või `ALTER ORG ... SET (...)`.

### `andmebaas`

```bash
anydb andmebaas loo rakendus --avalduse-ajapiirang 2s --maksimaalne-ühendusi 20
anydb andmebaas muuda rakendus --luku-ajapiirang 500ms
anydb andmebaas muuda rakendus --reset kõik
anydb andmebaas loetle
```

Kui `SET` ületab praeguse orgi piirangu või seab orgisisese piirangu väärtusele `0`, tagastab server `42501`; CLI kuvab selle muutumatuna ja soovitab väärtust vähendada või võtta ühendust `OrgAdmin`-iga. `RESET` paneb alamtaseme orgi piirangu uuesti pärandama.

### `roll`

```bash
anydb roll loo alice --login --ühenduste-piirang 5 --rolli-parool salajane
anydb roll muuda alice --avalduse-ajapiirang 1s
anydb roll muuda alice --reset seisva-sessiooni
anydb roll loetle
anydb roll kustuta alice
```

Rollid salvestatakse tabelis `SYS_META_ROLE` (füüsiline tabel 14) ja on orgi järgi isoleeritud; sama nimega roll on teistes orgides nähtamatu. `--conn-limit` ja ajapiirangute piirangud on samuti orgi ülempiiri alusel piiratud.

### `replikatsioon`

```bash
anydb replikatsioon avalda-loetle
anydb replikatsioon telli-loetle
anydb replikatsioon pesa-seisund
anydb replikatsioon kontrolli-sünkroonimine --tabel public.orders --pk id --tükk 2000 \
  --target-host replica.internal --target-password salajane
```

„verify-sync” teostab võtmest põhineva leheküljestamise „ORDER BY <pk>” kaudu („WHERE (pk...) > (last_pk...)”), arvutades 256-bitise deterministliku XOF-haši („ihash”) vooguna rida haaval O(1) mäluga. Iga plokk võrdleb ridade arvu ja haši; esimene erinevus väljastab kontrollitud ridade arvu ja tagastab nullist erineva väljumiskoodi. „--sslmode” / „--no-tls” kehtivad mõlemale poolele korraga.

### `kasutus` / `arveldus`

```bash
anydb kasutus org
anydb kasutus andmebaas --org-id 1
anydb arveldus praegune --vorming json
anydb arveldus tunnihaaval --piirang 24
anydb arveldus eksport --liik päevane --väljastus daily.csv
```

Ainult lugemise päringud tabelite `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ja `pg_billing_usage_daily` vastu. „export” lülitub automaatselt CSV-le, kui globaalne vorming on „table”; kasutage „--format json” JSON-i eksportimiseks.

### `arst`

```bash
anydb arst
anydb --keyspace-prefix anydb arst --vorming json
```

Kontrollib järjest PD versiooni, API v2 võtmeara staatust, piirkondade arvu, salvestite nimekirja (sealhulgas `slow_score`, kui PD selle esitab) ning tavalise teksti ühenduvust ja `SSLRequest`-i vastust PostgreSQL'is. Nullist erinev väljumiskood tagastatakse, kui PD, TiKV (piirkondade arv või salvestite staatus) või PostgreSQL'i kontrollid ebaõnnestuvad või kui võtmeara puudub või on keelatud, salvesti on võrgust väljas või maha jäetud, või `slow_score` ületab väärtust 1; kogu diagnostiline väljund genereeritakse siiski.

## TLS-i märkused

- `disable`: Saadab ainult tavalise tekstiga `StartupMessage`.
- `allow`: Saadab esmalt tavalise tekstiga `StartupMessage`; kui server selle tagasi lükkab (nt `28000`), ühendub uuesti ja uuendab ühenduse TLS-i kaudu `SSLRequest`-i abil. Ühildub libpq-ga.
- `prefer`: Saadab esmalt `SSLRequest`-i; uuendab ühenduse TLS-i kaudu, kui server selle aktsepteerib, ning langeb tagasi tavalise teksti juurde, kui see lükatakse tagasi või kaudsetamine ebaõnnestub.
- `require`: TLS-i uuendamine on kohustuslik, kuid sertifikaati ei kontrollita (ühildub libpq semantikaga).
- `verify-ca`: Kontrollib sertifikaadi ahelat, kuid mitte hostinime; `verify-full`: kontrollib nii ahelat kui ka hostinime. Root-sertifikaat loetakse esmalt failist `SSL_CERT_FILE`; vastasel juhul kontrollitakse järjestikku levinud süsteemipakette (Debian, RHEL, Alpine ja muud teed) ning lõplik tagasiandmine toimub `SSL_CERT_DIR` kataloogist.

## Teadaolevad piirangud

- `repl slot-status` väljundab `pg_replication_slots`-ist toore LSN-i; `pgoutput`-i ja TiKV `ResolvedTs` lõpust lõpuni latentsuse mõõtmiseks on vaja otseühendust TiKV/CDC käituskeskkonnaga, mida see CLI ei loo.
- `doctor` teatab PD, võtmeara, piirkondade koguarvu, salvestite tervise (sealhulgas PD poolt esitatud `slow_score`) ja PG pordi kättesaadavuse kohta; tabelipõhine piirkondade jaotus ja kuumakohtade tuvastamine nõuavad täiendavaid PD statistika liideseid.

## Testid

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testide hõlmatus:

- `clap_args` parsimine, `serde_nt` konfiguratsiooni prioriteet, `--sslmode` / `--no-tls` ning `role@org` sihtmärgi vormindamine.
- SQL-i genereerimine, kestuse parsimine, JSON/CSV vormindamine ja hashi plokkide loogika.
- Kergekaaluline imiteeritud PG Wire'i vastaja, mis põhineb `pg/net` kuulajal: tavalise teksti ja SCRAM-SHA-256 autentimine, `shell -c`, `billing current`, `org create` DDL-i läbilingi kontrollimine ning `42501` edasiandmine.
- `sslmode=allow` ühendub uuesti ja uuendab ühenduse TLS-i kaudu pärast seda, kui tavaline tekst on koodiga `28000` tagasi lükatud; ühendust saab pärast `hash_page` viga jätkuvalt kasutada.
- Simuleerib PD- ja PG-lõpppunkte, et kontrollida, kas `doctor` tagastab nullist erineva väljumiskoodi, kui Store on võrguühenduseta või ülekoormatud, piirkondade arv puudub või nõutud TLS-i tagasi lükatakse.
