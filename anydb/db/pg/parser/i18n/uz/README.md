# anydb_parser

PostgreSQL 19 SQL frontendi: bir o'tishli DFA leksikatori, yassi `AstArena` va rekursiv tushish analizatori.

So'rov, DML, DDL, huquqlar, tranzaksiyalar, diagnostika buyruqlari, ko'p tashkilotli kengaytmalar va mantiqiy ko'chirish buyruqlarini qamrab oladi; `i8` dan `u128` gacha bo'lgan kengaytirilgan butun son turlari hamda `$n` / `:name` parametrlarini qo'llab-quvvatlaydi.

Identifikatorlar va literallar to'g'ridan-to'g'ri manba kodidan olinadi; kalit so'zlar kompilyatsiya paytidagi `phf` jadvali orqali tasniflanadi. Buyruq, ifoda va band tugunlari uzluksiz tugunlar omborida joylashib, `StmtId`, `ExprAstId` va `NodeList` orqali manzil qilinadi; alohida tugunlarga `Box` yoki ichma-ich `Vec` ajratilmaydi.

## Qo'llash

So'rovni tahlil qilish hamda CTE va to'plam operatsiyalarini tekshirish:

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

DML ni tahlil qilish hamda ziddiyatlarni hal etish va `RETURNING` ni tekshirish:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Ko'p satrli VALUES, ON CONFLICT va RETURNING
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

Faqat ifodani tahlil qilishda `parse_expression` dan foydalanish:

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

## Operatsiyalar qamrov doirasi

Soʻrovlar va ma'lumotlarni boshqarish:

- `SELECT`: `WITH [RECURSIVE]`, to'plam operatsiyalari, guruhlash to'plamlari, oynalar, `ORDER BY`/`LIMIT`/`FETCH`, satrlarni qulflash, `FROM` funksiyalari, `WITH ORDINALITY` va `ROWS FROM`.
- Vektor operatorlari `<->`, `<=>`, `<#>`, `<+>` umumiy operator ustunligi asosida tahlil qilinadi; ularni maqsad ustunlari, `WHERE` va `ORDER BY` qismlarida ishlatish mumkin.
- `INSERT`: ko'p qatorli `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` sintaksisining darvozali tekshiruvi: `RETURNING` yo'qligi, arbitraj maqsadi yo'qligi yoki `RETURNING WITH` aliasining ziddiyati tahlil bosqichida `42601` xatosini qaytaradi; faqat bir tomon qayta yozilganda, ikkinchi tomonning standart `old`/`new` qiymatlari bilan ziddiyatga kiradigan aniq alias ham xatoga olib keladi.
- `UPDATE`: `SET` taqsimoti, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, birlashtirish manbai, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/yo'l/`PROGRAM`, so'rov ma'lumotlari manbasi hamda barcha variantdagi parametrlar.

DDL va huquqlar:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, shuningdek `SET`/`SHOW`/`RESET` orqali sozlanadigan sessiya parametrlari (masalan, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ustun cheklovlari, jadval cheklovlari, asosiy/tashqi kalitlar, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` bilan `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` hamda identifikator ustunlari.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` bilan `INDEX`, qismiy indekslar hamda kirish usullari (jumladan `hnsw`/`ivfflat` uchun `vector_l2_ops`, `vector_cosine_ops` va `vector_ip_ops` operator sinflari).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ustunlar ro'yxati va `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ulanish satri, nashrlar ro'yxati, `REFRESH`, `ENABLE`/`DISABLE` hamda parametrlar.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Qator
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Boshqaruv va diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` va `FORMAT` optionlari bilan `EXPLAIN`, hamda `DO $$ ... $$`.
- Foydali operatorlar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Alohida modellashtirilmagan PostgreSQL operatorlari (masalan, `REINDEX`) qavs moslash tekshiruvidan o'tgach, ularning kalit so'zi va sohasi bilan `Stmt::Generic` sifatida saqlanadi; noma'lum so'z yoki raqam bilan boshlanadigan noto'g'ri operatorlar xato sifatida rad etiladi.

walsender matnli replikatsiya protokoli SQL leksik tahlilchisidan o'tib ketadigan maxsus kirish nuqtasi orqali tahlil qilinadi, bu nuqta `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` va `START_REPLICATION` ni qamrab oladi.

## Interfeyslar

### Kirish nuqtalari

- `parse`: `;` bilan ajratilgan bir nechta operatorni tahlil qilib, `Parsed` qaytaradi (ichida `AstArena` va yuqori darajadagi `StmtId` ro'yxati bo'lgan).
- `parse_with`: `ParseOpt` asosida bir nechta operatorni tahlil qiladi; rekursiv chuqurlik chegarasini kamaytirish mumkin.
- `parse_expression`: bitta ifodani tahlil qilib, arena va `ExprAstId` qaytaradi.
- `parse_expression_with`: `ParseOpt` asosida bitta ifodani tahlil qiladi.
- `parse_replication_cmd`: walsender replikatsiya buyruqlarini tahlil qilib, `ReplicationCmd` qaytaradi.
- `Lexer`: `Token`larni bitta-bitta chiqaradi.
- `lookup`: kompilyatsiya vaqtidagi kalit so'zlar jadvalidan so'rov yuboradi.

### Tugun havuzlari

- `AstArena`: yagona tugun havuzi va bolalar tugunlar havuzi; `push`, `push_expr`, `push_stmt`, `push_list` usullarini taqdim etadi.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeks ushlab turuvchilar; `Span` bayt oralig'ini yozib boradi.
- `NodeList`: uzluksiz bolalar tugunlar oralig'i; `list_slice` va `list_iter` xotira ajratishni talab qilmaydi.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` va `Generic`.

### Ifodalar

- `Expr`: ustun referensiyalari, literal qiymatlar, parametrlar, unar/binar amallar, `IS` oilasi predikatlari, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tur konversiyasi, indekslar, maydon tanlash, funksiya chaqiruvlari, `CASE`, massivlar, qator konstructorlari, qizil so'rovlar, `EXISTS`, `COLLATE`, `AT TIME ZONE` va `DEFAULT`.
- `TypeName`: kalıplangan nomlar, tur modifikatorlari, massiv o'lchamlari va tahlil qilingan `SqlType`.

### Diagnostika

- `Error`: kategoriya, xabar, qator raqami, ustun raqami va bayt ofseti; `sqlstate` `42601`, `54001` yoki `22025` qaytaradi; `to_pg_diag` joylashuv ma'lumotlarini o'z ichiga oladi.
- Agar uchqur chuqurlik `ParseOpt::max_depth` (standart qiymat 192; nol qiymati standartni tiklaydi) chegarasidan oshib ketsa, `stack depth limit exceeded` qaytariladi.

## Regressiya darvozasi

Integratsion testlar `tool/pg_manifest.json` dan barcha birinchi qatlam test to'plamlarini yuklaydi va `pg/src/test/regress/sql` dagi har bir bayonotni tartib bilan tahlil qiladi.

Faqat `expected` da xato deb belgilangan manfiy misollar va hech qachon serverga yuborilmaydigan fixture qismlari (masalan, psql o'zgaruvchi kengaytmalari (`:name`) hamda `\p`/`\r` so'rov buferi buyruqlari) o'tkazib yuboriladi; qolgan birinchi qatlam bayonotlarining barchasi muvaffaqiyatli tahlildan o'tishi shart, xato soni nol bo'ladi.
