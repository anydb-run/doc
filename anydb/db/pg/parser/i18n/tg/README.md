# anydb_parser

Фронти SQL барои PostgreSQL 19: лексери DFA дар як гузароҳ, `AstArena`-и ҳамвор ва парсерҳи тартиби рекурсивӣ.

Соёбҳо, DML, DDL, ҳуқуқҳо, муодилаҳо, ифодрои диагностикӣ, васеъсозии бисёр-созмонӣ ва фармони такрори мантиқӣ, бо намудҳои рақамии васеъшуда аз `i8`..`u128` ва параметрҳои `$n` / `:name`-ро фаро мегирад.

Идентификаторҳо ва аломҳо бевосита аз манбаъ истифода мебароянд; калимаҳо аз рӯи ҷадвали `phf`-и компил-вақтӣ ҷамъбаст мешаванд. Гиреҳҳои ифода, ибора ва шарт дар пули пайдарпаи гиреҳҳое ҷойгир шудаанд, ки бо `StmtId`, `ExprAstId` ва `NodeList` ишора мешаванд; ҳеҷ гиреҳи алоҳида `Box` ё `Vec`-и дараҷаи дохилӣ ҷудо намерад.

## Истифода

Парсинги соёб ва санҷиши CTE ва амалиёти маҷмӯӣ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Парсинги CTE-и рекурсивӣ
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

Парсинги DML ва санҷиши идоракунии мунозавот ва `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES-и бисёрқаторӣ, ON CONFLICT ва RETURNING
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

Агар танҳо ибораҳоро парсинг кунед, `parse_expression`-ро истифода баред:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Намудҳои васеъшуда ва параметрҳои номдор
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Фарогирии ифодрои

Соёбҳо ва идоракунии маълумот:

- `SELECT`: `WITH [RECURSIVE]`, амалиёти маҷмӯӣ, маҷмӯи ҷамъбастӣ, раўнакҳо, `ORDER BY`/`LIMIT`/`FETCH`, қатъи қаторҳо, функсияҳои `FROM`, `WITH ORDINALITY` ва `ROWS FROM`.
- Операторҳои векторӣ `<->`, `<=>`, `<#>`, `<+>` бо муваққатияти операторҳои умумӣ парсинг мешаванд ва метавонанд дар сутунҳои ҳадаф, `WHERE` ва `ORDER BY` пайдо шаванд.
- `INSERT`: `VALUES` барои чанд қатор, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Шартгузории синаксиси `DO SELECT` дар PG 19: нодорӣ будани `RETURNING`, нодорӣ будани обекти ҳамоҳангсозӣ, ё таъризи алиас дар `RETURNING WITH` ҳамаи онҳо дар лаҳзаи тафсири матн хатои `42601`-ро бармегардонанд; вақте танҳо як тараф иваз карда шавад, алиаси ошкоро, ки бо алиаси муқаррарии `old`/`new` дар тарафи дигар ба мунофиқ мерасад, инчунин хаторо мебадад.
- `UPDATE`: таъиноти `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, манбаи пайвастронӣ, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/роҳ/`PROGRAM`, манбаи содири шикори, ва ҳамаи шакли имконот.

DDL ва ҳуқуқҳо:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ва параметрҳои ҷаласа чун `org` тавассути `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Маҳдудкунандаҳои унвур, маҳдудкунандаҳои ҷадвал, калиди асосӣ/хориҷӣ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` бо `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` ва унвурҳои шинос.
- `INDEX` бо `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, индекси қисмӣ ва роҳҳои дастрасӣ, аз ҷумла синфҳои оператории `vector_l2_ops`, `vector_cosine_ops` ва `vector_ip_ops` барои `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (рӯйхати унвурҳо ва `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: риштаи пайвастшавӣ, рӯйхати нашриётҳо, `REFRESH`, `ENABLE`/`DISABLE` ва имконот.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Амнияти сатҳи қатор: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Мубориза ва ташхис:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` бо имконотҳои `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ва `FORMAT`, инчунин `DO $$ ... $$`.
- Ифодаҳои пулакӣ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Фармонҳои PostgreSQL-е, ки ба таври алоҳида моделсозӣ нашудаанд (масалан, `REINDEX`), пас аз гузаштан аз санҷиши мутобиқати қуфлҳо калимаҳои махсус ва қаламрави худро ҳамчун `Stmt::Generic` нигоҳ медоранд; фармонҳои беэзо, ки бо калимаи номаълум ё рақам оғоз мешаванд, ҳамчун хато рад карда мешаванд.

