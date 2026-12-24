# anydb_parser

PostgreSQL 19 واجهة SQL الأمامية: محلل لغوي أحادي المسار يعتمد على DFA، و`AstArena` مسطّح، ومحلل نزولي تكراري.

تغطية الاستعلامات وDML وDDL والأذونات والمعاملات وجمل التشخيص وتوسيعات تعدد المنظمات وأوامر النسخ المنطقي، مع دعم أنواع الأعداد الصحيحة الموسّعة من `i8` إلى `u128` بالإضافة إلى معاملات `$n` / `:name`.

تُستعار المعرّفات والقيم الحرفية مباشرةً من الشيفرة المصدرية؛ وتُصنَّف الكلمات المفتاحية عبر جدول `phf` في وقت الترجمة. وتستقر عُقد الجمل والتعابير والبنود في مجمع عُقد متصل، وتُخاطَب عبر `StmtId` و`ExprAstId` و`NodeList`؛ ولا تُخصَّص أي عقدة فردية إلى `Box` أو `Vec` متداخلة.

## الاستخدام

تحليل الاستعلامات والتحقق من CTE والعمليات المجمّعة:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // تحليل عبارة مشتركة مؤقتة تكرارية
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. })
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

تحليل DML والتحقق من معالجة التعارضات و`RETURNING`:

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

استخدام `parse_expression` عند تحليل التعابير فقط:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // توسيع الأنواع والمعاملات المسماة
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## تغطية العبارات

استعلامات ومعالجة البيانات:

