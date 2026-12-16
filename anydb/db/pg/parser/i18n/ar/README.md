# anydb_parser

واجهة PostgreSQL 19 الأمامية للغة SQL: محلل لغوي DFA أحادي المسار، و`AstArena` مسطّح، ومحلل نزولي تكراري.

يغطي الاستعلامات، ولغة معالجة البيانات (DML)، ولغة تعريف البيانات (DDL)، والصلاحيات، والمعاملات، وجمل التشخيص، وإضافات المؤسسات المتعددة، وأوامر النسخ المنطقي، مع أنواع أعداد صحيحة موسّعة من `i8`..`u128` ومعاملات `$n` / `:name`.

تُستعار المعرّفات والقيم الحرفية مباشرةً من المصدر؛ وتُصنَّف الكلمات المفتاحية عبر جدول `phf` يُبنى وقت التجميع. وتُخزَّن عُقد الجمل والتعابير والبنود في مجمع عُقد متجاور يُشار إليه بواسطة `StmtId` و`ExprAstId` و`NodeList`؛ ولا يخصص أي عقدة منفردة `Box` أو `Vec` متداخلة.

## الاستخدام

حلل استعلامًا وافحص العبارات المشتركة المؤقتة (CTE) وعمليات المجموعات:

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

تحليل DML وفحص معالجة التعارضات و`RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // صفوف متعددة مع VALUES وON CONFLICT وRETURNING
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

استخدم `parse_expression` عند تحليل العبارات فقط:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // أنواع موسّعة ومعاملات مُسمّاة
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

- `SELECT`: `WITH [RECURSIVE]`، عمليات المجموعات، مجموعات التجميع، النوافذ، `ORDER BY`/`LIMIT`/`FETCH`، قفل الصفوف، دوال `FROM`، و`WITH ORDINALITY`، و`ROWS FROM`.
- تُحلَّل مشغّلات المتجهات `<->`، `<=>`، `<#>`، `<+>` بأولوية مشغّلات عامة ويمكن أن تظهر في الأعمدة المستهدفة و`WHERE` و`ORDER BY`.
- `INSERT`: صفوف متعددة `VALUES`، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- بوابة صياغة `DO SELECT` في PG 19: غياب `RETURNING`، أو غياب هدف التحكيم، أو تعارض التسمية المستعارة في `RETURNING WITH` — جميعها تُرجع `42601` عند مرحلة التحليل؛ فعند إعادة صياغة جانب واحد فقط، تُسبّب التسمية المستعارة الصريحة التي تصطدم بالتسمية الافتراضية `old`/`new` على الجانب الآخر خطأً أيضاً.
- `UPDATE`: إسناد `SET`، `FROM`، `WHERE CURRENT OF`، `RETURNING`.
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`.
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، مصدر الدمج، `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/المسار/`PROGRAM`، مصدر الاستعلام، وجميع أشكال الخيارات.

تعليمات DDL والصلاحيات:

