# anydb_pg_proto

Codec en Rust puro para o protocolo de transmisión v3 de PostgreSQL: mensaxes de front-end e back-end, acorde SCRAM-SHA-256 bidireccional, formatos en texto e binario interopерables con `anydb_base::Datum`, e codecs `CopyBoth` e `pgoutput` v1–v4 para reprodución lóxica.

Sen dependencia de tempo de execución asíncrono, sen propiedade do socket. As mensaxes prestan directamente os bytes recibidos; a codificación escribe nun `WireBuf` implementado polo chamador, que a capa de rede pode escribir directamente en buffer de envío xestionado e rechea a lonxitude de catro bytes in situ. O marcado e a agrupación son xestionados pola capa de rede; este crate só valida os contaxes de bytes por tramo e os contaxes de parámetros.

Para consultas estendidas, os OIDs de parámetros de `Parse`, os valores de parámetros de `Bind` e os códigos de formato gardáanse en liña ata tamaños comúns (8 parámetros, 2 códigos de formato); non se fai asignación en heap por mensaxe para estas listas. A asignación en heap actívase só cando se supera a capacidade en liña.

A fase de arranque adoe de v3.0 a v3.2: a lonxitude da chave para `CancelRequest` e `BackendKeyData` pársease da lonxitude no cable, e v3.2 pode transportar chaves de 4 a 256 bytes. `PG19_PARAMETER_STATUS` lista os parámetros estándar que un servidor debe informar despois de que se complete o arranque de PG 19.

## Uso

### Mensaxes e Tramos

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Os parámetros de arranque prestanse do construtor; deben manterse vivos ata que a codificación se complete
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync son dúas mensaxes adxacentes; o analisor extráeas secuencialmente do mesmo fragmento de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Os enteiros estendidos usan un OID fixo e formato binario big-endian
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

Consulte `examples/wire_round_trip.rs` para un exemplo completo.

Os resultados decodificados prestan dos bytes de entrada, polo que a mensaxe anterior debe descartarse antes do seguinte análise.

### Autenticación

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En producción, o verificador procede de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fixo mantén as cousas reproducible; os servidores poden cambiar a ServerExchange::random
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

Consulte `examples/scram_handshake.rs` para un exemplo completo.

## API

### Arranque e Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; o `secret` en `CancelRequest` é unha fatía prestada cun límite de lonxitude de 4 a 256 bytes. Os parámetros de arranque expoñen accesorios de `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: números de versión do protocolo; `SslRequest { direct }` marca unha conexión TLS directa na que o primeiro byte é o ClientHello de TLS.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parámetros de negociación de arranque de PG 19.
- `StartupParamBuilder`: concatena pares de parámetros `name\0value`; `StartupParam` presta o seu iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: selecciona se a marca compartida `p` se interpreta como contrasinal simple/MD5 ou como resposta SASL.

### Back-End

