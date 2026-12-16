# anydb_cli

`anydb`は、anydbの統合されたコマンドラインエントリーポイントです。PostgreSQL v3用の純粋なRust製インタラクティブクライアントであると同時に、組織、データベース、ロール、レプリケーション、請求に関するワンストップ運用ツールでもあります。バイナリの名称は`anydb`、クレートの名称は`anydb_cli`であり、組み込みエンジンと並行してビルドできるように、意図的に`app/embed`への依存を回避しています。

プロトコル層は、[`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)のフレーミングとTLSトランスポート、および[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)の起動パケット、SCRAM-SHA-256、`RowDescription`、`DataRow`のエンコード/デコードを直接再利用しています。キースペースおよびヘルスチェックコマンドはPD HTTP API v2を介してアクセスされ、TiKVクライアントランタイムの起動は不要です。

## 機能

- シングルコアの`hio`ランタイム上では、接続、TLS、PD HTTPリクエストはすべて現在のコア
- clap_argsはコマンドラインの解析を処理し、`--version`と`--help`の自動サポートに対応しています。各サブコマンドには専用のヘルプページが用意されています。
- serde_ntはNestedText設定を読み込みます。優先度は「コマンドライン > 環境変数 > `.nt` > デフォルト値」で固定されています。
- 認証ではプレーンテキスト、MD5、SCRAM-SHA-256（RFC 5802 / 7677）に対応しています。
- ``--sslmode disable|allow|prefer|require|verify-ca|verify-full``と`--no-tls`でトランスポートセキュリティを制御します。`--no-tls`が最も高い優先度を持ちます。
- 結果は揃えられたテーブル、CSV、またはJSONの一様な形式で出力されます。JSONでは、整数、浮動小数点数、ブール値はネイティブの型を保持し、それ以外のすべての値は文字列として出力されます。
- サーバーから`42501`が返された場合、プロセスは非ゼロのコードで終了し、実行可能なHINTを出力します。

## ビルドと実行

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

直接実行することも可能です。

```bash
cargo run -p anydb_cli -- shell -c \"SELECT 1\"
```

## 全局オプション

| オプション | 説明 |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbdのアドレス。デフォルトは`127.0.0.1` |
| `--port <PORT>` | ポート。デフォルトは`5432` |
| `--user <USER>` | ログインロール。`role@org`形式で記述可能 |
| `--password <PASSWORD>` | パスワード。指定されない場合、`PGPASSWORD`を読み込みます |
| `--database <DATABASE>` | 対象のデータベース |
| `--org <ORG>` | セッションの組織。`role@org`に含まれる組織より優先されます |
| `--keyspace-prefix <PREFIX>` | API v2のキースペースプレフィックス。デフォルトは`anydb` |
| `--pd <PD>` | PD HTTPアドレス。デフォルトは`127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | `sslmode` を無視して平文通信を強制します |
| `--format <FORMAT>` | `table`、`json`、`csv`。デフォルトは `table` |
| `--config <PATH>` | `.nt` 設定ファイルを読み込みます |

明示的に指定された `--keyspace-prefix` は、anydbd に `keyspace` 起動パラメータとして送信されると同時に、`keyspace` / `doctor` サブコマンドが PD API v2 にアクセスするためにも使用されます。

ログインルーティングは `pg/server` と整合しています。

1. `--org` は `org` 起動パラメータおよび `options=-c org=...` を介して渡されます。
2. `--user role@org` は、複合ロール名をサーバーに直接渡して解決します。
3. TLS SNI は `--host` を使用します。証明書が `<org>.domain` の規約を上書きする場合、サーバーは左端のラベルから org を解決します。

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

`default_org_timeout` は、`org create` / `org set-timeout` でタイムアウトパラメータが明示的に指定されていない場合にのみ、`statement_timeout` のフォールバックとして機能します。CLI はグローバルな上限を設けていません。有効な制限値は、org、データベース、ロール、セッションの各レイヤーにおける最小の非ゼロ値となります。

## サブコマンド

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` は複数回指定可能です。対話モードでは、ステートメントは `;` で終了し、`\q`、`quit`、または `exit` でセッションを終了します。`RowDescription` と `DataRow` はプロトコル層で直接解析されます。テーブルモードでは行を収集して列幅を計算します。CSV / JSON もサポートされています。

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` はデフォルトでロードのみを実行します。keyspace が存在しない場合は、`--auto-create` を追加して `POST /pd/api/v2/keyspaces` リクエストを送信します。`state` は、状態が `ENABLED` でない場合に非ゼロの終了コードを返します。

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` は現在のセッションで `SET anydb.org` を実行しますが、プロセス終了後は永続化されません。以降のコマンドでは `--org acme` を明示的に渡す必要があります。

タイムアウトパラメータは `ms`、`s`、`m`、`h`、`d` の接尾辞をサポートし、`CREATE ORG ... WITH (...)` または `ALTER ORG ... SET (...)` を生成します。

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` が現在の org キャパシティを超えたり、org 内のキャパシティを `0` に設定したりした場合、サーバーは `42501` を返します。CLI はそれをそのまま表示し、値を下げるか `OrgAdmin` に連絡することを提案します。`RESET` を実行すると、子レイヤーは org キャパシティを再継承します。

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ロールは `SYS_META_ROLE`（物理テーブル 14）に保存され、org ごとに分離されます。同じ名前のロールは他の org では見えません。`--conn-limit` とタイムアウトの上限も同様に org の上限によって制約されます。

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` は `ORDER BY <pk>`（`WHERE (pk...) > (last_pk...)`）によるキーセットページネーションを実行し、256ビットの決定論的XOFハッシュ（ihash）を、行ごとにストリーミングで計算し、O(1)のメモリで処理します。各ブロックは行数とハッシュを比較し、最初の不一致が発生した場合、検証済みの行数を出力し、非ゼロの終了コードを返します。`--sslmode` / `--no-tls` は両端に同時に適用されます。

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly`、`pg_billing_usage_daily` に対する読み取り専用のクエリです。`export` はグローバル形式が `table` の場合、自動的にCSVにフォールバックします。JSON形式でエクスポートするには `--format json` を使用してください。

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PDバージョン、API v2のキー空間の状態、リージョン数、ストアリスト（PDから提供された場合の`slow_score`を含む）、プレーンテキスト接続性、およびPostgreSQLポートでの`SSLRequest`応答を順次チェックします。PD、TiKV（リージョン数またはストアの状態）、またはPostgreSQLのプローブが失敗した場合、キー空間が欠落または無効になっている場合、ストアがオフラインまたはtombstonedである場合、または`slow_score`が1を超える場合に、非ゼロの終了コードが返されます。ただし、完全な診断出力は引き続き生成されます。

## TLSに関する注意

- `disable`: プレーンテキストの`StartupMessage`のみを送信します。
- `allow`: プレーンテキストの`StartupMessage`を最初に送信します。サーバーが拒否した場合（例：`28000`）、再接続し、`SSLRequest`を介してTLSにアップグレードします。libpqと一致します。
- `prefer`: `SSLRequest`を最初に送信します。サーバーが受け入れた場合、TLSにアップグレードし、拒否された場合やハンドシェイクが失敗した場合、プレーンテキストにフォールバックします。
- `require`: TLSへのアップグレードが必須ですが、証明書は検証されません（libpqのセマンティクスと一致します）。
- `verify-ca`: 証明書チェーンを検証しますが、ホスト名は検証しません。`verify-full`: チェーンとホスト名の両方を検証します。ルート証明書はまず`SSL_CERT_FILE`から読み込まれます。そうでない場合、一般的なシステムバンドル（Debian、RHEL、Alpine、およびその他のパス）が順に探され、最終的に`SSL_CERT_DIR`ディレクトリにフォールバックします。

## 既知の制限事項

- `repl slot-status`は`pg_replication_slots`から生のLSNを出力します。`pgoutput`とTiKVの`ResolvedTs`のエンドツーエンドの遅延は、TiKV/CDCランタイムへの直接接続が必要ですが、このCLIでは確立されません。
- `doctor`はPD、キー空間、リージョンの総数、ストアの健全性（PDによって公開された`slow_score`を含む）、およびPGポートの到達可能性を報告します。テーブルごとのリージョン分布とホットスポット検出には、追加のPD統計インターフェースが必要です。

## テスト

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

テストカバレッジ：

- `clap_args`の解析、`serde_nt`の設定の優先順位、`--sslmode` / `--no-tls`、および`role@org`のターゲットのフォーマット。
- SQL生成、期間の解析、JSON/CSVフォーマット、およびハッシュチャンキングのロジック。
- `pg/net`リスナー上に構築された軽量なPGワイヤレスポンダー：プレーンテキストおよびSCRAM-SHA-256認証、`shell -c`、`billing current`、`org create` DDLのパススルー検証、および`42501`のパススルー。
- `sslmode=allow`はプレーンテキストが`28000`で拒否された後、再接続しTLSにアップグレードします。`hash_page`エラーの後でも接続は再利用可能です。
- PDおよびPGエンドポイントをシミュレートし、Storeがオフラインまたは過負荷の場合、Region数が欠落している場合、または必須のTLSが拒否された場合に、`doctor`が非ゼロの終了コードを返すことを検証します。
