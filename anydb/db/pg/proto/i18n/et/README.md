# anydb_pg_proto

Puhas Rusti kodeerija PostgreSQLi v3 traatprotokollile: esikülje ja tagakülje sõnumid, kahepoolne SCRAM-SHA-256 käekohv, teksti- ja binaarformaadid, mis on ühilduvad `anydb_base::Datum`-iga, ning `CopyBoth` ja `pgoutput` v1–v4 kodeerijad loogiliseks replitseerimiseks.

Puudub async-ajastuse sõltuvus, puudub pistikupesa omandiõigus. Sõnumid laenavad vastuvõetud baite otse; kodeerimine kirjutab kasutaja rakendatud `WireBuf`-i, mille võrgukiht saab otse kirjutada pufereeritud saatmispufferitesse ja täita neljabaite pikkuse kohapeal. Raamimine ja ühendamist käsitleb võrgukiht; see crate kontrollib ainult iga raami baitide arvu ja parameetrite arvu.

Laiendatud päringute puhul salvestatakse `Parse` parameetri OID-id, `Bind` parameetri väärtused ja formaadikoodid otse kuni tavaliste suurusteni (8 parameetrit, 2 formaadikoodi); nende loendite jaoks ei tehta iga sõnumi kohta heap'allocatsiooni. Heap'allocatsioon algab alles siis, kui sise-mahtuvus on ületatud.

Algusfaas toetab v3.0 kuni v3.2: `CancelRequest` ja `BackendKeyData` võtmepikkus lugitakse traadil olevast pikkusest, ja v3.2 suudab kanda võtmeid suurusega 4 kuni 256 baiti. `PG19_PARAMETER_STATUS` loetleb standardparameetrid, mida server peaks teatama pärast PG 19 algfaasi lõppemist.

## Kasutamine

### Sõnumid ja raamid

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Algusparameetrid laenavad ehitajast; need peavad jääma elus kuni kodeerimise lõpuleviimiseni
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Päring ja sünkroonimine on kaks külgnevat sõnumit; parser eraldab need järjestikku samast baitide lõigust
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Laiendatud täisarvud kasutavad fikseeritud OID-i ja big-endian binaarformaati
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

Vaata `examples/wire_round_trip.rs` täieliku näite kohta.

Dekodeeritud tulemused laenutavad sisendbaididelt, seega tuleb eelnev sõnum enne järgmist parsimist hävitada.

### Autentimine

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Tootekeskkonnas pärineb veeri `pg_authid`-st
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Kindel nonce tagab reprodutseeritavust; serverid saavad lülituda ServerExchange::random-i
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

Vaata `examples/scram_handshake.rs` täieliku näite kohta.

## API

### Käivitamine ja esmaserver

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-is olev `secret` on laenatud lõige pikkusega 4–256 baiti. Käivitamisparameetrid pakuvad `user`, `database`, `options` ja `application_name` ligipääsuaineid.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokoli versiooninumbrikud; `SslRequest { direct }` tähistab otsest TLS-ühendust, kus esimene bait on TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 käivitamiseläbirääkimise parameetrid.
- `StartupParamBuilder`: liidab `name\0value` parameetripaaride; `StartupParam` laenutab oma baityIteratori.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: määrab, kas ühist `p`-märki interpreteeritakse tava/MD5 paroolina või SASL-vastusena.

### Tagaserver

