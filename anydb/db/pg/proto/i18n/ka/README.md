# anydb_pg_proto

სუფთა Rust-ით აწყობილი PostgreSQL v3 კაბელის პროტოკოლის კოდ-დეკოდერი: მხარს უჭერს წინა და უკანა მხარის შეტყობინებებს, ორმხრივ SCRAM-SHA-256 ხელის ჩამოძრახვას, ტექსტურ და ბინარულ ფორმატებს, რომლებიც ურთიერთქმედებენ `anydb_base::Datum`-თან, და `CopyBoth` და `pgoutput` v1–v4 კოდ-დეკოდერებს ლოგიკური რეპლიკაციისთვის.

არ დამოკიდებულია ასინქრონულ რანტაიმზე, socket-ის მფლობელობას არ ინახავს. შეტყობინებები პირდაპირ იღებენ მინიშნებას მიღებულ ბაიტებზე; კოდირება იწერება მოწოდებლის მიერ განხორციელებულ `WireBuf`-ში, ქსლის მთასო შეიძლება პირდაპირ ჩაწეროს პულის გამოგზავნის ბაფერში და ადგილზე შეავსოს 4-ბაიტიანი სიგრძის მინდვრი. ჩარჩოვანა და გაერთიანება ქსლის მთასო ამუშავებს; ამ კრატმა მხოლოდ თითოეული ჩარჩოს ბაიტებისა და პარამეტრების რაოდენობას აკონტროლებს.

გაფართოებული მოთხოვნებისთვის, `Parse`-ის პარამეტრების OID-ები, `Bind`-ის პარამეტრების მნიშვნელობები და ფორმატის კოდები სტანდარტული ზომების მიხედვით ინლინ-გაზრდილია (8 პარამეტრი, 2 ფორმატის კოდი); ეს სიები არ ახორციელებს ჰეპის გამოყოფას თითოეული შეტყობინებისთვის. ჰეპის გამოყოფა მხოლოდ ინლინ-სიმცირის გადაწევას იწვევს.

ჩართვის ეტაპი მხარს უჭერს v3.0-დან v3.2-მდე: `CancelRequest`-ისა და `BackendKeyData`-ის გასაღების სიგრძე კაბელის სიგრძიდან იკითხება, v3.2 იტანს 4-დან 256 ბაიტამდე გასაღებს. `PG19_PARAMETER_STATUS`-ში სპეციფიკირებულია სტანდარტული პარამეტრები, რომლებსაც სერვერს PG 19 ჩართვის დასრულების შემდეგ აცნობებლად უნდა წარუყენოს.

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
  // ჩართვის პარამეტრები იღებენ მინიშნებას builder-ზე; კოდირების დასრულებამდე უნდა იყოს მხარდაჭერილი
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // `Query` და `Sync` ორი მიმდევრობითი შეტყობინებაა; პარსერი ერთი და იმავე ბაიტების კვეთიდან თანმიმდევრობით ამოიღებს
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // გაფართოებული მთელი რიცხვები მუდმივ OID-სა და big-endian ბინარულ ფორმატს იყენებენ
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

სრული მაგალითისთვის ნახეთ `examples/wire_round_trip.rs`.

დეკოდირების შედეგი იღებს მინიშნებას შემოსავლის ბაიტებზე, ამიტომ შემდეგი პარსინგამდე წინა შეტყობინება უნდა დაეხარჯოს.

### ავთენტიფიკაცია

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // წარმოებაში, ვერიფიკატორი `pg_authid`-დან მოდის
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // მუდმივი nonce უზრუნველყოფს გამთვიმყოფილობას; სერვერს შეუძლია გადართოს `ServerExchange::random`-ზე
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

სრული მაგალითისთვის ნახეთ `examples/scram_handshake.rs`.

## API

### სტარტი და კლიენტი

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ში `secret` მინიშნებით მიღებული კვეთაა, სიგრძის ზღვარი 4-დან 256 ბაიტამდე. ჩართვის პარამეტრები გამოაქვს `user`, `database`, `options` და `application_name` აკსესორები.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: პროტოკოლის ვერსიის ნომრები; `SslRequest { direct }` აღნიშნავს პირდაპირ TLS კავალს, რომლის პირველი ბაიტი TLS ClientHello-აა.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 სტარტის გალობის პარამეტრები.
- `StartupParamBuilder`: აკოწორებს `name\0value` პარამეტრის წყლებს; `StartupParam` იღებს მინიშნებას მის ბაიტების იტერატორზე.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: განსაზღვრავს, იქნება თუ არა საერთო `p` მარკერი ამოხსნილი, როგორც სუფთა/MD5 პაროლი ან SASL პასუხი.

