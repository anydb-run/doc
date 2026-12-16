# anydb_pg_proto

Còdec escrit íntegrament en Rust per al protocol de xarxa v3 de PostgreSQL: missatges de front-end i back-end, negociació SCRAM-SHA-256 bidireccional, formats de text i binari que interoperen amb `anydb_base::Datum`, i còdecs `CopyBoth` i `pgoutput` v1–v4 per a la replicació lògica.

Sense dependència de cap entorn d'execució asíncron i sense apropiar-se dels sòcols. Els missatges prenen directament en préstec els bytes rebuts; la codificació escriu en un `WireBuf` implementat pel codi que fa la crida, que la capa de xarxa pot utilitzar per escriure directament en búfers d'enviament reutilitzables i emplenar posteriorment la longitud de quatre bytes al mateix lloc. La capa de xarxa gestiona l'emmarcament i l'agrupació; aquest crate només valida el nombre de bytes de cada trama i el nombre de paràmetres.

Per a les consultes esteses, els OID dels paràmetres de `Parse`, els valors dels paràmetres de `Bind` i els codis de format s'emmagatzemen en línia fins a mides habituals (8 paràmetres, 2 codis de format); no es fa cap assignació de memòria dinàmica per missatge per a aquestes llistes. L'assignació de memòria dinàmica només s'activa quan se supera la capacitat en línia.

La fase d'inici admet de la v3.0 a la v3.2: la longitud de la clau per a `CancelRequest` i `BackendKeyData` s'obté de la longitud indicada al protocol, i la v3.2 pot transportar claus de 4 a 256 bytes. `PG19_PARAMETER_STATUS` enumera els paràmetres estàndard que un servidor hauria de notificar un cop s'ha completat l'inici de PG 19.

## Ús

### Missatges i trames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Els paràmetres d'inici prenen en préstec dades del constructor; han de romandre vius fins que finalitzi la codificació
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync són dos missatges adjacents; l'analitzador els extreu seqüencialment del mateix segment de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Els enters estesos utilitzen un OID fix i un format binari big-endian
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

Vegeu `examples/wire_round_trip.rs` per a un exemple complet.

Els resultats descodificats prenen préstec dels bytes d'entrada, de manera que el missatge anterior s'ha de descartar abans de la següent anàlisi.

### Autenticació

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En producció, el verificador prové de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fix fa que les coses siguin reproduïbles; els servidors poden canviar a ServerExchange::random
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

Vegeu `examples/scram_handshake.rs` per a un exemple complet.

## API

### Arrencada i front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; el `secret` a `CancelRequest` és una porció manllevada amb un límit de longitud de 4 a 256 bytes. Els paràmetres d'arrencada exposen els accessors `user`, `database`, `options` i `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: números de versió del protocol; `SslRequest { direct }` indica una connexió TLS directa on el primer byte és el ClientHello de TLS.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paràmetres de negociació d'arrencada de PG 19.
- `StartupParamBuilder`: concatena parells de paràmetres `name\0value`; `StartupParam` pren préstec del seu iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: selecciona si el marcador compartit `p` s'analitza com a contrasenya en text pla/MD5 o com a resposta SASL.

### Back-end

- `BeMessage`: tots els tipus `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: tots els camps `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinc bytes; les condicions habituals estan disponibles com a constants associades; inclou excés de temps d'espera de transacció `25P04`, excés de temps d'espera inactiu en transacció `25P03`, pèrdua no disponible `55P03`, excés de temps d'espera de sessió inactiva `57P05`, transacció fallida `25P02`, bloqueig circular `40P01` i operació no permesa en transacció activa `25001`.
- `FieldDescription`: nom de la columna, OID de la taula, número d'atribut, OID del tipus, amplada, modificador de tipus i format; `new_array` produeix una columna de matriu unidimensional, i retorna `None` quan el tipus d'element no té cap OID de matriu.

### Codificació i límits

- `WireBuf`: interfície d'objectiu de codificació; `Vec<u8>` és la implementació predeterminada; la capa de xarxa pot implementar-la per a buferes d'enviament en piscina per escriure missatges directament a la bufere.
- `MAX_FRAME_LEN`: límit predeterminat per marc de 64 MiB; una longitud declarada que excedeixi aquest límit es rebutja.
- `MAX_UNAUTH_FRAME_LEN`: límit per marc de 16 KiB abans que la autenticació es completi, per evitar que les connexions no autenticades amplifiquin l'ús de la bufere.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: límits superiors del nombre de paràmetres, del nombre de columnes de resultats i del nombre d'elements de matriu.
- `MAX_SASL_METHOD`: límit superior del nombre de mecanismes SASL publicats en una sol·licitud d'autenticació única.
- `MAX_STARTUP_PACKET_LEN`: Mida màxima del paquet d'inici, que coincideix amb els 10000 bytes de PostgreSQL.

