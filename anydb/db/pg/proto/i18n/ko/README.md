# anydb_pg_proto

PostgreSQL v3 와이어 프로토콜을 위한 순수 Rust 인코더/디코더: 프런트엔드/백엔드 메시지, SCRAM-SHA-256 양방향 핸드셰이크, `anydb_base::Datum` 연동을 위한 텍스트 및 바이너리 형식, 그리고 로직 복제에 필요한 `CopyBoth` 및 `pgoutput` v1–v4 인코딩/디코딩을 지원합니다.

비동기 런타임에 의존하지 않으며 소켓을 보유하지 않습니다. 메시지는 수신된 바이트를 직접 참조합니다. 인코딩은 호출자가 구현한 `WireBuf`에 기록하며, 네트워크 계층은 풀링된 전송 버퍼에 직접 쓰고 제자리에서 4바이트 길이를 채울 수 있습니다. 분할 및 패킷 결합은 네트워크 계층에서 처리하며, 이 크레이트는 단일 프레임의 바이트 수와 파라미터 수만 검증합니다.

확장 쿼리의 `Parse` 파라미터 OID, `Bind` 파라미터 값 및 형식 코드는 일반적인 규모 내에서 직접 인라인으로 저장합니다(파라미터 8개, 형식 코드 2개). 각 메시지는 이러한 목록을 위해 별도의 힙 메모리를 할당하지 않으며, 인라인 용량을 초과할 때에만 힙으로 전환합니다.

초기화 단계에서 v3.0부터 v3.2까지 지원합니다. `CancelRequest`와 `BackendKeyData`의 키 길이는 실제 연결 길이에 따라 파싱하며, v3.2는 4~256바이트 키를 포함할 수 있습니다. `PG19_PARAMETER_STATUS`는 PG 19 초기화가 완료된 후 반환해야 하는 표준 파라미터를 제공합니다.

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
  // 초기화 파라미터는 빌더를 참조하므로 인코딩이 완료될 때까지 살아있어야 합니다
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // 쿼리와 Sync는 인접한 두 메시지로, 파서는 동일한 바이트 구간에서 순차적으로 읽어옵니다
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // 확장 정수는 고정 OID와 빅엔디안 바이너리 형식을 사용합니다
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

전체 예시는 `examples/wire_round_trip.rs`를 참조하세요.

디코딩 결과는 입력 바이트를 참조하므로 다음 파싱 전에 이전 메시지를 버려야 합니다.

### 인증

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // 실제 배포 시 verifier는 pg_authid에서 가져옵니다
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 고정 nonce는 재현을 용이하게 합니다. 서버는 ServerExchange::random으로 대체할 수 있습니다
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

전체 예시는 `examples/scram_handshake.rs`를 참조하세요.

## 인터페이스

### 초기화 및 프런트엔드

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`를 포함합니다. `CancelRequest`의 `secret`은 참조 슬라이스이며 길이는 4~256바이트로 제한됩니다. 초기화 파라미터는 `user`, `database`, `options`, `application_name` 접근자를 제공합니다.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: 프로토콜 버전 번호입니다. `SslRequest { direct }`는 첫 바이트부터 TLS ClientHello가 오는 직접 TLS 연결을 나타냅니다.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 초기화 협상 파라미터입니다.
- `StartupParamBuilder`: `name\0value` 파라미터 쌍을 연결합니다. `StartupParam`은 해당 바이트를 참조하여 반복합니다.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`를 포함합니다.
- `AuthKind`: 공유 `p` 플래그를 평문/MD5 비밀번호 또는 SASL 응답으로 파싱할지 선택합니다.

### 백엔드

