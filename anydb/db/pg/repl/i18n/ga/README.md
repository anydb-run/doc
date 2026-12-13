# anydb_pg_repl

Macasárthas loighciúil dhá-threo idir PostgreSQL 19 caighdeánach agus TiKV.

Sa treo amach, déantar TiKV CDC a thiontú go `pgoutput` v1–v4; is féidir le leithreas PostgreSQL 19 gan aon athrú `CREATE SUBSCRIPTION` a rith go díreach ar `anydb`.

Sa treo isteach, tógtaer ón bpríomhleithreas caighdeánach, coinnítear colúin TOAST nach athraíodh, agus cuirtear comhartha le gach scríbhneoireacht chun cosc a chur ar an CDC amach na scríbhneoireachtaí a bhuailt ar ais chuig an bpríomhleithreas.

## Treo Amach

Mapálann `LsnTsoCodec` stampáil ama comhlánaigh TiKV go trí shuíomh PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Cruthaíonn an mapáil seo ord iomlán ar na 59 n-bith is ísle den TSO. Ag tosú, dhiúltaíonn `assert_commit_ts` do stampálacha ama atá lasmuigh den fhuinneog.

Ní sháraíonn `PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1`; ní dheimhneoidh croíthea trasacú nach seoltar go fóill chuig an leithreas.

Déileálann `ReplHandlerSpi` le `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` agus `START_REPLICATION ... LOGICAL`. Glactar le `systemid` mar `hash64(pd_cluster_id, keyspace_id)`, gan aon aitheantóir PD a nochtadh.

Téann roghanna `streaming`, `two_phase` agus `messages` ó `START_REPLICATION` isteach in `StreamSetup` agus sa sruth foilsithe gan athrú. Éilíonn `streaming` go mbeadh `proto_version` ar a laghad 2, agus éilíonn `two_phase` ar a laghad 3 ina theannta sin go raibh `two_phase` cheadaite nuair a cruthaíodh an sliotán; ar an méid eile, seoltar earráid phrótacail.

Scríobhtar staid an tslíotáin go `SYS_REPL_SLOT`, agus méadaíonn epoch an chíos go monatónach. Is scríbhneoireachtaí compare-and-put ar an sraith a léitear iad an t-éileamh, an dearbhú agus an scaoileadh; ní féidir le dhá oibrí an t-epoch céanna a bhuachan ag an am céanna; faigheann an t-oibrí seana `LeaseFenced` agus ní shcriobhfaidh sé thar an suíomh a dheimhníodh. Le gach `StandbyStatusUpdate`, gairtear `SetGCBarrier` PD ag `confirmed_commit_ts - 1` chun bacaire GC a shuiteáil, a aithnítear mar `anydb_ks{id}_slot_{id}` le réimír keyspace.

Coinníonn `SYS_REPL_SNAPSHOT` taifid `SNAPSHOT 'export' | 'use' | 'nothing'` ar leibhéal an chnuais; is féidir le aon oibrí `tablesync` ar aon chroí an t-`snapshot_ts` céanna a léamh. Nuair a easpórtáiltear an snapshot, cláraítear freisin pointe sábháilte seirbhíse PD chun cosc a chur ar GC athchúrsáil sula gcríochnófar an `COPY` tosaigh.

## Fhrámaí

Chomhcheanglaíonn `ResolvedHeap` an sruth sonraí le himeachtaí `SYS_META_OBJ` / `SYS_DDL_JOB` ina n-ord amháin de réir `(commit_ts, start_ts)`.

