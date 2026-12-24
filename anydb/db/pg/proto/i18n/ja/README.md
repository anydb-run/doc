# anydb_pg_proto

Rustのみで実装されたPostgreSQL v3ワイヤプロトコルのエンコーダ/デコーダ：フロントエンドとバックエンドのメッセージ、双方向SCRAM-SHA-256ハンドシェイク、`anydb_base::Datum`と相互運用可能なテキスト形式およびバイナリ形式、さらにロジカルレプリケーション用の`CopyBoth`と`pgoutput` v1–v4エンコーダ/デコーダに対応。

非同期ランタイムへの依存がなく、ソケットの所有権を保持しない。メッセージは受信したバイトを直接借用し、エンコード先は呼び出し元が実装する`WireBuf`に書き込まれる。ネットワーク層はこれをプール化された送信バッファに直接書き込み、4バイトの長さフィールドをその場で埋め戻すことができる。フレーム化と結合はネットワーク層が処理し、本crateは各フレームのバイト数とパラメータ数だけを検証する。

拡張クエリでは、`Parse`のパラメータOID、`Bind`のパラメータ値とフォーマットコードを、一般的なサイズ内であればインラインで格納する（8個のパラメータ、2個のフォーマットコード）。これらのリストはメッセージごとにヒープ割り当てを行わない。インライン容量を超えた場合にのみヒープ割り当てが発生する。

起動フェーズではv3.0からv3.2に対応：`CancelRequest`と`BackendKeyData`のキー長は、ワイヤ上の長さフィールドから解析して取得する。v3.2では4～256バイトのキーを保持可能。`PG19_PARAMETER_STATUS`には、PG19の起動完了後にサーバーが報告すべき標準パラメータがリストされている。

## Usage

### Messages and Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // 起動パラメータはbuilderから借用するため、エンコード完了まで生存させておく必要がある
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // QueryとSyncは隣接する2つのメッセージであり、パーサーは同一のバイトスライスから順に抽出する
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 拡張整数は固定OIDとビッグエンディアンのバイナリ形式を使用する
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

完全な例は`examples/wire_round_trip.rs`を参照。

デコード結果は入力バイトを借用するため、次の解析を行う前に前のメッセージを破棄する必要がある。

### 認証

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 本番環境では、検証器はpg_authidから取得する
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 固定のnonceにより再現性を保証する。サーバーはServerExchange::randomに切り替えることも可能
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

完全な例は`examples/scram_handshake.rs`を参照。

## API

### スタートアップとフロントエンド

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`。`CancelRequest`内の`secret`は借用スライスであり、長さは4～256バイトに制限される。起動パラメータは`user`、`database`、`options`、`application_name`のアクセサを提供する。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：プロトコルバージョン番号。`SslRequest { direct }`は直接TLS接続を示し、その最初のバイトはTLS ClientHelloとなる。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`: PG 19 のスタートアップネゴシエーションパラメータ。
- `StartupParamBuilder`：`name\0value`形式のパラメータペアを連結する。`StartupParam`はそのバイトイテレータを借用する。
- `FeMessage`: `Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`：共有の`p`フラグがプレーンテキスト/MD5パスワードとして解析されるか、SASLレスポンスとして解析されるかを決定する。

### バックエンド

- `BeMessage`：`Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`のすべてを含む。
- `ErrorResponse`：`S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`フィールドのすべてを含む。
- `SqlState`：5バイトのSQLSTATE。一般的な条件は関連定数として提供される。トランザクションのタイムアウト`25P04`、アイドル状態のトランザクションのタイムアウト`25P03`、ロック利用不可`55P03`、アイドル状態のセッションのタイムアウト`57P05`、トランザクション失敗`25P02`、デッドロック`40P01`、およびアクティブなトランザクション内で禁止された操作`25001`が含まれる。
- `FieldDescription`：列名、テーブルOID、属性番号、型OID、幅、型修飾子、フォーマットを含む。`new_array`は1次元の配列列を生成し、要素型に配列OIDがない場合は`None`を返す。

### 符号化と制限

- `WireBuf`：エンコード先のインターフェース。`Vec<u8>`がデフォルトの実装。ネットワーク層はプール化された送信バッファでこのインターフェースを実装し、メッセージをバッファに直接書き込むことができる。
- `MAX_FRAME_LEN`：各フレームのデフォルト上限は64 MiB。この制限を超える長さは拒否される。
- `MAX_UNAUTH_FRAME_LEN`：認証完了前の各フレームの上限は16 KiB。未認証接続によるバッファ使用量の増大を防ぐ。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：パラメータ数、結果列数、配列要素数の上限。
- `MAX_SASL_METHOD`：1回の認証リクエストで通告可能なSASLメカニズムの最大数。
- `MAX_STARTUP_PACKET_LEN`：起動パケットの最大サイズ。PostgreSQLの10000バイトと一致する。

