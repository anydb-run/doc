# anydb_pg_repl

نسخ منطقي ثنائي الاتجاه بين PostgreSQL 19 القياسي وTiKV.

في الاتجاه الصادر، يحوّل TiKV CDC إلى `pgoutput` الإصدار v1–v4، ويمكن لقاعدة PostgreSQL 19 التابعة غير المعدّلة تنفيذ `CREATE SUBSCRIPTION` مباشرةً على `anydb`.

في الاتجاه الوارد، تُستهلك البيانات من القاعدة الرئيسية القياسية مع الاحتفاظ بأعمدة TOAST غير المتغيّرة، وتُوسَم كل عملية كتابة لتجنّب أن يعيد CDC الصادر الكتابة إلى القاعدة الرئيسية.

## الاتجاه الصادر

`LsnTsoCodec` يربط طابع TiKV الزمني للإرسال بثلاثة مواضع في PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

يُشكّل هذا الربط ترتيبًا كليًا على 59 بتًا الدنيا من TSO. وعند التشغيل، ترفض `assert_commit_ts` الطوابع الزمنية الخارجة عن النافذة.

`PrimaryKeepalive.wal_end` لا يتجاوز `(min_unflushed_commit_ts - 1) << 1`، لذا لن تؤكّد نبضات القلب معاملات لم تصل بعد إلى القاعدة التابعة.

`ReplHandlerSpi` يتعامل مع `IDENTIFY_SYSTEM` و`TIMELINE_HISTORY` و`CREATE_REPLICATION_SLOT` و`DROP_REPLICATION_SLOT` و`READ_REPLICATION_SLOT` و`START_REPLICATION ... LOGICAL`. ويُستخرج `systemid` من `hash64(pd_cluster_id, keyspace_id)` من دون الكشف عن مُعرّف PD.

تُمرَّر خيارات `streaming` و`two_phase` و`messages` الخاصة بـ`START_REPLICATION` كما هي إلى `StreamSetup` وإلى تدفق النشر. تتطلب `streaming` أن يكون `proto_version` 2 على الأقل، وتتطلب `two_phase` أن يكون 3 على الأقل وأن يكون قد فُعّل عند إنشاء الخانة؛ وإلا يُرجع خطأ في البروتوكول.

تُكتب حالة الخانة في `SYS_REPL_SLOT`، وتزداد فترة صلاحية الاستئجار بشكل رتيب. وتُنفَّذ عمليات الحصول والتأكيد والإفراج جميعها كعمليات `compare-and-put` على الصفوف المقروءة، لذلك لا يمكن لـworkerين الفوز بنفس الفترة في الوقت نفسه؛ ويحصل الـworker القديم على `LeaseFenced` من دون الكتابة فوق الموضع المؤكَّد. وفي كل `StandbyStatusUpdate`، يُستدعى `SetGCBarrier` في PD باستخدام `confirmed_commit_ts - 1` لوضع حاجز GC، ويُحدَّد الحاجز بالبادئة الخاصة بـkeyspace: `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` يحفظ على مستوى العنقود سجلات `SNAPSHOT 'export' | 'use' | 'nothing'`، ويمكن لأي `tablesync` worker في أي نواة قراءة نفس `snapshot_ts`. وعند تصدير اللقطة، يُسجَّل أيضًا نقطة أمان لخدمة PD لتجنّب استعادة البيانات بواسطة GC قبل اكتمال `COPY` الأولية.

## الإطارات

`ResolvedHeap` يدمج تدفق البيانات وحدثي `SYS_META_OBJ` / `SYS_DDL_JOB` في تسلسل واحد وفق `(commit_ts, start_ts)`.