### სერვერი

- `BeMessage`: შეიცავს ყველა `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: სრული `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` მინდვრები.
- `SqlState`: ხუთ-ბაიტიანი SQLSTATE; სიჩქარითი პირობები დაკავშირებული მუდმივების სახითაა მიწოდებული; მოიცავს ტრანზაქციის დროის გადამალას `25P04`, დუმილის ტრანზაქციის დროის გადამალას `25P03`, ბლოკის მიუწვდომობას `55P03`, დუმილის სესიის დროის გადამალას `57P05`, ტრანზაქციის გაუქმებას `25P02`, მკვდარ წერს `40P01` და აქტიურ ტრანზაქციაში აკრძალულ ოპერაციას `25001`.
- `FieldDescription`: სვეტის სახელი, ცხრილის OID, ატრიბუტის ნომერი, ტიპის OID, სიგანე, ტიპის მოდისფიკატორი და ფორმატი; `new_array` ქმნის ერთგანზომილებიან მასივის სვეტს, დაბრუნებს `None`-ს, თუ ელემენტის ტიპს არ აქვს მასივის OID.

### კოდირება და ზღვრები

- `WireBuf`: კოდირების მიზნის ინტერფეისი; `Vec<u8>` არის ნაგულისხმევი განხორციელება; ქსლის მთასო შეიძლება განახორციელოს ეს ინტერფეისი პულის გამოგზავნის ბაფერებისთვის, რომ შეტყობინებები პირდაპირ ბაფერში ჩაწეროს.
- `MAX_FRAME_LEN`: თითოეული ჩარჩოს ნაგულისხმევი ზღვარი 64 MiB; აღნიშნული სიგრძე, რომელიც ამ ზღვარს აღემატება, უარდება.
- `MAX_UNAUTH_FRAME_LEN`: ავთორიზაციის დასრულებამდე თითოეული ჩარჩოს ზღვარი 16 KiB, რაც უაღმერთო კავალისგან ბაფერის გამოყენების გაზრდას ხელს უშლის.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: პარამეტრების, შედეგის სვეტებისა და მასივის ელემენტების რაოდენობის ზედა საზღვრები.
- `MAX_SASL_METHOD`: ერთ ავთორიზაციის მოთხოვნაში გამოცხადებული SASL მექანიზმების რაოდენობის ზედა საზღვარი.
- `MAX_STARTUP_PACKET_LEN`: ჩართვის პაკეტის მაქსიმალური ზომა, PostgreSQL-ის 10000 ბაიტთან ერთი.

### ტიპის OIDs და Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: სკალარული და მასივის OID-ების ერთიებრივი მაპინგი, პირდაპირ იყენებს `anydb_pg_err::OidMap`-სა და `SqlType`-ს, არ არის საჭირო გამეორებული მასივის OID ცხრილის მართვა; `typlen` ფარავს მუდმივი სიგრძის ტიპებს, `cstring` არის `-2`, `vector` არის ცვლადი სიგრძის.
- `DynamicOidMap`: რეპლიკაციის ნაკადში `Type ('Y')`-ის საფუძველზე გამომცემლისგან სწავლობს დინამიურ OID-ებს; მხარს უჭერს `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` და `vector` ტიპების ორმხრივ ძიებას OID-ის ან ტიპის სახელის მიხედვით.
- `encode_datum_text`, `encode_datum_binary`: მთელი რიცხვები `itoa`-ს, ხოლო ათწილადები `zmij`-ს მეშვეობით პირდაპირ იწერება გამომავალ ბუფერში.
- `encode_datum_typed`: სვეტის ტიპის მიხედვით განასხვავებს `inet`-ისა და `cidr`-ის ტექსტურ წინართებს და ბინარულ `is_cidr` ნიშანს; `timestamptz`-ის ტექსტს ამატებს `+00` ოფსეტს.
- `DecodeBuf`: ტექსტური და ბინარული დეკოდირება; ტექსტი და ბაიტების სტრიქონები იღება შემავალი მონაცემებიდან, ხოლო `numeric`, ესკეიპირებული `bytea`, `vector` და ბინარული `varbit` — შიდა ბუფერიდან.
- მოიცავს `bool`, მთელი რიცხვების ყველა სიგანეს, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` და `numeric`.
- `pg_lsn` დეკოდირდება `Uint8`-ად, `varbit`-ის ტექსტი `Text`-ად; ორივეს `Datum`-ში განსაკუთრებული ვარიანტი არ გააჩნია.
- `timestamp`-ის `infinity` და მრავალგანზომილებიანი მასივები აღემატება `Datum`-ის გამოსახვით შესაძლებლობებს; დაბრუნდება `Unsupported` შეცდომა.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ერთგანზომილებიანი მასივების ტექსტური და ბინარული ფორმატები; თითოეული ელემენტი კოდირდება მისი დეკლარირებული ტიპის მიხედვით.
- `encode_record_binary`, `decode_record_binary`: ანონიმური კომპოზიტური ტიპის `record` (OID 2249) ბინარული ველების მიმდევრობა; თითოეული ველის მონაცემები ინახება თავის ტიპში უცვლელად, `text[]`-ის მსგავსი მასივები შეიძლება ჩაშენდეს.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` მასივის (OID 2287) ბინარული წრე; მასივის თავი და თითოეული ელემენტის სიგრძე ერთიანად იპარსება ფიქსირებული ზომის სტრუქტურების მეშვეობით.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: დიდბაიტოვანი `I32`/`U32`-ის მქონე `zerocopy` ფიქსირებული ზომის სტრუქტურები; მასივებისა და კომპოზიტური ჩანაწერების წინარტები აღარ იჭრება ხელით ბაიტის ოფსეტებით.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` და `unknown` ტიპების სტანდარტული OID მუდმივები; `unknown` პარამეტრი ტექსტურ და ბინარულ ფორმატებშიც ტექსტად არის დაკავშირებული.

