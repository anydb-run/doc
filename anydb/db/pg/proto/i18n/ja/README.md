# anydb_pg_proto

PostgreSQL v3 プロトコル用の純粋 Rust 実装エンコーダ/デコーダ：フロントエンド・バックエンドのメッセージ、SCRAM-SHA-256 双方向ハンドシェイク、`anydb_base::Datum` と連携するテキスト形式およびバイナリ形式、さらにロジカルレプリケーションに必要な `CopyBoth` と `pgoutput` v1–v4 のエンコード/デコード。

非同期ランタイムに依存せず、ソケットを保持しない。メッセージは受信したバイトを直接借用し、エンコード先は呼び出し元が実装した `WireBuf` に書き込む。ネットワーク層はプーリングされた送信ブロックに直接書き込み、その場で4バイトの長さを埋め戻すことができる。分割とパケットの連結はネットワーク層が担当し、本 crate は単一フレームのバイト数とパラメータ数だけを検証する。

拡張クエリの `Parse` パラメータの OID、`Bind` パラメータの値とフォーマットコードは、一般的な規模（8個のパラメータ、2個のフォーマットコード）であれば直接インラインで格納される。各メッセージはこれらのリストのために個別にヒープメモリを割り当てず、インラインの容量を超えた場合にのみヒープにフォールバックする。

起動フェーズでは v3.0 から v3.2 をサポート：`CancelRequest` と `BackendKeyData` のキー長は実際の長さに合わせて解析され、v3.2 では4～256バイトのキーを保持できる。`PG19_PARAMETER_STATUS` は、PG 19 の起動完了後に返送されるべき標準パラメータを指定する。

## 使用方法

### メッセージとフレーム

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // 起動パラメータは builder を借用するため、エンコード完了まで生存させておく必要がある
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // クエリと Sync は隣接する2つのメッセージであり、パーサーは同じバイト領域から順に読み出す
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 拡張整数は固定 OID とビッグエンディアンのバイナリ形式を使用する
  let mut binary = Vec::new();
  encode_datum_binary(Datum::Int128(i128::MIN), &mut binary)?;
  let mut buf = DecodeBuf::new();
  assert_eq!(
    buf.decode_binary(SqlType::Int128, &binary)?,
    Datum::Int128(i128::MIN)
  );

  Ok(())
}
```

完全な例は `examples/wire_round_trip.rs` を参照。

デコード結果は入力バイトを借用するため、次の解析を行う前に前のメッセージを破棄する必要がある。

### 認証

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 実際の運用では verifier は pg_authid から取得する
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 再現性を高めるために固定の nonce を使用しているが、サーバー側は ServerExchange::random に置き換えることも可能
  let mut server = ServerExchange::with_nonce_text(&secret, "server-nonce")?;
  let mut client = ClientExchange::with_nonce_text("alice", "pencil", "client-nonce")?;

  let client_first = client.first();
  let server_first = server.client_first(&client_first)?;
  let client_final = client.final_message(&server_first)?;
  let server_final = server.client_final(&client_final)?;
  client.verify_server_final(&server_final)?;

  Ok(())
}
```

完全な例は `examples/scram_handshake.rs` を参照。

## インターフェース

### 起動とフロントエンド

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`。`CancelRequest` の `secret` は借用スライスであり、長さは4～256バイトに制限される。起動パラメータには `user`、`database`、`options`、`application_name` のアクセサが提供される。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：プロトコルバージョン番号。`SslRequest { direct }` は、最初のバイトが直接 TLS ClientHello となる TLS 接続を示す。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：PG 19 の起動時ネゴシエーションパラメータ。
- `StartupParamBuilder`：`name\0value` のパラメータペアを連結する。`StartupParam` はそのバイトを借用してイテレートする。
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`：共有の `p` フラグがプレーンテキスト/MD5 パスワードか SASL 応答かを判別する。

### バックエンド

- `BeMessage`：すべての `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`。
- `ErrorResponse`：`S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` フィールドをすべて含む。
- `SqlState`：5バイトの SQLSTATE。よく使われる条件は関連定数として提供される。トランザクションのタイムアウト `25P04`、アイドル状態のトランザクションのタイムアウト `25P03`、ロック利用不可 `55P03`、アイドル状態のセッションのタイムアウト `57P05`、失敗したトランザクション `25P02`、デッドロック `40P01`、アクティブなトランザクション内での無効な操作 `25001` が含まれる。
- `FieldDescription`：列名、テーブルの OID、属性番号、型 OID、幅、型修飾子、フォーマット。`new_array` は一次元配列列を生成し、要素型に配列 OID がない場合は `None` を返す。

### エンコードと制限

