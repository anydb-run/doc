# anydb_parser

PostgreSQL 19 SQL фронтенд: нэг даагийн DFA лексер, хавтгай `AstArena` болон рекурсив бууралтын парсер.

Хүсэлт хамрах, DML, DDL, эрх, транзакц, оношилгооны өгүүлбэр, олон байгууллагын өргөтгөл болон логик хуулбарлалтын командууд; `i8`-аас `u128` хүртэлх өргөтгөсөн бүхэл тооны төрөл болон `$n` / `:name` параметрүүдийг дэмжинэ.

Идэвхлэгчид болон литералуудыг эх кодоос шууд зээлдэнэ; түлхүүр үгсийг компиляцийн үеийн `phf` хүснэгтээр ангилна. Өгүүлбэр, илэрхийлэл болон хэсгийн зангилаагууд тасралтгүй зангилааны цогцод байрлаж, `StmtId`, `ExprAstId` болон `NodeList`-ээр хаяглагдана; ганц зангилаанд `Box` эсвэл доторлолтын `Vec` хуваарилагдахгүй.

## Хэрэглээ

Хүсэлтийг задлан, CTE болон олонлогийн үйлдлүүдийг шалгана:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсив CTE-ийг заалбарлах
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

DML-ийг задлан, зөрчилдөөний боловсруулалт болон `RETURNING`-ийг шалгана:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Олон мөрөн VALUES, ON CONFLICT болон RETURNING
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

Зөвхөн илэрхийлэл задлахдаа `parse_expression`-ийг ашиглана:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Өргөтгөсөн төрөл болон нэртэй параметрүүд
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Зарлигийн хамрагдал

Асуулгууд болон өгөгдлийн удирдлага:

