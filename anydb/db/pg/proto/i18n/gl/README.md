# anydb_pg_proto

Codificador e decodificador do protocolo de liña PostgreSQL v3 implementado integramente en Rust: admite mensaxes de front-end e back-end, o manexo de man SCRAM-SHA-256 bidireccional, formatos de texto e binarios interoperables con `anydb_base::Datum`, así como os codificadores `CopyBoth`

Sen dependencias dun tempo de execución asíncrono, non retén a propiedade do socket. As mensaxes empréstan directamente os bytes recibidos; a codificación escríbese no `WireBuf` implementado polo chamador, e a capa de rede pode escribila directamente nun búfer de envío poxado e rexabecer in situ o campo de lonxitude de catro bytes. O emmarcado e a fusión trátanse na capa de rede; este crate só valida o número de bytes e parámetros de cada marco.

Para a consulta estendida, os OID dos parámetros de `Parse`, os valores e os códigos de formato dos parámetros de `Bind` guárdanse en liña para as dimensións habituais (8 parámetros, 2 códigos de formato); estas listas non requiren asignación en heap por mensaxe. Só se realiza unha asignación en heap cando se supera a capacidade en liña.

A fase de inicio admitir desde v3.0 ata v3.2: a lonxitude da clave de `CancelRequest` e `BackendKeyData` determínase a partir da lonxitude en liña; v3.2 pode acometer claves de 4 a 256 bytes. `PG19_PARAMETER_STATUS` enumera os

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
  // Os parámetros de inicio están prestados do construtor; deben sobrevivir ata a remata da codificación
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync son dúas mensaxes adxacentes; o analizador extraínoas en secuencia da mesma fatía de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Os enteiros estendidos usan un OID fixo e o formato binario big-endian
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

Consulte `examples/wire_round_trip.rs` para ver un exemplo completo.

O resultado decodificado préstase dos bytes de entrada, polo que hai que descartar a mensaxe anterior antes do seguinte análise.

### Autenticación

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En produción, os validadores proven de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fixo garante a reproducibilidade; o servidor pode cambiar a ServerExchange::random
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

Consulte `examples/scram_handshake.rs` para ver un exemplo completo.

## API

### Arranque e Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; o `secret` en `CancelRequest` é unha fatía prestada, con lonxitude limitada entre 4 e 256 bytes. Os parámetros de inicio exponen os accesorios `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: versións do número de protocolo; `SslRequest { direct }` marca unha conexión TLS directa, cuxo primeiro byte é o TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parámetros de negociación de arranque de PG 19.
- `StartupParamBuilder`: une pares de parámetros `name\0value`; `StartupParam` préstase do seu iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determina se a marca `p` compartida se interpreta como contrasinal en texto plano/MD5 ou como resposta SASL.

### Back-End

