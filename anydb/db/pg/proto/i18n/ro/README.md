# anydb_pg_proto

Codec pur în Rust pentru protocolul de rețea PostgreSQL v3: mesaje de tip front-end și back-end, negociere bidirecțională SCRAM-SHA-256, formate text și binare interoperabile cu `anydb_base::Datum`, precum și codec-uri `CopyBoth` și `pgoutput` v1–v4 pentru replicare logică.

Fără dependențe de runtime asincron, fără preluarea proprietății asupra socket-ului. Mesajele împrumută direct octeții primiți; codificarea scrie într-un `WireBuf` implementat de apelant, pe care stratul de rețea îl poate scrie direct în bufferele de trimitere din pool și poate completa la fața locului lungimea de patru octeți. Încadrarea și combinarea datelor sunt gestionate de stratul de rețea; acest crate validează doar numărul de octeți și de parametri pe cadru.

Pentru interogările extinse, OID-urile parametrilor din `Parse`, valorile parametrilor din `Bind` și codurile de format sunt stocate inline până la dimensiuni obișnuite (8 parametri, 2 coduri de format); nu se face nicio alocare pe heap pe mesaj pentru aceste liste. Alocarea pe heap intervine doar atunci când capacitatea inline este depășită.

Faza de pornire suportă versiunile v3.0 până la v3.2: lungimea cheii pentru `CancelRequest` și `BackendKeyData` este parsată din lungimea transmisă pe rețea, iar v3.2 poate transporta chei de la 4 la 256 de octeți. `PG19_PARAMETER_STATUS` listează parametrii standard pe care un server ar trebui să îi raporteze după finalizarea pornirii PG 19.

## Utilizare

### Mesaje și cadre

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametrii de pornire împrumută date din builder; aceștia trebuie să rămână valizi până la finalizarea codificării
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query și Sync sunt două mesaje adiacente; parserul le extrage secvențial din același interval de octeți
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Întregii extinsi folosesc un OID fix și un format binar big-endian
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

Consultați `examples/wire_round_trip.rs` pentru un exemplu complet.

Rezultatele decodificate împrumută date de la octeții de intrare, astfel încât mesajul anterior trebuie eliminat înainte de următoarea analiză.

### Autentificare

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // În producție, verificatorul provine din pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fix păstrează lucrurile reproductibile; serverele pot comuta la ServerExchange::random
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

Consultați `examples/scram_handshake.rs` pentru un exemplu complet.

## API

### Pornire și Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` din `CancelRequest` este o tăietură împrumutată cu o limită de lungime de 4 la 256 de octeți. Parametrii de pornire expun accesele `user`, `database`, `options` și `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numere de versiune a protocolului; `SslRequest { direct }` marchează o conexiune TLS directă în care primul octet este TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri de negociere la pornire pentru PG 19.
- `StartupParamBuilder`: concatenează perechile de parametri `name\0value`; `StartupParam` împrumută iteratorul său de octeți.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: selectează dacă marcajul comun `p` este analizat ca o parolă în clar/MD5 sau ca un răspuns SASL.

### Back-End

- `BeMessage`: all `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: câmpurile complete `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinci octeți; condițiile uzuale sunt disponibile ca constante asociate; include timeout-ul tranzacției `25P04`, timeout-ul de inactivitate în tranzacție `25P03`, blocarea indisponibilă `55P03`, timeout-ul sesiunii inactive `57P05`, tranzacția eșuată `25P02`, deadlock-ul `40P01` și operația nepermisă într-o tranzacție activă `25001`.
- `FieldDescription`: numele coloanei, OID-ul tabelului, numărul atributului, OID-ul tipului, lățimea, modificatorul de tip și formatul; `new_array` produce o coloană de tip tablou unidimensional, returnând `None` când tipul elementului nu are OID de tablou.

### Codificare și limite

- `WireBuf`: interfață țintă de codificare; `Vec<u8>` este implementarea implicită; stratul de rețea o poate implementa pentru buffere de trimitere din pool pentru a scrie mesajele direct în buffer.
- `MAX_FRAME_LEN`: limita implicită pe cadru de 64 MiB; o lungime declarată care depășește această limită este respinsă.
- `MAX_UNAUTH_FRAME_LEN`: limita pe cadru de 16 KiB înainte de finalizarea autentificării, împiedicând conexiunile neautentificate să amplifice utilizarea bufferului.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limite superioare pentru numărul de parametri, numărul de coloane ale rezultatului și numărul de elemente ale tabloului.
- `MAX_SASL_METHOD`: limită superioară pentru numărul de mecanisme SASL anunțate într-o singură cerere de autentificare.
- `MAX_STARTUP_PACKET_LEN`: dimensiunea maximă a pachetului de pornire, corespunzând celor 10000 de octeți din PostgreSQL.

