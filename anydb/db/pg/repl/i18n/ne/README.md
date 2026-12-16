# anydb_pg_repl

मानक PostgreSQL 19 र TiKV बीच द्विदिश तार्किक प्रतिकृति।

बाहिरी दिशाले TiKV CDC लाई `pgoutput` v1–v4 मा रूपान्तरण गर्छ; अपरिवर्तित PostgreSQL 19 प्रतिकृतिले सिधै `anydb` विरुद्ध `CREATE SUBSCRIPTION` चलाउन सक्छ।

भित्री दिशाले मानक प्राथमिकबाट डेटा ग्रहण गर्छ, अपरिवर्तित TOAST कलमहरू जोगाउँछ, र बाहिरी CDC ले प्राथमिकमा फेरि लेखन नपठाओस् भनेर प्रत्येक लेखनलाई ट्याग गर्छ।

## बाहिरी दिशा

`LsnTsoCodec` ले TiKV कमिट टाइमस्ट्याम्पलाई तीनवटा PostgreSQL स्थानमा म्याप गर्छ:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

यो म्यापिङले TSO का न्यूनतम 59 बिटहरूमाथि पूर्ण क्रम स्थापना गर्छ। स्टार्टअपका बेला `assert_commit_ts` ले विन्डोबाहिरका टाइमस्ट्याम्पहरू अस्वीकार गर्छ।

`PrimaryKeepalive.wal_end` ले `(min_unflushed_commit_ts - 1) << 1` भन्दा बढी हुँदैन; हार्टबिटहरूले प्रतिकृतिसम्म अझै नपुगेका ट्रान्जेक्सनहरूलाई कहिल्यै स्वीकृति दिँदैनन्।

`ReplHandlerSpi` ले `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, र `START_REPLICATION ... LOGICAL` सम्हाल्छ। `systemid` लाई `hash64(pd_cluster_id, keyspace_id)` मा सेट गरिन्छ, जसले PD पहिचान बाहिर नदेखाउने गर्छ।

`START_REPLICATION` मा दिइएका `streaming`, `two_phase`, र `messages` विकल्पहरू शब्दशः `StreamSetup` र प्रकाशन स्ट्रिममा पठाइन्छन्। `streaming` का लागि `proto_version` ≥ 2 आवश्यक हुन्छ; `two_phase` का लागि ≥ 3 र स्लट सिर्जनाका बेला `two_phase` सक्रिय गरिएको हुनु आवश्यक हुन्छ, अन्यथा प्रोटोकल त्रुटि फर्काइन्छ।

स्लटको अवस्था `SYS_REPL_SLOT` मा लेखिन्छ; लिज एपोक निरन्तर बढ्दै जान्छ। अधिग्रहण, स्वीकृति र रिलिज सबैले पहिले पढिएको पङ्क्ति विरुद्ध तुलना-र-पुट लेखन गर्छन्, त्यसैले दुईवटा वर्करले एउटै एपोक एकैसाथ जित्न सक्दैनन्; पुरानो वर्करले `LeaseFenced` पाउँछ र पहिल्यै स्वीकृत भइसकेको स्थानलाई ओभरराइट गर्दैन। प्रत्येक `StandbyStatusUpdate` ले `confirmed_commit_ts - 1` सँगै PD को `SetGCBarrier` कल गरेर GC ब्यारियर स्थापना गर्छ, जसलाई कीस्पेस-प्रिफिक्सयुक्त `anydb_ks{id}_slot_{id}` द्वारा पहिचान गरिन्छ।

`SYS_REPL_SNAPSHOT` ले `SNAPSHOT 'export' | 'use' | 'nothing'` का क्लस्टर-स्तरीय अभिलेखहरू भण्डारण गर्छ, जसले कुनै पनि कोरमा रहेको `tablesync` वर्करले एउटै `snapshot_ts` पढ्न सक्छ। स्न्यापशट एक्सपोर्ट गर्दा, प्रारम्भिक `COPY` पूरा नहुँदै GC द्वारा हटाइएनोस् भनेर PD सेवाको सेफ पोइन्ट पनि दर्ता गरिन्छ।

## फ्रेम

`ResolvedHeap` ले `SYS_META_OBJ` / `SYS_DDL_JOB` इभेन्टहरूसँगै डेटा स्ट्रिमहरूलाई `(commit_ts, start_ts)` अनुसार क्रमबद्ध गरेर एउटै अनुक्रममा मिलाउँछ।

- Mode A को `TRUNCATE`ले आफ्नै commit timestamp मा `Truncate ('T')` जारी गर्छ, विवरणको `CASCADE` र `RESTART IDENTITY` option bits बोकेर, retired old scopes दर्ता गर्छ, र `old_scope_id` को deferred-deletion keyलाई निरोध गर्छ।
- Extension types (`i8..u128`, `vector`) ले पहिलो `Relation ('R')` को अघि `Type ('Y')` पठाउँछन् जुन तिनलाई reference गर्छ।
- `Relation` ले `0x01` primary-key flag मात्र set गर्छ; `NOT NULL` र default values replica catalog ले प्रदान गर्छ।
- Cold-miss `OldValue` लाई `commit_ts - 1` मा lookup गरिन्छ; यदि यो अझै भेटिएन भने, error उठाइन्छ—updates कतै पनि inserts को रूपमा handle गरिँदैनन्।
- v4 abort records मा 24 bytes को `abort_lsn` / `abort_time` हुन्छ।
- Transactions लाई row by row जारी गरिन्छ; send queue rows को बीचमा flush गरिन्छ, र एउटा stream ले बढीमा 64 MiB buffer गर्छ (`ReplConfig::max_buffer_len`)।

## आगन्तिक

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

`SslMode` ले `disable`, `allow`, `prefer`, `require`, `verify-ca`, र `verify-full` स्वीकार गर्छ।

`PgReplSubscriber` ले क्रमशः `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, initial `COPY`, र `START_REPLICATION ... (origin 'none', proto_version '4')` execute गर्छ। `applied_lsn` ले अन्तिम persisted commit position दिन्छ, जुन caller ले persist गरेर reconnect पछि `resume_from` मा pass गर्न सक्छ।

