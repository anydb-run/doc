# 本番クラスタ

単一マシンから本番クラスタへ移行できます。イメージの交換や外部協調コンポーネントの導入は不要です。

各ホストに [NestedText](https://nestedtext.org/) 構成ディレクトリを1つ準備して `/etc/anydb` に配置するだけで、3ノード対称高可用性クラスタを構築できます。さらにロールごとにストレージと計算を分離したアーキテクチャに分割することも可能です。

本番環境では2つのインストール方法をサポートしています。GitHub Releases から Linux バイナリパッケージをダウンロードして systemd に管理させる方法と、公式 Docker イメージでコンテナを直接実行する方法です。

## バイナリのインストール（本番ベアメタル推奨）

以下の例は GitHub Releases から該当アーキテクチャのアーカイブをダウンロードし、SHA-256 Digest を検証します。`VERSION` を目標リリースバージョン（例：`v0.1.0`）に、`ARCH` を `x86_64` または `aarch64` に置き換えてください：

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

アーカイブはすべて `anydb/` サブディレクトリに展開し、現在の作業ディレクトリを汚染しないようにします。内部構造は以下の通りです：

- `anydb/anydbd`：サーバーサイドのメインプログラム
- `anydb/anydb`：コマンドラインクライアントおよび運用ツール
- `anydb/conf/`：デフォルトの単一マシン構成ディレクトリ（`node.nt`、`obj.nt`、`pg.nt`、`s3.nt` を含む）
- `anydb/anydb.service`：systemd サービスユニットのテンプレート
- `anydb/LICENSE`：オープンソースライセンス

バイナリ、構成ディレクトリ、systemd サービスユニットをシステムパスにインストールし、データディレクトリを作成します：

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

本番環境では `/etc/default/anydb` または systemd の上書きファイル（`sudo systemctl edit anydb`）で `ANYDB_POSTGRESQL_PASSWORD` を設定し、ユニットファイル内にパスワードをハードコードしないようにしてください。ルートテナント `adb1` の管理トークンは初回デプロイ後に `anydb init` で取得してください。

各構成ファイルのフィールドの意味とデフォルト値は [構成ファイルリファレンス](./config.md) を参照してください。

## ポートとネットワークの計画

対外ポート（`5432`、`9000`、`9187`）に加えて、ノード間の QUIC 通信は `peer_listen` を起点とする連続3つの UDP ポート（デフォルトでは `9200`〜`9202`）を使用します。

デプロイ前に、クラスタ内のファイアウォールでこの UDP ポート群を許可してください。

`admin_listen` はヘルスチェック、監視メトリクス、管理インターフェースを提供します。本番環境ではイントラネットまたはローカルアドレスにバインドし、パブリックネットワークへの直接公開を避けてください。

## シナリオ1：3ノード対称高可用性クラスタ

イントラネットの3台のホストがそれぞれ `10.0.0.1`（ノード 1）、`10.0.0.2`（ノード 2）、`10.0.0.3`（ノード 3）であると仮定し、これらが3レプリカのウィットネスコンセンサスと `2+1` 誤り訂正符号オブジェクトプールを構成します。単一ノードのダウンでもデータ損失やサービス停止は起きません。

ノード 1 で構成ディレクトリ `./conf` を作成し、以下の4つのファイルを書き込みます：

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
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

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

ノード 2 とノード 3 には同じディレクトリを使用し、`node.nt` の `node_id`、`admin_listen`、`peer_listen` をそれぞれノード 2（`2`、`10.0.0.2:9187`、`10.0.0.2:9200`）とノード 3（`3`、`10.0.0.3:9187`、`10.0.0.3:9200`）に変更するだけです。

3台のホストでサービスを以下のいずれかの方法で起動します。

方法 A：ベアメタルで systemd 起動

構成を `/etc/anydb` にコピーし、`/etc/default/anydb` にデータベースパスワードを書き込んでから起動します：

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

フォアグラウンドで起動コマンドを直接検証することもできます：

```sh
anydbd --conf-dir /etc/anydb
```

方法 B：Docker コンテナで起動

3台のホストでそれぞれローカル構成ディレクトリとデータディレクトリをマウントし、ホストネットワークモードでコンテナを起動します：

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

3ノードすべて起動後、ノードのレディ状態とウィットネスコンセンサス状態を確認します：

まずノードのレスポンスから一回限りのルートテナント `adb1` トークンで管理クレデンシャルを取得し、次に以下の管理インターフェースのクエリを実行します。

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

この時点で任意ノードの `5432` または `9000` ポートにデータを書き込むと、シャードルーティングとオブジェクトレイヤーを介してノード横断の永続化が自動的に完了します。ビジネス側はフロントエンドに通常の4層ロードバランサを接続するだけで、統一エントリポイントを対外向けに提供できます。

## シナリオ2：ロール別ストレージ・計算分離クラスタ

ビジネスのスループットがさらに増加した場合、ステートフルなストレージとステートレスな計算エントリポイントを分離してデプロイし、各レイヤーを独立にスケールできます。

- 独立ステートレスプロトコルゲートウェイ（例：ノード 4 `10.0.0.4`）：

  `node.nt` でローカルストレージとコンセンサスを無効にし、バックエンドクラスタを指すルーティングリストのみ残し、構成ディレクトリには `pg.nt` または `s3.nt` のみを配置します。

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- 独立アシンクコンパクションノード：

  低コストマシンで `compact.nt` を設定し、`anydbd --roles compact` または独立デーモン `anydb-compactd` を実行します。

  LSM マージとガベージコレクションをオンラインクエリノードから分離します。

- クロスデータセンターの双方向 TLS 強化：

  ノードがパブリックネットワークを横断して通信する場合、`node.nt` の `tls` セクションで `peer_ca_cert`、`peer_cert`、`peer_key` を完全に設定し、ノード間の QUIC 双方向認証と暗号化を有効にしてください。

- Linux ベア NVMe 直接書き込み：

  本番ストレージノードでは `obj.nt` の `nvme_li` でベアブロックデバイスパスを宣言できます。

  空のベアドライブを初めて初期化する場合は、`--roles obj --init-raw-cluster <32桁16進数のクラスタ識別子> --init-raw-device <主デバイス番号:副デバイス番号:バイト数>` でデバイスのアイデンティティを明示的に確認し、システムディスクへの誤書き込みを防止してください。

## 次のステップ

- [初期化と認証情報管理](./init.md)：クラスタノードで `admin_uds` と `anydb init` を使用して全エンジンの統一初期化を完了します。
- [PostgreSQL のプロビジョニングと権限](../pg/provision.md)：データベースへの接続、複数組織リソースの管理、組み込み拡張機能の活用、利用量のクエリ。
- [オブジェクトストレージのプロビジョニングとデプロイ](../storage/provision.md)：アクセスキーを取得し、AWS CLI または SDK を使ってオブジェクトの読み書きを行います。
- [オブジェクトストレージのオンライン拡張と運用](../storage/ops.md)：事前チェック、ホット拡張、重み付けトラフィック誘導、グレースフルドレイン。
- [ファンクションランタイムのプロビジョニングとデプロイ](../fn/provision.md)：ファンクションのデプロイ、シークレットの管理、トリガーの構成。
- [構成ファイルリファレンス](./config.md)：すべての `.nt` 構成ファイルと環境変数の詳細説明を参照できます。
- [アーキテクチャ概要](../arch/overview.md)：階層化設計、マルチテナントガバナンス、各層の統合方法について理解する（詳細は [オブジェクトストレージ層](../arch/storage.md) および [リレーショナルデータベース層](../arch/db.md) を参照）。
