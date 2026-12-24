# anydb_base

anydb の各層で共通して使用される基本型：組織とオブジェクトの識別子、権限ビット、キー範囲、バージョンタイムスタンプ、PostgreSQL の数値型、ゼロコピー `Datum`、列形式のマイクロバッチ、および統一エラー。

このモジュールは `anydb_int` のみに依存し、I/O 操作は一切行いません。上位モジュールは、組織の分離、キー空間の境界、ネットワーク転送型、および失敗時のセマンティクスを記述するためにこれを使用します。

`OwnedDatum`、`SqlDecimal`、およびタイムスタンプ型は、SQL エンジン、`core/tuple` の行エンコーディング、および `kv/tikv` のデコードパスで並行して使用されます。そのため、高精度十進数と時間関連の依存関係は crate レベルで共有され、SQL 方言ごとに異なる機能に分割されることはありません。

## リクエストごとの CPU 計測

`cpu::CpuMeter` は、非同期タスクの実行開始時と終了時にスレッドの CPU クロックを読み取ります。ネットワークやロックを待機して中断されている時間は計測対象外です。ホスト型サービスのデフォルトグループにおける 1 回あたりの CPU 使用時間上限は 1 秒です。

`UsageSlice` は、ワーカーコアがコレクターに渡す固定 128 バイトの記録です。`user_id` は認証時の安定したデータベースユーザー ID で、0 は未割り当てを意味します。`cpu_ns` はスレッドの CPU ナノ秒を保持し、ユーザーごとに集計した後に換算します。ログインロールとマイクロ秒単位の診断カウンタは計測対象外です。

## 使用例

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 組織 0 はシステムディレクトリ用に確保されています；業務用の組織は 0 以外の値でなければなりません。
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // 左閉右開区間 [prefix, strinc(prefix))；全 0xFF プレフィックスはキー空間の末尾まで拡張可能です。
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL の数値型は NaN および正負の無限大をサポートしています。
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // 列形式のマイクロバッチは固定幅の列を保存し、独立したビットマップで NULL 値を記録します。
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## インターフェース

### 認証情報と権限

- `OrgId`：`u64` 型の組織識別子；`SYS` は 0 に対応し、システムディレクトリ用に確保されています。`check_user` はシステム組織を拒否します。
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：4段階のネームスペースおよびディレクトリオブジェクトの識別子。
- `RoleScope`：ロールの管理範囲 — `ClusterSuperuser`、`OrgAdmin`、`DatabaseScoped`。この定義はコードベース全体で一意；メタデータのエンコードとデコード用に `to_u8` / `from_u8` メソッドが提供されています。
- `StorageEpoch`：ストレージ世代。`advance` は O(1) の切り捨てと期限切れタスクの分離を実現するために使用されます。
- `PrivFlag`：`USAGE`、`CREATE`、`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`TRUNCATE`、`REFERENCES`、`TRIGGER`、`MAINTAIN` に対応する権限ビット。ビットごとの操作および `ALL` の組み合わせをサポートします。

### ストレージの階層化

- `StorageTier`：`Hot`、`Hybrid`、`Cold`；ホットパスのデフォルトは `Hot` です。
- `TierWritePolicy`：`ReadWrite`、`AppendOnly`、`ReadOnly`。
- `TierPolicy`：`Copy` の階層化と書き込みポリシー；`HOT_ONLY` はオーバーヘッドゼロのデフォルト値；`is_hot_only` と `allows_write` は `const fn`；`Cold` または `ReadOnly` は書き込みを拒否します。

### キー範囲

- `KeyBound`：3 種類のエンドポイント型 — `Unbounded`、`Included`、`Excluded`。
- `KeyRange`：半開区間 `[begin, end)`；`new`、`checked`、`all`、`prefix_range`、`contains`、`is_empty`、`fingerprint` を提供します。
- `strinc`：プレフィックスの直後キー；空のプレフィックスまたは全 `0xFF` のプレフィックスは `None` を返します。

### バージョンとキースペース

- `Tso`：TiKV PD によって割り当てられる 64 ビットの単調増加タイムスタンプ生成器（上位 46 ビットが物理ミリ秒 + 下位 18 ビットが論理カウンタ）；`compose`、`physical_ms`、`logical`、`to_be_bytes` / `from_be_bytes` を提供します。
- `KeyspaceId`：TiKV API v2 の 24 ビットクラスタキー空間 ID を検証（上限 `MAX_KEYSPACE_ID = 0x00FF_FFFF`）；`api_v2_prefix` は 4 バイト `[b'x', b2, b1, b0]` を出力；`api_v2_upper_bound` は排他的上限を返し、最後のキー空間は TiKV の空でない `end_key` ルールに準拠するため `[b'y']` を返します。
- `KeyPrefix`：スタック内にインライン化される物理キーのプレフィックス（`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`）；`from_keyspace`、`from_slice`、`pack` / `strip`、`pack_range`、`range` を提供します。
- `RootScope`：TiKV クラスタレベルのルート分離スコープ。`Default`（`"anydb"`）、`Named`（`named` を介して構築；非空かつ `'/'` を含まないことを検証）、`Id(KeyspaceId)` を含みます。

### 数値および型

- `PgNumeric`：有限小数、`NaN`、`Infinity`、`-Infinity`；ソート順序は PostgreSQL に準拠；パース、フォーマット、および半分はゼロから遠い方向に丸める（half away from zero）をサポートします。
- `SqlType`：PostgreSQL 19 の組み込み型、符号なし型、および広範な拡張型（`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`）、さらに MariaDB と Oracle の `year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob`、`clob`；`oid` / `from_oid` は双方向に変換可能で、拡張型は順方向・逆方向の配列 OID マッピングも保持します。
- `OidMap`：PostgreSQL のネイティブ OID および固定拡張範囲 `EXT_BASE`。

### データモデル

- `Datum<'a>`：テキスト、バイト列、数値の借用によりゼロコピーデコードを実現します。さらに `Date`（Unixエポックからの日数）、`Time` / `TimeTz`（マイクロ秒）、`Interval`、`Vector`、`Oid`、`Jsonb` も含まれます。
- `OwnedDatum`：テキスト、バイト列、ベクトルを所有し、`Datum` として再借用できます。
- 月、日、マイクロ秒の3つの要素で表されるPostgreSQLの `interval` 型です。月と日は固定長の数値ではなく、カレンダーに基づく時間量です。
- 1つの `SmallVec` に16個の値を直接インラインで格納する行構造です。
- 固定幅の列バッファ、NULLビットマップ、およびアクティブ行の選択に用いられる `SelVec` を含みます。`SelVec` は全選択とビットマスクをサポートします。

