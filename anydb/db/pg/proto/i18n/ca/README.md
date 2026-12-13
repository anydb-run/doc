# anydb_pg_proto

Codificador/descodificador pur en Rust del protocol de xarxa v3 de PostgreSQL: missatges de frontend i backend, intercanvi bidireccional SCRAM-SHA-256, formats de text i binari que connecten amb `anydb_base::Datum`, i codificació/descodificació de `CopyBoth` i `pgoutput` v1–v4 necessària per a la replicació lògica.

No depèn d'cap runtime asíncron ni manté cap socket. Els missatges presten directament els bytes rebuts; la codificació s'escriu al `WireBuf` implementat pel crident, i la capa de xarxa pot escriure directament als blocs d'enviament en pool i omplir in situ la longitud de quatre bytes. El particionament i l'aglutinament de paquets corresponen a la capa de xarxa; aquest crate només valida el nombre de bytes d'un marc i el nombre de paràmetres.

Els OID dels paràmetres de `Parse` de les consultes extenses, els valors de paràmetres de `Bind` i els codis de format es guarden en línia dins de l'escala habitual (8 paràmetres, 2 codis de format); cap missatge no fa una assignació de memòria heap per a aquestes llistes; només quan s'excedeix la capacitat en línia es recorre al heap.

La fase d'inici suporta des de v3.0 fins a v3.2: la longitud de la clau de `CancelRequest` i `BackendKeyData` s'interpreta segons la longitud en línia; v3.2 pot portar claus de 4 a 256 bytes. `PG19_PARAMETER_STATUS` estableix els paràmetres estàndard que s'han de retornar un cop completada la negociació d'inici de PG 19.

## Ús

### Missatges i marcs

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Els paràmetres d'inici presten del builder; cal mantenir-lo viu fins que la codificació s'hagi completat
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync són dos missatges adjacents; l'analitzador els extreu successivament del mateix tros de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Els enters extesos utilitzen un OID fixat i format binari big-endian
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

Es pot veure un exemple complet a `examples/wire_round_trip.rs`.

El resultat de la descodificació presta els bytes d'entrada, per tant cal descartar el missatge anterior abans de la propera anàlisi de bytes.

### Autenticació

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En desplegament real, el verifier prové de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fixat facilita la reproducció; el servidor pot canviar a ServerExchange::random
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

Es pot veure un exemple complet a `examples/scram_handshake.rs`.

## Interfície

### Inici i frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; el camp `secret` de `CancelRequest` és un talls prestat, amb longitud limitada de 4 a 256 bytes. Els paràmetres d'inici ofereixen accessors de `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: versions de protocol; `SslRequest { direct }` marca una connexió TLS directa en què el primer byte és un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paràmetres de negociació d'inici de PG 19.
- `StartupParamBuilder`: concatena parells de paràmetres `name\0value`; `StartupParam` itera prestant els seus bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: tria si el marcador `p` compartit s'interpreta com a contrasenya en clar/MD5 o com a resposta SASL.

### Backend

- `BeMessage`: tots els `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: camps complets `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinc bytes; les condicions habituals es proporcionen com a constants associades; inclou temps d'espera de transaccions `25P04`, temps d'espera de transaccions inactives `25P03`, bloquejos no disponibles `55P03`, temps d'espera de sessions inactives `57P05`, transaccions fallides `25P02`, deadlock `40P01` i operacions desactivades dins d'una transacció activa `25001`.
- `FieldDescription`: nom de la columna, OID de la taula, número d'atribut, OID del tipus, amplada, modificadors de tipus i format; `new_array` genera una columna de matriu unidimensional i retorna `None` si el tipus d'element no té OID de matriu.

### Codificació i limitacions

- `WireBuf`: interfície de destí per a la codificació; `Vec<u8>` és la implementació per defecte; la capa de xarxa pot implementar-lo per a blocs d'enviament en pool, escrivint els missatges directament al bloc d'enviament.
- `MAX_FRAME_LEN`: límit per defecte d'un marc de 64 MiB; una longitud declarada superior al límit es rebutja.
- `MAX_UNAUTH_FRAME_LEN`: límit d'un marc de 16 KiB abans de completar l'autenticació, per evitar que connexions no autenticades inflin els búfers.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: límits de comptatge de paràmetres, columnes de resultat i elements de matriu.
- `MAX_SASL_METHOD`: límit del nombre de mecanismes SASL anunciats en una sol·licitud d'autenticació.
- `MAX_STARTUP_PACKET_LEN`: límit màxim dels paquets d'inici, compatible amb els 10000 bytes de PostgreSQL.