### 型 OID と Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：スカラーと配列のOID間の統一マッピング。`anydb_pg_err::OidMap`と`SqlType`を直接再利用するため、重複する配列OIDテーブルを維持する必要がない。`typlen`は固定長タイプを上書きし、`cstring`は`-2`、`vector`は可変長を表す。
- `DynamicOidMap`：複製ストリーム内の `Type ('Y')` を基にパブリッシャーから動的なOIDを学習します。`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector` をOIDまたは型名で双方向検索できます。
- `encode_datum_text`、`encode_datum_binary`：整数は `itoa`、浮動小数点数は `zmij` を用いて出力バッファに直接書き込みます。
- `encode_datum_typed`：列の型に基づき `inet` と `cidr` のテキスト接頭辞、およびバイナリの `is_cidr` フラグを区別します。`timestamptz` のテキストには `+00` オフセットを追加します。
- `DecodeBuf`：テキストとバイナリのデコードを行います。テキストとバイト列は入力から借用し、`numeric`、エスケープされた `bytea`、`vector`、バイナリの `varbit` は内部バッファから借用します。
- `bool`、すべての整数幅、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr`、`numeric` をカバーします。
- `pg_lsn` は `Uint8` にデコードされ、`varbit` のテキストは `Text` にデコードされます。両者とも `Datum` 内には専用のバリアントがありません。
- `timestamp` の `infinity` および多次元配列は `Datum` の表現範囲を超えており、`Unsupported` エラーが返されます。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：一次元配列のテキスト形式とバイナリ形式で、各要素を宣言された型に従って個別にエンコードします。
- `encode_record_binary`、`decode_record_binary`：匿名複合型 `record`（OID 2249）のバイナリフィールドシーケンスです。各フィールドのペイロードはその型のまま保持され、`text[]` などの配列はネストできます。
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` 配列（OID 2287）のバイナリ双方向変換です。配列ヘッダーと各要素の長さは、固定サイズ構造体によって一貫して解析されます。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：大文字端の `I32`/`U32` を用いた `zerocopy` 固定サイズ構造体です。配列および複合レコードのプレフィックスは、もはやバイトオフセットによる手動のスライシングでは処理されません。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record`、`unknown` の標準OID定数です。`unknown` パラメータはテキスト形式とバイナリ形式のいずれにおいてもテキストにバインドされます。

### SCRAM と MD5

- `ServerSecret`：`SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` を解析、生成、出力します。
- クライアントとサーバーは、PBKDF2 を実行する前にパスワードに SASLprep（RFC 4013）による正規化を適用します。正規化できない場合は PostgreSQL の動作と同様に生バイトにフォールバックします。
- `ServerExchange`：3段階のサーバー側ハンドシェイクです。`client_first` は `server-first-message` を返し、`client_final` は証明を検証して `server-final-message` を返します。
- `ClientExchange`：クライアント側ハンドシェイク。`first`、`final_message`、`verify_server_final`。
- `md5_password`：旧版 PostgreSQL の `md5(md5(password || user) || salt)` 応答を生成します。

### 論理レプリケーション

- `ReplMsg`：`CopyBoth` ストリーム上の `XLogData`（`'w'`）、`PrimaryKeepalive`（`'k'`）、`StandbyStatusUpdate`（`'r'`）、`HotStandbyFeedback`（`'h'`）です。エンコード時には外側の `CopyData` タグが省略され、`parse` も同様のペイロードを受け付けます。
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`、および v2 のストリーミングトランザクション、v3 の `BeginPrepare ('b')`/2段階コミット、v4 で拡張された `StreamAbort` です。`Prepare` と `StreamPrepare` は同じレイアウトを共有し、いずれも `flag` で始まります。v2 以降、ストリーミングトランザクションは `Message`/`Type`/`Relation` タグバイトの直後に `xid` を配置し、`parse_in_stream` を提供します。
- `PgOutputVersion`：`V1` から `V4` まで。`StreamAbort` は v2/v3 では `xid` と `subxid` のみを運び、v4 では `abort_lsn` と `abort_time` が追加されます。エンコードとデコードはバージョンに応じて厳密にレイアウトを選択します。
- `TupleData`、`TupleValue`、`OldTuple`：4種類の列値タイプ `'n'`、`'u'`、`'t'`、`'b'` のフレームバイトをゼロコピーで借用します。
- `PgLsn`：`X/YYYYYYYY` の16進数表示と解析を行います。`PG_EPOCH_UNIX_MICRO` と `PG_EPOCH_UNIX_DAY` は、2000-01-01 エポックからのオフセットを提供します。
