# anydb_pg_proto

PostgreSQL v3 protokola tīrā Rust kodētājs un dekodētājs: priekšgala un aizmugures ziņojumi, divvirzienu SCRAM-SHA-256 saskaņošana, `anydb_base::Datum` teksta un bināro formātu sasaiste, kā arī loģiskās replikācijai nepieciešamie `CopyBoth` un `pgoutput` v1–v4 kodētāji un dekodētāji.

Neatkarīgs no asinhronās izpildes vides, nesatur socket. Ziņojumi tieši izmanto saņemtos baitus; kodēšana raksta izsaukēja īstenotā `WireBuf`, un tīkla slānis var tieši rakstīt pulētos nosūtīšanas blokos un uz vietas aizpildīt četru baitu garumu. Fragmentāciju un pakotņu saplūšanu nodrošina tīkla slānis; šis crate tikai pārbauda viena kadra baitu skaitu un parametru skaitu.

Paplašinātās vaicāšanas `Parse` parametru OID, `Bind` parametru vērtības un formāta kodi parastā apjomā tiek glabāti tieši iekšēji (8 parametri, 2 formāta kodi); katram ziņojumam šiem sarakstiem atsevišķi kaudzes atmiņa netiek piešķirta — uz kaudzi pāriet tikai tad, ja tiek pārsniegta iekšējā ietilpība.

Sākšanas posmā tiek atbalstītas versijas no v3.0 līdz v3.2: `CancelRequest` un `BackendKeyData` atslēgu garumi tiek parsekti atbilstoši tiešsaistes garumam; v3.2 atslēga var būt no 4 līdz 256 baitiem. `PG19_PARAMETER_STATUS` norāda standarta parametrus, kas pēc PG 19 sākšanas pabeigšanas jānosūta atpakaļ.

## Izmantošana

### Ziņojumi un kadri

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Sākšanas parametri izmanto builder atsauces; tos jāpatur dzīvā, līdz kodēšana ir pabeigta
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query un Sync ir divi blakus esoši ziņojumi, analizators tos izvelk secīgi no tā paša baītu posma
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Paplašinātie veseliajie skaitļi izmanto fiksētu OID un lielgalu bināro formātu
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

Pilnu piemēru skatīt `examples/wire_round_trip.rs`.

Akcodēšanas rezultāts aizgūst ievadītos baītus, tāpēc iepriekšējo ziņojumu ir jāatmet pirms nākamās akcodēšanas.

### Autentificācija

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Reālas izvēršanas laikā verifier nāk no pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksēts nonce atvieglo atkārtošanu; serveris var izmantot ServerExchange::random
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

Pilnu piemēru skatīt `examples/scram_handshake.rs`.

## Saskarne

