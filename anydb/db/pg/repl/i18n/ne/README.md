# anydb_pg_repl

मानक PostgreSQL 19 र TiKV बीचको दुईतर्फी लोजिकल प्रतिकृति।

बाहिर जाने दिशामा TiKV CDC लाई `pgoutput` v1–v4 मा रूपान्तरण गरिन्छ; अपरिवर्तित PostgreSQL 19 सब्सक्राइबरले सिधै `anydb` मा `CREATE SUBSCRIPTION` चलाउन सक्छ।

भित्र आउने दिशाले मानक प्राइमरी डेटाबेसबाट डेटा उपभोग गर्छ, अपरिवर्तित TOAST कलमहरू कायम राख्छ र प्रत्येक लेखनलाई ट्याग गर्छ, ताकि बाहिर जाने CDC ले लेखनलाई पुनः प्राइमरी डेटाबेसमा फर्काउन नपाओस्।

## बाहिर जाने दिशा

`LsnTsoCodec` ले एउटा TiKV कमिट टाइमस्ट्याम्पलाई PostgreSQL का तीनवटा अवस्थामा म्याप गर्छ:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

यो म्यापिङले TSO का तल्ला 59 विटमा पूर्ण क्रम स्थापना गर्छ। सुरु गर्दा `assert_commit_ts` ले विन्डोभन्दा बाहिरका टाइमस्ट्याम्प अस्वीकार गर्छ।

`PrimaryKeepalive.wal_end` ले `(min_unflushed_commit_ts - 1) << 1` भन्दा बढी हुन सक्दैन; हार्टबिटले सब्सक्राइबरसम्म नपुगेका ट्रान्जेक्सनहरू पुष्टि गर्दैन।

`ReplHandlerSpi` ले `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` र `START_REPLICATION ... LOGICAL` सम्हाल्छ। `systemid` का लागि `hash64(pd_cluster_id, keyspace_id)` लिइन्छ र PD पहिचान प्रकट गरिँदैन।

`START_REPLICATION` का `streaming`, `two_phase` र `messages` विकल्पहरू जस्तै तस्तै `StreamSetup` र पब्लिसिङ स्ट्रिममा प्रवेश गर्छन्। `streaming` का लागि `proto_version` कम्तीमा 2 हुनुपर्छ; `two_phase` का लागि कम्तीमा 3 हुनुपर्छ र स्लट सिर्जना गर्दा `two_phase` सक्षम गरिएको हुनुपर्छ, अन्यथा प्रोटोकल त्रुटि फर्काइन्छ।

स्लटको अवस्था `SYS_REPL_SLOT` मा लेखिन्छ र लिज epoch लगातार बढ्दै जान्छ। प्राप्त गर्ने, पुष्टि गर्ने र रिलिज गर्ने सबै कार्य पढिएका पङ्क्तिहरूमाथिका compare-and-put लेखन हुन्; दुईवटा worker ले एउटै epoch एकैसाथ जित्न सक्दैनन्। पुरानो worker ले `LeaseFenced` पाउँछ र पुष्टि भइसकेको अवस्थालाई ओभरराइट गर्दैन। प्रत्येक `StandbyStatusUpdate` ले `confirmed_commit_ts - 1` प्रयोग गरेर PD को `SetGCBarrier` कल गर्छ र GC Barrier स्थापना गर्छ; यसको पहिचान keyspace प्रिफिक्ससहितको `anydb_ks{id}_slot_{id}` हुन्छ।

`SYS_REPL_SNAPSHOT` ले क्लस्टरस्तरमा `SNAPSHOT 'export' | 'use' | 'nothing'` का रेकर्डहरू सुरक्षित राख्छ; जुनसुकै कोरमा रहेको `tablesync` worker ले एउटै `snapshot_ts` पढ्न सक्छ। स्न्यापशट एक्सपोर्ट गर्दा PD सेवाको सेफ्टी पोइन्ट पनि दर्ता गरिन्छ, ताकि प्रारम्भिक `COPY` पूरा नहुँदै त्यो GC द्वारा हटाइन नपाओस्।

## फ्रेम

`ResolvedHeap` ले डेटा स्ट्रिम र `SYS_META_OBJ` / `SYS_DDL_JOB` इभेन्टहरूलाई `(commit_ts, start_ts)` अनुसार एउटै क्रमबद्ध पङ्क्तिमा मर्ज गर्छ।

