# anydb_parser

واجهة PostgreSQL 19 الأمامية للغة SQL: أداة تحليل معجمي DFA لمسح واحد، و`AstArena` مسطّحة، ومحلل نزولي تكراري.

تغطي الاستعلامات وعمليات DML وDDL والأذونات والمعاملات وجمل التشخيص وتوسعات تعدد المستأجرين وأوامر النسخ المنطقي، كما توفر أنواع الأعداد الصحيحة الممتدة `i8`..`u128` والمعاملات `$n` و`:name`.

تُستعار المعرّفات والقيم الحرفية مباشرةً من الشيفرة المصدرية، بينما تُصنَّف الكلمات المفتاحية باستخدام جدول `phf` في وقت الترجمة؛ وتُخزَّن عُقد الجمل والتعابير والبنود في مجمع عُقد متصل، مع تحديد مواقعها باستخدام `StmtId` و`ExprAstId` و`NodeList`، بحيث لا تولّد أي عقدة فردية `Box` أو `Vec` متداخلة.

## الاستخدام

تحليل الاستعلام والتحقق من CTE والعمليات على المجموعات:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // تحليل CTE التكراري
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

حلّل DML وتحقّق من معالجة التعارضات و`RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES متعددة الأسطر وON CONFLICT وRETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

عند تحليل العبارات فقط استخدم `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // أنواع موسّعة ومعاملات مسماة
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## تغطية العبارات

الاستعلامات وعمليات البيانات:

- `SELECT`: `WITH [RECURSIVE]`، عمليات المجموعات، مجموعات التجميع، النوافذ، `ORDER BY`/`LIMIT`/`FETCH`، أقفال الأسطر، دوال `FROM`، `WITH ORDINALITY` و`ROWS FROM`.
- تُحلَّل مُشغِّلات المتجهات `<->` و`<=>` و`<#>` و`<+>` وفقًا لأولوية المُشغِّلات العامة، ويمكن استخدامها في أعمدة الهدف و`WHERE` و`ORDER BY`.
- `INSERT`: `VALUES` متعددة الأسطر، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- بوابات صيغة PG 19 `DO SELECT`: غياب `RETURNING` أو غياب هدف التحكيم أو تعارض أسماء `RETURNING WITH` يُرجع `42601` في مرحلة التحليل؛ عند إعادة كتابة جانب واحد فقط، تطابق الاسم الصريح مع `old`/`new` الافتراضي في الجانب الآخر يُنتج خطأً أيضًا.
- `UPDATE`: تعيينات `SET`، `FROM`، `WHERE CURRENT OF`، `RETURNING`.
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`.
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، مصدر الربط، `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/المسار/`PROGRAM`، مصدر الاستعلام وجميع أشكال الخيارات.

DDL والصلاحيات:

