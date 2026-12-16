# anydb_pg_proto

Tīrs Rusta kodeks PostgreSQL v3 vadi protokola: priekšējās un aizmugurējās daļas ziņas, divvirzienu SCRAM-SHA-256 savienojuma process, teksta un binārie formāti, kas savīti ar `anydb_base::Datum`, kā arī `CopyBoth` un `pgoutput` v1–v4 kodeki loģiskai replikācijai.

Nav asinhronās izpildes atkarības, nav ligzdas īpašums. Ziņas tieši izmanto saņemtos bajtus; kodēšana raksta izsauceja implementētajā `WireBuf`, ko tīkla slānis var tieši rakstīt koplietotajos sūtīšanas buferos un viļņā aizpildīt četr байту garumu. Rāmēšanu un apvienošanu apstrādā tīkla slānis; šis modulis tikai validē katra rāmja bajtu un parametru skaitus.

Paplašinātajiem vaicājumiem `Parse` parametru OID-i, `Bind` parametru vērtības un formātu kodi tiek glabāti iekšā līnijā līdz bieži lietotajiem izmēriem (8 parametri, 2 formātu kodi); par šajiem sarakstiem netiek veikta katra ziņas kopas atmiņas piešķiršana. Kopas atmiņas piešķiršana iestājas tikai tad, kad iekšējais ietilpums tiek pārsniegts.

Sāknas fāze atbalsta v3.0 līdz v3.2: `CancelRequest` un `BackendKeyData` atslēgas garums tiek analizēts no vada garuma, un v3.2 var nēsāt atslēgas no 4 līdz 256 bajtiem. `PG19_PARAMETER_STATUS` uzskaita standarta parametrus, kurus serverim vajadzētu ziņot pēc PG 19 sāknas pabeigšanas.

## Lietošana

### Ziņas un rāmi

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Starta parametri aizguv no būvētāja; tiem jāpalst aktīvi, līdz kodēšana ir pabeigta
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query un Sync ir divi blakus esoši ziņojumi; parsējs tos izvelk secīgi no tā paša baitu segmenta
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Paplašināti veseliauskaitļi izmanto fiksētu OID un lielā gala bināro formātu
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

Pilnu piemēru skatiet `examples/wire_round_trip.rs`.

Atkodētie rezultāti izmanto aizņēmumu no ievades bītes, tāpēc iepriekšējai ziņai jābūt izmettai pirms nākamās interpretācijas.

### Autentificēšana

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ražošanā verificētājs tiek ņemts no pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksēts nonce padara procesus atkārtojamus; serveri var pāriet uz ServerExchange::random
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

Pilnu piemēru skatiet `examples/scram_handshake.rs`.

## API