- मोड A को `TRUNCATE` ले आफ्नै कमिट टाइमस्ट्याम्पमा `Truncate ('T')` पठाउँछ, जसमा स्टेटमेन्टका `CASCADE` र `RESTART IDENTITY` विकल्पका बिटहरू समावेश हुन्छन्; साथै अवसान भएका पुराना स्कोपहरू दर्ता गर्छ र `old_scope_id` का ढिलाइसहित हटाइने कुञ्जीहरूलाई अवरुद्ध गर्छ।
- विस्तारित प्रकारहरू (`i8..u128`, `vector`) लाई तिनीहरूलाई सन्दर्भ गर्ने पहिलो `Relation ('R')` पठाउनुअघि `Type ('Y')` पठाइन्छ।
- `Relation` ले केवल `0x01` प्राइमरी कुञ्जी फ्ल्याग सेट गर्छ; `NOT NULL` र डिफल्ट मानहरू सब्सक्राइबर डायरेक्टरीले उपलब्ध गराउँछ।
- कोल्ड मिस भएको `OldValue` लाई `commit_ts - 1` मा पुनःखोज गरिन्छ; तैपनि नभेटिए त्रुटि दिइन्छ र अपडेटलाई कहिल्यै इन्सर्टका रूपमा मानिँदैन।
- v4 का रद्दीकरण रेकर्डमा 24 बाइटका `abort_lsn` / `abort_time` हुन्छन्।
- ट्रान्जेक्सनले पङ्क्ति-पङ्क्ति डेटा उत्पादन गर्छ र प्रत्येक पङ्क्तिबीच सेन्ड क्यु खाली गरिन्छ; एउटा स्ट्रिमले बढीमा 64 MiB (`ReplConfig::max_buffer_len`) बफर गर्न सक्छ।

## भित्र आउने दिशा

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

`SslMode` ले `disable`, `allow`, `prefer`, `require`, `verify-ca` र `verify-full` स्वीकार गर्छ।

`PgReplSubscriber` ले क्रमशः `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, प्रारम्भिक `COPY` र `START_REPLICATION ... (origin 'none', proto_version '4')` कार्यान्वयन गर्छ। `applied_lsn` ले अन्तिम डिस्कमा लेखिएको कमिट अवस्था दिन्छ; कलरहरूले यसलाई स्थायी रूपमा सुरक्षित राखेर पुनःकनेक्सनपछि `resume_from` मा पठाउन सक्छन्।

`InboundState` ले प्राप्त सन्देशहरूलाई `InboundSink` मा लागू गर्छ। `Origin` ले नवीनतम अपस्ट्रिम स्रोत अवस्था रेकर्ड गरेर त्यसलाई उपभोग गर्छ; `Message` उपभोग गरिन्छ तर अवस्था परिवर्तन गर्दैन; `BeginPrepare` ले दुई-चरणीय ट्रान्जेक्सन सुरु गर्छ र `Prepare` पछि `InboundSink::prepare` लाई हस्तान्तरण गरिन्छ। `'u'` कलम भेटिएमा पहिले TiKV को वर्तमान पङ्क्ति पढेर मूल मान फेरि लेखिन्छ, कहिल्यै `NULL` लेखिँदैन।

डिस्क-लेखन हुकले एकैसाथ `session_replication_role = replica` पाउँछ; इन्जिनले प्रत्येक ट्रान्जेक्सनमा `REPL_INBOUND_SOURCE = 1` ट्याग लगाउँछ, जसले बाहिर जाने `filter_loop` सँग मिलेर दुईतर्फी शून्य-लूप संरचना बनाउँछ।

## ब्याकएन्ड सीमा

`ReplBackend` एउटै स्टोर अनुबन्ध हो। डिप्लोयमेन्ट तहले यसलाई keyspace क्लाइन्ट, डायरेक्टरी क्यास र PD क्लाइन्ट प्रयोग गरेर कार्यान्वयन गर्छ; `pg/repl` भने `pg/server` मुनि रहन्छ र केवल `pg/spi` मा निर्भर हुन्छ।

`PgReplService` ले `ReplHandlerSpi` कार्यान्वयन गर्छ; कनेक्सन सर्भरले नै राखिरहन्छ र PostgreSQL 19 को `tablesync` आवश्यकताअनुसार SQL तथा प्रतिकृति निर्देशहरू मिसाएर रूट गर्छ।

## सीमाहरू

- भौतिक प्रतिकृति निर्देशहरू (`BASE_BACKUP`, `UPLOAD_MANIFEST`) अस्वीकार गरिन्छ।
- `REPLICA IDENTITY NOTHING` भएको तालिकामा `DELETE` अस्वीकार गरिन्छ: `pgoutput` ले कुञ्जी टपल उपलब्ध गराउन सक्दैन।
- `prefer` ले पहिले TLS प्रयोग गर्छ, सर्भरले अपग्रेड अस्वीकार गरेको अवस्थामा मात्र साधारण प्लेनटेक्स्टमा फर्किन्छ; `allow` ले पहिले प्लेनटेक्स्ट प्रयोग गर्छ, सर्भरले प्लेनटेक्स्ट अस्वीकार गरेपछि TLS प्रयोग गरेर पुनःप्रयास गर्छ। प्रमाणीकरण असफल भएमा पुनःप्रयास गरिँदैन।
- इन्जिन र ब्याकएन्ड छुट्टाछुट्टै छन्; TiKV एडाप्टर र PostgreSQL 19 कन्टेनरबीचको एन्ड-टु-एन्ड परीक्षण परिनियोजन तथा एकीकरण तहअन्तर्गत पर्छ।
