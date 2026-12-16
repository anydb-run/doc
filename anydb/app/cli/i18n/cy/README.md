# anydb_cli

Mae `anydb` yn bwynt mynediad unedig ar y llinell orchymyn ar gyfer anydb: mae'n gliaint rhyngweithiol Rust pur ar gyfer PostgreSQL v3 ac yn offeryn gweithrediadau un-stop ar gyfer sefydliadau, cronfeydd data, rolau, atgynhyrchu a thaliadau. `anydb` yw enw'r deunydd gweithredadwy, `anydb_cli` yw enw'r crate, ac mae'n osgoi dibynnu ar `app/embed` yn fwriadol fel y gellir ei lunio ar y cyd â'r injan fewnosodedig.

Mae'r haen protocol yn aildefnyddio'n uniongyrchol y fframio a'r cludiant TLS o [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ynghyd â phacynnau cychwyn, SCRAM-SHA-256, `RowDescription` a chodio/dadgodio `DataRow` o [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Gellir cyrchu gorchmynion y gofod allweddion a'r prawf iechyd trwy API HTTP PD v2 heb orfod cychwyn amgylchedd rhedeg cleient TiKV.

## Nodweddion

- Ar amgylchedd rhedeg `hio` un-gryn, caiff cysylltiadau, TLS a gofynion HTTP PD eu trin i gyd ar y gryn presennol, heb ddata rhannu rhwng traciau.
- Mae `clap_args` yn trin dadansoddiad y llinell orchymyn ac yn cefnogi `--version` / `--help` awtomatig; mae gan bob is-orchymyn ei dudalen help benodol ei hun.
- Mae `serde_nt` yn darllen cyfluniad NestedText; mae'r blaenoriaeth yn sefydlog: llinell orchymyn > newidynnau amgylchedd > `.nt` > rhagolygon.
- Mae dilysiad yn cefnogi testun clir, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- Mae `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` yn rheoli diogelwch y cludiant; `--no-tls` sydd â'r flaenoriaeth uchaf.
- Cynhyrchir canlyniadau'n gyson fel tablau aliniadol, CSV neu JSON; yn JSON, mae cyfanrifau, rhifau pellfach a gwerthoedd manwl yn cadw eu mathau gwreiddiol, tra bo pob gwerth arall yn cael ei allbynnu fel llythrennau.
- Pan fydd `42501` yn cael ei ddychwelyd gan y gweinydd, mae'r broses yn mynd i ben â chod nad yw'n sero ac yn printio HINT y gellir ei weithredu.

## Lluniadu a Rhedeg

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Gallwch hefyd ei redeg yn uniongyrchol:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Dewisiadau Cyffredinol

| Dewis | Disgrifiad |
| --- | --- |
| `--host <HOST>` | Cyfeiriad PostgreSQL / anydbd, rhagolwg `127.0.0.1` |
| `--port <PORT>` | Port, rhagolwg `5432` |
| `--user <USER>` | Rôl mewngofnodi, y gellir ei ysgrifennu fel `role@org` |
| `--password <PASSWORD>` | Cyfrinair; os na ddarperir un, darllenir `PGPASSWORD` |
| `--database <DATABASE>` | Cronfa ddata dargedu |
| `--org <ORG>` | Org sesiwn; mae'n cael blaenoriaeth dros yr org yn `role@org` |
| `--keyspace-prefix <PREFIX>` | Rhagflaen gofod allweddion API v2, rhagolwg `anydb` |
| `--pd <PD>` | Cyfeiriad HTTP PD, rhagolwg `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Gorfod defnyddio testun clir, gan anwybyddu `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; rhagosodedig `table` |
| `--config <PATH>` | Darllen ffeil gosodiad `.nt` |

Mae `--keyspace-prefix` a ddarperir yn benodol yn cael ei anfon i anydbd fel y paramedr cychwyn `keyspace`, ac ar yr un pryd yn cael ei ddefnyddio gan y is-gyfarwyddiadau `keyspace` / `doctor` i gael mynediad at API v2 y PD.

Mae llywio mewngofnodi yn gyson â `pg/server`:

