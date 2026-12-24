# anydb_pg_engine

組み込みPostgreSQL 19エンジン。ディレクトリ、セッション、DDL、DML、ルーチン、セカンダリステータス、ロジカルレプリケーションを、ラインプロトコルサーバーによって駆動される静的モジュールに統合します。

## 解決する問題

PostgreSQLの実行スタックは、ラインプロトコル自体よりもはるかに大規模です。エンジンをプロトコルサーバーと同じアプリケーション層のcrateに混ぜ込むと、他のエンジンもこのパーサーと実行器にリンクせざるを得なくなり、アプリケーション層が肥大化して監査が困難になります。

このcrateはPostgreSQLエンジンの部分のみを保持します：

- ディレクトリの永続化、ディレクトリの整理、記述子キャッシュ
- セッション実行：完全な `parser -> plan -> exec -> sysview -> gen` パイプライン
- DDL、DML、パーティショニング、インデックス、トリガー、およびPL/pgSQLルーチン
- セカンダリステータス（HNSW、GIN、全文検索、スプーリング）
- 双方向論理レプリケーションとプラグイン拡張ホスト

プロトコルに依存しないKeyspace、ディレクトリ変更の購読、GC、および設定は [`anydb_runtime`](https://crates.io/crates/anydb_runtime) から取得します。ラインプロトコルサーバーは `anydb_pg_server` から取得します。

## 使用方法

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` は、実際の組織認証、インバウンドレプリケーション、`pgoutput` アウトバウンド、およびラインプロトコルサーバーのタイプに接続します。アプリケーション層は、ダミーコードを必要とせずに直接登録できます。

## 機能

- 何の機能も有効にしていない場合：エンジンコア
- `mock`：組み込みTiKV/PDシミュレーターを有効にし、テストや単一ノードでのデバッグに使用します
- `pg_abi`：ネイティブC拡張ホストをリンクします
- `builtin_all` および各独立拡張機能（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：組み込み拡張を有効にします

`mock` はリリースビルドでは除外されます。
