# anydb_pg_proto

Encoder/decoder pur Rust pentru protocolul de wire PostgreSQL v3: mesaje front-end și back-end, negociere bidirecțională SCRAM-SHA-256, formate text și binare pentru `anydb_base::Datum`, precum și codificare/decodificare `CopyBoth` și `pgoutput` v1–v4 necesare pentru replicarea logică.

Fără dependență de un runtime asincron și fără a deține un socket. Mesajele împrumută direct octeții primiți; codificarea scrie într-un `WireBuf` implementat de apelant, iar stratul de rețea poate scrie direct în blocuri de trimitere din pool și poate completa la fața locului lungimea de patru octeți. Fragmentarea și lipirea pachetelor sunt gestionate de stratul de rețea; acest crate verifică doar numărul de octeți dintr-un singur cadru și numărul de parametri.

OID-urile parametrilor `Parse` din interogările extinse, valorile parametrilor `Bind` și codurile de format sunt stocate inline pentru dimensiuni obișnuite (8 parametri, 2 coduri de format); mesajele nu alocă memorie separat pe heap pentru aceste liste. Doar când se depășește capacitatea inline se recurge la heap.

Faza de pornire acceptă versiunile v3.0 până la v3.2: lungimea cheii din `CancelRequest` și `BackendKeyData` este analizată conform lungimii de pe wire; v3.2 poate transporta o cheie de la 4 la 256 de octeți. `PG19_PARAMETER_STATUS` indică parametrii standard care trebuie returnați după finalizarea pornirii PG 19.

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
  // Parametrii de pornire împrumută builder-ul; aceștia trebuie să rămână valizi până la finalizarea codificării
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Interogarea și Sync sunt două mesaje adiacente; parserul le extrage succesiv din același segment de octeți
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Numerele întregi extinse folosesc un OID fix și formatul binar big-endian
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

Un exemplu complet se găsește în `examples/wire_round_trip.rs`.

Rezultatul decodării împrumută octeții de intrare; mesajul anterior trebuie eliminat înainte de următoarea analiză.

### Autentificare

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Într-o implementare reală, verifier-ul provine din pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fix facilitează reproducerea; serverul poate folosi în schimb ServerExchange::random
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

Un exemplu complet se găsește în `examples/scram_handshake.rs`.

## Interfețe

### Pornire și front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` din `CancelRequest` este un slice împrumutat, cu lungimea limitată între 4 și 256 de octeți. Parametrii de pornire oferă accesori pentru `user`, `database`, `options` și `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numerele versiunii protocolului; `SslRequest { direct }` marchează o conexiune TLS directă, al cărei prim octet este imediat un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri de negociere la pornirea PG 19.
- `StartupParamBuilder`: construiește perechi de parametri `name\0value`; `StartupParam` împrumută iteratorul de octeți.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: selectează dacă markerul `p` partajat este analizat ca parolă în clar/MD5 sau ca răspuns SASL.

### Back-end

- `BeMessage`: toate variantele `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: câmpurile complete `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinci octeți; condițiile frecvente sunt furnizate prin constante asociate; include timeout-ul tranzacției `25P04`, timeout-ul tranzacției inactive `25P03`, blocarea indisponibilă `55P03`, timeout-ul sesiunii inactive `57P05`, tranzacția eșuată `25P02`, deadlock-ul `40P01` și operațiunea interzisă în cadrul unei tranzacții active `25001`.
- `FieldDescription`: numele coloanei, OID-ul tabelului, numărul atributului, OID-ul tipului, lățimea, modificatorul tipului și formatul; `new_array` generează o coloană de tip tablou unidimensional; dacă tipul elementului nu are un OID de tablou, returnează `None`.

### Codificare și limite

- `WireBuf`: interfața țintă pentru codificare; `Vec<u8>` este implementarea implicită; stratul de rețea o poate implementa pentru blocuri de trimitere din pool, permițând scrierea directă a mesajelor în aceste blocuri.
- `MAX_FRAME_LEN`: limita implicită pentru un singur cadru este de 64 MiB; lungimile declarate care depășesc această limită sunt respinse.
- `MAX_UNAUTH_FRAME_LEN`: limita pentru un singur cadru înainte de finalizarea autentificării este de 16 KiB, pentru a evita amplificarea buffer-ului de către conexiunile neautentificate.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limitele superioare pentru numărul de parametri, coloane de rezultat și elemente de tablou.
- `MAX_SASL_METHOD`: limita superioară pentru numărul de mecanisme SASL anunțate într-o singură cerere de autentificare.
- `MAX_STARTUP_PACKET_LEN`: limita superioară a pachetelor de pornire, conformă cu cei 10000 de octeți din PostgreSQL.