### OID-uri de tip și Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapare unificată între OID-uri scalare și de tablou, refolosind direct `anydb_pg_err::OidMap` și `SqlType` fără a menține un tabel duplicat de OID-uri de tablou; `typlen` acoperă tipurile cu lățime fixă, `cstring` este `-2`, `vector` este de lungime variabilă.
- `DynamicOidMap`: învață OID-uri dinamice de la publisher pe baza `Type ('Y')` din fluxul de replicare; acceptă căutare bidirecțională după OID sau numele tipului pentru `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` și `vector`.
- `encode_datum_text`, `encode_datum_binary`: numerele întregi sunt scrise prin `itoa`, iar cele virgulă mobilă prin `zmij`, direct în buffer-ul de ieșire.
- `encode_datum_typed`: distinge prefixul de text și marcajul binar `is_cidr` între `inet` și `cidr`, în funcție de tipul coloanei; adaugă deplasarea `+00` la textul `timestamptz`.
- `DecodeBuf`: decodificare în format text și binar; șirurile de text și de octeți se preiau din intrare, în timp ce `numeric`, `bytea` escapatat, `vector` și `varbit` binar se preiau dintr-un buffer intern.
- Cuprinde `bool`, toate lățimile de numere întregi, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` și `numeric`.
- `pg_lsn` se decodează în `Uint8`, iar textul `varbit` se decodează în `Text`; niciunul nu are o variantă dedicată în `Datum`.
- `infinity` pentru `timestamp` și arazele multidimensionale depășesc intervalul exprimabil al `Datum`; se returnează o eroare `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formate text și binar pentru araze unidimensionale, codificând fiecare element conform tipului său declarat.
- `encode_record_binary`, `decode_record_binary`: secvența de câmpuri binare pentru un `record` compus anonim (OID 2249); încărcăturile câmpurilor se păstrează neschimbate, conform tipurilor lor respective, iar araze precum `text[]` pot fi imbricate.
- `encode_record_array_binary`, `decode_record_array_binary`: parcurs binar dus-întors pentru araze `_record` (OID 2287); antetul arazei și lungimea fiecărui element sunt analizate uniform printr-o structură de dimensiune fixă.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: structuri `zerocopy` de dimensiune fixă, utilizând `I32`/`U32` big-endian; prefixele pentru araze și înregistrări compuse nu mai sunt segmentate manual după deplasarea de octeți.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constante OID standard pentru `record`, `_record` și `unknown`; parametrii `unknown` sunt legați ca text, atât în format text, cât și în format binar.

### SCRAM și MD5

- `ServerSecret`: analizează, generează și emite `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Atât clientul, cât și serverul aplică SASLprep (RFC 4013) la parolă înainte de PBKDF2; dacă normalizarea nu este posibilă, se revine la octeții bruti, conform PostgreSQL.
- `ServerExchange`: handshake pe trei etape, de partea serverului; `client_first` returnează `server-first-message`, iar `client_final` verifică dovada și returnează `server-final-message`.
- `ClientExchange`: handshake de partea clientului; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generează răspunsul clasic PostgreSQL `md5(md5(password || user) || salt)`.

### Replicare logică

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) și `HotStandbyFeedback` (`'h'`) pe un flux `CopyBoth`; codarea omite marcajul extern `CopyData`, iar `parse` acceptă de asemenea încărcătura.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, precum și tranzacții de streaming v2, v3 `BeginPrepare ('b')`/două faze și `StreamAbort` extins v4; `Prepare` și `StreamPrepare` partaj aceeași structură, ambele începând cu `flag`. De la v2 încoace, tranzacțiile de streaming plasează `xid` imediat după octetul de marcaj `Message`/`Type`/`Relation`, iar `parse_in_stream` este disponibil.
- `PgOutputVersion`: `V1` până la `V4`; `StreamAbort` conține doar `xid` și `subxid` în v2/v3, v4 adaugă `abort_lsn` și `abort_time`; codarea și decodarea selectează strict structura pe versiune.
- `TupleData`, `TupleValue`, `OldTuple`: împrumut zero-copy al octeților de cadru pentru cele patru tipuri de valori de coloană `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: afișare și parsare hexazecimală a `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` și `PG_EPOCH_UNIX_DAY` furnizează decalaje de la epoca 2000-01-01.
