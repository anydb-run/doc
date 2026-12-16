# anydb_pg_engine

インプロセスPostgreSQL 19エンジン。カタログ、セッション、DDL、DML、ルーチン、セカンダリステート、および論理レプリケーションを、ワイヤプロトコルサーバーによって駆動される静的モジュールに統合します。

## 解決する問題

PostgreSQLの実行スタックは、ワイヤプロトコル自体よりもはるかに大規模です。エンジンとプロトコルサーバーを単一のアプリケーション層クレートに混合すると、他のエンジンもこのパーサーと実行者をリンクせざるを得なくなり、アプリケーション層が肥大化して監査が困難になります。

このクレートは、PostgreSQLエンジンの部分のみを保持します：

- カタログ永続化、orgカタログ、および記述子キャッシュ
- セッション実行：`parser -> plan -> exec -> sysview -> gen` の完全なパイプライン
- DDL、DML、パーティショニング、インデックス、トリガー、およびPL/pgSQLルーチン
- セカンダリステート（HNSW、GIN、全文検索、スプール）
- 双方向論理レプリケーションとプラグイン拡張ホスト

プロトコルに依存しないKeyspace、カタログ変更サブスクリプション、GC、および設定は[`anydb_runtime`](https://crates.io/crates/anydb_runtime)から提供されます。ワイヤプロトコルサーバーは`anydb_pg_server`から提供されます。

## 使用方法

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`は、本番のorg認証、インバウンドレプリケーション、`pgoutput`アウトバウンド、およびワイヤプロトコルサーバーの型を接続します。アプリケーション層はこれを直接登録するため、プレースホルダースタブは不要です。

## 機能

- 機能なし：エンジンコア
- `mock`：テストおよびシングルノードデバッグ用のインプロセスTiKV/PDシミュレータを有効にします
- `pg_abi`：ネイティブC拡張ホストをリンクします
- `builtin_all`および個々の拡張機能（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：組み込み拡張を有効にします

`mock`はリリースビルドから除外されます。
