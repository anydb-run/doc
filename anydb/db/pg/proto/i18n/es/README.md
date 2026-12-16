# anydb_pg_proto

Codec en Rust puro para el protocolo de cable v3 de PostgreSQL: mensajes de cliente y de servidor, saludo bidireccional SCRAM-SHA-256, formatos de texto y binario que interoperan con `anydb_base::Datum`, y codecs `CopyBoth` y `pgoutput` v1–v4 para replicación lógica.

Sin dependencia de un runtime asíncrono ni propiedad de sockets. Los mensajes prestan directamente los bytes recibidos; la codificación escribe en un `WireBuf` implementado por el llamador, que la capa de red puede escribir directamente en buffers de envío en pool y rellenar la longitud de cuatro bytes in situ. La delimitación y la coalescencia las gestiona la capa de red; este crate solo valida los recuentos de bytes por tramo y de parámetros.

En las consultas extendidas, los OID de parámetros de `Parse`, los valores de parámetros de `Bind` y los códigos de formato se almacenan de forma integrada hasta los tamaños habituales (8 parámetros, 2 códigos de formato); no se realiza una asignación en heap por mensaje para estas listas. La asignación en heap solo se activa cuando se supera la capacidad integrada.

La fase de inicio admite desde v3.0 hasta v3.2: la longitud de la clave para `CancelRequest` y `BackendKeyData` se analiza desde la longitud en el cable, y v3.2 puede transportar claves de 4 a 256 bytes. `PG19_PARAMETER_STATUS` enumera los parámetros estándar que un servidor debe informar tras completar el inicio de PG 19.

## Uso

### Mensajes y tramos

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Los parámetros de inicio prestan del constructor; deben mantenerse vivos hasta que se complete la codificación
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query y Sync son dos mensajes adyacentes; el analizador los extrae secuencialmente de la misma slice de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Los enteros extendidos usan un OID fijo y un formato binario big-endian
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

Vea `examples/wire_round_trip.rs` para un ejemplo completo.

Los resultados decodificados usan préstamos de los bytes de entrada, por lo que el mensaje anterior debe descartarse antes del siguiente análisis.

### Autenticación

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En producción, el verificador proviene de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fijo mantiene la reproducibilidad; los servidores pueden cambiar a ServerExchange::random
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

Vea `examples/scram_handshake.rs` para un ejemplo completo.

## API

### Arranque y Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; el `secret` en `CancelRequest` es una porción prestada con un límite de longitud de 4 a 256 bytes. Los parámetros de arranque exponen los accesores `user`, `database`, `options` y `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: números de versión de protocolo; `SslRequest { direct }` indica una conexión TLS directa donde el primer byte es el TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parámetros de negociación de arranque de PG 19.
- `StartupParamBuilder`: concatena pares de parámetros `name\0value`; `StartupParam` usa un préstamo de su iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: selecciona si el marcador compartido `p` se analiza como contraseña plain/MD5 o como respuesta SASL.

### Back-End

