# anydb_pg_proto

Un codificador/descodificador del protocol de línia PostgreSQL v3 implementat íntegrament en Rust: admet missatges de client i servidor, un intercanvi de mà SCRAM-SHA-256 bidireccional, formats textuals i binaris interoperables amb `anydb_base::Datum`, així com codificadors `CopyBoth` i `pgoutput` v1–v4 per a la replicació lògica.

No depèn d'entorns d'execució asíncrons i no pren possessió del socket. Els missatges prenen directament com a referència els bytes rebuts; la codificació escriu en un `WireBuf` implementat pel cridant, de manera que la capa de xarxa el pot escriure directament en un búfer d'enviament compartit i omplir in situ el camp de longitud de quatre bytes. La delimitació i la combinació de paquets les gestiona la capa de xarxa; aquest crate només comprova el nombre de bytes i de paràmetres de cada paquet.

Per a les consultes esteses, els OID dels paràmetres de `Parse`, els valors dels paràmetres de `Bind` i els codis de format s'emmagatzemen en línia dins de dimensions habituals (8 paràmetres i 2 codis de format); aquestes llistes no s'al·locen a l'heap per a cada missatge. L'al·locació a l'heap només es desencadena quan se supera la capacitat en línia.

Durant l'inici, admet les versions v3.0 a v3.2: la longitud de la clau de `CancelRequest` i `BackendKeyData` es dedueix de la longitud rebuda; v3.2 admet claus de 4 a 256 bytes. `PG19_PARAMETER_STATUS` enumera els paràmetres estàndard que el servidor ha d'informar un cop completat l'inici de PG 19.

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
  // Els paràmetres d'inici prenen referència del constructor; han de continuar existint fins que es completi la codificació
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync són dos missatges consecutius; el desxifrador els extreu seqüencialment del mateix fragment de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Els enteros estesos utilitzen un OID fix i un format binari big-endian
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

Consulteu `examples/wire_round_trip.rs` per veure un exemple complet.

Els resultats de la desxifració prenen referència dels bytes d'entrada, de manera que el missatge anterior s'ha de descartar abans de la desxifració següent.

### Autenticació

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En entorns de producció, el verificador prové de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fix garanteix la reproduïbilitat; el servidor pot canviar a ServerExchange::random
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

Consulteu `examples/scram_handshake.rs` per veure un exemple complet.

## API

### Arrencada i front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest` i `CancelRequest`; el `secret` de `CancelRequest` és un fragment referenciat amb una longitud compresa entre 4 i 256 bytes. Els paràmetres d'inici ofereixen accedidors per a `user`, `database`, `options` i `application_name`.
- `PROTOCOL_VERSION_3` i `PROTOCOL_VERSION_3_2`: números de versió del protocol; `SslRequest { direct }` indica una connexió TLS directa, on el primer byte és un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paràmetres de negociació d'arrencada de PG 19.
- `StartupParamBuilder`: concatena parelles de paràmetres `name\0value`; `StartupParam` pren referència del seu iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determina si l'etiqueta compartida `p` s'interpreta com una contrasenya en text pla/MD5 o com una resposta SASL.

### Back-end

- `BeMessage`: inclou tots els missatges `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` i `CopyFail`.
- `ErrorResponse`: conté tots els camps `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinc bytes; les condicions habituals es proporcionen com a constants associades, inclosos el temps d'espera de la transacció `25P04`, el temps d'espera de transaccions inactives `25P03`, la impossibilitat d'obtenir el bloqueig `55P03`, el temps d'espera de sessions inactives `57P05`, l'error de transacció `25P02`, el bloqueig mutu `40P01` i les operacions prohibides dins d'una transacció activa `25001`.
- `FieldDescription`: conté el nom de la columna, l'OID de la taula, el número d'atribut, l'OID del tipus, l'amplada, el modificador del tipus i el format; `new_array` genera una columna d'array unidimensional i retorna `None` quan el tipus d'element no té un OID d'array.

### Codificació i límits

- `WireBuf`: interfície de destinació per a la codificació; `Vec<u8>` n'és la implementació predeterminada; la capa de xarxa pot implementar aquesta interfície per a un búfer d'enviament compartit i escriure els missatges directament en ell.
- `MAX_FRAME_LEN`: límit predeterminat de 64 MiB per paquet; es rebutjarà qualsevol longitud declarada que el superi.
- `MAX_UNAUTH_FRAME_LEN`: límit de 16 KiB per paquet abans que es completi l'autenticació, per evitar que les connexions no autenticades amplifiquin l'ús del búfer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT` i `MAX_ARRAY_LEN`: límits màxims per al nombre de paràmetres, de columnes de resultat i d'elements d'array, respectivament.
- `MAX_SASL_METHOD`: límit màxim de mecanismes SASL anunciats en una única sol·licitud d'autenticació.
- `MAX_STARTUP_PACKET_LEN`: mida màxima del paquet d'inici, compatible amb els 10000 bytes de PostgreSQL.

