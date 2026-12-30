# 設定ファイル参考

AnyDB は [NestedText](https://nestedtext.org/)（`.nt`）のディレクトリ形式設定を使用する。すべてのフィールドは起動時に厳格モードで検証され、スペルミスや未知のフィールドが検出されると起動が即座に拒否される。

設定ディレクトリのパース優先順位は：コマンドライン `--conf-dir` > 環境変数 `ANYDB_CONF_DIR` > デフォルトパス `/etc/anydb`。

ディレクトリ内の `node.nt` は必須ファイル。その他の `.nt` ファイルを必要に応じて配置するだけで対応するロールを有効化でき、ファイル内で `enabled: false` と明示的に記述して無効化することもできる。

## 必須：node.nt

`node.nt` はノードアイデンティティ、リスニングアドレス、コア数、転送セキュリティ、コンセンサスタポロジー、共有ランタイムパラメータを定義する。

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

トップレベルのよく使うフィールド：

- `node_id`：クラスタ内で一意なノード識別子。`anydbd` では非負整数を要求し、`anydb-compactd` では空でないテキストもサポートする。
- `worker_core_cnt`：ワーカーコア数。
- `pin_cpu_li`：任意。カンマ区切りの CPU コア割り当てリスト（例：`"1,2,3,4"`）。
- `data_dir`：ローカルデータとメタデータのディスク保存ディレクトリ。
- `keyspace_prefix`：各エンジンで共有される論理キースペースの分離プレフィックス。
- `admin_listen`：HTTP 管理・プローブリスニングアドレス。`/livez`、`/healthz`、`/metrics` 及管理インターフェースを提供。本番環境では社内ネットワークまたはローカルアドレスへのバインドを推奨する。
- `admin_uds`：ローカル管理用 Unix ソケットパス（初期化および復元コマンドに使用）。
- `node_key`：ノード HMAC 署名用鍵ファイルのパス。
- `uds_dir`：ローカルプロトコル用 Unix ソケットディレクトリ。
- `peer_listen`：ノード間 QUIC 用プライマリリスニングアドレス。
- `peer_listen_li`：任意。追加のノード間リスニングアドレスリスト（空または重複を許可しない）。
- `advertise_endpoint_li`：本ノードが外部にアドバタイズするマルチプレーンエンドポイントリスト（各項目が `addr`、任意の `net_class`（`private` または `public`）、任意の `planes`（`control` / `data` / `bulk` / `all`）、任意の `nic_group`、任意の `weight`（デフォルト `100`）をサポート）。`endpoint_li` は旧バージョンの別名で、両者は競合してはならない。
- `peer_endpoint_li`：カンマ区切りのクラスタピアアドレス文字列。
- `shutdown_grace_ms`：正常停止時のドレイン待ちウィンドウ（ミリ秒）。
- `kv_enabled`：`--roles` を未指定時に KV ロールの有効/無効を明示的に制御する。
- `consensus_enabled`：`--roles` を未指定時にコンセンサスロールの有効/無効を明示的に制御する。
- `kv_peer_li`：ノード間ルーティングに使用される KV ピアアドレスリスト。
- `obj_peer_li`：ノード間ルーティングに使用されるオブジェクトストレージピアアドレスリスト。

転送セキュリティ関連フィールド `tls`（各プロトコルモジュールが継承し、必要に応じて上書き可能）：

- `tls.mode`：TLS レベル。`disabled`、`allow`、`require` のいずれかを指定。トップレベルの `tls_mode` は別名で、両者は競合してはならない。
- `tls.cert`：PEM 証明書チェーンファイルパス。トップレベルの `tls_cert` は別名。
- `tls.key`：PEM 秘密鍵ファイルパス。トップレベルの `tls_key` は別名。
- `tls.peer_ca_cert`：証明書チェーンを検証するための CA ファイルパス。ノード間 QUIC 双方向 TLS に使用。
- `tls.peer_cert`：ノード間通信に使用される証明書チェーンファイルパス。
- `tls.peer_key`：ノード間通信に使用される秘密鍵ファイルパス。
- 上記の 3 つの `peer_*` はすべて同時に設定するか、すべて省略する必要がある。一部のフィールドのみ設定したり、空にしたりすることは禁止する。パブリックネットワークから到達可能なアドバタイズエンドポイントが存在し、検証が有効な場合、3 つとも必須となる。

コンセンサスとシャーディング関連のサブセクション `consensus`：

- `cluster_id`：グローバルで一意のゼロでないクラスタ識別子。
- `seed_li`：クラスタ起動または参加時に使用するシードノードアドレスリスト。
- `witness_li`：ウイテスノードアドレスリスト（`node_id@ip:port` または `ip:port`）。
- `consensus_peer_li`：コンセンサスメンバーリスト（`node_id@ip:port`）。
- `learner`：非投票 learner として起動するかどうか。
- `lease_ttl_ms`：プライマリノードのリース有効期限（ミリ秒）。
- `heartbeat_ms`：コンセンサスハートビート間隔（ミリ秒）。
- `election_timeout_ms`：選挙タイムアウト時間（ミリ秒）。
- `shard_count`：ブートストラップ初期化時のシャード数。
- `init_shard_li`：起動時に明示的に管理するシャード番号リスト。

その他の任意ランタイムサブセクション：

- `storage`：`data_dir` とカンマ区切りの `peer_endpoint_li` を含む。
- `autoid`：オートインクリメントキャッシュのチューニング。`max_entry`、`min_step`、`max_step`、`max_step_i32`、`ttl_ms` を含む。
- `usage`：メトリクスのディスク書き出しと保持ポリシー。`flush_interval_ms`、`hourly_retention_day`、`daily_retention_month` を含む。

## オブジェクトストレージ：obj.nt

ローカルの物理 NVMe パス、初期 Erasure Coding ストレージプール、リモートオブジェクトノードアドレスを定義する。

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

フィールド説明：

- `enabled`：オブジェクトストレージロールの有効/無効。ファイルが存在する場合、デフォルトは `true`。
- `nvme_li`：ローカルの物理 NVMe ディレクトリまたは生ブロックデバイスのリスト。各項目には必須の `path` および任意の `io_budget_cost`、`ec_k`、`ec_m` を含む（`ec_k` と `ec_m` はペアで記入するか、同時に省略する必要がある。省略時は最初のストレージプールの幾何パラメータを継承する）。
- `pool_li`：初期ストレージプールリスト。プール名は空または重複を許可しない。各項目には以下を含む：
  - `name`：ストレージプールの名称。
  - `ec`：Erasure Coding 比率 `K+M`（`K >= 1`、単ノードダイレクトライトは `1+0`）。デフォルトで `K + M <= 32` を要求。
  - `allow_wide_ec`：32 シャードを超えるワイド比率 Erasure Coding を許可するかどうか（最大 `K + M <= 255`）。
  - `stripe_byte`：ストライプユニットのバイト数。`0` を下回っては不可、デフォルトは `65536`。
  - `weight`：書き込みスケジューリングの重み。`0` を下回っては不可、デフォルトは `100`。
  - `tier`：ストレージ階層ラベル。空にすることはできません。デフォルトは `standard`。
- `obj_peer_li`：追加のリモートオブジェクトストレージノードのアドレス一覧。

## PostgreSQL プロトコル：pg.nt

PostgreSQL ワイヤプロトコルのリスニングを有効化します。

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

フィールド説明：

- `enabled`：PostgreSQL ゲートウェイを有効にするかどうか。ファイルが存在する場合、デフォルトは `true`。
- `plain_listen`：プレーンテキスト TCP リスニングアドレス。
- `tls_listen`：独立 TLS リスニングアドレス。設定した場合、有効な TLS モードが `allow` または `require` であり、かつ `cert` と `key` が存在することを要求します。
- `uds_dir`：`node.nt` の Unix ソケットディレクトリを上書き。
- `tls`：独立 TLS オーバライドセクション。`node.nt` の `tls` デフォルト設定を継承します。
- `default_org_timeout`：ステートメントのデフォルトタイムアウト上限（ミリ秒）。

## S3 オブジェクトストレージゲートウェイ：s3.nt

S3 互換オブジェクトストレージ HTTP ゲートウェイを有効化します。

```nt
enabled: true
listen: 0.0.0.0:9000
```

フィールド説明：

- `enabled`：S3 ゲートウェイを有効にするかどうか。ファイルが存在する場合、デフォルトは `true`。
- `listen`：S3 HTTP リスニングアドレス（`plain_listen` とエイリアス関係。両方設定した場合は競合してはなりません）。
- `plain_listen`：明示的なプレーンテキストリスニングアドレス。
- `virtual_host_domain_li`：バーチャルホストモードのドメイン一覧。現在の組み込みゲートウェイは最大 1 個の非空ドメインのみに対応します。

以下のフィールドは設定スキーマに定義済みですが、現在の組み込み S3 ゲートウェイでは未対応です。起動時に非空値を設定すると拒否されます：`tls_listen`、`tls`、`region`、`inline_max_byte`、`pack_volume_byte`、`storage_class_li`（サブ項目に `name`、`pool`、`ec`、`allow_wide_ec` を含む）。

## バックグラウンドコンパクション：compact.nt

ステートレスなバックグラウンド LSM コンパクションおよび孤立ファイル回収ロールを有効化します。

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

フィールド説明：

- `enabled`：コンパクションロールを有効にするかどうか。ファイルが存在する場合、デフォルトは `true`。
- `work_dir`：任意。ローカルサブコンパクションのソート用一時ディレクトリ（設定時は空にできません）。
- `poll_ms`：タスクポーリング間隔（ミリ秒）。`0` を下回っては不可、デフォルトは `1000`。
- `heartbeat_ms`：リースハートビート間隔（ミリ秒）。`0` を下回っては不可、デフォルトは `2000`。
- `lease_timeout_ms`：リースの有効期限（ミリ秒）。`heartbeat_ms` より厳密に大きくする必要があります。デフォルトは `10000`。
- `gc_grace_ms`：期限切れ SST の安全回収グレースピリッド（ミリ秒）。`0` を下回っては不可、デフォルトは `60000`。
- `max_job_cnt`：1 ラウンドあたりの最大並列コンパクションタスク数。`0` を下回っては不可、デフォルトは `4`。
- `bottommost_level`：コンパクション対象の最下層 LSM レベル。`0` を下回っては不可、デフォルトは `6`。

## サーバーレス関数ランタイム：worker.nt

サーバーレス関数の隔離インスタンスのリソースガードレールを設定します。

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

フィールド説明：

- `enabled`：関数ランタイムを有効にするかどうか。ファイルが存在する場合、デフォルトは `true`。
- `max_workers`：1 コアあたりの最大並列インスタンス数。`0` を下回っては不可、デフォルトは `8`。
- `mem_limit_mb`：1 インスタンスあたりのメモリ上限（MiB）。`0` を下回っては不可、デフォルトは `64`。
- `timeout_ms`：1 回の実行のタイムアウト上限（ミリ秒）。`0` を下回っては不可、デフォルトは `30000`。

## 定期タスク：cron.nt

ディストリビュートド定期タスクスケジューリングループのパラメータを設定します。

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

フィールド説明：

- `enabled`：定期スケジューラを有効にするかどうか。ファイルが存在する場合、デフォルトは `true`。
- `tick_ms`：スケジューリングループのチェック間隔（ミリ秒）。`0` を下回っては不可、デフォルトは `1000`。
- `max_concurrent`：1 インスタンスあたりの最大並列トリガータスク数。`0` を下回っては不可、デフォルトは `16`。

## 権威 DNS 解決：dns.nt

組み込み UDP/TCP 権威 DNS 解決サービスを有効化します。

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

フィールド説明：

- `enabled`：DNS 解決サービスを有効にするかどうか。ファイルが存在する場合、デフォルトは `true`。
- `listen_addr`：リスニング IP アドレス。
- `listen_port`：リスニングポート。
- `max_udp_payload`：UDP レスポンスの最大ペイロードバイト数。
- `rrl_per_sec`：レスポンスレート制限（毎秒）。
- `cache_max_byte`：キャッシュメモリ上限（バイト）。
- `soa_mname`：SOA プライマリネームサーバー名。
- `soa_rname`：SOA 管理者メールアドレスのドメイン。
- `soa_serial`：SOA シリアル番号。
- `soa_refresh`：SOA リフレッシュ間隔（秒）。
- `soa_retry`：SOA 再試行間隔（秒）。
- `soa_expire`：SOA 有効期限（秒）。
- `soa_minimum`：SOA 否定キャッシュの最小生存時間（秒）。
- `root_base`：ルートドメイン基準プレフィックス。

## メールサービス：mail.nt

受信、送信および転送の HTTP インターフェースを有効化します。

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

フィールド説明：

- `enabled`：メールサービスを有効にするかどうか。ファイルが存在する場合、デフォルトは `true`。
- `hostname`：対外的に宣言するメールホスト名。
- `port_li`：リスニングポート。単一文字列または文字列リスト（エイリアス `ports`）をサポート。各項目は有効なポート番号である必要があります。
- `max_msg_byte`：1 通あたりのメール最大バイト数。
- `auth_cache_ttl_ms`：認証キャッシュの有効期限（ミリ秒）。
- `auth_cache_max_byte`：認証キャッシュ上限（バイト）。
- `outbound_concurrency`：送信投達の最大並列数。
- `tls_cert_path`：メールサービス TLS 証明書のパス。
- `tls_key_path`：メールサービス TLS 秘密鍵のパス。
- `tls_enabled`：TLS を有効にするかどうか（ブール文字列）。
- `mem_budget_byte`：メモリ予算上限（バイト）。
- `max_received_hops`：`Received` ヘッダーの最大ホップ数。
- `strict_dmarc_temp_err`：DMARC 一時的エラーを厳格モードで処理するか（ブール文字列）。
- `fbl_local_parts`：フィードバックループのローカルアドレス一覧（単一の文字列または文字列リストを指定可能）。
- `trusted_fbl_domains`：信頼済みフィードバックループのドメイン一覧（単一の文字列または文字列リストを指定可能）。
- `bucket_resource_id`：関連するバケットのリソース番号。
- `forward_http_listen`：HTTP フォワードサービスのリッスンアドレス（有効なソケットアドレスであること）。
- `forward_http_trust_proxy`：HTTP フォワードがリバースプロキシヘッダーを信頼するか（ブール文字列）。
- `public_base_url`：外部アクセス用のルート URL（`http://` または `https://` で始まること）。

## 一般的な環境変数

- `ANYDB_CONF_DIR`：設定ディレクトリのパスを指定。コマンドラインの `--conf-dir` を指定していない場合に有効で、未設定時は既定で `/etc/anydb` を読み込む。
- `ANYDB_POSTGRESQL_PASSWORD`：既定の PostgreSQL スーパーユーザーパスワードを設定する。
- 管理用 HTTP インターフェースは静的トークンの環境変数を読み込まないため、`anydb init` または `anydb recover-root` で発行される `adb1` トークンを `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` で指定すること。
