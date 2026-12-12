# anydb_pg_proto

Codificador y decodificador en Rust puro para el protocolo de línea de PostgreSQL v3: mensajes de frontend y backend, autenticación mutua SCRAM-SHA-256, integración con los formatos de texto y binario de `anydb_base::Datum`, así como la codificación de `CopyBoth` y `pgoutput` v1–v4 necesaria para la replicación lógica.

No depende de un entorno de ejecución asíncrono ni mantiene un socket. Los mensajes toman prestados directamente los bytes recibidos; la codificación se escribe en un `WireBuf` implementado por el llamador, y la capa de red puede escribir directamente en bloques de envío agrupados y rellenar in situ la longitud de cuatro bytes. La fragmentación y la concatenación de paquetes corren a cargo de la capa de red; este crate solo valida el número de bytes de cada trama y la cantidad de parámetros.

Los OID de los parámetros de `Parse` en consultas extendidas, los valores y los códigos de formato de `Bind` se almacenan directamente de forma inline para escalas habituales (8 parámetros y 2 códigos de formato). Ningún mensaje asigna memoria en el heap exclusivamente para estas listas; solo se recurre al heap cuando se supera la capacidad inline.

Durante el inicio se admiten las versiones v3.0 a v3.2: la longitud de la clave de `CancelRequest` y `BackendKeyData` se analiza según la longitud real en línea; v3.2 permite claves de 4 a 256 bytes. `PG19_PARAMETER_STATUS` indica los parámetros estándar que deben devolverse tras completar el inicio de PG 19.

## Uso

### Mensajes y tramas

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Los parámetros de inicio toman prestado el builder y deben permanecer válidos hasta completar la codificación
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query y Sync son dos mensajes consecutivos; el analizador los extrae sucesivamente del mismo bloque de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Los enteros extendidos utilizan un OID fijo y formato binario big-endian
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

Consulta `examples/wire_round_trip.rs` para ver un ejemplo completo.

El resultado de la decodificación toma prestados los bytes de entrada, por lo que el mensaje anterior debe descartarse antes de realizar la siguiente decodificación.

### Autenticación

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En un despliegue real, el verifier procede de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fijo facilita la reproducción; el servidor puede sustituirlo por ServerExchange::random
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

Consulta `examples/scram_handshake.rs` para ver un ejemplo completo.

## Interfaz

### Inicio y frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; el `secret` de `CancelRequest` es una rebanada prestada, con longitud limitada a 4 y 256 bytes. Los parámetros de inicio proporcionan accesores para `user`, `database`, `options` y `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: números de versión del protocolo; `SslRequest { direct }` marca una conexión TLS directa cuyo primer byte es un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parámetros de negociación de inicio de PG 19.
- `StartupParamBuilder`: concatena pares de parámetros `name\0value`; `StartupParam` itera sobre sus bytes mediante referencia prestada.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: selecciona si el marcador `p` compartido se interpreta como contraseña en texto plano/MD5 o como respuesta SASL.

### Backend