- `BeMessage`: contén todos os `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: campos completos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; as condicións comúns están dispoñibles como constantes asociadas; inclúe tempo límite de transacción `25P04`, tempo límite de transacción inactiva `25P03`, bloqueo non dispoñible `55P03`, tempo límite de sesión inactiva `57P05`, fallo de transacción `25P02`, encade `40P01`, e operacións prohibidas nunha transacción activa `25001`.
- `FieldDescription`: nome da columna, OID da táboa, número de atributo, OID do tipo, anchura, modificador do tipo e formato; `new_array` xera unha columna de array unidimensional e devolve `None` cando o tipo de elemento non teña un OID de array.

### Codificación e límites

- `WireBuf`: interface obxectivo de codificación; `Vec<u8>` é a implementación predeterminada; a capa de rede pode implementar esta interface para un buffer de envío en piscina, escribindo as mensaxes directamente no buffer.
- `MAX_FRAME_LEN`: límite predeterminado de 64 MiB por cadrillo; as lonxitudes declaradas que superen este límite serán rexeitadas.
- `MAX_UNAUTH_FRAME_LEN`: límite de 16 KiB por cadrillo antes da autenticación completada, para evitar que as conexións non autenticadas amplíen o uso do buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: límites para o número de parámetros, o número de columnas de resultado e o número de elementos dun array.
- `MAX_SASL_METHOD`: límite do número de mecanismos SASL anunciados nunha solicitude de autenticación única.
- `MAX_STARTUP_PACKET_LEN`: tamaño máximo do paquete de arranque, consistente cos 10000 bytes de PostgreSQL.

### OID de tipos e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeo unificado entre OIDs escalares e de array, reutilizando directamente `anydb_pg_err::OidMap` e `SqlType`, sen necesidade de manter unha táboa de OIDs de array duplicada; `typlen` cobre tipos de lonxitude fixa, `cstring` é `-2` e `vector` é de lonxitude variable.
- `DynamicOidMap`: aprende OIDs dinámicos do publicador a partir do `Type ('Y')` no fluxo de replicación; admite procura bidireccional por OID ou nome de tipo para `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: os enteiros escríbense mediante `itoa` e os números con coma flotante mediante `zmij` directamente no buffer de saída.
- `encode_datum_typed`: distingue o prefijo de texto `inet` fronte a `cidr` e o indicador binario `is_cidr` segundo o tipo de columna; engade o desprazamento `+00` ao texto de `timestamptz`.
- `DecodeBuf`: descodificación de texto e binario; o texto e as cadeas de bytes empréstanse da entrada, mentres que `numeric`, `bytea` con escape, `vector` e `varbit` binario empréstanse do buffer interno.
- Cobre `bool`, todas as anchuras de enteiro, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` descodifícase a `Uint8` e `varbit` en texto descodifícase a `Text`; ningún dos dous ten unha variante propia en `Datum`.
- O `infinity` de `timestamp` e os arreglos multidimensionais están fóra do alcance expresable de `Datum`; devolverase un erro de `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos de texto e binario para arreglos unidimensionais, codificando cada elemento segundo o tipo declarado.
- `encode_record_binary`, `decode_record_binary`: secuencia binaria de campos do tipo composto anónimo `record` (OID 2249); a carga de cada campo consérvase intacta segundo o seu tipo, e os arreglos como `text[]` poden anidarse.
- `encode_record_array_binary`, `decode_record_array_binary`: ida e volta binaria do arrexo `_record` (OID 2287); o cabezal do arrexo e a lonxitude de cada elemento párseanse uniformemente mediante estruturas de tamaño fixo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estruturas `zerocopy` de tamaño fixo con `I32`/`U32` en big-endian; os prefijos dos arreglos e rexistros compostos xa non se cortan manualmente mediante desprazamentos de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes OID estándar de `record`, `_record` e `unknown`; o parámetro `unknown` únase a texto tanto no formato de texto como no binario.

### SCRAM e MD5

- `ServerSecret`: analiza, xera e emite `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- O cliente e o servidor aplican ambos a normalización SASLprep (RFC 4013) á contrasinal antes de executar PBKDF2; se non se pode normalizar, revertese aos bytes orixinais, coa mesma conduta que PostgreSQL.
- `ServerExchange`: poñada de mans de tres pasos do lado do servidor; `client_first` devolve `server-first-message` e `client_final` valida a prova e devolve `server-final-message`.
- `ClientExchange`: aperto de mans no lado do cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: xera a resposta `md5(md5(password || user) || salt)` de versións antigas de PostgreSQL.

### Reprodución lóxica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`) no fluxo `CopyBoth`; na codificación omítese a marca externa `CopyData` e `parse` tamén acepta dita carga.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, así como transaccións con fluxo de v2, `BeginPrepare ('b')`/dous fases de v3 e `StreamAbort` ampliado en v4; `Prepare` e `StreamPrepare` comparten o mesmo esquema, ambos comezan por `flag`. Desde v2, as transaccións con fluxo sitúan `xid` inmediatamente despois do byte de marca de `Message`/`Type`/`Relation` e proporcionan `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; `StreamAbort` en v2/v3 só leva `xid` e `subxid`, e v4 engade `abort_lsn` e `abort_time`; a codificación e a descodificación elixen o esquema estritamente segundo a versión.
- `TupleData`, `TupleValue`, `OldTuple`: empréstanse os bytes do fotograma para os catro tipos de valor de columna `'n'`, `'u'`, `'t'` e `'b'` sen copias.
- `PgLsn`: mostra e análise en hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` proporcionan os desprazamentos respecto da era do 2000-01-01.
