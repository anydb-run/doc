# anydb_cli

`anydb` は anydb の統一コマンドラインエントリです。PostgreSQL v3 用の純粋な Rust による対話型クライアントであると同時に、組織、データベース、ロール、レプリケーション、課金を対象とする包括的な運用管理ツールでもあります。このバイナリは `anydb`、crate は `anydb_cli` と命名され、意図的に `app/embed` への依存を回避することで、組み込みエンジンと並行ビルドできるようになっています。

プロトコル層は、[`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) のフレーム形式と TLS 転送、および [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) の起動パケット、SCRAM-SHA-256、`RowDescription` と `DataRow` のエンコード/デコードをそのまま再利用しています。キースペースとヘルスチェックコマンドは PD HTTP API v2 を介してアクセスするため、TiKV クライアントのランタイムを起動する必要はありません。

## 機能

- シングルコアの `hio` ランタイム下では、接続、TLS、および PD HTTP リクエストはいずれも現在のコア上で処理され、スレッド間で状態は共有されません。
- `clap_args` がコマンドラインの解析を担当し、`--version` / `--help` の自動提供に対応しています。各サブコマンドには独立したヘルプページがあります。
- `serde_nt` は NestedText 設定の読み込みに使用されます。優先度は固定で、コマンドライン > 環境変数 > `.nt` ファイル > デフォルト値の順です。
- 認証には、プレーンテキスト、MD5、および SCRAM-SHA-256（RFC 5802 / 7677）に対応しています。
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` と `--no-tls` は転送のセキュリティを制御します。このうち `--no-tls` の優先度が最も高くなります。
- 結果は、整列されたテーブル、CSV、または JSON 形式で出力されます。JSON では、整数、浮動小数点数、ブール値はネイティブ型が保持され、それ以外のすべての値は文字列として出力されます。
- サーバーが `42501` を返した場合、プロセスは非ゼロの終了コードで終了し、操作可能な HINT メッセージが表示されます。

## ビルドと実行

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

以下のように直接実行することもできます。

```bash
cargo run -p anydb_cli -- shell -c \"SELECT 1\"
```

## 全局オプション

| オプション | 説明 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbdのアドレス。デフォルトは`127.0.0.1` |
| `--port <PORT>` | ポート。デフォルトは`5432` |
| `--user <USER>` | ロールにログイン。`role@org` の形式で記述可能 |
| `--password <PASSWORD>` | パスワード。未指定の場合、`PGPASSWORD` から読み込まれます |
| `--database <DATABASE>` | 対象のデータベース |
| `--org <ORG>` | セッションの組織。`role@org` に含まれる組織よりも優先されます |
| `--keyspace-prefix <PREFIX>` | API v2 のキースペースプレフィックス。デフォルトは `anydb` |
| `--pd <PD>` | PD HTTPアドレス。デフォルトは`127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | 強制的にプレーンテキスト転送を使用し、`sslmode` を無視します |
| `--format <FORMAT>` | `table`、`json`、`csv`。デフォルトは `table` |
| `--config <PATH>` | `.nt` 設定ファイルを読み込みます |

明示的に指定された `--keyspace-prefix` は、`keyspace` 起動パラメータとして anydbd に渡されるとともに、`keyspace` / `doctor` サブコマンドが PD API v2 にアクセスする際に使用されます。

ログインルーティングは `pg/server` と一致しています。

1. `--org` は `org` 起動パラメータおよび `options=-c org=...` を介して渡されます。
2. `--user role@org` は、複合ロール名を直接サーバーに渡して解析させます。
3. TLS SNI は `--host` を使用します。証明書が `<org>.domain` の規約をカバーしている場合、サーバーは最左ラベルから org を解析します。

## 設定ファイル

NestedText 設定の例:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` は、`org create` / `org set-timeout` でタイムアウトパラメータが明示的に指定されなかった場合にのみ、`statement_timeout` のフォールバック値として使用されます。CLI にはグローバルなハード上限は設定されていません。実際に有効になる制限は、org、データベース、ロール、セッションの各階層における最小の非ゼロ値です。

## サブコマンド

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` は繰り返し使用できます。対話モードでは、ステートメントは `;` で終了し、`\q`、`quit`、または `exit` でセッションを終了できます。`RowDescription` と `DataRow` はプロトコル層が直接解析します。テーブルモードでは行を収集して列幅を計算し、CSV / JSON 形式も同様にサポートされています。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` はデフォルトでロード操作のみを実行します。keyspace が存在しない場合、`--auto-create` を追加して `POST /pd/api/v2/keyspaces` リクエストを送信できます。状態が `ENABLED` でない場合、`state` は非ゼロの終了コードを返します。

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` は現在のセッションで `SET anydb.org` を実行しますが、この設定はプロセス終了後に保持されません。以降のコマンドでは `--org acme` を明示的に渡す必要があります。

タイムアウトパラメータは `ms`、`s`、`m`、`h`、`d` の接尾辞に対応し、`CREATE ORG ... WITH (...)` または `ALTER ORG ... SET (...)` を生成します。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` が現在の組織の上限を超えた場合、または組織内部の上限を `0` に設定した場合、サーバーは `42501` を返します。CLI はこのエラーをそのまま表示し、数値を下げることか `OrgAdmin` への連絡を提案します。`RESET` を実行すると、下位階層は組織の上限を再度継承します。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ロールは `SYS_META_ROLE`（物理テーブル 14）に保存され、組織ごとに分離されています。同名のロールでも、他の組織からは見えません。`--conn-limit` とタイムアウト上限も、組織の上限に制約されます。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` は `ORDER BY <pk>`（すなわち `WHERE (pk...) > (last_pk...)`）によるキーセットページングを実行し、O(1) メモリで 256 ビットの決定的 XOF ハッシュ（`ihash`）を行単位でストリーム計算します。各ブロックで行数とハッシュ値を比較し、最初に差異が見つかった時点で検証済みの行数を出力して非ゼロの終了コードを返します。`--sslmode` / `--no-tls` は両端に同時に適用されます。

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly`、`pg_billing_usage_daily` に対する読み取り専用クエリ。グローバル形式が `table` の場合、`export` は自動的に CSV にフォールバックします。`--format json` を使用すると JSON でエクスポートできます。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD バージョン、API v2 のキー空間の状態、Region 数、Store リスト（PD が `slow_score` を提供している場合は併せてチェック）、PostgreSQL ポートのプレーンテキスト接続および `SSLRequest` の応答を順にチェックします。PD、TiKV（Region 数または Store の状態）、PostgreSQL の検出が失敗した場合、キー空間が欠落または無効な場合、Store がオフラインまたは tombstone 化されている場合、`slow_score` が 1 を超える場合、プログラムは 0 以外の終了コードを返します。ただし、完全な診断出力は引き続き生成されます。

## TLS に関する説明

- `disable`：プレーンテキストの `StartupMessage` のみを送信します。
- `allow`：まずプレーンテキストの `StartupMessage` を送信します。サーバーが拒否した場合（例：`28000` を返した場合）、再接続して `SSLRequest` により TLS にアップグレードします。libpq の動作と一致します。
- `prefer`：まず `SSLRequest` を送信します。サーバーが受け入れた場合は TLS にアップグレードし、拒否またはハンドシェイク失敗の場合はプレーンテキスト接続にフォールバックします。
- `require`：TLS へのアップグレードが必須ですが、証明書は検証しません（libpq のセマンティクスと一致）。
- `verify-ca`：証明書チェーンを検証しますが、ホスト名は検証しません。`verify-full`：証明書チェーンとホスト名の両方を検証します。まず `SSL_CERT_FILE` からルート証明書を読み込み、見つからない場合は一般的なシステム証明書パッケージ（Debian、RHEL、Alpine およびその他のパス）を順に試行し、最終的に `SSL_CERT_DIR` ディレクトリにフォールバックします。

## 既知の制限

- `repl slot-status` が出力するのは `pg_replication_slots` 内の生 LSN です。`pgoutput` と TiKV の `ResolvedTs` のエンドツーエンド遅延には TiKV/CDC ランタイムへの直接接続が必要ですが、この CLI はそのような接続を確立していません。
- `doctor` は PD、キー空間、Region 総数、Store の健全性（PD が提供する `slow_score` を含む）、PG ポートの到達可能性を報告します。テーブルレベルの Region 分布とホットスポット検出には、追加の PD 統計インターフェースが必要です。

## テスト

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

テストのカバレッジ：

- `clap_args` の解析、`serde_nt` 設定の優先順位、`--sslmode` / `--no-tls`、`role@org` ターゲット形式。
- SQL 生成、時間パース、JSON/CSV 形式化、ハッシュ分割ロジック。
- `pg/net` リスナーに基づく軽量 PG Wire 応答シミュレーター：プレーンテキストおよび SCRAM-SHA-256 認証、`shell -c`、`billing current`、`org create` DDL の透過検証、`42501` 透過に対応。
- `sslmode=allow` では、プレーンテキスト接続が `28000` エラーで拒否された後、再接続して TLS にアップグレードします。`hash_page` エラーが発生した場合でも、接続は再利用可能です。
- PD と PG のエンドポイントをシミュレートし、Store がオフラインまたは過負荷、Region 数が不足、または必要な TLS が拒否された場合に `doctor` が 0 以外の終了コードを返すことを検証します。
