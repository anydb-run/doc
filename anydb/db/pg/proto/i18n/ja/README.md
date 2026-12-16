# anydb_pg_proto

PostgreSQL v3ワイヤプロトコルの純Rustコーデック: フロントエンドおよびバックエンドメッセージ、双方向SCRAM-SHA-256ハンドシェイク、`anydb_base::Datum`と相互運用可能なテキスト形式とバイナリ形式、および論理レプリケーション用の`CopyBoth`および`pgoutput` v1–v4コーデック。

非同期ランタイムへの依存がなく、ソケットの所有権も必要ない。メッセージは受信バイトを直接借用し、エンコードは呼び出し側が実装した`WireBuf`に書き込む。ネットワーク層はプールの送信バッファに直接書き込み、4バイトの長さをその場で後書きできる。フレームングと結合はネットワーク層が担当し、本クレートはフレームごとのバイト数とパラメータ数の検証のみを行う。

拡張クエリにおいて、`Parse`のパラメータOID、`Bind`のパラメータ値、およびフォーマットコードは、一般的なサイズ（8パラメータ、2フォーマットコード）までインラインで格納される。これらのリストに対してはメッセージごとのヒープアロケーションは行われない。インライン容量を超えた場合のみ、ヒープアロケーションが発生する。

スタートアップフェーズはv3.0からv3.2をサポートしている。`CancelRequest`と`BackendKeyData`のキー長はワイヤ上の長さから解析され、v3.2では4〜256バイトのキーを扱える。`PG19_PARAMETER_STATUS`は、PG 19のスタートアップ完了後にサーバが報告すべき標準パラメータを列挙する。

## 使い方

### メッセージとフレーム

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // スタートアップパラメータはビルダーから借用される。エンコード完了まで生存を維持しなければならない
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // QueryとSyncは隣接する2つのメッセージであり、パーサーは同じバイトスライスから順番に抽出する
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 拡張整数は固定のOIDとビッグエンディアンバイナリ形式を使用する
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

完全な例は `examples/wire_round_trip.rs` を参照してください。

デコード結果は入力バイトから借用するため、次のパースの前に前回のメッセージをドロップする必要があります。

### 認証

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 本番環境では、verifier は pg_authid から取得されます
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 固定の nonce にすることで再現性を保てます。サーバーでは ServerExchange::random に切り替えることもできます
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

完全な例は `examples/scram_handshake.rs` を参照してください。

## API

### スタートアップとフロントエンド

- `FeStartupPacket`: `StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`; `CancelRequest` の `secret` は 4〜256 バイトの長さ制限を持つ借用スライスです。スタートアップパラメータは `user`、`database`、`options`、`application_name` アクセサを公開します。
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`: プロトコルバージョン番号; `SslRequest { direct }` は最初のバイトが TLS ClientHello である直接 TLS 接続を指定するフラグです。
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`: PG 19 のスタートアップネゴシエーションパラメータ。
- `StartupParamBuilder`: `name\0value` パラメータペアを連結します; `StartupParam` はそのバイト反復子から借用します。
- `FeMessage`: `Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`。
- `AuthKind`: 共有 `p` マーカーをプレーン/MD5 パスワードとして解析するか、SASL レスポンスとして解析するかを選択します。

### バックエンド

- `BeMessage`: `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail` のすべて。
- `ErrorResponse`: 完全な `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 各フィールド。
- `SqlState`: 5バイトの SQLSTATE。一般的な条件はアソシエイト定数として利用可能。トランザクションタイムアウト `25P04`、アイドルイントランザクションタイムアウト `25P03`、ロック取得不可 `55P03`、アイドルセッションタイムアウト `57P05`、失敗したトランザクション `25P02`、デッドロック `40P01`、およびアクティブトランザクション内での操作禁止 `25001` を含む。
- `FieldDescription`: カラム名、テーブル OID、属性番号、型 OID、幅、型修飾子、フォーマット。`new_array` は一次元の配列カラムを生成し、要素型に配列 OID が存在しない場合は `None` を返す。

### 符号化と制限

- `WireBuf`: 符号化先インターフェース。`Vec<u8>` が既定の実装。ネットワーク層はプールされた送信バッファに対して実装することで、メッセージをバッファに直接書き込むことができる。
- `MAX_FRAME_LEN`: 1フレームあたりの既定上限 64 MiB。この上限を超える長さ宣言は拒否される。
- `MAX_UNAUTH_FRAME_LEN`: 認証完了前の 1フレームあたり 16 KiB 上限。未認証の接続によるバッファ使用量の増幅を防止する。
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`: パラメータ数、結果カラム数、配列要素数の上限。
- `MAX_SASL_METHOD`: 1回の認証リクエストで告知される SASL メカニズム数の上限。
- `MAX_STARTUP_PACKET_LEN`: スタートアップパケットの最大サイズ。PostgreSQL の 10000 バイトと一致する。

