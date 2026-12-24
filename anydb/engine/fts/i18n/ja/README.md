# anydb_fts

anydb の3つのセカンダリ機能：全文検索、行レベルセキュリティ、およびクラスターイベント通知。

3つのサブシステムは互いに独立しており、いずれもシングルコア所有権設計を採用しています。セッション、プランキャッシュ、ストレージハンドルはスレッド間で共有されず、コアをまたぐ通信は `hio_mesh` を介したメッセージの受け渡しのみで行われます。

## 全文検索

`TsVector` は辞書順に並べられたトークン、位置、重みを保存します。`TsQuery` は `&`、`|`、`!`、および `<->` による位置フレーズをサポートします。

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

英語設定ではストップワードが破棄されますが、位置のカウンタは通常通り進みます。そのため、ストップワードをまたぐフレーズの距離は PostgreSQL と一致します。トークン分割は ASCII の小文字化のみを行い、マルチバイト文字は元のバイトのまま保持します。

転置インデックスでは、posting list 全体を1つのキーに格納しません。すべての行は `t{phys}_i{idx}{scope}` というプレフィックスを共有し、`ShardedGin::with_prefix` を使うと SQL 以外のエンジンでも `v{org}{db}V{ver}` という論理プレフィックスに切り替えられます：

- `\x00 || トークン || \x01 || u48 シャード`：圧縮シャードで、値は `roaring::RoaringBitmap`、各シャードに最大 `2^16` 個のドキュメントオフセットを格納します。
- `\x02 || doc_id`：ドキュメントからハンドルへのコンパクトな行；`\x03 || タイプ || ハンドル`：ハンドルからドキュメント番号へ。
- `\x04 || トークン || \x01 || doc_id`：オンライン書き込みの `+1` / `-1` の差分。
- `\x06 || doc_id`：完全な `tsvector`。フレーズやソートの正確な検証が必要な場合にのみ読み込まれます。
- `\x07 || doc_id`：BM25 の統計行。ドキュメント長と各トークンの出現頻度をエンコードしており、ソート時に完全なベクトルを再読み込みする必要がありません。

ドキュメント番号は `anydb_autoid` の `GinDoc` シーケンスによって割り当てられ、再起動、削除、圧縮によっても巻き戻ることはありません。

真偽値の評価では、まずクエリを後置記法のプログラムにコンパイルし、それを反復実行します。ノードごとに boxing された future を作成しません。`Not` はストリーム方式で補集合をスキャンしてドキュメント行を処理するため、事前に全ドキュメントを materialize する必要はありません。`And` の負の項は、前の項の結果から直接差し引かれます。フレーズの否定や重み付きの否定については、依然として位置や重みによる正確な検証が必要なため、候補の全集合を保持し、テーブルへの戻り読み込みによる検証で絞り込みます。テーブルへの戻り読み込みは `SCAN_PAGE` に従ってページ単位でベクトルとハンドルを読み込むため、広範なクエリでも全ベクトルが同時にメモリに常駐することはありません。

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

本番環境では `TiKvGinStore` を使って `GinStore` を現在の `SqlTxn` にバインドします。各読み書きメソッドは、まず呼び出し元の `TimeoutBudget` を確認して適用し、予算が切れている場合は一括リクエストを発行する前に `Error::Timeout` を返します。`GinStore` のその他の実装は、組み込みやテストに利用できます。

## 行レベルセキュリティ

`RlsPolicy` は `pg_policy` の1行に対応します。`RlsPlanner::compile` は1つの `RlsRequest` を `using`、`check`、セキュリティバリア、およびプランキャッシュキーにコンパイルします。

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

組み合わせの規則は PostgreSQL と一致します。`PERMISSIVE` ポリシーはまず `OR` を行い、`RESTRICTIVE` ポリシーは次に `AND` を行い、両グループ間には `AND` が適用されます。適用可能な PERMISSIVE ポリシーが1つも存在しない場合はデフォルトで拒否されます。ポリシーの `role_li` が空の場合は `PUBLIC` を意味します。

`WITH CHECK` は `INSERT`、`UPDATE`、`INSERT ... ON CONFLICT DO UPDATE`、`MERGE`、および `COPY FROM` を対象とします。更新文で `WITH CHECK` が記述されていない場合は `USING` にフォールバックします。検証に失敗すると `Error::RlsViolation` が返され、SQLSTATE は `42501` です。エラー報告では、`USING` にのみ関与したポリシーや `SELECT` にのみ使用されたポリシーではなく、`WITH CHECK` 式に実際に寄与した最初のポリシーが示されます。

`LEAKPROOF` バリアはポリシーの述語を次の2つの部分に分割します：

- `barrier.pushdown` は leakproof な式のみを含み、ストレージやインデックスへ安全にプッシュダウンできます；
- `barrier.local` は残りの式を含み、バリアの上側で評価されなければなりません。

ユーザーが提供した non-leakproof な条件がポリシーの述語より先に実行されることは決してありません。`1 / (secret - 10)` はポリシーによって隠された行を参照できません。`AND` は項ごとに分割され、`OR` のいずれかの分岐が non-leakproof であれば、`OR` 全体がローカルに残されます。


