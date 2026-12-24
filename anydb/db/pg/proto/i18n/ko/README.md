# anydb_pg_proto

순수 Rust로 구현된 PostgreSQL v3 와이어 프로토콜 코덱: 프론트엔드/백엔드 메시지, 양방향 SCRAM-SHA-256 핸드셰이크, `anydb_base::Datum`과의 상호 연동이 가능한 텍스트 및 바이너리 형식, 그리고 논리적 복제에 사용되는 `CopyBoth` 및 `pgoutput` v1–v4 코덱을 지원한다.

비동기 런타임 의존성이 없으며 소켓의 소유권을 보유하지 않는다. 메시지는 수신된 바이트를 직접 빌로우하고, 인코딩은 호출자가 구현한 `WireBuf`에 기록한다. 네트워크 계층은 이를 풀링된 전송 버퍼에 직접 기록하고 제자리에 4바이트 길이 필드를 되새길 수 있다. 프레임화와 병합은 네트워크 계층에서 처리하며, 본 crate는 각 프레임의 바이트 수와 파라미터 수만 검증한다.

확장 쿼리의 경우, `Parse`의 파라미터 OID, `Bind`의 파라미터 값 및 포맷 코드는 일반적인 크기에 맞춰 인라인으로 저장한다(파라미터 8개, 포맷 코드 2개). 이러한 리스트는 메시지마다 힙 할당을 하지 않으며, 인라인 용량을 초과할 때만 힙 할당이 발생한다.

시작 단계는 v3.0부터 v3.2까지 지원한다: `CancelRequest`와 `BackendKeyData`의 키 길이는 와이어의 길이 필드에서 파싱하여 결정되며, v3.2는 4~256바이트 키를 지원한다. `PG19_PARAMETER_STATUS`에는 PG 19 시작 완료 후 서버가 보고해야 하는 표준 파라미터가 나열되어 있다.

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
  // 시작 파라미터는 빌더에서 빌로우되며, 인코딩이 완료되기 전까지 생존을 유지해야 한다
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query와 Sync는 인접한 두 메시지이다; 파서는 동일한 바이트 슬라이스에서 순차적으로 추출한다
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 확장 정수는 고정 OID와 빅엔디안 바이너리 포맷을 사용한다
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

`examples/wire_round_trip.rs`를 참조하여 전체 예제를 확인하세요.

디코딩 결과는 입력 바이트에서 빌로우되므로, 다음 파싱 전에는 이전 메시지를 반드시 버려야 한다.

### 인증

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 프로덕션 환경에서 검증기는 pg_authid에서 가져온다
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 고정 nonce는 재현성을 보장한다; 서버는 ServerExchange::random으로 전환할 수 있다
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

`examples/scram_handshake.rs`를 참조하여 전체 예제를 확인하세요.

## API

