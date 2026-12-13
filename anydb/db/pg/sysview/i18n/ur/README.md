# anydb_sysview

PostgreSQL 19 کا ورچوئل سسٹم ڈائریکٹری: حقیقی وقت میں `pg_catalog` اور `information_schema` کو تیار کرتا ہے، نہ ڈسک پر لکھتا ہے، نہ نقل کرتا ہے، نہ ہم وقت سازی کا انتظار کرتا ہے۔

یہ ملٹی ٹیننٹ حالات میں سسٹم ٹیبلز کے پھولنے کے مسئلے کو حل کرتا ہے: دس لاکھ ٹیبلز سے دس لاکھ فزیکل ڈائریکٹری سطریں پیدا نہیں ہوتیں، اور کلائنٹ کو نظر آنے والی آبجیکٹس ہمیشہ موجودہ ڈائریکٹری سے مطابقت رکھتی ہیں۔

## اسکین

`VirtualSysTableScan` قطعات کی بنیاد پر سطریں اسٹریمنگ انداز میں آؤٹ پٹ کرتا ہے۔ انومریشن کے دوران میموری مستقل رہتی ہے؛ پریڈیکیٹس `oid = X`، `attrelid = X` یا `(relnamespace, relname)` کو `SYS_META_OID` کی ایک نقطہ وار تلاشی میں تحلیل کیا جاتا ہے، پورا نامی اسپیس نہیں گھمایا جاتا۔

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

`SessionAuth` کا `RoleScope` فزیکل طور پر نظر آنے والے دائرۂ کار کا تعین کرتا ہے: ڈیٹا بیس سطح کے رولز صرف موجودہ ڈیٹا بیس کو پڑھ سکتے ہیں، ٹیننٹ ایڈمنسٹریٹر پورے ٹیننٹ کو پڑھ سکتے ہیں، اور کلسٹر سپر یوزرز متعدد ٹیننٹس تک رسائی رکھتے ہیں۔ ٹیننٹس کے درمیان علیحدگی SQL کے `WHERE` پر منحصر نہیں ہے۔

اسٹیٹک ڈکشنریز کمپائل ٹائم پر تیار کی جاتی ہیں: `pg_type`، `pg_proc`، `pg_operator`، `pg_am`، `pg_cast`، `pg_language`، `pg_collation`، `pg_tablespace` وغیرہ؛ ان کی تلاش میں ہیپ میموری الاٹ نہیں ہوتی۔

## ڈائریکٹری کی کوریج

- مرکزی ڈائریکٹری میں PG 17/18/19 کے کالمی ارتقا شامل ہیں: `pg_constraint.contype = 'n'`، `conenforced`، `conperiod`، `pg_database.datlocale`، `pg_class.relallfrozen`، `pg_class.relrowsecurity` جو ٹیبل کے رو سکیورٹی سوئچ کو ظاہر کرتا ہے، `pg_attribute.attgenerated`، نیز ضمنی `tableoid` اور `xmin`۔
- سیکوئنسز، کنسٹرینٹس، ڈیفالٹس، پالیسیز اور ٹریگرز کے OID ایک ہی اسنپ شاٹ سطح کی الاٹمنٹ ٹیبل سے مقررہ ترتیب میں تیار کیے جاتے ہیں: FNV-1a سیڈ کے ساتھ لینیئر پروبنگ؛ پہلے سے محفوظ OIDz برقرار رکھی جاتی ہیں، اس لیے متعدد آبجیکٹس کی OIDz کبھی دوبارہ استعمال نہیں ہوتیں۔
- `pg_roles`، `pg_user`، `pg_authid` اور `pg_db_role_setting` کو ٹیننٹ رولز کی ڈائریکٹری سے تیار کیا جاتا ہے: کنکشن کی حد، مدتِ اعتبار اور اجازتی فلیگز رول میٹا ڈیٹا سے لیے جاتے ہیں، جبکہ ڈیٹا بیس اور رولز کی ٹائم آؤٹ حدود کو الگ الگ سیٹنگ سطریں دکھائی جاتی ہیں؛ اگر ماخذ رول میٹا ڈیٹا فراہم نہ کرے تو سیشن کے اپنے رول پر واپسی کی جاتی ہے۔
- `pg_database.datconnlimit` ڈیٹا بیس کی کنکشن حد کو ظاہر کرتا ہے؛ `0` (وراثت/بغیر حد کے) کو `-1` میں تبدیل کیا جاتا ہے۔
- مانیٹرنگ ویوز pgAdmin 4 کے ڈیش بورڈ اور آبجیکٹ ٹری کو کور کرتی ہیں: `pg_stat_activity`، `pg_stat_gssapi`، `pg_stat_ssl`، `pg_stat_database`، `pg_stat_all_tables`، `pg_statio_all_*`، `pg_statio_all_sequences`، `pg_stat_replication`، `pg_stat_subscription`، `pg_stat_subscription_stats` وغیرہ۔ `rolbypassrls` رول کے حقیقی `BYPASSRLS` خصوصیت کو ظاہر کرتا ہے؛ سپر یوزرز کے لیے یہ `true` پر واپس آتا ہے۔
- `information_schema` کا مکمل مجموعہ: `tables`، `columns`، `views`، `schemata`، `table_constraints`، `key_column_usage`، `routines`، `parameters`، `triggers`، `sequences` وغیرہ۔
- `pg_trigger` فارن کیز سے اندرونی ٹریگر سطریں تیار کرتا ہے؛ `pg_policy`/`pg_policies` پالیسی احکامات، نرم یا سخت موڈ اور رولز کی فہرست کو پروجیکٹ کرتے ہیں، جبکہ `pg_policies.schemaname` ٹیبل کے ماڈل سے تحلیل ہوتا ہے؛ `information_schema.triggers` اور `information_schema.sequences` ٹیبلز اور سیکوئنسز کی ڈائریکٹریوں سے حقیقی وقت میں تیار کیے جاتے ہیں۔

