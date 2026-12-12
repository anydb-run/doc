# anydb_base

anydb 各層で共用される基礎型：テナントとオブジェクトの識別子、権限ビット、キー範囲、バージョンスタンプ、PostgreSQL 数値、ゼロコピー `Datum`、列型マイクロバッチ、統一エラー。

`anydb_int` のみに依存し、IO を行わない。上位層でテナント分離、キー空間の境界、オンライン型、失敗セマンティクスを記述するために使用する。

`OwnedDatum`、`SqlDecimal` およびタイムスタンプ型は、SQL エンジン、`core/tuple` の行エンコード、`kv/tikv` のデコードパスで同時に使用されるため、高精度 10 進数と時間依存は crate 単位で共有し、SQL ダイアレクトで機能を分割しない。

## 使用

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 番テナントはシステムディレクトリに予約されており、業務テナントは非ゼロである必要がある。
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // 半開区間 [prefix, strinc(prefix))。全 `0xFF` プレフィックスはキー空間の末尾まで延伸する。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric は NaN と正負の無限大をサポートする。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 列型マイクロバッチは固定幅列を保存し、独立したビットマップで NULL 値を記録する。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## インターフェース

### 識別と権限

- `TenantId`：`u64` テナント識別子。`SYS` は 0 でありシステムディレクトリに予約。`check_user` はシステムテナントを拒否する。
- `DatabaseId`、`SchemaId`、`TableId`、`ScopeId`、`ColId`、`IndexId`、`RoleId`、`Oid`：4 階層ネームスペースとカタログオブジェクト識別子（`ScopeId` は Mode A の共有テンプレート先頭分離に、`ColId` は同時に Fory Tag ID として使用）。
- `RoleScope`：ロールの管理スコープ。`ClusterSuperuser`、`TenantAdmin`、`DatabaseScoped`。リポジトリ全体で唯一の定義であり、`to_u8` / `from_u8` がメタデータの符号化・復号に供される。
- `StorageEpoch`：ストレージ世代。`advance` は O(1) 截断と旧タスクの分離に使用される。
- `PrivFlag`：`USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER`、`MAINTAIN` の権限ビット。ビット演算と `ALL` の組み合わせをサポート。

### ストレージ階層

- `StorageTier`：`Hot`、`Hybrid`、`Cold`。ホットパスの既定値は `Hot`。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` による階層と書込ポリシー。`HOT_ONLY` はゼロオーバーヘッドの既定値。`is_hot_only` と `allows_write` は `const fn`。`Cold` または `ReadOnly` のいずれも書込を拒否する。

### キー範囲

- `KeyBound`：`Unbounded`、`Included`、`Excluded` の 3 種の端点。
- `KeyRange`：半開区間 `[begin, end)`。`new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty`、`fingerprint` を提供する。
- `strinc`：プレフィックスの直後の後継値。空プレフィックスまたは全 `0xFF` プレフィックスは `None` を返す。

### バージョンとキー空間

- `Tso`：TiKV PD が割り当てる 64 ビット単調 Timestamp Oracle（上 46 ビット物理ミリ秒 + 下 18 ビット論理カウンタ）。`compose`、`physical_ms`、`logical`、`to_be_bytes` / `from_be_bytes` を提供する。
- `KeyspaceId`：TiKV API v2 の 24-bit クラスター keyspace ID を検証（上限 `MAX_KEYSPACE_ID = 0x00FF_FFFF`）。`api_v2_prefix` は 4 バイト `[b'x', b2, b1, b0]` を出力。`api_v2_upper_bound` は排他的上界を返し、最上位 keyspace は `[b'y']` を返して TiKV の非空 `end_key` ルールに適合する。
- `KeyPrefix`：インラインスタック保存の物理キープレフィックス（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`）。`from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range`、`range` を提供する。
- `RootScope`：TiKV クラスターレベルのルート分離ドメイン。`Default`（`"anydb"`）、`Named`（`named` で構築し、非空かつ `'/'` を含まないことを検証）、`Id(KeyspaceId)` を含む。

### 数値と型