### 시작 및 프론트-엔드

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`의 `secret`는 빌로우된 슬라이스로, 길이는 4~256바이트로 제한된다. 시작 파라미터는 `user`, `database`, `options`, `application_name` 접근자를 노출한다.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: 프로토콜 버전 번호; `SslRequest { direct }`는 직접 TLS 연결을 표시하며, 첫 바이트가 TLS ClientHello이다.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 시작 협상 매개변수.
- `StartupParamBuilder`: `name\0value` 파라미터 쌍을 연결; `StartupParam`은 그 바이트 이터레이터를 빌로우한다.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: 공유 `p` 마커를 평문/MD5 비밀번호로 파싱할지 SASL 응답으로 파싱할지 결정한다.

### 백-엔드

- `BeMessage`: 모든 `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`을 포함한다.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 필드를 포함한다.
- `SqlState`: 5바이트 SQLSTATE; 일반적인 조건은 associated constant 형태로 제공되며, 트랜잭션 타임아웃 `25P04`, 유휴 트랜잭션 타임아웃 `25P03`, 잠금 이용 불가 `55P03`, 유휴 세션 타임아웃 `57P05`, 트랜잭션 실패 `25P02`, 데드록 `40P01`, 활성 트랜잭션에서 허용되지 않는 작업 `25001`을 포함한다.
- `FieldDescription`: 컬럼 이름, 테이블 OID, 속성 번호, 타입 OID, 너비, 타입 수정자, 포맷; `new_array`는 1차원 배열 컬럼을 생성하며, 요소 타입에 배열 OID가 없는 경우 `None`을 반환한다.

### 인코딩 및 제한

- `WireBuf`: 인코딩 대상 인터페이스; `Vec<u8>`이 기본 구현; 네트워크 계층은 풀링된 전송 버퍼를 위해 이 인터페이스를 구현하여 메시지를 버퍼에 직접 기록할 수 있다.
- `MAX_FRAME_LEN`: 프레임당 기본 한도 64 MiB; 선언된 길이가 이 한도를 초과하면 거부된다.
- `MAX_UNAUTH_FRAME_LEN`: 인증 완료 전 프레임당 한도 16 KiB, 미인증 연결의 버퍼 사용 증폭을 방지한다.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: 파라미터 수, 결과 컬럼 수, 배열 요소 수의 상한.
- `MAX_SASL_METHOD`: 단일 인증 요청에서 공지되는 SASL 메커니즘 수의 상한.
- `MAX_STARTUP_PACKET_LEN`: 시작 패킷 최대 크기, PostgreSQL의 10000바이트와 동일.

### 타입 OID 및 Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: 스칼라와 배열 OID 간 통합 매핑, `anydb_pg_err::OidMap`과 `SqlType`을 직접 재사용하여 중복된 배열 OID 테이블을 별도로 관리할 필요가 없음; `typlen`은 고정 길이 타입을 커버하고, `cstring`은 `-2`, `vector`는 가변 길이다.
- `DynamicOidMap`: 복제 스트림의 `Type ('Y')`에 기반하여 게시자로부터 동적 OID를 학습합니다. `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` 및 `vector`에 대해 OID 또는 유형 이름 기준 양방향 조회를 지원합니다.
- `encode_datum_text`, `encode_datum_binary`: 정수는 `itoa`를 통해, 부동 소수점은 `zmij`를 통해 출력 버퍼에 직접 기록합니다.
- `encode_datum_typed`: 열 유형에 따라 `inet`과 `cidr`의 텍스트 접두사 및 바이너리 `is_cidr` 플래그를 구분합니다. `timestamptz` 텍스트에는 `+00` 오프셋을 추가합니다.
- `DecodeBuf`: 텍스트 및 바이너리 디코딩을 수행합니다. 텍스트와 바이트열은 입력에서 빌려오며, `numeric`, 이스케이프된 `bytea`, `vector` 및 바이너리 `varbit`은 내부 버퍼에서 빌려옵니다.
- `bool`, 모든 정수 폭, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` 및 `numeric`을 지원합니다.
- `pg_lsn`은 `Uint8`으로 디코딩되고, `varbit` 텍스트는 `Text`로 디코딩됩니다. 두 유형 모두 `Datum`에 전용 변형이 없습니다.
- `timestamp`의 `infinity` 및 다차원 배열은 `Datum`의 표현 가능 범위를 초과하므로 `Unsupported` 오류를 반환합니다.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: 1차원 배열의 텍스트 및 바이너리 형식으로, 각 요소가 선언된 유형에 따라 순차적으로 인코딩합니다.
- `encode_record_binary`, `decode_record_binary`: 익명 복합 유형 `record`(OID 2249)의 바이너리 필드 시퀀스입니다. 각 필드 페이로드는 해당 유형 그대로 유지되며, `text[]`와 같은 배열은 중첩될 수 있습니다.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` 배열(OID 2287)의 바이너리 왕복 처리입니다. 배열 헤더와 각 요소의 길이는 고정 크기 구조체를 통해 일괄 파싱됩니다.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: 빅 엔디안 `I32`/`U32`를 사용하는 `zerocopy` 고정 크기 구조체입니다. 배열 및 복합 레코드의 접두사는 더 이상 바이트 오프셋으로 수동 슬라이싱하지 않습니다.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` 및 `unknown`의 표준 OID 상수입니다. `unknown` 매개변수는 텍스트 및 바이너리 형식 모두에서 텍스트로 바인딩됩니다.

### SCRAM 및 MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`를 파싱, 생성 및 출력합니다.
- 클라이언트와 서버 모두 PBKDF2 실행 전에 비밀번호에 SASLprep(RFC 4013) 정규화를 적용합니다. 정규화가 불가능한 경우 원본 바이트로 폴백하며, 이는 PostgreSQL 동작과 일치합니다.
- `ServerExchange`: 3단계 서버 핸드셰이크. `client_first`는 `server-first-message`를 반환하고, `client_final`은 증빙을 검증하여 `server-final-message`를 반환합니다.
- `ClientExchange`: 클라이언트 측 핸드셰이크; `first`, `final_message`, `verify_server_final`.
- `md5_password`: 구버전 PostgreSQL의 `md5(md5(password || user) || salt)` 응답을 생성합니다.

### 로직 리플리케이션

- `ReplMsg`: `CopyBoth` 스트림의 `XLogData`(`'w'`), `PrimaryKeepalive`(`'k'`), `StandbyStatusUpdate`(`'r'`), `HotStandbyFeedback`(`'h'`). 인코딩 시 외층 `CopyData` 마커를 생략하며, `parse`도 동일한 페이로드를 수용합니다.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` 및 v2 스트리밍 트랜잭션, v3 `BeginPrepare ('b')`/2단계 커밋, v4 확장 `StreamAbort`. `Prepare`와 `StreamPrepare`는 동일한 레이아웃을 공유하며 모두 `flag`로 시작합니다. v2부터 스트리밍 트랜잭션은 `Message`/`Type`/`Relation` 마커 바이트 직후에 `xid`를 배치하고, `parse_in_stream`을 제공합니다.
- `PgOutputVersion`: `V1`~`V4`. `StreamAbort`는 v2/v3에서 `xid`와 `subxid`만 포함하며, v4에서는 `abort_lsn`과 `abort_time`을 추가합니다. 인코딩과 디코딩은 버전에 따라 레이아웃을 엄격하게 선택합니다.
- `TupleData`, `TupleValue`, `OldTuple`: 네 가지 열 값 타입 `'n'`, `'u'`, `'t'`, `'b'`의 프레임 바이트를 제로 코피 방식으로 차용한다.
- `PgLsn`: `X/YYYYYYYY`의 16진수 표시 및 파싱; `PG_EPOCH_UNIX_MICRO`와 `PG_EPOCH_UNIX_DAY`는 2000-01-01 에포크 기준 상대 오프셋을 제공한다.
