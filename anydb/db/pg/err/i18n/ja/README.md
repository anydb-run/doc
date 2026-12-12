# anydb_pg_err

PostgreSQL 19 の診断、SQLSTATE ディレクトリ、および `db/pg/*` で共有される型と組み込み関数のメタデータ。

## モジュール構造

- `pg_err`：`PgDiag` は PostgreSQL のワイヤーレベル診断ペイロードで、共有の `anydb_base::SqlDiag` にエイリアスされています。
- `pg_err_gen`：生成された SQLSTATE 定数、条件名、メッセージテンプレート。`SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition`、`lookup_errmsg_sqlstate` を外部に公開します。
- `oid`：`OidMap` は `pg_type` の OID と配列 OID を管理し、ワークスペース全体で唯一の PostgreSQL 型番号のソースです。
- `pg_type`：`PgTypeMeta` は各型の `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray`、`typelem` を一貫して提供するとともに、拡張型名のマッピングと型名の解析もサポートします。
- `builtin`：組み込み関数名の全リスト。バインダー、デパーサー、`pg_proc` 辞書が共通で照会します。

## 機能

デフォルトの機能は空です。`errmsg-lookup` は、ツールやテストで SQLSTATE に基づいて PostgreSQL のメッセージテンプレートを逆引きする場合にのみ有効化され、本番環境のイメージにはデフォルトでこのテーブルは含まれません。

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 型メタデータ

`OidMap` と `PgTypeMeta` は `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql`、`db/pg/sysview` で共有されます。`pg_type` ディレクトリの行、行記述子の `typlen`、ロジカルレプリケーションの拡張型宣言はいずれもここから値を取得し、各層が個別に数値テーブルを維持するのを防ぎます。

拡張型は `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob` をカバーします。スカラー型と一次元配列の OID はいずれも `OidMap::EXT_BASE` 以降の予約済み範囲に割り当てられます。
