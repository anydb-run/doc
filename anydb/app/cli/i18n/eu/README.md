# anydb_cli

`anydb` anydb-ren komando-lerroko sarrera bateratua da: PostgreSQL v3-rako Rust hutsezko interaktibo-klientea da, baita erakundeetarako, datu-baseetarako, erabiltzaile-errolentzako, erreplikaziorako eta fakturaziorako operazio-tresna ere. Binarioaren izena `anydb` da, crate-arena `anydb_cli`; gainera, nahita saihesten du `app/embed`-en mendekotasuna, motor integratuekin batera eraiki ahal izateko.

Protokolo-geruzak zuzenean berrerabiltzen ditu [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) barruko frame-formatua eta TLS transmisioa, baita [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) barruko hasieratze-paketea, SCRAM-SHA-256, `RowDescription` eta `DataRow` kodetzea eta deskodetzea ere.

## Ezaugarriak

- Korrika `hio`-ren nukleo bakarreko moduan, konexioa eta TLS eskulangintza biak nukleo correntean prozesatzen dira, eta ez da estaturik partekatzen harien artean.
- `clap_args` komando-lerroaren analisiaz arduratzen da, eta `--version` / `--help` aukerak automatikoki eskaintzen ditu; azpikomando bakoitzak bere laguntza-orria du.
- `serde_nt` NestedText konfigurazioa irakurtzeko erabiltzen da; lehentasun-ordena finkoa da: komando-lerroa > ingurune-aldagaiak > `.nt` fitxategia > balio lehenetsiak.
- Autentifikazioak testu arrunta, MD5 eta SCRAM-SHA-256 (RFC 5802 / 7677) onartzen ditu.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` eta `--no-tls` transmisio-segurtasuna kontrolatzeko erabiltzen dira; `--no-tls` da lehentasun handiena duena.
- Emaitzak formatu bateratu gisa ateratzen dira: taula lerrokatua, CSV edo JSON; JSONen, zenbaki osoek, flotatzaileek eta balio boolearrek beren jatorrizko mota mantentzen dute, eta gainerako balio guztiak kate gisa ateratzen dira.
- Zerbitzariak `42501` itzultzen duenean, prozesuak zero ez den irteera-kodearekin amaituko du, eta ekintza egiteko balio duen HINT bat inprimatuko du.

## Eraikuntza eta exekuzioa

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Zuzenean ere exekuta daiteke:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Aukera globalak

- `--host <HOST>`: PostgreSQL / anydbd helbidea; lehenetsita `127.0.0.1`
- `--port <PORT>`: ataka; lehenetsita `5432`
- `--user <USER>`: saioa hasteko erabiltzaile-errola; `role@org` formatuan idatz daiteke
- `--password <PASSWORD>`: pasahitza; ematen ez bada, `PGPASSWORD` irakurtzen da
- `--database <DATABASE>`: helburuko datu-basea
- `--org <ORG>`: saioaren erakundea; `role@org` barruko erakundea baino lehentasun handiagoa du
- `--keyspace-prefix <PREFIX>`: motor guztiek partekatutako giltza-espazioko aurrizkia; lehenetsita `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: testu arrunteko transmisioa behartzen du, `sslmode` alde batera utzita
- `--format <FORMAT>`: `table`, `json`, `csv`; lehenetsita `table`
- `--config <PATH>`: `.nt` konfigurazio-fitxategia irakurtzen du

Argi emandako `--keyspace-prefix` balioa `keyspace` hasieratze-parametro gisa igorriko zaio anydbd-i.

Saio-hasierako bideratzea `pg/server`-arekin bat dator:

