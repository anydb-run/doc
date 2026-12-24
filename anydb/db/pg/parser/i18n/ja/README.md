# anydb_parser

PostgreSQL 19 SQL フロントエンド：単パス DFA 字句解析器、フラットな `AstArena`、および再帰下降パーサー。

クエリ、DML、DDL、権限、トランザクション、診断文、マルチ組織拡張、および論理レプリケーションコマンドをカバー。`i8` から `u128` までの拡張整数型と `$n` / `:name` パラメータに対応。

識別子とリテラルはソースコードから直接借用される。キーワードはコンパイル時 `phf` テーブルによって分類される。文、式、句のノードは連続したノードプールに格納され、`StmtId`、`ExprAstId`、`NodeList` によって参照される。個々のノードに `Box` やネストされた `Vec` は割り当てられない。

## 使用方法

クエリを解析し、CTE と集合演算をチェック：

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // 再帰CTEを解析する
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

DML を解析し、競合処理と `RETURNING` をチェック：

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 複数行の VALUES、ON CONFLICT、および RETURNING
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

式のみの解析には `parse_expression` を使用：

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 拡張型と名前付きパラメータ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ステートメントのカバレッジ

クエリとデータ操作：

- `SELECT`：`WITH [RECURSIVE]`、集合演算、グループ化集合、ウィンドウ、`ORDER BY`/`LIMIT`/`FETCH`、行ロック、`FROM` 関数、`WITH ORDINALITY`、および `ROWS FROM`。
- ベクトル演算子 `<->`、`<=>`、`<#>`、`<+>` は、一般的な演算子の優先順位に従って解析され、ターゲット列、`WHERE`、`ORDER BY` で使用可能。
- `INSERT`：複数行 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 の `DO SELECT` 構文ゲート：`RETURNING` の欠如、仲裁ターゲットの欠如、または `RETURNING WITH` のエイリアス競合は、いずれも解析段階で `42601` を返す。片側のみが書き換えられる場合、もう片側のデフォルトの `old`/`new` と競合する明示的なエイリアスも同様にエラーを発生させる。
- `UPDATE`：`SET` 代入、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、ソース結合、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/パス/`PROGRAM`、クエリデータソース、およびすべてのオプション形式。

DDL と権限：

- `CREATE/ALTER/DROP ORG`、`USE ORG`、および `SET`/`SHOW`/`RESET` によって設定されるセッションパラメータ（`org` など）。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 列制約、表制約、主キー/外部キー、`CHECK`、`DEFAULT`、`STORED`/`VIRTUAL` を伴う `GENERATED ... AS (...)`、`UNIQUE NULLS [NOT] DISTINCT`、および識別列。
- `UNIQUE`、`CONCURRENTLY`、`INCLUDE` を伴う `INDEX`、部分インデックス、およびアクセス方法（`hnsw`/`ivfflat` の `vector_l2_ops`、`vector_cosine_ops`、`vector_ip_ops` 演算子クラスを含む）。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（列リストおよび `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：接続文字列、パブリケーションリスト、`REFRESH`、`ENABLE`/`DISABLE`、およびオプション。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行レベルセキュリティ：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

制御と診断：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV`、`FORMAT` オプションを伴う `EXPLAIN`、および `DO $$ ... $$`。
- ユーティリティ文：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

個別にモデル化されていない PostgreSQL 文（`REINDEX` など）は、括弧の一致チェックを通過した後、そのキーワードとスコープを保持したまま `Stmt::Generic` として残されます。未知の単語や数字で始まる無効な文はエラーとして拒否されます。

walsender テキストレプリケーションプロトコルは、SQL 字句解析器をバイパスする専用エントリーポイントによって解析され、`IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT`、`START_REPLICATION` をカバーします。

## インターフェース

### エントリーポイント

- `parse`：`;` で区切られた複数の文を解析し、`Parsed`（`AstArena` とトップレベルの `StmtId` リストを含む）を返します。
- `parse_with`：`ParseOpt` に従って複数の文を解析します。再帰深度の制限を緩和できます。
- `parse_expression`：単一の式を解析し、arena と `ExprAstId` を返します。
- `parse_expression_with`：`ParseOpt` に従って単一の式を解析します。
- `parse_replication_cmd`：walsender のレプリケーションコマンドを解析し、`ReplicationCmd` を返します。
- `Lexer`：`Token` を一つずつ出力します。
- `lookup`: コンパイルタイムのキーワードテーブルを照会します。

### ノードプール

- `AstArena`：単一のノードプールと子ノードリンクプール。`push`、`push_expr`、`push_stmt`、`push_list` メソッドを提供します。
- `StmtId`、`ExprAstId`、`NodeId`：`u32` インデックスハンドル。`Span` はバイト範囲を記録します。
- `NodeList`：連続する子ノードの範囲。`list_slice` と `list_iter` はメモリ割り当てを必要としません。
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` および `Generic`。

### 式

- `Expr`：列参照、リテラル、パラメータ、単項/二項演算、`IS` 系述語、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、型変換、下付きインデックス、フィールド選択、関数呼び出し、`CASE`、配列、行コンストラクタ、副問い合わせ、`EXISTS`、`COLLATE`、`AT TIME ZONE` および `DEFAULT`。
- `TypeName`：修飾名、型修飾子、配列次元、および解析後の `SqlType`。

### 診断

- `Error`：カテゴリ、メッセージ、行番号、列番号およびバイトオフセット。`sqlstate` は `42601`、`54001` または `22025` を返す。`to_pg_diag` には位置情報が含まれる。
- ネスト深度が `ParseOpt::max_depth`（デフォルト値 192。0 の場合はデフォルト値に復元）を超えた場合、`stack depth limit exceeded` が返される。

## リグレッションゲート

統合テストは `tool/pg_manifest.json` からすべての第一層テストスイートをロードし、`pg/src/test/regress/sql` 内の各ステートメントを順に解析する。

`expected` でエラーとしてマークされているネガティブサンプル、およびサーバーに送信されることのないフィクスチャ断片（例：psql 変数展開（`:name`）、`\p`/`\r` クエリバッファコマンド）のみをスキップする。それ以外のすべての第一層ステートメントは解析を通過し、失敗はゼロでなければならない。