- `BeMessage`: todos os `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: campos completos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; as condicións comúns están dispoñibles como constantes asociadas; inclúe a temporización de transacción `25P04`, a temporización de inactividade en transacción `25P03`, o bloqueo non dispoñible `55P03`, a temporización de sesión inactiva `57P05`, a transacción fallida `25P02`, o bloqueo circular `40P01` e a operación non permitida en transacción activa `25001`.
- `FieldDescription`: nome da columna, OID da táboa, número do atributo, OID do tipo, anchura, modificador de tipo e formato; `new_array` xera unha columna de array unidimensional, devolvendo `None` cando o tipo de elemento non teña OID de array.

### Codificación e límites

- `WireBuf`: interface de destino de codificación; `Vec<u8>` é a implementación predeterminada; a capa de rede pode implementalo para buffers de envío en pool para escribir mensaxes directamente no buffer.
- `MAX_FRAME_LEN`: límite predeterminado por marco de 64 MiB; rexéitase unha lonxitude declarada que supere este límite.
- `MAX_UNAUTH_FRAME_LEN`: límite por marco de 16 KiB antes de completar a autenticación, impedindo que as conexións non autenticadas amplifiquen o uso do buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: límites superiores do número de parámetros, do número de columnas de resultado e do número de elementos de array.
- `MAX_SASL_METHOD`: límite superior do número de mecanismos SASL anunciados nunha única solicitude de autenticación.
- `MAX_STARTUP_PACKET_LEN`: tamaño máximo do paquete de inicio, coincide cos 10000 bytes de PostgreSQL.

### OID de tipos e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeo unificado entre OID de escalar e array, reutilizando directamente `anydb_pg_err::OidMap` e `SqlType` sen manter unha táboa duplicada de OID de array; `typlen` cobre tipos de anchura fixa, `cstring` é `-2` e `vector` é de lonxitude variable.
- `DynamicOidMap`: aprende OID dinámicos do publicador en base ao `Type ('Y')` no fluxo de replicación; admite busca bidireccional por OID ou nome de tipo para `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: os enteiros escríbense vía `itoa` e os flutuantes vía `zmij` directamente no búfer de saída.
- `encode_datum_typed`: distingue o prefixo de texto e a bandeira binaria `is_cidr` entre `inet` e `cidr` segundo o tipo de columna; engade un desplazamento `+00` ao texto de `timestamptz`.
- `DecodeBuf`: decodificación en texto e binario; as cadeas de texto e de bytes tómanse por emprazamento da entrada, mentres que `numeric`, `bytea` escapado, `vector` e `varbit` binario tómanse por emprazamento dun búfer interno.
- Cobre `bool`, todas as anchuras de enteiros, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` decódase a `Uint8` e o texto de `varbit` decódase a `Text`; ningunha ten unha variante dedicada en `Datum`.
- O `infinity` para `timestamp` e os arreglos multidimensionais están fóra do rango expresable de `Datum`; devólvese un erro `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos en texto e binario para arreglos unidimensionais, codificando cada elemento segundo o seu tipo declarado.
- `encode_record_binary`, `decode_record_binary`: secuencia de campos binaria para un compósito anónimo `record` (OID 2249); os payloads dos campos consérvanse tal cal segundo os seus respectivos tipos, e arreglos como `text[]` pódense anidar.
- `encode_record_array_binary`, `decode_record_array_binary`: ida e volta binaria para arreglos de `_record` (OID 2287); o cabeceira do arreglo e a lonxitude de cada elemento analizanse uniformemente mediante unha estrutura de tamaño fixo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estruturas de tamaño fixo de `zerocopy` con `I32`/`U32` en big-endian; os prefíxos de arreglo e de compósito xa non se cortan manualmente por offset de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes OID estándar para `record`, `_record` e `unknown`; os parámetros `unknown` asíganse como texto tanto no formato texto como no binario.

### SCRAM e MD5

- `ServerSecret`: analizar, xerar e emitir `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Tanto o cliente como o servidor aplican SASLprep (RFC 4013) á contrasinal antes de PBKDF2; se a normalización non é posible, recórrese aos bytes en bruto, en coherencia con PostgreSQL.
- `ServerExchange`: aperto de mans de tres pasos no lado do servidor; `client_first` devolve `server-first-message`, `client_final` verifica a proba e devolve `server-final-message`.
- `ClientExchange`: aperto de mans no lado do cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: xera a resposta heredada de PostgreSQL `md5(md5(password || user) || salt)`.

### Reprodución lóxica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), e `HotStandbyFeedback` (`'h'`) nun fluxo de `CopyBoth`; a codificación omite o marcador exterior de `CopyData`, e `parse` tamén acepta a carga.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ademais de transaccións de fluxo v2, `BeginPrepare ('b')`/duas fases v3, e `StreamAbort` estendido v4; `Prepare` e `StreamPrepare` comparten o mesmo esquema, ambos comezan por `flag`. Dende a v2 en adiante, as transaccións de fluxo colcan `xid` inmediatamente despois do byte de marcador de `Message`/`Type`/`Relation`, e dispónse de `parse_in_stream`.
- `PgOutputVersion`: de `V1` ata `V4`; `StreamAbort` só contén `xid` e `subxid` en v2/v3, v4 engade `abort_lsn` e `abort_time`; a codificación e a decodificación seleccian estritamente o esquema por versión.
- `TupleData`, `TupleValue`, `OldTuple`: préstamo de bytes de marco sen copia para os catro tipos de valor de columna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: visualización e análise en hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` proporcionan desprazamentos desde a época do 2000-01-01.