- `WireBuf`：エンコード先のインターフェース。`Vec<u8>` がデフォルトの実装。ネットワーク層はプーリングされた送信ブロックでこれを実装し、メッセージを直接送信ブロックに書き込むことができる。
- `MAX_FRAME_LEN`：デフォルトの単一フレーム上限は 64 MiB。宣言された長さが上限を超えると拒否される。
- `MAX_UNAUTH_FRAME_LEN`：認証完了前の単一フレーム上限は 16 KiB。未認証接続によるバッファの肥大化を防ぐ。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：パラメータ、結果列、配列要素のカウント上限。
- `MAX_SASL_METHOD`：1回の認証リクエストで通知される SASL メカニズムの最大数。
- `MAX_STARTUP_PACKET_LEN`：起動パケットの上限値。PostgreSQL の 10000 バイトと一致する。

### 型 OID と Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：スカラー OID と配列 OID の統一マッピング。`anydb_pg_err::OidMap` と `SqlType` を直接再利用し、重複する配列 OID テーブルは維持しない。`typlen` は固定幅型を上書きし、`cstring` は `-2`、`vector` は可変長。
- `DynamicOidMap`：複製ストリーム内の `Type ('Y')` に基づいて公開側の動的 OID を学習し、OID または型名から `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector` を双方向に照会する。
- `encode_datum_text`、`encode_datum_binary`：整数は `itoa`、浮動小数点は `zmij` を用いて出力バッファに直接書き込む。
- `encode_datum_typed`：列の型に応じて `inet` と `cidr` のテキスト接頭辞とバイナリの `is_cidr` フラグを区別する。`timestamptz` のテキストには `+00` オフセットを追加する。
- `DecodeBuf`：テキストとバイナリのデコード。テキストとバイト列は入力を借用し、`numeric`、エスケープ処理済みの `bytea`、`vector`、バイナリの `varbit` は内部バッファを借用する。
- `bool`、すべての整数幅、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr`、`numeric` を対象とする。
- `pg_lsn` は `Uint8` にデコードされ、`varbit` のテキストは `Text` にデコードされる。両者は `Datum` に独立したバリアントを持たない。
- `timestamp` の `infinity` と多次元配列は `Datum` の表現範囲外であり、`Unsupported` エラーを返す。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：一次元配列のテキスト形式とバイナリ形式。要素ごとに宣言された型でエンコードする。
- `encode_record_binary`、`decode_record_binary`：匿名複合型 `record`（OID 2249）のバイナリフィールドシーケンス。フィールドペイロードはそれぞれの型でそのまま保持され、`text[]` などの配列をネストできる。
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` 配列（OID 2287）のバイナリ往復。配列ヘッダーと各要素の長さを固定長構造で統一的にパースする。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` 固定長構造。ビッグエンディアン `I32`/`U32` を使用し、配列と複合レコードのプレフィックスは手動でのバイトオフセットスライスをしない。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record`、`unknown` の標準 OID 定数。`unknown` パラメータはテキスト形式とバイナリ形式のいずれでもテキストとしてバインドされる。

### SCRAM と MD5

- `ServerSecret`：`SCRAM-SHA-256$<イテレーション数>:<ソルト>$<StoredKey>:<ServerKey>` のパース、生成、出力を行う。
- クライアントとサーバーは PBKDF2 の前にパスワードへ SASLprep（RFC 4013）を適用する。正規化できない場合は生のバイトにフォールバックし、PostgreSQL と同じ動作。
- `ServerExchange`：サーバー側の 3 段階ハンドシェイク。`client_first` が `server-first-message` を返し、`client_final` が証明を検証して `server-final-message` を返す。
- `ClientExchange`：クライアント側ハンドシェイク。`first`、`final_message`、`verify_server_final`。
- `md5_password`：PostgreSQL 旧形式の `md5(md5(password || user) || salt)` レスポンスを生成する。

### 論理レプリケーション

- `ReplMsg`：`CopyBoth` ストリーム上の `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`)、`HotStandbyFeedback` (`'h'`)。エンコード時は外側の `CopyData` マーカーを付与せず、`parse` も同様にそのペイロードを受け取る。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`、および v2 のストリーミングトランザクション、v3 の `BeginPrepare ('b')`/2 段階コミット、v4 の拡張 `StreamAbort`。`Prepare` と `StreamPrepare` のレイアウトは一致し、いずれも `flag` で始まる。v2 以降、ストリーミングトランザクションは `Message`/`Type`/`Relation` マーカーバイト直後に `xid` が続き、`parse_in_stream` が提供される。
- `PgOutputVersion`：`V1` から `V4`。`StreamAbort` は v2/v3 では `xid` と `subxid` のみだが、v4 では `abort_lsn` と `abort_time` が追加される。エンコード・デコードはバージョンに基づきレイアウトを厳密に選択する。
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` の4種類の列値をゼロコピーでフレームバイトを借用。
- `PgLsn`：`X/YYYYYYYY` の16進表示とパース；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` が2000-01-01のエポックからのオフセットを示す。
