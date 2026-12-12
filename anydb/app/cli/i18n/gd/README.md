# anydb_cli

Is e prìomh-thadh a-steach aon-ghnèitheach loidhne-àithne airson anydb a th' ann an `anydb`: clìosant eadar-ghnìomhach PostgreSQL v3 ann an Rust fhillteach is inneal-obrachaidh aon-àite airson siannais, baistean, dreuchdan, reu-dhèanadh is cunntasan. 'S e `anydb` ainm a' bharainneach, 's e `anydb_cli` ainm a' chrate, chan eil e an urra gu mìneach ri `app/embed`, agus mar sin faodaidh e a bhith air a thogail gu co-roinn leis an einnsead chur-a-steach.

Tha an t-sreath-phròtogail a' caitheamh gu dìreach frèamadh is seachad TLS bho [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), is puga-tòiseachaidh, SCRAM-SHA-256, `RowDescription` is `DataRow` còd-ìonadh is fuasgladh bho [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Tha keyspace is seòlaidhean sgrùdadh-slàinte a' faighinn cothrom tro API HTTP PD v2, gun fheum air a' chli-ruith TiKV a thòiseachadh.

## Feartan

- Ruith `hio` aon-chern; tha ceangal, TLS is seòlaidhean HTTP PD uile a' cùrsadh air a' chearn làithreach, gun staid cho-roinn eadar freasgair.
- Tha `clap_args` a' dèanamh pàrsadh loidhne-àithne, a' taicearrachadh `--version` / `--help` fèin-ghluasadach; tha duilleag-chuideachaidh neo-eisimeileach aig gach fo-luchdadh.
- Luidheach `serde_nt` tuairgsean NestedText; tha prìomhachas stèidhichte: loidhne-àithne > caochladairean comharrach > `.nt` > luachan tùsail.
- Tha dearbhadh a' taicearrachadh teacsa soilleir, MD5 is SCRAM-SHA-256 (RFC 5802 / 7677).
- Tha `--sslmode disable|allow|prefer|require|verify-ca|verify-full` is `--no-tls` a' smachd a chur air dìon seachaid; tha prìomhachas as àirde aig `--no-tls`.
- Thèid toraidhean a chur a-mach gu aon-ghnèitheach mar thàblaichean co-thaobhach, CSV no JSON; ann an JSON, ghleidheadh slàn, gluaisadairean is luachan Booleach an seòrsa tùsail, agus thèid na h-uthra eile a chur a-mach mar sheangan.
- Nuair a thilleas an seirbheiseadair `42501`, thèid a' phròiseas a dhaingheadh le còd neo-nul agus sgrìobhadh HINT gnìomhaichte.

## Togail is ruith

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Faodaidh cuideachd a ruith gu dìreach:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Roghainnean iomlan

| Roghainn | Mìneachadh |
| --- | --- |
| `--host <HOST>` | Seòladh PostgreSQL / anydbd, àbhaisteach `127.0.0.1` |
| `--port <PORT>` | Port, àbhaisteach `5432` |
| `--user <USER>` | Dreuchd loga a-steach, faodaidh a sgrìobhadh mar `role@tenant` |
| `--password <PASSWORD>` | Faclair-fhrithe; ma cha chur thu seachad, leugh `PGPASSWORD` |
| `--database <DATABASE>` | Baste targaid |
| `--tenant <TENANT>` | Siannas seisein; toir prìomhachas os cionn a' shiannais ann an `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Ro-rèir keyspace API v2, àbhaisteach `anydb` |
| `--pd <PD>` | Seòladh HTTP PD, àbhaisteach `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Fòrsaich teacsa soilleir, dhèan a seach `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, àbhaisteach `table` |
| `--config <PATH>` | Luidh faile tuairgse `.nt` |

Thèid `--keyspace-prefix` a chur seachad gu mìneach a chur a-steach mar pharamadair tòiseachaidh `keyspace` gu anydbd, agus cuideachd a seirbheis do `keyspace` / `doctor` fo-luchdadh a ghairm API PD v2.

Tha stòr-lùith loga a-steach a' coinneachadh ri `pg/server`:

1. Thèid `--tenant` a ghleidheadh tro pharamadair tòiseachaidh `tenant` is `options=-c tenant=...`.
2. Thèid `--user role@tenant` ainm-dreuchd choimeasgach a chur gu dìreach don seirbheiseadair airson fhuasgladh.
3. Bidh TLS SNI a' cleachdadh `--host`; nuair a thathar a' còmhdach teistasan a rèir cunbhalachd `<tenant>.domain`, ghabhaidh an seirbheiseadair an siannas bhon label as tràinne.

## Failean tuairgse

Eisimpleir tuairgse NestedText:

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

Tha `default_tenant_timeout` a' seirbheis mar dhì-earrann `statement_timeout` a-mhàin nuair nach eil paramadair ùine-ro air a cur seachad gu mìneach ann an `tenant create` / `tenant set-timeout`. Chan cuir an CLI meadhanachd chruaidh iomlan air tìr; 's e an luach neo-nul as lugha eadar na ceithir sgeilean — siannas, baste, dreuchd is seisein — an t-sìneadh deireannach.

## Fo-luchdaig

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Faodaidh `-c` a bhith air a dhùblachadh. Ann am moda eadar-ghnìomhach, thèid dearbhaigeadh a chrìochachadh le `;`, agus `\q`, `quit`, `exit` a dhaingheadh. Thèid `RowDescription` is `DataRow` a phàrsadh gu dìreach leis an t-sreath-phròtogail; bidh moda-taiblis a' cruinneachadh sreathan gus fad nan colbhanan a rionnag; tha CSV / JSON air an taicearrachadh cuideachd.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Tha `load` a' luidh a-mhàin gu àbhaisteach; nuair a tha e a dhìth, cuir `--auto-create` gus dol tro `POST /pd/api/v2/keyspaces`. Thilleas `state` còd-sgreadh neo-nul nuair nach e `ENABLED` a th' anns an t-staid.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

Dhèanas `tenant use` `SET anydb.tenant` anns an t-seisein làithreach; chan eil e air a chumail às deidh don phròiseas a dhaingheadh. Airson seòlaidhean an dèidh sin, cuir `--tenant acme` gu mìneach.