- `BeMessage`: kõik `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kõik `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` väljad.
- `SqlState`: viie tähe SQLSTATE; levinud tingimused on saadaval assotsieeritud konstantidena; sisaldab transaktsiooni aegumist `25P04`, inaktiivse transaktsiooni aegumist `25P03`, lukku ei ole saadaval `55P03`, inaktiivse sessiooni aegumist `57P05`, ebaõnnestunud transaktsiooni `25P02`, surnud lukku `40P01` ja toiming, mis on aktiivses transaktsioonis keelatud `25001`.
- `FieldDescription`: veeru nimi, tabeli OID, atribuudi number, tüübi OID, laius, tüübi muudeti ja vorming; `new_array` loob ühemõõtmelise massiivi veeru, tagastades `None`, kui elemendi tüübil puudub massiivi OID.

### Koodimist ja piiranguid

- `WireBuf`: kodeerimise sihtliides; `Vec<u8>` on vaikimisi rakendus; võrgukiht saab seda rakendada pooledatuse saatepuhverite jaoks, et kirjutada sõnumeid otse puhrisse.
- `MAX_FRAME_LEN`: vaikimisi raami kohta piirang 64 MiB; selle piirangu ületav deklaritud pikkus lükatakse tagasi.
- `MAX_UNAUTH_FRAME_LEN`: raami kohta piirang 16 KiB enne autentimise lõppemist, et takistada autentimata ühendustel puhrikasutust suurendamast.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ülempiirangud parameetrite arvu, tulemuse veergude arvu ja massiivi elementide arvu kohta.
- `MAX_SASL_METHOD`: ülempiirang SASL mehhanismide arvule, mida üks autentimispäring kuulutab.
- `MAX_STARTUP_PACKET_LEN`: Maksimaalne käivituspaketi suurus, vastab PostgreSQL'i 10000 baidile.

### Tüüpide OID-d ja datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ühendatud kaardistus skalaarsete ja massiivi OID-de vahel, kasutab otse `anydb_pg_err::OidMap`-i ja `SqlType`-i ilma korduvat massiivi OID-de tabelit hoidmata; `typlen` hõlmab fikseeritud laiusega tüüpe, `cstring` on `-2`, `vector` on muutuva pikkusega.
- `DynamicOidMap`: õpib dünaamilisi OID-e publisheri kaudu, põhinedes `Type ('Y')`-l kopeerimisvõos; toetab kahepoolset otsingut OID või tüübinime järgi `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ja `vector` jaoks.
- `encode_datum_text`, `encode_datum_binary`: täisarvud kirjutatakse `itoa` abil ja ümararvud `zmij` abil otse väljundpuhvrisse.
- `encode_datum_typed`: eristab teksti eelliidese ja binääri `is_cidr` lippu `inet` ja `cidr` vahel veerutüübi alusel; lisab `timestamptz` teksti lõppu `+00` nihke.
- `DecodeBuf`: teksti ja binääri dekodeerimine; teksti- ja täidisestringid laenavad sisendist, samas `numeric`, escape'dud `bytea`, `vector` ja binääri `varbit` laenavad sisemisest puhvrist.
- Kattealal on `bool`, kõik täisarvulaiused, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ja `numeric`.
- `pg_lsn` dekodeeritakse `Uint8`-iks ja `varbit` tekst dekodeeritakse `Text`-iks; ühelgi neist puudub `Datum`is spetsiaalne variand.
- `infinity` väärtus `timestamp`-i ja mitmemõõtmelised massiivid jäävad `Datum`i esitatava ulatuse piiride taha; tagastatakse `Unsupported` viga.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ühemõõtmeliste massiivide teksti- ja binäärikuju, kus iga element kodeeritakse tema deklaritud tüübi järgi.
- `encode_record_binary`, `decode_record_binary`: anõüümne kompositsioonskeemi `record` (OID 2249) binääriväljade jada; väljaväärtused jäetakse sellisena vastavate tüüpide järgi, ja massiivid nagu `text[]` võivad olla omavahel nestitu.
- `encode_record_array_binary`, `decode_record_array_binary`: binääri suunaring `_record` massiivide jaoks (OID 2287); massiivi päis ja iga elemendi pikkus parsitakse üheterselt fikseeritud suuredusega struktuuri kaudu.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fikseeritud suuredusega struktuurid, mis kasutavad suurbaasnet `I32`/`U32`; massiivi ja kompositsioonskeemi eesmärgid ei lõigata enam käsitsi baasoffseti järgi.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardseadmed OID konstandid `record`, `_record` ja `unknown` jaoks; `unknown` parameetrid sidutakse tekstina nii teksti- kui ka binäärikuju puhul.

### SCRAM ja MD5

- `ServerSecret`: parsib, genereerib ja annab välja `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- M nii kliend kui ka server rakendavad paroolile PBKDF2 eelnevalt SASLprep (RFC 4013); kui normaliseerimine pole võimalik, tehakse taandamine toorbahtidele, mis on kooskõlas PostgreSQLiga.
- `ServerExchange`: kolmepositsiooniline serveri poolne käsitlus; `client_first` tagastab `server-first-message`-i, `client_final` kontrollib tõendust ja tagastab `server-final-message`-i.
- `ClientExchange`: kliendi poolne käsitlus; `first`, `final_message`, `verify_server_final`.
- `md5_password`: toodab vanavarvulise PostgreSQLi `md5(md5(password || user) || salt)` vastuse.

### Lõgiline replikatsioon

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ja `HotStandbyFeedback` (`'h'`) `CopyBoth` voogus; kodeerimine jätab vahele välimise `CopyData` märgi ning `parse` võtab samamoodi vastu koormuse.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, lisaks v2 voogtransaktsioonid, v3 `BeginPrepare ('b')`/kahefaasiline ning v4-laienenud `StreamAbort`; `Prepare` ja `StreamPrepare` jagavad sama paigutust, mõlemad algavad `flag`-ga. Alates v2-st asetavad voogtransaktsioonid `xid` kohe `Message`/`Type`/`Relation` märgibaidi järel ning `parse_in_stream` on ette nähtud.
- `PgOutputVersion`: `V1` kuni `V4`; `StreamAbort` kaasab v2/v3 ainult `xid` ja `subxid`, v4 lisab `abort_lsn` ja `abort_time`; kodeerimine ja dekodeerimine valivad rangelt paigutuse versiooni järgi.
- `TupleData`, `TupleValue`, `OldTuple`: nelja veeru väärtustüübi `'n'`, `'u'`, `'t'`, `'b'` raamibaitide nullikopeerimisel laenamine.
- `PgLsn`: `X/YYYYYYYY` kuvamine ja parsimine 16-algses süsteemis; `PG_EPOCH_UNIX_MICRO` ja `PG_EPOCH_UNIX_DAY` pakuvad nihkeid 2000-01-01 algajast.