1. `--org` `org` abiarazte-parametroaren eta `options=-c org=...` bidez pasatzen da.
2. `--user role@org` rol-konposatuaren izena zuzenean pasatzen dio zerbitzariari, hark interpreta dezan.
3. TLS SNIk `--host` erabiltzen du; ziurtagiriak `<org>.domain` hitzarmena estaltzen duenean, zerbitzariak ezkerreko etiketatik ateratzen du org.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` `org create` / `org set-timeout` aginduetan denbora-muga esplizituki zehaztu ez den kasuetan baino ez da `statement_timeout`-erako atzera-egiteko balioa. CLIak ez du goiko muga gogor globalik ezartzen; benetako muga eraginkorra org, datu-base, rol eta saio maila bakoitzeko zero ez den balio txikiena da.

## Azpikomandoak

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` behin baino gehiagotan erabil daiteke. Modu interaktiboan, esaldiak `;` karakterearekin amaitzen dira, eta `\q`, `quit` edo `exit` komandoek saioa amaitzen dute. Protokolo-geruzak zuzenean aztertzen ditu `RowDescription` eta `DataRow`; taula-moduak errenkadak biltzen ditu zutabe-zabalera kalkulatzeko; CSV / JSON formatuak ere onartzen dira.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`ek uneko saioan `SET anydb.org` exekutatzen du, baina ezarpen hori ez da prozesua amaitzean gordetzen; hurrengo komandoek `--org acme` esplizituki pasatu beharko dute.

Denbora-mugako parametroek `ms`, `s`, `m`, `h` eta `d` atzizkiak onartzen dituzte, eta `CREATE ORG ... WITH (...)` edo `ALTER ORG ... SET (...)` sortzen dute.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`ek uneko erakundearen muga gainditzen duenean edo erakundearen barruko muga `0` ezartzen denean, zerbitzariak `42501` itzultzen du; CLIak errore hori bere horretan erakusten du, eta balioa jaistea edo `OrgAdmin`-arekin harremanetan jartzea gomendatzen du. `RESET`ek azpimailak erakunde-muga berriro heredatzea eragiten du.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolak `SYS_META_ROLE` (14. taula fisikoa) barruan gordetzen dira, eta erakundearen arabera isolatuta daude; izen bera duten rolak ez dira beste erakunde batzuetan ikusgai. `--conn-limit` eta denbora-mugako goiko muga ere erakunde-mugaren menpe daude.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` bidez (hau da, `WHERE (pk...) > (last_pk...)`) gako-multzoaren orrikapena egiten du, eta O(1) memorian lerroz lerro fluxuan kalkulatzen du 256 biteko XOF hash determinista (`ihash`). Bloke bakoitzak errenkada-kopurua eta hash-balioa alderatzen ditu; lehen desberdintasuna aurkitzerakoan, egiaztatutako errenkada-kopurua ateratzen du eta zero ez den irteera-kodea itzultzen du. `--sslmode` / `--no-tls` bi muturretan aplikatzen dira.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` eta `pg_billing_usage_daily` taulentzako irakurketa-soilik kontsultak. Formatu globala `table` denean, `export` komanduak automatikoki CSVra itzuliko da; `--format json` erabiliz, JSON formatuan esportatu daiteke.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Konfiguraturiko giltza-espazioko aurrizkia eta hautatutako motorra (`--engine`) jakinarazten ditu, eta `pg` aktibatuta dagoenean, PostgreSQL atakako testu arrunteko konexioa eta `SSLRequest` erantzuna egiaztatzen ditu. `--engine` balioa baliogabea denean, PostgreSQL detekzioak huts egiten duenean edo denbora-muga gainditzen denean, edo TLS eskatzen denean baina ukatzen denean, zeroz bestelako irteera-kode bat itzultzen du; hala ere, diagnostiko-irteera osoa sortzen da.

## TLS-rekin lotutako oharrak

- `disable`: testu-argiko `StartupMessage` soilik bidaltzen du.
- `allow`: lehenik testu-argiko `StartupMessage` bidaltzen du; zerbitzariak baztertzen badu (adibidez, `28000` itzuliz), berriz konektatu eta `SSLRequest` bidez TLSera igo. libpqren portaeraren berdina da.
- `prefer`: lehenik `SSLRequest` bidaltzen du; zerbitzariak onartzen badu, TLSera igo; baztertzen badu edo eskukada huts egiten badu, testu-argiko konexiora itzuliko da.
- `require`: TLSera igo behar da nahitaez, baina ziurtagiriak ez dira egiaztatzen (libpqren semantika berekoa).
- `verify-ca`: ziurtagiri-katea egiaztatzen du, baina ez hosto-izena; `verify-full`: ziurtagiri-katea eta hosto-izena biak egiaztatzen ditu. Lehenik, `SSL_CERT_FILE` fitxategitik irakurten ditu sustrai-ziurtagiriak; aurkitzen ez badira, jarraian sistema ziurtagiri-pakete arruntak probatzen ditu (Debian, RHEL, Alpine eta beste bide batzuk), eta azkenik `SSL_CERT_DIR` direktorioara itzuliko da.

## Ezagutzen diren mugak

- `repl slot-status`-ek `pg_replication_slots` barruko LSN jatorria itzultzen du; `pgoutput`-en eta erreplikazio-mailaren muturretik muturrera denbora-atzerapena zuzenean kontsultatu behar da zerbitzariaren erreplikazio-errendimenduan.
- `doctor`-ek nodoen irisgarritasuna, TLS negoziaketa eta motorren etengailuen konfigurazioa egiaztatzen ditu; ez du taula-mailako fragmentazio-banaketa-rik ematen.

## Probak

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Proba-estaldura:

- `clap_args` analisia, `serde_nt` konfigurazioaren lehentasuna, `--sslmode` / `--no-tls` eta `role@org` helbide-formatua.
- SQL sortzea, iraupenaren analisia, JSON/CSV formatatzea eta hash bidezko bloke banaketa logika.
- `pg/net` entzulean oinarritutako PG Wire erantzule simulatzaile arina: testu-argiko eta SCRAM-SHA-256 autentikazioa, `shell -c`, `billing current`, `org create` DDLaren zeharkako egiaztapena eta `42501` zeharkako transmisioa onartzen ditu.
- `sslmode=allow`-ek, testu-argiko konexioa `28000` erroreagatik baztertzen denean, berriz konektatu eta TLSera igo egiten du; `hash_page` errore bat gertatzen bada ere, konexioa berrerabil daiteke.
- PostgreSQL TCP eta `SSLRequest` muturrak simulatzen ditu, ataka ez-iritsgarria denean edo eskatutako TLS ukatzen denean `doctor`-ek zeroz bestelako irteera-kode bat itzultzen duen egiaztatzeko.
