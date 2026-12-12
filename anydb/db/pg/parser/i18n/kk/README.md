# anydb_parser

PostgreSQL 19 SQL фронтенді: бір реттік сканерлеудегі DFA лексикалық талдағышы, жазық `AstArena` және рекурсивті түсу талдағышы.

Сұрауларды, DML, DDL, рұқсаттарды, транзакцияларды, диагностикалық сөйлемдерді, көптенантты кеңейтуді және логикалық репликация командаларын қамтиды, сондай-ақ `i8`..`u128` кеңейтілген бүтін сандар типтері, `$n` және `:name` параметрлерін ұсынады.

Идентификаторлар мен литералдар бастапқы кодтан тікелей алынады, кілт сөздер компиляция кезіндегі `phf` кестесі арқылы жіктеледі; сөйлем, өрнек және клаузула түйіндері үздіксіз түйін пулында сақталады, `StmtId`, `ExprAstId` мен `NodeList` арқылы мекенжайланады; бір түйін `Box` немесе ішіне орналасқан `Vec` тудырмайды.

## Қолдану

Сұрауды талдап, CTE мен жиырым операцияларын тексеру:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсивті CTE-ді талдау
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

DML-ді талдап, қақтығыс өңдеу мен `RETURNING`-ті тексеру:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Көп жолды VALUES, ON CONFLICT және RETURNING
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

Тек өрнектерді талдағанда `parse_expression` қолданылады:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Кеңейтілген типтер мен аталған параметрлер
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Сөйлемдерді қамту

Сұраулар және деректермен жұмыс:

- `SELECT`: `WITH [RECURSIVE]`, жиынтық операциялар, топтастыру жиындары, терезелер, `ORDER BY`/`LIMIT`/`FETCH`, жолдық құлыптар, `FROM` функциялары, `WITH ORDINALITY` және `ROWS FROM`.
- Векторлық операторлар `<->`, `<=>`, `<#>`, `<+>` жалпы оператор басымдылығы бойынша талданады және мақсатты бағандарда, `WHERE` мен `ORDER BY`-де қолдануға болады.
- `INSERT`: көп жолды `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксисінің шектеулері: `RETURNING` жоқтығы, арбитраж мақсатының жоқтығы немесе `RETURNING WITH` псевдонимінің қайшылығы — бәрі талдау кезеңінде `42601` қатесін қайтарады; тек бір жағын өзгерткенде, анық псевдоним екінші жақтағы әдепкі `old`/`new` атауымен сәйкес келсе, солай қате береді.
- `UPDATE`: `SET` арқылы мәнді тағайындау, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, қосылатын дереккөз, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/жол/`PROGRAM`, сұрау дереккөзі және барлық опция формалары.

DDL және рұқсаттар:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, сондай-ақ `SET`/`SHOW`/`RESET` командаларының `tenant` секілді сессиялық параметрлері.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Баған шектеулері, кесте шектеулері, негізгі және сыртқы кілттер, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ішіндегі `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, идентификатор бағандары.
- `INDEX` үшін `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ішінара индекстер және қолдану әдістері, соның ішінде `hnsw`/`ivfflat`-тың `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` оператор кластары.
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（бағандар тізімі мен `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：байланысу тізбегі、жариялау тізімі、`REFRESH`、`ENABLE`/`DISABLE` және опциялар。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- Жол деңгейіндегі қауіпсіздік：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

Бақылау және диагностика：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `EXPLAIN`-дің `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` және `FORMAT` опциялары，сондай-ақ `DO $$ ... $$`。
- Құрылымдық құралдар командалары：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

Жеке-жеке модельденбеген PostgreSQL сөйлемдері (мысалы, `REINDEX`) жақ жұптарын тексеруден өткеннен кейін `Stmt::Generic` арқылы кілтсөздері мен ауқымын сақтайды; белгісіз сөзден немесе саннан басталатын жарамсыз сөйлемдер бірден қате береді.

walsender көшіру мәтіндік протоколы дербес кіру нүктесі арқылы талданады және SQL лексикалық талдағышынан өтпейді; ол `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` және `START_REPLICATION` командаларын қамтиды.

## Интерфейстер

### Кіру нүктелері

- `parse`: `;` белгісімен бөлінген бірнеше сөйлемді талдап, `Parsed` нысанын (`AstArena` және жоғарғы деңгейдегі `StmtId` тізімі) қайтарады.
- `parse_with`: бірнеше сөйлемді `ParseOpt` бойынша талдайды, рекурсия тереңдігінің жоғарғы шегін азайтуға болады.
- `parse_expression`: бір өрнекті талдап, arena мен `ExprAstId` нысанын қайтарады.
- `parse_expression_with`: бір өрнекті `ParseOpt` бойынша талдайды.
- `parse_replication_cmd`: бір walsender көшіру командасын талдап, `ReplicationCmd` нысанын қайтарады.
- `Lexer`: `Token` нысандарын бірінен соң бірін шығарады.
- `lookup`: компиляция кезеңіндегі кілтсөздер кестесінен мәлімет іздейді.

### Түйіндер пулы

- `AstArena`: бірыңғай түйіндер пулы және бала түйіндер байланыс пулы; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекстік дескрипторлар; `Span` байт аралығын тіркейді.
- `NodeList`: бірізді бала түйіндер аралығы; `list_slice` және `list_iter` қосымша орын бөлуді қажет етпейді.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` және `Generic`.

### Өрнектер

- `Expr`: баған сілтемелері, литералдар, параметрлер, бір/екілік операциялар, `IS` сериясындағы предикаттар, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, мәжбүрлі түрлендіру, индекс, өрісті таңдау, функция шақырулары, `CASE`, массивтер, жол құрастыру, ішкі сұраулар, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: сапасы аталған атау, тип модификаторлары, массив өлшемдері және талданғаннан кейінгі `SqlType`.

### Диагностика

- `Error`: санаты, хабарламасы, жолы, бағаны және байттық ығысуы; `sqlstate` `42601`, `54001` немесе `22025` қайтарады, ал `to_pg_diag` жолдық орнын қосады.
- Ішкі тереңдік `ParseOpt::max_depth` мәнін (тапсырма бойынша 192, нөл тапсырмасын қалпына келтіреді) асып кетсе, `stack depth limit exceeded` қайтарылады.

## Регрессиялық есік

Біріктіру тесті `tool/pg_manifest.json` ішіндегі барлық Tier-1 жиынтығын оқып, `pg/src/test/regress/sql` сөйлемдерін жекелеп талдайды.

Тек `expected` қателік деп белгіленген теріс мысалдар мен psql айнымалыларын кеңейту (`:name`), `\p`/`\r` сұрау буфері сияқты серверге жіберілмейтін қосалқы үзінділерді ғана өткізіп жібереді; қалған барлық Tier-1 сөйлемдерде нөл талдау сәтсіздігі.
