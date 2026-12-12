# anydb_pg_repl

標準 PostgreSQL 19 と TiKV 間の双方向ロジカルレプリケーション。

送信側では TiKV CDC を `pgoutput` v1–v4 に変換し、変更されていない PostgreSQL 19 スレーブは `anydb` に対して直接 `CREATE SUBSCRIPTION` を実行できます。

受信側では標準プライマリを消費し、変更されていない TOAST 列を保持します。また各書き込みにタグを付け、送信側 CDC が書き込みをプライマリにループバックするのを防ぎます。

## 送信側

`LsnTsoCodec` は TiKV のコミットタイムスタンプを 3 つの PostgreSQL 位置にマッピングします。

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

このマッピングは TSO の下位 59 ビット上で全順序を構成します。起動時に `assert_commit_ts` でウィンドウ外のタイムスタンプを拒否します。

`PrimaryKeepalive.wal_end` は `(min_unflushed_commit_ts - 1) << 1` を超えず、ハートビートはスレーブにまだ配信されていないトランザクションをコミットしません。

`ReplHandlerSpi` は `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT`、`READ_REPLICATION_SLOT`、`START_REPLICATION ... LOGICAL` を処理します。`systemid` は `hash64(pd_cluster_id, keyspace_id)` を取得し、PD の識別子を公開しません。

`START_REPLICATION` の `streaming`、`two_phase`、`messages` オプションはそのまま `StreamSetup` とパブリッシュストリームに引き継がれます。`streaming` は `proto_version` が 2 以上であることを要求し、`two_phase` は 3 以上でスロット作成時に `two_phase` が有効であることを要求します。満たされない場合はプロトコルエラーを返します。

スロット状態は `SYS_REPL_SLOT` に書き込まれ、リースのエポックは単調増加します。取得・確認・解放はいずれも既読行に対する compare-and-put であり、2 つのワーカーが同時に同一エポックを獲得することはありません。古いワーカーには `LeaseFenced` が返され、既確定位置を上書きしません。各 `StandbyStatusUpdate` で `confirmed_commit_ts - 1` を引数に PD の `SetGCBarrier` を呼び出して GC バリアを設置し、識別子は keyspace プレフィックス付きの `anydb_ks{id}_slot_{id}` です。

`SYS_REPL_SNAPSHOT` はクラスタレベルで `SNAPSHOT 'export' | 'use' | 'nothing'` のレコードを保存し、どのコアの `tablesync` ワーカーからも同一の `snapshot_ts` を読み取れます。スナップショットのエクスポート時には PD サービスセーフポイントを登録し、初期 `COPY` が完了する前に GC で回収されるのを防ぎます。

## フレーム

`ResolvedHeap` はデータストリームと `SYS_META_OBJ` / `SYS_DDL_JOB` イベントを `(commit_ts, start_ts)` で 1 つのシーケンスに統合します。

- モード A の `TRUNCATE` は自身のコミットタイムスタンプで `Truncate ('T')` を送信し、ステートメントの `CASCADE` と `RESTART IDENTITY` のオプションビットを付与します。さらに引退する旧スコープを登録し、`old_scope_id` の遅延削除キーをマスクします。
- 拡張型（`i8..u128`、`vector`）はそれを参照する最初の `Relation ('R')` より前に `Type ('Y')` を送信します。
- `Relation` は `0x01` の主キーフラグのみを設定し、`NOT NULL` とデフォルト値はスレーブのカタログが提供します。
- コールドミスの `OldValue` は `commit_ts - 1` で再照会します。それでも欠如している場合はエラーとなり、更新を挿入として扱うことは決してありません。
- v4 の中止レコードは 24 バイトの `abort_lsn` / `abort_time` を保持します。
- トランザクションは行単位で生成され、各行の間に送信キューをクリアします。1 ストリームあたりのバッファ上限は 64 MiB（`ReplConfig::max_buffer_len`）です。

## 受信側

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` は `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` を受け付けます。

`PgReplSubscriber` は順に `IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、初期 `COPY`、`START_REPLICATION ... (origin 'none', proto_version '4')` を実行します。`applied_lsn` は最後にディスクに書き込まれたコミット位置を返し、呼び出し側はこれを永続化して再接続時に `resume_from` に渡せます。

`InboundState` は受信したメッセージを `InboundSink` に適用します。`Origin` は最新のアップストリームソース位置を記録して消費し、`Message` は消費されますが状態は変わりません。`BeginPrepare` は 2 段階トランザクションを開始し、`Prepare` は `InboundSink::prepare` に渡されます。`'u'` 列に遭遇した場合は TiKV の現在の行を読み取ってから元の値を書き戻し、`NULL` とすることは決してありません。

ディスク書き込みフックが `session_replication_role = replica` を同時に受信すると、エンジンは各トランザクションに `REPL_INBOUND_SOURCE = 1` をタグ付けします。これにより送信側の `filter_loop` と合わせて双方向ゼロループが実現されます。

## バックエンド境界

`ReplBackend` は唯一のストレージ契約です。デプロイ層は keyspace クライアント、カタログキャッシュ、PD クライアントで実装します。`pg/repl` は `pg/server` 配下にあり、`pg/spi` のみに依存します。

`PgReplService` は `ReplHandlerSpi` を実装し、接続は依然としてサーバー側が保持します。サーバーが PostgreSQL 19 の `tablesync` の要件に基づき SQL とレプリケーションコマンドを混合ルーティングします。

## 制限

- 物理コピーコマンド（`BASE_BACKUP`、`UPLOAD_MANIFEST`）を拒否します。
- `REPLICA IDENTITY NOTHING` が設定されているテーブルに対する `DELETE` は拒否されます：`pgoutput` はキーのタプルを出力できません。
- `prefer` はまず TLS を使用し、サーバー側がアップグレードを拒否した場合のみプレーンテキストにフォールバックします。`allow` はまずプレーンテキストを使用し、サーバー側がプレーンテキストを拒否した場合は TLS に切り替えて再試行します。認証失敗時には再試行されません。
- エンジンとバックエンドは分離されています。TiKV アダプターと PostgreSQL 19 コンテナの E2E テストは、デプロイメントおよび統合レイヤーに属します。