### OIDs de tipus i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapa unificat entre OIDs escalars i OIDs de matriu, reutilitzant directament `anydb_pg_err::OidMap` i `SqlType` sense mantenir una taula duplicada d'OIDs de matriu; `typlen` cobreix tipus d'amplada fixa, `cstring` és `-2` i `vector` és de longitud variable.
- `DynamicOidMap`: aprèn OIDs dinàmics del publicador basant-se en `Type ('Y')` del flux de replicació; admet la cerca bidireccional per OID o nom de tipus per a `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` i `vector`.
- `encode_datum_text`, `encode_datum_binary`: els enters s'escriguen mitjançant `itoa` i els decimals mitjançant `zmij` directament al tampon de sortida.
- `encode_datum_typed`: distingeix el prefix de text i el senyal binari `is_cidr` entre `inet` i `cidr` segons el tipus de columna; s'afegeix un desplaçament `+00` al text de `timestamptz`.
- `DecodeBuf`: descodificació de text i binari; les cadenes de text i de bytes s'agafen de l'entrada, mentre que `numeric`, `bytea` escapat, `vector` i `varbit` binari s'agafen d'un tampon intern.
- Inclou `bool`, totes les amplades d'enter, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` i `numeric`.
- `pg_lsn` es descodifica a `Uint8` i el text de `varbit` es descodifica a `Text`; cap dels dos té una variant pròpia a `Datum`.
- `infinity` per a `timestamp` i les matrius multidimensionals queden fora de l'abast expressiu de `Datum`; es retorna un error `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formats de text i binari per a matrius unidimensionals, codificant cada element segons el seu tipus declarat.
- `encode_record_binary`, `decode_record_binary`: seqüència de camps en binari per a un `record` compost anònim (OID 2249); els continguts dels camps es mantenen tal qual segons els seus respectius tipus, i les matrius com `text[]` poden estar anidades.
- `encode_record_array_binary`, `decode_record_array_binary`: anada i tornada en binari per a matrius de `_record` (OID 2287); l'encapçalament de la matriu i la longitud de cada element s'analitzen de manera uniforme mitjançant una estructura de mida fixa.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estructures de mida fixa de `zerocopy` que fan servir `I32`/`U32` en big-endian; els prefis de matriu i de registre compost ja no es tallen manualment per desplaçament de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constants OID estàndard per a `record`, `_record` i `unknown`; els paràmetres `unknown` s'associen com a text tant en el format de text com en el binari.

### SCRAM i MD5

- `ServerSecret`: analitzar, generar i emetre `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Tant el client com el servidor apliquen SASLprep (RFC 4013) a la contrasenya abans de PBKDF2; si la normalització no és possible, es recullen els bytes cruds, coherent amb PostgreSQL.
- `ServerExchange`: intercanvi de tres passos al costat del servidor; `client_first` retorna `server-first-message`, `client_final` verifica la prova i retorna `server-final-message`.
- `ClientExchange`: intercanvi al costat del client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: produeix la resposta de PostgreSQL del mode heretat `md5(md5(password || user) || salt)`.

### Replicació lògica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`) en un flux `CopyBoth`; la codificació omet el marcador extern `CopyData` i `parse` accepta igualment la càrrega.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, més transaccions en flux de la v2, v3 `BeginPrepare ('b')`/de dues fases i `StreamAbort` extès de la v4; `Prepare` i `StreamPrepare` comparteixen la mateixa disposició, tots dos començant per `flag`. Des de la v2 en endavant, les transaccions en flux col·loquen `xid` immediatament després del byte marcador `Message`/`Type`/`Relation` i es proporciona `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; `StreamAbort` porta només `xid` i `subxid` en v2/v3, la v4 afegeix `abort_lsn` i `abort_time`; la codificació i la decodificació seleccionen estrictament la disposició per versió.
- `TupleData`, `TupleValue`, `OldTuple`: prèstec sense còpia dels bytes del marc per als quatre tipus de valors de columna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: visualització i anàlisi en hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` proporcionen desplaçaments a partir de l'època 2000-01-01.