### Sāknas un priekšgals

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` lauks `CancelRequest` ir aizņemtā shķēla ar garuma ierobežojumu no 4 līdz 256 baitiem. Sāknas parametri piedāvā `user`, `database`, `options` un `application_name` aksesorus.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokola versijas numuri; `SslRequest { direct }` norāda uz tiešu TLS savienojumu, kurā pirmais baitis ir TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 sāknas sarunas parametri.
- `StartupParamBuilder`: savieno `name\0value` parametru pārus; `StartupParam` aizņem savu bīšu iteratoru.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: nosaka, vai kopīgais `p` marķieris tiek interpretēts kā parolē/MD5 parole vai SASL atbilde.

### Aizmugure

- `BeMessage`: visi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: visi `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` lauki.
- `SqlState`: piecu baītu SQLSTATE; biežākos nosacījumus var izmantot kā asociētās konstantes; ietver transakcijas laika limitu `25P04`, neaktīvas transakcijas laika limitu `25P03`, nepieejama bloķa `55P03`, neaktīvās sesijas laika limitu `57P05`, neizdozušās transakcijas `25P02`, bloķēšanas konflikta `40P01` un darbības aizlieguma aktīvā transakcijā `25001`.
- `FieldDescription`: kolonnas nosaukums, tabulas OID, atribūta numurs, tipa OID, platums, tipa modifikators un formāts; `new_array` ģenerē vienas dimensijas masīva kolonnu, atgriežot `None`, ja elementa tipam nav masīva OID.

### Kodējums un ierobežojumi

- `WireBuf`: kodēšanas mērķa interfeiss; `Vec<u8>` ir noklusēšanas implementācija; tīkla slānis to var implementēt buferu pulka sūtīšanas buferēm, lai rakstītu ziņojumus tieši buferē.
- `MAX_FRAME_LEN`: noklusētais ierobežojums ir 64 MiB uz kadru; deklarētais garums, kas pārsniedz šo ierobežojumu, tiek noraidīts.
- `MAX_UNAUTH_FRAME_LEN`: 16 KiB ierobežojums uz kadru pirms autentifikācijas pabeigšanas, kas novērš neautentificēto savienojumu buferes lietošanas palielināšanu.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: augšējās robežas parametru skaitam, rezultātu kolonnu skaitam un masīva elementu skaitam.
- `MAX_SASL_METHOD`: augšējā robeža SASL mehānismu skaitam, kas deklarēti vienā autentifikācijas pieprasījumā.
- `MAX_STARTUP_PACKET_LEN`: Maksimālais starta pakas izmērs, atbilstošs PostgreSQL 10000 baitiem.

### Tipu OID un Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: apvienota karte starp skalāra un masīva OID, tieši izmantojot `anydb_pg_err::OidMap` un `SqlType` bez dublētas masīva OID tabulas uzturēšanas; `typlen` aptver fiksēta platumu tipus, `cstring` ir `-2`, `vector` ir mainīga garuma.
- `DynamicOidMap`: māca dinamikos OID no izdevēja, balstoties uz `Type ('Y')` replikācijas plūsmā; atbalsta divvirziena meklēšanu pēc OID vai tipa nosaukuma `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` un `vector`.
- `encode_datum_text`, `encode_datum_binary`: veselos skaitļus ieraksta ar `itoa`, bet plūstošās komas skaitļus ar `zmij` tieši izvades buferī.
- `encode_datum_typed`: atkarībā no kolonnas tipa atšķir teksta prefiksu un bināro `is_cidr` karodziņu starp `inet` un `cidr`; pie `timestamptz` teksta pievieno `+00` nobīdi.
- `DecodeBuf`: teksta un binārā atkodēšana; teksta un baitu virknes aizguven no ievades, savukārt `numeric`, atkodēts `bytea`, `vector` un binārs `varbit` aizguven no iekšējā bufera.
- Apskata `bool`, visus veselo skaitļu platumus, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` un `numeric`.
- `pg_lsn` tiek atkodēts uz `Uint8`, bet `varbit` teksts uz `Text`; neviens no tiem nav veltīta varianta `Datum`.
- `infinity` laikstarpumam (`timestamp`) un daudzdimensijas masīvi pārsniedz `Datum` izsakāmo diapazonu; tiek atgriezta `Unsupported` kļūda.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: teksta un binārie formāti viendimensionāliem masīviem, kur katrs elements tiek kodēts saskaņā ar tā deklarēto tipu.
- `encode_record_binary`, `decode_record_binary`: bināra lauku secība anonīmam kompozitam `record` (OID 2249); lauku dati tiek saglabāti nemainīti atbilstoši to tipiem, un masīvi, piemēram, `text[]`, var būt iekļauti.
- `encode_record_array_binary`, `decode_record_array_binary`: binārs apļejošs ceļš `_record` masīviem (OID 2287); masīva virsraksts un katra elementa garums tiek parsēti vienmērīgi, izmantojot fiksēta izmēra struktūru.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fiksēta izmēra struktūras ar big-endian `I32`/`U32`; masīvu un kompozītu-record prefiksi vairs netiek manuāli izgatavoti ar baitu nobīdi.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standarta OID konstantes `record`, `_record` un `unknown`; `unknown` parametri tiek saistīti kā teksts gan teksta, gan binārajā formātā.

### SCRAM un MD5

- `ServerSecret`: parsē, ģenerē un izvada `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Gan klients, gan serveris pirms PBKDF2 pielieto parolij SASLprep (RFC 4013); ja normalizācija nav iespējama, tiek izmantoti izejniekie baite, saskaņā ar PostgreSQL.
- `ServerExchange`: trīssoļu servera puses roku došana; `client_first` atgriež `server-first-message`, `client_final` pārbauda pierādījumu un atgriež `server-final-message`.
- `ClientExchange`: klienta puses roku došana; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ģenerē izlietoto PostgreSQL `md5(md5(password || user) || salt)` atbildi.

### Loģiskā replikācija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) un `HotStandbyFeedback` (`'h'`) `CopyBoth` plūsmā; kodēšana izlaiž ārējo `CopyData` marķieri, un `parse` līdzīgi pieņem datu daļu.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kā arī v2 straumes transakcijas, v3 `BeginPrepare ('b')`/divposmu un v4 paplašinātais `StreamAbort`; `Prepare` un `StreamPrepare` lieto vienu un to pašu kārtojumu, abi sākot ar `flag`. No v2 turpmāk straumes transakcijas izvieto `xid` tieši aiz `Message`/`Type`/`Relation` marķiera baidu, un tiek nodrošināts `parse_in_stream`.
- `PgOutputVersion`: no `V1` līdz `V4`; `StreamAbort` v2/v3 versijās satur tikai `xid` un `subxid`, v4 pievieno `abort_lsn` un `abort_time`; kodēšana un atkodēšana stingri izvēlas kārtojumu atbilstoši versijai.
- `TupleData`, `TupleValue`, `OldTuple`: bez kopēšanas rāmju baidu aizpumpēšana četriem kolonnu vērtību tipiem `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: `X/YYYYYYYY` sešpadsmitnieka attēlošana un parsēšana; `PG_EPOCH_UNIX_MICRO` un `PG_EPOCH_UNIX_DAY` sniedz nobīdes no 2000-01-01 sākuma punkta.
