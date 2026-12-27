<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ja/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ja/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ja/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ja/mobile.24.svg" width="100%" alt="クリックして AnyDB マルチプロトコル分散データベースを試用" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB は Rust で完全に実装されたマルチプロトコルデータベースであり、統一キーバリューストアインターフェース、シングルクローズ共有ロックフリー実行時、およびローカル高密度ストレージエンジンの上に構築されています。

複数のプロトコルを統一ストレージエンジン、マルチテナンシー、および使用量計測の基盤に統合するため、エンジンごとに独立インスタンスを維持する必要がありません。スムーズなスケーリングと、数百万のアイドル接続の脱水・サスペンドに対応しています。

独立したプライマリデータベースとして運用するほか、AnyDB は既存の PostgreSQL (PG) または Valkey (Redis) のプライマリデータベースにレプリカとして直接アタッチでき、拠点間バックアップ、読み取り専用の分析オフロード、増分移行に利用できます。MariaDB と Oracle の同等機能は、現在ロードマップに組み込まれています。

## プロトコルサポート

PostgreSQL と Valkey はサーバーサイドでデフォルト有効化されており、Cargo のフィーチャフラグで必要に応じてトリムできます。MariaDB と Oracle はデフォルトのフィーチャセットに含まれておらず、明示的に有効化する必要があります。各プロトコルは独立したポートでリッスンし、キースペースプレフィックスによって専用データ範囲を分離するため、同一インスタンスが複数のワークスペースを互いに干渉させることなくホストできます。

