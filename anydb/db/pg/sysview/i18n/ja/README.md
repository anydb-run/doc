# anydb_sysview

PostgreSQL 19 の仮想システムディレクトリ：`pg_catalog` と `information_schema` をリアルタイムで合成し、ディスクに書き込かず、複製せず、同期を待たない。

複数組織シナリオにおけるシステムテーブル肥大化問題を解決する。100 万のテーブルがあっても物理ディレクトリに 100 万行は生成されず、クライアントが参照するオブジェクトは常に現在のディレクトリと一致する。

## スキャン

`VirtualSysTableScan` はブロック単位で行をストリーム出力する。列挙時のメモリ使用量は一定であり、述語 `oid = X`、`attrelid = X`、または `(relnamespace, relname)` は `SYS_META_OID` による 1 回の変数検索として解析され、名前空間全体を走査することはない。

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` の `RoleScope` が物理的な可視範囲を決定する。データベースレベルのロールは現在のデータベースのみ読み取り、組織管理者は組織全体を読み取り、クラスタースーパーユーザーは組織を横断する。組織間の分離は SQL の `WHERE` に依存しない。

静的ディクショナリはコンパイル時に生成される。`pg_type`、`pg_proc`、`pg_operator`、`pg_am`、`pg_cast`、`pg_language`、`pg_collation`、`pg_tablespace` などは、クエリ時にヒープメモリを割り当てない。

## ディレクトリの上書き

- コアディレクトリには PG 17/18/19 の列進化が含まれる。`pg_constraint.contype = 'n'`、`conenforced`、`conperiod`、`pg_database.datlocale`、`pg_class.relallfrozen`、`pg_class.relrowsecurity`（テーブルの行レベルセキュリティスイッチを反映）、`pg_attribute.attgenerated`、および暗黙の `tableoid`、`xmin`。
- シーケンス、制約、デフォルト値、ポリシー、トリガーの OID は、同一のスナップショットレベルの割り当てテーブルから固定順序で生成される。FNV-1a のシードに線形探査を組み合い、まず保存済みの OID を確保するため、複数のオブジェクトで OID が重複することはない。
- `pg_roles`、`pg_user`、`pg_authid`、`pg_db_role_setting` は組織のロールディレクトリから合成される。接続上限、有効期間、権限フラグはロールのメタデータから取得され、データベースとロールのタイムアウト上限はそれぞれ設定行として投影される。ソースがロールのメタデータを提供しない場合は、セッション自身のロールにフォールバックする。
- `pg_database.datconnlimit` はデータベースの接続上限を反映し、`0`（継承/無制限）は `-1` にマッピングされる。
- 監視ビューは pgAdmin 4 のダッシュボードとオブジェクトツリーをカバーする。`pg_stat_activity`、`pg_stat_gssapi`、`pg_stat_ssl`、`pg_stat_database`、`pg_stat_all_tables`、`pg_statio_all_*`、`pg_statio_all_sequences`、`pg_stat_replication`、`pg_stat_subscription`、`pg_stat_subscription_stats` など。`rolbypassrls` はロールの実際の `BYPASSRLS` 属性を反映し、スーパーユーザーの場合は `true` にフォールバックする。
- `information_schema` 一式：`tables`、`columns`、`views`、`schemata`、`table_constraints`、`key_column_usage`、`routines`、`parameters`、`triggers`、`sequences` など。
- `pg_trigger` は外部キーから内部トリガー行を生成し、`pg_policy`/`pg_policies` はポリシーコマンド、PERMISSIVE または RESTRICTIVE モード、ロールリストを投影する。`pg_policies.schemaname` はテーブルが属するスキーマから解析される。`information_schema.triggers` と `information_schema.sequences` はテーブルとシーケンスのディレクトリからリアルタイムで合成される。

## 課金ビュー

`pg_stat_org_usage`（9001）から `pg_billing_current`（9005）までは読み取り専用の仮想ビューであり、組織ごとにストレージ消費ゼロ。

`storage_byte_sec` は `u128` と遅延繰り越しを使用する。アイドルのデータベースは空バケットを書き込まず、読み取り時に現在の論理サイズに経過秒数を乗算する。`pg_stat_org_usage` は同一組織の全可視データベースを 1 行に集約する。`pg_billing_current` の `storage_gb_month`、`storage_gib_month` も同様に、繰り越し後のバイト秒に基づく。

## システム関数

`SysFuncEval` は `version()`、`current_database()`、`current_setting()`、`set_config()`、`format_type()`、`pg_get_expr()`、`pg_get_viewdef()`、`pg_get_triggerdef()`、`pg_get_ruledef()`、`pg_get_partkeydef()`、`pg_get_partbounddef()`、`pg_size_pretty()`、権限および記述関数などを評価する。トリガー、ルール、パーティション記述子は `MetaSource` のオプションメソッドで OID 照会を行い、インデックスと制約の検索はセッションの可視スコープ（組織管理者とクラスタースーパーユーザーはデータベース横断可）をカバーし、見つからない場合は未検出エラーを返す。`pg_get_viewdef` はビュー OID も受け付ける。`pg_database_size` は現在可視のデータベース内で検索し、インデックスのバイト数も計上する。`set_config` の変更は同一セッション内で可視。