### タイムアウト

- 文、トランザクション、トランザクション内アイドル、ロック待ち、セッションアイドルの5つのタイムアウトカテゴリです。`sqlstate` と `message` はPostgreSQL 19のSQLSTATEと元メッセージテキストに対応します。`is_fatal` は `ERROR` と `FATAL` の区別に用いられます。
- 組織、データベース、またはロールレベルで課される厳格な上限です。`strict_multi_org` はマルチ組織分離のデフォルト値を提供します。`0` はそのレベルに制限がないことを意味します。`validate_child` は親より緩い子設定を拒否します。`validate_explicit_set` は範囲外の値および親が非ゼロのときに明示的に設定された `0` を拒否します（継承が必要な場合は `RESET` を使用してください）。`clamp_to` は実行時に既存の設定を親の上限に合わせて引き締めます。
- セッションが要求するタイムアウト値です。`0` は要求がないことを意味し、非ゼロの上限を回避することはできません。
- `resolve` はセッション要求、組織、データベース、ロールの4つのレベルから最小の非ゼロ値を選択します。`lock_ttl_cap_ms` は後者の3つのレベルのみによって決定され、プロセスレベルのグローバル上限は設けられません。
- `resolve_conn_limit`: 組織、データベース、ロールのレベルから最小の有効な接続数上限を選択します。`0` または負の値はそのレベルに制限がないか上位レベルを継承することを意味します。3つのレベルすべてに制限が設定されていない場合、`0` が返されます。
- 文、トランザクション、ロックの3つの `Instant` 期限切れ時刻を含み、`effective_deadline`、`remaining_ms`、`remaining_dur`、`expired_kind` を提供します。同時発生時はロックのタイムアウトが優先されます。トランザクションのタイムアウトはレベルが `FATAL` であるため最初に発動します。

### エラーとユーティリティ

- 分類されたエラーです。`sqlstate` はPostgreSQLのSQLSTATEに対応し、`is_retryable` はリトライ可能な競合を示します。`to_pg_diag` はこれをネットワーク転送用の診断情報に変換します。
- PostgreSQL v3の `ErrorResponse` の `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` フィールドをマッピングします。`with_detail`、`with_hint`、`with_position`、`with_object`、および一般的なエラーシナリオのコンストラクタを提供します。
- `pg_err`：`tool/pgErrSync.js` によってPostgreSQL 19から生成された269個のSQLSTATE定数と3,603件のエラーメッセージテンプレートです。`lookup_errmsg_sqlstate` はリテラルの断片とメッセージを照合してSQLSTATEを返します。
- `Result<T>`：常に `Error` を使用する結果の別名です。
- `crc32`、`now_us`：チェックサムとマイクロ秒単位の粗粒度クロックを記録します。
