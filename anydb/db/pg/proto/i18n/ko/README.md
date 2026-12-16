# anydb_pg_proto

PostgreSQL v3 와이어 프로토콜용 순수 Rust 코덱: 프론트엔드 및 백엔드 메시지, 양방향 SCRAM-SHA-256 핸드셰이크, `anydb_base::Datum`와 상호작용하는 텍스트 및 바이너리 형식, 로직 복제용 `CopyBoth` 및 `pgoutput` v1–v4 코덱을 제공합니다.

비동기 런타임 의존성 없음, 소켓 소유권 없음. 메시지는 수신된 바이트를 직접 빌로우하며, 인코딩은 호출자가 구현한 `WireBuf`에 기록됩니다. 네트워크 계층은 풀된 전송 버퍼에 직접 작성하고 4바이트 길이를 제자리로 백필할 수 있습니다. 프레임화 및 병합은 네트워크 계층에서 처리하며, 이 크레이트는 프레임별 바이트 수와 파라미터 수만 검증합니다.

확장 쿼리의 경우, `Parse` 파라미터 OID, `Bind` 파라미터 값, 형식 코드는 일반 크기(8개 파라미터, 2개 형식 코드)까지 인라인으로 저장되며, 이러한 목록에 대해 메시지당 힙 할당은 이루어지지 않습니다. 힙 할당은 인라인 용량을 초과할 때만 발생합니다.

시작 단계는 v3.0에서 v3.2까지 지원하며, `CancelRequest` 및 `BackendKeyData`의 키 길이는 와이어 길이에서 파싱되고 v3.2는 4~256바이트 키를 담을 수 있습니다. `PG19_PARAMETER_STATUS`는 PG 19 시작이 완료된 후 서버가 보고해야 하는 표준 파라미터를 나열합니다.

## 사용법

### 메시지와 프레임

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // 시작 파라미터는 빌더에서 빌로우하며, 인코딩 완료까지 생존해야 합니다
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query와 Sync는 두 개의 인접 메시지이며, 파서는 동일한 바이트 슬라이스에서 순차적으로 추출합니다
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 확장 정수는 고정 OID와 빅엔디언 바이너리 형식을 사용합니다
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

완전한 예제는 `examples/wire_round_trip.rs`를 참조하세요.

해독된 결과는 입력 바이트를 참조하므로, 다음 파싱 전에 이전 메시지를 해제해야 합니다.

### 인증

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 프로덕션 환경에서 검증자는 pg_authid에서 가져옵니다
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 고정된 nonce를 사용하면 재현성이 유지됩니다. 서버는 ServerExchange::random으로 전환할 수 있습니다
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

완전한 예제는 `examples/scram_handshake.rs`를 참조하세요.

## API

