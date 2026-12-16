# anydb_pg_repl

standard PostgreSQL 19 आणि TiKV यांच्यामधील द्विदिशी logical replication.

बाहेरकडे जाणाऱ्या दिशेने TiKV CDC ला `pgoutput` v1–v4 मध्ये रूपांतर केते; अपरिवर्तित PostgreSQL 19 replica थेट `anydb` विरुद्ध `CREATE SUBSCRIPTION` चालवू शकते.

अंतर्गत दिशेने standard primary वापली जाते, बदललेली नसलेल्या TOAST columns जतन केल्या जातात, आणि outbound CDC वरून primary कडे writes परत जाणे टाळण्यासाठी प्रत्येक write वर tag लावले जाते.

## Outbound

`LsnTsoCodec` ही TiKV च्या commit timestamp ला तीन PostgreSQL positions मध्ये map करते:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

या mapping ने TSO च्या low 59 bits वर एक total order तयार होते. startup असताना `assert_commit_ts` window बाहेरील timestamps reject करते.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1` पेक्षा जास्त नसते; heartbeats replica पर्यंत पोहोचले नसलेल्या transactions च्या acknowledgment देत नाहीत.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, आणि `START_REPLICATION ... LOGICAL` हाताळते. `systemid` ला `hash64(pd_cluster_id, keyspace_id)` लावले जाते, PD ची ओळख बाहेर काढली जात नाही.

`START_REPLICATION` वरील `streaming`, `two_phase`, आणि `messages` options थेट `StreamSetup` आणि publish stream मध्ये carry over होतात. `streaming` साठी `proto_version` ≥ 2 आवश्यक आहे; `two_phase` साठी ≥ 3 आणि slot creation असताना `two_phase` active असणे आवश्यक आहे, अन्यथा protocol error परत येते.

Slot state `SYS_REPL_SLOT` मध्ये लिहिले जाते; lease epoch monotonically वाढत जाते. Acquisition, acknowledgment, आणि release सर्व पूर्वी वाचलेल्या row विरुद्ध compare-and-put writes आहेत, त्यामुळे दोन workers एकाच epoch साठी एकत्र जिंकू शकत नाहीत; stale worker ला `LeaseFenced` मिळते आणि तो आधीच acknowledged झालेल्या position वर overwrite करत नाही. प्रत्येक `StandbyStatusUpdate` PD `SetGCBarrier` वर `confirmed_commit_ts - 1` शी GC barrier install करते, जे keyspace-prefixed `anydb_ks{id}_slot_{id}` ने ओळखले जाते.

`SYS_REPL_SNAPSHOT` मध्ये `SNAPSHOT 'export' | 'use' | 'nothing'` ची cluster-level records साठवली जातात, जेणेकरून कोणत्याही core वरील `tablesync` worker त्याच `snapshot_ts` वाचायला शकतो. snapshot export करताना PD service safe point देखील register केले जाते, जेणेकरून सुरुवातीचे `COPY` पूर्ण होण्यापूर्वी GC ने ते reclaim करू शकत नाही.

## Frame

`ResolvedHeap` data streams ला `SYS_META_OBJ` / `SYS_DDL_JOB` events सह एक sequence मध्ये merge करते, जी `(commit_ts, start_ts)` नुसार sort केलेली असते.

- मोड A चो `TRUNCATE` त्याच्या स्वतःच्या commit timestamp वर `Truncate ('T')` उत्सर्जित करतो, statement च्या `CASCADE` आणि `RESTART IDENTITY` option बिट्ससह, निष्क्रिय पुरन्या scope नोंदवतो, आणि `old_scope_id` साठी deferred-deletion key दाबतो.
- विस्तार प्रकार (`i8..u128`, `vector`) त्यांच्या पहिल्या `Relation ('R')` पूर्वी `Type ('Y')` पाठवतात.
- `Relation` फक्त `0x01` प्राथमिक-कुलंक flag सेट करते; `NOT NULL` आणि default मूल्ये replica catalog कडून मिळतात.
- cold-miss `OldValue` चे शोध `commit_ts - 1` वर केला जातो; अजूनही आढळला नाही असेल, तर त्रुटी उभारीवली जाते—updates कधीही inserts म्हणून विचारात घेतले जात नाहीत.
- v4 abort रिकॉर्ड्स मध्ये `abort_lsn` / `abort_time` चे 24 bytes असतात.
- Transactions ओळद्वारे ओळ उत्सर्जित केल्या जातात; प्रेषण क्व ओळींमध्ये फ्लश होते, आणि एका stream कडे जास्तीत जास्त 64 MiB बफर असतो (`ReplConfig::max_buffer_len`).

## आगमन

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

`SslMode` ला `disable`, `allow`, `prefer`, `require`, `verify-ca`, आणि `verify-full` हे मूल्ये स्वीकारतात.

`PgReplSubscriber` क्रमशः `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, प्रारंभिक `COPY`, आणि `START_REPLICATION ... (origin 'none', proto_version '4')` चालवते. `applied_lsn` शेवटचे जतन केलेले commit स्थान देते, जे caller reconnect नंतर जतन करून `resume_from` ला पास करू शकतो.

