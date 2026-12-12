# anydb_parser

PostgreSQL 19 SQL フロントエンド：単一スキャンの DFA トークナイザ、フラットな `AstArena` と再帰下降パーサ。

クエリ、DML、DDL、権限、トランザクション、診断ステートメント、マルチテナント拡張、および論理レプリケーションコマンドをカバーし、`i8`..`u128` 拡張整数型、`$n` および `:name` パラメータを提供する。

識別子とリテラルはソースコードから直接借用し、キーワードはコンパイル時 `phf` テーブルで分類する。ステートメント、式、句のノードは連続ノードプールに格納され、`StmtId`、`ExprAstId`、`NodeList` でアドレッシングする。単一ノードでは `Box` やネストした `Vec` を生成しない。

## 使用

クエリを解析し、CTE と集合演算をチェックする：

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // 再帰 CTE を解析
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

DML を解析し、競合処理と `RETURNING` をチェックする：

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 複数行 VALUES、ON CONFLICT と RETURNING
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

式のみの解析には `parse_expression` を使用する：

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

- `SELECT`：`WITH [RECURSIVE]`、集合演算、グループ集、ウィンドウ、`ORDER BY`/`LIMIT`/`FETCH`、行ロック、`FROM` 関数、`WITH ORDINALITY` と `ROWS FROM`。
- ベクトル演算子 `<->`、`<=>`、`<#>`、`<+>` は汎用演算子優先度で解析され、目標列、`WHERE`、`ORDER BY` で使用できる。
- `INSERT`：複数行 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 `DO SELECT` 構文ゲート：`RETURNING` 欠如、裁定対象欠如、`RETURNING WITH` エイリアス競合はすべて解析時に `42601` を返す。片側のみ改写した場合、明示エイリアスがもう片側のデフォルト `old`/`new` と同名でも同様にエラーとなる。
- `UPDATE`：`SET` 代入、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、結合ソース、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/パス/`PROGRAM`、クエリソースおよび全オプション形式。

DDL と権限：

- `CREATE/ALTER/DROP TENANT`、`USE TENANT`、および `SET`/`SHOW`/`RESET` の `tenant` などのセッションパラメータ。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 列制約、表制約、主キー・外部キー、`CHECK`、`DEFAULT`、`GENERATED ... AS (...)` の `STORED`/`VIRTUAL`、`UNIQUE NULLS [NOT] DISTINCT`、識別列。
- `INDEX` の `UNIQUE`、`CONCURRENTLY`、`INCLUDE`、部分インデックスとアクセスメソッド（`hnsw`/`ivfflat` の `vector_l2_ops`、`vector_cosine_ops`、`vector_ip_ops` 演算子クラスを含む）。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（列リストと `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：接続文字列、パブリケーションリスト、`REFRESH`、`ENABLE`/`DISABLE` とオプション。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行レベルセキュリティ：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

制御と診断：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `EXPLAIN` の `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` と `FORMAT` オプション、および `DO $$ ... $$`。
- 構造化ツール文：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

個別にモデル化されていない PostgreSQL 文（`REINDEX` など）は、括弧の対応チェックを通過した後、`Stmt::Generic` としてキーワードと範囲を保持します。未知の単語や数字で始まる不正な文は、そのままエラーになります。

walsender のテキスト複製プロトコルは独立したエントリポイントで解析され、SQL 単語解析器を経由しません。`IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT`、`START_REPLICATION` をカバーします。

## インターフェース

### エントリ

- `parse`：`;` で区切られた複数の文を解析し、`Parsed`（`AstArena` と最上位の `StmtId` リスト）を返します。
- `parse_with`：`ParseOpt` に従って複数の文を解析し、再帰深度の上限を調整できます。
- `parse_expression`：単一の式を解析し、arena と `ExprAstId` を返します。
- `parse_expression_with`：`ParseOpt` に従って単一の式を解析します。
- `parse_replication_cmd`：walsender の複製コマンドを 1 件解析し、`ReplicationCmd` を返します。
- `Lexer`：`Token` を 1 つずつ生成します。
- `lookup`：コンパイル時キーワードテーブルを照会します。

### ノードプール

- `AstArena`：単一のノードプールと子ノードリンクプール。`push`、`push_expr`、`push_stmt`、`push_list`。
- `StmtId`、`ExprAstId`、`NodeId`：`u32` インデックスハンドル。`Span` はバイト範囲を記録します。
- `NodeList`：連続する子ノードの範囲。`list_slice`、`list_iter` は割り当てを必要としません。
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseTenant`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify`、`Generic`。

### 式

- `Expr`：列参照、リテラル、パラメータ、単項/二項演算、`IS` 系述語、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、キャスト、インデックス、フィールド選択、関数呼び出し、`CASE`、配列、行構築、副問い合わせ、`EXISTS`、`COLLATE`、`AT TIME ZONE`、`DEFAULT`。
- `TypeName`：修飾名、型修飾子、配列次元、および解析後の `SqlType`。

### 診断

- `Error`：カテゴリ、メッセージ、行、列、バイトオフセット。`sqlstate` は `42601`、`54001` または `22025` を返し、`to_pg_diag` はソース上の位置情報を付加します。
- ネスト深度が `ParseOpt::max_depth`（デフォルト 192、0 の場合はデフォルトに復帰）を超えると、`stack depth limit exceeded` を返します。

## リグレッションゲート

統合テストは `tool/pg_manifest.json` の全 Tier-1 スイートを読み込み、`pg/src/test/regress/sql` の文を 1 件ずつ解析します。

`expected` がエラーとしてマークされている負のテストケース、および psql 変数展開（`:name`）や `\p`/`\r` クエリバッファなどサーバーに送信されないフィクスチャの断片のみをスキップします。それ以外の全 Tier-1 文は解析失敗ゼロです。
