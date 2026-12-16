# anydb_pg_repl

تكرار منطقي ثنائي الاتجاه بين PostgreSQL 19 القياسية و TiKV.

يُحوِّل الاتجاه الصادر أحداث التقاط التغييرات (CDC) من TiKV إلى صيغة `pgoutput` (v1–v4)، فيمكن لنسخة PostgreSQL 19 غير معدَّلة تشغيل `CREATE SUBSCRIPTION` ضد `anydb` مباشرةً.

يستهلك الاتجاه الوارد خادمًا أوليًا قياسيًًا، ويحافظ على أعمدة TOAST غير المعدَّلة، ويضع علامة على كل عملية كتابة لمنع ردة فعل CDC الصادر بإرجاعها إلى الخادم الأساسي.

## الصادر

يُرجِع `LsnTsoCodec` طابعَ التزام TiKV الزمني إلى ثلاثة مواضع في PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

يشكّل هذا الترميز ترتيبًا كليًا على النصف السفلي من 59 بت من TSO. عند الإقلاع، يرفض `assert_commit_ts` أي طوابع زمنية خارج النافذة المسموح بها.

لا يتجاوز `PrimaryKeepalive.wal_end` قيمة `(min_unflushed_commit_ts - 1) << 1`؛ لا تعترف نبضات الإحياء بأي معاملات لم تُسلَّم بعد إلى النسخة.

يتعامل `ReplHandlerSpi` مع أوامر `IDENTIFY_SYSTEM` و`TIMELINE_HISTORY` و`CREATE_REPLICATION_SLOT` و`DROP_REPLICATION_SLOT` و`READ_REPLICATION_SLOT` و`START_REPLICATION ... LOGICAL`. يُعيَّن `systemid` إلى `hash64(pd_cluster_id, keyspace_id)` دون الكشف عن هوية PD.

تمرّ خيارات `streaming` و`two_phase` و`messages` في `START_REPLICATION` كما هي دون تغيير إلى `StreamSetup` وبثّ النشر. يتطلب `streaming` قيمة `proto_version` ≥ 2؛ ويتطلب `two_phase` قيمة ≥ 3 وأن يكون `two_phase` مفعَّلاً عند إنشاء الفتحة، وإلا فسيُعاد خطأ بروتوكول.

تُكتب حالة الفتحة إلى `SYS_REPL_SLOT`؛ يزيد الجيل الإيجاري بشكل أحاديّ. الاستحواذ والاعتماد والإطلاق جميعها عمليات كتابة بمقارنة-وضمّ مقابل الصفّ المقروء سابقًا، فلا يمكن لعمّالَين الفوز بنفس الجيل في آنٍ واحد؛ يستلم العامل القديم `LeaseFenced` ولن يُبدِّل موضعًا تمّ اعتماده مسبقًا. يستدعي كل `StandbyStatusUpdate` خدمة PD `SetGCBarrier` بقيمة `confirmed_commit_ts - 1` لتثبيت حاجز GC، مُعرَّفًا ببادئة فضاء المفاتيح `anydb_ks{id}_slot_{id}`.

تخزّن `SYS_REPL_SNAPSHOT` سجلات على مستوى العنقدة من نوع `SNAPSHOT 'export' | 'use' | 'nothing'`، حتى يمكن لعميل `tablesync` على أي نواة قراءة `snapshot_ts` نفسه. عند تصدير اللقطة، تُسجَّل نقطة أمان لخدمة PD أيضًا لمنع استرداد الذاكرة التلقائي من `COPY` الأولي قبل اكتماله.

## الإطار

يُدمج `ResolvedHeap` تيارات البيانات مع أحداث `SYS_META_OBJ` / `SYS_DDL_JOB` في تسلسل واحد مرتّب حسب `(commit_ts, start_ts)`.

