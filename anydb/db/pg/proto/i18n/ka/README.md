# anydb_pg_proto

სუფთა Rust კოდეკი PostgreSQL v3 ბადის პროტოკოლისთვის: front-end და back-end შეტყობინებები, ბიდირექციონალური SCRAM-SHA-256 handshake, ტექსტური და ბინარული ფორმატები, რომლებიც `anydb_base::Datum`-თან ურწყლობენ, და `CopyBoth` და `pgoutput` v1–v4 კოდეკები ლოგიკური რეპლიკაციისთვის.

async runtime-ის დამოკიდებულება არ არსებობს, socket-ის მფლობელობა არ არის. შეტყობინებები პირდაპირ მიღებულ ბაითებს იძახიან; კოდირება caller-ის მიერ განხორციელებულ `WireBuf`-ში წერს, რასაც ქსელური სტარტეგია პირდაპირ pooled გამგზავნის ბუფერში შეიძლება ჩაწეროს და ნაწილობრივ სიგრძე ადგილზე შეავსოს. ფარმირებასა და კოალესცირებას ქსელური სტარტეგია უზრუნველყოფს; ეს crate მხოლოდ frame-ზე ბაითებისა და პარამეტრების რაოდენობას ახდენს.

გაფართოებული მოთხოვნებისთვის `Parse`-ის პარამეტრის OID-ები, `Bind`-ის პარამეტრის მნიშვნელობები და ფორმატის კოდები inline ინახება ჩვეულებრივ ზომებამდე (8 პარამეტრი, 2 ფორმატის კოდი); ამ სიებისთვის message-ზე heap ალოკაცია არ ხდება. Heap ალოკაცია მხოლოდ მაშინ ჩართება, როდესაც inline სიმრავლე გადააჭარბებს.

სტარტ-ფაზა მხარს უჭერს v3.0-დან v3.2-მდე: `CancelRequest`-ის და `BackendKeyData`-ის გასახსნელის სიგრძე მონაწილეთა სიგრძიდან წარმოიქმნება, და v3.2 შეიძლება 4-დან 256 ბაითამდე გასახსნელებს დაიტყობინებდეს. `PG19_PARAMETER_STATUS` სტანდარტულ პარამეტრებს აჩამოთვლის, რომლებსაც სერვერს PG 19 სტარტის დასრულების შემდეგ შეატყობინებელი აქვს.

## გამოყენება

### შეტყობინებები და ფარმები

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // სტარტ პარამეტრები builder-დან იძახიან; მათ encoding-ის დასრულებამდე ცოცხალი უნდა შენარჩუნდეთ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query და Sync ორი მიმეზოთებელი შეტყობინებაა; პარსერი მათ პირობითი თანმიმდევრობით იგივე ბაითის სექციდან ამოწერს
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // გაფართოებული მთლიანები ფიქსირებულ OID-სა და big-endian ბინარულ ფორმატს ი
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

მთლიანი მაგალითისთვის იხილეთ `examples/wire_round_trip.rs`.

დეკოდირებული შედეგები ორსახელს მიუთითებს შეყვანილ ბაიტებზე, ამიტომ წინა შეტყობინება უნდა გათავისუფლდეს მომდევნო დეკოდირებამდე.

### ავთენტიფიკაცია

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // პროდუქციულ პირობებში, ვერაიფიკატორი მოდის pg_authid-დან
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ფიქსირებული nonce აფარდებს პროცესს გამეორებადობას; სერვერები შეუძლიათ გადმოიყვანონ ServerExchange::random-ზე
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

მთლიანი მაგალითისთვის იხილეთ `examples/scram_handshake.rs`.

## API

### სტარტი და კლიენტი

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ში `secret` არის ორსახელი სრულიაზი სიგრძის შეზღუდვით 4-დან 256 ბაიტამდე. სტარტის პარამეტრები აჩენს `user`, `database`, `options` და `application_name` აკსესორებს.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: პროტოკოლის ვერსიის ნომრები; `SslRequest { direct }` აღნიშნავს პირდაპირ TLS მიერთებას, სადაც პირველი ბაიტი არის TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 სტარტის გალობის პარამეტრები.
- `StartupParamBuilder`: აკავშირებს `name\0value` პარამეტრულ წყვილებს; `StartupParam` ორსახელს მიუთითებს საკუთარ ბაიტურ იტერატორზე.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: განსაზღვრავს, საზოგადო `p` მონიშნელი უბრალო/MD5 პაროლად თუ SASL პასუხად ინტერპრეტირდება.