### Sāknēšana un klienta puse

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` `secret` ir aizgūtā šķēle, garums ierobežots no 4 līdz 256 baītiem. Sāknēšanas parametri nodrošina `user`, `database`, `options`, `application_name` piekļuves punktus.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokola versijas numuri; `SslRequest { direct }` apzīmē tiešo TLS savienojumu, kura pirmais baits ir TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 sāknēšanas saskaņošanas parametri.
- `StartupParamBuilder`: savieno `name\0value` parametru pārus; `StartupParam` aizgūst tā baītus iterācijai.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: nosaka, vai kopīgo `p` apzīmējumu interpretēt kā Plaintext/MD5 paroli vai kā SASL atbildi.

### Servera puse

- `BeMessage`: visi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: visi `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` lauki.
- `SqlState`: piecu baītus gara SQLSTATE, bieži izmantotās situācijas pieejamas kā saistītas konstantes; ietver transakcijas laika limitu `25P04`, gaidīšanas transakcijas laika limitu `25P03`, nepieejamu atslēgu `55P03`, gaidīšanas sesijas laika limitu `57P05`, neizdevušos transakciju `25P02`, apstāšanos `40P01` un aktivizētā transakcijā aizliegto darbību `25001`.
- `FieldDescription`: saraksta nosaukums, tabulas OID, atribūta numurs, tipa OID, platums, tipa modifikators un formāts; `new_array` ģenerē vienas dimensijas masīva sarakstu, ja elementa tipam nav masīva OID, atgriež `None`.

### Kodēšana un ierobežojumi

- `WireBuf`: kodēšanas mērķa saskarne, `Vec<u8>` ir noklusējumā pieprasītā implementācija; tīkla slānis to var implementēt apkopotiem sūtīšanas buferiem, tādējādi ziņojumus rakstot tieši sūtīšanas buferī.
- `MAX_FRAME_LEN`: noklusētais vienas kadras limits 64 MiB; pieteiktais garums, kas pārsniedz limitu, tiek noraidīts.
- `MAX_UNAUTH_FRAME_LEN`: vienas kadras limits pirms autentifikācijas pabeigšanas 16 KiB, lai novērstu neatuotificētu savienojumu bufera palielināšanu.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametru, rezultātu sarakstu un masīva elementu skaita augšējās robežas.
- `MAX_SASL_METHOD`: viena autentifikācijas pieprasījuma paziņoto SASL mehānismu skaita augšējā robeža.
- `MAX_STARTUP_PACKET_LEN`: maksimālais sākuma paketes garums, kas atbilst PostgreSQL 10000 baitiem.

### Veidu OID un Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skaitlisko un masīvu OID vienota kartēšana; tieši izmanto `anydb_pg_err::OidMap` un `SqlType`, neatkārtojot masīvu OID tabulu; `typlen` pārraksta fiksēta garuma veidus, `cstring` ir `-2`, bet `vector` — mainīga garuma.
- `DynamicOidMap`: apgūst publicētāja dinamiskos OID, pamatojoties uz kopēšanas plūsmas `Type ('Y')`, un abvirzienā atrod `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` un `vector` pēc OID vai veida nosaukuma.
- `encode_datum_text`, `encode_datum_binary`: veselus skaitļus ar `itoa` un peldošā komata skaitļus ar `zmij` ieraksta tieši izvades buferī.
- `encode_datum_typed`: atšķir `inet` un `cidr` teksta prefiksus un bināro `is_cidr` karogu atbilstoši kolonnas veidam; `timestamptz` tekstam pievieno `+00` nobīdi.
- `DecodeBuf`: teksta un bināro datu dekodēšana; tekstam un baitu virknēm tiek izmantots ieejas buferis, bet `numeric`, ekšapeidētam `bytea`, `vector` un binārajam `varbit` — iekšējais buferis.
- Ietver `bool`, visus veselo skaitļu garumus, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` un `numeric`.
- `pg_lsn` tiek dekodēts kā `Uint8`, `varbit` teksts tiek dekodēts kā `Text`; abiem nav neatkarīgu variantu tipā `Datum`.
- `timestamp` vērtība `infinity` un daudzdimensiju masīvi neatrodas tipa `Datum` izteikšanas diapazonā; tiek atgriezta kļūda `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: viendimensionālu masīvu teksta un binārie formāti; katra elementa kodēšana atbilstoši deklarētajam tipam.
- `encode_record_binary`, `decode_record_binary`: anonīma kompozīta tipa `record` (OID 2249) bināro lauku secība; lauku slodze saglabā nemainīti atbilstoši to tipiem, var ielikt tādu masīvu kā `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` masīvu (OID 2287) binārā pārraide abos virzienos; masīva galviņa un katra elementa garums tiek viennozīmīgi analizēti ar fiksēta garuma struktūrām.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fiksēta garuma struktūras, kurās izmantota lielendiana `I32`/`U32`; masīvu un kompozītu rekordu prefiksi vairs netiek manuāli sadalīti pēc baitu nobīdes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standarta OID konstantes tipiem `record`, `_record` un `unknown`; parametrs `unknown` gan teksta, gan binārajā formātā tiek piesaistīts kā teksts.

### SCRAM un MD5

- `ServerSecret`: analizē, ģenerē un izvada `SCRAM-SHA-256$<iterāciju skaits>:<sāls>$<StoredKey>:<ServerKey>`.
- Klients un serveris pirms PBKDF2 parolei piemēro SASLprep (RFC 4013); ja normalizācija nav iespējama, tiek izmantoti sākotnējie baiti, tāpat kā PostgreSQL.
- `ServerExchange`: servera trīssoļu rokasspiediens; `client_first` atgriež `server-first-message`, `client_final` pārbauda pierādījumu un atgriež `server-final-message`.
- `ClientExchange`: klienta rokasspiediens; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ģenerē PostgreSQL vecā formāta atbildi `md5(md5(password || user) || salt)`.

### Loģiskā replikācija

- `ReplMsg`: plūsmā `CopyBoth` — `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) un `HotStandbyFeedback` (`'h'`); kodēšanas laikā ārējā atzīme `CopyData` netiek iekļauta, un `parse` arī pieņem tā slodzi.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kā arī v2 plūstošie darījumi, v3 `BeginPrepare ('b')`/divu posmu darījumi un v4 paplašinājums `StreamAbort`; `Prepare` un `StreamPrepare` ir ar vienādu izkārtojumu, abi sākas ar `flag`. Kopš v2 plūstošie darījumi pēc `Message`/`Type`/`Relation` atzīmju baitiem uzreiz seko `xid`, un tiek nodrošināts `parse_in_stream`.
- `PgOutputVersion`: no `V1` līdz `V4`; v2/v3 versijās `StreamAbort` satur tikai `xid` un `subxid`, bet v4 pievieno `abort_lsn` un `abort_time`; kodēšana un dekodēšana stingri izvēlas izkārtojumu atbilstoši versijai.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` — četru kolonnu vērtību nulles kopēšanas aizņēmums no kadra bajtu.
- `PgLsn`: `X/YYYYYYYY` heksadecimālā attēlojums un parsēšana; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` norāda 2000-01-01 laikmeta nobīdi.
