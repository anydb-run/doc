# anydb_pg_repl

Uhariri wa kimantiki wa pande mbili kati ya PostgreSQL 19 ya kawaida na TiKV.

Mwelekeo wa kutoka hubadilisha TiKV CDC kuwa `pgoutput` v1–v4; nakala ya PostgreSQL 19 isiyobadilishwa inaweza kutekeleza moja kwa moja `CREATE SUBSCRIPTION` kwenye `anydb`.

Mwelekeo wa kuingia hutumia hifadhi kuu ya kawaida, hushikiliwa safu za TOAST zisizobadilika, na kila uandikishaji huwekewa alama ili kuzuia CDC ya kutoka kurudisha uandikishaji kwenye hifadhi kuu.

## Kutoka

`LsnTsoCodec` hurekebisha muhuri wa wakati wa kuthibitishwa wa TiKV kuwa nafasi tatu za PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Urekebishaji huu huunda mpangilio kamili kwenye biti 59 za chini za TSO. Wakati wa kuanzisha, `assert_commit_ts` hukaata milhuri ya wakati iliyozidi dirisha.

`PrimaryKeepalive.wal_end` haiizidi `(min_unflushed_commit_ts - 1) << 1`; vipigo vya moyo havuthibitishi maamuzi ambayo bado hayajafikishwa kwenye nakala.

`ReplHandlerSpi` hudhibiti `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` na `START_REPLICATION ... LOGICAL`. `systemid` huchukua `hash64(pd_cluster_id, keyspace_id)` na haifichui utambulisho wa PD.

Chaguo `streaming`, `two_phase` na `messages` za `START_REPLICATION` huingia kama zilivyo katika `StreamSetup` na mtiririko wa utoaji. `streaming` inahitaji `proto_version` angalau 2; `two_phase` inahitaji angalau 3 na `two_phase` iwe imewashwa wakati wa kuundwa kwa sloti, vinginevyo hitilafu ya itifaki hurejeshwa.

Hali ya sloti huandikwa kwenye `SYS_REPL_SLOT`, na epoch ya kukodi huongezeka kwa mpangilio. Kupata, kuthibitisha na kutoa kukodi kote ni uandikishaji wa compare-and-put kwenye safu zilizosomwa; wafanyakazi wawili hawawezi kushinda epoch ileile wakati mmoja. Mfanyakazi wa zamani atapata `LeaseFenced` na hatazidi nafasi iliyothibitishwa. Kila `StandbyStatusUpdate` huita `SetGCBarrier` ya PD kwa `confirmed_commit_ts - 1` ili kuweka GC Barrier, ikitambulishwa kama `anydb_ks{id}_slot_{id}` yenye kiambishi cha keyspace.

`SYS_REPL_SNAPSHOT` huhifadhi kwenye kiwango cha kundi rekodi za `SNAPSHOT 'export' | 'use' | 'nothing'`; `tablesync` worker yoyote kwenye kiini chochote inaweza kusoma `snapshot_ts` ileile. Wakati wa kutoa snapshot, sehemu salama ya huduma ya PD pia hujazwa ili kuzuia data kufutwa na GC kabla ya `COPY` ya awali kukamilika.

## Freme

`ResolvedHeap` huchanganya mtiririko wa data na matukio ya `SYS_META_OBJ` / `SYS_DDL_JOB` katika mpangilio mmoja kwa kutumia `(commit_ts, start_ts)`.

- `TRUNCATE` ya Modhi A hutuma `Truncate ('T')` kwenye muhuri wake mwenyewe wa kuthibitishwa, ikiwa na biti za chaguo za `CASCADE` na `RESTART IDENTITY` za amri hiyo; hurekodi minda ya zamani inayotolewa na kuzuia ufutaji uliochelewa wa ufunguo wa `old_scope_id`.
- Aina zilizopanuliwa (`i8..u128`, `vector`) hutuma `Type ('Y')` kabla ya `Relation ('R')` ya kwanza kuzitumia.
- `Relation` huweka tu bendera ya ufunguo mkuu ya `0x01`; `NOT NULL` na thamani za chaguo-mwamba hutolewa na katalogi ya nakala.
- `OldValue` isiyopatikana wakati wa kuanzisha huchunguzwa tena kwenye `commit_ts - 1`; ikiwa bado haipatikani, hitilafu hutozwa, na sasisho halitambuliwi kamwe kuwa uingizaji.
- Rekodi ya kukatizwa ya v4 hujibu `abort_lsn` / `abort_time` za baiti 24.
- Maamuzi hutolewa safu kwa safu; kila baada ya safu, folo ya utumaji hutolewa. Mtiririko mmoja unaweza kuhifadhi kadi kadi zaidi ya 64 MiB (`ReplConfig::max_buffer_len`).

## Kuingia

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

`SslMode` hukubali `disable`, `allow`, `prefer`, `require`, `verify-ca` na `verify-full`.

`PgReplSubscriber` hutekeleza kwa mfululizo `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` ya awali na `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` hutoa nafasi ya mwisho ya kuthibitishwa iliyowekwa kwenye diski; watoa huduma wanaweza kuifanya kudumu na kuipitisha kwenye `resume_from` baada ya kuunganisha tena.

`InboundState` hutekeleza ujumbe uliopokelewa kwenye `InboundSink`. `Origin` hurekodi na kutumia nafasi ya hivi karibuni ya chanzo cha juu; `Message` hutumiwa bila kubadilisha hali; `BeginPrepare` huanzisha muamala wa hatua mbili, kisha `Prepare` hupitishwa kwa `InboundSink::prepare`. Inapokutana na safu ya `'u'`, kwanza husoma safu ya sasa ya TiKV kisha hurudisha thamani ya awali; haiandiki kamwe `NULL`.

Ukanda wa kuandika kwenye diski pia unapokea `session_replication_role = replica`; injini huweka alama `REPL_INBOUND_SOURCE = 1` kwenye kila muamala, na pamoja na `filter_loop` ya kutoka huunda mzunguko wa pande mbili usioretusha.

## Mipaka ya nyuma

`ReplBackend` ndiyo mkataba pekee wa uhifadhi. Tabaka la uwekaji haliutekeleza kwa kutumia mteja wa keyspace, akiba ya katalogi na mteja wa PD; `pg/repl` iko chini ya `pg/server` na hutegemea tu `pg/spi`.

`PgReplService` haliutekeleza `ReplHandlerSpi`; kiungo bado hushikiliwa na seva, ambayo huunganisha na kuelekeza SQL pamoja na maagizo ya uhariri kwa mujibu ya mahitaji ya `tablesync` ya PostgreSQL 19.

## Vikomo

- Kataa amri za nakili ya kimwili (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` kwenye jedwali lenye `REPLICA IDENTITY NOTHING` litakataliwa: `pgoutput` haiwezi kutoa tupu ya ufunguo.
- `prefer` huanza kwa TLS, na hurudi kwenye uwazi tu ikiwa seva inakataa kuendeleza; `allow` huanza kwa uwazi, na ikiwa seva inakataa uwazi, hutumia TLS kajaribu tena. Kushindwa kwa uthibitishaji hakujaribiwa tena.
- Injini imetenganishwa na sehemu ya nyuma; jaribio la mwisho hadi mwisho la adapter ya TiKV pamoja na kontena ya PostgreSQL 19 linahusu tabaka la uwekaji na ujumuishaji.
