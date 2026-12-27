# anydb_cli

`anydb` 's e an t-slighe a-steach aonaichte airson anydb air a' gharaide: tha e an dà chuid na neach-cleachdaidh eadar-ghnìomhach Rust lom airson PostgreSQL v3 agus na inneal obrachaidh airson buidhnean, stòran-dàta, dreuchdan, mac-samhlachadh agus billeadh. 'S e `anydb` ainm a' bhìona, 's e `anydb_cli` ainm a' chrate, agus thathas a' seachnadh eisimeileachd air `app/embed` a dh'aona ghnothaich gus an tèid a thogail aig an aon àm ris an einnsean freumhaichte.

Bidh an ìre pròtacail a' cleachdadh a-rithist gu dìreach cruth nam frèam agus còmhdhail TLS bho [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), a bharrachd air pasgan tòiseachaidh, SCRAM-SHA-256, agus còdachadh/dì-chòdachadh `RowDescription` agus `DataRow` bho [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Feartan

- Fo thìde-ruith `hio` aon-chridhe, bithear a' làimhseachadh gach ceangal agus crathadh-làimhe TLS air a' chridhe làithreach, agus chan eil staid air a cho-roinn eadar na snàithlean.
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

Faodar a ruith gu dìreach cuideachd:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Roghainnean Coitcheann

- `--host <HOST>`: seòladh PostgreSQL / anydbd, bunaiteach `127.0.0.1`
- `--port <PORT>`: am port, bunaiteach `5432`
- `--user <USER>`: an dreuchd clàraidh a-steach, faodar a sgrìobhadh mar `role@org`
- `--password <PASSWORD>`: am facal-faire; mura tèid a thoirt seachad, leughar `PGPASSWORD`
- `--database <DATABASE>`: an stòr-dàta targaid
- `--org <ORG>`: buidheann na seisean; tha prìomhachas aige thairis air a' bhuidheann ann an `role@org`
- `--keyspace-prefix <PREFIX>`: an ro-leasachan àite-iuchrach a tha co-roinnte leis na h-einnseanan uile, bunaiteach `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: èignich còmhdhail soilleir, le `sslmode` air a leigeil seachad
- `--format <FORMAT>`: `table`, `json`, `csv`; bunaiteach `table`
- `--config <PATH>`: leugh am faidhle rèiteachaidh `.nt`

Thèid `--keyspace-prefix` a chaidh a thoirt seachad gu soilleir a chur gu anydbd mar an argamaid tòiseachaidh `keyspace`.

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

Bidh e ag aithris an ro-leasachain àite-iuchrach a chaidh a rèiteachadh agus an einnsein a chaidh a thaghadh (`--engine`), agus nuair a bhios `pg` air a chomasachadh, nì e sgrùdadh air ceangal soilleir port PostgreSQL agus air freagairt `SSLRequest`. Nuair a bhios luach `--engine` mì-laghail, nuair a dh'fhàillicheas no a rachadh sgrùdadh PostgreSQL thairis air an ùine, no nuair a thathar ag iarraidh TLS ach a thèid a dhiùltadh, thèid còd fàgail neo-neoni a thilleadh; gheibhear toradh breithneachaidh slàn fhathast.

## Mìneachaidhean co-cheangailte ri TLS

- `disable`: cuir dìreach `StartupMessage` teacsa-soilleir.
- `allow`: cuir `StartupMessage` teacsa-soilleir an toiseach; ma dhiùltas an frithealaiche e (mar eisimpleir, le `28000`), ceangail a-rithist agus ùraich gu TLS tro `SSLRequest`. Co-ionann ri giùlan libpq.
- `prefer`: cuir `SSLRequest` an toiseach; ma ghabhas an frithealaiche ris, ùraich gu TLS; ma dhiùltas e no ma thilleas a' làmh-shàbhailteachd, tionndaidh air ais gu ceangal teacsa-soilleir.
- `require`: feumar TLS ùrachadh, ach cha dhearbhar e dearbhainnean (co-ionann ri semantachd libpq).
- `verify-ca`: dearbhaich an t-slabhraidh dhearbhannean, ach na dearbhaich ainm an t-òsta; `verify-full`: dearbhaich an dà chuid an t-slabhraidh dhearbhannean agus ainm an t-òsta. An toiseach, leugh na dearbhainnean-bunaiteach bho `SSL_CERT_FILE`; mura lorgar iad, feuch pacaidean dhearbhannean siostaim cumanta aon às dèidh a chèile (Debian, RHEL, Alpine agus slighean eile), agus mu dheireadh tionndaidh air ais gu pasgan `SSL_CERT_DIR`.

## Cuingealachdan aithnichte

- Bidh `repl slot-status` a' toirt a-mach an LSN amh bho `pg_replication_slots`; feumar dàil deireadh-gu-deireadh `pgoutput` agus ìre uisge na h-ath-riochdachaidh a cheasnachadh gu dìreach bho thìde-ruith ath-riochdachaidh an fhrithealaiche.
- Bidh `doctor` a' sgrùdadh ruigsinneachd nan nód, co-rèiteachadh TLS agus rèiteachadh suidsich an einnsein, ach chan eil e a' toirt seachad fiosrachadh mu sgaoileadh sgoltadh aig ìre clàr.

## Deuchainnean

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Leud còmhdach deuchainnean:

- Deasachadh `clap_args`, prìomhachas rèiteachaidh `serde_nt`, `--sslmode` / `--no-tls` agus foirmseadh targaid `role@org`.
- Gineadh SQL, deasachadh ùine, foirmseadh JSON/CSV agus loidsig roinneadh le has.
- Freagairtiche beag PG Wire stèidhichte air cluaiseachadair `pg/net`: taic airson teacsa-soilleir agus dearbhadh SCRAM-SHA-256, `shell -c`, `billing current`, dearbhadh troimh-chèile DDL `org create` agus troimh-chèile `42501`.
- `sslmode=allow` a' ceangal a-rithist agus a' ùrachadh gu TLS às dèidh dhiùltadh ceangal teacsa-soilleir air sgàth mhearachd `28000`; fiù's ma thachras mearachd `hash_page`, faodar an ceangal ath-chleachdadh.
- Samhlaich na h-àiteachan-deiridh PostgreSQL TCP agus `SSLRequest` gus dearbhadh a bheil `doctor` a' tilleadh còd fàgail neo-neoni nuair nach ruigear an port no nuair a thèid an TLS a thathar ag iarraidh a dhiùltadh.
