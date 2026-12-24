# anydb_pg_proto

Codificador y decodificador del protocolo de línea v3 de PostgreSQL, implementado íntegramente en Rust: admite mensajes de frontend y backend, el intercambio de claves SCRAM-SHA-256 bidireccional, formatos de texto y binarios interoperables con `anydb_base::Datum`, así como los codificadores `CopyBoth` y `pgoutput` v1–v4 para la replicación lógica.

No depende de un entorno de ejecución asíncrono ni posee el socket. Los mensajes toman prestados directamente los bytes recibidos; la codificación escribe en un `WireBuf` implementado por el llamador, que la capa de red puede escribir directamente en un búfer de envío agrupado y rellenar in situ el campo de longitud de cuatro bytes. La delimitación y la agrupación de tramas las gestiona la capa de red; este crate solo comprueba el número de bytes y de parámetros de cada trama.

Para las consultas extendidas, los OID de los parámetros de `Parse` y los valores y códigos de formato de `Bind` se almacenan de forma integrada dentro de un tamaño habitual (8 parámetros y 2 códigos de formato); estas listas no se asignan en el montón para cada mensaje. La asignación en el montón solo se activa cuando se supera la capacidad integrada.

Durante la fase de inicio se admiten las versiones v3.0 a v3.2: la longitud de la clave de `CancelRequest` y `BackendKeyData` se calcula a partir de la longitud recibida en línea; v3.2 permite claves de entre 4 y 256 bytes. `PG19_PARAMETER_STATUS` enumera los parámetros estándar que el servidor debe informar tras completar el inicio de PG 19.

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
  // Los parámetros de inicio toman prestada la vida útil del builder; deben seguir siendo válidos hasta que finalice la codificación
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query y Sync son dos mensajes consecutivos; el analizador los extrae secuencialmente del mismo fragmento de bytes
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

Consulte `examples/wire_round_trip.rs` para ver un ejemplo completo.

Los resultados de la decodificación toman prestados los bytes de entrada, por lo que el mensaje anterior debe descartarse antes de realizar la siguiente decodificación.

### Autenticación

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En entornos de producción, el validador proviene de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fijo garantiza la reproducibilidad; el servidor puede cambiar a ServerExchange::random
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

Consulte `examples/scram_handshake.rs` para ver un ejemplo completo.

## API

### Arranque y Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest` y `CancelRequest`; el `secret` de `CancelRequest` es un fragmento tomado prestado, con una longitud limitada a entre 4 y 256 bytes. Los parámetros de inicio ofrecen accesores para `user`, `database`, `options` y `application_name`.
- `PROTOCOL_VERSION_3` y `PROTOCOL_VERSION_3_2`: números de versión del protocolo; `SslRequest { direct }` indica una conexión TLS directa, cuyo primer byte es un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parámetros de negociación de arranque de PG 19.
- `StartupParamBuilder`: concatena pares de parámetros `name\0value`; `StartupParam` toma prestado su iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determina si el marcador compartido `p` se analiza como una contraseña en texto plano/MD5 o como una respuesta SASL.

### Back-End

- `BeMessage`: incluye todos los mensajes `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` y `CopyFail`.
- `ErrorResponse`: contiene todos los campos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; las condiciones habituales se proporcionan como constantes asociadas; entre ellas se incluyen el tiempo de espera agotado de la transacción `25P04`, el tiempo de espera agotado de la transacción inactiva `25P03`, la imposibilidad de obtener el bloqueo `55P03`, el tiempo de espera agotado de la sesión inactiva `57P05`, el fallo de la transacción `25P02`, el bloqueo mutuo `40P01` y las operaciones prohibidas dentro de una transacción activa `25001`.
- `FieldDescription`: nombre de la columna, OID de la tabla, número de atributo, OID del tipo, ancho, modificador del tipo y formato; `new_array` genera una columna de matriz unidimensional y devuelve `None` cuando el tipo de elemento no dispone de un OID de matriz.

### Codificación y límites

