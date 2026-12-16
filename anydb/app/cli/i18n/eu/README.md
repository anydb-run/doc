# anydb_cli

`anydb` edo anydb-entzako komando-lerroko sarrera-puntu bateratua da: PostgreSQL v3-rako Rust hutsezko bezero interaktiboa eta erakundeetarako, datu-baseetarako, erroletarako, erreplikazioarentzako eta fakturazioarentzako operazio-tresna bakuna. Binarioaren izena `anydb` da, kratearena `anydb_cli`, eta nahita ez du `app/embed`-en mende egoten, motor integratuarekin batera eraiki ahal izateko.

Protokolo-geruzak zuzenean berrerabiltzen ditu [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ataleko markaketa eta TLS garraioa, baita [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ataleko hasieratze-paketeak, SCRAM-SHA-256, `RowDescription` eta `DataRow` kodetzea eta deskodetzea ere. Keyspace- eta osasun-ezagutzako komandoetara PD HTTP API v2 bidez sartzen da, eta ez du TiKV bezeroaren exekuzio-ingurunea abiarazi behar.

## Ezaugarriak

- Zenbat-zenbateko nukle bakarreko `hio` exekuzio-inguruan, konexioak, TLS eta PD HTTP eskaerak nukle korrontean bertan kudeatzen dira, hari artean egoera partekaturik gabe.
- `clap_args`-ek komando-lerroaren analisia kudeatzen du eta `--version` / `--help` automatikoak onartzen ditu; azpikomando bakoitzak bere laguntza-orri propioa du.
- `serde_nt`-ek NestedText konfigurazioa irakurtzen du; lehentasuna honela finkatzen da: komando-lerroa > ingurune-aldagaiak > `.nt` > balio lehenetsiak.
- Autentifikazioak testu argia, MD5 eta SCRAM-SHA-256 (RFC 5802 / 7677) onartzen ditu.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` eta `--no-tls` aukerek garraio-segurtasuna kontrolatzen dute; `--no-tls`-k du lehentasun handiena.
- Emaitzak taula lerrokatu, CSV edo JSON formatuan ematen dira uniformeki; JSONn, zenbaki osoek, zenbaki flotatzaileek eta balio booleoek haien jatorrizko motak mantentzen dituzte, eta gainerako balio guztiak kate gisa igortzen dira.
- Zerbitzariak `42501` itzultzen duenean, prozesua zeroez bestelako kode batekin amaitzen da eta ekintza baterako HINT bat inprimatzen du.

## Eraikuntza eta exekuzioa

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Zuzenean ere exeka dezakezu:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Aukera globalak

| Aukera | Deskribapena |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd helbidea, lehenetsiz `127.0.0.1` |
| `--port <PORT>` | Ataka, lehenetsiz `5432` |
| `--user <USER>` | Saioa hasteko errola; `role@org` formatuan idatz daiteke |
| `--password <PASSWORD>` | Pasahitza; ematen ez bada, `PGPASSWORD` irakurtzen du |
| `--database <DATABASE>` | Helburuko datu-basea |
| `--org <ORG>` | Saioaren erakundea; `role@org`-ko erakundeari lehentasuna ematen dio |
| `--keyspace-prefix <PREFIX>` | API v2 keyspacearen aurrizkia, lehenetsiz `anydb` |
| `--pd <PD>` | PD HTTP helbidea, lehenetsiz `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tekstu argia behartu, `sslmode` alde batera utzita |
| `--format <FORMAT>` | `table`, `json`, `csv`; lehenetsia `table` |
| `--config <PATH>` | `.nt` konfigurazio-fitxategi bat irakurri |

Argi eta garbi emandako `--keyspace-prefix` anydbd-ri `keyspace` abiarazte-parametro gisa bidaltzen zaio, eta aldi berean `keyspace` / `doctor` azpikomandoek erabiltzen dute PD API v2ra saritzeko.

Saioa hasteko bideratzea `pg/server`-rekin bat dator:

1. `--org` `org` abiarazte-parametroaren bidez eta `options=-c org=...` bidez igortzen da.
2. `--user role@org` rol konposatuaren izena zuzenean bidaltzen dio zerbitzarira deskonposaketa egiteko.
3. TLS SNI-k `--host` erabiltzen du; ziurtagiri batek `<org>.domain` konbentzioa gainditzen duenean, zerbitzariak org-a ezkerreko etiketatik deskonpontzen du.

## Konfigurazio-fitxategiak

NestedText konfigurazio-adibidea:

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

`default_org_timeout`-ek `statement_timeout`-erako atzeraegin gisa balio du soilik `org create` / `org set-timeout` komandoetan denbora-mugarik argi eta garbi ezarri ez denean. CLI-k ez du muga global gogorrik ezartzen; muga eraginkorra org-, datu-base-, rola- eta saio-geruzetako balio ez-zero txikiena da.

## Azpikomandoak

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` behin eta berriz erabil daiteke. Modu interaktiboan, esaldiak `;`-rekin amaitzen dira, eta `\q`, `quit` edo `exit` komandoek saioa amaitzen dute. `RowDescription` eta `DataRow` protokolo-geruzak zuzenean analizatzen ditu; taula-moduak errenkadak biltzen ditu zutabeen zabalera kalkulatzeko; CSV / JSON ere onartzen dira.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-k karga soilik egiten du lehenetsita; keyspace-a ez badago, gehitu `--auto-create` `POST /pd/api/v2/keyspaces` eskaera egiteko. `state`-k ez-zero irteera-kode bat itzultzen du egoera `ENABLED` ez denean.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`-k `SET anydb.org` exekutatzen du uneko saioan, eta ez da prozesua amaitu ondoren mantentzen; hurrengo komandoek `--org acme` argi eta garbi pasa behar dute.

Denbora-muga parametroek `ms`, `s`, `m`, `h` eta `d` sufixoak onartzen dituzte, `CREATE ORG ... WITH (...)` edo `ALTER ORG ... SET (...)` sortuz.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` aginduak uneko org-tasaren muga gainditzen duenean edo org barruko muga `0`-era ezartzen duenean, zerbitzariak `42501` itzultzen du; CLIak bere horixe erakusten du eta balioa jaistea edo `OrgAdmin`-arekin harremanetan jartzea gomendatzen du. `RESET` aginduak geruza azpikoak org-tasaren muga berriz heredatzea eragiten du.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolak `SYS_META_ROLE`-n (14. taula fisikoa) gordetzen dira eta org bakoitzaren arabera isolatuta daude; izen bera duen rola ezin da ikusi beste org batzuetan. `--conn-limit` eta denbora-mugak ere org-tasaren gailurra dute muga.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` aginduak giltza-multzoaren orrialdekatzea egiten du `ORDER BY <pk>` bidez (`WHERE (pk...) > (last_pk...)`), eta 256 biteko XOF zehaztasuneko hash baten fluxua kalkulatzen du, errenkada bakoitza fluxuan prozesatuz eta O(1) memoria erabiliz. Bloke bakoitzean errenkaden kopurua eta hash-a alderatzen dira; lehen desadostasuna aurkitzean, egiaztatu diren errenkaden kopurua erakusten du eta zero ez den irteera-kode bat itzultzen du. `--sslmode` / `--no-tls` aukerak bi muturretan aldi berean aplikatzen dira.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Irakurketa-soilik dituzten kontsultak `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` eta `pg_billing_usage_daily` taulen aurka egiten dira. `export` aginduak automatikoki CSVra itzultzen da formatu globala `table` denean; erabili `--format json` JSON gisa esportatzeko.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Jarraian egiaztatzen ditu PDren bertsioa, API v2ko keyspace-aren egoera, eskualdeen kopurua, biltegien zerrenda (`slow_score` barne, PDk ematen bada), eta testu argiko konexioa, baita PostgreSQL atabaleko `SSLRequest` erantzuna ere. Irteera-kode zeroez bestelako bat itzultzen da PDa, TiKV (eskualdeen kopurua edo biltegien egoera) edo PostgreSQLaren probak huts egiten badute; keyspace bat falta bada edo desgaituta badago; biltegi bat lineaz kanpo edo hilondotzat markatuta badago; edo `slow_score` 1etik gorakoa bada. Diagnostikoaren irteera osoa hala ere sortzen da.

## TLS-ri buruzko oharrak

- `disable`: Testu argizko `StartupMessage` bat besterik ez du bidaltzen.
- `allow`: Lehenik testu argizko `StartupMessage` bat bidaltzen du; zerbitzariak baztertzen badu (adibidez, `28000`), berriz konektatzen da eta TLSera igo egiten da `SSLRequest` bidez. libpq-rekin bateragarria.
- `prefer`: Lehenik `SSLRequest` bidaltzen du; zerbitzariak onartzen badu TLSera igo egiten da, eta testu argira itzultzen bada baztertzen badu edo eskukada huts egiten badu.
- `require`: TLSera igotzea derrigorrezkoa da, baina ziurtagiria ez da balioztatzen (libpq-ren semantika-rekin bateragarria).
- `verify-ca`: Ziurtagiri-katea balioztatzen du, baina ez hosten-izena; `verify-full`: katea eta hosten-izena biak balioztatzen ditu. Erro-ziurtagiria `SSL_CERT_FILE`-tik irakurten da lehenik; bestela, sistema-pakete arruntak (Debian, RHEL, Alpine eta beste bide batzuk) probatzen dira jarraian, eta azkenik `SSL_CERT_DIR` direktorioa erabiltzen da.

## Ezagutzen diren mugak

- `repl slot-status`-ek `pg_replication_slots`-etik datorren LSN gordina ematen du; `pgoutput`-en eta TiKV-ko `ResolvedTs`-en muturretik muturrerako atzerapenak TiKV/CDC runtimera zuzeneko konexioa behar du, eta CLI honek ez du horrelako konexiorik ezartzen.
- `doctor`-ek PDa, keyspace-a, eskualdeen guztizko kopurua, biltegien osasuna (PDk eskaintzen duen `slow_score` barne) eta PG atabalerako irismena txostenatzen ditu; taula bakoitzeko eskualdeen banaketa eta bero-puntuen detekzioak PDren estatistika-interfaze gehigarriak behar dituzte.

## Probak

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Proba-estaldura:

- `clap_args`-en analisatzea, `serde_nt` konfigurazioaren lehentasuna, `--sslmode` / `--no-tls` eta `role@org` helburuen formatatzea.
- SQL sortzea, iraupenaren analisatzea, JSON/CSV formatatzea eta hashtxankekatzeko logika.
- `pg/net` entzule baten gainean eraikitako PG Wire erantzule arin bat: testu argoko eta SCRAM-SHA-256 autentifikazioa, `shell -c`, `billing current` eta `org create` DDLen zeharkbide-baliozkotzea, eta `42501` pasabidea.
- `sslmode=allow`-ek berriz konektatzen da eta TLSera igo egiten da testu argia `28000` kodearekin baztertzen denean; konexioa berrerabilgarri jarraitzen du `hash_page` errorea gertatu ondoren.
- Simulatu egiten ditu PD eta PG amaiera-puntuak, egiaztatzeko `doctor`-ek ez-zero irteera-kode bat itzultzen duen Store bat lineaz kanpo edo gainkargatuta dagoenean, eskualdeen kopurua falta denean, edo behar den TLSa baztertzen denean.
