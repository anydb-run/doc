# anydb_cli

`anydb` は anydb の統一コマンドラインエントリです。Rust だけで実装された PostgreSQL v3 対話型クライアントであると同時に、テナント、データベース、ロール、レプリケーション、課金のワンストップ運用管理ツールでもあります。バイナリ名は `anydb`、crate 名は `anydb_cli` であり、意図的に `app/embed` に依存しない設計のため、組み込みエンジンと並行してビルドできます。

プロトコル層では、[`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) のフレーム分割と TLS 転送、[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) の起動パケット、SCRAM-SHA-256、`RowDescription` と `DataRow` のエンコード・デコードをそのまま再利用します。keyspace と点検コマンドは PD HTTP API v2 を介してアクセスするため、TiKV クライアントの実行時を起動する必要はありません。

## 機能

- シングルコアの `hio` 実行時では、接続、TLS、PD HTTP リクエストはすべて同一コア内で処理され、スレッド間で状態を共有することはありません。
- `clap_args` がコマンドラインの解析を担当し、`--version` と `--help` の自動生成に対応します。各サブコマンドには独立したヘルプページがあります。
- `serde_nt` は NestedText 設定を読み込みます。優先順位はコマンドライン > 環境変数 > `.nt` > デフォルト値と固定されています。
- 認証では cleartext、MD5、SCRAM-SHA-256（RFC 5802 / 7677）に対応します。
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` と `--no-tls` で転送のセキュリティを制御します。`--no-tls` の優先度が最も高くなります。
- 結果は揃えられたテーブル、CSV、または JSON のいずれかで一貫して出力されます。JSON では整数、浮動小数点数、ブール値は元々の型を保持し、それ以外は文字列として出力されます。
- `42501` がサーバーから返された場合、プロセスは非ゼロの終了コードで終了し、操作可能な HINT を表示します。

## ビルドと実行

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

直接実行することもできます：

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## グローバルオプション

| オプション | 説明 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd のアドレス。デフォルトは `127.0.0.1` |
| `--port <PORT>` | ポート。デフォルトは `5432` |
| `--user <USER>` | ログインロール。`role@tenant` の形式で指定可能 |
| `--password <PASSWORD>` | パスワード。指定されない場合は `PGPASSWORD` から読み込まれます |
| `--database <DATABASE>` | 対象データベース |
| `--tenant <TENANT>` | セッションのテナント。`role@tenant` に含まれるテナントより優先されます |
| `--keyspace-prefix <PREFIX>` | API v2 の keyspace プレフィックス。デフォルトは `anydb` |
| `--pd <PD>` | PD HTTP のアドレス。デフォルトは `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | 強制的にプレーンテキストを使用し、`sslmode` を無視します |
| `--format <FORMAT>` | `table`、`json`、`csv`。デフォルトは `table` |
| `--config <PATH>` | `.nt` 設定ファイルを読み込みます |

明示的に指定された `--keyspace-prefix` は、起動パラメータ `keyspace` として anydbd に送信されると同時に、`keyspace` / `doctor` サブコマンドが PD API v2 にアクセスするためにも使用されます。

ログインルーティングは `pg/server` と整合しています：

1. `--tenant` は、起動パラメータ `tenant` と `options=-c tenant=...` を介して渡されます。
2. `--user role@tenant` は、複合ロール名をそのままサーバーに渡して解析させます。
3. TLS SNI には `--host` が使用されます。`<tenant>.domain` の規約に従って証明書が上書きされる場合、サーバーは最左のラベルからテナントを取得します。

## 設定ファイル

NestedText 設定の例：

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` は、`tenant create` / `tenant set-timeout` でタイムアウトパラメータが明示的に指定されなかった場合にのみ、`statement_timeout` のフォールバックとして機能します。CLI はグローバルな上限を一切課さず、最終的な制限はテナント、データベース、ロール、セッションの 4 層から非ゼロの最小値が採用されます。

## サブコマンド

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` は複数回指定可能です。対話モードでは `;` で文を終了し、`\q`、`quit`、`exit` で終了します。`RowDescription` と `DataRow` はプロトコル層によって直接解析され、テーブルモードでは行を収集して列幅を計算します。CSV / JSON モードでも同様にサポートされます。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` はデフォルトでロードのみを実行します。存在しない場合は `--auto-create` を追加して `POST /pd/api/v2/keyspaces` を実行します。`state` は状態が `ENABLED` でない場合に非ゼロの終了コードを返します。

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` は現在のセッションで `SET anydb.tenant` を実行しますが、プロセス終了後は保持されません。以降のコマンドでは `--tenant acme` を明示的に渡してください。

タイムアウトパラメータには `ms`、`s`、`m`、`h`、`d` の接尾辞がサポートされており、`CREATE TENANT ... WITH (...)` または `ALTER TENANT ... SET (...)` が生成されます。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` が現在のテナントの上限を超えたり、テナント内の上限を `0` に設定したりした場合、サーバーは `42501` を返します。CLI はそれをそのまま表示し、数値を小さくするか `TenantAdmin` に連絡するよう促します。`RESET` を実行すると、下位層がテナントの上限を再度継承します。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ロールは `SYS_META_ROLE`（物理テーブル 14）にテナントごとに分離して格納され、同名のロールでも他のテナントからは見えません。`--conn-limit` とタイムアウトの上限も同様にテナントの上限値の制約を受けます。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` は `ORDER BY <pk>` に基づいて keyset 分页（`WHERE (pk...) > (last_pk...)`）を行い、行単位でストリーム処理して 256 ビットの決定論的 XOF ハッシュ（`ihash`）を計算します。メモリ使用量は O(1) です。各ブロックで行数とハッシュを比較し、最初の不一致箇所を検出したら検証済み行数を出力して非ゼロ終了コードを返します。`--sslmode` / `--no-tls` は両端に同時に適用されます。

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

読み取り専用クエリとして `pg_stat_tenant_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly`、`pg_billing_usage_daily` を実行します。`export` はグローバル形式が `table` の場合に自動的に CSV に切り替え、`--format json` を指定して JSON 形式でエクスポートできます。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD バージョン、API v2 keyspace の状態、Region 数、Store リスト（PD が提供する場合は `slow_score` を含む）、および PostgreSQL ポートのプレーンテキスト接続性と `SSLRequest` 応答を順にチェックします。PD、TiKV（Region 数または Store 状態）、PostgreSQL の探知が失敗した場合、keyspace が存在しない・無効・Store がオフライン・トゥーミー状態・`slow_score` が 1 を超える場合は非ゼロ終了コードを返しますが、診断結果は完全に出力されます。

## TLS に関する説明

- `disable`：プレーンテキストの `StartupMessage` のみを送信します。
- `allow`：まずプレーンテキストの `StartupMessage` を送信します。サーバーが拒否した場合（例：`28000`）、再接続して `SSLRequest` 経由で TLS にアップグレードします。libpq と同じ挙動です。
- `prefer`：まず `SSLRequest` を送信し、サーバーが受け入れた場合は TLS にアップグレードします。拒否された場合やハンドシェイク失敗時はプレーンテキストにフォールバックします。
- `require`：TLS にアップグレードする必要がありますが、証明書は検証しません（libpq のセマンティクスと一致）。
- `verify-ca`：証明書チェーンを検証しますが、ホスト名は検証しません。`verify-full`：証明書チェーンとホスト名の両方を検証します。ルート証明書はまず `SSL_CERT_FILE` から読み込み、存在しない場合は一般的なシステムバンドル（Debian、RHEL、Alpine などのパス）を順に探します。最終的に `SSL_CERT_DIR` ディレクトリにフォールバックします。

## 既知の限界

- `repl slot-status` は `pg_replication_slots` の生 LSN を出力します。`pgoutput` のエンドツーエンド遅延と TiKV の `ResolvedTs` には TiKV/CDC ランタイムへの直接接続が必要ですが、本 CLI はその接続を確立しません。
- `doctor` は PD、keyspace、Region 総数、Store の健全性（PD が公開する `slow_score` を含む）、および PG ポートの到達可能性を報告します。テーブルごとの Region 分布とホットスポットには追加の PD 統計インターフェースが必要です。

## テスト

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

テスト対象：

- `clap_args` の解析、`serde_nt` 設定の優先順位、`--sslmode` / `--no-tls` および `role@tenant` ターゲットの形式化。
- SQL 生成、時間の解析、JSON/CSV 形式化、およびハッシュのチャンク化ロジック。
- `pg/net` リスナーで構築した軽量な mock PG Wire 応答器：cleartext と SCRAM-SHA-256 認証、`shell -c`、`billing current`、`tenant create` DDL のそのまま検証、および `42501` の透過伝送。
- `sslmode=allow` は、プレーンテキストが `28000` で拒否された後に再接続して TLS にアップグレードします。`hash_page` でエラーが発生した後も接続は再利用可能です。
- PD と PG のエンドポイントをシミュレートし、オフラインまたは高負荷の Store、Region 数が不足している、必須 TLS が拒否された場合に `doctor` が非ゼロ終了コードを返すことを検証します。
