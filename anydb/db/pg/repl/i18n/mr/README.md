# anydb_pg_repl

प्रमाणित PostgreSQL 19 आणि TiKV यांच्यामधील द्विदिशीय लॉजिकल प्रतिकृतीकरण.

बाहेरकी दिशेने TiKV CDC ला `pgoutput` v1–v4 मध्ये रूपांतरित केले जाते; बदल न केलेला PostgreSQL 19 रिप्लिका सिस्टीम `anydb` वर थेट `CREATE SUBSCRIPTION` चालवू शकते.

आतची दिशेने प्रमाणित प्रामरी सिस्टीमचा उपभोग घेतला जातो, बदल न झालेल्या TOAST कॉलम्स जतन केल्या जातात, आणि प्रत्येक लेखनाला टॅग लावले जाते, ज्यामुळे बाहेरकी CDC लेखन प्रामरीकडे परत ढकळू शकत नाही.

## बाहेरकी

`LsnTsoCodec` हे एक TiKV कमिट टाइम्स्टॅम्प तीन PostgreSQL स्थितींमध्ये मानचित्रित करते:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

हे मानचित्र TSO च्या कमी 59 बिट्सवर पूर्ण क्रम रचते. सुरूवातीला `assert_commit_ts` च्या मदतीने खिडकीबाहेरच्या टाइम्स्टॅम्प नाकारले जातात.

`PrimaryKeepalive.wal_end` हे `(min_unflushed_commit_ts - 1) << 1` पेक्षा जास्त नसते; हार्टबीट अजून रिप्लिककडे पोहोचलेले नसलेले व्यवहार निश्चित करत नाही.

`ReplHandlerSpi` हे `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` आणि `START_REPLICATION ... LOGICAL` हाताळते. `systemid` हे `hash64(pd_cluster_id, keyspace_id)` घेते, PD ओळख बाहेर पुरा करत नाही.

`START_REPLICATION` चे `streaming`, `two_phase` आणि `messages` पर्याय उघड्या रूपात `StreamSetup` आणि प्रकाशन प्रवाहात जातात. `streaming` साठी `proto_version` कमीत कमी 2 आवश्यक आहे, `two_phase` साठी कमीत कमी 3 आणि स्लॉट तयारीच्या वेळी `two_phase` सुरू असणे आवश्यक आहे, अन्यथा प्रोटोकॉल त्रुटी परतते.

स्लॉट स्थिती `SYS_REPL_SLOT` मध्ये लिहिली जाते, लीज epoch एकदिशीय वाढते. प्राप्त करणे, निश्चित करणे आणि मुक्त करणे ही सर्व वाचलेल्या ओळीवर compare-and-put लेखन आहेत; दोन वर्कर एकाच epoch वर एकत्र जिंकू शकत नाहीत. जुना वर्कर `LeaseFenced` मिळवतो आणि निश्चित केलेली स्थिती ओव्हरराइट करत नाही. प्रत्येक `StandbyStatusUpdate` `confirmed_commit_ts - 1` ने PD `SetGCBarrier` सुरू करून GC Barrier स्थापित करते; ओळख keyspace पुरावा असलेली `anydb_ks{id}_slot_{id}` असते.

`SYS_REPL_SNAPSHOT` क्लस्टर स्तरावर `SNAPSHOT 'export' | 'use' | 'nothing'` नोंद जतन करते; कोणत्याही कोअरवरील `tablesync` वर्कर त्याच `snapshot_ts` वाचू शकते. स्नॅपशॉट निर्याद करताना PD सेवा सुरक्षा बिंदू नोंदवला जातो, ज्यामुळे सुरुवातीची `COPY` पूर्ण होण्यापूर्वी GC ने त्याला उकाढण्याची शक्यता टाळली जाते.

## फ्रेम्स

`ResolvedHeap` हे डेटा प्रवाह आणि `SYS_META_OBJ` / `SYS_DDL_JOB` घटना `(commit_ts, start_ts)` नुसार एका क्रमात एकत्रित करते.

