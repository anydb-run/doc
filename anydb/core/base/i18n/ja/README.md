# anydb_base

anydbの全レイヤーで共有される基盤型：orgおよびオブジェクト識別子、権限ビット、キー範囲、バージョンスタンプ、PostgreSQL数値型、ゼロコピーの`Datum`、列指向マイクロバッチ、および統一エラー。

`anydb_int`のみに依存し、I/Oは行わない。上位レイヤーはこれを用いてorgの分離、キースペースの境界、ワイヤ型、および失敗のセマンティクスを記述する。

`OwnedDatum`、`SqlDecimal`、およびタイムスタンプ型は、SQLエンジン、`core/tuple`の行エンコーディング、`kv/tikv`のデコードパスで同時に使用される。そのため、高精度の10進数および時間に関する依存関係はcrateレベルで共有されたままとなり、SQL方言ごとの機能に分割されない。

## 使用例

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // org 0はシステムカタログ用に予約されている。ビジネスorgは0以外でなければならない。
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 半開区間 [prefix, strinc(prefix))。すべてが0xFFのプレフィックスはキースペースの末尾まで拡張される。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL数値型はNaNおよび正/負の無限大をサポートする。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 列指向マイクロバッチは固定幅の列を格納し、nullを記録するために独立したビットマップを使用する。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## インターフェース

### 識別子と権限

- `OrgId`: `u64`型のorg識別子。`SYS`は0であり、システムカタログ用に予約されている。`check_user`はシステムorgを拒否する。
- `DatabaseId`、`SchemaId`、`TableId`、`ScopeId`、`ColId`、`IndexId`、`RoleId`、`Oid`: 4レベルのネームスペースおよびカタログオブジェクト識別子（`ScopeId`はMode Aの共有テンプレートに先頭の分離を提供する。`ColId`はFory Tag IDとしても機能する）。
- `RoleScope`: ロールの管理範囲 — `ClusterSuperuser`、`OrgAdmin`、`DatabaseScoped`。これはリポジトリ全体で単一の定義となる。`to_u8` / `from_u8`はメタデータのエンコードおよびデコード用に提供される。
- `StorageEpoch`: ストレージの生成番号。`advance`はO(1)での切り捨て、および古いタスクの分離に使用される。
- `PrivFlag`: `USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER`、`MAINTAIN`の権限ビット。ビット演算および`ALL`の組み合わせをサポートする。

### ストレージの階層化

- `StorageTier`：`Hot`、`Hybrid`、`Cold`。ホットパスではデフォルトが `Hot`。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` の階層化と書き込みポリシー。`HOT_ONLY` はオーバーヘッドゼロのデフォルト。`is_hot_only` と `allows_write` は `const fn`。`Cold` および `ReadOnly` はいずれも書き込みを拒否する。

### キー範囲

- `KeyBound`：3 種類の端点タイプ — `Unbounded`、`Included`、`Excluded`。
- `KeyRange`：半開区間 `[begin, end)`。`new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty`、`fingerprint` を提供する。
- `strinc`：プレフィックスの直後継。プレフィックスが空、または全 `0xFF` の場合、`None` を返す。

### バージョンとキースペース

- `Tso`：TiKV PD によって割り当てられる 64 ビットの単調増加型 Timestamp Oracle（上位 46 ビットが物理ミリ秒、下位 18 ビットが論理カウンタ）。`compose`、`physical_ms`、`logical`、`to_be_bytes` / `from_be_bytes` を提供する。
- `KeyspaceId`: TiKV API v2 の 24 ビットクラスタキースペース ID を検証する（上限 `MAX_KEYSPACE_ID = 0x00FF_FFFF`）；`api_v2_prefix` は 4 バイト `[b'x', b2, b1, b0]` を出力；`api_v2_upper_bound` は排他的な上限を返す（最後のキースペースでは、TiKV の空でない `end_key` ルールに合わせるため `[b'y']` を返す）。
- `KeyPrefix`: インラインスタック（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`）上の物理キープレフィックス；`from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range`、`range` を提供する。
- `RootScope`: TiKV クラスタレベルのルート分離スコープ。`Default`（`"anydb"`）、`Named`（`named` 経由で生成；空でなく `'/'` を含まないことが検証済み）、`Id(KeyspaceId)` を含む。