- `SELECT`: `WITH [RECURSIVE]`، وعمليات المجموعات، ومجموعات التجميع، والنوافذ، و`ORDER BY`/`LIMIT`/`FETCH`، وقفل الصفوف، ودوال `FROM`، و`WITH ORDINALITY` و`ROWS FROM`.
- تُحلَّل مؤشرات المتجهات `<->` و`<=>` و`<#>` و`<+>` وفق أولوية المؤشرات العامة، ويمكن أن تظهر في أعمدة الهدف و`WHERE` و`ORDER BY`.
- `INSERT`: صفوف متعددة `VALUES`، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- بوابة صيغة `DO SELECT` في PG 19: يؤدي غياب `RETURNING` أو غياب هدف التحكيم أو تعارض الاسم المستعار في `RETURNING WITH` إلى إرجاع `42601` في مرحلة التحليل؛ وعند إعادة كتابة جانب واحد فقط، فإن الاسم المستعار الصريح الذي يتعارض مع الافتراضي `old`/`new` للجانب الآخر يُحدث خطأً أيضًا.
- `UPDATE`: إسناد `SET`، `FROM`، `WHERE CURRENT OF`، `RETURNING`.
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`.
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، مصدر الدمج، `RETURNING`.
- `COPY`: `FROM`/`TO`، و`STDIN`/`STDOUT`/المسار/`PROGRAM`، ومصادر بيانات الاستعلام، وجميع أشكال الخيارات.

تعليمات DDL والصلاحيات:

- `CREATE/ALTER/DROP ORG` و`USE ORG`، بالإضافة إلى معاملات الجلسة التي تُضبط عبر `SET`/`SHOW`/`RESET` (مثل `org`).
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`.
- قيود الأعمدة، وقيود الجداول، والمفاتيح الأساسية/الخارجية، و`CHECK`، و`DEFAULT`، و`GENERATED ... AS (...)` مع `STORED`/`VIRTUAL`، و`UNIQUE NULLS [NOT] DISTINCT`، والأعمدة المُعرَّفة.
- `INDEX` مع `UNIQUE` و`CONCURRENTLY` و`INCLUDE`، والفهارس الجزئية، وطرق الوصول (بما في ذلك فئات المؤشرات `vector_l2_ops` و`vector_cosine_ops` و`vector_ip_ops` الخاصة بـ`hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، و`FOR TABLE` (قائمة الأعمدة و`WHERE`)، و`FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: سلاسل الاتصال، وقوائم النشر، و`REFRESH`، و`ENABLE`/`DISABLE`، بالإضافة إلى الخيارات.
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`.
- الأمان على مستوى الصفوف: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

التحكم والتشخيص:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`.
- `EXPLAIN` مع خيارات `ANALYZE` و`BUFFERS` و`VERBOSE` و`COSTS` و`SETTINGS` و`WAL` و`TIMING` و`SUMMARY` و`MEMORY` و`SERIALIZE [TEXT|BINARY]` و`TIKV` و`FORMAT`، بالإضافة إلى `DO $$ ... $$`.
- جمل عملية: `VACUUM`، و`ANALYZE`/`ANALYSE`، و`CALL`، و`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، و`UNLISTEN`، و`DISCARD`.

جمل PostgreSQL غير النمذجة بشكل منفصل (مثل `REINDEX`) تُحتفظ بها كـ`Stmt::Generic` بكلمتها المفتاحية ونطاقها بعد التحقق من تطابق الأقواس؛ أما الجمل غير الصالحة التي تبدأ بكلمة غير معروفة أو رقم فستُرفض كخطأ.

يُحلَّل بروتوكول النسخ النصي walsender عبر نقطة دخول مخصصة تتجاوز محلل SQL اللغوي، ويشمل `IDENTIFY_SYSTEM` و`TIMELINE_HISTORY` و`CREATE_REPLICATION_SLOT` و`DROP_REPLICATION_SLOT` و`START_REPLICATION`.

## الواجهات

### نقاط الدخول

- `parse`: يحلل جملًا متعددة مفصولة بـ`;`، ويعيد `Parsed` (يتضمن `AstArena` وقائمة `StmtId` على المستوى الأعلى).
- `parse_with`: يحلل جملًا متعددة وفقًا لـ`ParseOpt`؛ يمكنه تقليل حد عمق الاستدعاء الذاتي.
- `parse_expression`: يحلل تعبيرًا واحدًا، ويعيد الـ arena و`ExprAstId`.
- `parse_expression_with`: يحلل تعبيرًا واحدًا وفقًا لـ`ParseOpt`.
- `parse_replication_cmd`: يحلل أوامر النسخ الخاصة بـwalsender، ويعيد `ReplicationCmd`.
- `Lexer`: يُخرج `Token` واحدًا تلو الآخر.
- `lookup`: يستعلم جدول الكلمات المفتاحية وقت التجميع.

### أحواض العقد

- `AstArena`: مجمع واحد للعُقد ومجمع لروابط العُقد الفرعية؛ ويوفر طرق `push` و`push_expr` و`push_stmt` و`push_list`.
- `StmtId` و`ExprAstId` و`NodeId`: مقابض فهرسة من نوع `u32`؛ و`Span` يسجل نطاق البايتات.
- `NodeList`: نطاق متصل من العُقد الفرعية؛ ولا تتطلب `list_slice` و`list_iter` تخصيص ذاكرة.
- `Stmt`: `Select` و`Insert` و`Update` و`Delete` و`Merge` و`Copy` و`Create` و`Alter` و`Drop` و`Grant` و`Truncate` و`Comment` و`Transaction` و`Prepare` و`Execute` و`Deallocate` و`Set` و`Show` و`Reset` و`Explain` و`Do` و`UseOrg` و`Vacuum` و`Analyze` و`Call` و`RefreshMaterializedView` و`Unlisten` و`Discard` و`Listen` و`Notify` و`Generic`.

### التعبيرات

- `Expr`: مراجعات الأعمدة، والقيم الحرفية، والمعاملات، والعمليات الأحادية/الثنائية، ومسندات عائلة `IS`، و`BETWEEN`، و`IN`، و`LIKE`، و`SIMILAR TO`، و`OVERLAPS`، وتحويل الأنواع، والفهارس، واختيار الحقول، واستدعاءات الدوال، و`CASE`، والمصفوفات، وموثِّقات الصفوف، والاستعلامات الفرعية، و`EXISTS`، و`COLLATE`، و`AT TIME ZONE`، و`DEFAULT`.
- `TypeName`: الأسماء المؤهلة، ومعدِّلات الأنواع، وأبعاد المصفوفات، و`SqlType` بعد التحليل.

### التشخيصات

- `Error`: الفئة، والرسالة، ورقم السطر، ورقم العمود، والإزاحة بالبايتات؛ تُرجع `sqlstate` القيمة `42601` أو `54001` أو `22025`؛ ويحتوي `to_pg_diag` على معلومات الموقع.
- إذا تجاوز عمق التداخل `ParseOpt::max_depth` (القيمة الافتراضية 192؛ وعند الصفر تُستعاد القيمة الافتراضية)، تُرجع الرسالة `stack depth limit exceeded`.

## بوابة الانحدار

يحمّل الاختبار التكاملي جميع مجموعات الاختبار من المستوى الأول من `tool/pg_manifest.json`، ثم يحلّل كل عبارة في `pg/src/test/regress/sql` على حدة.

تُتجاوز فقط الأمثلة السلبية المصنَّفة كخطأ في `expected`، وأجزاء التهيئة التي لا تُرسَل أبدًا إلى الخادم (مثل توسيع متغيرات psql (`:name`) وأوامر مخزن الاستعلام المؤقت `\p`/`\r`)؛ أما جميع عبارات المستوى الأول المتبقية فيجب أن تجتاز التحليل بنجاح، بدون أي فشل.
