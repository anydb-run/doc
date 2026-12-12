# anydb_cli

`anydb` yw mynediad unedig y CLI i anydb: mae'n gleient rhyngweithiol PostgreSQL v3 a gyflwynwyd yn Rust pur, ac yn offeryn un-stop ar gyfer gweithredu tenantiaid, cronfeydd data, cymeriadau, copïo a thalu. Enw'r ffeil binedig yw `anydb`, a'r crate yw `anydb_cli`; heb ddibynnu'n bwriadol ar `app/embed`, gellir ei adeiladu ochr yn ochr â'r injan fewnosodedig.

Mae'r haen protocol yn ail-ddefnyddio'n uniongyrchol fframio a thryloywder TLS o [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), yn ogystal â phacynau cychwyn, SCRAM-SHA-256, a chodio/dadgodio `RowDescription` a `DataRow` o [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Mynediad at y keyspace a gorchmynion archwilio drwy PD HTTP API v2, heb angen cychwyn gweithrediad cleient TiKV.

## Nodweddion

- Yn y weithrediad un-gronyn `hio`, caiff cysylltiadau, TLS a gofynion PD HTTP eu cwblhau ar y gronyn presennol, heb gyflwr a rennir rhwng threadiau.
- Mae `clap_args` yn gyfrifol am ddadansoddi'r llinell gorchymyn, gan gefnogi `--version` / `--help` awtomatig; mae gan bob is-orchymyn dudalen help ar wahân.
- Mae `serde_nt` yn darllen cyfluniadau NestedText; mae'r blaenoriaeth yn sefydlog: llinell gorchymyn > amgylcheddau > `.nt` > gwerthoedd rhagosodedig.
- Mae dilysiad yn cefnogi cleartext, MD5 a SCRAM-SHA-256 (RFC 5802 / 7677).
- Mae `--sslmode disable|allow|prefer|require|verify-ca|verify-full` a `--no-tls` yn rheoli diogelwch y tryloywder; `--no-tls` sydd â'r flaenoriaeth uchaf.
- Mae'r canlyniadau'n cael eu cynhyrchu'n unffurf fel tablau aliniad, CSV neu JSON; yn JSON, cadwir mathau gwreiddiol cyfanrifau, rhifau ffloat a gwerthoedd manwl, tra bod y gweddill yn cael eu cynhyrchu fel strignoedd.
- Pan fydd `42501` yn cael ei ddychwelyd gan y gweinydd, mae'r broses yn gadael gyda chod an-nol ac yn printio HINT y gellir ei weithredu.

## Adeiladu a rhedeg

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Gellir hefyd ei redeg yn uniongyrchol:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Dewisiadau cyffredinol

| Dewis | Disgrifiad |
| --- | --- |
| `--host <HOST>` | Cyfeiriad PostgreSQL / anydbd, rhagosodedig `127.0.0.1` |
| `--port <PORT>` | Port, rhagosodedig `5432` |
| `--user <USER>` | Cymeriad mewngofnodi, gellir ei ysgrifennu fel `role@tenant` |
| `--password <PASSWORD>` | Cyfrinair; os na roddir, darllenir o `PGPASSWORD` |
| `--database <DATABASE>` | Cronfa ddata darged |
| `--tenant <TENANT>` | Tenant y sesiwn; yn cael blaenoriaeth dros y tenant yn `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Rhagflaen keyspace API v2, rhagosodedig `anydb` |
| `--pd <PD>` | Cyfeiriad PD HTTP, rhagosodedig `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Gorfodi cleartext, anwybyddu `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, rhagosodedig `table` |
| `--config <PATH>` | Darllen ffeil cyfluniadu `.nt` |

Bydd `--keyspace-prefix` a roddir yn benodol yn cael ei anfon fel y paramedr cychwyn `keyspace` i anydbd, a bydd hefyd ar gael i is-orchmynion `keyspace` / `doctor` wrth fynediad at PD API v2.

Mae llywio mewngofnodi yn cyd-fynd â `pg/server`:

1. Mae `--tenant` yn cael ei drosglwyddo drwy'r paramedr cychwyn `tenant` a `options=-c tenant=...`.
2. Mae `--user role@tenant` yn anfon yr enw cymeriad cyfansawdd yn syth i'r gweinydd i'w ddehongli.
3. Mae TLS SNI yn defnyddio `--host`; pan fydd tystiolaethau'n cael eu goruchafu yn ôl y confensiwn `<tenant>.domain`, bydd y gweinydd yn cael y tenant drwy'r label mwyaf chwith.

## Ffeiliau cyfluniadu

Enghraifft o gyfluniad NestedText:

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

Dim ond pan nad yw `tenant create` / `tenant set-timeout` yn cael unrhyw baramedr amsergorfforol yn benodol y defnyddir `default_tenant_timeout` fel gwerth cefndirol ar gyfer `statement_timeout`. Nid yw'r CLI yn gosod unrhyw derfyn uchaf cyffredinol; y terfyn terfynol yw'r gwerth an-nol lleiaf o'r pedair haen: tenant, cronfa ddata, cymeriad a sesiwn.

## Is-orchmynion

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Gellir ailadrodd `-c`. Yn y modd rhyngweithiol, mae `;` yn cloi'r gorchymyn, tra bod `\q`, `quit` a `exit` yn gadael. Mae `RowDescription` a `DataRow` yn cael eu dadansoddi'n uniongyrchol gan yr haen protocol; mae'r modd tabl yn casglu'r rhesi i gyfrifo lledau'r colofnau, ac mae CSV / JSON hefyd yn cael eu cefnogi.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Mae `load` yn llwytho'n rhagosodedig; os nad yw'n bresennol, ychwanegir `--auto-create` i redeg `POST /pd/api/v2/keyspaces`. Pan nad yw'r cyflwr yn `ENABLED`, mae `state` yn dychwelyd cod gadael an-nol.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

Mae `tenant use` yn gweithredu `SET anydb.tenant` yn y sesiwn bresennol; ni chadwir ar ôl i'r broses gau, felly rhaid anfon `--tenant acme` yn benodol i orchmynion dilynol.

Mae paramedrau amsergorfforol yn cefnogi'r ôl-ddodiadau `ms`, `s`, `m`, `h`, `d`, gan gynhyrchu `CREATE TENANT ... WITH (...)` neu `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Pan fydd `SET` yn mynd y tu hwnt i derfyn y tenant presennol, neu'n gosod y terfyn mewnol i `0`, mae'r gweinydd yn dychwelyd `42501`; mae'r CLI yn ei ddangos yn uniongyrchol ac yn awgrymu gostwng y gwerth neu gysylltu â `TenantAdmin`. Mae `RESET` yn gwneud i'r haen isod ail-ymgorffori terfyn y tenant.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Mae cymeriadau'n cael eu storio yn `SYS_META_ROLE` (tabl ffisegol 14), wedi'u hanatáu yn ôl tenant; ni ellir gweld cymeriadau â'r un enw mewn tenantiaid eraill. Mae `--conn-limit` a therfynau amsergorfforol hefyd yn cael eu cyfyngu gan y to tenant.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` yn defnyddio pagio set allwedd yn ôl `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), gan gyfrifo'n llifol hash XOF penodol 256-bit (`ihash`) ar gyfer pob rhes, gyda defnydd cof O(1). Mae pob bloc yn cymharu nifer y rhesi a'r hash; pan ddaw'r gwahaniaeth cyntaf i'r amlwg, mae'n dangos nifer y rhesi a wiriwyd ac yn dychwelyd cod allgymorth heb-sero. Mae `--sslmode` / `--no-tls` yn cael eu cymhwyso i'r ddau ddiwedd ar yr un pryd.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ymholiadau darllen-unig i `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` a `pg_billing_usage_daily`. Pan fo'r fformat cyffredinol yn `table`, mae `export` yn newid yn awtomatig i CSV; gellir defnyddio `--format json` i allforio JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Yn gwirio, yn olynol, fersiwn PD, statws keyspace API v2, nifer y Rhanbarthau, rhestr y Storio (gan gynnwys `slow_score`, os yw PD yn ei darparu), a chysylltedd testun clir a phryniad `SSLRequest` ar borth PostgreSQL. Os methu canfod PD, TiKV (nifer y Rhanbarthau neu statws y Storio) neu PostgreSQL, neu os yw'r keyspace ar goll, heb ei alluogi, y Storio ar goll, wedi'i gladdu neu â `slow_score` uwch na 1, mae'n dychwelyd cod allgymorth heb-sero; mae'r canlyniadau diagnosis yn dal i gael eu dangos yn gyflawn.

## Esboniad TLS

- `disable`: anfon `StartupMessage` testun clir yn unig.
- `allow`: anfon `StartupMessage` testun clir yn gyntaf; os gwrthodir gan y gweinydd (er enghraifft, gyda `28000`), mae'n ailgysylltu ac yn uwchraddio i TLS drwy `SSLRequest`. Cyson â libpq.
- `prefer`: anfon `SSLRequest` yn gyntaf; os derbynir gan y gweinydd, mae'n uwchraddio i TLS; os gwrthodir neu fethu'r llawesgyswllt, mae'n dychwelyd i destun clir.
- `require`: rhaid uwchraddio i TLS, ond heb wirio'r tystiolaeth (cyson â semantig libpq).
- `verify-ca`: gwirio cadwyn y tystiolaeth ond heb wirio enw'r gwesteiwr; `verify-full`: gwirio'r gadwyn a enw'r gwesteiwr ynghyd. Mae'r tystiolaeth wreiddiol yn cael ei darllen yn gyntaf o `SSL_CERT_FILE`; os na, mae'n archwilio pelydrau system cyffredin (llwybrau Debian, RHEL, Alpine ac ati) yn dilynol, ac yn y pen draw'n dychwelyd i'r cyfeiriadur `SSL_CERT_DIR`.

## Terfynau hysbys

- Mae `repl slot-status` yn dangos LSN gwreiddiol `pg_replication_slots`; mae oedi pen-dra-phen `pgoutput` a `ResolvedTs` TiKV yn gofyn am gysylltiad uniongyrchol â TiKV/CDC, ac nid yw'r CLI hwn yn creu'r cysylltiad hwnnw.
- Mae `doctor` yn rhoi gwybodaeth am PD, keyspace, cyfanswm y Rhanbarthau, iechyd y Storio (gan gynnwys `slow_score` a ddatgelir gan PD) a hygyrchedd borth PG; mae dosbarthiad Rhanbarthau pob tabl a phwyntiau poeth yn gofyn am gyfyngiadau ystadegol PD ychwanegol.

## Profion

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cwmpas y profion:

- Dadansoddiad `clap_args`, blaenoriaeth gosodiadau `serde_nt`, fformatio `--sslmode` / `--no-tls` a `role@tenant` i'r targed.
- Cynhyrchu SQL, dadansoddiad o hyd, fformatio JSON/CSV a'r rhesymeg ar gyfer rhannu hashiau'n flociau.
- Gwrando ysgafn PG Wire a sefydlwyd gyda `pg/net`: dilysu testun clir a SCRAM-SHA-256, `shell -c`, `billing current`, DDL `tenant create` yn eu ffurf wreiddiol, a thrwyddo `42501`.
- Pan fo `sslmode=allow` yn cael ei wrthod fel testun clir gan `28000`, mae'n ailgysylltu ac yn uwchraddio i TLS; os methu `hash_page`, gellir aildefnyddio'r cysylltiad.
- Efelychu terfynau PD a PG i wirio bod `doctor` yn dychwelyd cod allgymorth heb-sero pan fydd Storio ar goll neu dan bwysau uchel, pan fydd nifer y Rhanbarthau ar goll, neu pan fydd TLS angenrheidiol yn cael ei wrthod.