`InboundState` ले प्राप्त भएका messages लाई `InboundSink` मा apply गर्छ। `Origin` ले नवीनतम upstream source position record गर्छ र consumed हुन्छ; `Message` state परिवर्तन नगरी consumed हुन्छ; `BeginPrepare` ले two-phase transaction खोल्छ, र `Prepare` ले `InboundSink::prepare` लाई delegate गर्छ। जब `'u'` column भेटिन्छ, वर्तमान row सधैं TiKV बाट पहिले read गरिन्छ र मूल value फर्काइन्छ—यो कहिल्यै पनि `NULL` को रूपमा write गरिँदैन।

Persistence hook ले `session_replication_role = replica` पनि प्राप्त गर्छ; engine ले हरेक transaction लाई `REPL_INBOUND_SOURCE = 1` stamp गर्छ, जुन outbound `filter_loop` संग मिलाएर bidirectional zero-loop बनाउँछ।

## Backend सीमा

`ReplBackend` एकमात्र storage contract हो। Deployment layer ले यसलाई keyspace client, catalog cache, र PD client सँग implement गर्छ; `pg/repl` `pg/server` को तलमा राखिन्छ र केवल `pg/spi` मा निर्भर गर्छ।

`PgReplService` ले `ReplHandlerSpi` लाई कार्यान्वयन गर्दछ। कनेक्सन सर्वर पक्षले नियतकालिक रूपमा ग्रहण गरिने गर्दछ, जसले PostgreSQL 19 `tablesync` आवश्यकताअनुसार SQL र प्रतिलिपिकरण कमान्डहरू मिश्रण गरेर राउट गर्दछ।

## सीमितताहरू

- भौतिक प्रतिलिपिकरण कमान्डहरू (`BASE_BACKUP`, `UPLOAD_MANIFEST`) अस्वीकार गरिन्छन्।
- `REPLICA IDENTITY NOTHING` भएका तालिकामा `DELETE` अस्वीकृत हुन्छ: `pgoutput` ले मुख्य टुपल उपलब्धन गर्न सक्दैन।
- `prefer` ले पहिले TLS प्रयास गर्दछ र सर्वर ले अपग्रेड अस्वीकार गरेको अवस्थामा मात्र प्लेनटेक्स्टमा फर्कन्छ; `allow` ले पहिले प्लेनटेक्स्ट प्रयास गर्दछ र सर्वर ले प्लेनटेक्स्ट अस्वीकार गरेको अवस्थामा TLS सँग पुनः प्रयास गर्दछ। प्रमाणीकरण असफलता पुनः प्रयास गरिँदैन।
- इन्जिन ब्याकएण्डबाट छुट्याइएको छ; TiKV एड्याप्टरको PostgreSQL 19 कन्टेनरसँग एन्ड-टु-एन्ड परीक्षण डिप्लॉइमेन्ट र एकीकरण तहमा पर्दछ।