- `CREATE/ALTER/DROP TENANT`، `USE TENANT`، بالإضافة إلى معاملات الجلسة مثل `tenant` في `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`.
- قيود الأعمدة، قيود الجداول، المفاتيح الأساسية والخارجية، `CHECK`، `DEFAULT`، `STORED`/`VIRTUAL` في `GENERATED ... AS (...)`، `UNIQUE NULLS [NOT] DISTINCT`، الأعمدة المُعرَّفة.
- `INDEX`: `UNIQUE`، `CONCURRENTLY`، `INCLUDE`، الفهارس الجزئية وطرق الوصول، بما في ذلك فئات المُشغِّلات `vector_l2_ops` و`vector_cosine_ops` و`vector_ip_ops` الخاصة بـ`hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (قائمة الأعمدة و`WHERE`)، `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: سلسلة الاتصال، قائمة النشرات، `REFRESH`، `ENABLE`/`DISABLE` والخيارات.
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`.
- الأمان على مستوى الصف: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

التحكم والتشخيص:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`.
- خيارات `EXPLAIN`: `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` و`FORMAT`، بالإضافة إلى `DO $$ ... $$`.
- عبارات الأدوات الهيكلية: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN`، `DISCARD`.

العبارات غير النمذجة الفردية في PostgreSQL (مثل `REINDEX`) تُحفظ كـ `Stmt::Generic` مع الكلمة المفتاحية والنطاق بعد اجتياز تحقق تطابق الأقواس؛ أما العبارات غير الصالحة التي تبدأ بكلمة مجهولة أو رقم فتُبلَّغ عنها كأخطاء مباشرة.

يُحلَّل بروتوكول نسخ walsender النصي عبر نقطة دخول مستقلة دون المرور بمحلِّل الرموز اللفظية لـ SQL، ويشمل `IDENTIFY_SYSTEM` و`TIMELINE_HISTORY` و`CREATE_REPLICATION_SLOT` و`DROP_REPLICATION_SLOT` و`START_REPLICATION`.

## الواجهات

### نقاط الدخول

- `parse`: تحلِّل عبارات متعددة مفصولة بـ `;` وتُرجِع `Parsed` (وهو `AstArena` وقائمة `StmtId` على المستوى الأعلى).
- `parse_with`: تحلّل عبارات متعددة وفق `ParseOpt` مع إمكانية خفض الحد الأقصى لعمق الاستدعاء الذاتي.
- `parse_expression`: تحلِّل تعبيرًا واحدًا وتُرجِع الـ arena و`ExprAstId`.
- `parse_expression_with`: تحلِّل تعبيرًا واحدًا وفق `ParseOpt`.
- `parse_replication_cmd`: تحلِّل أمر نسخ walsender واحدًا وتُرجِع `ReplicationCmd`.
- `Lexer`: تُنتِج `Token`s واحدًا تلو الآخر.
- `lookup`: تستعلم عن جدول الكلمات المفتاحية في مرحلة التجميع.

### مجمَّعات العقد

- `AstArena`: مجمَّع عقد واحد ومجمَّع روابط العقد الفرعية؛ `push` و`push_expr` و`push_stmt` و`push_list`.
- `StmtId` و`ExprAstId` و`NodeId`: مؤشِّرات فهرسة من نوع `u32`؛ بينما يسجِّل `Span` نطاق البايتات.
- `NodeList`: نطاق متواصل من العقد الفرعية؛ لا تتطلب `list_slice` و`list_iter` أي تخصيص ذاكرة.
- `Stmt`: تشمل `Select` و`Insert` و`Update` و`Delete` و`Merge` و`Copy` و`Create` و`Alter` و`Drop` و`Grant` و`Truncate` و`Comment` و`Transaction` و`Prepare` و`Execute` و`Deallocate` و`Set` و`Show` و`Reset` و`Explain` و`Do` و`UseTenant` و`Vacuum` و`Analyze` و`Call` و`RefreshMaterializedView` و`Unlisten` و`Discard` و`Listen` و`Notify` و`Generic`.

### التعبيرات

- `Expr`: تشمل مراجع الأعمدة والقيم الحرفية والمعاملات والعمليات الأحادية/الثنائية ومسندات `IS` و`BETWEEN` و`IN` و`LIKE` و`SIMILAR TO` و`OVERLAPS` والتحويل القسري والفهرسة واختيار الحقول واستدعاء الدوال و`CASE` والمصفوفات وإنشاء الصفوف والاستعلامات الفرعية و`EXISTS` و`COLLATE` و`AT TIME ZONE` و`DEFAULT`.
- `TypeName`: الاسم المؤهَّل ومعدِّلات النوع وأبعاد المصفوفة و`SqlType` بعد التحليل.

### التشخيص

- `Error`: تشمل الفئة والرسالة والسطر والعمود وإزاحة البايت؛ تُرجِع `sqlstate` القيمة `42601` أو `54001` أو `22025`، وتُرفق `to_pg_diag` الموقع على مستوى الأسلاك.
- تجاوز عمق التداخل لـ `ParseOpt::max_depth` (الافتراضي 192؛ الصفر يعيد الافتراضي) يُرجِع `stack depth limit exceeded`.

## بوابات الانحدار

تقرأ الاختبارات التكاملية جميع مجموعات Tier-1 من `tool/pg_manifest.json` وتحلِّل كل عبارة في `pg/src/test/regress/sql` واحدةً تلو الأخرى.

يُتجاوز فقط الحالات السلبية الموسومة بـ `expected` كخطأ وقطع الاختبار التي لا تُرسَل إلى جانب الخادم (كتوسيع متغيرات psql (`:name`) وأوامر مخزن الاستعلام `\p`/`\r`)؛ ويجب أن تبقى جميع عبارات Tier-1 المتبقية بلا أي فشل في التحليل.
