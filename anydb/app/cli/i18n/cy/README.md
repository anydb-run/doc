# anydb_cli

Mae `anydb` yn fynedfa unedig y llinell orchymyn i anydb: mae'n gliaint rhyngweithiol Rust pur ar gyfer PostgreSQL v3, ac yn offeryn gweithredu ar gyfer sefydliadau, cronfeydd data, rolau, copïo a bilio. Enw'r ffeil ddeuaidd yw `anydb`, enw'r crate yw `anydb_cli`, ac mae'n osgoi dibynnu ar `app/embed` yn fwriadol er mwyn gallu ei adeiladu ochr yn ochr â'r injan fewnosodedig.

Mae'r haen protocol yn ail-ddefnyddio'n uniongyrchol fformat y fframiau a throsglwyddiad TLS o [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), yn ogystal â chodio/dadgodio'r pecyn cychwyn, SCRAM-SHA-256, `RowDescription` a `DataRow` o [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Nodweddion

- O dan amser rhedeg `hio` un craidd, caiff y cysylltiad a'r trafodaeth TLS eu prosesu ar y craidd cyfredol, ac nid yw'r edafedd yn rhannu cyflwr â'i gilydd.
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

Gellir ei redeg yn uniongyrchol hefyd:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Dewisiadau Cyffredinol

- `--host <HOST>`: cyfeiriad PostgreSQL / anydbd, yn ddiofyn `127.0.0.1`
- `--port <PORT>`: porth, yn ddiofyn `5432`
- `--user <USER>`: rôl mewngofnodi, gellir ei hysgrifennu ar ffurf `role@org`
- `--password <PASSWORD>`: cyfrinair; os na ddarperir un, darllenir `PGPASSWORD`
- `--database <DATABASE>`: y gronfa ddata darged
- `--org <ORG>`: sefydliad y sesiwn; mae ganddo flaenoriaeth dros y sefydliad yn `role@org`
- `--keyspace-prefix <PREFIX>`: rhagddodiad y gofod allwedd a rennir gan bob injan, yn ddiofyn `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: gorfodi trosglwyddiad testun clir, gan anwybyddu `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; yn ddiofyn `table`
- `--config <PATH>`: darllen ffeil ffurfweddu `.nt`

Bydd `--keyspace-prefix` a roddir yn benodol yn cael ei drosglwyddo i anydbd fel paramedr cychwyn `keyspace`.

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

Adroddir y rhagddodiad gofod allwedd a ffurfweddiwyd a'r injan a ddewiswyd (`--engine`), a phan fydd `pg` wedi'i alluogi, gwirir cysylltedd testun clir porth PostgreSQL a'r ymateb `SSLRequest`. Os yw gwerth `--engine` yn annilys, os methir canfod PostgreSQL neu os bydd yn amseru allan, neu os gwrthodir TLS a ofynnir, dychwelir cod gadael nad yw'n sero; bydd allbwn diagnostig llawn yn dal i gael ei gynhyrchu.

## Nodiadau ar TLS

- `disable`: Anfon `StartupMessage` testun clir yn unig.
- `allow`: Anfon `StartupMessage` testun clir yn gyntaf; os yw'r gweinydd yn gwrthod (er enghraifft, gan ddychwelyd `28000`), cysylltwch eto ac uwchraddiwch i TLS drwy `SSLRequest`. Cydnaws â ymddygiad libpq.
- `prefer`: Anfon `SSLRequest` yn gyntaf; os yw'r gweinydd yn ei dderbyn, uwchraddiwch i TLS; os yw'n gwrthod neu os methu'r llawgafael, dychwelwch i gysylltiad testun clir.
- `require`: Rhaid uwchraddio i TLS, ond heb wirio'r tystiolaeth (cydnaws â semantig libpq).
- `verify-ca`: Gwiriwch gadwyn y tystiolaeth, ond heb wirio'r enw gwesteiwr; `verify-full`: Gwiriwch y gadwyn tystiolaeth a'r enw gwesteiwr. Dechreuwch drwy ddarllen y tystiolaeth wreiddiol o `SSL_CERT_FILE`; os na chaiff ei chanfod, ceisiwch y pecynnau tystiolaeth system cyffredin yn olynol (Debian, RHEL, Alpine a llwybrau eraill), ac yn y pen draw dychwelwch i'r cyfeiriadur `SSL_CERT_DIR`.

## Cyfyngiadau gwybodus

- Mae `repl slot-status` yn allbynnu'r LSN crai yn `pg_replication_slots`; mae'r oedi pen-i-ben rhwng `pgoutput` a lefel dŵr y copïo yn gofyn am ymholi'n uniongyrchol i amgylchedd gweithredu copïo'r gweinydd.
- Mae `doctor` yn gwirio cyrhaeddiad nodau, trafodaeth TLS a ffurfweddiad switshis yr injan; nid yw'n darparu gwybodaeth am ddosbarthiad shardiau ar lefel tabl.

## Profion

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Gorchymyn arholiad:

- Dehongliad `clap_args`, blaenoriaeth gosodiadau `serde_nt`, `--sslmode` / `--no-tls`, a fformat targed `role@org`.
- Genreiddio SQL, dadansoddiad o hyd, ffurfiad JSON/CSV, a logeg rhannu i flociau hash.
- Ymatebydd ysgafn PG Wire wedi'i adeiladu ar ymgyrchwr `pg/net`: yn cefnogi testun clir a dilysiad SCRAM-SHA-256, `shell -c`, `billing current`, dilysiad trosglwyddo DDL `org create`, a throsglwyddo `42501`.
- `sslmode=allow` yn ailgysylltu ac yn uwchraddio i TLS ar ôl i gysylltiad testun clir gael ei wrthod oherwydd camgymeriad `28000`; hyd yn oed os digwydd camgymeriad `hash_page`, gellir aildefnyddio'r cysylltiad.
- Efelygu'r pwyntiau terfyn TCP PostgreSQL a `SSLRequest`, a gwirio a yw `doctor` yn dychwelyd cod gadael nad yw'n sero pan fo'r porth yn anghyrhaeddadwy neu pan wrthodir y TLS a ofynnir.