- PostgreSQL（`pg`、デフォルト有効、デフォルトポート `5432`）：PostgreSQL 19 プロトコルおよび `pgoutput` ベースの双方向ロジカルレプリケーション。
- Valkey（`valkey`、デフォルト有効、デフォルトポート `6379`）：Valkey 9.2 プロトコル（デフォルト RESP2、`HELLO 3` で RESP3 にアップグレード）、Lua 5.1/関数（デフォルト RESP2、`setresp(3)` で RESP3 を有効化）および `PSYNC2`/AOF レプリケーション。
- MariaDB（`mariadb`、デフォルト無効、ロードマップ上、デフォルトポート `3306`）：MariaDB 13.2 プロトコルおよび双方向 Binlog レプリケーション。
- Oracle（`oracle`、デフォルト無効、ロードマップ上、デフォルトポート `1521`）：[IvorySQL](https://github.com/IvorySQL/IvorySQL) ベースのセマンティクス、TNS プロトコルおよびロジカルチェンジストリーム。

オープンソースアプリケーションおよび管理ツールの主要ワークフローとの互換性を検証するエンドツーエンドの回帰テストについては、[compat](https://atomgit.com/anydb/compat) を参照してください。

## レプリカと拠点間バックアップ

各プロトコルのネイティブなレプリケーションストリームを取り込むことで、AnyDB は既存のプライマリデータベースやアプリケーションコードを変更することなく、レプリカとしてデータを同期できます。

- 拠点間 DR バックアップ：データセンターをまたぐアップストリームプライマリ DB の変更を購読し、統一キーバリューストアに永続化します。
- 読み取り専用とレポート負荷のオフロード：読み取り専用の業務クエリ、統計エクスポート、バックアップの取得を処理し、ソースのプライマリデータベースの負荷を軽減します。
- 双方向ループの防止と段階的な切り替え：トランザクションのソース識別子を利用してレプリケーションループを防止し、移行期間中の二重書き込み比較と切り替え演習をサポートします。

## マルチテナントとガバナンス

- 組織とデータベースの分離：`u64` 型組織識別子と `u64` 型データベース識別子に対応します。アイドル状態の組織は約 1 KB のメタデータのみを消費し、専用スレッドや空き領域は割り当てられません。
- 接続スケジューリングと状態のデシリアライズ：[hio](https://crates.io/crates/hio) を活用して、コアごとのバインドとロックフリーのネットワークイベントループを実現します。アイドル接続の状態はデシリアライズして一時停止できるため、メモリベースラインを合理的な範囲内に抑えられます。
- 4 段階のタイムアウト制御：組織、データベース、ユーザー、セッションの各レベルで設定された非ゼロの最小値をタイムアウトの上限とし、遅延クエリと長時間トランザクションに統一された制約を適用します。
- 利用量計測とコスト配分：組織、データベース、ユーザーごとに読み書き、計算、ストレージの利用量をリアルタイムで集計し、マルチ組織向けの課金システムの構築を支援します。

## 超大容量コンテナと中国語の分かち書き

- 数億レベルのコンテナストレージ：Valkey (Redis) 内の Hash、Set、ZSet、List、Stream、Bitmap コンテナは、バージョン付きサブキーに分割されてキーバリューストアに格納されます。大規模コンテナはバージョン切り替えと非同期バックグラウンドクリーンアップを組み合わせることで削除され、ブロッキングキューのウェイクアップはチェンジストリームとコア間通知によって駆動されます。
- 中国語の分かち書きと全文検索：SQL 全文検索と Valkey Search は、いずれも [mcut](https://crates.io/crates/mcut) を用いて中国語の分かち書きを行い、[lexf](https://crates.io/crates/lexf) で語形正規化を実施して逆インデックスを構築します。

## ロードマップ：MariaDB と Oracle

現段階でのユーザー向け提供範囲は、PostgreSQL、Valkey、および共有基盤コンポーネントです。MariaDB と Oracle のプロトコル、方言、システムビュー、レプリケーション、互換性スイートは、コードベースと回帰テストのゲートに引き続き含まれていますが、デフォルトのリリースには含まれません。

- `app/srv` と `app/embed` のデフォルトの Cargo フィーチャには `pg`、`valkey`、`builtin_all`、`pg_abi` のみが含まれます。MariaDB または Oracle をビルドするには、`mariadb` または `oracle` フィーチャを明示的に有効にする必要があります。
- コンテナとローカル開発の設定では、`mariadb.enabled` と `oracle.enabled` がデフォルトで `false` に設定されています。専用の統合設定で再度有効にできます。
- 関連するタスクカードは `issue/next/` ディレクトリにあり、互換性スイート、管理、レプリケーション、エコシステムアプリケーション、パフォーマンスなどのカテゴリに分類されています。現在のメインラインでは、これらのために並行開発チャネルはまだ割り当てられていません。
- `./test.sh` と `./sh/clippy.sh` は引き続き `--all-features` を使用するため、2 つのエンジンに関する既存のテストは、現在の受入目標ではなく、回帰テストのゲートとして引き続き機能します。

これらの再度有効化には、まず PostgreSQL、Valkey、共有基盤コンポーネントの P0/P1 未完了タスクを完了し、少なくとも 1 つの再現可能な実アプリケーションの受入パスを提供し、それらが共有実行器やプロトコルパスを再び占有しないことを確認する必要があります。

## モジュール構成

- `core/`：プロトコル非依存の基本型、算術符号化、タプルシリアライズ、全文検索の基盤構造、およびベクトル化式評価。
- `net/`：プロトコル横断で共有されるネットワークプリミティブとリスナーの組み立て。
- `kv/`：統一ストレージインターフェース（`spi`）、コンパクト形式、ローカル LSM エンジン、MVCC トランザクション、シャーディングルーティング、RPC、および非同期圧縮。
- `engine/`：ディレクトリメタデータ、AutoID、インデックス、トランザクションストレージ、オンライン DDL、パーティション、全文検索、組織ディレクトリ、使用量計測、および変更キャプチャ。
- `sql/`：SQL 方言、中間表現、プラン最適化、実行器、仮想マシン、およびトリガー。
- `db/pg/`：PostgreSQL プロトコル、パース、バインド、ネットワークアクセス、エンジン、システムビュー、およびロジカルレプリケーション。
- `db/valkey/`：Valkey プロトコル、ストレージ、サーバー、レプリケーション、キュー、Lua、JSON、および検索。
- `db/mariadb/`、`db/oracle/`：ロードマップ上の MariaDB と Oracle のプロトコルおよび実装。
- `plugin/`：組み込み拡張プラグインと PG C ABI 互換アダプタ。
- `app/`：組み込み実行時、サービスデーモン、管理インターフェース、およびコマンドラインツール。
- `dev/`：テストスタブと開発支援実行時。
- `tests/`：コア互換性評価とエンドツーエンド検証のテストケース。

## コンテナによるクイックスタート

独立した [AnyDB コンテナデプロイリポジトリ](https://github.com/anydb-run/docker) をクローンすると、ワンクリックでローカルシングルノード環境または組み込みコンソール付き開発環境を起動できます：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# 最小シングルノードサービス（データを ./data/anydb に永続化マウント）
./up.js

# または、パスワード不要の pgAdmin 4、phpMyAdmin、DbGate コンソールを含むワンクリックローカル開発環境を起動
./dev.js
```

中国大陸地域のネットワークでは、AtomGit のアドレス `https://atomgit.com/anydb/docker.git` を代わりに使用できます。設定オプションとパラメーターの詳細については、[docker](https://atomgit.com/anydb/docker) を参照してください。

## ビルドと実行

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### テストの実行

リポジトリのルートディレクトリで `./test.sh` を実行すると、すべての機能が有効になり、通常のテストが実行されて失敗項目が集計されます。開発時には `-p` でパッケージを、`--test` でテストグループを選択し、無関係なテストのコンパイルを避けます。末尾にテストケース名の断片を追加することもできます。

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey の権限、コマンド、ネットワーク、パイプライン、ストレージのテストケースはそれぞれ `access`、`command`、`network`、`pipeline`、`storage` の下にあります。新しいテストケースは対応するディレクトリに配置し、`main.rs` でモジュールを登録します。独立したグローバルアロケーターを必要とするテストは個別にコンパイルします。

管理インターフェースには独立したワークスペースがあり、`./app/admin/test.sh` を実行するとローカルの権限と使用量の読み書きをチェックできます。`--all` を追加すると、実際のデータベース作成、計算グループ、課金フローも同時に検証できますが、その前に `anydbd` をビルドする必要があります。

### 設定

設定ファイルは [NestedText](https://nestedtext.org/) 形式を採用し、[serde_nt](https://crates.io/crates/serde_nt) によって解析されます：

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`：各エンジンで共有されるキースペースプレフィックス。
- `node_id`：グローバルに一意のノード番号。
- `auto_create_keyspace`：キースペースが存在しない場合に自動作成するかどうか。
- `worker_core_cnt`：ワーカーコア数。システムは CDC と GC 用にインフラストラクチャコアを 1 つ自動的に追加割り当てします。
- `admin_listen`：管理インターフェースと監視メトリクスのリッスンアドレス。
- `default_org_timeout`：新規作成された組織にデフォルトで適用されるタイムアウトテンプレート。単位はミリ秒（`0` は無制限を意味します）。
- `tls_mode`：転送セキュリティモード。`disabled`、`allow`、`require` をサポートし、後者 2 つは `tls_cert` と `tls_key` の両方を設定する必要があります。
- `pg`、`mariadb`、`oracle`、`valkey`：各エンジンの独立した設定セクション。`enabled` でリッスンの有効/無効を制御し、`plain_listen` で平文リッスンアドレスを設定します。
- `valkey.inline_value_max_byte`：値をインライン保存する上限。これを超えるとチャンクパスに切り替わります。

## プレビルドリリースとクロスプラットフォームビルド

`pg-v*` タグをプッシュするたびに、ワークフローは Linux コンテナ内で Linux、macOS、Windows（MSVC）の6ターゲット向けリリースパッケージ（`anydb.pg-<os>-<arch>.tar.zst` と `SHA256SUMS.txt`）を並行ビルドし、GitHub Releases に公開します。

ローカルでのビルド試行、検証、ワンクリックリリースの手順：

```bash
# ローカル Docker でクロスコンパイルし、全ターゲットを検証（既定では ci/env/local.env のミラーソースを使用）
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# ワンクリックリリースをプレビューまたは実行（VERSION を更新し、コミット、タグ付けして SSH で GitHub にプッシュ）
./dist.js --dry-run
./dist.js
```

階層化された環境変数（`ci/env/base.env`、`ci/env/ci.env`、`ci/env/local.env`）、定期的なイメージ更新、ワークフロースクリプトの説明については、[クロスプラットフォームリリースと継続的インテグレーション](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) を参照してください。

パフォーマンス負荷テストおよび比較結果については、[bench](https://atomgit.com/anydb/bench) を参照してください。
