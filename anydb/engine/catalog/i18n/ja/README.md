# anydb_catalog

anydb の無限 `u64` ディレクトリ、単一トラックの `phys_table_id` 物理レイアウト、ミリ秒単位の失効。

`OrgId -> DatabaseId -> SchemaId -> TableId` の 4 階層ネームスペースに上限はなく、メタデータは `phys_table_id` が `1..=1023` の予約システムテーブルに格納され、必要に応じて単一オブジェクトをポイントクエリし、常時メモリはホットテーブルの数にのみ依存する。


## 使用

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

グローバル識別子はすべて `anydb_autoid::SysIdAllocator` が一元的に割り当て、ディレクトリ層はローカルアロケータを保持しなくなります。

## インターフェース

### 名前空間とシステムテーブル

- `SYS_META_DB`、`SYS_META_SCHEMA`、`SYS_META_OBJ`：`(org, database, schema, table)` をキーに点照会行を組織します。
- `SYS_META_OID`：`(org, database, oid) -> obj_key` の逆引き検索。`1..=16383` は組み込みブートストラップオブジェクト用に固定確保され、ユーザーオブジェクトは `16384` から始まります。
- CDC メタデータ区間は `[SYS_META_DB, 64)` で、データベース、スキーマ、オブジェクト、逆引き OID、ロールテーブル、組織システムテーブルを含む。`meta_stream_range` は9バイトのテーブルプレフィックスを境界とし、`_r` 行空間と `_i` インデックス空間の両方をカバーします。
- 調整テーブルは `[64, 71]` に配置されます：`SYS_SCHEMA_VER=64`、`SYS_SCHEMA_DIFF=65`、`SYS_NODE_LEASE=66`、`SYS_DDL_LEASE=67`、`SYS_ADVISORY_LOCK=68`、`SYS_SUB_LEASE=69`、`SYS_CANCEL_SIGNAL=70`、`SYS_CONN_LEASE=71`。高頻度の `SYS_SSI_EPOCH=72` もあります。これらはすべて CDC メタデータストリームには入れません。
- CDC 以外のシステム領域 `[128, 1024)`：`SYS_STATS=132`、`SYS_AUTOID=133`、`SYS_GC_TASK=134`、`SYS_HNSW_INTENT=135`、`SYS_USAGE_RAW_HOURLY=198`、`SYS_USAGE_DB_SUMMARY=201`、`SYS_USAGE_META_LEDGER=202`、`SYS_USAGE_USER_SUMMARY=203`、`SYS_USAGE_ORG_SUMMARY=204`、`SYS_USAGE_TABLE_END=205`。`is_system_key` はこの全範囲をカバーし、キーのエンコード/デコードは `org_id_be || db_id_be || ... || node_id` で終了し、ノードごとのロックフリー更新に対応します。
- `SYS_AUTOID`：自動増分ウィンドウの水位。キーは `(org, database, seq)`。`autoid_org_prefix` / `autoid_org_end` が組織単位クリーンアップの正確な区間を指定します。
- `SYS_GC_LEASE`：各 Keyspace の GC 調整者のリース。保持者は 128 ビットのプロセス固有 ID で、期限は PD の TSO 物理ミリ秒を取得。`Catalog::acquire_gc_lease` は同一の `start_ts` で読み取り・期限判定・CAS 書き込みを完了し、行が存在しない場合は `Assertion::NotExist` を走ります。
- `SYS_NODE_LEASE`：ノードハートビート。ノード番号、リース保持者、適用済みの schema バージョン、最も古いアクティブトランザクションの `start_ts` を記録します。

すべてのシステムテーブルは `b't' || encode_i64(id) || b"_r"` に従い、TiKV トランザクション、Row v2、CDC を直接使用できます。ディレクトリ層と自動増分層は同一のコミットカーネルを共有します：単一リージョンかつキー数が上限を超えない場合、一フェーズコミットを試行します。`already_committed_ts` にヒットすれば即座に成功。一フェーズが未決の場合、主キー状態をリードオンリーで探査します。二フェーズに入ると副キーへのロールバックは発行されません。

