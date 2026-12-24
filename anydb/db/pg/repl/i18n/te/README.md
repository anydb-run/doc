# anydb_pg_repl

మానక PostgreSQL 19 మరియు TiKV మధ్య ద్విదిశాత్మక లాజికల్ రెప్లికేషన్.

బయటికి వెళ్లే దిశలో TiKV CDCను `pgoutput` v1–v4గా మార్చుతుంది; మార్పులు లేని PostgreSQL 19 స్టాండ్‌బై ఇన్‌స్టాన్స్‌లో `anydb`పై నేరుగా `CREATE SUBSCRIPTION` నిర్వహించవచ్చు.

లోపలికి వచ్చే దిశలో మానక ప్రధాన ఇన్‌స్టాన్స్‌ను వినియోగించి, మార్పులు లేని TOAST కాలమ్‌లను సంరక్షించి, ప్రతి రాతకు ట్యాగ్ జోడించి, బయటికి వెళ్లే CDC ఆ రాతను మళ్లీ ప్రధాన ఇన్‌స్టాన్స్‌కు తిరిగి పంపకుండా చేస్తుంది.

## బయటికి వెళ్లే దిశ

`LsnTsoCodec` ఒక TiKV కమిట్ టైమ్‌స్టాంప్‌ను మూడు PostgreSQL పొజిషన్‌లకు మ్యాప్ చేస్తుంది:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ఈ మ్యాపింగ్ TSO యొక్క తక్కువ 59 బిట్‌లపై పూర్తి క్రమాన్ని ఏర్పరుస్తుంది. ప్రారంభ సమయంలో `assert_commit_ts` ద్వారా విండో పరిధికి అందని టైమ్‌స్టాంప్‌లను తిరస్కరిస్తుంది.

`PrimaryKeepalive.wal_end` విలువ `(min_unflushed_commit_ts - 1) << 1`ను మించదు; అందువల్ల హార్ట్‌బీట్ ఇంకా స్టాండ్‌బై ఇన్‌స్టాన్స్‌కు చేరని ట్రాన్సాక్షన్‌లను ధ్రువీకరించదు.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` మరియు `START_REPLICATION ... LOGICAL` సందేశాలను నిర్వహిస్తుంది. `systemid` విలువగా `hash64(pd_cluster_id, keyspace_id)`ను తీసుకుంటుంది; PD గుర్తింపును బయటికి వెల్లడించదు.

`START_REPLICATION`లోని `streaming`, `two_phase` మరియు `messages` ఎంపికలు మార్పులు లేకుండా `StreamSetup`లోకి, అలాగే పబ్లిషింగ్ స్ట్రీమ్‌లోకి వెళ్తాయి. `streaming` కోసం `proto_version` కనీసం 2 కావాలి; `two_phase` కోసం కనీసం 3 కావాలి, అలాగే స్లాట్ సృష్టి సమయంలో `two_phase` సక్రియంగా ఉండాలి. లేకపోతే ప్రోటోకాల్ తప్పు తిరిగి వస్తుంది.

స్లాట్ స్థితిని `SYS_REPL_SLOT`లో సేవ్ చేస్తారు; లీజ్ epoch నిరంతరం పెరుగుతూ ఉంటుంది. పొందడం, ధ్రువీకరించడం మరియు విడుదల చేయడం అన్నీ చదివిన పంక్తిపై compare-and-put రాతలు. అందువల్ల రెండు workerలు ఒకే epochను ఒకేసారి గెలవలేవు; పాత workerకు `LeaseFenced` లభిస్తుంది, అది ధ్రువీకరించిన పొజిషన్‌ను మార్చదు. ప్రతి `StandbyStatusUpdate` సమయంలో `confirmed_commit_ts - 1`తో PD `SetGCBarrier`ను పిలిచి GC Barrierను ఏర్పరుస్తారు; దీని గుర్తింపు keyspace ప్రీఫిక్స్‌తో కూడిన `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` క్లస్టర్ స్థాయిలో `SNAPSHOT 'export' | 'use' | 'nothing'` రికార్డులను సేవ్ చేస్తుంది. ఏ కోర్‌లోనైనా ఉన్న `tablesync` workerకు ఒకే `snapshot_ts` చదవవచ్చు. స్నాప్‌షాట్‌ను ఎగుమతి చేసేటప్పుడు PD సర్వీస్ సేఫ్‌పాయింట్‌ను కూడా నమోదు చేస్తారు; తద్వారా ప్రాథమిక `COPY` పూర్తయ్యే ముందు అది GC ద్వారా తొలగిపోదు.

## ఫ్రేమ్‌లు

`ResolvedHeap` డేటా స్ట్రీమ్‌ను `SYS_META_OBJ` / `SYS_DDL_JOB` ఈవెంట్‌లతో `(commit_ts, start_ts)` ప్రకారం కలిపి ఒకే క్రమబద్ధ స్ట్రీమ్‌గా రూపొందిస్తుంది.

- విస్తరణ టైప్‌లు (`i8..u128`, `vector`) వాటిని సూచించే మొదటి `Relation ('R')`కు ముందుగా `Type ('Y')`ను పంపుతాయి.
- `Relation` కేవలం `0x01` ప్రైమరీ కీ ఫ్లాగ్‌ను మాత్రమే సెట్ చేస్తుంది; `NOT NULL` మరియు డిఫాల్ట్ విలువలను స్టాండ్‌బై ఇన్‌స్టాన్స్ డైరెక్టరీ అందిస్తుంది.
- కోల్డ్ మిస్‌లోని `OldValue`ను `commit_ts - 1`కు వెనక్కి వెళ్లి వెతుకుతారు; అప్పటికీ లభించకపోతే తప్పు ప్రకటిస్తారు. అప్‌డేట్‌ను ఎప్పుడూ ఇన్‌సర్ట్‌గా పరిగణించరు.
- v4 అబార్ట్ రికార్డులు 24 బైట్ల `abort_lsn` / `abort_time`ను కలిగి ఉంటాయి.
- ట్రాన్సాక్షన్‌లు పంక్తివారీగా ఉత్పత్తి అవుతాయి; ప్రతి పంక్తి మధ్య సెండింగ్ క్యూను ఖాళీ చేస్తారు. ఒకే స్ట్రీమ్‌లో గరిష్ఠంగా 64 MiB (`ReplConfig::max_buffer_len`) బఫర్ చేయవచ్చు.

## లోపలికి వచ్చే దిశ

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` మరియు `verify-full` ఎంపికలను స్వీకరిస్తుంది.

