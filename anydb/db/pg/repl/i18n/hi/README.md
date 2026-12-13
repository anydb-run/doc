# anydb_pg_repl

मानक PostgreSQL 19 और TiKV के बीच द्वि-दिशी लॉजिकल रेप्लिकेशन।

आउटबाउंड दिशा में TiKV CDC को `pgoutput` v1–v4 में परिवर्तित किया जाता है; बिना संशोधन के PostgreSQL 19 स्टैंडबाय सीधे `anydb` पर `CREATE SUBSCRIPTION` निष्पादित कर सकता है।

इनबाउंड दिशा मानक प्राइमरी से डेटा कंज़्यूम करती है, अपरिवर्तित TOAST कॉलम को संरक्षित रखती है और प्रत्येक लिखाई पर टैग लगाती है, ताकि आउटबाउंड CDC लिखाई को वापस प्राइमरी में न पुनर्ग्रास करे।

## आउटबाउंड

`LsnTsoCodec` एक TiKV कमिट टाइमस्टैम्प को तीन PostgreSQL लोकेशन में मैप करता है:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

यह मैपिंग TSO के निचले 59 बिट्स पर एक पूर्ण क्रम (total order) गठित करती है। स्टार्टअप पर `assert_commit_ts` विंडो से बाहर के टाइमस्टैम्प को अस्वीकार करता है।

`PrimaryKeepalive.wal_end` का मान `(min_unflushed_commit_ts - 1) << 1` से अधिक नहीं होता; हार्टबीट उन ट्रांज़ेक्शन की पुष्टि नहीं करता जो अब तक स्टैंडबाय तक पहुँचे नहीं हैं।

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` और `START_REPLICATION ... LOGICAL` का संभालन करता है। `systemid` का मान `hash64(pd_cluster_id, keyspace_id)` लिया जाता है, जिससे PD पहचान उजागर नहीं होती।

`START_REPLICATION` के `streaming`, `two_phase` और `messages` विकल्प बिना परिवर्तन के `StreamSetup` और पब्लिशिंग स्ट्रीम में प्रवेश करते हैं। `streaming` के लिए `proto_version` न्यूनतम 2 होना अनिवार्य है; `two_phase` के लिए न्यूनतम 3 होना अनिवार्य है तथा स्लॉट सृजन पर `two_phase` सक्षम होना चाहिए, अन्यथा प्रोटोकॉल त्रुटि लौटाई जाती है।

स्लॉट की स्थिति `SYS_REPL_SLOT` में लिखी जाती है; लीज़ का epoch एकान्त वर्धमान (monotonically increasing) होता है। प्राप्त करना, पुष्टि करना और रिलीज़ करना—all तीनों पढ़ी गई पंक्ति पर compare-and-put लिखाई हैं; दो worker एक ही epoch एक साथ नहीं जीत सकते। पुराने worker को `LeaseFenced` मिलता है और वह पहले से पुष्टि किए गए लोकेशन को ओवरराइट नहीं करता। प्रत्येक `StandbyStatusUpdate` पर `confirmed_commit_ts - 1` के साथ PD `SetGCBarrier` कॉल करके GC Barrier स्थापित किया जाता है, जिसका पहचानकर्ता keyspace उपसर्ग वाले `anydb_ks{id}_slot_{id}` के रूप में होता है।

`SYS_REPL_SNAPSHOT` क्लस्टर-स्तर पर `SNAPSHOT 'export' | 'use' | 'nothing'` रिकॉर्ड संग्रहीत करता है; किसी भी कोर पर स्थित `tablesync` worker एक ही `snapshot_ts` पढ़ सकता है। स्नैपशॉट एक्सपोर्ट करते समय PD सेवा का सेफ़्टी पॉइंट भी रजिस्टर किया जाता है, ताकि प्रारंभिक `COPY` पूर्ण होने से पहले GC द्वारा इसे रीसायकल न किया जाए।

## फ़्रेम

`ResolvedHeap` डेटा स्ट्रीम तथा `SYS_META_OBJ` / `SYS_DDL_JOB` इवेंट्स को `(commit_ts, start_ts)` के आधार पर एक क्रमिक अनुक्रम में मर्ज करता है।

- मोड A में `TRUNCATE` अपने कमिट टाइमस्टैम्प पर `Truncate ('T')` उत्सर्जित करता है, साथ में स्टेटमेंट के `CASCADE` और `RESTART IDENTITY` विकल्प-बिट भी; यह सेवानिवृत्त पुराने स्कोप को रजिस्टर करता है और `old_scope_id` की विलंबित डिलीशन की को ब्लॉक करता है।
- एक्सटेंडेड टाइप (`i8..u128`, `vector`) को उसे रेफ़र करने वाली पहली `Relation ('R')` से पहले `Type ('Y')` भेजा जाता है।
- `Relation` केवल `0x01` प्राइमरी-की फ़्लैग सेट करता है; `NOT NULL` और डिफ़ॉल्ट मान स्टैंडबाय डायरेक्टरी द्वारा प्रदान किए जाते हैं।
- कोल्ड-मिस हुए `OldValue` को `commit_ts - 1` पर पुनः खोजा जाता है; यदि फिर भी न मिले तो त्रुटि उत्पन्न होती है, और अपडेट को कभी भी इंसर्ट के रूप में नहीं लिया जाता।
- v4 के एबॉर्ट रिकॉर्ड में 24 बाइट का `abort_lsn` / `abort_time` शामिल होता है।
- ट्रांज़ेक्शन पंक्ति-दर-पंक्ति उत्पन्न होता है; प्रत्येक पंक्ति के बीच सेंड क्यू खाली कर दी जाती है। एक स्ट्रीम अधिकतम 64 MiB (`ReplConfig::max_buffer_len`) तक बफ़र कर सकती है।

## इनबाउंड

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` और `verify-full` स्वीकार करता है।

