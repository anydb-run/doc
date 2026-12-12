# anydb

`anydb`، anydb کا embedded engine crate ہے: یہ process کے اندر «ایک Infra/CDC/GC کور + N SQL ورکر کورز» کی ترتیب بناتا ہے، براہِ راست catalog، executor اور TiKV client کو کال کرتا ہے، اور PostgreSQL Wire کے encoding/decoding کو چھوڑ دیتا ہے۔

یہ دو اقسام کے مسائل حل کرتا ہے:

- application یا test کو ایک ہی process میں حقیقی multi-tenant SQL engine چلانے کی ضرورت ہو، بغیر network اور protocol overhead کے؛
- daemon process `anydbd` کو ایک قابلِِاعادہ runtime base کی ضرورت ہے: کور کا انتخاب، binding، cross-core invalidation broadcast، billing aggregation اور graceful shutdown سبھی یہاں مرتکز ہیں۔

## فوری آغاز

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ایک اور Infra کور شامل کریں، کل 3 کورز
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` کے لیے موجودہ thread میں صرف ایک instance slot ہوتا ہے۔ دوبارہ بنانے پر `Error::DuplicateInstance` واپس آتا ہے؛ پہلے instance کے destruct ہونے کے بعد اسے دوبارہ بنایا جا سکتا ہے۔

## بنیادی اقسام

- `AnyDbInstance`: اس میں ایک Infra کور اور `worker_core_cnt` ورکر کورز ہوتے ہیں؛ یہ کور کے انتخاب، منظم CDC invalidation broadcast، billing اور control queue کے لیے ذمہ دار ہے۔
- `SessionHandle`: `!Send` embedded SQL handle جو موجودہ reactor سے bound ہوتا ہے۔ statements کو `anydb_parser -> anydb_plan -> anydb_exec` کے ذریعے execute کیا جاتا ہے، virtual tables کو `anydb_sysview` تشکیل دیتا ہے، اور `EXPLAIN` کو `anydb_gen` render کرتا ہے؛ multi-table JOIN، `WHERE`، aggregation، window functions، `ORDER BY`، `MERGE`، `COPY ... TO`، `UPDATE`، `DELETE`، `ON CONFLICT`، explicit transactions اور extended protocol parameters سپورٹ کرتا ہے۔
- `PgTenantAuth`: `TenantPlane` پر مبنی login parsing اور connection admission؛ یہ TLS SNI، `tenant` parameter، `user@tenant` اور default tenant کے ترتیب کے مطابق routing کرتا ہے، اور `SYS_CONN_LEASE` کے ذریعے tenant/database/role کی تینوں سطحوں پر connection count کی حد لاگو کرتا ہے۔
- `EmbedSqlSession`: `SqlSessionSpi` کو implement کرتا ہے، تاکہ `pg/server` اسے PG Wire connection پر براہِ راست drive کر سکے۔
- `EmbedReplBackend`: `pg/repl` کے `ReplBackend` کو implement کرتا ہے؛ slots اور snapshot watermarks کو optimistic Percolator transactions کے ذریعے atomic compare-and-put کیا جاتا ہے، اور change stream ایک ہی keyspace کے CDC سے آتا ہے۔
- `UsageFlushMsg`: `Copy` billing slices جو `hio::chan` کے ذریعے ورکر کورز سے Infra کور کو بھیجی جاتی ہیں۔

## Feature gating

`pg` feature مکمل SQL execution chain، Tier-2، full-text search اور partitioning capabilities کو فعال کرتا ہے، نیز `sql/*`، `anydb_fts` اور `anydb_partition` جیسے dependencies بھی لاتا ہے؛ `mariadb`، `oracle` اور `valkey` فی الحال صرف اپنے متعلقہ `EngineModuleSpi` descriptors رجسٹر کرتے ہیں اور SQL stack شامل نہیں کرتے۔

اگر صرف non-PostgreSQL engine درکار ہو تو `--no-default-features --features valkey` (یا `mariadb`، `oracle`) استعمال کیا جا سکتا ہے: embedding layer صرف configuration، module descriptors، runtime metrics اور billing slices ظاہر کرتا ہے؛ `AnyDbInstance` اور `EmbedSqlSession` جیسے SQL types compile میں شامل نہیں ہوتے۔

## Configuration

`AnyDbConfig`، keyspace، کور انتخاب، work_mem، TiKV 9 tuning، gRPC compression، AutoID cache، TLS، billing flush اور cold-layer placeholder کو override کرتا ہے۔ اگر `pd_endpoint_li` خالی ہو تو process کے اندر deterministic mock cluster استعمال ہوتا ہے؛ اگر غیر خالی ہو تو یہ PD سے جڑتا ہے، keyspace کو parse یا create کرتا ہے، stores کو دریافت کرتا ہے اور حقیقی TiKV client قائم کرتا ہے۔

`tls_mode_explicit` ریکارڈ کرتا ہے کہ mode کو operator نے صراحتاً مقرر کیا تھا یا نہیں: صرف inferred mode کو certificates مکمل ہونے پر `allow` میں upgrade کیا جاتا ہے؛ explicit `disabled` جوں کا توں رہتا ہے۔ `auto_create_keyspace` یہ کنٹرول کرتا ہے کہ keyspace موجود نہ ہونے پر اسے create کیا جائے یا نہیں۔

اہم قیود:

- `default_tenant_timeout` صرف `CREATE TENANT` کے creation phase کا template ہے؛ ڈیفالٹ `0` کا مطلب ہے کوئی حد نہیں۔ runtime پر کوئی global hard timeout موجود نہیں۔
- session timeout کا حساب tenant، database، role اور session کی چار سطحوں میں سے غیر صفر کم ترین قدر سے لگایا جاتا ہے؛ `SET ... = 0` یا بہت بڑی قدر بھی بالائی سطح کی غیر صفر حد کو عبور نہیں کر سکتی۔
- `autoid` کے ڈیفالٹ اقدار: `max_entry = 65536`، `ttl_ms = 60000`، `min_step = 8`، `max_step = 32768`، `max_step_i32 = 4096`۔
- `cold_store` کا ڈیفالٹ قدر `None` ہے۔

## بیان کے عمل درآمد کی معنویت

- ایک `SimpleQuery` میں متعدد بیانات شامل ہو سکتے ہیں: `execute_simple` parser کے بتائے ہوئے بیان کی حدوں کے مطابق ہر بیان کو یکے بعد دیگرے execute کرتا ہے، ہر بیان کی آؤٹ پٹ واپس کرتا ہے، اور پہلے ناکام بیان پر عمل روک دیتا ہے۔ واضح ٹرانزیکشن میں ناکامی موجودہ ٹرانزیکشن کو roll back کر کے اسے `Failed` حالت میں لے جاتی ہے۔ `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` موجودہ ٹرانزیکشن کے اندر سیو پوائنٹ کی گہرائی کو برقرار رکھتے ہیں؛ ٹرانزیکشن کے باہر استعمال پر `25P01` واپس آتا ہے۔ `BEGIN ISOLATION LEVEL ...` درخواست کردہ isolation level کے مطابق ٹرانزیکشن شروع کرتا ہے؛ سیریلایزڈ ٹرانزیکشن میں write skew کو commit کے وقت predicate validation کے ذریعے مسترد کر کے `40001` واپس کیا جاتا ہے۔
- پینڈنگ Portal پہلی `Execute` پر تمام rows کو materialize کر کے cache کرتا ہے؛ بعد کی `Execute` operations صرف offset-based slices استعمال کرتی ہیں اور DML دوبارہ execute نہیں کرتیں۔ Timeout کا چیک binding سے پہلے کیا جاتا ہے۔
- Data-modifying CTE پہلے `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` execute کرتا ہے، واپس آنے والی rows کو `VALUES` relation کے طور پر materialize کرتا ہے، اور پھر main statement execute کرتا ہے؛ `RETURNING` کے بغیر modifying CTEs سپورٹ نہیں ہوتیں۔ implicit transaction کے تحت پورا statement ایک ہی transaction میں commit ہوتا ہے۔
- SQL کرسر `DECLARE ... CURSOR FOR` کے ذریعے ٹرانزیکشن کے اندر مادی شکل اختیار کرتا ہے؛ `FETCH`/`MOVE`، `NEXT`، `PRIOR`، `FIRST`، `LAST`، `ALL`، `FORWARD` اور `BACKWARD` کی حمایت کرتے ہیں، جبکہ `CLOSE` ایک یا تمام کرسرز بند کرتا ہے۔ کمیٹ یا رول بیک کے وقت غیر محفوظ کرسرز بند ہو جاتے ہیں، جبکہ `WITH HOLD` پر `0A000` واپس ملتا ہے۔
- `now()`، `current_timestamp` وغیرہ جیسے اسٹیٹمنٹس کے وقت کا قدر اسی اسٹیٹمنٹ کی تمام سطروں اور ایکسپریشنز میں یکساں رہتا ہے۔
- غیر `RETURNING` DML بھی حقیقی طور پر متاثرہ سطروں کی تعداد کے مطابق `INSERT 0 N`، `UPDATE N` اور `DELETE N` پیدا کرتا ہے۔
- `ON CONFLICT DO UPDATE` متصادم سطر سے شروع ہو کر صرف `SET` کالمز کو اوور رائٹ کرتا ہے؛ `EXCLUDED` اور ٹارگٹ ٹیبل کے کالمز دونوں ایکسپریشنز میں بیک وقت شامل ہو سکتے ہیں۔ `anydb.on_conflict_defer_autoid` فعال ہونے پر پہلے پرائمری کی اور یونیک انڈیکس کے تصادم کی جانچ کی جاتی ہے، پھر AutoID مختص کیا جاتا ہے؛ تحریر ناکام ہونے پر آخری مختص کردہ قدر واپس کر دی جاتی ہے۔ ایک ہی کمانڈ میں اسی تصادمی ہدف پر دوسری بار ٹکرانے پر `21000` واپس ملتا ہے، جبکہ `DO UPDATE`، `DO SELECT` اور `MERGE` ہر ایک PostgreSQL کے اصل پیغام کو اپنے ساتھ رکھتا ہے۔

## Tier-2 صلاحیتیں

`SessionHandle` پلانر سے پہلے توسیعی اسٹیٹمنٹس کے ایک مجموعے کو سنبھالتا ہے:

- `DO $$ ... $$`، `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`، `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`، `CALL` اور بے پیرامیٹر `SELECT func()` کو `anydb_plpgsql` کمپائل کرکے اجرا کرتا ہے۔ موجودہ ہوسٹ صرف کنٹرول فلاؤ، اسیائنمنٹ، `RAISE` اور ایکسپریشنز اجرا کرتا ہے؛ فنکشن باڈی میں ضم شدہ SQL پر `0A000` واپس آتا ہے۔
- `CREATE TRIGGER` / `DROP TRIGGER`، `anydb_trigger` کے ڈسکرپٹر رجسٹر کرتے ہیں؛ `INSERT`/`UPDATE`/`DELETE` سے پہلے اور بعد میں ایونٹ کے مطابق ایک ایک بار اسٹیٹمنٹ لیول کے `BEFORE`/`AFTER` ٹرگرز ٹرگر ہوتے ہیں۔ سادہ اور توسیعی کیری دونوں ایک ہی ٹرگر پاتھ استعمال کرتے ہیں، جبکہ رور لیول اور ٹرانزیشن ٹیبل ٹرگرز کے لیے ابھی بھی ایکزیکیوٹر کا رور پائپ لائن درکار ہے۔
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`، `anydb_partition` ڈائریکٹری بناتا ہے، جبکہ `partition_for(table, key)` متعلقہ فزیکل پارٹیشن واپس کرتا ہے۔
- `to_tsvector(...) @@ to_tsquery(...)` براہِ راست `anydb_fts` کے ذریعے قدر کیا جاتا ہے؛ پیرامیٹرز کو بالائی سطح کے کموں پر تقسیم کیا جاتا ہے، جبکہ اسٹرنگز کے اندر موجود کموں کو الگ نہیں کیا جاتا۔ `LISTEN`/`UNLISTEN`/`NOTIFY` انجن کے اندر موجود سیشن لسننگ ٹیبل کے ذریعے تقسیم کیے جاتے ہیں، اور `take_notification_li()` انہیں نکال کر پہنچاتا ہے۔ `NOTIFY` صرف ٹرانزیکشن کی کمیٹ پر پہنچایا جاتا ہے؛ رول بیک یا اسٹیٹمنٹ ناکامی پر عارضی اندراج خارج کر دیا جاتا ہے۔ `rls_visible(table, cmd, ...)`، `RlsPolicy`/`RlsPlan` کے ذریعے رور کی مرئیت کا تعین کرتا ہے۔

## ٹوپولوجی اور بندش

`new()`، `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` کے ذریعے کارڈ منتخب کرتا ہے؛ اگر `pin_cpu_li` غیر خالی ہو تو `Placement::PinList` استعمال کیا جاتا ہے۔ محدود کنٹینر میں CPU بائنڈنگ مسترد ہونے پر منتخب کردہ کارڈ برقرار رکھا جاتا ہے اور ایک واضح انتباہ ریکارڈ کیا جاتا ہے۔

`run_topology()`، `hio::run_each` کے ذریعے حقیقی `N + 1` بائنڈڈ تھریڈز شروع کرتا ہے: ہر تھریڈ اندر `pin_verify` کال کرتا ہے، Infra کارڈ تمام ورک کارڈز کے `CoreState` جمع کرتا ہے، `ChangeWatcher` سے الگ کیے گئے ریسیو اینڈ پوائنٹس متعلقہ ورک کارڈز کو سونپتا ہے، بلنگ سلائسز کو مضبوطی سے کمپیکٹ کرتا ہے، اور حقیقی کلسٹر پر GC سیف پوائنٹس آگے بڑھاتا ہے۔ ہر ورک کارڈ الگ انجن قائم کرتا ہے اور کالر کی فراہم کردہ ورک لوپ چلاتا ہے۔

Infra کارڈ منفرد طور پر آرڈر شدہ catalog CDC پائپ لائن، GC کوآرڈینیشن اور بلنگ کمپیکشن سنبھالتا ہے؛ ورک کارڈز کے درمیان قابلِ تحریر بزنس اسٹیٹ شیئر نہیں کیا جاتا۔ `CdcPipeline` کمیٹ شدہ تبدیلیوں کو مختصر `InvalidationKey` میں پروجیکٹ کرتا ہے، جبکہ `ChangeWatcher` انہیں کمیٹ کے ترتیب کے مطابق ہر ورک کارڈ کے catalog، ٹیننٹ، AutoID اور پارٹیشن اِن ویلیڈیشن پروسیسرز تک پہنچاتا ہے۔ ورک کارڈ کا رِنگ کویو مکمل ہونے پر تمام اِن ویلیڈیشنز کو ایک ہی بار میں ضم کر دیا جاتا ہے؛ بحالی کے بعد دوبارہ پہنچایا جاتا ہے اور پیکیٹس خاموشی سے ضائع نہیں کیے جاتے۔ ایمبیڈڈ سنگل تھریڈ ایسیمبلی اور `run_topology` ایک ہی `ChangeWatcher` اینڈ پوائنٹس استعمال کرتے ہیں۔

سنگل اِنسٹانس اسلاٹ ایک پراسیس لیول ایٹمی نشان ہے: اسی پراسیس میں دوسرا انسٹانس `Error::DuplicateInstance` واپس کرتا ہے، جبکہ پہلے انسٹانس کے ڈسٹرکٹر کے بعد نشان آزاد ہو جاتا ہے۔ `shutdown()` کام وصول کرنا بند کرتا ہے اور اس نشان کو آزاد کرتا ہے؛ کوئی باقی ہینڈل نہیں رہتی۔