- `BeMessage`: todas las variantes `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: campos completos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; las condiciones comunes están disponibles como constantes asociadas; incluye tiempo de espera de transacción `25P04`, tiempo de espera inactivo en transacción `25P03`, bloqueo no disponible `55P03`, tiempo de espera de sesión inactiva `57P05`, transacción fallida `25P02`, interbloqueo `40P01` y operación no permitida en transacción activa `25001`.
- `FieldDescription`: nombre de columna, OID de tabla, número de atributo, OID de tipo, ancho, modificador de tipo y formato; `new_array` genera una columna de array de una dimensión, devolviendo `None` cuando el tipo de elemento no tiene OID de array.

### Codificación y límites

- `WireBuf`: interfaz de destino de codificación; `Vec<u8>` es la implementación predeterminada; la
- `MAX_FRAME_LEN`: límite predeterminado por trama de 64 MiB; una longitud declarada que exceda este límite se rechaza.
- `MAX_UNAUTH_FRAME_LEN`: límite por trama de 16 KiB antes de que se complete la autenticación, impidiendo que las conexiones no autenticadas amplifiquen el uso del búfer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: límites superiores de recuento de parámetros, recuento de columnas de resultado y recuento de elementos de array.
- `MAX_SASL_METHOD`: límite superior del número de mecanismos SASL anunciados en una sola solicitud de autenticación.
- `MAX_STARTUP_PACKET_LEN`: tamaño máximo del paquete de inicio, coincidente con los 10000 bytes de PostgreSQL.

### OID de tipos y Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeo unificado entre OIDs de escalares y arrays, reutilizando directamente `anydb_pg_err::OidMap` y `SqlType` sin mantener una tabla duplicada de OIDs de array; `typlen` cubre tipos de ancho fijo, `cstring` es `-2`, `vector` es de longitud variable.
- `DynamicOidMap`: aprende OIDs dinámicos del emisor basándose en `Type ('Y')` en el flujo de replicación; admite búsqueda bidireccional por OID o nombre de tipo para `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` y `vector`.
- `encode_datum_text`, `encode_datum_binary`: los enteros se escriben mediante `itoa` y los flotantes mediante `zmij` directamente en el búfer de salida.
- `encode_datum_typed`: distingue el prefijo de texto y la bandera binaria `is_cidr` entre `inet` y `cidr` en función del tipo de columna; agrega un desplazamiento `+00` al texto de `timestamptz`.
- `DecodeBuf`: decodificación en texto y binario; las cadenas de texto y bytes se toman prestadas de la entrada, mientras que `numeric`, `bytea` con escapado, `vector` y `varbit` binario se toman prestadas de un búfer interno.
- Cubre `bool`, todos los anchos de enteros, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` y `numeric`.
- `pg_lsn` se decodifica a `Uint8` y el texto de `varbit` se decodifica a `Text`; ninguno de los dos tiene una variante dedicada en `Datum`.
- `infinity` para `timestamp` y las matrices multidimensionales están fuera del rango expresable de `Datum`; se devuelve un error `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos de texto y binario para matrices unidimensionales, codificando cada elemento según su tipo declarado.
- `encode_record_binary`, `decode_record_binary`: secuencia de campos binarios para un registro compuesto anónimo `record` (OID 2249); los datos de los campos se mantienen tal cual según su tipo respectivo, y se pueden anidar matrices como `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: recorrido binario de ida y vuelta para matrices de `_record` (OID 2287); la cabecera de la matriz y la longitud de cada elemento se analizan de forma uniforme mediante una estructura de tamaño fijo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estructuras de tamaño fijo `zerocopy` que usan `I32`/`U32` en big-endian; los prefijos de matrices y registros compuestos ya no se recortan manualmente por desplazamiento de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes OID estándar para `record`, `_record` y `unknown`; los parámetros `unknown` se vinculan como texto en ambos formatos, texto y binario.

### SCRAM y MD5

- `ServerSecret`: analizar, generar y emitir `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Tanto el cliente como el servidor aplican SASLprep (RFC 4013) a la contraseña antes de PBKDF2; si la normalización no es posible, se recurre a los bytes crudos, en concordancia con PostgreSQL.
- `ServerExchange`: negociación de tres pasos en el lado del servidor; `client_first` devuelve `server-first-message`, `client_final` verifica la prueba y devuelve `server-final-message`.
- `ClientExchange`: negociación en el lado del cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la respuesta legacy de PostgreSQL `md5(md5(password || user) || salt)`.

### Replicación lógica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), y `HotStandbyFeedback` (`'h'`) en un stream `CopyBoth`; la codificación omite el marcador externo `CopyData`, y `parse` acepta igualmente la carga.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, además de transacciones de streaming de v2, `BeginPrepare ('b')`/dos fases de v3, y `StreamAbort` extendido de v4; `Prepare` y `StreamPrepare` comparten el mismo layout, ambos comenzando con `flag`. A partir de v2, las transacciones de streaming colocan `xid` inmediatamente después del byte marcador de `Message`/`Type`/`Relation`, y se proporciona `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; `StreamAbort` contiene solo `xid` y `subxid` en v2/v3, v4 añade `abort_lsn` y `abort_time`; la codificación y decodificación seleccionan estrictamente el layout según la versión.
- `TupleData`, `TupleValue`, `OldTuple`: préstamo sin copia de bytes del marco para los cuatro tipos de valor de columna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: visualización y análisis hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` y `PG_EPOCH_UNIX_DAY` proporcionan desplazamientos desde la época 2000-01-01.
