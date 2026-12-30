# anydb_runtime

コアごとに共有されるプロトコル非依存型クラスタランタイム。PostgreSQL、MariaDB、Oracle、Valkey のフロントエンドはこの層を共有し、どのフロントエンドも別のプロトコルパッケージに逆依存することを防ぐ。

## 解決する問題

計算ノードの各コアでは、Keyspace の解析、ディレクトリのオープン、組織と使用量の読み取り、ディレクトリ変更の購読、GC セーフポイントの推進が必要です。これらの機能はワイヤプロトコルに依存しないため、プロトコルパッケージ内に置くとエンジン間で相互依存を強制されてしまいます。

本 crate はプロトコル非依存部分のみを保持します：

- 5 ビューの Keyspace 解析（`<prefix>_sys` と 4 つの `<prefix>_<engine>`）
- ディレクトリ、組織プレーン、およびエンジン横断の使用量集計
- 順序付きディレクトリ変更購読とコア横断の無効化投影
- PD セーフポイントの登録とディレクトリ GC キューの推進

## 使用方法

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

実際のクラスタでは `CoreClusterRuntime::connect_real` に切り替えます。残りのインターフェースは同一です。

## フィーチャ

- 空フィーチャ：実際の TiKV/PD パスのみ
- `mock`：プロセス内 TiKV/PD シミュレータを有効にし、テストやスタンアロンでのデバッグに利用します。
- `sql`：プロトコル非依存の SQL 実行環境 `SqlRuntimeEnv` を付属し、SQL 方言フロントエンドでの再利用に利用します。

`mock` はリリースビルドには含まれません。`sql` は実行コンテキスト、方言、トークン化、パーティショニング、タプルキーのみを導入し、プロトコルパーサーは一切導入しません。
