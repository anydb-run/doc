# anydb_cli

Is e puing-tòisich aon-ghnìomhach loidhne na h-ordugh airson anydb a th' air `anydb`: is e cleatan eadar-gnìomhach Rust fìor airson PostgreSQL v3 a th' ann, cuideachd, agus inneal obrachaidh farsaing airson eagraichean, stòran-dàta, rolean, dà-phàirteachadh agus cunntas. Tha an binary air a mheith sgrìobh mar `anydb`, tha an crate air a mheith sgrìobh mar `anydb_cli`, agus bidh e gu mì-mhodhach a' seachnadh a bhith an urra ri `app/embed`, gus am faodar a thogail ann an co-roinn ris an innle a-steach.

Bidh an t-ìre-phrotocail a' dèanamh ath-chleachdadh dìreach den fhoirmle frèam is an gluais TLS bho [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), agus an codachadh/dhì-chodachadh de phacaidhean tòiseachaidh, SCRAM-SHA-256, `RowDescription` is `DataRow` bho [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Canar le keyspace agus ordughan sgrùdaidh slàinte tro PD HTTP API v2, gun a bhith feum air runtime cleatan TiKV a thogail.

## Feartan

- Anns an runtime `hio` aon-chuarach, thathar a' làimhseachadh ceanglaichean, TLS agus iarrtasan PD HTTP uile air an cuairt làithreach, gun staid a roinn eadar na snàthan.
- Bidh `clap_args` a' làimhseachadh parsaidh loidhne na h-ordugh, agus a' taic a thoirt do `--version` / `--help` gu fèin-ghluasadach; tha duilleag chuid air leth aig gach fo-ordugh.
- Thathar a' cleachdadh `serde_nt` airson cunfgaichean NestedText a lughadh; 's e an t-àrantachd sheasmhach: loidhne na h-ordugh > caochladairean comharrachaidh > faidhle `.nt` > luachan àbhaisteach.
- Tha dearbh-sheòlta a' taic a thoirt do phlaintext, MD5 agus SCRAM-SHA-256 (RFC 5802 / 7677).
- Thathar a' cleachdadh `--sslmode disable|allow|prefer|require|verify-ca|verify-full` agus `--no-tls` airson tèarainteachd gluasaid a riaghladh; tha `--no-tls` a' toirt a-mach an àrantachd as àirde.
- Thathar a' cur a-mach toraidhean gu farsaingeach ann an cruth clàr co-thaobhaichte, CSV no JSON; ann an JSON, bidh slàn-àireamhan, àireamhan flùich agus luachan Boolean a' cumail an t-seòrsa tùsail aca, agus bidh gach luach eile air a chur a-mach ann an cruth tar-sgrìobhaidh.
- Nuair a thilleas an seirbheiseach `42501`, cuiridh am pròiseas gu crìoch le code fualachd neo-nul, agus clò-bhualaidh e HINT obrachail.

## Togail agus Ruith

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Faodaidh tu cuideachd a ruith gu dìreach:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Roghainnean Coitcheann

| Roghainn | Tuairisgeul |
| --- | --- |
| `--host <HOST>` | Seòladh PostgreSQL / anydbd, `127.0.0.1` mar bhunait |
| `--port <PORT>` | Port, `5432` mar bhunait
| `--user <USER>` | Rol log-a-steach, faodar a sgrìobhadh ann an cruth `role@org` |
| `--password <PASSWORD>` | Facal-faire; ma thèid a dhì-dhàiligeadh, thathar a' leughadh `PGPASSWORD` |
| `--database <DATABASE>` | Stòr-dàta targaid |
| `--org <ORG>` | Eagra-chonaltraidh; tha an àrantachd aice nas àirde na an t-eagraich ann an `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefix keyspace API v2, àbhaisteach `anydb` |
| `--pd <PD>` | Seòladh HTTP PD, `127.0.0.1:2379` mar dhìreach |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | A' cur an gnìomh gluasaid plaintext gu domhainn, a' toirt seachad `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; àbhaisteach `table` |
| `--config <PATH>` | A' leughadh faidhle rèiteachaidh `.nt` |

Thèid an `--keyspace-prefix` a chur ri fhaighinn gu sònraichte a thoirt seachad mar pharamadair tòiseachaidh `keyspace` gu anydbd, agus cuideachd airson gach fo-ordugh `keyspace` / `doctor` a chleachdadh airson PD API v2 a ruighinn.

