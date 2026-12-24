# anydb_pg_proto

Puhtas Rustis realiseeritud PostgreSQL v3 jooneprotokollide kodeerija ja dekodeerija: toetab kliendi- ja serverisõnumeid, kahepoolset SCRAM-SHA-256 käekohut, `anydb_base::Datum`-iga kokkusobivaid teksti- ja binaarvorminguid ning loogiliseks kopeerimiseks mõeldud `CopyBoth` ja `pgoutput` v1–v4 kodeerijaid.

Puuduvad asünkroonse käituskeskkonna sõltuvused; sokki ei omata. Sõnumid laenavad otse vastu võetud baitidele; kodeerimisel kirjutatakse väljakutsuja rakendatud `WireBuf`-i, mille võrgukiht saab otse ühendamatud saatmispuhvrisse kirjutada ja kohapeal neljabaite pikkusvälja tagasi täita. Kaderdamise ja ühendamise teeb võrgukiht; see crate kontrollib ainult iga kadrini baite ja parameetrite arvu.

Laiendatud päringute puhul salvestatakse `Parse` parameetrite OID-id, `Bind` parameetrite väärtused ja vorminduskoodid tavaliste suuruste piires sisemise paigutusega (8 parameetrit, 2 vorminduskoodi); nende loendite puhul ei eraldata iga sõnumi jaoks mälu heapist. Heap-eraldus toimub ainult siis, kui sisemine mahtuvus ületatakse.

Käivitamisetapis toetatakse v3.0 kuni v3.2: `CancelRequest` ja `BackendKeyData` võtmepikkused arvutatakse joonepikkusest; v3.2 suudab kanda 4 kuni 256 baiti pikkust võtit. `PG19_PARAMETER_STATUS` loetleb standardparameetrid, mida server peaks pärast PG 19 käivitamislõppu teatama.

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
  // Käivitusparameetrid laenavad builderilt; need peavad säilima kuni kodeerimise lõpuni
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ja Sync on kaks kõrvuti asuvat sõnumit; analüüsija tõmbab need järjest samast baitide lõigust
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Laiendatud täisarvud kasutavad fikseeritud OID-d ja big-endian binaarvormingut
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

Täieliku näite jaoks vaadake `examples/wire_round_trip.rs`.

Dekodeerimistulemused laenavad sisendbaitidest, mistõttu tuleb järgmise analüüsimisest enne eelmine sõnum kõrvaldada.

### Autentimine

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Tootmiskeskkonnas pärineb valideerija pg_authidist
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fikseeritud nonce tagab korduvusvõime; server võib lülituda üleminekuks ServerExchange::random-ile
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

Täieliku näite jaoks vaadake `examples/scram_handshake.rs`.

## API

### Käivitamine ja esmaserver

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-i `secret` on laenatud lõik, mille pikkus on piiratud 4–256 baidiga. Käivitusparameetrid pakuvad ligipääsu `user`, `database`, `options` ja `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolli versiooninumbrid; `SslRequest { direct }` märgib otsest TLS-ühendust, mille esimene bait on TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 käivitamiseläbirääkimise parameetrid.
- `StartupParamBuilder`: ühendab `name\0value` parameetripaare; `StartupParam` laenab nende baitide iteraatorit.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: määrab, kas jagatud `p` märgi tõlgendatakse kui tava- või MD5-parooli või kui SASL-vastust.

### Tagaserver

- `BeMessage`: sisaldab kõiki `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: täielikud `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` väljad.
- `SqlState`: viiebaits SQLSTATE; levinud tingimused on esitatud seotud konstantidena; nende hulka kuuluvad transaktiooni aegumisaeg `25P04`, tühjatoimetava transaktiooni aegumisaeg `25P03`, lukustuse kättesaamatus `55P03`, tühjatoimetava seansi aegumisaeg `57P05`, transaktiooni tõrge `25P02`, surnud lukustus `40P01` ning aktiivse transaktiooni ajal keelatud toiming `25001`.
- `FieldDescription`: veeru nimi, tabeli OID, atribuudi number, tüübi OID, laius, tüübi modifikaator ja vorming; `new_array` loob ühemõõtmelise massiivi veeru ning tagastab `None`, kui elemendi tüübil puudub massiivi OID.

### Koodimist ja piiranguid

- `WireBuf`: kodeerimise sihtliides; `Vec<u8>` on vaikimisi rakendus; võrgukiht võib rakendada seda liidest ühendamatud saatmispuhvri jaoks, kirjutades sõnumid otse puhvrisse.
- `MAX_FRAME_LEN`: iga kadrini vaikimisi ülempiir on 64 MiB; sellest piirangust pikem deklaratsioon lükatakse tagasi.
- `MAX_UNAUTH_FRAME_LEN`: enne autentimise lõpetamist on iga kadrini ülempiir 16 KiB, et vältida autentimata ühenduste puhvri kasutuse suurenemist.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parameetrite arvu, tulemveergude arvu ja massiivielementide arvu ülempiirid.
- `MAX_SASL_METHOD`: ühe autentimispäringu korral teatatavate SASL-mehhanismide arvu ülempiir.
- `MAX_STARTUP_PACKET_LEN`: käivituspaketi maksimaalne suurus, mis vastab PostgreSQLi 10000 baidile.

