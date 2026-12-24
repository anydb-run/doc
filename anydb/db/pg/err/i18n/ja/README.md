# anydb_pg_err

PostgreSQL 19 の診断情報、SQLSTATE ディレクトリ、および `db/pg/*` 配下の共有型と組み込み関数のメタデータ。

## モジュール構造

- `pg_err`：`PgDiag` は PostgreSQL 接続の診断ペイロードであり、共有の `anydb_base::SqlDiag` が別名として使われる。
- `pg_err_gen`：生成される SQLSTATE 定数、条件名、メッセージテンプレート。`SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition`、`lookup_errmsg_sqlstate` を提供する。
- `oid`：`OidMap` は `pg_type` 由来の OID と配列 OID を管理し、ワークスペース全体における PostgreSQL 型番号の唯一の情報源となる。
- `pg_type`：`PgTypeMeta` は各型の `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray`、`typelem` を一貫して提供するとともに、拡張型名のマッピングと型名の解析を行う。
- `builtin`：組み込み関数名の完全なレジストリ。バインダー、逆パーサー、`pg_proc` 辞書で共有される。

## 機能

デフォルトではどの機能も有効にならない。`errmsg-lookup` は、ツールやテストが SQLSTATE から PostgreSQL のメッセージテンプレートを逆引きする必要がある場合にのみ有効になる。本番イメージにはデフォルトでこのテーブルは含まれない。

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 型メタデータ

`OidMap` と `PgTypeMeta` は `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql`、`db/pg/sysview` で共有される。`pg_type` ディレクトリの行および行記述中の `typlen` 値、ならびにロジカルレプリケーションの拡張型宣言はいずれもここから取得され、各レイヤーが個別に数値テーブルを維持する事態を回避する。

拡張型には `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob` が含まれる。スカラー型と一次元配列の OID はいずれも `OidMap::EXT_BASE` 以降の予約範囲に配置される。