- `BeMessage`: 모든 `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`을 포함합니다.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` 필드를 모두 포함합니다.
- `SqlState`: 5바이트 SQLSTATE이며, 자주 사용되는 조건은 연관 상수로 제공합니다. 트랜잭션 타임아웃 `25P04`, 유휴 트랜잭션 타임아웃 `25P03`, 잠금 사용 불가 `55P03`, 유휴 세션 타임아웃 `57P05`, 실패한 트랜잭션 `25P02`, 데드락 `40P01`, 활성 트랜잭션 내 작업 비활성화 `25001`이 포함됩니다.
- `FieldDescription`: 열 이름, 테이블 OID, 속성 번호, 타입 OID, 길이, 타입 수식자 및 형식을 포함합니다. `new_array`는 1차원 배열 열을 생성하며, 요소 타입에 배열 OID가 없는 경우 `None`을 반환합니다.

### 인코딩 및 제한

- `WireBuf`: 인코딩 대상 인터페이스로, `Vec<u8>`가 기본 구현입니다. 네트워크 계층은 풀링된 전송 버퍼에 대해 이 인터페이스를 구현하여 메시지를 전송 버퍼에 직접 쓸 수 있습니다.
- `MAX_FRAME_LEN`: 기본 단일 프레임 상한은 64 MiB이며, 선언된 길이가 이 상한을 초과하면 거부됩니다.
- `MAX_UNAUTH_FRAME_LEN`: 인증 완료 전 단일 프레임 상한은 16 KiB로, 인증되지 않은 연결이 버퍼를 과도하게 확장하는 것을 방지합니다.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: 파라미터, 결과 열 및 배열 요소 수의 상한입니다.
- `MAX_SASL_METHOD`: 단일 인증 요청에서 통보할 수 있는 SASL 메커니즘의 최대 개수입니다.
- `MAX_STARTUP_PACKET_LEN`: 시작 패킷 최대 길이를 지정하며, PostgreSQL의 10000바이트와 일치합니다.

### 유형 OID 및 Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: 스칼라 OID와 배열 OID를 통일된 매핑으로 관리하며, `anydb_pg_err::OidMap`과 `SqlType`을 직접 재사용하여 중복된 배열 OID 테이블을 유지하지 않습니다. `typlen`은 고정 길이 유형을 덮어쓰고, `cstring`은 `-2`, `vector`는 가변 길이입니다.
- `DynamicOidMap`: 복제 스트림의 `Type ('Y')` 메시지를 통해 게시 측의 동적 OID를 학습하며, OID 또는 유형 이름으로 `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` 및 `vector`를 양방향으로 조회합니다.
- `encode_datum_text`, `encode_datum_binary`: 정수는 `itoa`, 부동 소수점은 `zmij`을 사용하여 출력 버퍼에 직접 기록합니다.
- `encode_datum_typed`: 열 유형에 따라 `inet`과 `cidr`의 텍스트 접두사 및 바이너리 `is_cidr` 플래그를 구분합니다. `timestamptz` 텍스트에는 `+00` 오프셋을 추가합니다.
- `DecodeBuf`: 텍스트 및 바이너리 디코딩을 수행합니다. 텍스트와 바이트열은 입력을 참조하고, `numeric`, 이스케이프 처리된 `bytea`, `vector` 및 바이너리 `varbit`은 내부 버퍼를 참조합니다.
- `bool`, 모든 정수 크기, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` 및 `numeric`을 지원합니다.
- `pg_lsn`은 `Uint8`으로 디코딩되고, `varbit` 텍스트는 `Text`로 디코딩됩니다. 이 둘은 `Datum`에 독립적인 변형이 없습니다.
- `timestamp`의 `infinity`와 다차원 배열은 `Datum` 표현 범위에 포함되지 않으므로 `Unsupported` 오류를 반환합니다.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: 1차원 배열의 텍스트 및 바이너리 형식으로, 각 요소를 선언된 유형에 따라 순차적으로 인코딩합니다.
- `encode_record_binary`, `decode_record_binary`: 익명 복합 `record`(OID 2249)의 바이너리 필드 시퀀스로, 필드 페이로드는 각 유형에 따라 원본 그대로 유지하며 `text[]` 등 배열을 중첩할 수 있습니다.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` 배열(OID 2287)의 바이너리 왕복 처리로, 배열 헤더와 각 요소 길이는 고정 길이 구조로 통일하여 파싱합니다.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` 고정 길이 구조로, 빅엔디언 `I32`/`U32`를 사용합니다. 배열 및 복합 레코드의 접두사는 더 이상 수동으로 바이트 오프셋을 계산하여 슬라이스하지 않습니다.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` 및 `unknown`의 표준 OID 상수입니다. `unknown` 매개변수는 텍스트 및 바이너리 형식 모두에서 텍스트로 바인딩됩니다.

### SCRAM 및 MD5

- `ServerSecret`: `SCRAM-SHA-256$<반복 횟수>:<염>$<StoredKey>:<ServerKey>`를 파싱, 생성 및 출력합니다.
- 클라이언트와 서버는 PBKDF2 적용 전에 비밀번호에 SASLprep(RFC 4013)을 적용합니다. 정규화가 불가능할 경우 원본 바이트로 되돌리며, 이는 PostgreSQL과 일치합니다.
- `ServerExchange`: 서버 3단계 핸드셰이크입니다. `client_first`는 `server-first-message`를 반환하고, `client_final`은 증명을 검증한 후 `server-final-message`를 반환합니다.
- `ClientExchange`: 클라이언트 핸드셰이크입니다. `first`, `final_message`, `verify_server_final`을 포함합니다.
- `md5_password`: PostgreSQL의 기존 방식인 `md5(md5(password || user) || salt)` 응답을 생성합니다.

### 논리 복제

- `ReplMsg`: `CopyBoth` 스트림의 `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) 및 `HotStandbyFeedback` (`'h'`)입니다. 인코딩 시 외부 `CopyData` 마커를 포함하지 않으며, `parse` 역시 해당 페이로드를 받습니다.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` 및 v2 스트림 트랜잭션, v3 `BeginPrepare ('b')`/2단계 커밋, v4 확장 `StreamAbort`을 포함합니다. `Prepare`와 `StreamPrepare`는 레이아웃이 동일하며 모두 `flag`로 시작합니다. v2부터 스트림 트랜잭션은 `Message`/`Type`/`Relation` 마커 바이트 바로 다음에 `xid`가 이어지며, `parse_in_stream`을 제공합니다.
- `PgOutputVersion`: `V1`부터 `V4`까지입니다. `StreamAbort`은 v2/v3에서는 `xid`와 `subxid`만 포함하고, v4에서는 `abort_lsn`과 `abort_time`이 추가됩니다. 인코딩 및 디코딩은 버전에 따라 레이아웃을 엄격하게 선택합니다.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` 네 가지 열 값에 대해 제로 카피로 프레임 바이트를 빌림.
- `PgLsn`：`X/YYYYYYYY` 16진수 표시 및 파싱; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY`는 2000-01-01 에포크 오프셋을 제공합니다.