### SCRAM და MD5

- `ServerSecret`: ანალიზებს, წარმოქმნის და გამოსცემს `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- კლიენტი და სერვერი PBKDF2-ის შესრულებამდე პაროლს SASLprep-ის (RFC 4013) ნორმალიზაციას ავლენენ; თუ ნორმალიზაცია შეუძლებელია, საწყის ბაიტებზე გადადიან, რაც PostgreSQL-ის ქცევას შეესაბამება.
- `ServerExchange`: სამეტაპიანი სერვერული ხელის შეკრა; `client_first` აბრუნებს `server-first-message`-ს, `client_final` ამოწმებს დამტკიცებას და აბრუნებს `server-final-message`-ს.
- `ClientExchange`: კლიენტის მხრიდან ხელის ჩამორთმევა; `first`, `final_message`, `verify_server_final`.
- `md5_password`: წარმოქმნის PostgreSQL-ის ძველი ვერსიის `md5(md5(password || user) || salt)` პასუხს.

### ლოგიკური რეპლიკაცია

- `ReplMsg`: `CopyBoth` ნაკადის `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) და `HotStandbyFeedback` (`'h'`); კოდირებისას გარე `CopyData` მარკირება გამოტოვდება, ხოლო `parse` ამ ტვირთსაც იღებს.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, აგრეთვე v2 ნაკადური ტრანზაქციები, v3 `BeginPrepare ('b')`/ორფაზიანი დამტკიცება და v4-ის გაფართოებული `StreamAbort`; `Prepare` და `StreamPrepare` ერთსა და იმავე განლაგებას იზიარებენ, ორივე `flag`-ით იწყება. v2-დან ნაკადური ტრანზაქციები `xid`-ს `Message`/`Type`/`Relation` მარკირების ბაიტების შემდეგ ათავსებენ და `parse_in_stream`-საც უზრუნველყოფენ.
- `PgOutputVersion`: `V1`-დან `V4`-მდე; `StreamAbort` v2/v3-ში მხოლოდ `xid`-სა და `subxid`-ს შეიცავს, v4-ში დამატებულია `abort_lsn` და `abort_time`; კოდირება და დეკოდირება განლაგებას მკაცრად ვერსიის მიხედვით ირჩევს.
- `TupleData`, `TupleValue`, `OldTuple`: სვეტის მნიშვნელობების ოთხი ტიპის — `'n'`, `'u'`, `'t'`, `'b'` — ჩარჩოს ბაიტები ნულკოპიურად იღება.
- `PgLsn`: `X/YYYYYYYY`-ის ჰექსადეციმალური წარმოდგენა და ანალიზი; `PG_EPOCH_UNIX_MICRO` და `PG_EPOCH_UNIX_DAY` უზრუნველყოფს 2000-01-01 ეპოქის მიმართ ოფსეტებს.