- मोड A मधील `TRUNCATE` त्याच्या स्वतःच्या कमिट टाइम्स्टॅम्पवर `Truncate ('T')` पाठवतो, विधानाच्या `CASCADE` आणि `RESTART IDENTITY` पर्याय बिट्ससह; निष्क्रिय जुने scope नोंदवते आणि `old_scope_id` च्या विलंबित पुसण्याच्या की ब्लॉक करते.
- विस्तारित प्रकार (`i8..u128`, `vector`) त्यांच्या संदर्भाच्या पहिल्या `Relation ('R')` पूर्वी `Type ('Y')` पाठवले जातात.
- `Relation` फक्त `0x01` प्राथमिक की फ्लॅग सेट करते; `NOT NULL` आणि डिफॉल्ट मूल्यांचे रिप्लिका कॅटलॉग देते.
- थंड अप्राप्त `OldValue` `commit_ts - 1` वर पुनरावलोकन केला जातो; अजून अप्राप्त असल्यास त्रुटी आठवली जाते. अपडेटला कधीही इन्सर्ट मानले जात नाही.
- v4 रद्दीकरण नोंद 24 बायटची `abort_lsn` / `abort_time` जतन करते.
- व्यवहार ओळनुसार तयार केले जातात, प्रत्येक ओळच्यामध्ये पाठवण्याचा संच मोकळा केला जातो, आणि एक प्रवाह जास्तीत जास्त 64 MiB बफर करू शकतो (`ReplConfig::max_buffer_len`).

## आतची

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` आणि `verify-full` स्वीकारते.

`PgReplSubscriber` अनुक्रमाने `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, सुरुवातीची `COPY` आणि `START_REPLICATION ... (origin 'none', proto_version '4')` चालवते. `applied_lsn` शेवटी डिस्कवर झालेले कमिट स्थान देते; कॉलर ते टिकवू शकतो आणि पुनःजोडणी नंतर `resume_from` मध्ये द्यायला शकतो.

`InboundState` मिळालेल्या संदेश `InboundSink` वर लागू करते. `Origin` नवीनतम अपस्ट्रीम स्रोत स्थान नोंदवतो आणि खर्चित करतो, `Message` खर्चित होतो पण स्थिती बदलत नाही, `BeginPrepare` द्विपथ व्यवहार सुरू करते, `Prepare` पुढे `InboundSink::prepare` कडे देतो. `'u'` कॉलम आल्यास TiKV च्या सध्याच्या ओळी वाचून मूळ किंमत परत लिहिली जाते, कधीही `NULL` लिहिली जात नाही.

डिस्कवर करण्याचा हुक एकाच वेळी `session_replication_role = replica` मिळवतो, इंजिन प्रत्येक व्यवहाराला `REPL_INBOUND_SOURCE = 1` टॅग लावते, आणि बाहेरकी `filter_loop` द्विदिशीय शून्य लूप तयार करते.

## बॅक-एंड हद्द

`ReplBackend` एकमेव स्टोरेज करार आहे. वितरण तह keyspace क्लायंट, कॅटलॉग कॅश आणि PD क्लायंट वापरून त्याचे रूपांतर करून घेते; `pg/repl` हे `pg/server` च्या खाली आहे आणि फक्त `pg/spi` वर अवलंबून आहे.

`PgReplService` `ReplHandlerSpi` अंमलबजावणी करते; कनेक्शन अजून सर्व्हर-साइडकडे ठेवले जाते, आणि ते PostgreSQL 19 `tablesync` च्या आवश्यकतांनुसार SQL आणि प्रतिकृती निर्देश मिश्रित रूटिंग करते.

## मर्यादा

- भौतिक प्रतिकृतीकरण निर्देश (`BASE_BACKUP`, `UPLOAD_MANIFEST`) नाकारले जातात.
- `REPLICA IDENTITY NOTHING` असलेल्या टेबलवरील `DELETE` नाकारले जाईल: `pgoutput` की टपल देऊ शकत नाही.
- `prefer` प्रथम TLS वापरतो आणि केवळ सर्व्हरने अपग्रेड नाकारल्यास क्लेअर-टेक्स्टवर परततो; `allow` प्रथम क्लेअर-टेक्स्ट वापरतो आणि सर्व्हरने क्लेअर-टेक्स्ट नाकारल्यास TLS वापरून पुन्हा प्रयत्न करतो. प्रमाणीकरण अपयशी झाल्यास पुन्हा प्रयत्न केले जात नाही.
- इंजिन आणि बॅकएंड यांचा वियोग केला आहे; TiKV ॲडॅप्टर आणि PostgreSQL 19 कंटेनरची एंड-टू-एंड चाचणी ही डिप्लॉयमेंट आणि इंटिग्रेशन स्तरातील आहे.
