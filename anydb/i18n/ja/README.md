# AnyDB

AnyDB は純 Rust で実装された分散型マルチプロトコルデータベースであり、[TiKV](https://github.com/tikv/tikv) のキーバリューストアとコア毎のロックフリースケジューリングを基盤として構築されており、PostgreSQL(PG)、MariaDB(MySQL)、Oracle(IvorySQL)、Valkey(Redis) の4種のプロトコルにネイティブ対応しています。

複数プロトコルを同一の分散ストレージ・マルチテナント・メトリクス基盤に統合し、エンジンごとに個別にクラスタを管理する手間を排除します。同時に、数千万規模までの滑らかな水平スケーリングと、百万規模のアイドル接続のホスティングに対応しています。

独立プライマリDBとして動作する他、AnyDB は既存の PostgreSQL(PG)、MariaDB(MySQL)、Oracle、Valkey(Redis) プライマリに直接セカンダリとしてマウントでき、リモートバックアップ、リードオンリー分析の分散、段階的マイグレーションに利用できます。

## プロトコルサポート

サーバー側ではデフォルトで全プロトコルが有効化されており、Cargo の feature フラグで必要に応じて切り詰めることができます。各プロトコルは独立したポートでリスニングし、設定可能なプレフィックスで互いの Keyspace を分離するため、1つの TiKV クラスターで複数の互いに干渉しない AnyDB インスタンスを運用できます。

| プロトコル | デフォルトポート | 機能フラグ | 互換性・レプリケーション範囲 |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 プロトコルおよび `pgoutput` による双方向論理レプリケーション |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 プロトコルおよび Binlog による双方向レプリケーション |
| Oracle(IvorySQL) | `1521` | `oracle` | [IvorySQL](https://github.com/IvorySQL/IvorySQL) のセマンティクス、TNS プロトコル、ロジカル変更ストリームを参照
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 プロトコル（デフォルト RESP2、`HELLO 3` による RESP3 アップグレードに対応）、Lua 5.1/Function（デフォルト RESP2、`setresp(3)` による RESP3 有効化に対応）、`PSYNC2`/AOF レプリケーション

メインフローの互換性及びオープンソースアプリ・管理ツールに関するエンドツーエンド回帰テストは [compat](https://atomgit.com/anydb/compat) にあります。

## レプリカとリモートバックアップ

各プロトコルのネイティブ複製ストリームを通じて接続することで、AnyDB は既存の業務プライマリ DB やアプリケーションコードを変更せずに、レプリカとしてデータを同期できます：

- リモート DR バックアップ：データセンターをまたいで上流プライマリ DB の変更を購読し、同一の TiKV クラスターに集中して永続化します。
- 読み取り専用とレポートのトラフィック分散：業務の読み取り専用クエリ、統計エクスポート、バックアップ取得を引き受け、ソースプライマリ DB の負荷を軽減します。
- 双方向ループ防止とグレーデッド切替：トランザクションの出所識別によってループ複製を回避し、移行期間中の二重書き込み比較と切替演習をサポートします。

## マルチテナントとガバナンス

- テナントとデータベースの分離：`u64` 単位テナント識別と `u64` 単位データベース識別に対応。アイドルテナントは約 1 KB のメタデータのみを占有し、独立スレッドや空の Region は割り当てません。
- 接続スケジューリングとデハイドレーション：[hio](https://crates.io/crates/hio) をベースにコアごとのバインドとロックフリーなネットワークイベントループを実装。アイドル接続の状態はデハイドレーションして一時停止でき、メモリ下限を制御します。
- 4 層タイムアウトガバナンス：テナント、データベース、ユーザー、セッションの 4 層から最小の非ゼロ値をタイムアウト上限として採用し、スロークエリと長時間トランザクションを統一的に制約します。
- 使用量に基づく課金：テナントごと、データベースごと、ユーザーごとに読み書き・計算・ストレージの使用量をリアルタイムで集計し、マルチテナント課金体系の構築を容易にします。

## 大規模コンテナと中国語分かち書き

- 億規模コンテナストレージ：Valkey(Redis) の Hash、Set、ZSet、List、Stream、Bitmap はバージョン付きサブキーに分割して TiKV に格納。大コンテナの削除はバージョン切替とバックグラウンド非同期クリーンアップで処理し、ブロッキングキューは変更ストリームとコア間通知でウェイクアップします。
- 中国語分かち書きと全文検索：SQL 全文検索と Valkey 検索は、[mcut](https://crates.io/crates/mcut) の中国語分かち書きと [lexf](https://crates.io/crates/lexf) の語形正規化を共有して逆インデックスを構築します。

## モジュール構成

| ディレクトリ | 責務 |
| --- | --- |
| `core/` | プロトコル非依存の型、算術符号化、タプルシリアライズ、ベクトル化式評価 |
| `codec/` | 二進符号化とコード生成ツール |
| `kv/` | TiKV gRPC 転送層、フロー制御、Keyspace ハンドラ、トランザクション調整 |
| `engine/` | ディレクトリメタデータ、AutoID、インデックス、トランザクションストレージ、オンライン DDL、パーティションと全文検索 |
| `pg/` | PostgreSQL ワードラインプロトコル、ネットワークアクセス、SPI、ロジカル複製、サーバーサイド |
| `sql/` | SQL パース、オプティマイザ、実行計画生成、システムビュー、プロシージャ言語とトリガー |
| `plugin/` | 組み込み拡張プラグインと PG C ABI 互換アダプタ |
| `app/` | 組み込みランタイム、サービスデーモン、コマンドラインツール |
| `tests/` | コア互換性評価とエンドツーエンド検証ケース |

## コンテナの高速起動

独立した [AnyDB コンテナデプロイリポジトリ](https://github.com/anydb-run/docker) をクローンするだけで、デモクラスタや内蔵コンソール付きのローカル開発環境をワンクリックで体験できます：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小デモクラスタ（データは ./data/pd と ./data/tikv に永続化マウント）
mkdir -p data/pd data/tikv && docker compose up -d

# または、パスワード不要の pgAdmin コンソール付きローカル開発環境をワンクリックで起動
cd dev && ./up.js
```

中国国内のネットワークでは、AtomGit のアドレス `https://atomgit.com/anydb/docker.git` を使用できます。詳細な設定とパラメータについては、[docker](https://atomgit.com/anydb/docker) を参照してください。

## ビルドと実行

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

設定ファイルは [NestedText](https://nestedtext.org/) 形式（[serde_nt](https://crates.io/crates/serde_nt) でパース）を採用：

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`：API v2 の Keyspace 名。
- `auto_create_keyspace`：Keyspace が存在しない場合に PD 経由で自動作成するか。
- `worker_core_cnt`：ワーカーコア数。別途、CDC と GC を担当するインフラストラクチャコアを 1 つ自動で割り当てます。
- `plain_listen`：平文サービスのリスンアドレス。
- `admin_listen`：管理エンドポイントと監視メトリクスのリスンアドレス。
- `default_tenant_timeout`：新規テナントのデフォルトタイムアウトテンプレート（ミリ秒、`0` は無制限を意味）。
- `tls_mode`：転送セキュリティモード。`disabled`、`allow`、`require` をサポート。
- `tikv.pd_endpoint_li`：カンマ区切りの PD ノードアドレスリスト。

性能ベンチマークと比較結果は [bench](https://atomgit.com/anydb/bench) を参照。
