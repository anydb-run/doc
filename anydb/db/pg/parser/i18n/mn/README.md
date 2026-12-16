# anydb_parser

PostgreSQL 19 SQL үүр хэсэг: нэг нүүдэлт DFA лексер, хавтгай `AstArena`, болон рекурсив хямдраалтын parser.

Асуулгууд, DML, DDL, эрхлэл, хэрэгжилт, диагностик зарлигууд, олон байгууллагын өргөтгөлүүд, логик репликацийн командуудыг `i8`..`u128` өргөтгөсөн бүхэл тооны төрлүүд ба `$n` / `:name` параметрүүдтэй хамарна.

Нэр томьёонууд ба тууштай утгуудыг эх эх үүсвэрээс шууд зайн болгож хадгална; түлхүүр үсгүүдийг компиляцийн үеийн `phf` хүснэгтээр ангилна. Зарлиг, илэрхийлэл, заалтын орон нөдүүд яг утгатай нийлмэл орон нөмд `StmtId`, `ExprAstId`, `NodeList`-ээр хаяглагдана; тусдай нод `Box` эсвэл ойлж буй `Vec` захиалдаггүй.

## Ашиглалт

Асуулгыг заалбарлаад CTE болон олон нийлмэлийн үйлдлүүдийг шалгах:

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

DML-ийг заалбарлаад зөрчлийн хандлага болон `RETURNING`-ийг шалгах:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Олон мөрт VALUES, ON CONFLICT, болон RETURNING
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

Зөвхөн илэрхийллүүдийг заалбарлахдаа `parse_expression` ашиглах:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Өргөтгөсөн төрлүүд ба нэрлэгдсэн параметрүүд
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

- `SELECT`: `WITH [RECURSIVE]`, олон нийлмэлийн үйлдэлүүд, бүлглэх олон нийлмэлүүд, цонхнууд, `ORDER BY`/`LIMIT`/`FETCH`, мөр хөргөлт, `FROM` функцүүд, `WITH ORDINALITY`, болон `ROWS FROM`.
- Вектор операторууд `<->`, `<=>`, `<#>`, `<+>` ерөнхий операторын тэгшлэлээр заалбарлагдана, мөн зорилтот багануудад, `WHERE`, болон `ORDER BY`-д харагдах боломжтой.
- `INSERT`: олон мөр бүхий `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтакс хяналт: `RETURNING` алга, шийдвэрлэх зорилго алга, эсвэл `RETURNING WITH` хувийн нэрлээлийн зөрлөө бүгд задлах үед `42601` алдаа буцаана; зөвхөн нэг талыг хувиргахад нөгөө тал дээрх өгөгдмөөр `old`/`new`-тай зөрлдөөтэй тодорхой хувийн нэрлээл нь мөн алдаа үүсгэнэ.
- `UPDATE`: `SET` оноо, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, холбох эх, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/зам/`PROGRAM`, асуултын эх, болон бүх сонголт хэлбэрүүд.

DDL болон эрх зөвлөлт:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, мөн `org` зэрэг сессийн параметрүүдийг `SET`/`SHOW`/`RESET`-ээр тохируулна.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Бичлэгийн хязгаарлалт, хүснэгтийн хязгаарлалт, гол/гаадгаад бичлэг, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`-тэй `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, болон нөхцөл бичлэгүүд.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, хэсгийн индексүүд, болон хандаагын арга буюу `hnsw`/`ivfflat`-ын `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` операторын классуудыг агуулсан `INDEX`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (бичлэгийн жагсаалт болон `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: холбооны мөр, хураалтын жагсаалт, `REFRESH`, `ENABLE`/`DISABLE`, болон сонголтууд.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Мөр түвшний аюулгүй байдал: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Засвар болон диагностик:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, болон `FORMAT` сонголтуудыг, мөн `DO $$ ... $$`-г агуулсан `EXPLAIN`.
- Хэрэгслээс асуултууд: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-ийн тусгаарлан загварчлангүй мэдэгдлүүд (жишээ нь `REINDEX`) хаалт таарах шалгалтыг дайрсны дараа хэвээрх нэр томьёо, хүчин төгөлдөр хаягаа `Stmt::Generic` хэлбэрээр хадгална; мэдэгдмэггүй үг эсвэл тоогоор эхлэх алдаатай мэдэгдэл алдаа гэж таталгаана.

