# anydb_sysview

PostgreSQL 19 की वर्चुअल सिस्टम डायरेक्टरी: रीयल-टाइम में `pg_catalog` और `information_schema` का संश्लेषण करती है—डिस्क पर नहीं लिखती, कॉपी नहीं करती और सिंक्रनाइज़ेशन का इंतज़ार नहीं करती।

यह मल्टी-ऑर्गनाइज़ेशन परिदृश्यों में सिस्टम टेबल फूलने की समस्या का समाधान करता है: दस लाख टेबल होने पर भौतिक डायरेक्टरी में दस लाख पंक्तियाँ नहीं बनतीं, और क्लाइंट को देखने को मिलने वाले ऑब्जेक्ट हमेशा वर्तमान डायरेक्टरी से मेल खाते रहते हैं।

## स्कैन

`VirtualSysTableScan` ब्लॉक-स्ट्रीमिंग में पंक्तियाँ आउटपुट करता है। एन्यूमरेशन के दौरान मेमोरी स्थिर रहती है; प्रेडिकेट `oid = X`, `attrelid = X` या `(relnamespace, relname)` को एक बार `SYS_META_OID` पॉइंट-लुकअप के रूप में पार्स किया जाता है, पूरा नेमस्पेस ट्रैवर्स नहीं किया जाता।

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` का `RoleScope` भौतिक दृश्यता-सीमा तय करता है: डेटाबेस-स्तरीय भूमिकाएँ केवल वर्तमान डेटाबेस को पढ़ सकती हैं, ऑर्गनाइज़ेशन एडमिन पूरे ऑर्गनाइज़ेशन को पढ़ते हैं, और क्लस्टर सुपरयूज़र ऑर्गनाइज़ेशन के पार पहुँचते हैं। ऑर्गनाइज़ेशनों के बीच अलगाव SQL के `WHERE` पर निर्भर नहीं करता।

स्टैटिक डिक्शनरी कंपाइल-टाइम पर जनित होती हैं: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` आदि; क्वेरी हेतु हीप मेमोरी आवंटित नहीं होती।

## डायरेक्टरी कवरेज

- कोर डायरेक्टरी में PG 17/18/19 का कॉलम-विकास शामिल है: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (टेबल के रो-सिक्योरिटी स्विच को दर्शाता है), `pg_attribute.attgenerated`, साथ ही इम्प्लिसिट `tableoid` और `xmin`।
- सीक्वेंस, कंस्ट्रेंट, डिफ़ॉल्ट, पॉलिसी और ट्रिगर के OID एक ही स्नैपशॉट-स्तरीय आवंटन तालिका से निश्चित क्रम में उत्पन्न होते हैं: FNV-1a सीड के साथ लीनियर प्रोबिंग; पहले से संग्रहीत OID को आरक्षित रखा जाता है, कई ऑब्जेक्ट कभी भी एक ही नंबर नहीं पाते।
- `pg_roles`, `pg_user`, `pg_authid` और `pg_db_role_setting` ऑर्गनाइज़ेशन-रोल डायरेक्टरी से संश्लेषित होते हैं: कनेक्शन सीमा, वैधता-अवधि और अनुमति-संकेतक भूमिका मेटाडेटा से लिए जाते हैं; डेटाबेस और भूमिका की टाइमआउट सीमाएँ क्रमशः सेटिंग पंक्तियों के रूप में प्रक्षेपित होती हैं; स्रोत भूमिका मेटाडेटा प्रदान न करे तो सत्र की अपनी भूमिका पर वापस जाया जाता है।
- `pg_database.datconnlimit` डेटाबेस की कनेक्शन सीमा को दर्शाता है; `0` (इनहेरिट/असीमित) को `-1` में मैप किया जाता है।
- मॉनिटरिंग व्यूज़ pgAdmin 4 डैशबोर्ड और ऑब्जेक्ट ट्री को कवर करते हैं: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` आदि। `rolbypassrls` रोल के वास्तविक `BYPASSRLS` गुण को दर्शाता है; सुपरयूज़र के लिए फ़ॉलबैक सत्य (true) होता है।
- `information_schema` का पूरा सेट: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` आदि।
- `pg_trigger` फॉरेन की से आंतरिक ट्रिगर पंक्तियाँ जनित करता है; `pg_policy`/`pg_policies` पॉलिसी कमांड, लचीले या प्रतिबंधात्मक मोड और रोल सूची को प्रोजेक्ट करते हैं, और `pg_policies.schemaname` का निर्धारण टेबल के अंतर्निहित स्कीमा से होता है; `information_schema.triggers` और `information_schema.sequences` को टेबल तथा सीक्वेंस डायरेक्टरी से रीयल-टाइम में संश्लेषित किया जाता है।

## बिलिंग व्यूज़

`pg_stat_org_usage` (9001) से `pg_billing_current` (9005) केवल-पढ़ने वाले वर्चुअल व्यू हैं, प्रति ऑर्गनाइज़ेशन शून्य भंडारण।

`storage_byte_sec` `u128` और विलंबित अंतरण का उपयोग करता है: निष्क्रिय डेटाबेस खाली बकेट नहीं लिखते; पढ़ते समय वर्तमान तार्किक आकार को बीते सेकंडों से गुणा किया जाता है। `pg_stat_org_usage` एक ही ऑर्गनाइज़ेशन के सभी दृश्यमान डेटाबेस को एक पंक्ति में समेटित करता है; `pg_billing_current` के `storage_gb_month` और `storage_gib_month` भी अंतरण के बाद के बाइट-सेकंड पर आधारित होते हैं।

## सिस्टम फ़ंक्शन

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, अनुमति- और विवरण-संबंधी फ़ंक्शनों आदि का मूल्यांकन करता है। ट्रिगर, रूल और पार्टिशन डिस्क्रिप्टर `MetaSource` के वैकल्पिक मेथड के माध्यम से OID के अनुसार क्वेरी किए जाते हैं; इंडेक्स और बाधाओं की खोज सत्र की दृश्यमान सीमा को कवर करती है (ऑर्गनाइज़ेशन एडमिन और क्लस्टर सुपरयूज़र डेटाबेस-पार पहुँच सकते हैं), और जानकारी अनुपस्थित होने पर 'नहीं मिला' त्रुटि लौटाई जाती है। `pg_get_viewdef` व्यू OID भी स्वीकार करता है; `pg_database_size` वर्तमान दृश्यमान डेटाबेस में खोज करता है और इंडेक्स बाइट्स को भी शामिल करता है। `set_config` से किए गए परिवर्तन उसी सत्र के भीतर दृश्यमान रहते हैं।
