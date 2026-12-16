# anydb_cli

Tha `anydb` na phuing-iontrigidh aon-ghnìomhach aig ìre na loidhne-àithne airson anydb: ’s e an dà chuid cliant eadar-ghnìomhach ann an Rust glan airson PostgreSQL v3 agus inneal obrachaidh aon-stad airson eagrachaidhean, stòran-dàta, dreuchdan, ath-riochdachadh agus cunntachadh. ’S e `anydb` an t-ainm a tha air a’ bhinnear, ’s e `anydb_cli` an t-ainm a tha air a’ chrate, agus tha e a’ seachnadh gu sònraichte a bhith an urra ri `app/embed` gus am faodar a thogail aig an aon àm ris an einnsean ion-adhmaidte.

Tha an t-sreath phròtacail a’ ath-chleachdadh gu dìreach an fhrèamadh agus an còmhdhail TLS bho [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), agus pacaidean tòiseachaidh, SCRAM-SHA-256, `RowDescription` agus an còdachadh/dì-chòdachadh `DataRow` bho [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Thèid àithnean iomlanachaidh-ìre agus sgrùdaidhean slàinte a chiadachadh tro API HTTP v2 PD, agus chan eil feum air àrd-ùrlar neach-cleachdaidh TiKV a thòiseachadh.

## Feartan

- Air àrd-ùrlar `hio` aon-chridhe, thèid ceanglaichean, TLS agus iarrtasan PD HTTP uile a làimhseachadh air a’ chridhe làithreach, gun staid cho-roinnte eadar snàithleanan.
- Tha `clap_args` a’ sgaradh na loidhne-àithne agus a’ toirt taic do `--version` / `--help` fèin-ghnìomhach; tha duilleag-chuideachaidh shònraichte aig gach fo-àithne.
- Tha `serde_nt` a’ leughadh rèiteachaidh NestedText; tha an t-òrdugh-ùghdarrasachd stèidhichte mar: loidhne-àithne > caochladairean àrainneachd > `.nt` > luachan bunaiteach.
- Tha an dearbhadh a’ toirt taic do theacsa shoilleir, MD5 agus SCRAM-SHA-256 (RFC 5802 / 7677).
- Tha `--sslmode disable|allow|prefer|require|verify-ca|verify-full` agus `--no-tls` a’ smachdachadh tèarainteachd na còmhdhail; tha ball-chluich as àirde aig `--no-tls`.
- Thèid toraidhean a chur a-mach gu cothromach mar chlàran cothromach, CSV no JSON; ann an JSON, cumaidh slàn-àireamhan, àireamhan deàrrsach agus luachan Boole an seòrsa tùsail aca, ach thèid a h-uile luach eile a chur a-mach mar shreathan.
- Nuair a thilleas an frithealaiche `42501`, thèid am pròiseas a dhùnadh le còd nach eil neoni agus thèid HINT so-ghnìomhach a chlò-bhualadh.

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

| Roghainn | Tuairisgeul |
| --- | --- |
| `--host <HOST>` | Seòladh PostgreSQL / anydbd, `127.0.0.1` mar bhunait |
| `--port <PORT>` | Port, `5432` mar bhunait
| `--user <USER>` | Dreuchd-loga-steach, a ghabhas sgrìobhadh mar `role@org` |
| `--password <PASSWORD>` | Facal-faire; ma nach tèid a thoirt seachad, leughaidh e `PGPASSWORD` |
| `--database <DATABASE>` | Stòr-dàta targaid |
| `--org <ORG>` | Org seisein; bheir e buairr air an org ann an `role@org` |
| `--keyspace-prefix <PREFIX>` | Ro-ràdh keyspace API v2, `anydb` mar dhìreach |
| `--pd <PD>` | Seòladh HTTP PD, `127.0.0.1:2379` mar dhìreach |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Feachd teacsa shoilleir, a' seachnadh `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; `table` mar àbhaist |
| `--config <PATH>` | A' leughadh faidhle rèiteachaidh `.nt` |

Thèid `--keyspace-prefix` a chuirear a-steach gu soilleir a chur gu anydbd mar pharamadair tòiseachaidh `keyspace`, agus thèid a chleachdadh aig an aon àm leis na fo-àithnean `keyspace` / `doctor` gus cothrom fhaighinn air PD API v2.

Tha ruidheag logadh a-steach a' leantainn `pg/server`:

1. Thathar a' cur `--org` tron pharamadair tòiseachaidh `org` agus `options=-c org=...`.
2. Tha `--user role@org` a' cur an t-ainm co-mheasgaichte na dreuchd gu dìreach chun an frithealaiche airson a sholbhachadh.
3. Tha TLS SNI a' cleachdadh `--host`; nuair a chuireas teisteanas an co-chòrdadh `<org>.domain` an aghaidh, bidh am frithealaiche a' dèanamh cinne an org bho leubail as fhaisge air an taobh chlì.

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

Tha `default_org_timeout` na roghainn-taice airson `statement_timeout` dìreach nuair nach eil paramadairean ùine-sgaoilidh air an ainmeachadh gu soilleir ann an `org create` / `org set-timeout`. Chan eil an CLI a' cur crìoch chruaidh chumhachdach; 's e an luach as lugha nach eil neoni thar nan sreathan org, stòr-dàta, dreuchd agus seisean an crìoch a tha a' buntainn.

## Fo-àithnean

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Faodar `-c` a chleachdadh iomadh turas. Ann am modh eadar-ghnìomhach, crìochnaichear iarrtasan le `;`, agus crìochnaicheas `\q`, `quit`, no `exit` an seisean. Bidh an t-sreath-phròtacail a' sgrìobhadh `RowDescription` agus `DataRow` gu dìreach; ann am modh clàir, cruinnichear sreathan gus leudan nan colbh obrachadh a-mach; tha CSV / JSON air an taic cuideachd.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Mar roghainn àbhaisteach, nì `load` luchdachadh a-mhàin; mura h-eil an keyspace ann, cuir `--auto-create` ris gus iarrtas `POST /pd/api/v2/keyspaces` a chur. Nuair nach eil an staid `ENABLED`, thilleidh `state` còd-èigheachd nach eil neoni.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Nì `org use` `SET anydb.org` san t-seisean làithreach agus cha mhair e às dèidh don phròiseas crìochnachadh; bu chòir do chumhachdan às dèidh sin `--org acme` a chur a-steach gu soilleir.

Tha paramadairean ùine-riochdachaidh a' toirt taic do na sufixean `ms`, `s`, `m`, `h`, agus `d`, agus a' gineadh `CREATE ORG ... WITH (...)` no `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Nuair a dh'fhaighear `SET` thairis air crìoch reic an org aig an àm, no a sheadas e crìoch taobh a-staigh an org gu `0`, tillidh an frithealaiche `42501`; seallaidh an CLI e mar a tha e agus molaidh e an luach a lùghdachadh no conaltradh a dhèanamh ri `OrgAdmin`. Nuair a chleachdar `RESET`, gheibh an sreath chlann a-rithist crìoch reic an org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Tha na dreuchdan air an stòradh ann an `SYS_META_ROLE` (clàr corporra 14) agus tha iad air an sgaradh a rèir org; chan fhaicear dreuchd leis an ainm an aon rud ann an orga-nach eile. Tha `--conn-limit` agus na crìochan ùine-riochdachaidh cuideachd air an cuingealachadh le uachdar an org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Nì `verify-sync` pàigheadh le pàigheadh tro `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), agus bidh e a' coimpiutadh sruth de dh'fhàinneach XOF cinnteach 256-bit (`ihash`) sreath air sreath le cuimhne O(1). Coimeasaidh gach bloc àireamh nan sreathan agus an fhàinneach; aig a' chiad eas-aonta, seallaidh e àireamh nan sreathan a chaidh a dhearbhadh agus tilleadh le còd-earrann nach eil neoni. Tha `--sslmode` / `--no-tls` a' buntainn ris an dà cheann aig an aon àm.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ceistean dì-luchdachaidh an aghaidh `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, agus `pg_billing_usage_daily`. Nuair a tha an cruth cruinneil `table`, tionndaidhidh `export` gu CSV gu fèin-obrachail; cleachd `--format json` gus a dh'às-mhalairt mar JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Tha e a' sgrùdadh ann an òrdugh dreach PD, staid keyspace API v2, àireamh nan Roinnean, liosta nan Stòran (a' gabhail a-steach `slow_score` ma bheir PD e seachad), agus ceangal teacsa-soilleir còmhla ri freagairt `SSLRequest` air port PostgreSQL. Thèid còd-fhualaidh neo-neoni a thilleadh nuair a dh'fhailligeas sgrùdaidhean PD, TiKV (àireamh nan Roinnean no staid nan Stòran), no PostgreSQL; no nuair a tha keyspace a dhìth no air a chur dheth, ma tha Stòr far-loidhne no air a chomharrachadh mar mhàrlach, no ma tha `slow_score` nas àirde na 1; thèid an toradh sgrùdaidh iomalan fhathast

## Notaichean TLS

- `disable`: Cuiridh e a-mach `StartupMessage` teacsa-shoilleir a-mhàin.
- `allow`: Cuiridh e a-mach `StartupMessage` teacsa-shoilleir an toiseach; ma dh'fhàgas am frithealaiche e (m.e., `28000`), ceanglaichidh e a-rithist agus àirdeichidh e gu TLS tro `SSLRequest`. Co-chòrdail ri libpq.
- `prefer`: Cuiridh e a-mach `SSLRequest` an toiseach; àirdeichidh e gu TLS ma ghabhas am frithealaiche ris, agus tillidh e gu teacsa-shoilleir ma dh'fhàgas e no ma dh'fhàilligicheas an làmh-làimhseachadh.
- `require`: Tha àrdachadh TLS riatanach, ach chan eil an deuchainn air a dhearbhadh (co-chòrdail ri seantamaig libpq).
- `verify-ca`: Dearbhaichidh e slabhraidh an deuchainn ach chan e an t-ainm-àrainn; `verify-full`: dearbhaichidh e an dà chuid an t-slabhraidh agus an t-ainm-àrainn. Leughar an deuchainn freumh bho `SSL_CERT_FILE` an toiseach; ma chan eil, sgrùdaichear na bunn-buidhnean siostaim cumanta (Debian, RHEL, Alpine, agus slighean eile) ann an òrdugh, le tilleadh deireannach chun an taichead `SSL_CERT_DIR`.

## Cuingealachaidhean aithnichte

- `repl slot-status` a' toirt a-mach an LSN amh bho `pg_replication_slots`; feumaidh dàil ceann gu ceann airson `pgoutput` agus `ResolvedTs` TiKV ceangal dìreach ris an t-siostam obrach TiKV/CDC, nach eil an CLI seo a' stèidheachadh.
- `doctor` a' tuairmseachadh PD, keyspace, àireamh iomlan nan Roinnean, slàinte na Stòir (a' gabhail a-steach `slow_score` a chur seachad le PD), agus ruigsinneachd port PG; feumaidh sgaoileadh Roinnean airson gach clàr agus lorgadh puingean teth eadar-aghaidhean staitistigs PD a bharrachd.

## Deuchainnean

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Còmhdach deuchainn:

- Parseadh `clap_args`, prìomhachas rèiteachaidh `serde_nt`, `--sslmode` / `--no-tls`, agus cruthachadh targaid `role@org`.
- Gineadh SQL, parseadh fad, cruthachadh JSON/CSV, agus loidsic roinneadh hash.
- Freagairteair mock aotrom PG Wire air a thogail air èisteachd `pg/net`: dearbhadh teacsa-shoilleir agus SCRAM-SHA-256, `shell -c`, `billing current`, dearbhadh DDL tro-sgaoil `org create`, agus tro-sgaoil `42501`.
- `sslmode=allow` a' ceangal a-rithist agus ag àrdachadh gu TLS às deidh teacsa-shoilleir a dhiùltadh le `28000`; fuirichidh an ceangal ri ath-chleachdadh às deidh mhearachd `hash_page`.
- Simulaicheas ceanglaichean PD is PG gus dearbhadh gun till `doctor` còd crìochnachaidh nach eil nollasach nuair a tha Store far-loidhne no ro-shàthach, gu bheil àireamh nan Roinn a dhìth, no gu bheil TLS riatanach air a dhiùrtaich.