### 数値および型

- `PgNumeric`: 有限な小数に加え `NaN`、`Infinity`、`-Infinity`；順序は PostgreSQL に準拠；解析、書式化、およびゼロ基準半端切り（四捨五入）をサポートする。
- `SqlType`: PostgreSQL 19 の組み込み型、符号なしおよびワイドな拡張型（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`）、さらに MariaDB と Oracle の `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`；`oid` / `from_oid` は双方向であり、拡張型には forward / reverse の配列 OID マッピングも付随する。
- `OidMap`: PostgreSQL ネイティブ OID と固定拡張範囲 `EXT_BASE`。

### データモデル

- `Datum<'a>`: ゼロコピーデコードのためにテキスト、バイト列、数値を借用；さらに `Date`（Unix エポックスからの日数）、`Time` / `TimeTz`（マイクロ秒）、`Interval`、`Vector`、`Oid`、`Jsonb` を含む。
- `OwnedDatum`: テキスト、バイト列、ベクトルを所有し、`Datum` として再借用できる。
- PostgreSQLの`interval`を月、日、マイクロ秒の3要素で表現したもの。月と日は固定の時間ではなく、暦に基づく量である。
- `SmallVec`内に16個の値をインラインで格納する行。
- 固定幅の列バッファ、NULLビットマップ、およびアクティブな行の選択に用いる`SelVec`。`SelVec`は全選択とビットマスクに対応する。

### タイムアウト

- `TimeoutKind`: 5つのタイムアウト区分—ステートメント、トランザクション、トランザクション内アイドル、ロック待機、セッションアイドル。`sqlstate`と`message`はPostgreSQL 19のSQLSTATEおよび元のメッセージテキストに対応し、`is_fatal`は`ERROR`と`FATAL`を区別する。
- `TimeoutCeiling`: 組織、データベース、またはロールのレベルで課される厳格な上限。`strict_multi_org`はマルチ組織分離のデフォルト値を提供する。`0`はそのレベルでは制限なしを意味する。`validate_child`は親より緩い子レベルの設定を拒否する。`validate_explicit_set`は範囲外の値と、親が非ゼロの場合の明示的な`0`の両方を拒否する（継承するには`RESET`を使用すること）。`clamp_to`は既存の設定を実行時に親の上限へと引き締める。
- `TimeoutCfg`: セッションが要求したタイムアウト値。`0`は要求なしを意味し、非ゼロの上限をバイパスすることはできない。
- `EffectiveTimeout`: `resolve`はセッション要求、組織、データベース、ロールの4階層にわたる非ゼロの最小値を選ぶ。`lock_ttl_cap_ms`は後者3階層のみで決まり、プロセスレベルのグローバルな上限はない。
- `resolve_conn_limit`: 組織、データベース、ロールの各階層のうち、有効な接続上限の最小値を選ぶ。`0`または負の値は、その階層では制限なし、または継承を意味する。3階層のいずれにも上限が設定されていない場合は`0`を返す。
- `TimeoutBudget`: ステートメント、トランザクション、ロックに対する3組の`Instant`期限を持ち、`effective_deadline`、`remaining_ms`、`remaining_dur`、`expired_kind`を公開する。同値の場合はロックのタイムアウトが優先される。トランザクションのタイムアウトは`FATAL`であるため、最初に通知される。

### エラーとユーティリティ

- `Error`: 分類されたエラー。`sqlstate`はPostgreSQLのSQLSTATEに対応し、`is_retryable`はリトライ可能な競合にフラグを立て、`to_pg_diag`はワイヤー上の診断情報に変換する。
- `PgDiag`: PostgreSQL v3の`ErrorResponse`における`C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`フィールドに対応付ける。`with_detail`、`with_hint`、`with_position`、`with_object`、および一般的なエラーケース用のコンストラクタを提供する。
- `pg_err`: PostgreSQL 19から`tool/pgErrSync.js`によって生成された269個のSQLSTATE定数と3,603個のエラーメッセージテンプレート。`lookup_errmsg_sqlstate`はメッセージをリテラル断片で照合し、SQLSTATEを返す。
- `Result<T>`: 常に`Error`を使用する結果のエイリアス。
- `crc32`, `now_us`: チェックサムとマイクロ秒解像度の粗粒度クロックを記録する。
