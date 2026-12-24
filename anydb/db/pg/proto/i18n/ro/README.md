# anydb_pg_proto

Un codificator/decodificator al protocolului de linie PostgreSQL v3, implementat integral în Rust: suportă mesaje frontend și backend, negociere SCRAM-SHA-256 bidirecțională, formate text și binare interoperabile cu `anydb_base::Datum`, precum și codificatoare/decodificatoare `CopyBoth` și `pgoutput` v1–v4 pentru replicarea logică.

Fără dependențe de runtime asincron; nu deține proprietatea socket-ului. Mesajele împrumută direct octeții primiți; codificarea scrie într-un `WireBuf` implementat de apelant, pe care stratul de rețea îl poate scrie direct într-un buffer de trimitere partajat și poate completa pe loc câmpul de lungime de patru octeți. Împărțirea în cadre și combinarea sunt gestionate de stratul de rețea; acest crate validează doar numărul de octeți și de parametri din fiecare cadru.

Pentru interogările extinse, OID-urile parametrilor din `Parse`, valorile parametrilor din `Bind` și codurile de format sunt stocate inline pentru dimensiuni obișnuite (8 parametri, 2 coduri de format); aceste liste nu sunt alocate pe heap pentru fiecare mesaj. Alocarea pe heap se declanșează doar când se depășește capacitatea inline.

În faza de pornire se suportă v3.0 până la v3.2: lungimea cheii din `CancelRequest` și `BackendKeyData` este dedusă din lungimea transmisă pe linie; v3.2 poate transporta chei de la 4 la 256 de octeți. `PG19_PARAMETER_STATUS` enumeră parametrii standard pe care serverul ar trebui să îi raporteze după finalizarea pornirii PG 19.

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
  // Parametrii de pornire împrumută date din builder; trebuie să rămână valizi până la finalizarea codificării
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query și Sync sunt două mesaje vecine; parserul le extrage secvențial din aceeași felie de octeți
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

Consultați `examples/wire_round_trip.rs` pentru un exemplu complet.

Rezultatele decodificării împrumută date din octeții de intrare, prin urmare mesajul anterior trebuie eliminat înainte de următoarea parsare.

### Autentificare

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // În mediul de producție, validatorul provine din pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fix asigură reproductibilitatea; serverul poate comuta la ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` din `CancelRequest` este o felie împrumutată, cu lungimea limitată între 4 și 256 de octeți. Parametrii de pornire expun accesori pentru `user`, `database`, `options` și `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numerele versiunilor protocolului; `SslRequest { direct }` marchează o conexiune TLS directă, al cărei prim octet este TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri de negociere la pornire pentru PG 19.
- `StartupParamBuilder`: concatenează perechi de parametri `name\0value`; `StartupParam` împrumută iteratorul său de octeți.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determină dacă eticheta comună `p` este parsată ca parolă în clar/MD5 sau ca răspuns SASL.

### Back-End

- `BeMessage`: include toate mesajele `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: câmpurile complete `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinci octeți; condițiile comune sunt furnizate sub formă de constante asociate; includ timeout-ul tranzacției `25P04`, timeout-ul tranzacției inactive `25P03`, blocare indisponibilă `55P03`, timeout-ul sesiunii inactive `57P05`, eșecul tranzacției `25P02`, deadlock `40P01` și operațiuni interzise într-o tranzacție activă `25001`.
- `FieldDescription`: numele coloanei, OID-ul tabelului, numărul atributului, OID-ul tipului, lățimea, modificatorul tipului și formatul; `new_array` generează o coloană de tip tablou unidimensional și returnează `None` atunci când tipul elementelor nu are un OID de tablou.

### Codificare și limite

- `WireBuf`: interfața țintă pentru codificare; `Vec<u8>` este implementarea implicită; stratul de rețea poate implementa această interfață pentru un buffer de trimitere partajat, scriind mesajele direct în buffer.
- `MAX_FRAME_LEN`: limita implicită per cadru este de 64 MiB; lungimile declarate care depășesc această valoare vor fi respinse.
- `MAX_UNAUTH_FRAME_LEN`: limita per cadru înainte de finalizarea autentificării este de 16 KiB, pentru a preveni amplificarea utilizării bufferului de către conexiunile neautentificate.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limitele superioare pentru numărul de parametri, numărul de coloane de rezultat și numărul de elemente dintr-un tablou.
- `MAX_SASL_METHOD`: limita superioară a numărului de mecanisme SASL anunțate într-o singură cerere de autentificare.
- `MAX_STARTUP_PACKET_LEN`: dimensiunea maximă a pachetului de pornire, conformă cu cei 10000 de octeți din PostgreSQL.