### Tipuri, OID-uri și Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapare unificată între OID-urile scalare și cele de tablou, reutilizând direct `anydb_pg_err::OidMap` și `SqlType`, fără a menține o tabelă duplicată pentru OID-urile de tablou; `typlen` acoperă tipurile cu lățime fixă, `cstring` are valoarea `-2`, iar `vector` este de lungime variabilă.
- `DynamicOidMap`: învață OID-urile dinamice ale emițătorului pe baza `Type ('Y')` din fluxul de replicare și permite interogări bidirecționale după OID sau nume de tip pentru `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` și `vector`.
- `encode_datum_text`, `encode_datum_binary`: numerele întregi sunt scrise prin `itoa`, cele zecimale prin `zmij`, direct în bufferul de ieșire.
- `encode_datum_typed`: distinge, în funcție de tipul coloanei, prefixul text și indicatorul binar `is_cidr` pentru `inet` și `cidr`; pentru `timestamptz`, adaugă offsetul `+00` la reprezentarea text.
- `DecodeBuf`: decodare text și binară; textul și șirurile de octeți preiau referința la intrare, iar `numeric`, `bytea` cu escape, `vector` și `varbit` binar preiau referința la un buffer intern.
- Acoperă `bool`, toate lățimile de numere întregi, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` și `numeric`.
- `pg_lsn` se decodează ca `Uint8`, iar textul `varbit` se decodează ca `Text`; niciunul dintre acestea nu are o variantă distinctă în `Datum`.
- `infinity` pentru `timestamp` și tablourile multidimensionale nu sunt acoperite de reprezentarea `Datum` și se returnează eroarea `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formate text și binare pentru tablouri unidimensionale, cu codarea fiecărui element conform tipului declarat.
- `encode_record_binary`, `decode_record_binary`: secvența binară de câmpuri pentru `record` compozit anonim (OID 2249); încărcătura fiecărui câmp se păstrează intactă conform tipului său, permițând imbricarea tablourilor, cum ar fi `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: procesarea binară de intrare și ieșire pentru tablourile `_record` (OID 2287); antetul tabloului și lungimea fiecărui element sunt analizate uniform printr-o structură de lungime fixă.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: structuri `zerocopy` de lungime fixă, care folosesc `I32`/`U32` big-endian; prefixele pentru tablouri și înregistrări compozite nu mai sunt extrase manual prin decalaje de octeți.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constante OID standard pentru `record`, `_record` și `unknown`; parametrii `unknown` sunt legați ca text atât în formatele text, cât și în cele binare.

### SCRAM și MD5

- `ServerSecret`: analizează, generează și afișează `SCRAM-SHA-256$<număr_iterări>:<sare>$<StoredKey>:<ServerKey>`.
- Clienții și serverele aplică SASLprep (RFC 4013) parolei înainte de PBKDF2; dacă normalizarea nu este posibilă, se revine la octeții originali, în concordanță cu PostgreSQL.
- `ServerExchange`: handshake în trei pași al serverului; `client_first` returnează `server-first-message`, iar `client_final` validează dovada și returnează `server-final-message`.
- `ClientExchange`: handshake al clientului; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generează răspunsul în stil vechi din PostgreSQL, `md5(md5(password || user) || salt)`.

### Replicare logică

- `ReplMsg`: pe fluxul `CopyBoth`, include `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) și `HotStandbyFeedback` (`'h'`); la codare nu se adaugă eticheta exterioară `CopyData`, iar `parse` primește de asemenea doar încărcătura.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, precum și tranzacțiile în flux v2, `BeginPrepare ('b')`/două faze v3 și `StreamAbort` extins v4; `Prepare` și `StreamPrepare` au aceeași structură, ambele începând cu `flag`. Începând cu v2, tranzacțiile în flux urmează imediat după octeții etichetelor `Message`/`Type`/`Relation` cu `xid` și oferă `parse_in_stream`.
- `PgOutputVersion`: de la `V1` la `V4`; `StreamAbort` conține doar `xid` și `subxid` în v2/v3, iar v4 adaugă `abort_lsn` și `abort_time`; codarea și decodarea respectă strict structura corespunzătoare versiunii.
- `TupleData`, `TupleValue`, `OldTuple`: cele patru tipuri de valori de coloană `'n'`, `'u'`, `'t'`, `'b'` împrumută octeții din cadru fără copiere.
- `PgLsn`: afișare și analiză în format hexazecimal `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` și `PG_EPOCH_UNIX_DAY` specifică decalajul față de epoca 2000-01-01.