Tha paramadairean ùine-ro a' taicearrachadh ro-sheudan `ms`, `s`, `m`, `h`, `d`, a' dèanamh `CREATE TENANT ... WITH (...)` no `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Nuair a thèid `SET` thar cinn a' sheannais làithreach no cinn a-staigh a' sheannais air a shuidheachadh gu `0`, thilleas an seirbheiseadair `42501`; thaisbeanas an CLI e mar a th' ann agus bidh e a' comhairleachadh an luach a lughdachadh no `TenantAdmin` a choineachadh. Leigheas `RESET` ris an t-sreath-sìos a bhith a' leantainn cinn a' sheannais a-rithist.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Tha dreuchdan air an sàbhaladh ann an `SYS_META_ROLE` (taiblis fhiosaigeach 14), air an sgaradh a rèir siannais; chan eil dreuchdan den ainm a' nochdadh ann an siannais eile. Tha `--conn-limit` is cinn ùine-ro air am bind cuideachd le cinn a' sheannais.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Tha `verify-sync` a' dèanamh pàiginachadh keyset a rèir `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), a' obrachadh a-mach gu sruthach, loidhne air loidhne, haiseach XOF cinnteach 256-bit (`ihash`), le cleachdadh cuimhne O(1). Ann an gach bloc, coimeasaidh e àireamh nan loidhnichean agus an t-aiseach; aig a' chiad eadar-dhealachadh, cuiridh e a-mach àireamh nan loidhnichean air an dearbhadh agus tilleadh le còd tasgaidh nas àirde na neoni. Bheir `--sslmode` / `--no-tls` buaidh air an dà cheann aig an aon àm.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ceistean leughan-a-mhàin air `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` agus `pg_billing_usage_daily`. Nuair a tha an fhoirmat cruinneil air `table`, atharraichidh `export` gu CSV gu fèin-obrachail; faodar `--format json` a chleachdadh airson JSON a às-mhalairt.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Nì e sgrùdadh ann an òrdugh air tionndadh PD, staid keyspace API v2, àireamh nan Region, liosta nan Store (a' gabhail a-steach `slow_score`, ma bheir PD e seachad), agus ceangal teacsa-soilleir agus freagairt `SSLRequest` aig port PostgreSQL. Ma theid sgrùdadh PD, TiKV (àireamh nan Region no staid Store) no PostgreSQL a dhùnadh, no ma tha an keyspace a dhìth, neo-ghnìomhach, an Store far-loidhne, air a chur a-steach mar thomba, no ma tha `slow_score` nas àirde na 1, tilleadh le còd tasgaidh nas àirde na neoni; ge-tà, thèid làn thoradh an t-sgrùdaidh a chur a-mach.

## Mìneachadh TLS

- `disable`: Cuir `StartupMessage` teacsa-soilleir a-mach a-mhàin.
- `allow`: Cuir `StartupMessage` teacsa-soilleir a-mach an toiseach; ma dhiùltas an frithealaiche (mar eisimpleir le `28000`), ceangail a-rithist agus ùraich gu TLS tro `SSLRequest`. Co-ionann ri libpq.
- `prefer`: Cuir `SSLRequest` a-mach an toiseach; ma ghabhas an frithealaiche ris, ùraich gu TLS, agus ma dhiùltas e no ma theid an làmh-shàbhailteachd a dhùnadh, tilleadh gu teacsa-soilleir.
- `require`: Feumar TLS ùrachadh, ach cha tèid an teisteanas a dhearbhadh (co-ionann ri semantach libpq).
- `verify-ca`: Dearbh an t-sreath teisteanais ach chan eil ainm-òsta; `verify-full`: Dearbh an t-sreath teisteanais agus an t-ainm-òsta còmhla. Thèid an teisteanas-òigh a leughadh bho `SSL_CERT_FILE` an toiseach; mura h-obraich sin, thèid bundlean siostaim cumanta (sligean Debian, RHEL, Alpine, msaa.) a sgrùdadh an dèidh a chèile, agus mu dheireadh thèid tilleadh gu pasgan `SSL_CERT_DIR`.

## Crìochan aithnichte

- Tha `repl slot-status` a' cur a-mach LSN tùsail `pg_replication_slots`; airson dàil ceann-ri-ceann `pgoutput` agus `ResolvedTs` TiKV, feumar ceangal dìreach a dhèanamh ri TiKV/CDC runtime, ach chan eil an CLI seo a' cruthachadh a leithid de cheangal.
- Tha `doctor` a' toirt seachad fiosrachadh air PD, keyspace, àireamh iomlan nan Region, slàinte nan Store (a' gabhail a-steach `slow_score` a bheir PD seachad) agus ruigsinneachd port PG; airson sgaoileadh Region agus puingean teirmeach gach clàr, tha eòlaichean staitistigeil PD a bharrachd a dhìth.

## Deuchainn

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Còmhdach deuchainn:

- Parseadh `clap_args`, prìomhachas rèiteachaidh `serde_nt`, `--sslmode` / `--no-tls` agus foirmheadadh targaid `role@tenant`.
- Gineadh SQL, parseadh ùine, foirmheadadh JSON/CSV agus loidsig blocaich an haiseach.
- Freagairtear beag mock PG Wire a chaidh a thogail le èistear `pg/net`: dearbhadh cleartext agus SCRAM-SHA-256, `shell -c`, `billing current`, dearbhadh dìreach air DDL `tenant create`, agus passthrough `42501`.
- Tha `sslmode=allow` a' ceangal a-rithist agus a' ùrachadh gu TLS an dèidh dha teacsa-soilleir a bhith air a dhiùltadh le `28000`; ma thachras mearachd ann an `hash_page`, faodar an ceangal ath-chleachdadh fhathast.
- Simulaidh e crìochan PD agus PG gus dearbhadh, nuair a tha Store far-loidhne no fo uallach àrd, àireamh Region a dhìth, no TLS riatanach air a dhiùltadh, gun till `doctor` le còd tasgaidh nas àirde na neoni.
