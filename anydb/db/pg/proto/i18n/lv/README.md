# anydb_pg_proto

PostgreSQL v3 vadu protokola kodētājs/dekodētājs, pilnībā implementēts Rust: atbalsta fronta un aizmugure puses ziņojumus, divvirzienu SCRAM-SHA-256 rokassitienu, ar `anydb_base::Datum` savietojamus teksta un binārus formatus, kā arī `CopyBoth` un `pgoutput` v1–v4 kodētājus/dekodētājus loģiskajai replikācijai.

Nav async runtime atkarību, neuztver soketa īpašumu. Ziņojumi tieši aizliegumi no saņemtajiem bāitiem; kodēšana raksta izsauces puses implementētajā `WireBuf`, tīkla slānis to var tieši ierakstīt pooled sūtīšanas buferē un tajā pašā vietā aizpildīt četru bāitu garuma lauku. Ramu veidošana un apvienošana tiek apstrādāta tīkla slānī; šis krepss pārbauda tikai katra rama bāitu skaitu un parametru skaitu.

Pagarinātajiem vaicājumiem `Parse` parametru OID, `Bind` parametru vērtības un formata kodi tiek glabāti inline veidā ar tipiskajiem izmēriem (8 parametri, 2 formata kodi); šie saraksti netiek piešķirti kaim atmiņai katram ziņojumam. Kaim piešķiršana notiek tikai tad, kad tiek pārsniegts iebūvētais tilpums.

Palaišanas fāzē tiek atbalstītas versijas no v3.0 līdz v3.2: `CancelRequest` un `BackendKeyData` atslēgu garums tiek noteikts no vadu garuma, v3.2 spēj nesēt 4–256 baitu atslēgas. `PG19_PARAMETER_STATUS` sarakstā ietverti standarta parametri, kurus serverim jāziņo pēc PG 19 palaišanas pabeigšanas.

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
  // Palaišanas parametri tiek aizliegumi no buildera; pirms kodēšanas pabeigšanas tiei jābūt dzīvam
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query un Sync ir divi blakus esoši ziņojumi; analizators tos secīgi izvelk no tā paša bāitu apgriezē
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Pagarinātie veseliteļi izmanto fiksētu OID un lielo kārtas bināro formātu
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

Skatiet pilnveidotu piemēru `examples/wire_round_trip.rs`.

Dekodēšanas rezultāts tiek aizliegts no ievades bāitiem, tāpēc pirms nākamās analīzes iepriekšējais ziņojums ir jāatmet.

### Autentificēšana

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Producijas vidē validators tiek ņemts no pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksēts nonce nodrošina atkārtojamību; serveris var pārslēgties uz ServerExchange::random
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

Skatiet pilnveidotu piemēru `examples/scram_handshake.rs`.

## API

### Sāknas un priekšgals

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` laukā `secret` ir aizliegts apgriezs, garuma ierobežojums 4–256 baiti. Palaišanas parametri nodrošina `user`, `database`, `options` un `application_name` piekļuves funkcijas.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokola versijas numuri; `SslRequest { direct }` apzīmē tiešu TLS savienojumu, kura pirmais baits ir TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 sāknas sarunas parametri.
- `StartupParamBuilder`: savieno `name\0value` parametru pārus; `StartupParam` aizlieg tā bāitu iteraitoru.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: nosaka, vai kopīgo `p` marķieri izanalizēt kā plaina/MD5 paroli vai SASL atbildi.

### Aizmugure

- `BeMessage`: ietver visus `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: pilns `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` lauku kopums.
- `SqlState`: piecu bāitu SQLSTATE; bieži sastopamie apstākļi pieejami kā asociētas konstantes; ietver transakcijas laika limitu `25P04`, brīvas transakcijas laika limitu `25P03`, bloķa nepieejamību `55P03`, brīvas sesijas laika limitu `57P05`, transakcijas kļūdu `25P02`, deadlocku `40P01` un darbības aizliegumu aktīvā transakcijā `25001`.
- `FieldDescription`: slejas nosaukums, tabulas OID, atribūta numurs, tipa OID, platums, tipa modificators un formats; `new_array` ģenerē viendimensijas masīva sleju, atgriežot `None`, ja elementa tipam nav masīva OID.

### Kodējums un ierobežojumi

- `WireBuf`: kodēšanas mērķa interfeiss; `Vec<u8>` ir noklusējuma implementācija; tīkla slānis var implementēt šo interfeisu pooled sūtīšanas buferēm, rakstot ziņojumus tieši buferei.
- `MAX_FRAME_LEN`: noklusētais rama ierobežojums 64 MiB; deklarētais garums, kas pārsniedz šo limitu, tiek noraidīts.
- `MAX_UNAUTH_FRAME_LEN`: rama ierobežojums 16 KiB pirms autentifikācijas pabeigšanas, lai novērstu neatentificētu savienojumu bufera palielināšanu.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametru skaita, rezultātu sleju skaita un masīva elementu skaita augšējās robežas.
- `MAX_SASL_METHOD`: SASL mehanismu skaita augšējā robeža vienā autentifikācijas pieprasījumā.
- `MAX_STARTUP_PACKET_LEN`: palaišanas pakas maksimālais izmērs, kas sakrīt ar PostgreSQL 10000 bāitu limitu.