Протоколи такрори матнӣ-и walsender аз рӯи нуқтаи махсуси вуруд таҳлил карда мешавад, ки лексери SQL-ро ғайриолӣ мекунад ва `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ва `START_REPLICATION`-ро фаро мегирад.

## Интерфейсҳо

### Нуқтаҳои вуруд

- `parse`: Чанд фармони бо `;`-таркишшударо таҳлил мекунад ва `Parsed` (яке `AstArena` ва рӯйхати `StmtId`-ҳои сатҳи боло) бармегардонад.
- `parse_with`: Чанд фармонро мувофиқати `ParseOpt` таҳлил мекунад; ҳадди чуқурии рекурсияро паст кардан мумкин аст.
- `parse_expression`: Ифодаи ягонаро таҳлил мекунад ва арена ва `ExprAstId`-ро бармегардонад.
- `parse_expression_with`: Ифодаи ягонаро мувофиқати `ParseOpt` таҳлил мекунад.
- `parse_replication_cmd`: Фармони такрорӣ-и walsender-ро таҳлил мекунад ва `ReplicationCmd`-ро бармегардонад.
- `Lexer`: `Token`-ҳоро як ба як мебарорад.
- `lookup`: Дар ҷадвали калимаҳои махсуси вақти компилатсия пурсуҷӯӣ мекунад.

### Пулҳои нодаҳо

- `AstArena`: Пули ягонаи нодаҳо ва пули пайвандҳои зер-нодаҳо; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дорагузории индекси `u32`; `Span` ҳудуди байтҳоро қайд мекунад.
- `NodeList`: Фасли пайвастаи зер-нодаҳо; `list_slice` ва `list_iter` тақсимот лозим намедоранд.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ва `Generic`.

### Ифодаҳо

- `Expr`: Ишораҳо ба унвурҳо, қиматҳои хом, параметрҳо, амалҳои ягона/дугона, пешгуҳои оилаи `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, табдилҳо, зериндекслар, интихоби майдонҳо, даъвати функсияҳо, `CASE`, массивҳо, конструкторҳои сатрӣ, зерсорихҳо, `EXISTS`, `COLLATE`, `AT TIME ZONE` ва `DEFAULT`.
- `TypeName`: Номи муайяншуда, ислоҳоти навъ, андозаҳои массив ва `SqlType`-и таҳлилшуда.

### Диагностика

- `Error`: Категория, паём, сатр, унвур ва ҷойгиршавии байт; `sqlstate` қимати `42601`, `54001` ё `22025` бармегардонад; `to_pg_diag` мавқеи дохилии матнро дарбар мегирад.
- Агар чуқурии дохилшавӣ аз `ParseOpt::max_depth` (тамоми 192; қимати сифрӣ қимати тамомро бармегардонад) зиёд шавад, `stack depth limit exceeded` баргардошта мешавад.

## Дарвозаи регрессия

Тестҳои интеграционӣ ҳамаи коллексияҳои дарҷаи 1-ро аз `tool/pg_manifest.json` бор мекунад ва ҳар сарлавҳаи `pg/src/test/regress/sql`-ро алоҳиҷа таҳлил мекунад.

Факат мисолҳои манфӣ, ки дар `expected` ҳамчун хатоҳо ишора шудаанд, ва қисмҳои fixture, ки ҳеҷ гоҳ ба сервер ирсол намешаванд—монанди васеъкуниҳои тағйирёбандаи psql (`:name`) ва фармонҳои буфери супоришҳои `\p`/`\r`—гузаронида мешаванд; ҳамаи сарлавҳаҳои боқимонандаи дарҷаи 1 бояд бе ягон хато таҳлил шаванд.
