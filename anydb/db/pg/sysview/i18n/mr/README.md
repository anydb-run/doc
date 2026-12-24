# anydb_sysview

PostgreSQL 19 ची आभासी प्रणाली-निर्देशिका: `pg_catalog` आणि `information_schema` वास्तविक वेळेत संश्लेषित करते; डिस्कवर लिखित करत नाही, प्रतिकृती बनवत नाही किंवा समकालीकरणाची वाट पाहत नाही.

हे अनेक संस्थांच्या परिस्थितीत प्रणाली-तालिकांच्या फुगळण्याची समस्या सोडवते: दहा लाख तालिका असल्यासही दहा लाख भौतिक सूची-ओळ तयार होत नाहीत; क्लायंटला दिसणारे ऑब्जेक्ट्स नेहमी सध्याच्या सूचीशी सुसंगत असतात.

## स्कॅनिंग

`VirtualSysTableScan` ब्लॉक-आधारित प्रवाहातून रांगा आउटपुट करते. एन्युमरेशनदरम्यान मेमरी स्थिर राहते; `oid = X`, `attrelid = X` किंवा `(relnamespace, relname)` यांसारखे प्रेडिकेट्स एकदा `SYS_META_OID` बिंदू-शोधात विश्लेषित केले जातात आणि संपूर्ण नेमस्पेसचे ट्रॅव्हर्सल केले जात नाही.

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

`SessionAuth` मधील `RoleScope` भौतिक दृश्यमान क्षेत्र ठरवते: डेटाबेस-स्तरीय भूमिका केवळ सध्याच्या डेटाबेसची वाचणी; संस्था-व्यवस्थापक संपूर्ण संस्थेची वाचणी; क्लस्टर-सुपरयुझर अनेक संस्थांमधील वाचणी. संस्थांमधील विलगीकरण SQL `WHERE` वर अवलंबून नसते.

स्थिर शब्दकोश संकलन-काळात तयार केले जातात: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` इत्यादी; क्वेरींसाठी हीप मेमरी आवंटित केली जात नाही.

## निर्देशिका व्याप्ती

- मुख्य निर्देशिकेत PG 17/18/19 मधील स्तंभ-उत्क्रांतींचा समावेश आहे: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (सारणीच्या रो-सुरक्षा स्विच दर्शवते), `pg_attribute.attgenerated` तसेच गुप्त `tableoid` आणि `xmin`.
- अनुक्रम, निर्बंध, डीफॉल्ट मूल्ये, धोरणे आणि ट्रिगर्सचे OID एकाच स्नॅपशॉट-स्तरीय आवंटन-सारणीतून निश्चित क्रमाने तयार केले जातात: FNV-1a सीडसह रेषीय प्रोबिंग; आधीपासून संग्रहित OID जतन केले जातात आणि अनेक ऑब्जेक्ट्सचे OID कधीही पुनरावृत्त होत नाही.
- `pg_roles`, `pg_user`, `pg_authid` आणि `pg_db_role_setting` यांचे संश्लेषण संस्था-भूमिका सूचीपासून होते: कनेक्शन कमाल मर्यादा, वैधता-कालावधी आणि अनुमती-चिन्हे भूमिकेच्या मेटाडेटापासून घेतली जातात; डेटाबेस आणि भूमिकेच्या टाइमआउट कमाल मर्यादा अनुक्रमे सेटिंग्ज-ओळींमध्ये प्रक्षेपित केल्या जातात; स्रोताने भूमिकेचे मेटाडेटा न दिल्यास सत्राच्या स्वतःच्या भूमिकेवर परतले जाते.
- `pg_database.datconnlimit` डेटाबेसची कनेक्शन-मर्यादा दर्शवते; `0` (वारसा/अमर्यादित) हे `-1` मध्ये प्रतिबिंबित होते.
- निगराणी-व्ह्यूज pgAdmin 4 चे डॅशबोर्ड आणि ऑब्जेक्ट-ट्री व्यापतात: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` इत्यादी. `rolbypassrls` भूमिकेचे वास्तविक `BYPASSRLS` गुणधर्म दर्शवते; सुपरयुझरसाठी ते स्वतःच `true` होते.
- संपूर्ण `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` इत्यादी.
- `pg_trigger` फॉरेन-कीजवरून अंतर्गत ट्रिगर-रांगा तयार करते; `pg_policy`/`pg_policies` धोरण-आदेश, शिथिल किंवा निर्बंधित मोड आणि भूमिका-सूची प्रक्षेपित करतात; `pg_policies.schemaname` सारणीच्या मालक स्कीमावरून विश्लेषित केले जाते; `information_schema.triggers` आणि `information_schema.sequences` सारणी व अनुक्रम निर्देशिकांवरून वास्तविक वेळेत संश्लेषित केले जातात.

## बिलिंग व्ह्यूज

`pg_stat_org_usage`（9001）ते `pg_billing_current`（9005）ही केवळ-वाचनीय आभासी दृश्ये असून प्रत्येक संस्थेसाठी शून्य स्टोरेज.

`storage_byte_sec` हे `u128` आणि विभाजित रूपांतरण वापरते: निष्क्रिय डेटाबेसमध्ये रिकामे बकेट लिहिले जात नाहीत; वाचणीदरम्यान सध्याचा तार्किक आकार आणि गेलेल्या सेकंदांचा गुणाकार केला जातो. `pg_stat_org_usage` एकाच संस्थेतील सर्व दृश्यमान डेटाबेस एका ओळीत एकत्रित करते; `pg_billing_current` मधील `storage_gb_month`, `storage_gib_month` ही मूल्येही रूपांतरणानंतरच्या बाइट-सेकंदांवर आधारित असतात.

## प्रणाली-फंक्शन्स

`SysFuncEval` हे `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, अनुमती आणि वर्णन-फंक्शन्स यांचे मूल्यांकन करते. ट्रिगर्स, नियमां आणि विभाजन-वर्णनांसाठी `MetaSource` च्या ऐच्छिक पद्धतींद्वारे OID नुसार क्वेरी केली जाते; इंडेक्स आणि बंधनांचा शोध सत्राच्या दृश्यमान कार्यक्षेत्रापुरता असतो (संस्था-व्यवस्थापक आणि क्लस्टर-सुपरयुझर अनेक डेटाबेसमध्ये शोधू शकतात); माहिती नसल्यास "सापडले नाही" त्रुटी परत केली जाते. `pg_get_viewdef` व्यूचे OIDही स्वीकारते; `pg_database_size` सध्या दृश्यमान असलेल्या डेटाबेसमध्ये शोध घेते आणि इंडेक्स-बाइट्सही मोजते. `set_config` द्वारे केलेले बदल त्याच सत्रात दृश्यमान होतात.