### OIDs de tipus i Datum

- `array_oid`, `element_oid`, `is_array_oid` i `type_len`: mapeig unificat entre OID d'escalars i d'arrays que reutilitza directament `anydb_pg_err::OidMap` i `SqlType`, sense necessitat de mantenir taules duplicades d'OID d'arrays; `typlen` sobreescriu els tipus de longitud fixa, `cstring` té el valor `-2` i `vector` indica una longitud variable.
- `DynamicOidMap`: aprèn OIDs dinàmiques del publicador a partir de `Type ('Y')` al flux de replicació; admet la cerca bidireccional per OID o nom de tipus per a `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` i `vector`.
- `encode_datum_text`, `encode_datum_binary`: els enters es desen directament al tampon de sortida mitjançant `itoa`, i els reals mitjançant `zmij`.
- `encode_datum_typed`: distingeix el prefix de text i el marcador binari `is_cidr` entre `inet` i `cidr` segons el tipus de columna; afegeix el desplaçament `+00` al text de `timestamptz`.
- `DecodeBuf`: decodificació en text i binari; el text i les cadenes de bytes s'agafen per referència de la entrada, mentre que `numeric`, `bytea` escapat, `vector` i `varbit` binari s'agafen per referència del tampon intern.
- Coberta `bool`, totes les amplades enters, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` i `numeric`.
- `pg_lsn` es decodifica com a `Uint8` i el text de `varbit` es decodifica com a `Text`; cap dels dos té un variant propi a `Datum`.
- `infinity` en `timestamp` i les matrius multidimensionals excedeixen l'abast expressable de `Datum`; es retornarà l'error `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formats de text i binari per a matrius unidimensionals, codificant element per element segons el tipus declarat de cadascun.
- `encode_record_binary`, `decode_record_binary`: seqüència binària de camps del tipus compòsit anònim `record` (OID 2249); la càrrega de cada camp es conserva tal qual segons el seu tipus, i s'admeten matrius imbricades com `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: va i torna binari per a matrius `_record` (OID 2287); la capçalera de la matriu i la longitud de cada element es resolent mitjançant estructures de mida fixa.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estructures de mida fixa de `zerocopy` amb `I32`/`U32` en ordre de bytes gran; els prefixes de matrius i registres compòsits ja no es retallen manualment mitjançant desplaçaments de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constants OID estàndard per a `record`, `_record` i `unknown`; el paràmetre `unknown` s'associa a text tant en el format de text com en el binari.

### SCRAM i MD5

- `ServerSecret`: analitza, genera i emet `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- El client i el servidor apliquen la normalització SASLprep (RFC 4013) a la contrasenya abans d'executar PBKDF2; si no es pot normalitzar, es recau en els bytes originals, coherent amb el comportament de PostgreSQL.
- `ServerExchange`: intercanvi de tres passes del costat del servidor; `client_first` retorna `server-first-message`, i `client_final` valida la prova i retorna `server-final-message`.
- `ClientExchange`: intercanvi al costat del client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la resposta `md5(md5(password || user) || salt)` de PostgreSQL versió antiga.

### Replicació lògica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`) al flux `CopyBoth`; en codificar s'omet la marca `CopyData` externa, i `parse` també accepta aquesta càrrega.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, així com transaccions en flux v2, `BeginPrepare ('b')`/compromís en dos fases v3 i `StreamAbort` ampliat en v4; `Prepare` i `StreamPrepare` comparteixen el mateix dispositiu, tots dos comencen amb `flag`. Des de v2, les transaccions en flux col·loquen `xid` just després del byte de marca de `Message`/`Type`/`Relation`, i s'ofereix `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; `StreamAbort` en v2/v3 només transporta `xid` i `subxid`, i v4 afegeix `abort_lsn` i `abort_time`; la codificació i la decodificació trien l'estructura strictament segons la versió.
- `TupleData`, `TupleValue`, `OldTuple`: agafen per referència sense còpia els bytes de marc de les quatre tipus de valor de columna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: representació i anàlisi hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` proporcionen els desplaçaments respecte de l'època del 2000-01-01.