1. Mae `--org` yn cael ei basio trwy'r paramedr cychwyn `org` a `options=-c org=...`.
2. Mae `--user role@org` yn pasio enw'r rôl cyfansawdd yn uniongyrchol i'r gweinydd er mwyn ei ddatrys.
3. Mae TLS SNI yn defnyddio `--host`; pan fydd tystysgrif yn drosi'r confensiwn `<org>.domain`, mae'r gweinydd yn datrys yr org o'r label mwyaf chwith.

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

Mae `default_org_timeout` yn gweithredu fel gwrthdroi ar gyfer `statement_timeout` dim ond pan nad oes unrhyw baramedrau amser-derfyn wedi'u nodi'n benodol yn `org create` / `org set-timeout`. Nid yw'r CLI yn gosod terfyn cenedlaethol caeth; y terfyn effeithiol yw'r gwerth ansero lleiaf ymhlith haenau'r org, y gronfa ddata, y rôl a'r sesiwn.

## Is-gyfarwyddiadau

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Mae `-c` yn ailadroddadwy. Yn y modd rhyngweithiol, mae datganiadau'n terfynu ar `;`, ac mae `\q`, `quit`, neu `exit` yn gorffen y sesiwn. Mae `RowDescription` a `DataRow` yn cael eu dehongli'n uniongyrchol gan haen y protocol; mae modd tabl yn casglu rhesi i gyfrifo lledau colofnau; mae CSV / JSON hefyd yn cael eu cefnogi.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Mae `load` yn cyflawni llwytho yn unig yn ddiofyn; os yw'r keyspace ar goll, ychwanegwch `--auto-create` i anfon gofyniad `POST /pd/api/v2/keyspaces`. Mae `state` yn dychwelyd cod allan ansero pan nad yw'r cyflwr yn `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Mae `org use` yn gweithredu `SET anydb.org` yn y sesiwn bresennol ac nid yw'n parhau ar ôl i'r broses ddod i ben; dylai gorchmynion dilynol basio `--org acme` yn benodol.

Mae paramedrau amser-derfyn yn cefnogi'r ôlbenau `ms`, `s`, `m`, `h`, a `d`, gan gynhyrchu `CREATE ORG ... WITH (...)` neu `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Pan fydd `SET` yn eithaf terfyn org presennol neu'n gosod terfyn mewn-org i `0`, mae'r gweinydd yn dychwelyd `42501`; mae'r CLI yn ei ddangos fel y mae ac yn awgrymu gostwng y gwerth neu gysylltu â `OrgAdmin`. Mae `RESET` yn achosi i'r haen plant ail-ymgorffori terfyn yr org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Mae rolau'n cael eu storio yn `SYS_META_ROLE` (tabl ffisegol 14) ac yn cael eu hanhebannu yn ôl org; mae rôl â'r un enw'n anweledig mewn orgau eraill. Mae `--conn-limit` a therfynau amser-derfyn hefyd yn cael eu cyfyngu gan gae org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Mae `verify-sync` yn cyflawni paginio set allweddion drwy `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), gan gyfrifo llif hash XOF bendant 256-bit (`ihash`) yn ystod pob rhes ag O(1) o gof. Mae pob bloc yn cymharu nifer y rhesi a'r hash; pan fydd y cyntaf yn anghyfartal, mae'n allbynnu nifer y rhesi wedi'u gwirio ac yn dychwelyd cod allgymorth heb-sero. Mae `--sslmode` / `--no-tls` yn berthnasol i'r ddau ddiwedd ar yr un pryd.

### `defnydd` / `bilio`

```bash
anydb defnydd org
anydb defnydd database --org-id 1
anydb bilio presennol --format json
anydb bilio awr --terfyn 24
anydb bilio allforio --math dyddiol --allan daily.csv
```