- في النمط A، تُصدر عملية `TRUNCATE` عند طابعها الزمني الخاص للإرسال أمر `Truncate ('T')`، مع أعلام خيارات `CASCADE` و`RESTART IDENTITY` الخاصة بالعبارة، وتسجّل النطاقات القديمة المتقاعدة، وتحجب مفاتيح الحذف المتأخرة الخاصة بـ`old_scope_id`.
- تُرسَل أنواع الامتدادات (`i8..u128` و`vector`) كـ`Type ('Y')` قبل أول `Relation ('R')` تشير إليها.
- `Relation` يحدّد فقط علامة المفتاح الأساسي `0x01`؛ أما `NOT NULL` والقيم الافتراضية فتوفّرها أدلة القاعدة التابعة.
- `OldValue` المفقودة في البداية تُسترجع بالبحث عند `commit_ts - 1`؛ وإذا ظلت مفقودة، يُرجع خطأ، ولا يُعامل التحديث أبدًا كإدراج.
- تحمل سجلات الإلغاء في الإصدار v4 `abort_lsn` / `abort_time` بحجم 24 بايت.
- تُنتج المعاملات صفًا تلو الآخر، وتُفرَّغ طابورة الإرسال بين كل صفين، مع تخزين ما لا يزيد عن 64 MiB مؤقتًا في التدفق الواحد (`ReplConfig::max_buffer_len`).

## الاتجاه الوارد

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

`SslMode` يقبل `disable` و`allow` و`prefer` و`require` و`verify-ca` و`verify-full`.

`PgReplSubscriber` ينفّذ بالتتابع `IDENTIFY_SYSTEM` و`CREATE_REPLICATION_SLOT` و`COPY` الأولية و`START_REPLICATION ... (origin 'none', proto_version '4')`. ويقدّم `applied_lsn` آخر موضع إرسال تم تثبيته على القرص، ويمكن للطرف المستدعي حفظه وإرساله لاحقًا إلى `resume_from` بعد إعادة الاتصال.

`InboundState` يطبّق الرسائل المستلمة على `InboundSink`. ويسجّل `Origin` أحدث موضع للمصدر العلوي ويستهلكه، بينما يُستهلك `Message` من دون تغيير الحالة. ويفتح `BeginPrepare` معاملة ثنائية المرحلة، ثم يُمرَّر `Prepare` إلى `InboundSink::prepare`. وعند مواجهة عمود `'u'`، تُقرأ قيمة TiKV الحالية أولًا ثم تُكتب قيمتها الأصلية من جديد، من دون كتابتها كـ`NULL` أبدًا.

عندما يتلقى خطاف التثبيت على القرص أيضًا `session_replication_role = replica`، يوسّم المحرك كل معاملة بـ`REPL_INBOUND_SOURCE = 1`، ما يكوّن مع `filter_loop` الصادر حلقة ثنائية الاتجاه خالية من التكرار.

## حدود الواجهة الخلفية

`ReplBackend` هو العقد التخزيني الوحيد. وتنفّذ طبقة النشره باستخدام عميل keyspace وذاكرة الأدلة المؤقتة وعميل PD؛ أما `pg/repl` فيقع تحت `pg/server` ولا يعتمد إلا على `pg/spi`.

`PgReplService` ينفّذ `ReplHandlerSpi`، بينما يحتفظ الخادم بالاتصال، ويتولى مزج توجيهات SQL وتوجيهات النسخ وفق متطلبات `tablesync` في PostgreSQL 19.

## القيود

- تُرفض أوامر النسخ المادي (`BASE_BACKUP`، `UPLOAD_MANIFEST`).
- تُرفض عمليات `DELETE` على الجداول التي تستخدم `REPLICA IDENTITY NOTHING`: لا يستطيع `pgoutput` توفير صف المفاتيح.
- يستخدم `prefer` بروتوكول TLS أولاً، ولا يعود إلى النص العادي إلا إذا رفض الخادم الترقية؛ بينما يستخدم `allow` النص العادي أولاً، وإذا رفض الخادم النص العادي فيعيد المحاولة باستخدام TLS. لا تُعاد المحاولة عند فشل المصادقة.
- تم فصل المحرك عن الواجهة الخلفية؛ واختبارات الطرف إلى الطرف لمهايئ TiKV مع حاوية PostgreSQL 19 تنتمي إلى طبقة النشر والتكامل.