### სერვერი

- `BeMessage`: ყველა `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: სრული `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ველები.
- `SqlState`: ხუთსიმბოლოიანი SQLSTATE; ხშირი პირობები ხელმისაწვდომია ასოცირებული მუდმივების სახით; მოიცავს ტრანზაქციის დროის დასრულებას `25P04`, არააქტიური ტრანზაქციაში დროის დასრულებას `25P03`, ბლოკის მიუწვდომობას `55P03`, არააქტიური სესნის დროის დასრულებას `57P05`, შეცდომილ ტრანზაქციას `25P02`, მკვდარ წირკლს `40P01` და ოპერაციის აკრძალვას აქტიური ტრანზაქციაში `25001`.
- `FieldDescription`: სვეტის სახელი, ცხრილის OID, ატრიბუტის ნომერი, ტიპის OID, სიგანე, ტიპის მოდიფიკატორი და ფორმატი; `new_array` ქმნის ერთგანზომილებიან მასივის სვეტს, დაუბრუნებს `None`, როდესაც ელემენტის ტიპს არ აქვს მასივის OID.

### კოდირება და ზღვრები

- `WireBuf`: კოდირების სამიზნე ინტერფეისი; `Vec<u8>` არის ნაგულისხმობი რეალიზაცია; ქსელური საფეხური შეუძლია განახორციელოს იგი გაგზავნის ბუფერების პულისთვის, რათა პირდაპირ ჩაწერდეს შეტყობინებებს ბუფერში.
- `MAX_FRAME_LEN`: ნაგულისხმობი 64 MiB ჩარჩოს ზღვარი; ცხადი სიგრძე, რომელიც ამ ზღვარს აღემატება, უარყოფილად ითვლება.
- `MAX_UNAUTH_FRAME_LEN`: 16 KiB ჩარჩოს ზღვარი აუთენტიფიკაციის დასრულებამდე, რაც ღიზიან აუთენტიფიკებულ კავშირებს ზეზავს ბუფერის გამოყენების ზრდას.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: პარამეტრების, შედეგის სვეტებისა და მასივის ელემენტების რაოდენობის ზედა ზღვრები.
- `MAX_SASL_METHOD`: SASL მექანიზმების მაქსიმალური რაოდენობის ზღვარი ერთი აუთენტიფიკაციის მოთხოვნაში.
- `MAX_STARTUP_PACKET_LEN`: მაქსიმალური საწყისი პაკეტის ზომა, შეესაბამება PostgreSQL-ის 10 000 ბაიტს.

