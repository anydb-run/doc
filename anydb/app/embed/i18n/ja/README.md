# anydb

`anydb` は AnyDB 組み込みエンジンのアセンブリおよびプロトコルエントリポイントパッケージです。`anydb_runtime`、`anydb_pg_engine`、`anydb_pg_server` を基盤として、純粋な静的割り当てによる `PgModule` モジュール登録と `PgProtocolServer` プロトコルサービスのアセンブリを提供し、デーモンプロセス `anydb_srv` とプロセス内呼び出し元で共有されます。

プロトコルに依存しない5つのビューのキー空間、コントロールプレーンディレクトリ、CDC 無効化サブスクリプション、課金、GC セーフティポイントの調整は `anydb_runtime`（`CoreClusterRuntime`、`CoreKeyspaceSet`、`AnyDbConfig`）が担当します。PostgreSQL 19 エンジンコンテキスト、SQL セッション、ロジカルレプリケーションバックエンドは `anydb_pg_engine`（`EngineCtx`、`SessionHandle`、`EmbedSqlSession`、`EmbedReplBackend`、`PgOrgAuth`、`KvOpener`、`AnyDbBuilder`、`AnyDbInstance`）が担当し、ストレージアクセスはすべて `anydb_spi_kv::KvStore` の静的インターフェースを介して静的に接続されます。

## モジュールとプロトコルのアセンブリ

```rust
use std::{net::SocketAddr, rc::Rc};

use anydb::{
  PgModule, PgProtocolServer, module_addr, module_desc, open_protocol_server, server_module_set,
};
use anydb_pg_engine::{AnyDbConfig, EngineCtx, cdc_feed::BackgroundCdcFeed};
use anydb_pg_net::NetCfg;
use anydb_pg_server::ServerCfg;
use anydb_spi_kv::KvStore;

fn build_pg_server<B: KvStore + Clone + 'static>(
  store: B,
  base_addr: SocketAddr,
) -> Result<(SocketAddr, PgProtocolServer<B, BackgroundCdcFeed>), Box<dyn core::error::Error>> {
  let desc = module_desc::<PgModule>();
  let listen_addr = module_addr(base_addr, desc);
  let _modules = server_module_set();

  let engine = Rc::new(EngineCtx::from_backend(store, &AnyDbConfig::default())?);
  let srv = open_protocol_server::<B, BackgroundCdcFeed>(
    engine,
    None,
    ServerCfg::default(),
    NetCfg::default(),
  )?;
  Ok((listen_addr, srv))
}
```

## 主要なエクスポート

- `PgModule`: `anydb_pg_engine` 由来の PostgreSQL プロトコルモジュールの記述です。デフォルトポートは `5432`、キー空間サフィックスは `"pg"` です。
- `EngineModuleDesc`: `engine: EngineId`、`default_port: u16`、`keyspace_suffix: &'static str` を含みます。`module_desc::<M>()` によって投影され、`module_li()` 内で現在コンパイルで有効なモジュールが列挙されます。
- `module_addr`: 指定されたリッスンアドレス `base` と `EngineModuleDesc::default_port` を基に、モジュールのリッスンアドレスを生成します。
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` を基盤とする静的割り当てプロトコルサービスの型で、`anydb_spi_net::ProtocolServerSpi` を実装します。
- `open_protocol_server`: `Rc<EngineCtx<B>>`、オプションのデフォルトテナント `default_org`、`ServerCfg`、`NetCfg` を用いて `PgProtocolServer<B, C>` をアセンブリします。
- `server_module_set`: `PgModule` を含むコンパイル時静的 `ServerModuleSet` を構築します。

## 機能スイッチ

現在、このパッケージは PostgreSQL 組み込み拡張と ABI のスイッチのみを公開します（デフォルトで `default = ["builtin_all", "pg_abi"]` が有効）：

- `builtin_all`: `pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`、`pgext` を同時に有効にします。
- `pg_abi`: `anydb_pg_engine/pg_abi` の有効化を透過的に伝播します。

## 設定とストレージアーキテクチャ

組み込みおよびランタイムの設定 `AnyDbConfig` は `anydb_runtime`（および `anydb_pg_engine` からの再エクスポート）によって定義され、ローカルデータディレクトリ `data_dir`、マルチノードピアエンドポイント `peer_endpoint_li`、キー空間プレフィックス `keyspace`、コア計画 `worker_core_cnt` / `pin_cpu_li`、演算子メモリ `work_mem` とページングウィンドウ `paging_min` / `paging_max`、デフォルトタイムアウトテンプレート `default_org_timeout`、AutoID キャッシュ `autoid`、`on_conflict_defer_autoid`、TLS リッスンポリシー（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）、およびメトリクス書き込みパラメータ `usage_flush_interval_ms` / `usage_hourly_retention_day` をカバーします。

すべてのキー空間ビューとトランザクションの読み書きは、`anydb_spi_kv::KvStore` の静的ジェネリクスを介してアクセスされます：

- 本番デーモンプロセスでは、`anydb_srv` がシャードリースとオブジェクトストレージリンク（`ShardMgr` + `KvRpcClient` + `ObjStore`）を介して `KvStore` のアダプテーションを実装します；
- テストおよび組み込み検証では、`KvStore` を実装するストレージインスタンス（例: `anydb_mock_kv::spi::ScopedMemKvStore`）を直接渡し、`EngineCtx::from_backend`、`SessionHandle` または `AnyDbBuilder` と組み合わせてシングルコアまたはマルチコアのトポロジーを構築できます。

主要な設定制約：

- `default_org_timeout` は `CREATE ORG` によるテナント作成時のデフォルトテンプレートとしてのみ機能し、デフォルトの `0` は制限なしを意味します。セッションの有効タイムアウトは、テナント、データベース、ロール、セッションの4層における非ゼロ設定の最小値が採用されます。
- `tls_mode` のデフォルトは `TlsMode::Disabled` です。`tls_cert` / `tls_key` に証明書を設定するだけでは TLS は自動で有効にならず、`TlsMode::Require` を使用するには証明書と秘密鍵の両方を提供する必要があります。
- `worker_core_cnt` は `1` 以上でなければならず、`paging_min` は `paging_max` を超えることはできません。