- `CREATE/ALTER/DROP ORG`، `USE ORG`، ومعاملات الجلسة مثل `org` عبر `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`.
- قيود الأعمدة، قيود الجداول، المفاتيح الأساسية/الخارجية، `CHECK`، `DEFAULT`، `GENERATED ... AS (...)` مع `STORED`/`VIRTUAL`، `UNIQUE NULLS [NOT] DISTINCT`، وأعمدة الهوية.
- `INDEX` مع `UNIQUE`، `CONCURRENTLY`، `INCLUDE`، الفهرسات الجزئية، وطرق الوصول، بما في ذلك فئات المشغّلات `vector_l2_ops`، `vector_cosine_ops`، و`vector_ip_ops` الخاصة بـ `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (قائمة الأعمدة و`WHERE`)، `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: سلسلة الاتصال، قائمة النشرات، `REFRESH`، `ENABLE`/`DISABLE`، والخيارات.
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`.
- الأمان على مستوى الصفوف: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

التحكم والتشخيص:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`.
- `EXPLAIN` مع خيارات `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV`، و`FORMAT`، إلى جانب `DO $$ ... $$`.
- تعليمات الأداة المساعدة: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN`، `DISCARD`.

تحتفظ عبارات PostgreSQL غير المُصمَّمة فرديًا (مثل `REINDEX`) بكلماتها المفتاحية ونطاقها بوصفها `Stmt::Generic` بعد اجتياز التحقق من مطابقة الأقواس؛ وتُرفض العبارات غير الصالحة التي تبدأ بكلمة غير معروفة أو رقم بوصفها أخطاء.

يُحلَّل بروتوكول النسخ النصي لـ walsender عبر نقطة دخول مخصصة تتجاوز محلِّل SQL، ويشمل `IDENTIFY_SYSTEM` و`TIMELINE_HISTORY` و`CREATE_REPLICATION_SLOT` و`DROP_REPLICATION_SLOT` و`START_REPLICATION`.

## الواجهات

### نقاط الدخول

- `parse`: يحلِّل عدة عبارات مفصولة بـ `;` ويعيد `Parsed` (وهو `AstArena` بالإضافة إلى قائمة من معالجات `StmtId` في المستوى الأعلى).
- `parse_with`: يحلِّل عدة عبارات وفقًا لـ `ParseOpt`؛ ويمكن خفض حدّ عمق التكرار.
- `parse_expression`: يحلِّل تعبيرًا واحدًا ويعيد الـ arena ومعالجة `ExprAstId`.
- `parse_expression_with`: يحلِّل تعبيرًا واحدًا وفقًا لـ `ParseOpt`.
- `parse_replication_cmd`: يحلِّل أمر نسخ لـ walsender ويعيد `ReplicationCmd`.
- `Lexer`: يُصدِر `Token`s واحدًا تلو الآخر.
- `lookup`: يستعلم جدول الكلمات المفتاحية وقت التجميع.

### أحواض العقد

- `AstArena`: حوض واحد للعقد وحوض لروابط العقد الفرعية؛ `push` و`push_expr` و`push_stmt` و`push_list`.
- `StmtId` و`ExprAstId` و`NodeId`: معالجات فهارس من نوع `u32`؛ يسجِّل `Span` نطاقًا من البايتات.
- `NodeList`: نطاق متصِّل للعقد الفرعية؛ لا تتطلب `list_slice` و`list_iter` أي تخصيص.
- `Stmt`: `Select` و`Insert` و`Update` و`Delete` و`Merge` و`Copy` و`Create` و`Alter` و`Drop` و`Grant` و`Truncate` و`Comment` و`Transaction` و`Prepare` و`Execute` و`Deallocate` و`Set` و`Show` و`Reset` و`Explain` و`Do` و`UseOrg` و`Vacuum` و`Analyze` و`Call` و`RefreshMaterializedView` و`Unlisten` و`Discard` و`Listen` و`Notify` و`Generic`.

### التعبيرات

- `Expr`: مراجعات الأعمدة، القيم الثابتة، المعاملات، العمليات الوحيدة والثنائية، محددات عائلة `IS`، و`BETWEEN` و`IN` و`LIKE` و`SIMILAR TO` و`OVERLAPS`، التحويلات، الفهارس، اختيار الحقول، استدعاءات الدوال، و`CASE`، المصفوفات، منشئات الصفوف، الاستعلامات الفرعية، و`EXISTS` و`COLLATE` و`AT TIME ZONE` و`DEFAULT`.
- `TypeName`: الأسماء المؤهلة، معدِّلات الأنواع، أبعاد المصفوفات، و`SqlType` المُحلَّلة.

### التشخيصات

- `Error`: الفئة، الرسالة، السطر، العمود، والإزاحة بالبايت؛ يُعيد `sqlstate` القيمة `42601` أو `54001` أو `22025`؛ يشمل `to_pg_diag` الموضع الفعلي.
- إذا تجاوز عمق التضمين `ParseOpt::max_depth` (الافتراضي 192؛ القيمة الصفرية تُعيد الافتراضي)، يُعاد `stack depth limit exceeded`.

## حاجز الارتجاع

تُحمّل اختبارات التكامل جميع حزم المستوى الأول من `tool/pg_manifest.json` وتُحلّل كل جملة في `pg/src/test/regress/sql` على حدة.

يتم تخطّي الأمثلة السلبية المُعلَّمة كأخطاء في `expected` فقط، ومقاطع البيانات الاختبارية التي لا تُرسَل إلى الخادم أبداً—مثل توسيعات متغيرات psql (`:name`) وأوامر مخزن الاستعلام `\p`/`\r`—؛ إذ يجب أن تُحلَّل جميع جمل المستوى الأول المتبقية دون أي إخفاق.