- `SELECT`: `WITH [RECURSIVE]`, олонлогийн үйлдэл, группчлалын олонлог, цонх, `ORDER BY`/`LIMIT`/`FETCH`, мөрөн түгжих, `FROM` функц, `WITH ORDINALITY` болон `ROWS FROM`.
- Векторын операторууд `<->`, `<=>`, `<#>`, `<+>` нь нийтлэг операторын давуу эрхийн дагуу задлагдан, зорилтот багц, `WHERE` болон `ORDER BY`-д ашиглагдаж болно.
- `INSERT`: олон мөр бүхий `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-ийн `DO SELECT` синтаксийн хаалга: `RETURNING`-ийн дутуу байдал, шийдвэрлэх зорилтын дутуу байдал эсвэл `RETURNING WITH`-ийн нэрний зөрчил тохиолдвол задлах үед `42601` буцаана; зөвхөн нэг талыг дахин бичих үед нөгөө талын анхны `old`/`new`-тэй зөрчилдөх илэрхий нэр мөн алдаа үүсгэнэ.
- `UPDATE`: `SET` оноо, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, холбох эх, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/зам/`PROGRAM`, хүсэлтийн өгөгдлийн эх болон бүх сонголтын хэлбэр.

DDL болон эрх зөвлөлт:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, мөн `SET`/`SHOW`/`RESET`-ээр тохируулсан хуримтлалын параметрүүд (жишээлбэл `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Багцын хязгаарлалт, хүснэгтийн хязгаарлалт, гол/гадаад ключ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`-тай `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` болон идентификаторын багц.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`-тэй `INDEX`, хэсэгчилсэн индекс болон хандах арга (`hnsw`/`ivfflat`-ийн `vector_l2_ops`, `vector_cosine_ops` болон `vector_ip_ops` операторын ангиллыг багтаана).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (багцын жагсаалт болон `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: холболтын мөр, нийтлэлийн жагсаалт, `REFRESH`, `ENABLE`/`DISABLE` болон сонголтууд.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Мөр түвшний аюулгүй байдал: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Засвар болон диагностик:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` болон `FORMAT` сонголтуудтай `EXPLAIN`, мөн `DO $$ ... $$`.
- Туслах өгүүлбэрүүд: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Дамжаагаар загварчлаагүй PostgreSQL өгүүлбэрүүд (жишээлбэл `REINDEX`) хаалтуудын таарлыг шалгасны дараа түлхүүр үг болон хүрээгээ хадгалж `Stmt::Generic` болно; мэдэгдэхгүй үг эсвэл тоогоор эхлэх хүчин төгөлдөр бус өгүүлбэрүүдийг алдаа болгон татан буулгана.

walsender-ийн текст хуулбарлалтын протокол нь SQL лексерээс тойрох тусгай оролтын цэгээр задлагдана; энэ нь `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` болон `START_REPLICATION`-ийг хамарна.

## Интерфэйсүүд

### Оролтын цэгүүд

- `parse`: `;`-ээр тусгаарлагдсан хэд хэдэн өгүүлбэрийг задлан, `AstArena` болон дээд түвшний `StmtId`-ийн жагсаалт агуулсан `Parsed` буцаана.
- `parse_with`: `ParseOpt`-ийн дагуу хэд хэдэн өгүүлбэрийг задлана; рекурсийн гүнний хязгаарыг бууруулж болно.
- `parse_expression`: ганц илэрхийллийг задлан, arena болон `ExprAstId` буцаана.
- `parse_expression_with`: `ParseOpt`-ийн дагуу ганц илэрхийллийг задлана.
- `parse_replication_cmd`: walsender-ийн хуулбарлалтын командыг задлан, `ReplicationCmd` буцаана.
- `Lexer`: `Token`-уудыг нэг нэгээр нь гаргана.
- `lookup`: Компил хийх үеийн нэр томьёоны хүснэгтэд хайлт хийнэ.

### Нөөдний багц

- `AstArena`: ганц зангилааны цогц болон дэд зангилааны холбооны цогц; `push`, `push_expr`, `push_stmt`, `push_list` аргуудыг санал болгоно.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексийн гар баримтууд; `Span` нь байтын хүрээг тэмдэглэнэ.
- `NodeList`: тасралтгүй дэд зангилааны хүрээ; `list_slice` болон `list_iter` нь санах ойн хуваарилалт шаарддаггүй.
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` болон `Generic`。

### Илэрхийллүүд

- `Expr`：баганын лавлагаа, тогтмол утга, параметр, нэг/хоёртын үйлдэл, `IS` ангиллын предикат, `BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、төрөл хувилах, индекс, талбар сонгох, функц дуудах, `CASE`、массив, мөр бүтээгч, дэд хайлт, `EXISTS`、`COLLATE`、`AT TIME ZONE` болон `DEFAULT`。
- `TypeName`：хязгаарлагдсан нэр, төрлийн тодотгол, массивын хэмжээс болон задарсны дараах `SqlType`。

### Дианостик

- `Error`：ангилал, мессеж, мөрийн дугаар, баганын дугаар болон байтын шилжилт; `sqlstate` нь `42601`、`54001` эсвэл `22025` буцаана; `to_pg_diag` нь байрлалын мэдээллийг агуулна。
- Хэрэв дотоод давхаргын гүн `ParseOpt::max_depth`-аас (ихэвчлэн 192; тэг утга нь анхны утгыг сэргээнэ) хэтэрвэл `stack depth limit exceeded` буцаана。

## Регрессийн хаалга

Нэгдсэн тест нь `tool/pg_manifest.json`-оос бүх эхний түвшний тестийн багцыг ачаалж, `pg/src/test/regress/sql` доторх мөр бүрийг дараалан задарна。

`expected`-д алдаа гэж тэмдэглэсэн сөрөг жишээ болон серверт хэзээ ч илгээгдэхгүй fixture хэсгүүдийг (жишээлбэл, psql-ийн хувьсагч өргөтгөл (`:name`) болон `\p`/`\r` хайлтын буферийн командууд) л алгасах; бусад бүх эхний түвшний мөр заавал амжилттай задарч, ямар ч алдаа гарах ёсгүй。