### 시작 및 프론트-엔드

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`의 `secret`는 4~256바이트 길이 제한을 갖는 참조 슬라이스입니다. 시작 매개변수는 `user`, `database`, `options`, `application_name` 접근자를 제공합니다.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: 프로토콜 버전 번호; `SslRequest { direct }`는 첫 바이트가 TLS ClientHello인 직접 TLS 연결을 나타냅니다.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 시작 협상 매개변수.
- `StartupParamBuilder`: `name\0value` 매개변수 쌍을 연결합니다; `StartupParam`은 바이트 반복기를 참조합니다.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: 공유 `p` 마커가 평문/MD5 비밀번호로 파싱될지 SASL 응답으로 파싱될지를 선택합니다.

### 백-엔드

- `BeMessage`: `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` 모든 메시지 유형 지원.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 필드 전체 지원.
- `SqlState`: 5바이트 SQLSTATE; 일반적인 조건은 연관 상수로 제공; 트랜잭션 시간 초과 `25P04`, 트랜잭션 대기 시간 초과 `25P03`, 잠금 대기 불가 `55P03`, 대기 세션 시간 초과 `57P05`, 실패한 트랜잭션 `25P02`, 데드락 `40P01`, 활성 트랜잭션에서 허용되지 않는 작업 `25001` 포함.
- `FieldDescription`: 열 이름, 테이블 OID, 속성 번호, 타입 OID, 너비, 타입 수정자, 형식; `new_array`는 1차원 배열 열을 생성하며, 요소 타입에 배열 OID가 없는 경우 `None`을 반환.

### 인코딩 및 제한

- `WireBuf`: 인코딩 대상 인터페이스; `Vec<u8>`이 기본 구현; 네트워크 레이어가 풀된 전송 버퍼를 위해 이를 구현하여 메시지를 버퍼에 직접 기록할 수 있음.
- `MAX_FRAME_LEN`: 프레임당 기본 한계 64 MiB; 이 한계를 초과하는 선언 길이는 거부됨.
- `MAX_UNAUTH_FRAME_LEN`: 인증 완료 전 프레임당 한계 16 KiB; 미인증 연결이 버퍼 사용량을 증폭시키는 것을 방지.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: 매개변수 수, 결과 열 수, 배열 요소 수의 상한.
- `MAX_SASL_METHOD`: 단일 인증 요청에서 광고하는 SASL 메커니즘 수의 상한.
- `MAX_STARTUP_PACKET_LEN`: 최대 시작 패킷 크기, PostgreSQL의 10000바이트와 동일.

### 타입 OID 및 Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: 스크ALAR와 배열 OID 간 통일된 매핑으로, 중복된 배열 OID 테이블을 유지하지 않고 `anydb_pg_err::OidMap`과 `SqlType`을 직접 재사용; `typlen`은 고정 폭 타입을 커버하며, `cstring`은 `-2`, `vector`은 가변 길이.
- `DynamicOidMap`: 복제 스트림의 `Type ('Y')` 기반으로 퍼블리셔로부터 동적 OID를 학습; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`에 대해 OID 또는 타입 이름으로 양방향 조회 지원.
- `encode_datum_text`, `encode_datum_binary`: 정수는 `itoa`, 부동소수는 `zmij`을 통해 출력 버퍼에 직접 쓰입니다.
- `encode_datum_typed`: 열 타입을 기준으로 `inet`과 `cidr`의 텍스트 접두어 및 바이너리 `is_cidr` 플래그를 구분하며, `timestamptz` 텍스트에 `+00` 오프셋을 붙입니다.
- `DecodeBuf`: 텍스트 및 바이너리 디코딩; 텍스트와 바이트 문자열은 입력에서 borrow를 하고, `numeric`, 이스케이프된 `bytea`, `vector`, 바이너리 `varbit`는 내부 버퍼에서 borrow를 합니다.
- `bool`, 모든 정수 비트 폭, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, `numeric`을 모두 다룹니다.
- `pg_lsn`은 `Uint8`으로, `varbit` 텍스트는 `Text`로 디코딩되며, 둘 다 `Datum`에 전용 variant가 없습니다.
- `timestamp`의 `infinity`와 다차원 배열은 `Datum`의 표현 가능 범위를 초과하므로 `Unsupported` 오류가 반환됩니다.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: 1차원 배열의 텍스트 및 바이너리 형식으로, 각 요소를 해당 선언 타입에 맞게 인코딩합니다.
- `encode_record_binary`, `decode_record_binary`: 익명 복합 `record`(OID 2249)의 바이너리 필드 시퀀스; 필드 페이로드는 각 자체 타입을 그대로 유지하며, `text[]`과 같은 배열도 중첩될 수 있습니다.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` 배열(OID 2287)의 바이너리 라운드트립; 배열 헤더와 각 요소 길이를 고정 크기 구조체를 통해 일괄 파싱합니다.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: 큰-엔디안 `I32`/`U32`를 사용하는 `zerocopy` 고정 크기 구조체; 배열 및 복합 레코드 접두어를 더 이상 바이트 오프셋으로 수동 슬라이싱하지 않습니다.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, `unknown`에 대한 표준 OID 상수; `unknown` 파라미터는 텍스트와 바이너리 형식 모두에서 텍스트로 바인딩됩니다.

### SCRAM 및 MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`를 파싱, 생성, 출력합니다.
- 클라이언트와 서버 모두 PBKDF2 적용 전에 비밀번호에 SASLprep(RFC 4013)를 적용하며, 정규화가 불가능하면 PostgreSQL과 동일하게 원본 바이트로 폴백합니다.
- `ServerExchange`: 3단계 서버 측 핸드셰이크; `client_first`가 `server-first-message`를 반환하고, `client_final`이 proof를 검증한 뒤 `server-final-message`를 반환합니다.
- `ClientExchange`: 클라이언트 측 핸드셰이크; `first`, `final_message`, `verify_server_final`.
- `md5_password`: 기존 PostgreSQL의 `md5(md5(password || user) || salt)` 응답을 생성합니다.

### 로직 리플리케이션

- `ReplMsg`: `CopyBoth` 스트림에서 `XLogData`(`'w'`), `PrimaryKeepalive`(`'k'`), `StandbyStatusUpdate`(`'r'`), `HotStandbyFeedback`(`'h'`)를 처리합니다; 인코딩 시 외곽 `CopyData` 마커를 생략하며, `parse` 역시 페이로드를 그대로 수신합니다.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` 외에 v2 스트리밍 트랜잭션, v3 `BeginPrepare ('b')`/이중 단계, v4 확장 `StreamAbort`를 포함합니다; `Prepare`와 `StreamPrepare`는 동일한 레이아웃을 공유하며, 둘 다 `flag`로 시작합니다. v2부터 스트리밍 트랜잭션은 `Message`/`Type`/`Relation` 마커 바이트 바로 뒤에 `xid`를 배치하며, `parse_in_stream`이 제공됩니다.
- `PgOutputVersion`: `V1`부터 `V4`까지; `StreamAbort`는 v2/v3에서 `xid`와 `subxid`만 포함하며, v4에서는 `abort_lsn`과 `abort_time`이 추가됩니다; 인코딩 및 디코딩은 버전별로 레이아웃을 엄격히 선택합니다.
- `TupleData`, `TupleValue`, `OldTuple`: 네 가지 컬럼 값 타입 `'n'`, `'u'`, `'t'`, `'b'`에 대해 프레임 바이트를 제로-카피 방식으로 참조합니다.
- `PgLsn`: `X/YYYYYYYY`의 16진수 표시 및 파싱; `PG_EPOCH_UNIX_MICRO`와 `PG_EPOCH_UNIX_DAY`는 2000-01-01 에폭으로부터의 오프셋을 제공합니다.
