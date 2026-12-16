# anydb_pg_err

PostgreSQL 19 の診断情報、SQLSTATE ディレクトリ、および `db/pg/*` 配下の共有型と組み込み関数のメタデータ。

## モジュール構造

- `pg_err`: `PgDiag` は PostgreSQL 接続の診断ペイロードであり、共有の `anydb_base::SqlDiag` にエイリアスされています。
- `pg_err_gen`: 生成された SQLSTATE 定数、条件名、およびメッセージテンプレート。`SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition`、`lookup_errmsg_sqlstate` を公開します。
- `oid`: `OidMap` は `pg_type` 由来の OID と配列 OID を管理し、ワークスペース全体における PostgreSQL 型番号の唯一の情報源として機能します。
- `pg_type`: `PgTypeMeta` は各型の `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray`、`typelem` を一貫して提供するとともに、拡張型の名前マッピングと型名解決も提供します。
- `builtin`: バインダー、デパーサー、および `pg_proc` 辞書で共有される、組み込み関数名の完全なレジストリ。

## 機能

デフォルトでは機能が有効になっていません。`errmsg-lookup` は、ツールやテストが SQLSTATE から PostgreSQL のメッセージテンプレートを逆引きする必要がある場合にのみ有効になります。本番イメージにはこのテーブルはデフォルトで含まれません。

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 型メタデータ

`OidMap` と `PgTypeMeta` は `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql`、`db/pg/sysview` で共有されます。`pg_type` ディレクトリの行および行記述における `typlen` 値、並びに論理レプリケーション用の拡張型通知は、すべてここから取得されることで、各レイヤーが独自に数値テーブルを維持する必要がなくなります。

拡張型には `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob` が含まれます。スカラー型および一次元配列の OID は、`OidMap::EXT_BASE` の直後の予約範囲内に属します。