## بلنگ ویوز

`pg_stat_tenant_usage` (9001) سے `pg_billing_current` (9005) تک تمام صرف پڑھنے کے قابل ورچوئل ویوز ہیں، ہر ٹیننٹ کے لیے صفر اسٹوریج۔

`storage_byte_sec`، `u128` اور ملتوی منتقلی استعمال کرتا ہے: غیر فعال ڈیٹا بیس خالی بکٹس نہیں لکھتے، جبکہ پڑھنے کے وقت موجودہ منطقی سائز کو گزرے ہوئے سیکنڈز سے ضرب دیا جاتا ہے۔ `pg_stat_tenant_usage` ایک ہی ٹیننٹ کے تمام نظر آنے والے ڈیٹا بیسز کو ایک سطر میں یکجا کرتا ہے؛ `pg_billing_current` کے `storage_gb_month` اور `storage_gib_month` بھی منتقلی کے بعد حاصل ہونے والے بائٹ سیکنڈز کی بنیاد پر شمار کیے جاتے ہیں۔

## سسٹم فنکشنز

`SysFuncEval`، `version()`، `current_database()`، `current_setting()`، `set_config()`، `format_type()`، `pg_get_expr()`، `pg_get_viewdef()`، `pg_get_triggerdef()`، `pg_get_ruledef()`، `pg_get_partkeydef()`، `pg_get_partbounddef()`، `pg_size_pretty()`، اجازتی اور وضاحتی فنکشنز وغیرہ کو ایوالیویٹ کرتا ہے۔ ٹریگرز، رولز اور پارٹیشنز کے ڈسکرپٹرز کو `MetaSource` کے اختیاری طریقوں کے ذریعے OID کے مطابق تلاش کیا جاتا ہے؛ انڈیکسز اور کنسٹرینٹس کی تلاش سیشن کے نظر آنے والے دائرۂ کار کو کور کرتی ہے (ٹیننٹ ایڈمنسٹریٹرز اور کلسٹر سپر یوزرز متعدد ڈیٹا بیسز تک رسائی رکھتے ہیں)، موجود نہ ہونے کی صورت میں `not found` ایرر واپس آتا ہے۔ `pg_get_viewdef` ویو OID بھی قبول کرتا ہے؛ `pg_database_size` موجودہ نظر آنے والے ڈیٹا بیس میں تلاش کرتا ہے اور انڈیکس بائٹس بھی شامل کرتا ہے۔ `set_config` کی ترمیمیں اسی سیشن کے اندر نظر آتی ہیں۔