- `WireBuf`: interfaz de destino para la codificación; `Vec<u8>` es la implementación predeterminada; la capa de red puede implementar esta interfaz para un búfer de envío agrupado y escribir los mensajes directamente en él.
- `MAX_FRAME_LEN`: límite predeterminado de 64 MiB por trama; se rechazarán las longitudes declaradas que superen este límite.
- `MAX_UNAUTH_FRAME_LEN`: límite de 16 KiB por trama antes de completar la autenticación, para evitar que las conexiones no autenticadas amplíen el uso de búferes.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT` y `MAX_ARRAY_LEN`: límites máximos para el número de parámetros, de columnas de resultado y de elementos de matriz, respectivamente.
- `MAX_SASL_METHOD`: límite máximo de mecanismos SASL anunciados en una única solicitud de autenticación.
- `MAX_STARTUP_PACKET_LEN`: tamaño máximo del paquete de inicio, coherente con los 10000 bytes de PostgreSQL.

### OID de tipos y Datum

- `array_oid`, `element_oid`, `is_array_oid` y `type_len`: mapeo unificado entre OID escalares y de matrices que reutiliza directamente `anydb_pg_err::OidMap` y `SqlType`, sin necesidad de mantener tablas duplicadas de OID de matrices; `typlen` anula el valor para los tipos de longitud fija, `cstring` es `-2` y `vector` indica longitud variable.
- `DynamicOidMap`: aprende de forma dinámica los OID desde el publicador basándose en `Type ('Y')` del flujo de copia; admite búsqueda bidireccional por OID o nombre de tipo para `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` y `vector`
- `encode_datum_text`, `encode_datum_binary`: los enteros se escriben directamente en el búfer de salida mediante `itoa`, y los de punto flotante mediante `zmij`
- `encode_datum_typed`: según el tipo de columna, distingue el prefijo de texto de `inet` frente a `cidr` y el indicador binario `is_cidr`; añade el desplazamiento `+00` al texto de `timestamptz`
- `DecodeBuf`: decodificación de texto y binario; el texto y las cadenas de bytes se toman prestadas de la entrada, mientras que `numeric`, `bytea` escapada, `vector` y `varbit` binario se toman prestadas del búfer interno
- abarca `bool`, todos los anchos de enteros, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` y `numeric`
- `pg_lsn` se decodifica como `Uint8`, y el texto de `varbit` como `Text`; ninguno de los dos tiene una variante dedicada en `Datum`
- el valor `infinity` de `timestamp` y los arrays multidimensionales exceden el rango expresable de `Datum`; se devolverá el error `Unsupported`
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos de texto y binario para arrays unidimensionales, codificando cada elemento según el tipo declarado de dicho elemento
- `encode_record_binary`, `decode_record_binary`: secuencia binaria de campos del tipo compuesto anónimo `record` (OID 2249); la carga de cada campo se conserva tal cual según su tipo, y se pueden anidar arrays como `text[]`
- `encode_record_array_binary`, `decode_record_array_binary`: ida y vuelta binaria para el array `_record` (OID 2287); tanto el encabezado del array como la longitud de cada elemento se analizan de forma unificada mediante estructuras de tamaño fijo
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estructuras fijas de tamaño `zerocopy` con `I32`/`U32` en big-endian; los prefijos de arrays y registros compuestos ya no se recortan manualmente mediante desplazamientos de bytes
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes OID estándar para `record`, `_record` y `unknown`; los parámetros `unknown` se vinculan como texto tanto en el formato de texto como en el binario

### SCRAM y MD5

- `ServerSecret`: analiza, genera y emite `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`
- tanto el cliente como el servidor aplican la normalización SASLprep (RFC 4013) a la contraseña antes de ejecutar PBKDF2; si no es posible normalizarla, se recurre a los bytes originales, de forma coherente con el comportamiento de PostgreSQL
- `ServerExchange`: saludo del servidor en tres pasos; `client_first` devuelve `server-first-message`, y `client_final` verifica la prueba y devuelve `server-final-message`
- `ClientExchange`: negociación en el lado del cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la respuesta antigua de PostgreSQL `md5(md5(password || user) || salt)`

### Replicación lógica

- `ReplMsg`: en el flujo `CopyBoth` incluye `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) y `HotStandbyFeedback` (`'h'`); al codificar se omite el marcador externo `CopyData`, y `parse` también acepta esa carga
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, además de transacciones en flujo v2, `BeginPrepare ('b')`/confirmación en dos fases v3 y `StreamAbort` introducido en v4; `Prepare` y `StreamPrepare` comparten el mismo formato y ambos comienzan con `flag`. Desde v2, las transacciones en flujo colocan `xid` inmediatamente después del byte de marcador de `Message`/`Type`/`Relation` y proporcionan `parse_in_stream`
- `PgOutputVersion`: de `V1` a `V4`; en v2/v3, `StreamAbort` solo lleva `xid` y `subxid`, mientras que v4 añade `abort_lsn` y `abort_time`; la codificación y la decodificación seleccionan estrictamente el formato según la versión
- `TupleData`, `TupleValue`, `OldTuple`: toman prestados sin copia los bytes de trama de los cuatro tipos de valores de columna `'n'`, `'u'`, `'t'` y `'b'`
- `PgLsn`: visualización y análisis hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` y `PG_EPOCH_UNIX_DAY` proporcionan desplazamientos respecto a la era 2000-01-01
