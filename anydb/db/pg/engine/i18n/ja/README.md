# anydb_pg_engine

プロセス内 PostgreSQL 19 エンジン。ディレクトリ、セッション、DDL、DML、ルーチン、レイヤー2状態、およびロジカルレプリケーションを組み込み、ラインプロトコルサーバーにより駆動可能な静的モジュールとして提供します。

## 解決する問題

PostgreSQL の実行スタックはラインプロトコル自体を大きく超えます。エンジンとプロトコルサーバーを同一のアプリケーション層パッケージに混在させると、他のエンジンもこのパーサーと実行器にリンクせざるを得なくなり、アプリケーション層がレビュー困難なほど肥大化します。

この crate では PostgreSQL エンジン部分のみを保持します：

- ディレクトリ永続化、テナントディレクトリ、および記述子キャッシュ
- セッションが `parser -> plan -> exec -> sysview -> gen` の全リンクを実行
- DDL、DML、パーティショニング、インデックス、トリガー、および PL/pgSQL ルーチン
- レイヤー2状態（HNSW、GIN、全文検索、スプーリング）
- 双方向ロジカルレプリケーションとプラグイン拡張のホスト

プロトコルに依存しない Keyspace、ディレクトリ変更サブスクリプション、GC および設定は [`anydb_runtime`](https://crates.io/crates/anydb_runtime) から取得します。ラインプロトコルサーバーは `anydb_pg_server` から取得します。

## 使用方法

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` に実際のテナント認証、受信レプリケーション、`pgoutput` 送信、およびラインプロトコルサーバーのタイプをバインドし、アプリケーション層で直接登録します。ダミー実装は不要です。

## 機能

- 空の機能：エンジン本体
- `mock`：プロセス内 TiKV/PD エミュレータを有効にし、テストとスタンドアロンデバッグに対応
- `pg_abi`：ネイティブ C 拡張ホストにリンク
- `builtin_all` および個々の拡張機能（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：組み込み拡張を有効に

`mock` はリリースビルドには含まれません。