Tha an slighe log-a-steach a' cumail cothrom le `pg/server`:

1. Thèid `--org` a ghluasad tro pharamadair tòiseachaidh `org` agus `options=-c org=...`.
2. Bidh `--user role@org` a' toirt seachad ainm iomallach a' phrìomh-rola gu dìreach don seirbheiseach airson a pharsaidh.
3. Bidh TLS SNI a' cleachdadh `--host`; nuair a tha teisteanas a' còmhdach an aontachd `<org>.domain`, thèid an seirbheiseach a pharsadh org bhon taga as clì.

## Faidhlichean Rèiteachaidh

Eisimpleir rèiteachaidh NestedText:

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

Tha `default_org_timeout` dìreach mar luach cùl-fhaidh airson `statement_timeout` nuair nach eil paramadair fàgail air a chur an cèill gu sònraichte ann an `org create` / `org set-timeout`. Chan eil an CLI a' cur cinn-uidhir iomlan gu domhainn; 's e an cuingeachadh a tha a' gabhail buaidh an luach neo-nul as lugha eadar gach ìre org, stòr-dàta, rol agus conaltradh.

## Fo-àithnean

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Faodar `-c` a chleachdadh a-rithist. Anns an mhodh eadar-gnìomhach, bidh abairtean a' deireadh le `;`, faodaidh `\q`, `quit` no `exit` a' chonaltradh a chur gu crìoch. Thèid `RowDescription` agus `DataRow` a pharsadh gu dìreach le an t-ìre-phrotocail; cruinneachaidh an modh clàra loidhnichean airson leud colbhan a obraich a-mach; tha cruth CSV / JSON air an taic cuideachd.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Bidh `load` gu àbhaisteach a' cur an gnìomh gnìomh luchdadh a-mhàin; ma chan eil keyspace ann, faodar `--auto-create` a chur ris gus iarrtas `POST /pd/api/v2/keyspaces` a chur a-mach. Nuair nach e `ENABLED` a th' anns an staid, tillidh `state` code fualachd neo-nul.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Bidh `org use` a' cur an gnìomh `SET anydb.org` sa chonaltradh làithreach, ach chan eil an suidheachadh sin a' cumail nuair a thèid am pròiseas a dh'fhalbh; bu chòir do pharamadairean a leantainn `--org acme` a ghluasad gu sònraichte.