### ტიპის OIDs და Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: სკალარული და მასივის OID-ების გაერთიანებული მაპინგი; პირდაპირ იყენებს `anydb_pg_err::OidMap`-ს და `SqlType`-ს, აუქრობს დუბლური მასივის OID ცხრილის შენახვას; `typlen` მოიცავს ფიქსირებული სიგანის ტიპებს, `cstring` არის `-2`, `vector` არის ცვლადი სიგანის.
- `DynamicOidMap`: იგებს დინამიურ OID-ებს გამომშვებლისგან `Type ('Y')` საფუძველზე რეპლიკაციის ნაკადში; მხარდაჭერს ორმხრივ ძებნას OID-ით ან ტიპის სახელით `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` და `vector`-ისთვის.
- `encode_datum_text`, `encode_datum_binary`: მთელი რიცხვები იწერება `itoa`-ს მეშვეობით, ხოლო ფლოტები — `zmij`-ის მეშვეობით, პირდაპირ გამოსავალ ბუფერში.
- `encode_datum_typed`: სვეტის ტიპის მიხედვით განასხვავებს ტექსტურ პრეფიქსსა და ბინარულ `is_cidr` დროშას `inet`-სა და `cidr`-ს შორის; `timestamptz`-ის ტექსტს უმატებს `+00` ოფსეტს.
- `DecodeBuf`: ტექსტური და ბინარული დეკოდირება; ტექსტური და ბაიტური სტრიქონები სესხულობენ შემავალი მონაცემებიდან, ხოლო `numeric`, ესკაპირებული `bytea`, `vector` და ბინარული `varbit` — შიდა ბუფერიდან.
- მოიცავს `bool`-ს, მთელი რიცხვების ყველა სიგანეს, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` და `numeric`.
- `pg_lsn` დეკოდირდება `Uint8`-ად, ხოლო `varbit`-ის ტექსტი — `Text`-ად; არცერთს არ აქვს გამოყოფილი ვარიანტი `Datum`-ში.
- `timestamp`-ისთვის `infinity` და მრავალგანზომილებიანი მასივები `Datum`-ის გამოსახვის დიაპაზონს სცდება; ბრუნდება `Unsupported` შეცდომა.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ერთგანზომილებიანი მასივების ტექსტური და ბინარული ფორმატები, რომლებიც თითოეულ ელემენტს მისი გამოცხადებული ტიპის მიხედვით აკოდირებს.
- `encode_record_binary`, `decode_record_binary`: ანონიმური კომპოზიტური `record`-ის (OID 2249) ბინარული ველების მიმდევრობა; ველების მონაცემები თავისი ტიპების შესაბამისად უცვლელად ინახება, ხოლო `text[]`-ის მსგავსი მასივები შეიძლება ჩაშენებული იყოს.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` მასივების (OID 2287) ბინარული ორმხრივი გარდაქმნა; მასივის სათაური და თითოეული ელემენტის სიგრძე ერთგვაროვნად იშიფრება ფიქსირებული ზომის სტრუქტურით.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` ფიქსირებული ზომის სტრუქტურები, რომლებიც იყენებენ დიდ-ენდიან `I32`/`U32`-ს; მასივისა და კომპოზიტური ჩანაწერის პრეფიქსები აღარ იჭრება ხელით ბაიტური ოფსეტით.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: სტანდარტული OID მუდმივები `record`-ისთვის, `_record`-ისა და `unknown`-ისთვის; `unknown` პარამეტრები ტექსტად იბმება როგორც ტექსტურ, ისე ბინარულ ფორმატებში.

### SCRAM და MD5

- `ServerSecret`: აანალიზებს, აგენერირებს და გამოსცემს `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`-ს.
- როგორც კლიენტი, ისე სერვერი პაროლზე PBKDF2-მდე SASLprep-ს (RFC 4013) აყენებს; თუ ნორმალიზაცია შეუძლებელია, PostgreSQL-ის შესაბამისად უბრალო ბაიტებზე დაბრუნდება.
- `ServerExchange`: სერვერის მხრიდან სამსაფეხურიანი ხელის ჩამორთმევა; `client_first` აბრუნებს `server-first-message`-ს, `client_final` ამოწმებს მტკიცებულებას და აბრუნებს `server-final-message`-ს.
- `ClientExchange`: კლიენტის მხრიდან ხელის ჩამორთმევა; `first`, `final_message`, `verify_server_final`.
- `md5_password`: გენერირებს ლეგასი PostgreSQL-ის `md5(md5(password || user) || salt)` პასუხს.

### ლოგიკური რეპლიკაცია

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) და `HotStandbyFeedback` (`'h'`) `CopyBoth` ნაკადზე; კოდირება იგნორირებს გარე `CopyData` მარкерს, ხოლო `parse` ანალოგიურად იღებს მტოვარს.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, გარდა ამისა v2 სტრიმინგული ტრანზაქციები, v3 `BeginPrepare ('b')`/ორფაზიანი და v4 გაფართოებული `StreamAbort`; `Prepare` და `StreamPrepare` იზიარებენ ერთსა და იგივე განლაგებას, ორივე იწყება `flag`-ით. v2-დან, სტრიმინგული ტრანზაქციები ათავსებენ `xid`-ს პირდაპირ `Message`/`Type`/`Relation` მარკერული ბაითის შემდეგ, ხოლო `parse_in_stream` მოწოდებულია.
- `PgOutputVersion`: `V1`-დან `V4`-მდე; `StreamAbort` v2/v3-ში შეიცავს მხოლოდ `xid`-ს და `subxid`-ს, v4-ში მატებულია `abort_lsn` და `abort_time`; კოდირება და დეკოდირება მკაცრად აირჩევს განლაგებას ვერსიის მიხედვით.
- `TupleData`, `TupleValue`, `OldTuple`: frame-ის ბაიტების კოპიირების გარეშე ვორენგი ოთხი სვეტის მნიშვნელობის ტიპისთვის: `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: `X/YYYYYYYY`-ის მე-16 ჯერადობითი გამოსახვა და პარსი; `PG_EPOCH_UNIX_MICRO` და `PG_EPOCH_UNIX_DAY` აწარმოებენ 2000-01-01 ეპოქიდან გადახრილებს.