- `BeMessage`: todos los `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: campos completos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; las condiciones habituales se proporcionan como constantes asociadas; incluye tiempo de espera agotado de transacción `25P04`, tiempo de espera agotado de transacción inactiva `25P03`, bloqueo no disponible `55P03`, tiempo de espera agotado de sesión inactiva `57P05`, transacción fallida `25P02`, bloqueo mutuo `40P01` y operación deshabilitada dentro de una transacción activa `25001`.
- `FieldDescription`: nombre de columna, OID de tabla, número de atributo, OID de tipo, ancho, modificador de tipo y formato; `new_array` genera una columna de matriz unidimensional y devuelve `None` cuando el tipo de elemento no tiene OID de matriz.

### Codificación y límites

- `WireBuf`: interfaz de destino para la codificación; `Vec<u8>` es la implementación predeterminada. La capa de red puede implementarla en bloques de envío con agrupación para escribir los mensajes directamente en dichos bloques.
- `MAX_FRAME_LEN`: límite predeterminado de 64 MiB por trama; cualquier longitud declarada que supere este límite se rechaza.
- `MAX_UNAUTH_FRAME_LEN`: límite de 16 KiB por trama antes de completar la autenticación, para evitar que las conexiones no autenticadas amplifiquen el búfer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: límites máximos para el recuento de parámetros, columnas de resultado y elementos de matriz.
- `MAX_SASL_METHOD`: límite máximo de mecanismos SASL anunciados en una única solicitud de autenticación.
- `MAX_STARTUP_PACKET_LEN`: límite de paquete de arranque, compatible con los 10000 bytes de PostgreSQL.

### Tipos: OID y Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeo unificado de OID escalares y de arrays; se reutilizan directamente `anydb_pg_err::OidMap` y `SqlType`, sin mantener tablas duplicadas de OID de arrays; `typlen` cubre tipos de ancho fijo, `cstring` es `-2` y `vector` es de longitud variable.
- `DynamicOidMap`: aprende los OID dinámicos del lado del publicador a partir de `Type ('Y')` en el flujo de replicación y permite consulta bidireccional por OID o nombre de tipo de `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` y `vector`.
- `encode_datum_text`, `encode_datum_binary`: los enteros se escriben directamente en el búfer de salida con `itoa` y los flotantes con `zmij`.
- `encode_datum_typed`: distingue por tipo de columna el prefijo de texto y el indicador binario `is_cidr` de `inet` y `cidr`; en `timestamptz` se añade el desplazamiento `+00` al valor de texto.
- `DecodeBuf`: decodificación de texto y binario; el texto y las cadenas de bytes toman prestada la entrada, mientras que `numeric`, `bytea` escapado, `vector` y `varbit` binario toman prestado un búfer interno.
- Cubre `bool`, todos los anchos de enteros, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` y `numeric`.
- `pg_lsn` se decodifica como `Uint8` y `varbit` en texto se decodifica como `Text`; ninguno de los dos dispone de una variante independiente en `Datum`.
- `infinity` en `timestamp` y los arrays multidimensionales quedan fuera del alcance de representación de `Datum`, por lo que se devuelve un error `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos de texto y binario para arrays unidimensionales, con codificación elemento a elemento según el tipo declarado.
- `encode_record_binary`, `decode_record_binary`: secuencia binaria de campos para `record` anónimo compuesto (OID 2249); la carga de cada campo se conserva tal cual según su tipo y pueden anidarse arrays como `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: ida y vuelta binaria para arrays de `_record` (OID 2287); el encabezado del array y la longitud de cada elemento se analizan de forma unificada mediante estructuras de tamaño fijo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estructuras de tamaño fijo `zerocopy` en big-endian `I32`/`U32`; los prefijos de arrays y registros compuestos ya no se segmentan manualmente por desplazamientos de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes OID estándar para `record`, `_record` y `unknown`; los parámetros `unknown` se vinculan como texto tanto en formato de texto como binario.

### SCRAM y MD5

- `ServerSecret`: análisis, generación y emisión de `SCRAM-SHA-256$<iteraciones>:<sal>$<StoredKey>:<ServerKey>`.
- Tanto el cliente como el servidor aplican SASLprep (RFC 4013) a la contraseña antes de PBKDF2; si no es posible la normalización, se recurre a los bytes originales, en concordancia con PostgreSQL.
- `ServerExchange`: negociación de tres pasos del servidor; `client_first` devuelve `server-first-message` y `client_final` valida la prueba y devuelve `server-final-message`.
- `ClientExchange`: negociación del cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la respuesta antigua de PostgreSQL: `md5(md5(password || user) || salt)`.

### Replicación lógica

- `ReplMsg`: en el flujo `CopyBoth`, incluye `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) y `HotStandbyFeedback` (`'h'`); al codificar no se incluye el marcador externo `CopyData`, y `parse` recibe igualmente su carga.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, así como transacciones en flujo v2, `BeginPrepare ('b')`/dos fases v3 y `StreamAbort` extendido v4; `Prepare` y `StreamPrepare` comparten el mismo formato y comienzan con `flag`. A partir de v2, las transacciones en flujo van seguidas de `xid` tras los bytes de marcador de `Message`/`Type`/`Relation`, y se proporciona `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; en v2/v3, `StreamAbort` solo incluye `xid` y `subxid`, mientras que v4 añade `abort_lsn` y `abort_time`; la codificación y decodificación eligen el formato estrictamente según la versión.
- `TupleData`, `TupleValue`, `OldTuple`: los cuatro tipos de valor de columna `'n'`, `'u'`, `'t'`, `'b'` prestan los bytes del tramo mediante cero copias
- `PgLsn`: visualización y análisis en hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` y `PG_EPOCH_UNIX_DAY` proporcionan el desplazamiento de la época de 2000-01-01