プランキャッシュキー `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` には、ビューのセキュリティコンテキストを解決した後の有効なロール、および述語に固定されたモード A のスコープが含まれます。`SECURITY DEFINER` ビューは所有者ロールに基づいてポリシーを照合し、`SecurityMode::definer` を通じて所有者の `bypass_rls`/`is_owner` フラグを明示的に保持するため、`BYPASSRLS` やテーブル所有者の権限を持つ呼び出し元であっても、その関数の権限を昇格させることはできません。`SECURITY INVOKER` は呼び出し元自身のフラグを使用します。

`INSERT ... ON CONFLICT DO UPDATE` と `MERGE` では、1つの文が複数の分岐をたどる可能性があります。`RlsPlan::branch_check_li` と `branch_using_li` はアクションごとに独立した述語を保持します。`enforce_branch` と `visible_branch` は実際に実行された分岐のみを検証し、`enforce` はすべての分岐について保守的な `AND` を保持します。

`FilterPlan::barrier` は、ポリシーの述語とユーザーの条件を統合した後にもバリアが必要かどうかを表します。ポリシーがすべて leakproof であっても、ユーザーの条件が leakproof でない限り、このフラグは真のままです。

## クラスター通知

`NotifyBuffer` はトランザクション内で `NOTIFY` を一時保持します：

- ペイロードの上限は 8000 バイト、チャンネル名の上限は 63 バイトです；
- 同一トランザクション内で `(チャンネル, ペイロード)` の重複を排除します；
- `SAVEPOINT` は深さを記録し、`RELEASE` は内側の通知を親側にマージし、`ROLLBACK TO` は内側のみを破棄します；
- 呼び出し元が `COMMIT` を発行した場合にのみ、`commit_buffer` が生存通知を同一トランザクションの `MutationOverlay` に書き込みます。

`SYS_NOTIFY_LOG` のキーは次のとおりです：

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

すべてのスキャンと GC は `(org_id, database_id)` プレフィックスから開始され、組織をまたいで可視になることはありません。タイムバケットは TSO の物理ミリ秒を基準に 60 秒ごとに分割され、GC はバケット全体のみを削除し、現在のバケットには影響しません。

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` は構築時に起動 `now_tso` を受け取り、そのタイムスタンプからサブスクリプションを開始します。それより前の履歴は再生成しません。`poll` は毎回この水位から再スキャンし、永続化キーによる重複除去を行います。キーは `start_ts` でソートされますが、トランザクションはコミット順で可視になります。キー順で水位を判断すると、遅れてコミットされた長時間トランザクションが永久にスキップされてしまいます。重複除去集合は、この正しさを確保するための代償です。`advance_since_ts` は水位を GC 安全コミット境界まで進め、その境界より下のすべてのキーをクリアすることで、長期サブスクリプション時に集合サイズを有界に保ちます。

`poll` は `'A'` フレームをターゲットセッションのキューに投入し、`WakeMatrix` の `CoreWakeGate` を介して対応する Worker Core をウェイクします。実行中のコアではシステムコールは発生せず、スリープからの復帰エッジでのみ実際にウェイクされます。`drain_core_frame_li` は、あるコアの送信待ちフレームすべてを Infra Core に引き渡し、mesh 経由で送信させます。最終的に `SessionNotifyQueue` は Worker Core 自身が保持し、`ready_for_query` を呼び出して解放します。

各セッションのフレームは `ReadyForQuery('I')` の境界でのみ送信されます。`T` または `E` の境界では引き続きキャッシュされるため、通知が複数行の `DataRow` の途中に挿入されることはありません。

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## 使用上の制約

- 1 つのインデックスと 1 つのチャンネルサブスクリプション集合は 1 つのコアが所有します。書き込み側はメモリを共有せず、コアをまたぐ場合は `hio_mesh` を介して配信します。
- ドキュメント位置には `u16` を使用し、1 つのドキュメントで 16383 個のトークン位置を表現できます。
- 分かち書きでは ASCII の大文字小文字のみを正規化します。分詞器は語幹化を行わず、`english` 設定ではストップワードのみをフィルタリングします。
- 位置フレーズの操作数はトークンまたはフレーズチェーンでなければなりません。ブール式のサブ式が `<->` に参加する場合、位置範囲を指定することはできません。
- `NotifyHub` は Hub レベルの水位でサブスクリプションを行い、キーによる重複除去によって遅れてコミットされたトランザクションが失われないことを保証します。永続化ログ自体はコミット順序のキューではありません。
- `drain_core_frame_li` はコア間の引き渡しポイントです。フレームは Hub のマッピングを離れ、mesh を経由してそのセッションを所有する Worker に到達します。
- GC は時間バケット全体を単位とし、現在のバケットが前もってクリアされることはありません。

## テスト

`engine/fts/tests/` が以下をカバーします：

- シャードをまたぐ高頻出語の共通部分と圧縮マージ。テストではシャード境界の手前からドキュメント番号を割り当て、自動マージ、手動クリアによるインクリメント、およびマージ前後のヒット集合が一致することを検証します；
- フレーズ `<->` と距離 `<N>`、墓碑と再構築；
- RLS の緩やか/厳格な組み合わせ、デフォルト拒否、`WITH CHECK` の `42501`、ON CONFLICT/`MERGE` の分岐検証、`LEAKPROOF` バリア、パターン A のスコープとプランキャッシュキー；
- 通知の重複除去、`SAVEPOINT` のロールバック、コミット/ロールバック時のログ書き込み、組織とデータベースの分離、起動時履歴の非再生、遅延コミットトランザクション、コア間フレーム引き渡し、スリープコアのウェイク、`ReadyForQuery('I')` フレーム境界。
