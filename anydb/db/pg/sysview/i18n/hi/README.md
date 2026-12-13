# anydb_sysview

PostgreSQL 19 की वर्चुअल सिस्टम डायरेक्टरी: रीयल-टाइम में `pg_catalog` और `information_schema` का संश्लेषण करती है—डिस्क पर नहीं लिखती, कॉपी नहीं करती और सिंक्रनाइज़ेशन का इंतज़ार नहीं करती।

यह मल्टी-टेनेंट परिदृश्यों में सिस्टम टेबल के विस्तार की समस्या का समाधान करती है: दस लाख टेबल होने पर भी भौतिक डायरेक्टरी में दस लाख पंक्तियाँ नहीं बनतीं, और क्लाइंट को हमेशा वर्तमान डायरेक्टरी के अनुरूप ऑब्जेक्ट ही दिखाई देते हैं।

## स्कैन

`VirtualSysTableScan` ब्लॉक-स्ट्रीमिंग में पंक्तियाँ आउटपुट करता है। एन्यूमरेशन के दौरान मेमोरी स्थिर रहती है; प्रेडिकेट `oid = X`, `attrelid = X` या `(relnamespace, relname)` को एक बार `SYS_META_OID` पॉइंट-लुकअप के रूप में पार्स किया जाता है, पूरा नेमस्पेस ट्रैवर्स नहीं किया जाता।

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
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

`SessionAuth` का `RoleScope` भौतिक दृश्यता-सीमा निर्धारित करता है: डेटाबेस-स्तरीय रोल केवल वर्तमान डेटाबेस को पढ़ सकते हैं, टेनेंट एडमिनिस्ट्रेटर पूरे टेनेंट को पढ़ सकते हैं, और क्लस्टर सुपरयूज़र कई टेनेंटों तक पहुँच सकते हैं। क्रॉस-टेनेंट आइसोलेशन SQL `WHERE` पर निर्भर नहीं करता।

स्टैटिक डिक्शनरी कंपाइल-टाइम पर जनित होती हैं: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` आदि; क्वेरी हेतु हीप मेमोरी आवंटित नहीं होती।

## डायरेक्टरी कवरेज

- कोर डायरेक्टरी में PG 17/18/19 का कॉलम-विकास शामिल है: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (टेबल के रो-सिक्योरिटी स्विच को दर्शाता है), `pg_attribute.attgenerated`, साथ ही इम्प्लिसिट `tableoid` और `xmin`।
- सीक्वेंस, कंस्ट्रेंट, डिफ़ॉल्ट, पॉलिसी और ट्रिगर के OID एक ही स्नैपशॉट-स्तरीय आवंटन तालिका से निश्चित क्रम में उत्पन्न होते हैं: FNV-1a सीड के साथ लीनियर प्रोबिंग; पहले से संग्रहीत OID को आरक्षित रखा जाता है, कई ऑब्जेक्ट कभी भी एक ही नंबर नहीं पाते।
- `pg_roles`, `pg_user`, `pg_authid` और `pg_db_role_setting` को टेनेंट-रोल डायरेक्टरी से संश्लेषित किया जाता है: कनेक्शन सीमा, वैधता अवधि और अनुमति फ़्लैग रोल मेटाडेटा से लिए जाते हैं; डेटाबेस और रोल की टाइमआउट सीमाओं को क्रमशः सेटिंग पंक्तियों के रूप में प्रोजेक्ट किया जाता है; स्रोत में रोल मेटाडेटा उपलब्ध न होने पर सेशन के अपने रोल पर फ़ॉलबैक किया जाता है।
- `pg_database.datconnlimit` डेटाबेस की कनेक्शन सीमा को दर्शाता है; `0` (इनहेरिट/असीमित) को `-1` में मैप किया जाता है।
- मॉनिटरिंग व्यूज़ pgAdmin 4 डैशबोर्ड और ऑब्जेक्ट ट्री को कवर करते हैं: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` आदि। `rolbypassrls` रोल के वास्तविक `BYPASSRLS` गुण को दर्शाता है; सुपरयूज़र के लिए फ़ॉलबैक सत्य (true) होता है।
- `information_schema` का पूरा सेट: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` आदि।
- `pg_trigger` फॉरेन की से आंतरिक ट्रिगर पंक्तियाँ जनित करता है; `pg_policy`/`pg_policies` पॉलिसी कमांड, लचीले या प्रतिबंधात्मक मोड और रोल सूची को प्रोजेक्ट करते हैं, और `pg_policies.schemaname` का निर्धारण टेबल के अंतर्निहित स्कीमा से होता है; `information_schema.triggers` और `information_schema.sequences` को टेबल तथा सीक्वेंस डायरेक्टरी से रीयल-टाइम में संश्लेषित किया जाता है।

## बिलिंग व्यूज़

`pg_stat_tenant_usage` (9001) से लेकर `pg_billing_current` (9005) तक के व्यूज़ केवल-पढ़ने योग्य वर्चुअल व्यूज़ हैं, प्रत्येक टेनेंट हेतु शून्य स्टोरेज।

`storage_byte_sec` `u128` और विलंबित कैरी-ओवर का उपयोग करता है: निष्क्रिय डेटाबेस खाली बकेट नहीं लिखते; पढ़ते समय वर्तमान लॉजिकल साइज़ को बीते सेकंडों से गुणा किया जाता है। `pg_stat_tenant_usage` एक ही टेनेंट के सभी दृश्यमान डेटाबेस को एक पंक्ति में समेकित करता है; `pg_billing_current` का `storage_gb_month`, `storage_gib_month` भी कैरी-ओवर के पश्चात बाइट-सेकंड पर आधारित होता है।

## सिस्टम फ़ंक्शन

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, अनुमति और विवरण फ़ंक्शन आदि का मूल्यांकन करता है। ट्रिगर, रूल और पार्टिशन डिस्क्रिप्टर को `MetaSource` के वैकल्पिक मेथड के माध्यम से OID के आधार पर क्वेरी किया जाता है; इंडेक्स और कंस्ट्रेंट खोज सेशन की दृश्यमान सीमा को कवर करती है (टेनेंट एडमिनिस्ट्रेटर और क्लस्टर सुपरयूज़र डेटाबेस-पार पहुँच सकते हैं), अनुपस्थिति पर "नहीं मिला" त्रुटि लौटाई जाती है। `pg_get_viewdef` व्यू का OID भी स्वीकार करता है; `pg_database_size` वर्तमान दृश्यमान डेटाबेस में खोजता है और इंडेक्स बाइट्स को भी शामिल करता है। `set_config` के परिवर्तन उसी सेशन के भीतर दृश्यमान होते हैं।
