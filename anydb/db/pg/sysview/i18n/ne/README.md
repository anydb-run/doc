# anydb_sysview

PostgreSQL 19 को आभासी सिस्टम डाइरेक्टरी: `pg_catalog` र `information_schema` लाई वास्तविक समयमा संश्लेषण गर्छ, डिस्कमा लेख्दैन, प्रतिलिपि बनाउँदैन, र सिङ्क्रन हुने प्रतीक्षा गर्दैन।

यसले मल्टी-टेनेन्ट परिदृश्यमा सिस्टम तालिका फुल्ने समस्या समाधान गर्छ: दस लाख तालिका भए पनि दस लाख भौतिक डाइरेक्टरी पङ्क्ति उत्पन्न हुँदैनन्, र क्लाइन्टले देख्ने वस्तुहरू सधैँ वर्तमान डाइरेक्टरीसँग मेल खान्छन्।

## स्क्यान

`VirtualSysTableScan` ले ब्लकअनुसार पङ्क्तिहरू स्ट्रिम गर्दै आउटपुट गर्छ। एन्युमेरेट गर्दा मेमोरी स्थिर रहन्छ; `oid = X`, `attrelid = X` वा `(relnamespace, relname)` जस्ता प्रेडिकेटहरूलाई एकपटकको `SYS_META_OID` पोइन्ट लुकअपमा विश्लेषण गरिन्छ, सम्पूर्ण नेमस्पेस ट्राभर्स गरिँदैन।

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

`SessionAuth` को `RoleScope` ले भौतिक रूपमा दृश्यमान हुने दायरा निर्धारण गर्छ: डेटाबेस-स्तरीय भूमिकाले केवल आफ्नै डेटाबेस पढ्न सक्छ, टेनेन्ट एडमिनिस्ट्रेटरले सम्पूर्ण टेनेन्ट पढ्न सक्छ, र क्लस्टर सुपरयुजरले टेनेन्टहरू पार गर्न सक्छ। टेनेन्टहरूबीचको पृथक्करण SQL `WHERE` मा निर्भर हुँदैन।

स्थिर डिक्सनरीहरू कम्पाइल समयमै उत्पन्न हुन्छन्: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` आदि; क्वेरीहरूले हिप मेमोरी आवंटन गर्दैनन्।

## डाइरेक्टरी आच्छादन

- मुख्य डाइरेक्टरीमा PG 17/18/19 का कलम विकास समावेश छन्: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` ले तालिकाको रो-सिक्युरिटी स्विच प्रतिबिम्बित गर्छ, `pg_attribute.attgenerated` साथै अदृश्य `tableoid` र `xmin` पनि समावेश छन्।
- सिरिज, बाधाहरू, डिफल्ट मानहरू, पोलिसी र ट्रिगरका OID हरू एउटै स्न्यापशट-स्तरीय आवंटन तालिकाबाट निश्चित क्रममा उत्पन्न हुन्छन्: FNV-1a सीडसहित लिनियर प्रोबिङ प्रयोग गरिन्छ; पहिलेबाट भण्डारण गरिएका OID हरू सुरक्षित राखिन्छन् र धेरै वस्तुका OID कहिल्यै दोहोरिँदैनन्।
- `pg_roles`, `pg_user`, `pg_authid` र `pg_db_role_setting` लाई टेनेन्ट भूमिका डाइरेक्टरीबाट संश्लेषण गरिन्छ: कनेक्सन सीमा, अवधि र अनुमति फ्ल्यागहरू भूमिकाको मेटाडेटाबाट लिइन्छन्, र डेटाबेस तथा भूमिकाका टाइमआउट सीमाहरू क्रमशः सेटिङ पङ्क्तिहरूमा प्रक्षेपित हुन्छन्; स्रोतले भूमिकाको मेटाडेटा उपलब्ध नगराए सत्रको आफ्नै भूमिकामा फर्किन्छ।
- `pg_database.datconnlimit` ले डेटाबेसको कनेक्सन सीमा प्रतिबिम्बित गर्छ; `0` (वंशानुगत/असीमित) लाई `-1` मा म्याप गरिन्छ।
- निगरानी भ्युहरूले pgAdmin 4 को ड्यासबोर्ड र वस्तु-ट्रीलाई आच्छादित गर्छन्: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` आदि। `rolbypassrls` ले भूमिकाको वास्तविक `BYPASSRLS` गुण प्रतिबिम्बित गर्छ; सुपरयुजरका लागि यसको मान स्वतः सत्य हुन्छ।
- सम्पूर्ण `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` आदि।
- `pg_trigger` ले विदेशी कुञ्जीबाट आन्तरिक ट्रिगर पङ्क्तिहरू उत्पन्न गर्छ; `pg_policy`/`pg_policies` ले पोलिसी कमान्ड, ढिला वा कडा मोड र भूमिका सूची प्रक्षेपित गर्छ, र `pg_policies.schemaname` तालिकाको स्वामी स्किमाबाट विश्लेषण गरिन्छ; `information_schema.triggers` र `information_schema.sequences` तालिका तथा सिरिज डाइरेक्टरीबाट वास्तविक समयमा संश्लेषण गरिन्छन्।

## बिलिङ भ्युहरू

`pg_stat_tenant_usage` (9001) देखि `pg_billing_current` (9005) सम्मका भ्युहरू केवल-पढ्न मिल्ने आभासी भ्यु हुन् र प्रत्येक टेनेन्टका लागि शून्य भण्डारण खपत गर्छन्।

`storage_byte_sec` ले `u128` र विलम्बित अन्तरण प्रयोग गर्छ: निष्क्रिय डेटाबेसले खाली बकेटहरू लेख्दैन, र पढ्दा वर्तमान तार्किक आकारलाई बितेका सेकेन्डले गुणा गरिन्छ। `pg_stat_tenant_usage` ले एउटै टेनेन्टका सबै दृश्यमान डेटाबेसलाई एउटै पङ्क्तिमा समेट्छ; `pg_billing_current` का `storage_gb_month` र `storage_gib_month` पनि अन्तरणपछिका बाइट-सेकेन्डमा आधारित हुन्छन्।

## सिस्टम फङ्सनहरू

`SysFuncEval` ले `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` साथै अनुमति र विवरण फङ्सनहरू मूल्याङ्कन गर्छ। ट्रिगर, रूल र पार्टिसन डिस्क्रिप्टरहरूलाई `MetaSource` का वैकल्पिक मेथडमार्फत OID अनुसार खोजिन्छ; इन्डेक्स र बाधा खोजीहरूले सत्रको दृश्यमान दायरा समेट्छन् (टेनेन्ट एडमिनिस्ट्रेटर र क्लस्टर सुपरयुजरले डेटाबेसहरू पार गर्न सक्छन्), र वस्तु नभेटिए खोजी नभएको त्रुटि फर्काइन्छ। `pg_get_viewdef` ले भ्यूको OID पनि स्वीकार गर्छ; `pg_database_size` ले वर्तमान दृश्यमान डेटाबेसमा खोजी गर्छ र इन्डेक्सका बाइटहरू पनि समावेश गर्छ। `set_config` बाट गरिएका परिवर्तनहरू उसै सत्रभित्र दृश्यमान हुन्छन्।