`PgReplSubscriber` क्रमशः `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, प्रारंभिक `COPY` तथा `START_REPLICATION ... (origin 'none', proto_version '4')` निष्पादित करता है। `applied_lsn` अंतिम डिस्क-फ़्लश किए गए कमिट पॉइंट को दर्शाता है; कॉलर इसे स्थायी रूप से संग्रहीत कर सकते हैं और पुनः कनेक्ट होने के बाद `resume_from` में प्रदान कर सकते हैं।

`InboundState` प्राप्त संदेशों को `InboundSink` पर लागू करता है। `Origin` नवीनतम अपस्ट्रीम स्रोत पॉइंट को रिकॉर्ड और कंज़्यूम करता है; `Message` कंज़्यूम किया जाता है परंतु स्थिति अपरिवर्तित रहती है; `BeginPrepare` द्वि-चरण ट्रांज़ेक्शन प्रारंभ करता है, जिसे `Prepare` के बाद `InboundSink::prepare` को सौंपा जाता है। `'u'` कॉलम मिलने पर पहले TiKV की मौजूदा पंक्ति पढ़ी जाती है और फिर मूल मान पुनः लिखा जाता है; `NULL` कभी नहीं लिखा जाता।

डिस्क-फ़्लश हुक को एक साथ `session_replication_role = replica` भी प्राप्त होता है; इंजन प्रत्येक ट्रांज़ेक्शन पर `REPL_INBOUND_SOURCE = 1` का टैग लगाता है, जो आउटबाउंड `filter_loop` के साथ मिलकर द्वि-दिशी शून्य-लूप (zero loop-back) गठित करता है।

## बैकएंड सीमा

`ReplBackend` एकमात्र स्टोरेज कॉन्ट्रैक्ट है। डिप्लॉयमेंट लेयर इसे keyspace क्लाइंट, डायरेक्टरी कैश तथा PD क्लाइंट के माध्यम से लागू करता है; `pg/repl` को `pg/server` के अधीन रखा गया है और यह केवल `pg/spi` पर निर्भर करता है।

`PgReplService` `ReplHandlerSpi` को लागू करता है। कनेक्शन अभी भी सर्वर द्वारा नियंत्रित रहता है, और वही PostgreSQL 19 `tablesync` की आवश्यकताओं के अनुसार SQL तथा रेप्लिकेशन निर्देशों का मिश्रित राउटिंग करता है।

## सीमाएँ

- भौतिक प्रतिलिपि निर्देशों (`BASE_BACKUP`, `UPLOAD_MANIFEST`) का अस्वीकार किया जाता है।
- `REPLICA IDENTITY NOTHING` वाली तालिकाओं पर `DELETE` अस्वीकार किया जाता है: `pgoutput` की टपल प्रदान नहीं कर सकता।
- `prefer` पहले TLS अपनाता है और केवल तब प्लेनटेक्स्ट पर लौटता है जब सर्वर अपग्रेड अस्वीकार करे; `allow` पहले प्लेनटेक्स्ट अपनाता है और जब सर्वर प्लेनटेक्स्ट अस्वीकार करे तो TLS से पुनः प्रयास करता है। प्रमाणीकरण विफल होने पर पुनः प्रयास नहीं किया जाता।
- इंजन और बैकएंड एक-दूसरे से अलग हैं; TiKV एडाप्टर और PostgreSQL 19 कंटेनर के एंड-टू-एंड परीक्षण परिनियोजन और एकीकरण परत के अंतर्गत आते हैं।