### 型 OID と Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`: スカラー型と配列 OID の統一的なマッピング。`anydb_pg_err::OidMap` および `SqlType` を直接再利用し、重複した配列 OID テーブルを維持しない。`typlen` は固定幅型をカバーし、`cstring` は `-2`、`vector` は可変長。
- `DynamicOidMap`: レプリケーションストリームにおける `Type ('Y')` を基にパブリッシャーから動的 OID を学習する。`i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector` について OID または型名による双方向検索をサポートする。
- `encode_datum_text`、`encode_datum_binary`：整数は `itoa` を、浮動小数点数は `zmij` を経由して出力バッファに直接書き込まれる。
- `encode_datum_typed`：カラム型に基づいて `inet` と `cidr` のテキストプレフィックスおよびバイナリ `is_cidr` フラグを区別し、`timestamptz` のテキストに `+00` オフセットを付加する。
- `DecodeBuf`：テキストおよびバイナリデコーディング。テキスト文字列とバイト文字列は入力から借用するが、`numeric`、エスケープ済み `bytea`、`vector`、およびバイナリ `varbit` は内部バッファから借用する。
- `bool`、すべての整数幅、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr`、`numeric` をカバーする。
- `pg_lsn` は `Uint8` に、`varbit` のテキストは `Text` にデコードされる。いずれも `Datum` に専用バリアントを持たない。
- `timestamp` の `infinity` および多次元配列は `Datum` の表現可能範囲を超えており、`Unsupported` エラーが返される。
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：1次元配列のテキストおよびバイナリ形式で、各要素は宣言された型に従ってエンコードされる。
- `encode_record_binary`、`decode_record_binary`：匿名複合型 `record`（OID 2249）のバイナリフィールドシーケンス。フィールドのペイロードはそれぞれの型に応じてそのまま保持され、`text[]` などの配列のネストも可能。
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` 配列（OID 2287）のバイナリラウンドトリップ。配列ヘッダと各要素の長さは固定サイズ構造体で統一的にパースされる。
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：大端 `I32`/`U32` を使用した `zerocopy` 固定サイズ構造体。配列および複合レコードのプレフィックスは、もはやバイトオフセットによる手動スライスでは扱われない。
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record`、`unknown` の標準 OID 定数。`unknown` パラメータはテキスト形式・バイナリ形式のいずれにおいてもテキストとしてバインドされる。

### SCRAM と MD5

- `ServerSecret`：`SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` のパース、生成、および出力。
- クライアントとサーバの両方で、PBKDF2 実行前にパスワードへ SASLprep（RFC 4013）を適用する。正規化が不可能な場合は生バイトにフォールバックし、PostgreSQL との挙動に合わせる。
- `ServerExchange`：3ステップのサーバ側ハンドシェイク。`client_first` は `server-first-message` を返し、`client_final` はプルーフを検証して `server-final-message` を返す。
- `ClientExchange`：クライアント側ハンドシェイク。`first`、`final_message`、`verify_server_final`。
- `md5_password`: 従来の PostgreSQL の `md5(md5(password || user) || salt)` 応答を生成する。

### 論理レプリケーション

- `ReplMsg`: `CopyBoth` ストリーム上の `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`)、および `HotStandbyFeedback` (`'h'`)。エンコードでは外側の `CopyData` マーカーを省略し、`parse` も同様にペイロードを受理する。
- `PgOutputMsg`: `Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`、および v2 ストリーミングトランザクション、v3 `BeginPrepare ('b')` / 二段階コミット、v4 拡張 `StreamAbort`。`Prepare` と `StreamPrepare` は同一レイアウトを共有し、どちらも `flag` で始まる。v2 以降では、ストリーミングトランザクションは `Message`/`Type`/`Relation` マーカーバイトの直後に `xid` を配置し、`parse_in_stream` が提供される。
- `PgOutputVersion`: `V1` から `V4` まで。v2/v3 では `StreamAbort` が `xid` と `subxid` のみを保持し、v4 では `abort_lsn` と `abort_time` が追加される。エンコードおよびデコードはバージョンごとにレイアウトを厳密に選択する。
- `TupleData`、`TupleValue`、`OldTuple`: 4 種類の列値タイプ `'n'`、`'u'`、`'t'`、`'b'` に対するフレームバイトのゼロコピー借用。
- `PgLsn`: `X/YYYYYYYY` の 16 進表示およびパース。`PG_EPOCH_UNIX_MICRO` と `PG_EPOCH_UNIX_DAY` が 2000-01-01 を基準としたオフセットを提供する。