- يُصدر وضع A أمر `TRUNCATE` رسالة `Truncate ('T')` عند طابع وقت التزامن الخاص به، حاملاً بتّات خيارات `CASCADE` و`RESTART IDENTITY` للبيان، ويسجّل النطاقات القديمة المُنهِيّة، ويكبت مفتاح الحذف المؤجَّل الخاص بـ`old_scope_id`.
- أنواع الامتداد (`i8..u128`، `vector`) تُرسل `Type ('Y')` قبل أول `Relation ('R')` يُشير إليها.
- يُعيّن `Relation` علم مفتاح رئيسي `0x01` فقط؛ أما قيود `NOT NULL` والقيم الافتراضية فيوفّرها دليل النسخ.
- تُبحث قيمة `OldValue` التي لم تُعثر عليها (cold-miss) عند `commit_ts - 1`؛ وإن لم تُعثر عليها ما زالت، فسيُرفع خطأ—لا تُعامل التحديثات أبدًا كمُدخلات.
- سجلات الإلغاء في v4 تحمل 24 بايت من `abort_lsn` / `abort_time`.
- تُصدر المعاملات سطرًا بعد سطر؛ تُفرَّغ طابور الإرسال بين الأسطر، ولا يُخزَّن في تيار واحد سوى 64 ميغابايت كحدّ أقصى (`ReplConfig::max_buffer_len`).

## المستقبَل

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

يقبل `SslMode` القيم `disable` و`allow` و`prefer` و`require` و`verify-ca` و`verify-full`.

يُنفّذ `PgReplSubscriber` بشكل متسلسل أوامر `IDENTIFY_SYSTEM` ثم `CREATE_REPLICATION_SLOT` ثم `COPY` الأولي ثم `START_REPLICATION ... (origin 'none', proto_version '4')`. يُمثّل `applied_lsn` آخر موضع التزامن المُثبَّت، ويمكن للمتصل حفظه ثم تمريره إلى `resume_from` بعد إعادة الاتصال.

يطبّق `InboundState` الرسائل المستقبَلة على `InboundSink`. يسجّل `Origin` أحدث موضع مصدر علوي ويستهلكه؛ أما `Message` فيُستهلك دون تعديل الحالة؛ ويفتح `BeginPrepare` معاملة على مرحلتين، وتُفوّض `Prepare` إلى `InboundSink::prepare`. عند encountering عمود `'u'`، يُقرأ السطر الحالي أولًا من TiKV وتُعاد كتابة القيمة الأصلية—لا يُكتب أبدًا كـ`NULL`.

يستقبل خطاف الثبات أيضًا `session_replication_role = replica`؛ ويُلصق المحرّك على كل معاملة علامة `REPL_INBOUND_SOURCE = 1`، والتي، مع `filter_loop` الصادر، تُشكّل حلقة صفريّة ثنائية الاتجاه.

## حدّ الخلفية

يُمثّل `ReplBackend` عقد التخزين الوحيد. تُنفّذ طبقة النشره من خلال عميل نطاق مفاتيح، وذاكرة تخزين مؤقتة للدليل، وعميل PD؛ أما `pg/repl` فيتواجد تحت `pg/server` ويعتمد حصريًا على `pg/spi`.

يتنفّذ `PgReplService` واجهة `ReplHandlerSpi`. يبقى الاتصال محتجزًا من جانب الخادم، الذي يمزج ويُوجّه أوامر SQL وأوامر التكرار وفق متطلبات `tablesync` في PostgreSQL 19.

## القيود

- تُرفَض أوامر التكرار الفيزيائي (`BASE_BACKUP`، `UPLOAD_MANIFEST`).
- يُرفَض أمر `DELETE` على الجداول ذات `REPLICA IDENTITY NOTHING`: لا يستطيع `pgoutput` تقديم سلسلة المفاتيح.
- يحاول وضع `prefer` استخدام TLS أولاً ولا يعود إلى النص العاري إلا عندما يرفض الخادم الترقية؛ أما وضع `allow` فيحاول النص العاري أولاً ويعيد المحاولة مع TLS عندما يرفض الخادم النص العاري. لا تُعاد المحاولة عند فشل المصادقة.
- المحرك منفصل عن الخلفية؛ الاختبار الشامل من الطرف إلى الطرف لكيفّ TiKV مع حاوية PostgreSQL 19 يقع ضمن طبقة النشر والتكامل.