- I mód A, seolann `TRUNCATE` `Truncate ('T')` ag a stampáil ama comhlánaigh féin, in aonaid roghanna `CASCADE` agus `RESTART IDENTITY` den abairt, cláraíonn an seanscóp a chuirtear as feidhm, agus mascáiltear na heochracha scrioite diuláithe don `old_scope_id`.
- Seolann cineálacha leathaithe (`i8..u128`, `vector`) `Type ('Y')` roimh an gcéad `Relation ('R')` a tagann i ndáil leo.
- Ní shocraíonn `Relation` ach an bratach phríomh-eochair `0x01`; soláthraíonn catalóg an leithreas `NOT NULL` agus luachanna réamhshocraithe.
- Déantar an `OldValue` (fionraíoch) a fhiosrú ar `commit_ts - 1`; mura bhfuil sé ann fós, éiríonn earráid — ní láimhseálfar nuashonrú riamh mar chur isteach.
- Iompraíonn taifid stop v4 24 bhite de `abort_lsn` / `abort_time`.
- Gintear trasacú ó shraith go sraith; glantar an scuab sheolta idir gach sraith, agus ní bhíonn níos mó ná 64 MiB i mbuffar ar aon tsruth amháin (`ReplConfig::max_buffer_len`).

## Treo Istigh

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

Glacann `SslMode` le `disable`, `allow`, `prefer`, `require`, `verify-ca` agus `verify-full`.

Riteann `PgReplSubscriber` `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, an `COPY` tosaigh agus `START_REPLICATION ... (origin 'none', proto_version '4')` as a chéile. Tugann `applied_lsn` an suíomh comhlánaigh deireanach a scríobhadh go harddhíske; is féidir leis an tairgtheoir é a phéimeatachú agus é a sheoladh chuig `resume_from` tar éis athcheangail.

Cuirtear na teachtaireachtaí a fhaightear ag `InboundState` i bhfeidhm ar `InboundSink`. Cláraíonn `Origin` an suíomh is déanaí ón bhfoinse uachtair agus íocann sé; íocann `Message` gan staid a athrú; osclaíonn `BeginPrepare` trasacú dhá chéim; seoltar `Prepare` ina dhiaidh sin chuig `InboundSink::prepare`. Nuair a dhítear colún `'u'`, léitear an tsraith reatha TiKV ar dtús agus scríobhtar an luach bunaidh ar ais; ní scríobhfar `NULL` riamh.

Faigheann an crocach scrioite go harddhíske `session_replication_role = replica` ag an am céanna; cuireann an t-inneall marc `REPL_INBOUND_SOURCE = 1` le gach trasacú, agus i gcomhar le `filter_loop` amach cruthaíonn sé ciorcal nialasach dhá-threo.

## Teorainn Chúlra

Is é `ReplBackend` an t-aon chonradh stórála. Oibríonn an leibhéal leaganachta é le cliant keyspace, leasclár taisce agus cliant PD; tá `pg/repl` faoi `pg/server` agus ní bhraitheann sé ach ar `pg/spi`.

Oibríonn `PgReplService` `ReplHandlerSpi`; coinníonn an leath freastalaí an nasc fós, agus déanann sé na horduithe SQL agus cóipeála a mheascadh agus a rúth de réir riachtanais `tablesync` PostgreSQL 19.

## Sriananna

- Diúltaítear do threoracha cóipeála fisiciúla (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Diúltaítear do `DELETE` ar thábla a bhfuil `REPLICA IDENTITY NOTHING` aige: ní féidir le `pgoutput` an tairisic eochrach a sholáthar.
- Baineann `prefer` úsáid as TLS ar dtús, agus ní fhilltear ar theachtaireacht ghlan ach amháin nuair a dhiúltaíonn an freastalaí don uasghrádú; baineann `allow` úsáid as teachtaireacht ghlan ar dtús, agus nuair a dhiúltaíonn an freastalaí don teachtaireacht ghlan, déantar iarracht arís le TLS. Ní dhéanfar ath-iarracht i gcás teip fíordheimhniú.
- Tá an t-inneall neamhspleách ón gcúlra; baineann tástálacha bhun-deireadh den uasmhéadaitheoir TiKV agus den choitir PostgreSQL 19 leis an sraith leaganais agus comhtháthaithe.