### Tipu OID un Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: vienota kartēšana starp skalāra un masīva OID, tieši izmantojot `anydb_pg_err::OidMap` un `SqlType`, nav nepieciešams uzturēt atkārtojošu masīvu OID tabulu; `typlen` pārklāj fiksētā garuma tipus, `cstring` ir `-2`, `vector` ir mainīga garuma.
- `DynamicOidMap`: apgūst dinamiskos OID no publicētāja, pamatojoties uz `Type ('Y')` replikācijas plūsmā; atbalsta divvirzienu meklēšanu pēc OID vai tipa nosaukuma `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` un `vector`.
- `encode_datum_text`, `encode_datum_binary`: veselie skaitļi caur `itoa`, peldošie skaitļi caur `zmij` tiek tieši ierakstīti izvades buferī.
- `encode_datum_typed`: pēc kolonnas tipa atšķir `inet` un `cidr` teksta prefiksu un bināro `is_cidr` karogu; `timestamptz` tekstam pievieno `+00` nobīdi.
- `DecodeBuf`: teksta un binārā dekodēšana; teksts un baitu virknes aizgūti no ievades, savukārt `numeric`, aizbēgtais `bytea`, `vector` un binārais `varbit` aizgūti no iekšējā bufera.
- Aptver `bool`, visus veselo skaitļu platumus, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` un `numeric`.
- `pg_lsn` dekodējas par `Uint8`, `varbit` teksts dekodējas par `Text`; abiem `Datum` nav sava varianta.
- `timestamp` `infinity` un daudzdimensiju masīvi pārsniedz `Datum` izsakāmības diapazonu; tiks atgriezta `Unsupported` kļūda.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: viendimensiju masīvu teksta un binārais formāts, kodējot elementu pa elementam pēc katra elementa deklarētā tipa.
- `encode_record_binary`, `decode_record_binary`: anonīmā saliktā tipa `record` (OID 2249) binārā lauku secība; katra lauka saturs tiek saglabāts tāds, kāds tas ir pēc tipa, masīvi kā `text[]` var būt ligzdoti.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` masīva (OID 2287) binārā apmaiņa; masīva galvene un katra elementa garums tiek vienoti parsēti caur fiksēta izmēra struktūru.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fiksēta izmēra struktūras ar big-endian `I32`/`U32`; masīvu un salikto ierakstu prefiksi vairs netiek manuāli sadalīti pēc baitu nobīdes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standarta OID konstantes `record`, `_record` un `unknown`; `unknown` parametrs gan teksta, gan binārajā formātā tiek saistīts kā teksts.

### SCRAM un MD5

- `ServerSecret`: parsē, ģenerē un izvada `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Gan klients, gan serveris pirms PBKDF2 izpildes piemēro parolei SASLprep (RFC 4013) normalizāciju; ja normalizēšana nav iespējama, tiek izmantoti sākotnējie baiti, saskaņā ar PostgreSQL uzvedību.
- `ServerExchange`: trīs soļu servera rokasspiediens; `client_first` atgriež `server-first-message`, `client_final` pārbauda pierādījumu un atgriež `server-final-message`.
- `ClientExchange`: klienta puses roku došana; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ģenerē vecākās PostgreSQL versijas `md5(md5(password || user) || salt)` atbildi.

### Loģiskā replikācija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) un `HotStandbyFeedback` (`'h'`) `CopyBoth` plūsmā; kodējot izlaiž ārējo `CopyData` marķieri, `parse` tāpat pieņem šo kravu.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kā arī v2 straumēto transakciju, v3 `BeginPrepare ('b')`/divfāžu commit un v4 paplašināto `StreamAbort`; `Prepare` un `StreamPrepare` dala vienu un to pašu izkārtojumu, abi sākas ar `flag`. Kopš v2 straumētās transakcijas ievieto `xid` uzreiz pēc `Message`/`Type`/`Relation` marķiera baita un nodrošina `parse_in_stream`.
- `PgOutputVersion`: `V1` līdz `V4`; `StreamAbort` v2/v3 versijās satur tikai `xid` un `subxid`, v4 pievieno `abort_lsn` un `abort_time`; kodēšana un dekodēšana stingri izvēlas izkārtojumu atbilstoši versijai.
- `TupleData`, `TupleValue`, `OldTuple`: četriem kolonnu vērtību tipiem `'n'`, `'u'`, `'t'`, `'b'` tiek veikta nulles kopēšanas aizņemšanās no kadra baitiem.
- `PgLsn`: `X/YYYYYYYY` heksadecimālā attēlošana un parsēšana; `PG_EPOCH_UNIX_MICRO` un `PG_EPOCH_UNIX_DAY` nodrošina nobīdi attiecībā pret 2000-01-01 ēru.