walsender бичвэр репликацийн протокол SQL лексерийг уруудсан тусгаар зориулалтын оролтын цэгээр задралдаг бөгөөд `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, болон `START_REPLICATION`-ийг багтаасан байна.

## Интерфэйсүүд

### Оролтын цэгүүд

- `parse`: Олон `;`-ээр ялгах мэдэгдэлүүдийг задлан `Parsed` (нэг `AstArena` болон дээд шатан `StmtId`-үүдийн жагсгал)-ийг буцаана.
- `parse_with`: `ParseOpt`-д нийцүүлэн олон мэдэгдлүүдийг задлана; рекурсын гүнзгийрлийн хязгаарыг бууруулж болно.
- `parse_expression`: Нэг илэрхийллийг задлан арен болон `ExprAstId`-г буцаана.
- `parse_expression_with`: `ParseOpt`-д нийцүүлэн нэг илэрхийллийг задлана.
- `parse_replication_cmd`: walsender репликацийн команд задралдаг болон `ReplicationCmd`-ийг буцаана.
- `Lexer`: `Token`-үүдийг нэг нэгээрээ гаргадаг.
- `lookup`: Компил хийх үеийн нэр томьёоны хүснэгтэд хайлт хийнэ.

### Нөөдний багц

- `AstArena`: Нэг нөөдний багц болон дэд нөөдний холбооны багц; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексийн дугаар; `Span` нь байтын мужийг бүртгэнэ.
- `NodeList`: Тасралтгүй дэд нөөдний муж; `list_slice` болон `list_iter` нь хувааралт шаардагддаггүй.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, ба `Generic`.

### Илэрхийллүүд

- `Expr`: баганаа заагчид, тогтмол ууд, параметрүүд, нэг/хоёр хэмжигдэхүүний үйлдлүүд, `IS` үлүүрлэлүүд, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, хөрвүүлэлтүүд, дорх заагчид, түлхүүр сонголт, функц дуудлага, `CASE`, массивууд, мөр бүтээгчид, дотоод асуултууд, `EXISTS`, `COLLATE`, `AT TIME ZONE`, ба `DEFAULT`.
- `TypeName`: зэрэг бүхий нэрүүд, тайп зааварчлалтууд, массивын хэмжээ ба заагдсан `SqlType`.

### Дианостик

- `Error`: ангилал, мэдээлэл, мөр, баганаа ба байт шилжилт; `sqlstate` нь `42601`, `54001`, эсвэл `22025` буцаана; `to_pg_diag` нь онлайн байршлыг агуулна.
- Хэрэв нялралтын гүн `ParseOpt::max_depth`-иос (зааг 192; тэг утга нь заагт буцаана) хэтэрвэл, `stack depth limit exceeded` буцагдана.

## Регрессийн хяналт

Интеграц тестүүд нь `tool/pg_manifest.json`-ээс 1-р түвшний бүх суудлыг ачаалж, `pg/src/test/regress/sql`-д байх бүх зааврыг тусдаа задалж бодно.

`expected`-д алдаа гэж тэмдэглэсэн сөрөг жишээнүүд болон серверт хэзээ ч илгээгдэхгүй fixture хэсгүүд—жишээ нь psql хувьсагчийн задаргаанууд (`:name`) болон `\p`/`\r` асуулгын буфер команд зэрэг—л алгадлагдах ба үлдсэн бүх 1-р түвшний заавар алдаагүйгээр задалж бодох ёстой.