- `PgNumeric`：有限 10 進数に `NaN`、`Infinity`、`-Infinity` を加えた型。順序付けは PostgreSQL に準拠。解析、フォーマット、half-away-from-zero 丸めをサポート。
- `SqlType`：PostgreSQL の 19 内蔵型、符号なしおよび上位幅拡張型（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`）、さらに MariaDB と Oracle の `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`。`oid` / `from_oid` の双方向マッピング。拡張型には配列 OID の正反変換も提供。
- `OidMap`：PostgreSQL ネイティブ OID と固定拡張区間 `EXT_BASE`。

### データモデル

- `Datum<'a>`：文字列、バイト列、数値を借用し、ゼロコピーでデコード。他に `Date`（Unix エポックからの日数）、`Time` / `TimeTz`（マイクロ秒）、`Interval`、`Vector`、`Oid`、`Jsonb`。
- `OwnedDatum`：文字列、バイト列、ベクトルを所有し、`Datum` として再借用可能。
- `PgInterval`：PostgreSQL `interval` の月・日・マイクロ秒の 3 段表現。月と日は暦量であり、固定の時間間隔ではない。
- `RowSlice<'a>`：`SmallVec` により 16 値をインライン化された行。
- `BatchChunk`：固定幅カラムバッファ、NULL ビットマップ、および `SelVec` アクティブ行選択。`SelVec` は全選択とビットマスクをサポートする。

### タイムアウト

- `TimeoutKind`：ステートメント・トランザクション・トランザクション内アイドル・ロック待ち・セッションアイドルの 5 種タイムアウト。`sqlstate` と `message` は PostgreSQL 19 の SQLSTATE と原文に対応し、`is_fatal` は `ERROR` と `FATAL` を区別する。
- `TimeoutCeiling`：テナント・データベース・ロールのいずれかの層で課せられるハード上限。`strict_multi_tenant` はマルチテナント分離のデフォルト値を定義する。`0` は当該層に上限なしを意味する。`validate_child` は親層より緩い子層の設定を拒否し、`validate_explicit_set` は親層が非ゼロ時に範囲超過値と明示的な `0` を同時に拒否する（代わりに `RESET` で継承を使用）、`clamp_to` は実行時に親層に基づき既存設定を絞り込む。
- `TimeoutCfg`：セッションが要求するタイムアウト値。`0` は要求なしを意味し、いかなる非ゼロ上限も回避できない。
- `EffectiveTimeout`：`resolve` はセッション要求とテナント・データベース・ロールの 4 層から最小の非ゼロ値を取得する。`lock_ttl_cap_ms` は後 3 層のみで決定され、プロセスレベルのグローバル上限は存在しない。
- `resolve_conn_limit`：テナント・データベース・ロールの 3 層から最小の有効な接続上限を取得する。`0` と負数は当該層に制限なしまたは継承を意味し、3 層とも制限がない場合は `0` を返す。
- `TimeoutBudget`：ステートメント・トランザクション・ロックの 3 組の `Instant` 締切。`effective_deadline`、`remaining_ms`、`remaining_dur`、`expired_kind` を提供する。同点時はロックが優先され、トランザクションタイムアウトは `FATAL` により優先的に報告される。

### エラーとユーティリティ

- `Error`：分類されたエラー。`sqlstate` は PostgreSQL SQLSTATE にマッピングし、`is_retryable` はリトライ可能なコンフリクトを識別し、`to_pg_diag` はワイアレベル診断に変換する。
- `PgDiag`：PostgreSQL v3 `ErrorResponse` の `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` フィールドをマッピング。`with_detail`、`with_hint`、`with_position`、`with_object` および高頻度エラーのコンストラクタを提供する。
- `pg_err`：`tool/pgErrSync.js` により PostgreSQL 19 から生成された 269 件の SQLSTATE 定数と 3603 件のエラーメッセージテンプレート。`lookup_errmsg_sqlstate` はリテラル部分一致でメッセージを照合し SQLSTATE を返す。
- `Result<T>`：`Error` を固定で使用する結果型のエイリアス。
- `crc32`、`now_us`：レコード検証とマイクロ秒単位の粗粒度クロック。
