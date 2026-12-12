# anydb_parser

PostgreSQL 19 SQL фронтенд: нэг скан бүртгэлт DFA лексикчлэгч, хавтгай `AstArena` болон рекурсив бууралтын шинжилгээч.

Хүсэлт, DML, DDL, эрх, транзакц, оношилгооны өгүүлбэр, олон түрээслэгчийн өргөтгөл болон логик хуулбарын командуудыг дэмжих мөн `i8`..`u128` өргөтгөсөн бүхэл тоон төрөл, `$n` болон `:name` параметрүүдийг санал болгоно.

Идентификатор болон литералуудыг эх кодоос шууд хөдөлгөөнгүй авна; түлхүүр үгсийг компиляцийн үеийн `phf` хүснэгтээр ангилна. Өгүүлбэр, илэрхийлэл болон хэсгийн зангилаагуудыг тасралтгүй зангилааны пулд хадгалж, `StmtId`, `ExprAstId` болон `NodeList`-ээр хаягладаг; нэг зангилаа `Box` эсвэл доторлолтын `Vec` үүсгэхгүй.

## Хэрэглээ

Хүсэлтийг шинжилж CTE болон олонлогийн үйлдлүүдийг шалгана:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсив CTE-г шинжилнэ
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

DML-ийг шинжилж зөрчил шийдвэрлэх арга болон `RETURNING`-ийг шалгана:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Олон мөр VALUES, ON CONFLICT болон RETURNING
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

Зөвхөн илэрхийлэл задлахад `parse_expression` ашиглана:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Өргөтгөсөн төрөл болон нэртэй параметр
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Мэдээллийн хамрагдалт

Хайлт болон өгөгдөл боловсруулах үйлдлүүд:

- `SELECT`: `WITH [RECURSIVE]`, олонлогийн үйлдэл, группчлалын олонлог, цонх, `ORDER BY`/`LIMIT`/`FETCH`, мөр түгжээ, `FROM` функц, `WITH ORDINALITY` болон `ROWS FROM`.
- Векторын оператор `<->`, `<=>`, `<#>`, `<+>` нь нийтлэг операторын давуу эрхийн дагуу задлагдан зорилтын багц, `WHERE` болон `ORDER BY`-д ашиглаж болно.
- `INSERT`: олон мөр `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксын шалгуур: `RETURNING` дутуу, конфликт зорилт дутуу эсвэл `RETURNING WITH` нэр давхцавал задлах үед `42601` буцаана; зөвхөн нэг талыг өөрчилсөн үед илэрхий нэр нь нөгөө талын анхдагч `old`/`new`-тэй давхцав мөн алдаа гарна.
- `UPDATE`: `SET`-ээр утга оноох, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, эх сурвалжтай холбох, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/зам/`PROGRAM`, хайлтаас эх сурвалж болон бүх сонголтын хэлбэр.

DDL болон эрх:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, мөн `SET`/`SHOW`/`RESET`-ийн `tenant` зэрэг сессийн параметрүүд.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Багцын хязгаарлалт, хүснэгтийн хязгаарлалт, гол болон гадаад түлхүүр, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-ийн `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, таних багц.
- `INDEX`-ийн `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, хэсэгтлэх индекс болон хандалтын арга; `hnsw`/`ivfflat`-ийн `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` операторын ангиллуудыг багтаана.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (багцын жагсаалт болон `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: холболтын мөр, нийтлэлийн жагсаалт, `REFRESH`, `ENABLE`/`DISABLE` болон сонголт.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Мөр түвшний аюулгүй байдал: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Хяналт болон оношилгоо:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-ийн `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` болон `FORMAT` сонголтууд, мөн `DO $$ ... $$`.
- Бүтцийн хэрэгслийн мэдээлэл: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Нэг нэгээр нь загварчлаагүй PostgreSQL өгүүлбэрүүд (жишээлбэл `REINDEX`) хаалгын хослолын шалгалтыг давсны дараа `Stmt::Generic` хэлбэрээр түлхүүр үг болон мужийг хадгална; танигдаагүй үгээр эсвэл тоогоор эхэлсэн хууль бус өгүүлбэрүүд шууд алдаа гаргана.

walsender хуулбарлах текст протоколыг тусдаа оролтын цэгээр задлан шинжилдэг бөгөөд SQL лексерээр дамждаггүй; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` болон `START_REPLICATION`-ийг хамарна.

## Интерфейс

### Оролтын цэг

- `parse`: `;`-ээр тусгаарлагдсан олон өгүүлбэрийг задлан шинжилж, `Parsed` (`AstArena` болон дээд түвшний `StmtId` жагсаалт) буцаана.
- `parse_with`: `ParseOpt`-ийн дагуу олон өгүүлбэрийг задлан шинжилж, рекурсийн гүний дээд хязгаарыг бууруулж болно.
- `parse_expression`: Нэг илэрхийллийг задлан шинжилж, arena болон `ExprAstId` буцаана.
- `parse_expression_with`: `ParseOpt`-ийн дагуу нэг илэрхийллийг задлан шинжилнэ.
- `parse_replication_cmd`: walsender-ийн нэг хуулбарлах командыг задлан шинжилж, `ReplicationCmd` буцаана.
- `Lexer`: `Token`-уудыг нэг нэгээр нь гаргана.
- `lookup`: Компайл үеийн түлхүүр үгийн хүснэгтээс хайна.

### Нодын бааз

- `AstArena`: Нэг нодын бааз болон дэд нодын холбоосын бааз; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексийн гарчгууд; `Span` нь байтын мужийг тэмдэглэнэ.
- `NodeList`: Тасралтгүй дэд нодын муж; `list_slice`, `list_iter` нь хуваарь шаарддаггүй.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` болон `Generic`.

### Илэрхийлэл

- `Expr`: Баганы лавлагаа, литерал, параметр, нэг/хоёр аргын үйлдэл, `IS` цувралын предикат, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, хүчтэй хөрвөлт, индекс, талбарын сонголт, функц дуудлага, `CASE`, массив, мөр бүтээгч, дэд хайлт, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Хязгаарлагдсан нэр, төрлийн модификатор, массивын хэмжээс болон задлан шинжилсэн `SqlType`.

### Оношилгоо

- `Error`: Ангилал, мессеж, мөр, багана болон байтын шилжилт; `sqlstate` нь `42601`, `54001` эсвэл `22025` буцаана, `to_pg_diag` нь онлайны байршлыг хавсаргана.
- Доторлолтын гүн `ParseOpt::max_depth`-аас (зэрэгцээн 192, тэг утга нь зэрэгцээнд буцна) давбал `stack depth limit exceeded` буцаана.

## Регрессийн шалгуур

Нэгдсэн тест `tool/pg_manifest.json` дэх бүх Tier-1 багцыг уншиж, `pg/src/test/regress/sql` дэх өгүүлбэрүүдийг нэг нэгээр нь задлан шинжилнэ.

Зөвхөн `expected` тэмдэглэгээгээр алдаа гэж заасан сөрөг жишээг, мөн psql-ийн хувьсагч дэлгэрүүлэлт (`:name`), `\p`/`\r` хайлтын буфер зэрэг сервер рүү илгээхгүй тестийн хэсгүүдийг алгасна; бусад бүх Tier-1 өгүүлбэр тэг алдаатай задлан шинжилгээнд орно.