`PgReplSubscriber` క్రమంగా `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, ప్రాథమిక `COPY` మరియు `START_REPLICATION ... (origin 'none', proto_version '4')`లను నిర్వహిస్తుంది. `applied_lsn` చివరగా డిస్క్‌పై సేవ్ అయిన కమిట్ పొజిషన్‌ను ఇస్తుంది; కాల్ చేసేవారు దాన్ని స్థిరంగా సేవ్ చేసి, మళ్లీ కనెక్ట్ అయిన తర్వాత `resume_from`కు పంపవచ్చు.

`InboundState` స్వీకరించిన సందేశాలను `InboundSink`పై అనువర్తిస్తుంది. `Origin` తాజా అప్‌స్ట్రీమ్ మూల పొజిషన్‌ను నమోదు చేసి వినియోగిస్తుంది; `Message` వినియోగించబడుతుంది, కానీ స్థితిని మార్చదు. `BeginPrepare` రెండు-దశల ట్రాన్సాక్షన్‌ను ప్రారంభిస్తుంది; తర్వాత `Prepare`ను `InboundSink::prepare`కు అప్పగిస్తుంది. `'u'` కాలమ్ ఎదురైతే ముందుగా TiKVలోని ప్రస్తుత పంక్తిని చదివి, అసలు విలువను మళ్లీ రాస్తారు; అది ఎప్పుడూ `NULL`గా రాదు.

డిస్క్‌పై సేవ్ చేసే హుక్‌కు ఒకే సమయంలో `session_replication_role = replica` లభిస్తుంది. అప్పుడు ఇంజిన్ ప్రతి ట్రాన్సాక్షన్‌కు `REPL_INBOUND_SOURCE = 1` ట్యాగ్ జోడిస్తుంది; ఇది బయటికి వెళ్లే `filter_loop`తో కలిసి ద్విదిశాత్మక జీరో-లూప్‌ను ఏర్పరుస్తుంది.

## బ్యాకెండ్ సరిహద్దు

`ReplBackend` ఏకైక స్టోరేజ్ కాంట్రాక్ట్. డిప్లాయ్‌మెంట్ పొర దీనిని keyspace క్లయింట్, డైరెక్టరీ క్యాష్ మరియు PD క్లయింట్‌లతో అమలు చేస్తుంది; `pg/repl` అనేది `pg/server` కింద ఉంటుంది మరియు `pg/spi`పై మాత్రమే ఆధారపడుతుంది.

`PgReplService` `ReplHandlerSpi`ను అమలు చేస్తుంది. కనెక్షన్‌ను ఇంకా సర్వర్‌నే కలిగి ఉంటుంది; PostgreSQL 19 `tablesync` అవసరాల ప్రకారం SQL మరియు రెప్లికేషన్ నిర్దేశాలను కలపడం దాని బాధ్యత.

## పరిమితులు

- భౌతిక ప్రతికృతి నిర్దేశాలను (`BASE_BACKUP`, `UPLOAD_MANIFEST`) తిరస్కరించండి.
- `REPLICA IDENTITY NOTHING` కలిగిన పట్టికపై `DELETE` తిరస్కరించబడుతుంది: `pgoutput` కీ ట్యూపుల్‌ను ఇవ్వలేదు.
- `prefer` ముందుగా TLSను ఉపయోగిస్తుంది; సర్వర్ అప్‌గ్రేడ్‌ను తిరస్కరించినప్పుడు మాత్రమే ప్లెయిన్‌టెక్స్ట్‌కు తిరిగి మారుతుంది; `allow` ముందుగా ప్లెయిన్‌టెక్స్ట్‌ను ఉపయోగిస్తుంది; సర్వర్ ప్లెయిన్‌టెక్స్ట్‌ను తిరస్కరించినప్పుడు TLSతో పునఃప్రయత్నిస్తుంది. ధ్రువీకరణ విఫలమైతే పునఃప్రయత్నించదు.
- ఎంజిన్‌ను బ్యాకెండ్‌తో వేరు చేశారు; TiKV అడాప్టర్ మరియు PostgreSQL 19 కంటైనర్ల మధ్య ఎండ్-టు-ఎండ్ పరీక్షలు అమలు మరియు ఇంటిగ్రేషన్ పొరకు చెందినవి.