`InboundState` मिळालेल्या messages ला `InboundSink` वर लागू करते. `Origin` सर्वात नवीन upstream source स्थान नोंदवतो आणि consumed केला जातो; `Message` अवस्था बदलत नाही तसे consumed केला जातो; `BeginPrepare` दोन-फेरी transaction उघडतो, आणि `Prepare` `InboundSink::prepare` ला वगारे करतो. `'u'` column सापडला तेव्हा, सध्याची ओळ आधी TiKV मधून वाचली जाते आणि मूळ मूल्य पुन्हा लिहिले जाते—हे कधीही `NULL` म्हणून लिहिले जात नाही.

persistence hook ला `session_replication_role = replica` देखील मिळते; engine प्रत्येक transaction ला `REPL_INBOUND_SOURCE = 1` ठोपवतो, जे outbound `filter_loop` शी मिळून द्विदशा zero-loop तयार करते.

## बॅकएंड सीमा

`ReplBackend` एकमेव storage contract आहे. deployment layer keyspace client, catalog cache, आणि PD client ने त्याची अंमलबजावणी करते; `pg/repl` `pg/server` च्या खाली असते आणि फक्त `pg/spi` वर अवलंबून राहते.

`PgReplService` हे `ReplHandlerSpi` अंमलबजावणी करते. जोडणी सर्व्हर बाजूने धरून ठेवली जाते, ज्यात PostgreSQL 19 `tablesync` आवश्यकतांनुसार SQL आणि प्रतिकृती कमांड्स मिसळून त्यांचा मार्ग निश्चित केला जातो.

## मर्यादा

- भौतिक प्रतिकृती कमांड्स (`BASE_BACKUP`, `UPLOAD_MANIFEST`) हे नाकारले जातात.
- `REPLICA IDENTITY NOTHING` असलेल्या मेजव्यांवर `DELETE` हे नाकारले जाते: `pgoutput` की टुपलपुरवठा करू शकत नाही.
- `prefer` हे आधी TLS प्रयत्न करते आणि फक्त सर्व्हरने अपग्रेड नाकारला असतानाच प्लेनटेक्स्टकडे परतते; `allow` हे आधी प्लेनटेक्स्ट प्रयत्न करते आणि सर्व्हरने प्लेनटेक्स्ट नाकारला असताना TLS ने पुन्हा प्रयत्न करते. प्रमाणीकरणातील अपयसांची पुनःप्रक्रिया केली जात नाही.
- इंजिन बॅकएंडपासून स्वतंत्र आहे; TiKV ऍडॅप्टरचे PostgreSQL 19 कंटेनरसह अंत-से-अंत परीक्षण हे डेप्लॉयमेंट आणि एकीकरण स्तराचे काम आहे.