### OID-uri de tip și Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: o mapare unificată între OID-urile scalare și cele de tablou, reutilizând direct `anydb_pg_err::OidMap` și `SqlType`, fără a menține tabele duplicate de OID-uri de tablou; `typlen` acoperă tipurile de lungime fixă, `cstring` are valoarea `-2`, iar `vector` este de lungime variabilă.
- `DynamicOidMap`: învață OID-uri dinamice de la publicator pe baza `Type ('Y')` din fluxul de replicare; suportă căutare bidirecțională după OID sau nume de tip pentru `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` și `vector`.
- `encode_datum_text`, `encode_datum_binary`: întregii sunt scrise direct în bufferul de ieșire prin `itoa`, iar numerele în virgulă mobilă prin `zmij`.
- `encode_datum_typed`: distinge, în funcție de tipul coloanei, prefixul text pentru `inet` și `cidr`, precum și indicatorul binar `is_cidr`; adaugă decalajul `+00` la textul `timestamptz`.
- `DecodeBuf`: decodare text și binară; textul și șirurile de biți sunt împrumutate din intrare, în timp ce `numeric`, `bytea` escapate, `vector` și `varbit` binar sunt împrumutate dintr-un buffer intern.
- acoperă `bool`, toate lățimile de întregi, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` și `numeric`.
- `pg_lsn` este decodat ca `Uint8`, iar textul `varbit` ca `Text`; niciunul dintre ele nu are o variantă dedicată în `Datum`.
- `infinity` pentru `timestamp` și tablourile multidimensionale depășesc capacitatea de exprimare a `Datum`; se va returna eroarea `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formate text și binare pentru tablouri unidimensionale, codificate element cu element conform tipului declarat al fiecărui element.
- `encode_record_binary`, `decode_record_binary`: secvența de câmpuri binare pentru tipul compus anonim `record` (OID 2249); încărcătura fiecărui câmp este păstrată intactă conform tipului său, iar tabele precum `text[]` pot fi imbricate.
- `encode_record_array_binary`, `decode_record_array_binary`: dus-întors binar pentru tabelul `_record` (OID 2287); antetul tabelului și lungimea fiecărui element sunt analizate uniform prin structuri de dimensiune fixă.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: structuri `zerocopy` de dimensiune fixă, care utilizează `I32`/`U32` big-endian; prefixele tabelelor și ale înregistrărilor compuse nu mai sunt extrase manual prin decalaje de octeți.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantele OID standard pentru `record`, `_record` și `unknown`; parametrul `unknown` este legat ca text atât în format text, cât și în format binar.

### SCRAM și MD5

- `ServerSecret`: analizează, generează și returnează `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Atât clientul, cât și serverul aplică normalizarea SASLprep (RFC 4013) parolei înainte de a executa PBKDF2; dacă normalizarea nu este posibilă, se revine la octeții originali, în concordanță cu comportamentul PostgreSQL.
- `ServerExchange`: împerechere pe partea de server în trei pași; `client_first` returnează `server-first-message`, iar `client_final` validează dovada și returnează `server-final-message`.
- `ClientExchange`: handshake de partea clientului; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generează răspunsul `md5(md5(password || user) || salt)` pentru versiunile mai vechi de PostgreSQL.

### Replicare logică

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) și `HotStandbyFeedback` (`'h'`) pe fluxul `CopyBoth`; la codificare, eticheta exterioară `CopyData` este omisă, iar `parse` acceptă, de asemenea, această încărcătură.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, precum și tranzacțiile în flux v2, `BeginPrepare ('b')`/commitul în două faze v3 și extinderea v4 cu `StreamAbort`; `Prepare` și `StreamPrepare` partajează aceeași structură, ambele începând cu `flag`. Începând cu v2, tranzacțiile în flux plasează `xid` imediat după octeții de etichetă `Message`/`Type`/`Relation` și oferă `parse_in_stream`.
- `PgOutputVersion`: `V1` până la `V4`; `StreamAbort` transportă doar `xid` și `subxid` în v2/v3, iar v4 adaugă `abort_lsn` și `abort_time`; codificarea și decodificarea selectează structura strict în funcție de versiune.
- `TupleData`, `TupleValue`, `OldTuple`: împrumut fără copiere a octeților de cadru pentru cele patru tipuri de valori de coloană `'n'`, `'u'`, `'t'` și `'b'`.
- `PgLsn`: afișarea și analizarea în format hexazecimal `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` și `PG_EPOCH_UNIX_DAY` oferă decalaje față de epoca 2000-01-01.