### 単一トラックの `phys_table_id` 物理レイアウト

- 物理テーブル、スキーマ、ビュー、シーケンス、OID、行番号、GIN ドキュメント番号、GC タスク番号、DDL ジョブ番号はすべて `anydb_autoid` のステートレス単調ウィンドウが一元的に割り当て、全計算ノードが同一の水位行を共有します。

### キャッシュと無効化

- `BoundedLru`：`hio_slab::Slab` スロットと侵入型双方向連結リストの組み合わせ。ヒット、挿入、淘汰はいずれも O(1)。スロットテーブルとインデックスは必要に応じて拡張され、空き回収時にトリムしてコンテナを解放します。
- `CatalogCache` は `Rc<TableMeta>` と方言拡張を保持し、ヒット時はゼロコピー。`get_cached` は共有エントリを直接返します。
- `CatalogInvalidation`：5つの `u64` のみを含む `Copy` メッセージで、`hio` メッシュを介してコア間ブロードキャスト可能。`table_id == 0` はキャッシュ全クリアを意味し、それ以外の場合は対象テーブルのみを淘汰します。`apply_invalidation` は `&self` を借用するだけです。
- `MetaStream::invalidation`：9バイトのメタデータ区間内の CDC イベントを無効化メッセージに投影し、メタデータ以外のキーはゼロ割り出しでスキップします。

### メタデータモデル

- `ColumnMeta`：`col_id >= 1`。`default_val` は Row v2 によるゼロリライトでの列補完をサポート。`attgenerated` が通常列・ストレージ生成列・仮想生成列を区別します。
- `ConstraintMeta`：PostgreSQL 17以降の第一級`NOT NULL`制約（`contype = 'n'`）および`conenforced`、`conperiod`をサポート。
- `IndexMeta`：インデックス式バイト列、`nulls_not_distinct`、`INCLUDE`列、およびオンラインステータスを保存。
- `OrgMeta`：`timeout_ceiling`は組織の最上位権限、`max_conn`は組織の接続数を制限（`0`は無制限）、`require_tls`は組織ごとにTLSを強制。
- `DatabaseMeta`：データベース名、所有者、ソート情報のほかに`timeout_ceiling`と`max_conn`を追加。書き込み時は所属組織の制限を超えてはならない。
- `RoleMeta`：`(org_id, role_id)`で保存し、`(org_id, name)`で名称インデックスを作成。`scope`、`allowed_db_id`、ログイン/DB作成/ロール作成/監査/レプリケーション各フラグ、`conn_limit`、`rolvaliduntil`、SCRAM検証値、`timeout_ceiling`を含む。組織ごとに`app`、`readonly`など同名ロールを所有可能。
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：書き込み時にサブレイヤーが組織の制限を超えないことを検証。範囲超過時はSQLSTATE `42501`を返し、同一組織内で同名ロールが存在する場合は`42710`を返す。作成と名称変更では存在しないことをアサートして名称インデックスの一意性を保証し、削除と名称変更では名称インデックスを同期更新。
- `TableMeta.tier_policy`：コールド/ホット階層化と書き込みポリシー。デフォルトは`HOT_ONLY`。
- `DatabaseMeta`：`db_id`、`owner_role_id`、`datlocale`、`datlocprovider`、`encoding`、`collate`、`ctype`を補完。
- エンコーディングは、固定コアフィールドの後に任意の方言TLV尾部が続く唯一の正規コンパクト形式のみ。配列列は具体的な`*Array`形式と`AnyArray + elem_type`形式の両方を保持し、`elem_type`はロスなく双方向変換可能。
- すべての複合書き込み操作は同一`start_ts`内で読み取り検証とプリライトを完了する。`register_table`は書き込み前に観測された無効化ウォーターマークを記録し、コミット後に鮮度に基づいてキャッシュをバックフィル。
