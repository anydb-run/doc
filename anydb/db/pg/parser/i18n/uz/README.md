# anydb_parser

PostgreSQL 19 SQL oldi qismi: bitta skanningdagi DFA lemmatlashgich, yassilangan `AstArena` va rekursiv tushishli sintaksis tahlilchisi.

So'rovlar, DML, DDL, huquqlar, tranzaksiyalar, diagnostika operatorlari, ko'p tenantli kengaytmalar va mantiqiy nusxalash buyruqlarini qamrab oladi; shuningdek `i8`..`u128` kengaytirilgan butun son turlari, `$n` va `:name` parametrlarini taqdim etadi.

Identifikatorlar va literal qiymatlar manba koddan bevosita qabul qilinadi, kalit so'zlar kompilyatsiya davridagi `phf` jadvali orqali tasniflanadi; operator, ifoda va band tugunlari uzluksiz tugunlar havzasida saqlanadi va `StmtId`, `ExprAstId` hamda `NodeList` orqali manzilash qilinadi, bitta tugun `Box` yoki ichki `Vec` hosil qilmaydi.

## Ishlatish

So'rovni tahlil qilib, CTE va to'plamlar amallarini tekshirish:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekursiv CTE'ni tahlil qilish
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

DML'ni tahlil qilib, to'qnashuvlarni hal qilish va `RETURNING`'ni tekshirish:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Ko'p qatorli VALUES, ON CONFLICT va RETURNING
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

Faqat ifodani tahlil qilishda `parse_expression` dan foydalaniladi:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Kengaytirilgan turlar va nomlangan parametrlar
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Operatorlarni qamrov

So'rovlar va ma'lumotlarni boshqarish:

- `SELECT`: `WITH [RECURSIVE]`, to'plamlar amallari, guruhlash to'plamlari, oynalar, `ORDER BY`/`LIMIT`/`FETCH`, qator bloklari, `FROM` funksiyalari, `WITH ORDINALITY` va `ROWS FROM`.
- Vektor operatorlari `<->`, `<=>`, `<#>`, `<+>` umumiy operatorlar ustuvorligi bo'yicha tahlil qilinadi va natija ustuni, `WHERE` va `ORDER BY` da ishlatilishi mumkin.
- `INSERT`: ko'p qatorli `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksis nazorati: `RETURNING` yo'qligi, arbitraj nishoni yo'qligi yoki `RETURNING WITH` aliaslari ishlashi tahlil bosqichida `42601` xatosini qaytaradi; faqat bitta tomon qayta yozilganda, ochiq ko'rsatilgan aliasning ikkinchi tomondagi standart `old`/`new` bilan ism almashishi ham xato beradi.
- `UPDATE`: `SET` orqali qiymat berish, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, manbani ulash, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yo'l/`PROGRAM`, so'rov manbai va barcha parametr shakllari.

DDL va huquqlar:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, shuningdek `SET`/`SHOW`/`RESET` orqali `tenant` kabi seans parametrlari.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ustun cheklovlari, jadval cheklovlari, asosiy va tashqi kalitlar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` uchun `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, identifikator ustuni.
- `INDEX` uchun `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, qismiy indekslar va kirish usullari, `hnsw`/`ivfflat` uchun `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` operator sinflari.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ustunlar ro'yxati va `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ulanish qatori, nashrlar ro'yxati, `REFRESH`, `ENABLE`/`DISABLE` va parametrlar.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Qator darajadagi xavfsizlik: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Boshqaruv va diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` uchun `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` va `FORMAT` parametrlari, shuningdek `DO $$ ... $$`.
- Strukturaviy yordamchi operatorlar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Har biri alohida modellashtirilmagan PostgreSQL bayonlari (masalan, `REINDEX`) qavs juftligi tekshiruvidan o'tgach, `Stmt::Generic` orqali kalit so'z va diapazon saqlanadi; noma'lum so'z yoki raqam bilan boshlanadigan nojo'ya bayonlar to'g'ridan-to'g'ri xato qaytaradi.

walsender nusxalash matn protokoli alohida kirish nuqtasi orqali tahlil qilinadi va SQL leksik tahlilchisidan o'tmaydi; u `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` va `START_REPLICATION` buyruqlarini qamrab oladi.

## Interfeys

### Kirish nuqtalari

- `parse`: `;` bilan ajratilgan ko'p bayonlarni tahlil qilib, `Parsed`ni (`AstArena` va yuqori darajadagi `StmtId` ro'yxati) qaytaradi.
- `parse_with`: `ParseOpt` asosida ko'p bayonlarni tahlil qilib, rekursiya chuqurligi yuqori chegarasini kamaytirish mumkin.
- `parse_expression`: bitta ifodani tahlil qilib, arena va `ExprAstId`ni qaytaradi.
- `parse_expression_with`: `ParseOpt` asosida bitta ifodani tahlil qiladi.
- `parse_replication_cmd`: bitta walsender nusxalash buyrug'ini tahlil qilib, `ReplicationCmd`ni qaytaradi.
- `Lexer`: `Token`larni birma-bir chiqaradi.
- `lookup`: kompilyatsiya davridagi kalit so'zlar jadvalida qidiradi.

### Tugunlar bazasi

- `AstArena`: bitta tugunlar bazasi va uning quyi tugunlar havolalari bazasi; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksli idishlar; `Span` baytlar diapazonini qayd etadi.
- `NodeList`: uzluksiz quyi tugunlar diapazoni; `list_slice` va `list_iter` qo'shimcha ajratishni talab qilmaydi.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` va `Generic`.

### Ifodalar

- `Expr`: ustun havolasi, yozma qiymat, parametr, birliki/ikkiarli amallar, `IS` seriyasi predikatlari, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, majburiy tur o'zgartirish, indeks, maydonni tanlash, funksiya chaqiruvi, `CASE`, massiv, qator konstruktori, subso'rov, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kengaytirilgan nom, tur modifikatori, massiv o'lchamlari va tahlildan keyingi `SqlType`.

### Diagnostika

- `Error`: turkum, xabar, qator, ustun va bayt ofseti; `sqlstate` `42601`, `54001` yoki `22025`ni qaytaradi, `to_pg_diag` esa chiziq pozitsiyasini ham qo'shadi.
- Ichma-ich chuqurlik `ParseOpt::max_depth`dan oshsa (standart qiymat 192, nol qiymat standartni tiklaydi), `stack depth limit exceeded` qaytariladi.

## Regressiya nazorati

Integratsion test `tool/pg_manifest.json` faylidagi barcha Tier-1 to'plamlarni o'qiydi va `pg/src/test/regress/sql`dagi bayonlarni birma-bir tahlil qiladi.

`expected` da xato deb belgilangan manfiy misllar hamda serverga yuborilmaydigan psql o‘zgaruvchilari yoyilishi (`:name`) va `\p`/`\r` so‘rov buferi kabi fixture fragmentlari faqat o‘tkazib yuboriladi; qolgan barcha Tier-1 ifodalar uchun tahlil muvaffaqiyatsizligi nol.
