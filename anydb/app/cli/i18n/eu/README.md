# anydb_cli

`anydb` anydb-ren komando-lerroko sarrera bateratua da: Rust hutsean garatutako PostgreSQL v3 bezero interaktiboa da, baita inquilinoen, base de datuen, errolien, erreplikazioaren eta fakturazioaren mantentze-lanetarako tresna integrala ere. Binarioaren izena `anydb` da, crate-arena `anydb_cli`; nahita ez du `app/embed`-en mende, eta, beraz, motor txertatuarekin batera eraiki daiteke.

Protokolo-geruzak zuzenean berrerabiltzen ditu [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-en markaketa eta TLS transmisioa, eta [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ren hasieratze-paketeak, SCRAM-SHA-256, `RowDescription` eta `DataRow` kodeketa eta deskodeketa. Keyspace eta ikuskapen-komandoak PD HTTP API v2 bidez kontsultatzen dira; TiKV bezeroaren exekuzio-ingurunea abiarazi beharrik ez da.

## Ezaugarriak

- `hio` exekuzio-ingurune bakarreko nukleoan, konexioak, TLSa eta PD HTTP eskaerak nukleo unean osatzen dira; ez dago harian artean partekatutako estaturik.
- `clap_args`-ek komando-lerroaren analisia kudeatzen du eta `--version` / `--help` automatikoak onartzen ditu; azpikomando bakoitzak laguntza-orri bereizia du.
- `serde_nt`-k NestedText konfigurazioa irakurtzen du; lehentasun-ordena finkoa da: komando-lerroa > ingurune-aldagaiak > `.nt` > balio lehenetsiak.
- Autentifikazioak cleartext, MD5 eta SCRAM-SHA-256 (RFC 5802 / 7677) onartzen ditu.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` eta `--no-tls` transmisioaren segurtasuna kontrolatzen dute; `--no-tls`-k du lehentasun handiena.
- Emaitzak taula lerrokatu, CSV edo JSON formatuan ateratzen dira batera; JSONean, zenbaki osoko, zenbaki flotagarriko eta balio booleoek haien jatorrizko mota mantentzen dute, eta gainerakoak kate gisa ateratzen dira.
- `42501` zerbitzariak itzultzen duenean, prozesua ez-zero kode batekin amaitzen da eta HINT eraginkor bat inprimatzen du.

## Eraikuntza eta exekuzioa

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Zuzenean ere exekutatu daiteke:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Aukera globalak

| Aukera | Azalpena |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd helbidea; lehenetsiz `127.0.0.1` |
| `--port <PORT>` | Ataka; lehenetsiz `5432` |
| `--user <USER>` | Saioa hasteko errola; `role@tenant` gisa idatz daiteke |
| `--password <PASSWORD>` | Pasahitza; ematen ez bada, `PGPASSWORD` irakurtzen du |
| `--database <DATABASE>` | Helburuko base de datuak |
| `--tenant <TENANT>` | Saioaren inquilinoa; `role@tenant`-ko inquilinoaren gainetik lehentasuna du |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-aren aurrizkia; lehenetsiz `anydb` |
| `--pd <PD>` | PD HTTP helbidea; lehenetsiz `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Testu arrunta behartzen du; `sslmode` alde batera utzen du |
| `--format <FORMAT>` | `table`, `json`, `csv`; lehenetsiz `table` |
| `--config <PATH>` | `.nt` konfigurazio-fitxategia irakurtzen du |

Argi emandako `--keyspace-prefix` abiarazte-parametro gisa, `keyspace`, bidaltzen zaio anydbd-i, eta, aldi berean, `keyspace` / `doctor` azpikomandoek PD API v2 erabil dezakete.

Saioa hasteko bideratzea `pg/server`-rekin bat dator:

1. `--tenant` abiarazte-parametro gisa, `tenant`, eta `options=-c tenant=...` bidez transmititzen da.
2. `--user role@tenant`-ek errol konposatuaren izena zuzenean ematen dio zerbitzariari, hura deskoditzeko.
3. TLS SNI-k `--host` erabiltzen du; ziurtagiriak `<tenant>.domain` konbentzioari jarraituz gainditzen direnean, zerbitzariak ezkerreko etiketarik handiena hartzen du inquilinoa lortzeko.

## Konfigurazio-fitxategia

NestedText konfigurazioaren adibidea:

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

`default_tenant_timeout` soilik erabiltzen da `tenant create` / `tenant set-timeout` komandoek denboramuga-parametersik argi ematen ez badute, `statement_timeout`-aren babes gisa. CLI-k ez du inolako goi-muga global gogorrik ezartzen; azken muga inquilinoaren, base de datuaren, errolaren eta saioaren lau mailen arteko balio ez-zero txikiena da.

## Azpikomandoak

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` behin eta berriz erabil daiteke. Modu interaktiboan, esaldiak `;`-rekin amaitzen dira, eta `\q`, `quit` edo `exit` bidez ateratzen da. `RowDescription` eta `DataRow` protokolo-geruzak zuzenean deskodetzen ditu; taula-moduak lerroak biltzen ditu zutabeen zabalera kalkulatzeko, eta CSV / JSON ere onartzen ditu.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-ek, lehenetsiz, kargatzen du soilik; ez bada ematen, `--auto-create` gehitu eta `POST /pd/api/v2/keyspaces` deia egiten du. `state`-k ez-zero irteera-kode bat itzultzen du egoera `ENABLED` ez bada.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use`-k `SET anydb.tenant` exekutatzen du saio unean, baina ez du aldaketa gorde prozesua amaitu ondoren; hurrengo komandoek `--tenant acme` argi eman behar dute.

Denboramuga-parametroek `ms`, `s`, `m`, `h` eta `d` sufixoak onartzen dituzte, eta `CREATE TENANT ... WITH (...)` edo `ALTER TENANT ... SET (...)` sortzen dute.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`-ek inquilinoaren uneko muga gainditzen badu edo inquilino barruko muga `0`-era ezartzen badu, zerbitzariak `42501` itzultzen du; CLI-k jatorrizko mezuarekin erakusten du eta balioa jaisteko edo `TenantAdmin`-arekin harremanetan jartzeko gomendatzen du. `RESET`-ek azpiko mailari inquilinoaren muga berriro heredatzen uzten dio.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Errolek `SYS_META_ROLE`-n (14. taula fisikoa) gordetzen dira, inquilino bakoitzaren arabera bereizita; izen bereko errolok ez dira ikusgarri beste inquilino batzuetan. `--conn-limit` eta denboramuga-mugak ere inquilinoaren goi-mugaren mende daude.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`-k `ORDER BY <pk>` araberako keyset orrialdekatzea egiten du (`WHERE (pk...) > (last_pk...)`), lerroka 256 biteko XOF deterministikoaren hash-a (`ihash`) modu itsuskorrean kalkulatzen du, memoria-erabilera O(1) izanda. Bloke bakoitzean lerro-kopurua eta hash-a alderatzen dira; lehen desadostasunak egiaztatutako lerro-kopurua erakusten du eta zero ez den irteera-kode bat itzultzen du. `--sslmode` / `--no-tls` bi muturretan aldi berean eragiten du.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` eta `pg_billing_usage_daily` irakurketa-soilik kontsultatzen dira. `export`-ek, formatu globala `table` denean, automatikoki CSVra aldatzen du; `--format json` erabiliz, JSON gisa esportatu daiteke.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Jarraian egiaztatzen ditu PDren bertsioa, API v2-ko keyspace-en egoera, Region kopurua, Store zerrenda (PDk eskaintzen badu, `slow_score` barne) eta PostgreSQLren atabaleko plain-text konexioa eta `SSLRequest`-en erantzuna. PDren, TiKVren (Region kopurua edo Store egoera) edo PostgreSQLren detekzioak huts egiten badu, edo keyspace falta bada, ez badago aktibatuta, Store lineaz kanpo badago, tombstone bada edo `slow_score` 1etik gorakoa bada, zero ez den irteera-kode bat itzultzen da; diagnostiko-emaitza osoa, hala ere, erakutsi egiten da.

## TLS-ri buruzko oharrak

- `disable`: plain-texteko `StartupMessage` soilik bidaltzen du.
- `allow`: lehenik plain-texteko `StartupMessage` bidaltzen du; zerbitzariak uko egiten badu (adib., `28000`), berriz konektatzen da eta `SSLRequest` bidez TLS-era igotzen du. libpq-rekin bat dator.
- `prefer`: lehenik `SSLRequest` bidaltzen du; zerbitzariak onartzen badu, TLS-era igotzen du; uko egiten badu edo eskukada huts egiten badu, plain-textera itzultzen da.
- `require`: TLS-era igo behar da, baina ez da ziurtagiria egiaztatzen (libpq-ren semantikarekin bat dator).
- `verify-ca`: ziurtagiri-katea egiaztatzen du baina ez hosto-izena; `verify-full`: ziurtagiri-katea eta hosto-izena biak egiaztatzen ditu. Erreferentzia-ziurtagiria lehenik `SSL_CERT_FILE` ingurune-aldagaitik irakurtzen da; bestela, sistemako bundle arruntetako bideak probatzen dira (Debian, RHEL, Alpine eta abar), eta azkenik `SSL_CERT_DIR` direktoriora itzultzen da.

## Ezagutzen diren mugak

- `repl slot-status`-ek `pg_replication_slots`-eko LSN jatorrizkoa ateratzen du; `pgoutput`-en muturretik muturrera denbora-atzerapenak eta TiKVren `ResolvedTs`-ek TiKV/CDC exekuziorako zuzeneko konektua behar dute, eta CLI honek ez du konektu hori sortzen.
- `doctor`-k PD, keyspace, Region guztien kopurua, Store-en osasuna (PDk eskainitako `slow_score` barne) eta PGren atabela iragarri ahal izatea ematen ditu; taula bakoitzeko Region banaketa eta hot-spotak PDren estatistika-interfaze gehigarriak behar ditu.

## Probak

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Probak hauek estaltzen dituzte:

- `clap_args`-en deskonposizioa, `serde_nt` konfigurazioaren lehentasun-ordena, `--sslmode` / `--no-tls` eta `role@tenant` helburuaren formatua.
- SQL sortzea, iraupenak interpretatzea, JSON/CSV formatua eta hash-a blokeetan banatzeko logika.
- `pg/net` entzulearekin eraikitako PG Wire erantzunagailu mock arina: cleartext eta SCRAM-SHA-256 autentifikazioa, `shell -c`, `billing current` eta `tenant create` DDLak bere horretan egiaztatzea, eta `42501` aurrera pasatzea.
- `sslmode=allow` ezarpenak, testu garbia `28000`-k baztertu ondoren, berriro konektatu eta TLSra igotzea ahalbidetzen du; `hash_page`-k huts eginda ere, konexioa berrerabil daiteke.
- PD eta PG muturrak simulatzea, eta egiaztatzea `doctor`-ek zero ez den irteera-kodea itzultzen duela Store lineaz kanpo edo karga handian dagoenean, Region kopurua falta denean edo beharrezko TLSa ukatzen denean.