Bidh paramadairean fàgail a' gabhail ris na ro-rèimean `ms`, `s`, `m`, `h` agus `d`, a' cruthachadh `CREATE ORG ... WITH (...)` no `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Nuair a tha `SET` a' dol thairis air an t-uachd orgain eagraich làithreach, no nuair a thathar a' cur uachd orgain a-staigh gu `0`, tillidh an seirbheiseach `42501`; seallaidh an CLI an mearachd sin mar a th' ann, agus molaidh e an luach a lughdachadh no coimhead ri `OrgAdmin`. Dìrich `RESET` gach ìre-chineil gus an t-uachd orgain eagraich a ghabhail a-rithist.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Thathar rolean air an stòradh ann an `SYS_META_ROLE` (clàr fiosaigeach 14), agus air an dealachadh a rèir eagraich; chan eil rolean leis an aon ainm ri fhaicinn ann an eagraichean eile. Tha `--conn-limit` agus uachdan fàgail fo chuingeachadh uachdan eagraich cuideachd.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Bidh `verify-sync` a' cur an gnìomh sreabhadh-earrann riaghlaidh a rèir `<pk>` (i.e. `WHERE (pk...) > (last_pk...)`), a' obraich a-mach gu sreathach, loidhne air loidhne, hash XOF deterministic 256-bit (`ihash`) le cuimhne O(1). Bidh e a' dèanamh coimeas àireamh loidhnichean agus luachan hash airson gach bloca; nuair a lorgar diofar a' chiad uair, cuiridh e a-mach an àireamh de loidhnichean dearbhte agus tillidh e code fualachd neo-nul. Bidh `--sslmode` / `--no-tls` air an cur an gnìomh air an dà cheann.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ceistean leugh-a-mhàin air `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` agus `pg_billing_usage_daily`. Nuair a tha am foirmseadh iomlan air `table`, tionndaidhidh `export` gu fèin-obrachail air ais gu CSV; cleachd `--format json` gus às-tharraing gu JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sgrùdaich, aon às dèidh a chèile: dreach PD, staid spàs-uchd API v2, àireamh nan Region, liosta nan Store (ma tha `slow_score` rim faighinn bho PD, sgrùdaich e cuideachd), agus ceanglaichean teacsa-soilleir agus freagairtean `SSLRequest` air port PostgreSQL. Ma thilleas sgrùdadh PD, TiKV (àireamh nan Region no staid nan Store) no PostgreSQL mar thilleadh, no ma tha an spàs-uchd a dhìth/no air a chur dheth, ma tha Store far-loidhne/no air a chur gu cladhach, no ma tha `slow_score` nas àirde na 1, cuiridh am prògram air ais còd-sgaoil nach eil neoni; ge-tà, thèid an t-às-tògachaidh iomlan a chruthachadh fhathast.

## Mìneachaidhean co-cheangailte ri TLS

- `disable`: cuir dìreach `StartupMessage` teacsa-soilleir.
- `allow`: cuir `StartupMessage` teacsa-soilleir an toiseach; ma dhiùltas an frithealaiche e (mar eisimpleir, le `28000`), ceangail a-rithist agus ùraich gu TLS tro `SSLRequest`. Co-ionann ri giùlan libpq.
- `prefer`: cuir `SSLRequest` an toiseach; ma ghabhas an frithealaiche ris, ùraich gu TLS; ma dhiùltas e no ma thilleas a' làmh-shàbhailteachd, tionndaidh air ais gu ceangal teacsa-soilleir.
- `require`: feumar TLS ùrachadh, ach cha dhearbhar e dearbhainnean (co-ionann ri semantachd libpq).
- `verify-ca`: dearbhaich an t-slabhraidh dhearbhannean, ach na dearbhaich ainm an t-òsta; `verify-full`: dearbhaich an dà chuid an t-slabhraidh dhearbhannean agus ainm an t-òsta. An toiseach, leugh na dearbhainnean-bunaiteach bho `SSL_CERT_FILE`; mura lorgar iad, feuch pacaidean dhearbhannean siostaim cumanta aon às dèidh a chèile (Debian, RHEL, Alpine agus slighean eile), agus mu dheireadh tionndaidh air ais gu pasgan `SSL_CERT_DIR`.

## Cuingealachdan aithnichte

- `repl slot-status` a' toirt a-mach an LSN tùsail ann an `pg_replication_slots`; feumar ceangal dìreach ri ùine ruith TiKV/CDC gus dàil ceann-ri-ceann eadar `pgoutput` agus `ResolvedTs` TiKV a thomhas, ach chan eil an CLI seo a' cruthachadh ceangal den t-seòrsa sin.
- `doctor` a' toirt aithris air PD, spàs-uchd, àireamh iomlan nan Region, slàinte nan Store (a' gabhail a-steach `slow_score` bho PD) agus ruigsinneachd port PG; feumar eadar-aghaidhean staitistigeil PD a bharrachd airson sgaoileadh Region aig ìre clàir agus lorgadh puingean teirmeach.

## Deuchainnean

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Leud còmhdach deuchainnean:

- Deasachadh `clap_args`, prìomhachas rèiteachaidh `serde_nt`, `--sslmode` / `--no-tls` agus foirmseadh targaid `role@org`.
- Gineadh SQL, deasachadh ùine, foirmseadh JSON/CSV agus loidsig roinneadh le has.
- Freagairtiche beag PG Wire stèidhichte air cluaiseachadair `pg/net`: taic airson teacsa-soilleir agus dearbhadh SCRAM-SHA-256, `shell -c`, `billing current`, dearbhadh troimh-chèile DDL `org create` agus troimh-chèile `42501`.
- `sslmode=allow` a' ceangal a-rithist agus a' ùrachadh gu TLS às dèidh dhiùltadh ceangal teacsa-soilleir air sgàth mhearachd `28000`; fiù's ma thachras mearachd `hash_page`, faodar an ceangal ath-chleachdadh.
- Samhlachadh puingean-crìochnachaidh PD agus PG gus dearbhadh, nuair a tha Store far-loidhne no ro-làmhach, nuair a tha àireamh nan Region a dhìth, no nuair a thèid TLS riatanach a dhiùltadh, an till `doctor` còd-sgaoil nach eil neoni.
