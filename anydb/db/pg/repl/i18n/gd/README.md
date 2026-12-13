# anydb_pg_repl

Co-dhàrnaichte loidsigeach dà-shligheach eadar PostgreSQL 19 àbhaisteach agus TiKV.

Anns an t-slighe a-mach, tionndaidhear TiKV CDC gu `pgoutput` v1–v4; faodaidh còpan PostgreSQL 19 gun atharrachadh `CREATE SUBSCRIPTION` a chur an gnìomh gu dìreach air `anydb`.

Anns an t-slighe a-steach, cleachdar prìomh chlasaiche àbhaisteach; cumaidh e colbhan TOAST gun atharrachadh, agus cuiridh e comharra air gach sgrìobhadh gus casg a chur air an CDC a-mach an sgrìobhadh a chur air ais don phrìomh.

## A-mach

Bidh `LsnTsoCodec` a' mapadh stamp-tìm cur-a-steach TiKV gu trì suidheachaidhean PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Tha am mapadh seo a' cruthachadh òrdugh iomlan air na 59 bhìot ìosal den TSO. Nuair a thèid a chur air bhog, cleachdar `assert_commit_ts` gus stad a chur air stamp-tìm a tha taobh a-muigh na h-uinneige.

Chan eil `PrimaryKeepalive.wal_end` nas motha na `(min_unflushed_commit_ts - 1) << 1`; cha dhearbh na cridheachd transactaidhean nach deach a lìbhrigeadh don chòpan fhathast.

Bidh `ReplHandlerSpi` a' dèiligeadh ri `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` agus `START_REPLICATION ... LOGICAL`. Thèid `systemid` a thogail bho `hash64(pd_cluster_id, keyspace_id)` gun aon comharra PD a nochdadh.

Thèid roghainnean `streaming`, `two_phase` agus `messages` bho `START_REPLICATION` a chur dìreach gu `StreamSetup` agus don sruth foillseachaidh. Feumaidh `streaming` `proto_version` co-dhiù 2, agus feumaidh `two_phase` co-dhiù 3 agus `two_phase` a bhith air a chur air dòigh nuair a chaidh an slot a chruthachadh; air neo, thillear mearachd protacail.

Sgrìobhar staid an t-slot gu `SYS_REPL_SLOT`, agus bidh epoch a' cheannaird ag àrdachadh gu monotonach. Tha gach gnothach fhaighinn, dearbhadh agus leigeil ma sgaoil na sgrìobhadh compare-and-put air an loidhne a chaidh a leughadh; chan urrainn do dhà neach-obrach an dearbh epoch a bhuannachadh aig an aon àm. Gheibh an seann neach-obrach `LeaseFenced` agus cha chuireas e an suidheachadh dearbhte an àite. Air gach `StandbyStatusUpdate`, thèid `SetGCBarrier` PD a ghairm le `confirmed_commit_ts - 1` gus GC Barrier a stèidheachadh, le comharra `anydb_ks{id}_slot_{id}` aig a bheil ro-làimh-chlàr keyspace.

Bidh `SYS_REPL_SNAPSHOT` a' glèidheadh clàran `SNAPSHOT 'export' | 'use' | 'nothing'` aig ìre a' chruinneachaidh; faodaidh neach-obrach `tablesync` air gin de na cruan an dearbh `snapshot_ts` a leughadh. Nuair a thèid an snapshot a às-tharraing, thèid puing-sàbhailteachd seirbheis PD a chlàradh cuideachd gus casg a chur air a bhith air a ghlanadh le GC mus tèid an `COPY` tùsail a chrìochnachadh.

## Fhrèam

Bidh `ResolvedHeap` a' co-aonadh an t-sruth dàta agus tachartasan `SYS_META_OBJ` / `SYS_DDL_JOB` gu aon loidhne ann an òrdugh a rèir `(commit_ts, start_ts)`.

