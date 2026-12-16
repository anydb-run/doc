# anydb_parser

PostgreSQL 19 SQLフロントエンド：シングルパスDFAレキサー、フラットな`AstArena`、および再帰下降パーサー。

クエリ、DML、DDL、権限、トランザクション、診断ステートメント、マルチ組織拡張、論理レプリケーションコマンドをカバーし、`i8`..`u128`の拡張整数型と`$n` / `:name`パラメータをサポートする。

識別子とリテラルはソースから直接借用される。キーワードはコンパイル時`phf`テーブルで分類される。ステートメント、式、句のノードは`StmtId`、`ExprAstId`、`NodeList`でアドレス指定される連続ノードプールに格納され、個々のノードは`Box`やネストされた`Vec`を割り当てない。

## 使用例

クエリを解析し、CTEと集合演算を検査する：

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

DMLを解析し、競合処理と`RETURNING`を検査する：

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 複数行VALUES、ON CONFLICT、およびRETURNING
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

式のみを解析する場合は`parse_expression`を使用する：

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

- `SELECT`：`WITH [RECURSIVE]`、集合演算、グループ化セット、ウィンドウ、`ORDER BY`/`LIMIT`/`FETCH`、行ロック、`FROM`関数、`WITH ORDINALITY`、`ROWS FROM`。
- ベクトル演算子 `<->`、`<=>`、`<#>`、`<+>` は汎用演算子優先順位で解析され、ターゲット列、`WHERE`、`ORDER BY`に出現し得る。
- `INSERT`：複数行 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 `DO SELECT` 構文制御：`RETURNING` の欠落、仲裁対象の欠落、または `RETURNING WITH` のエイリアス競合は、いずれもパース時に `42601` を返す。片側のみ書き換えられた場合、もう片側のデフォルト `old`/`new` と競合する明示的なエイリアスもエラーを発生させる。
- `UPDATE`：`SET` 代入、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、ソース結合、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/パス/`PROGRAM`、クエリソース、およびすべてのオプション形式。

DDL と権限：

- `CREATE/ALTER/DROP ORG`、`USE ORG`、および `SET`/`SHOW`/`RESET` を通じた `org` などのセッションパラメータ。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- カラム制約、テーブル制約、主キー/外部キー、`CHECK`、`DEFAULT`、`GENERATED ... AS (...)` の `STORED`/`VIRTUAL`、`UNIQUE NULLS [NOT] DISTINCT`、およびアイデンティティカラム。
- `UNIQUE` を持つ `INDEX`、`CONCURRENTLY`、`INCLUDE`、部分インデックス、およびアクセスメソッド（`hnsw`/`ivfflat` 用の `vector_l2_ops`、`vector_cosine_ops`、`vector_ip_ops` オペレータークラスを含む）。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（カラムリストと `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：接続文字列、パブリケーションリスト、`REFRESH`、`ENABLE`/`DISABLE`、およびオプション。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行レベルセキュリティ：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

制御と診断：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV`、`FORMAT` オプションを持つ `EXPLAIN`、および `DO $$ ... $$`。
- ユーティリティステートメント：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

PostgreSQLステートメントで個別にモデル化されていないもの（例: `REINDEX`）は、括弧マッチング検証を通過した後、キーワードとスコープを保持したまま `Stmt::Generic` として扱われます。未知の単語や数字で始まる無効なステートメントはエラーとして拒否されます。

walsender テキスト複製プロトコルは、SQL レクサをバイパスする専用のエントリポイントを通じて解析され、`IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT`、`START_REPLICATION` をカバーします。

## インターフェース

### エントリポイント

- `parse`: 複数の `;` で区切られたステートメントを解析し、`Parsed`（`AstArena` とトップレベルの `StmtId` リスト）を返します。
- `parse_with`: `ParseOpt` に基づいて複数のステートメントを解析します。再帰深さの上限を下げることができます。
- `parse_expression`: 単一の式を解析し、arena と `ExprAstId` を返します。
- `parse_expression_with`: `ParseOpt` に基づいて単一の式を解析します。
- `parse_replication_cmd`: walsender 複製コマンドを解析し、`ReplicationCmd` を返します。
- `Lexer`: `Token` を1つずつ出力します。
- `lookup`: コンパイルタイムのキーワードテーブルを照会します。

### ノードプール

- `AstArena`: 単一のノードプールとサブノードリンクプール。`push`、`push_expr`、`push_stmt`、`push_list`。
- `StmtId`、`ExprAstId`、`NodeId`: `u32` のインデックスハンドラー。`Span` はバイト範囲を記録します。
- `NodeList`: 連続するサブノード範囲。`list_slice` と `list_iter` はアロケーションを必要としません。
- `Stmt`: `Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify`、`Generic`。

### 式

- `Expr`: 列参照、リテラル、パラメータ、単項/二項演算、`IS` 系の述語、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、キャスト、添字、フィールド選択、関数呼び出し、`CASE`、配列、行コンストラクター、サブクエリ、`EXISTS`、`COLLATE`、`AT TIME ZONE`、`DEFAULT`。
- `TypeName`: 修飾名、型修飾子、配列次元、および解析された `SqlType`。

### 診断

- `Error`: カテゴリ、メッセージ、行、列、バイトオフセット。`sqlstate` は `42601`、`54001`、または `22025` を返します。`to_pg_diag` は位置情報を含みます。
- ネスト深さが `ParseOpt::max_depth`（デフォルト 192。値がゼロの場合デフォルトに復元）を超えると、`stack depth limit exceeded` が返されます。

## レgression ゲート

統合テストは `tool/pg_manifest.json` からすべての Tier-1 スイートをロードし、`pg/src/test/regress/sql` 内のすべての文を個別に解析する。

スキップされるのは、`expected` でエラーとしてマークされたネガティブな例と、サーバーに送信されないフィクスチャ断片（psql 変数展開（`:name`）や `\p`/`\r` クエリバッファコマンドなど）のみであり、残りのすべての Tier-1 文は解析エラーがゼロであることを保証しなければならない。
