# anydb_sysview

PostgreSQL 19 ची आभासी प्रणाली-निर्देशिका: `pg_catalog` आणि `information_schema` वास्तविक वेळेत संश्लेषित करते; डिस्कवर लिखित करत नाही, प्रतिकृती बनवत नाही किंवा समकालीकरणाची वाट पाहत नाही.

हे बहु-ग्राहक परिस्थितींमधील प्रणाली-सारण्यांच्या फुगण्याची समस्या सोडवते: दहा लाख सारण्यांमुळे दहा लाख भौतिक निर्देशिका-रांगा तयार होत नाहीत; क्लायंटला दिसणारे ऑब्जेक्ट नेहमीच सध्याच्या निर्देशिकेच्या अनुरूप असतात.

## स्कॅनिंग

`VirtualSysTableScan` ब्लॉक-आधारित प्रवाहातून रांगा आउटपुट करते. एन्युमरेशनदरम्यान मेमरी स्थिर राहते; `oid = X`, `attrelid = X` किंवा `(relnamespace, relname)` यांसारखे प्रेडिकेट्स एकदा `SYS_META_OID` बिंदू-शोधात विश्लेषित केले जातात आणि संपूर्ण नेमस्पेसचे ट्रॅव्हर्सल केले जात नाही.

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

`SessionAuth` मधील `RoleScope` भौतिक दृश्यता-क्षेत्र निर्धारित करते: डेटाबेस-स्तरीय भूमिका केवळ सध्याच्या डेटाबेसमध्ये वाचन-केवळ प्रवेश पाहतात; ग्राहक व्यवस्थापक संपूर्ण ग्राहकातील डेटा वाचू शकतात; क्लस्टर सुपरयुझर ग्राहकांच्या सीमा ओलांडू शकतात. ग्राहकांमधील विलगीकरण SQL `WHERE` वर अवलंबून नसते.

स्थिर शब्दकोश संकलन-काळात तयार केले जातात: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` इत्यादी; क्वेरींसाठी हीप मेमरी आवंटित केली जात नाही.

## निर्देशिका व्याप्ती

- मुख्य निर्देशिकेत PG 17/18/19 मधील स्तंभ-उत्क्रांतींचा समावेश आहे: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (सारणीच्या रो-सुरक्षा स्विच दर्शवते), `pg_attribute.attgenerated` तसेच गुप्त `tableoid` आणि `xmin`.
- अनुक्रम, निर्बंध, डीफॉल्ट मूल्ये, धोरणे आणि ट्रिगर्सचे OID एकाच स्नॅपशॉट-स्तरीय आवंटन-सारणीतून निश्चित क्रमाने तयार केले जातात: FNV-1a सीडसह रेषीय प्रोबिंग; आधीपासून संग्रहित OID जतन केले जातात आणि अनेक ऑब्जेक्ट्सचे OID कधीही पुनरावृत्त होत नाही.
- `pg_roles`, `pg_user`, `pg_authid` आणि `pg_db_role_setting` ग्राहक-भूमिका निर्देशिकेवरून संश्लेषित केले जातात: कनेक्शन-मर्यादा, वैधता-कालावधी आणि अनुमती-फ्लॅग भूमिकेच्या मेटाडेटामधून घेतले जातात; डेटाबेस आणि भूमिकेच्या टाइमआउट-मर्यादा अनुक्रमे सेटिंग-रांगांमध्ये प्रक्षेपित केल्या जातात; स्रोताकडून भूमिका-मेटाडेटा उपलब्ध नसल्यास सत्राच्या स्वतःच्या भूमिकेकडे परतले जाते.
- `pg_database.datconnlimit` डेटाबेसची कनेक्शन-मर्यादा दर्शवते; `0` (वारसा/अमर्यादित) हे `-1` मध्ये प्रतिबिंबित होते.
- निगराणी-व्ह्यूज pgAdmin 4 चे डॅशबोर्ड आणि ऑब्जेक्ट-ट्री व्यापतात: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` इत्यादी. `rolbypassrls` भूमिकेचे वास्तविक `BYPASSRLS` गुणधर्म दर्शवते; सुपरयुझरसाठी ते स्वतःच `true` होते.
- संपूर्ण `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` इत्यादी.
- `pg_trigger` फॉरेन-कीजवरून अंतर्गत ट्रिगर-रांगा तयार करते; `pg_policy`/`pg_policies` धोरण-आदेश, शिथिल किंवा निर्बंधित मोड आणि भूमिका-सूची प्रक्षेपित करतात; `pg_policies.schemaname` सारणीच्या मालक स्कीमावरून विश्लेषित केले जाते; `information_schema.triggers` आणि `information_schema.sequences` सारणी व अनुक्रम निर्देशिकांवरून वास्तविक वेळेत संश्लेषित केले जातात.

## बिलिंग व्ह्यूज

`pg_stat_tenant_usage` (9001) ते `pg_billing_current` (9005) ही केवळ-वाचनीय आभासी व्ह्यूज असून प्रत्येक ग्राहकासाठी शून्य स्टोरेज वापरतात.

`storage_byte_sec` मध्ये `u128` आणि स्थगित कन्व्हर्जन वापरले जाते: निष्क्रिय डेटाबेस रिकामे बकेट लिखित करत नाहीत; वाचनावेळी सध्याचे तार्किक आकार व गेलेले सेकंद यांचा गुणाकार केला जातो. `pg_stat_tenant_usage` एकाच ग्राहकातील सर्व दृश्यमान डेटाबेस एकाच रांगेत एकत्रित करते; `pg_billing_current` मधील `storage_gb_month` आणि `storage_gib_month` देखील कन्व्हर्ट केलेल्या बाइट-सेकंदांवर आधारित असतात.

## प्रणाली-फंक्शन्स

`SysFuncEval` हे `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` तसेच अनुमती आणि वर्णन-फंक्शन्स इत्यादींचे मूल्यांकन करते. ट्रिगर्स, रूल्स आणि पार्टिशन-डिस्क्रिप्टर्स `MetaSource` च्या ऐच्छिक मेथडद्वारे OID आधारे क्वेरी केले जातात; इंडेक्स आणि निर्बंध-शोध सत्राच्या दृश्यमान क्षेत्राचा समावेश करतात (ग्राहक व्यवस्थापक आणि क्लस्टर सुपरयुझर डेटाबेसच्या सीमा ओलांडू शकतात); माहिती उपलब्ध नसल्यास "सापडले नाही" चूक परत केली जाते. `pg_get_viewdef` व्ह्यूचे OID देखील स्वीकारते; `pg_database_size` सध्याच्या दृश्यमान डेटाबेसमध्ये शोध घेते आणि इंडेक्स-बाइट्सचाही समावेश करते. `set_config` मधील बदल त्याच सत्रात दृश्यमान होतात.
