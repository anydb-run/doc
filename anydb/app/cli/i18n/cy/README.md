# anydb_cli

Mae `anydb` yn fynedfa gorchymyn-linell unedig ar gyfer anydb: mae'n gleient rhyngweithiol pur Rust ar gyfer PostgreSQL v3, ac hefyd yn offeryn gweithredol cyfannol ar gyfer tîmau, datastrwythurau, rholau, gopïo a bilio. Enwedir y ffinell fel `anydb` a'r crate fel `anydb_cli`, ac mae'n bwriadol osgoi dibynnu ar `app/embed`, er mwyn caniatáu adeiladu gyda'r injen wrth-llywio yn gyfoes.

Mae'r haen protocol yn ailgyfrannu'n uniongyrchol fformat fframau a thrafnidiant TLS o [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ac hefyd codi/decodi pecynnau cychwyn, SCRAM-SHA-256, `RowDescription` ac `DataRow` o [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Caiff mynediad at gymanrydd a gorchymynau gwirio iechyd drwy PD HTTP API v2, heb orfod lansio weithredydd cleient TiKV.

## Nodweddion

- O dan weithredydd `hio` un-croes, trinir cysylltiadau, TLS a cheisiadau PD HTTP ar y craidd presennol; nid yw cyflwr yn cael ei rannu rhwng y gornelau.
- Mae `clap_args` yn gyfrifol am ddehongli gorchymyn-linell, ac mae'n cynnal cynnig awtomatig o `--version` / `--help`; mae gan bob is-gorchymyn dudalen help annibynnol.
- Defnyddir `serde_nt` i ddarllen osodiadau NestedText; mae'r blaenoriaeth wedi'i sefydlu fel: llinell gorchymyn > amgyddalingodau > ffeil `.nt` > gwerthoedd diofyn.
- Mae dilysu hunaniaeth yn cefnogi testun clir, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- Defnyddir `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` i reoli diogelrwydd trafnidiant; mae gan `--no-tls` y blaenoriaeth uchaf.
- Rhoddir canlyniadau mewn fformat tabl cyfathradd, CSV neu JSON; yn JSON, mae rhifau cyfan, rhifau glith a gwerthoedd bolegol yn cadw eu mathau brodorol, ac mae pob gwerth arall yn cael ei allbwn fel llyfrgell.
- Pan ddychwelydd y gweinydd `42501`, bydd y broses yn gorffen gyda chod allan annilys, a argraffir HINT gweithredadwy.

## Lluniadu a Rhedeg

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Gallwch hefyd weithredu'n uniongyrchol:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Dewisiadau Cyffredinol

| Dewis | Disgrifiad |
| --- | --- |
| `--host <HOST>` | Cyfeiriad PostgreSQL / anydbd, rhagolwg `127.0.0.1` |
| `--port <PORT>` | Port, rhagolwg `5432` |
| `--user <USER>` | Rhol mewngofnodi, gellir ei ysgrifennu fel `role@org` |
| `--password <PASSWORD>` | Cyfrinair; os na roddir, darllenir `PGPASSWORD` |
| `--database <DATABASE>` | Cronfa ddata dargedu |
| `--org <ORG>` | Tîm sesiwn; mae ganddo flaenoriaeth uwch na'r tîm yn `role@org` |
| `--keyspace-prefix <PREFIX>` | Blaen cymanrydd API v2, diofyn `anydb` |
| `--pd <PD>` | Cyfeiriad HTTP PD, rhagolwg `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Gorfodi trafnidiant testun clir, gwrthod `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; diofyn `table` |
| `--config <PATH>` | Darllen ffeil gosodiad `.nt` |

Caiff `--keyspace-prefix` a roddir yn eiddol ei drosglwyddo i anydbd fel argymhyn cychwynnol `keyspace`, ac yn un cyffredin i is-gorchymynau `keyspace` / `doctor` er mynediad at PD API v2.

Mae llwybr mewngofnodi yn gyson â `pg/server`:

1. Caiff `--org` ei drosglwyddo drwy'r argymhyn cychwynnol `org` a `options=-c org=...`.
2. Mae `--user role@org` yn pasio'r enw rhol gymhlyg yn uniongyrchol i'r gweinydd i'w ddehongli.
3. Defnyddir TLS SNI gyda `--host`; pan fo tystysgrif yn cynnwys y patrwm `<org>.domain`, bydd y gweinydd yn dadansoddi org o'r label chwithaf.

## Ffeiliau Gosodiad

Enghraifft gosodiad NestedText:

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

Dim ond pan na roddir argymhyn amser terfyn yn eiddol yn `org create` / `org set-timeout` y gweithredu `default_org_timeout` fel gwerth wrthdroi ar gyfer `statement_timeout`. Nid yw'r CLI yn gosod terfyn caled cyffredinol; y terfyn sy'n gweithredu yn ymarferol yw'r gwerth annilys lleiaf rhwng lefelau org, datastrwythur, rhol a sesiwn.

## Is-gyfarwyddiadau

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Gellir ailddefnyddio `-c`. Yn y modd rhyngweithiol, mae datganiadau'n gorffen gyda `;`, a gall `\q`, `quit` neu `exit` gorffen yr sesiwn. Caiff `RowDescription` a `DataRow` eu dadansoddi'n uniongyrchol gan y haen protocol; mae modd tabl yn casglu llinellau er cyfrif lled colofnau; ceir cefnogaeth hefyd ar gyfer fformatiau CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Yn ddiofyn, mae `load` yn gweithredu dim ond yr arbed osodi; os nad yw cymanrydd yn bodoli, gellir ychwanegu `--auto-create` i gyhoeddi cais `POST /pd/api/v2/keyspaces`. Pan na fo'r cyflwr yn `ENABLED`, bydd `state` yn dychwelyd cod allan annilys.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Bydd `org use` yn gweithredu `SET anydb.org` yn yr sesiwn bresennol, ond nid yw'r gosodiad hwnnw'n cael ei gadw ar ôl i'r broses allan; dylai gorchymynau diwedyn pasio `--org acme` yn eiddol.

Mae terfynau amser terfyn yn cefnogi terfynau `ms`, `s`, `m`, `h` a `d`, gan gynhyrchu `CREATE ORG ... WITH (...)` neu `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Pan fo `SET` yn osgoi terfyn presennol y tîm, neu pan sefilir terfyn mewnol y tîm i `0`, mae'r gweinydd yn dychwelyd `42501`; bydd y CLI yn dangos yr gwall wrth ei ddarluniad gwreiddiol, ac yn argymell lleihau'r gwerth neu gysylltu â `OrgAdmin`. Bydd `RESET` yn achosi i lefelau is fod â'r terfyn tîm eto.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Cofnodir rholau yn `SYS_META_ROLE` (tabl ffisegol 14), wedi'u hanghredu'n ôl tîm; nid yw rholau o'r un enw yn cael eu gweld mewn tîmau eraill. Mae `--conn-limit` a therfynau amser terfyn hefyd yn cael eu cyfyngi gan derfynau tîm.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Mae `verify-sync` yn gweithredu rhannu set allweddol trwy `ORDER BY <pk>` (sef `WHERE (pk...) > (last_pk...)`), gan gyfrifo hash XOF 256-bit determiniddig (`ihash`) mewn llif llinell-wrth-linell gyda O(1) ofod gweithredu. Mae pob bloc yn cymharu nifer y llinellau a'r gwerth hash; ar y drych cyntaf o wahaniaeth, rhoddir nifer y llinellau a gryfhwyd a chadarnhewir cod allan annilys. Mae `--sslmode` / `--no-tls` yn cael eu gweithredu ar y ddau ben.

### `defnydd` / `bilio`

```bash
anydb usage org
anydb usage database --org-id 1
anydb bilio presennol --format json
anydb bilio awr --terfyn 24
anydb bilio allforio --math dyddiol --allan daily.csv
```

Ymholiadau darllen-unig i `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. Pan fo'r fformat cyffredinol yn `table`, bydd `export` yn dychwelyd yn awtomatig i CSV; defnyddiwch `--format json` i allforio i JSON.

### `meddyg`

```bash
anydb meddyg
anydb --keyspace-prefix anydb meddyg --format json
```

Gwiriwch, yn y drefn honno, fersiwn PD, statws y gofod allweddau API v2, nifer y Rhanbarthau, rhestr y Storioedd (os yw PD yn darparu `slow_score`, gwiriwch hwnnw hefyd), a chysylltiad testun clir a ymateb `SSLRequest` ar borth PostgreSQL. Os methu y canfod PD, TiKV (nifer y Rhanbarthau neu statws y Storioedd) neu PostgreSQL, neu os yw'r gofod allweddau ar goll/wedi'i analluogi, os yw Storiad yn ddiangen/wedi'i gladdu, neu os yw `slow_score` yn fwy na 1, bydd y rhaglen yn dychwelyd cod allgymorth nad yw'n sero; fodd bynnag, cynhyrchir yr allbwn diagnosis cyflawn o hyd.

## Nodiadau ar TLS

- `disable`: Anfon `StartupMessage` testun clir yn unig.
- `allow`: Anfon `StartupMessage` testun clir yn gyntaf; os yw'r gweinydd yn gwrthod (er enghraifft, gan ddychwelyd `28000`), cysylltwch eto ac uwchraddiwch i TLS drwy `SSLRequest`. Cydnaws â ymddygiad libpq.
- `prefer`: Anfon `SSLRequest` yn gyntaf; os yw'r gweinydd yn ei dderbyn, uwchraddiwch i TLS; os yw'n gwrthod neu os methu'r llawgafael, dychwelwch i gysylltiad testun clir.
- `require`: Rhaid uwchraddio i TLS, ond heb wirio'r tystiolaeth (cydnaws â semantig libpq).
- `verify-ca`: Gwiriwch gadwyn y tystiolaeth, ond heb wirio'r enw gwesteiwr; `verify-full`: Gwiriwch y gadwyn tystiolaeth a'r enw gwesteiwr. Dechreuwch drwy ddarllen y tystiolaeth wreiddiol o `SSL_CERT_FILE`; os na chaiff ei chanfod, ceisiwch y pecynnau tystiolaeth system cyffredin yn olynol (Debian, RHEL, Alpine a llwybrau eraill), ac yn y pen draw dychwelwch i'r cyfeiriadur `SSL_CERT_DIR`.

## Cyfyngiadau gwybodus

- Mae allbwn `repl slot-status` yn dangos yr LSN gwreiddiol o `pg_replication_slots`; mae'r oedi pen i ben rhwng `pgoutput` a `ResolvedTs` TiKV yn gofyn am gysylltiad uniongyrchol â rhedegfa TiKV/CDC, ac nid yw'r CLI hwn yn sefydlu cysylltiad o'r fath.
- Mae `doctor` yn adrodd am statws PD, y gofod allweddau, cyfanswm nifer y Rhanbarthau, iechyd y Storioedd (gan gynnwys `slow_score` a ddarperir gan PD), a hygyrchedd borth PG; mae dosbarthiad Rhanbarthau ar lefel tabl a chanfod pwyntiau poeth yn gofyn am rhyngwynebau ystadegol PD ychwanegol.

## Profion

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Gorchymyn arholiad:

- Dehongliad `clap_args`, blaenoriaeth gosodiadau `serde_nt`, `--sslmode` / `--no-tls`, a fformat targed `role@org`.
- Genreiddio SQL, dadansoddiad o hyd, ffurfiad JSON/CSV, a logeg rhannu i flociau hash.
- Ymatebydd ysgafn PG Wire wedi'i adeiladu ar ymgyrchwr `pg/net`: yn cefnogi testun clir a dilysiad SCRAM-SHA-256, `shell -c`, `billing current`, dilysiad trosglwyddo DDL `org create`, a throsglwyddo `42501`.
- `sslmode=allow` yn ailgysylltu ac yn uwchraddio i TLS ar ôl i gysylltiad testun clir gael ei wrthod oherwydd camgymeriad `28000`; hyd yn oed os digwydd camgymeriad `hash_page`, gellir aildefnyddio'r cysylltiad.
- Simiwlaiddwch derfynellau PD a PG i wirio a yw `doctor` yn dychwelyd cod allan nad yw'n sero pan fydd Store all-lein neu dros-la, pan nad oes cyfrif Region ar gael, neu pan fydd y TLS gofynnol yn cael ei wrthod.
