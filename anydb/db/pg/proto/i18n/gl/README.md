# anydb_pg_proto

Un codificador-decodificador en Rust puro para o protocolo de liña de PostgreSQL v3: mensaxes de frontend e backend, manexo de dobre sentido SCRAM-SHA-256, integración cos formatos textual e binario de `anydb_base::Datum`, así como a codificación-decodificación de `CopyBoth` e `pgoutput` v1–v4 necesaria para a replicación lóxica.

Non depende dunha runtime asíncrona nin mantén un socket. As mensaxes toman prestados directamente os bytes recibidos; a codificación escríbese nun `WireBuf` implementado polo chamador, e a capa de rede pode escribir directamente nun bloque de envío agrupado e completar no mesmo lugar a lonxitude de catro bytes. A fragmentación e a concatenación de paquetes corren a cargo da capa de rede; este crate só comprueba o número de bytes dunha única trama e a cantidade de parámetros.

Os OID dos parámetros de `Parse` nas consultas estendidas, así como os valores e códigos de formato dos parámetros de `Bind`, almacénanse directamente de forma inline para escalas habituais (8 parámetros e 2 códigos de formato). Ningunha mensaxe reserva memoria no heap especificamente para estas listas; só se recorre ao heap cando se supera a capacidade inline.

Na fase de inicio admítese desde v3.0 ata v3.2: a lonxitude da clave de `CancelRequest` e `BackendKeyData` resólvese segundo a lonxitude real transmitida; en v3.2, a clave pode ter entre 4 e 256 bytes. `PG19_PARAMETER_STATUS` indica os parámetros estándar que deben devolverse tras completar o inicio de PG 19.

## Uso

### Mensaxes e tramas

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Os parámetros de inicio toman prestado o construtor e deben permanecer válidos ata completar a codificación
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync son dous mensaxes consecutivos; o analíxer extrae-os sucesivamente do mesmo segmento de bytes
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

O exemplo completo está en `examples/wire_round_trip.rs`.

Os resultados da decodificación toman prestados os bytes de entrada, polo que o mensaxe anterior debe descartarse antes da seguinte análise.

### Autenticación

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Nunha implantación real, o verifier procede de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // O nonce fixo facilita a reprodución; o servidor pode substituílo por ServerExchange::random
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

O exemplo completo está en `examples/scram_handshake.rs`.

## Interfaces

### Inicio e frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest` e `CancelRequest`; o `secret` de `CancelRequest` é unha rebanada prestada cunha lonxitude comprendida entre 4 e 256 bytes. Os parámetros de inicio ofrecen accesores para `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3` e `PROTOCOL_VERSION_3_2`: números de versión do protocolo; `SslRequest { direct }` indica que o primeiro byte xa é un TLS ClientHello, correspondente a unha conexión TLS directa.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE` e `TIME_ZONE`: parámetros de negociación durante o inicio de PG 19.
- `StartupParamBuilder`: constrúe pares de parámetros `name\0value`; `StartupParam` toma prestada a súa iteración de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse` e `SaslResponse`.
- `AuthKind`: determina se a etiqueta compartida `p` debe analizarse como unha contrasinal en texto plano/MD5 ou como unha resposta SASL.

### Backend

- `BeMessage`: todos os `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` e `CopyFail`.
- `ErrorResponse`: inclúe integramente os campos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; as condicións máis habituais ofrécense mediante constantes asociadas. Inclúe `25P04` (limite de tempo esgotado na transacción), `25P03` (limite de tempo esgotado nunha transacción inactiva), `55P03` (bloqueos indispoñibles), `57P05` (limite de tempo esgotado nunha sesión inactiva), `25P02` (transacción fallida), `40P01` (bloqueo mutuo) e `25001` (operación desactivada dentro dunha transacción activa).
- `FieldDescription`: nome da columna, OID da táboa, número de atributo, OID do tipo, anchura, modificadores do tipo e formato; `new_array` xera unha columna de matriz unidimensional e devolve `None` cando o tipo dos elementos non ten OID de matriz.

### Codificación e límites

- `WireBuf`: interface de destino para a codificación; `Vec<u8>` é a implementación predeterminada. A capa de rede pode implementala para bloques de envío agrupados e escribir así as mensaxes directamente neses bloques.
- `MAX_FRAME_LEN`: límite predeterminado de 64 MiB por trama; calquera lonxitude declarada que o supere rexeítase.
- `MAX_UNAUTH_FRAME_LEN`: límite de 16 KiB por trama antes de completar a autenticación, para evitar que as conexións non autenticadas aumenten desmesuradamente o búfer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT` e `MAX_ARRAY_LEN`: límites superiores para o número de parámetros, columnas de resultado e elementos de matriz.
- `MAX_SASL_METHOD`: límite superior do número de mecanismos SASL anunciados nunha única solicitude de autenticación.
- `MAX_STARTUP_PACKET_LEN`: límite máximo dos paquetes de inicio, compatible cos 10000 bytes de PostgreSQL.