### Tipus, OID i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeig unificat entre OID escalars i OID d'arrays; es reutilitzen directament `anydb_pg_err::OidMap` i `SqlType`, sense mantenir cap taula redundant d'OID d'arrays; `typlen` cobreix els tipus de mida fixa, `cstring` val `-2` i `vector` és de mida variable.
- `DynamicOidMap`: aprèn els OID dinàmics del costat d'emissió a partir del `Type ('Y')` del flux de còpia i permet consultar en ambdues direccions, per OID o per nom de tipus, els tipus `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` i `vector`.
- `encode_datum_text`, `encode_datum_binary`: els enters s'escriuen directament al búfer de sortida mitjançant `itoa` i els reals mitjançant `zmij`.
- `encode_datum_typed`: segons el tipus de columna, diferencia els prefixos de text i la bandera binària `is_cidr` per a `inet` i `cidr`; el text de `timestamptz` s'afegeix el desplaçament `+00`.
- `DecodeBuf`: descodificació de text i binari; el text i les cadenes de bytes prenen l'entrada com a referència, mentre que `numeric`, `bytea` amb escapament, `vector` i `varbit` binari prenen com a referència un búfer intern.
- Sobrescriu `bool`, totes les amplades d'enters, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` i `numeric`.
- `pg_lsn` es descodifica com a `Uint8` i `varbit` en format text es descodifica com a `Text`; cap dels dos no té una variant independent a `Datum`.
- `timestamp` amb `infinity` i els arrays multidimensionals queden fora de l'àmbit d'expressió de `Datum`; es retorna l'error `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formats de text i binaris per a arrays unidimensionals; cada element s'codifica segons el tipus declarat.
- `encode_record_binary`, `decode_record_binary`: seqüència binària de camps per a `record` anònim compost (OID 2249); les càrregues dels camps es conserven tal qual segons els seus tipus i es poden incrustar arrays com ara `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: trànsit binari per a arrays de `_record` (OID 2287); el capçal de l'array i la mida de cada element es processen uniformement mitjançant estructures de mida fixa.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estructures de mida fixa `zerocopy` que utilitzen `I32`/`U32` en format big-endian; els prefixos dels arrays i dels registres compostos ja no es tallen manualment mitjançant desplaçaments de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constants OID estàndard per a `record`, `_record` i `unknown`; els paràmetres `unknown` es lliguen com a text tant en format de text com en binari.

### SCRAM i MD5

- `ServerSecret`: analitza, genera i emet `SCRAM-SHA-256$<iteracions>:<salt>$<StoredKey>:<ServerKey>`.
- Tant el client com el servidor apliquen SASLprep (RFC 4013) a la contrasenya abans de PBKDF2; si no es pot normalitzar, es torna als bytes originals, tal com fa PostgreSQL.
- `ServerExchange`: protocol d'apretada de mans en tres passos del servidor; `client_first` retorna `server-first-message` i `client_final` verifica la prova i retorna `server-final-message`.
- `ClientExchange`: protocol d'apretada de mans del client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la resposta PostgreSQL antiga `md5(md5(password || user) || salt)`.

### Còpia lògica

- `ReplMsg`: en el flux `CopyBoth`, conté `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`); durant la codificació no inclou el marcador extern `CopyData`, i `parse` també rep només la càrrega útil.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, així com transaccions en flux v2, `BeginPrepare ('b')` de v3 / preparació en dues fases i `StreamAbort` extès de v4; `Prepare` i `StreamPrepare` tenen el mateix format i comencen amb `flag`. A partir de v2, les transaccions en flux afegeixen `xid` immediatament després dels bytes dels marcadors `Message`/`Type`/`Relation` i ofereixen `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; en v2/v3, `StreamAbort` només inclou `xid` i `subxid`, mentre que v4 hi afegeix `abort_lsn` i `abort_time`; la codificació i la descodificació seleccionen el format estrictament segons la versió.
- `TupleData`, `TupleValue`, `OldTuple`: els quatre tipus de valors de columna (`'n'`, `'u'`, `'t'`, `'b'`) presten els bytes de marc amb còpia zero.
- `PgLsn`: visualització i anàlisi en hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` proporcionen el desplaçament de l'època 2000-01-01.