Ymholiadau darllen-unigol yn erbyn `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, a `pg_billing_usage_daily`. Mae `export` yn dychwelyd yn awtomatig i CSV pan fo'r fformat byd-eang yn `table`; defnyddiwch `--format json` i allforio fel JSON.

### `meddyg`

```bash
anydb meddyg
anydb --keyspace-prefix anydb meddyg --format json
```

Yn gwirio'n dilynol fersiwn PD, statws y keyspace API v2, nifer y Rhanbarthau, rhestr y Storio (gan gynnwys `slow_score` os yw PD wedi'i darparu), a chysylltedd testun plaen ynghyd â phryniad `SSLRequest` ar borth PostgreSQL. Dychwelir cod allan nad yw'n sero pan fydd ymholiadau i PD, TiKV (nifer y Rhanbarthau neu statws y Storio), neu PostgreSQL yn methu, neu pan fydd keyspace ar goll neu wedi'i analluogi, Storio all-lein neu wedi'i glirio, neu pan fydd `slow_score` yn fwy na 1; cynhyrchir yr holl allbwn diagnostig o hyd.

## Nodiadau TLS

- `disable`: Anfonir `StartupMessage` testun plaen yn unig.
- `allow`: Anfonir `StartupMessage` testun plaen yn gyntaf; os yw'r gweinydd yn ei wrthod (e.e., `28000`), mae'n ailgysylltu ac yn uwchraddio i TLS trwy `SSLRequest`. Cyson â libpq.
- `prefer`: Anfonir `SSLRequest` yn gyntaf; mae'n uwchraddio i TLS os yw'r gweinydd yn ei dderbyn, ac yn dychwelyd i destun plaen os yw'n cael ei wrthod neu os yw'r llawsgyfarwydd yn methu.
- `require`: Mae uwchraddio TLS yn orfodol, ond nid yw'r tystysgrif yn cael ei dilysu (cyson â semantig libpq).
- `verify-ca`: Dilysir cadwyn y tystysgrif ond nid yr enw gwefan; `verify-full`: dilysir y gadwyn a'r enw gwefan. Darllenir y tystysgrif wreiddiol o `SSL_CERT_FILE` yn gyntaf; fel arall, archwilir pecynnau system cyffredin (Debian, RHEL, Alpine, a llwybrau eraill) yn dilynol, gyda dychweliad terfynol i'r cyfeiriadur `SSL_CERT_DIR`.

## Cyfyngiadau hysbys

- Mae `repl slot-status` yn cynhyrchu'r LSN craidd o `pg_replication_slots`; mae oedi pen i ben ar gyfer `pgoutput` a `ResolvedTs` TiKV yn gofyn am gysylltiad uniongyrchol â rhugl TiKV/CDC, nad yw'r CLI hwn yn ei sefydlu.
- Mae `doctor` yn adrodd am PD, keyspace, cyfanswm nifer y Rhanbarthau, iechyd y Storio (gan gynnwys `slow_score` a ddatgelir gan PD), a hygyrchedd porth PG; mae dosbarthiad Rhanbarthau fesul tabl a chanfod pwyntiau poeth yn gofyn am ryngwynebau ystadegol PD ychwanegol.

## Profion

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cludadwy profion:

- Dadansoddiad `clap_args`, blaenoriaeth gosodiad `serde_nt`, `--sslmode` / `--no-tls`, a fformatio targed `role@org`.
- Genreiddio SQL, dadansoddiad hyd, fformatio JSON/CSV, a rhesymeg rhannu hash.
- Ymatebydd PG Wire ysgafn wedi'i adeiladu ar wrandawyr `pg/net`: dilysu testun plaen a SCRAM-SHA-256, `shell -c`, `billing current`, `org create` dilysu trosglwyddo DDL, a throsglwyddo `42501`.
- Mae `sslmode=allow` yn ailgysylltu ac yn uwchraddio i TLS ar ôl i destun plaen gael ei wrthod â `28000`; mae'r cysylltiad yn aileddefnyddiadwy ar ôl gwall `hash_page`.
- Simiwir y pwyntiau terfyn PD a PG i wirio a yw `doctor` yn dychwelyd cod allan nad yw'n sero pan fydd Storfa all-lein neu'n orlwytho, pan fydd nifer y Rhanbarthau ar goll, neu pan fydd TLS angenrheidiol yn cael ei wrthod.