### Tipos: OID e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeo unificado entre OID escalares e OID de arrays; reutiliza directamente `anydb_pg_err::OidMap` e `SqlType` sen manter táboas duplicadas de OID de arrays; `typlen` sobreescribe os tipos de ancho fixo, `cstring` é `-2` e `vector` é de lonxitude variable.
- `DynamicOidMap`: aprende os OID dinámicos do emisor a partir de `Type ('Y')` no fluxo de copia e consulta bidireccionalmente, por OID ou nome de tipo, `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: escriben directamente no búfer de saída os enteiros mediante `itoa` e os flotantes mediante `zmij`.
- `encode_datum_typed`: segundo o tipo da columna, distingue os prefixos de texto e a bandeira binaria `is_cidr` para `inet` e `cidr`; ao texto de `timestamptz` engádese o desprazamento `+00`.
- `DecodeBuf`: descodifica texto e binario; o texto e as cadeas de bytes toman prestada a entrada, mentres que `numeric`, `bytea` con escapado, `vector` e `varbit` binario toman prestado un búfer interno.
- Sobreescribe `bool`, todas as anchuras de enteiros, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` descódificase como `Uint8` e o texto de `varbit` como `Text`; ningún dos dous ten unha variante independente en `Datum`.
- `infinity` de `timestamp` e os arrays multidimensionais están fóra do ámbito de representación de `Datum` e devolven un erro `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos de texto e binario para arrays dunha dimensión, codificados elemento por elemento segundo o tipo declarado.
- `encode_record_binary`, `decode_record_binary`: secuencia binaria de campos para `record` compostos anónimos (OID 2249); as cargas útiles dos campos consérvanse tal cal segundo os seus tipos e poden incluír arrays como `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: ida e volta binarias para arrays de `_record` (OID 2287); tanto o cabezal do array como a lonxitude de cada elemento descódificanse mediante estruturas de tamaño fixo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estruturas de tamaño fixo `zerocopy` que usan `I32`/`U32` en big-endian; os prefixos dos arrays e dos rexistros compostos xa non se recortan manualmente mediante desprazamentos de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes OID estándar para `record`, `_record` e `unknown`; os parámetros `unknown` vincúlanse como texto tanto no formato de texto como no binario.

### SCRAM e MD5

- `ServerSecret`: analiza, xera e emite `SCRAM-SHA-256$<número_de_iteracións>:<sal>$<StoredKey>:<ServerKey>`.
- Antes de PBKDF2, o cliente e o servidor aplican SASLprep (RFC 4013) á contrasinal; se non se pode normalizar, recórrase aos bytes orixinais, de maneira compatible con PostgreSQL.
- `ServerExchange`: acordo de tres pasos do servidor; `client_first` devolve `server-first-message` e `client_final` valida a proba e devolve `server-final-message`.
- `ClientExchange`: acordo do cliente; `first`, `final_message` e `verify_server_final`.
- `md5_password`: xera a resposta antiga de PostgreSQL `md5(md5(password || user) || salt)`.

### Replicación lóxica

- `ReplMsg`: en fluxos `CopyBoth`, contén `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`); ao codificarse non inclúe a etiqueta externa `CopyData`, e `parse` tamén recibe a súa carga útil.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, así como transaccións en fluxo da v2, `BeginPrepare ('b')` de dúas fases da v3 e `StreamAbort` estendido da v4; `Prepare` e `StreamPrepare` teñen o mesmo formato e comezan ambos por `flag`. Desde a v2, as transaccións en fluxo seguen inmediatamente ao byte da etiqueta `Message`/`Type`/`Relation` e proporcionan `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; en v2/v3, `StreamAbort` só inclúe `xid` e `subxid`, mentres que v4 engade `abort_lsn` e `abort_time`; a codificación e descodificación escollen estritamente o formato segundo a versión.
- `TupleData`、`TupleValue`、`OldTuple`：os catro tipos de valores de columna `'n'`、`'u'`、`'t'`、`'b'` empréstan bytes de fotogramas sen copia.
- `PgLsn`：mostra e análise en hexadecimal co formato `X/YYYYYYYY`；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` indican o desprazamento respecto da época 2000-01-01.
