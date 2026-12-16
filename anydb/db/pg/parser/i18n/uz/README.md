# anydb_parser

PostgreSQL 19 SQL interfeysi: yagona oʻtishli DFA leksikoni, tekis `AstArena` va rekursiv tushish tahliliychi.

Soʻrovlarni, DML, DDL, imtiyozlarni, tranzaksiyalarni, diagnostik operatsiyalarni, koʻp tashkiliy kengaytmalarni va mantikaviy replikatsiya buyruqlarini qamrab oladi; `i8`..`u128` kengaytirilgan butun son turlari hamda `$n` / `:name` parametrallari bilan.

Identifikatorlar va literallar manbadan toʻgʻridan-toʻgʻri olinadi; kalit soʻzlar kompilyatsiya vaqtidagi `phf` jadval orqali tasniflanadi. Operatsiya, ifoda va qism turlari uzluksiz turlar havuzida joylashgan boʻlib, ular `StmtId`, `ExprAstId` va `NodeList` orqali manzilatiladi; hech bir tur alohida `Box` yoki qoʻshilgan `Vec` ajratmaydi.

## Ishlatish

Soʻrovni tahlil qilib, CTE va toʻplam operatsiyalarini koʻrib chiqish:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekursiv CTE ni tahlil qilish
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

DML ni tahlil qilib, toʻqnashuvni boshqarish va `RETURNING` ni koʻrib chiqish:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Koʻp qatorli VALUES, ON CONFLICT va RETURNING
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

Faqat ifodalarni tahlil qilganda `parse_expression` dan foydalaning:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Kengaytirilgan turlar va nomli parametrlar
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Operatsiyalar qamrov doirasi

Soʻrovlar va ma'lumotlarni boshqarish:

- `SELECT`: `WITH [RECURSIVE]`, toʻplam operatsiyalari, guruhlanish toʻplamlari, oynalar, `ORDER BY`/`LIMIT`/`FETCH`, qator qulfi, `FROM` funksiyalari, `WITH ORDINALITY` va `ROWS FROM`.
- Vektor operatorlari `<->`, `<=>`, `<#>`, `<+>` umumiy operator ustuvorligi boʻyicha tahlil qilinadi va maqsud ustunlarda, `WHERE` hamda `ORDER BY` da paydo boʻlishi mumkin.
- `INSERT`: ko'p qatorli `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksis bosqichi: `RETURNING` ning yo'qolishi, arbitrash maqsadining yo'qolishi yoki `RETURNING WITH` alias to'qnashuvi tahlil qilish paytida `42601` xatosini qaytaradi; faqat bitta tomon qayta yozilganda, ikkinchi tomondagi standart `old`/`new` qiymatlariga to'qnashuvchi aniq alias ham xatoga olib keladi.
- `UPDATE`: `SET` taqsimoti, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, birlashtirish manbai, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yo'l/`PROGRAM`, so'rov manbai va barcha parametr shakllari.

DDL va huquqlar:

- `CREATE/ALTER/DROP ORG`, `USE ORG` va `SET`/`SHOW`/`RESET` orqali `org` kabi sessiya parametrlari.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ustun cheklovlari, jadval cheklovlari, asosiy/tashqi kalitlar, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` bilan `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` va identity ustunlari.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, qisman indekslar va kirish usullari bilan `INDEX`, shuningdek `hnsw`/`ivfflat` uchun `vector_l2_ops`, `vector_cosine_ops` va `vector_ip_ops` operator sinflari.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ustunlar ro'yxati va `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: uloq matni, nashriyatlar ro'yxati, `REFRESH`, `ENABLE`/`DISABLE` va parametrlar.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Qator
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Boshqaruv va diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` – `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` va `FORMAT` parametrlari, shuningdek `DO $$ ... $$`.
- Yordamchi iboralar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Individual modelanmagan PostgreSQL operatorlari (masalan, `REINDEX`) qavs mosligi tekshiruvidan o'tgach, kalit so'zlari va sohasi `Stmt::Generic` sifatida saqlanib qoladi; noma'lum so'z yoki raqam bilan boshlanadigan noto'g'ri operatorlar xato sifatida rad etiladi.

walsender matn replikatsiya protokoli SQL leksiya tahlilchisidan o'tkazib yuboruvchi maxsus kirish nuqtasi orqali tahlil qilinadi va `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` hamda `START_REPLICATION` buyruqlarini qamrab oladi.

## Interfeyslar

### Kirish nuqtalari

- `parse`: `;` bilan ajratilgan bir nechta operatorlarni tahlil qiladi va `Parsed` qaytaradi (`AstArena` va yuqori darajadagi `StmtId`lar ro'yxati).
- `parse_with`: `ParseOpt` asosida bir nechta operatorlarni tahlil qiladi; rekursiya chuqurligi chegarasini kamaytirish mumkin.
- `parse_expression`: bitta ifodani tahlil qiladi va arena hamda `ExprAstId` qaytaradi.
- `parse_expression_with`: `ParseOpt` asosida bitta ifodani tahlil qiladi.
- `parse_replication_cmd`: walsender replikatsiya buyrug'ini tahlil qiladi va `ReplicationCmd` qaytaradi.
- `Lexer`: `Token`larni bittadan chiqaradi.
- `lookup`: kompilyatsiya vaqtidagi kalit so'zlar jadvalidan so'rov yuboradi.

### Tugun havuzlari

- `AstArena`: yagona tugun havuzi va qo'shimcha tugunlar havuzi; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeks idishkalanuvchilari; `Span` bayt oralig'ini yozib oladi.
- `NodeList`: uzluksiz qo'shimcha tugunlar orali; `list_slice` va `list_iter` xotira ajratishni talab qilmaydi.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` va `Generic`.

### Ifodalar

- `Expr`: ustun havolalari, literal qiymatlar, parametrlar, unarli/binarli amallar, `IS` oilasi predikatlari, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tur konversiyalari, indekslar, maydon tanlash, funksiya chaqiruvlari, `CASE`, massivlar, qator konstruktorellari, qism-so'rovlar, `EXISTS`, `COLLATE`, `AT TIME ZONE` va `DEFAULT`.
- `TypeName`: sohalashtirilgan nomlar, tur modifikatorlari, massiv o'lchamlari va tahlil qilingan `SqlType`.

### Diagnostika

- `Error`: toifa, xabar, qator, ustun va bayt ofseti; `sqlstate` `42601`, `54001` yoki `22025` qaytaradi; `to_pg_diag` onlayn pozitsiyani o'z ichiga oladi.
- Agar ichki joylashuv chuqurligi `ParseOpt::max_depth` qiymatidan oshsa (standart 192; nol qiymati standart holga qaytaradi), `stack depth limit exceeded` xatosi qaytariladi.

## Regressiya nazorati

Integratsion testlar `tool/pg_manifest.json` faylidan barcha 1-darajali to'plamlarni yuklab oladi va `pg/src/test/regress/sql` holvidagi har bir operatorni alohida tahlil qiladi.

Faqat `expected` faylida xatolik deb belgilangan manfiy misollar va hech qachon serverga yuborilmaydigan fixture fragmentlari—masalan, psql o'zgaruvchilarining kengaytirmalari (`:name`) hamda `\p`/`\r` so'rov bufer buyruqlari—o'tkazib yuboriladi; qolgan barcha 1-darajali operatorlar nol xatolik bilan tahlil qilinishi shart.