### Tüüpide OID-d ja datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalaar- ja massiivi-OID-ide ühtne kaardistus, mis kasutab otse `anydb_pg_err::OidMap`-i ja `SqlType`-i, ilma et oleks vaja korduvaid massiivi-OID-ide tabeleid hallata; `typlen` katab fikseeritud pikkusega tüübid, `cstring` on `-2` ja `vector` on muutuva pikkusega.
- `DynamicOidMap`: õpib dünaamilisi OID-sid publitseerijalt taandevoo kaudu `Type ('Y')` alusel; toetab `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ja `vector` kaissuundlikku otsimist OIDI või tüüpide nimede järgi.
- `encode_datum_text`, `encode_datum_binary`: täisarvud kirjutatakse `itoa` kaudu ja ujuvpunktilüngud `zmij` kaudu otse väljundpuhvrisse.
- `encode_datum_typed`: eristab veergutüübi alusel `inet` ja `cidr` tekstiprefiksi ning binäärikeha `is_cidr` lippu; lisab `timestamptz` tekstile `+00` nihe.
- `DecodeBuf`: teksti- ja binääridekodeerimine; tekst ja baasjadinõbed laenatakse sisendist, samas `numeric`, escapeeritud `bytea`, `vector` ja binäärne `varbit` laenatakse sisemisest puhvrists.
- Hõlmab `bool`, kõiki täisarvulahutusi, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ning `numeric`.
- `pg_lsn` dekodeeritakse kujule `Uint8`, `varbit` tekst dekodeeritakse kujule `Text`; mõlemal puudub `Datum`-is spetsiifiline variant.
- `timestamp` väärtus `infinity` ja mitmemõõtmelised massiivid jäävad `Datum` väljendamisvahemikust välja; tagastatakse `Unsupported` viga.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ühemõõtmeliste massiivide teksti- ja binäärvorming, kooditakse elementide kohta nende deklareeritud tüübi järgi.
- `encode_record_binary`, `decode_record_binary`: anonüümse koostistüübi `record` (OID 2249) binäärsete väljade jada; iga välja andmed säilitatakse vastava tüübi järgi, `text[]` ja sarnased massiivid on sissepoole paigutatavad.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` massiivi (OID 2287) binäärne ringreis; massiivi pea ja iga elemendi pikkus parsitakse ühtlaselt kindla suurusega struktuuride kaudu.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` väärtusega kindla suurusega `zerocopy` struktuurid; massiivide ja koostisregistrite prefikse ei lõigata enam käsitsi baidinihetega.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standard-OID-d konstantid tüüpide `record`, `_record` ja `unknown` jaoks; `unknown` parameeter sidutakse tekstiks nii teksti- kui ka binäärvormingus.

### SCRAM ja MD5

- `ServerSecret`: dekodeerib, genereerib ja väljastab `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klient ja server rakendavad paroolile PBKDF2 eelnevalt SASLprep (RFC 4013) normaliseerimise; kui normaliseerimine ei ole võimalik, taandatakse algsele baidijadale, vastavalt PostgreSQL käitumisele.
- `ServerExchange`: kolmefaasiline serveri käepress; `client_first` tagastab `server-first-message`, `client_final` valideerib tõestuse ja tagastab `server-final-message`.
- `ClientExchange`: kliendi poolne käsitlus; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genereerib vanema PostgreSQL `md5(md5(password || user) || salt)` vastuse.

### Lõgiline replikatsioon

- `ReplMsg`: `CopyBoth` voo kaudu edastatavad `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ja `HotStandbyFeedback` (`'h'`); kodeerimisel jäetakse väline `CopyData` märk vahele, `parse` aktsepteerib samuti seda koormust.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, lisaks v2 voolumisestused, v3 `BeginPrepare ('b')`/kahefaasiline commit ja v4 laienduses `StreamAbort`; `Prepare` ja `StreamPrepare` jagavad sama paigutust ja mõlemad algavad `flag`-ga. Alates v2-st asetavad voolumisestused `xid` kohe `Message`/`Type`/`Relation` märgibai järel ning pakkuvad `parse_in_stream`.
- `PgOutputVersion`: `V1` kuni `V4`; `StreamAbort` kandis v2/v3 korral ainult `xid` ja `subxid`, v4 lisandus `abort_lsn` ja `abort_time`; kodeerimisel ja dekodeerimisel valitakse paigutus rangelt versiooni järgi.
- `TupleData`, `TupleValue`, `OldTuple`: neli veergu väärtuse tüüpi `'n'`, `'u'`, `'t'`, `'b'` kaadrebaide jaoks nullikoopia laenamine.
- `PgLsn`: `X/YYYYYYYY` kuuendatõusundes kuvamine ja parsimine; `PG_EPOCH_UNIX_MICRO` ja `PG_EPOCH_UNIX_DAY` annavad nihke 2000-01-01 alguspunktist.