- Ann am modh A, cuiridh `TRUNCATE` a-mach `Truncate ('T')` aig an stamp-tìm cur-a-steach fhèin, còmhla ri bhìot roghainnean `CASCADE` agus `RESTART IDENTITY` na h-aghaidh; clàraichidh e na seann raointean a chaidh a chur à seirbheis agus cuiridh e bacadh air iuchraichean sguabadh-leathaile airson `old_scope_id`.
- Mus tèid `Relation ('R')` a' chiad fhear a tha a' toirt iomradh air, thèid `Type ('Y')` a chur airson seòrsaichean leudaichte (`i8..u128`, `vector`).
- Chan eil `Relation` a' suidheachadh ach comharra prìomh-iuchair `0x01`; thèid `NOT NULL` agus luachan bunaiteach a thoirt seachad le taigh-clas a' chòpan.
- Airson `OldValue` a tha a dhìth bho thùs, thèil ath-sgrùdadh aig `commit_ts - 1`; ma tha e fhathast a dhìth, thillear mearachd, agus cha tèil ùrachadh a làimhseachadh mar chur-a-steach gu bràth.
- Tha clàr stad v4 a' giùlan `abort_lsn` / `abort_time` 24 bhìot.
- Thèil transactaidhean a chruthachadh loidhne air loidhne, agus thèil an sgioba seolaidh a ghlanadh eadar gach loidhne; chan urrainn do aon sruth còrr is 64 MiB a chumail ann am bufer (`ReplConfig::max_buffer_len`).

## A-steach

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

Gabhaidh `SslMode` ri `disable`, `allow`, `prefer`, `require`, `verify-ca` agus `verify-full`.

Bidh `PgReplSubscriber` a' cur `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, an `COPY` tùsail agus `START_REPLICATION ... (origin 'none', proto_version '4')` an gnìomh ann an òrdugh. Tha `applied_lsn` a' toirt seachad an t-suidheachadh cur-a-steach mu dheireadh a chaidh a sgrìobhadh dha chlàr; faodaidh an neach-cleachdaidh a ghleidheadh agus a chur gu `resume_from` às dèidh ath-cheangail.

Bidh `InboundState` a' cur na teachdaireachdan a fhuair e an gnìomh air `InboundSink`. Glèidhidh `Origin` an suidheachadh tùsail as ùire agus cleachdaidh e e; thèil `Message` a chleachdadh gun an staid atharrachadh; fosglaidh `BeginPrepare` transactaidh dà-ìre, agus thèil `Prepare` a chur an uair sin gu `InboundSink::prepare`. Nuair a nochdas colbh `'u'`, thèil an loidhne làithreach ann an TiKV a leughadh an toiseach agus an luach tùsail a sgrìobhadh air ais; cha tèil `NULL` a sgrìobhadh gu bràth.

Nuair a gheibh an ceangal sgrìobhaidh-dhìsc `session_replication_role = replica` aig an aon àm, cuiridh an eintinn comharra `REPL_INBOUND_SOURCE = 1` air gach transactaidh, agus còmhla ri `filter_loop` a-mach cruthaichidh seo dà-shlighe gun lùb air ais.

## Crìochan cùil

Is e `ReplBackend` an aon chùmhnant stòraidh. Tha an sreath chur-chur ga choileanadh le teachdaiche keyspace, tasgadan taigh-clas agus teachdaiche PD; tha `pg/repl` fo `pg/server` agus chan eil e an urra ach ri `pg/spi`.

Tha `PgReplService` a' coileanadh `ReplHandlerSpi`; cumaidh an frithealaiche an ceangal fhathast agus, a rèir riatanasan `tablesync` PostgreSQL 19, bidh e a' measgachadh rianachd SQL agus òrdughan co-dhàrnaichte.

## Crìochan

- Thèid òrdughan dà-phlèidh corporra (`BASE_BACKUP`, `UPLOAD_MANIFEST`) a dhiùltadh.
- Thèid `DELETE` air clàran le `REPLICA IDENTITY NOTHING` a dhiùltadh: chan urrainn do `pgoutput` tuple iuchair a thoirt seachad.
- Bidh `prefer` a' tòiseachadh le TLS agus a' tilleadh gu teacsa-soilleir ma dhiùltas an frithealaiche an ùrachadh; bidh `allow` a' tòiseachadh le teacsa-soilleir agus a' feuchainn a-rithist le TLS ma dhiùltas an frithealaiche an teacsa-soilleir. Cha tèid feuchainn a-rithist ma dh'fhàilligeas an dearbhadh.
- Tha an t-innleachd air a dhealachadh bhon chùl-taice; tha deuchainnean ceann-ri-ceann airson adapter TiKV agus container PostgreSQL 19 a' buntainn ris an t-sreath stèidhachaidh is amalachaidh.
