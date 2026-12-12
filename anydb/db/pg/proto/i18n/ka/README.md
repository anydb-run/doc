# anydb_pg_proto

PostgreSQL v3 მისიონერული პროტოკოლის სახელოს Rust-ის კოდექი: კლიენტური და სერვერული შეტყობინებები, SCRAM-SHA-256 ორმხრივი ხელშეკრულება, `anydb_base::Datum`-თან დაკავშირებული ტექსტური და ბინარული ფორმატები, ლოგიკური რეპლიკაციისთვის საჭირო `CopyBoth` და `pgoutput` v1–v4 კოდირება-დეკოდირება.

ანსინქრონულ რუნთაიმზე არ არის დამოკიდებული, სოკეტს არ ინახავს. შეტყობინებები პირდაპირ მიღებულ ბაითებს ზის; კოდირება მწოდნის მიერ განხორციელებულ `WireBuf`-ში წერს, ქსელური ფენა პირდაპირ პულშირებული გაგზავნის ბლოკში წერს და ადგილზე ოთხბაითი სიგრძეს ავსებს. ფრაგმენტაცია და პაკეტების შეკრება ქსელური ფენის საზრუნოა; ამ კრეიტს მხოლოდ ერთი ფარმის ბაითებისა და პარამეტრების რაოდენობის კონტროლი აქვს.

გაფართოებული კითხვის `Parse` პარამეტრის OID-ები, `Bind` პარამეტრის მნიშვნელობები და ფორმატის კოდე ჩვეულებრივ სიდიდესთვის პირდაპირ ინლაინად ინახება (8 პარამეტრი, 2 ფორმატის კოდი); ყოველ შეტყობინებაში ამ სიებისთვის ცალკე ჰეპ მეხსიერება არ მუშავდება; ჰეპზე გადასვლა მხოლოდ ინლაინის ტევრზე გაუჭარბების შემთხვევაში ხდება.

საწყისი ეტაპი მხარს უჭერს v3.0-დან v3.2-მდე: `CancelRequest` და `BackendKeyData` გასაღების სიგრძე მისიონერული სიგრძით იკვეთება; v3.2 4-დან 256 ბაითამდე გასაღებსიტანს. `PG19_PARAMETER_STATUS` PG 19-ის საწყისი პროცესის დასრულების შემდეგ სტანდარტულ პარამეტრებს აჩვენებს.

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
  // საწყისი პარამეტრები ბილდერს ზის; კოდირების დასრულებამდე მისი გადარჩენა აუცილებელია
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // ქვერი და Sync ერთმანეთთან ახლოს მდებარე ორი შეტყობინებაა; დეკოდერი ერთსა და იმავე ბაითების სეგმენტიდან თანმიმდევრობით ამოიღებს
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // გაფართოებული მთელი რიცხვები ფიქსირებული OID-ისა და big-endian ბინარული ფორმატის გამოყენებით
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

სრული მაგალითი `examples/wire_round_trip.rs`-შია.

დეკოდირების შედეგი შესვლის ბაითებს ზის, ამიტომ შემდეგი დეკოდირებამდე წინა შეტყობინება უნდა გავცილდე.

### ავთენტიფიკაცია

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // რეალური დეპლომენტში verifier pg_authid-დან მოდის
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ფიქსირებული nonce გამეორების გასაადვილებლად; სერვერი შეუძლია გამოიყენოს ServerExchange::random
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

სრული მაგალითი `examples/scram_handshake.rs`-შია.

## ინტერფეისი

### საწყისი პროცესი და კლიენტი

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ის `secret` ველი ზისლური სლისია, სიგრძის შეზღუდვა 4-დან 256 ბაითამდე. საწყისი პარამეტრები `user`, `database`, `options`, `application_name` აკსესორებს სთავაზობს.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: პროტოკოლის ვერსიის ნომრები; `SslRequest { direct }` მითითებაა პირდაპირი TLS კავშირის შესახებ, სადაც პირველი ბაითი TLS ClientHello-ია.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19-ის საწყისი მოლაპარაკების პარამეტრები.
- `StartupParamBuilder`: `name\0value` პარამეტრული წყვილების კონკატენაცია; `StartupParam` მის ბაითებს ზისლურ იტერაციას ახდენს.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: საერთო `p` მარკერით არჩევს, ტექსტური/MD5 პაროლი თუ SASL რეაქცია იქნება დეკოდირებული.

### სერვერი

- `BeMessage`: ყველა `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: სრული `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ველები.
- `SqlState`: ხუთბაითი SQLSTATE; ხშირად გამოყენებული პირობები კავშირული მუდმივებითაა წარმოდგენილი; მოიცავს ტრანზაქციის დედლინის `25P04`, იდეალური ტრანზაქციის დედლინის `25P03`, ჩკერის მიუწვდენლობის `55P03`, იდეალური სესიის დედლინის `57P05`, ვარგისი ტრანზაქციის `25P02`, დედლოკის `40P01` და აქტიური ტრანზაქციის ფარგლებში აკრძალული ოპერაციის `25001`.
- `FieldDescription`: სვეტის სახელი, ცხრილის OID, ატრიბუტის ნომერი, ტიპის OID, სიგანე, ტიპის მდერნა და ფორმატი; `new_array` ერთგანზომილებიან მასივის სვეტს ქმნის, თუ ელემენტის ტიპს არ აქვს მასივის OID, აბრუნებს `None`-ს.

### კოდირება და შეზღუდვები

- `WireBuf`: კოდირების სამიზნე ინტერფეისი, `Vec<u8>` ნაგულისხმევი განხორციელებაა; ქსელური ფენა პულშირებული გაგზავნის ბლოკისთვის შეუძლია მისი განხორციელება, რითაც შეტყობინებები პირდაპირ გაგზავნის ბლოკში წერება.
- `MAX_FRAME_LEN`: ნაგულისხმევი ერთი ფარმის ზედა ზღვარი 64 MiB; მითითებული სიგრძე ზედა ზღვარზე მეტი იყოს, უარდება.
- `MAX_UNAUTH_FRAME_LEN`: ავთენტიფიკაციის დასრულებამდე ერთი ფარმის ზედა ზღვარი 16 KiB, რათა უავთენტიფიცირებულმა კავშირმა ბუფერის გადიდება არ გამოიწვიოს.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: პარამეტრების, შედეგის სვეტებისა და მასივის ელემენტების რაოდენობის ზედა ზღვრები.
- `MAX_SASL_METHOD`: ერთი ავთენტიფიკაციის მოთხოვნაში გამოცხადებული SASL მექანიზმების რაოდენობის ზედა ზღვარი.
- `MAX_STARTUP_PACKET_LEN`：სტარტის პაკეტის მაქსიმალური ზომა, რომელიც შეესაბამება PostgreSQL-ის 10000 ბაიტს.

### ტიპის OID და Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：სკალარული და მასივური OID-ების ერთიანი ზედსახეობა, პირდაპირ იყენებს `anydb_pg_err::OidMap`-ს და `SqlType`-ს, არ ინარჩუნებს დუბლირებულ მასივური OID-ის ცხდას; `typlen` ფარავს მუდმივი სიგრძის ტიპებს, `cstring` არის `-2`, `vector` არის ცვლადი სიგრძის.
- `DynamicOidMap`：კოპირების ნაკადში `Type ('Y')`-ის დახმარებით დინამიურად აღმოაჩენს გამომქვეყნებელი მხარის OID-ს, ორმხრივად მოძებნის `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` და `vector`-ს OID-ით ან ტიპის სახელით.
- `encode_datum_text`、`encode_datum_binary`：მთელი რიცხვები `itoa`-ს, მცურავი რიცხვები `zmij`-ს პირდაპირ ეწერება გამოსავალ ბუფერში.
- `encode_datum_typed`：სვეტის ტიპის მიხედვით განსხვავებს `inet`-სა და `cidr`-ს ტექსტურ ზებოროსსა და ბინარულ `is_cidr` ფაგს; `timestamptz`-ის ტექსტს ემატება `+00` გადახრილობა.
- `DecodeBuf`：ტექსტური და ბინარული დეკოდირება; ტექსტი და ბაიტების სტრინგი პარაგს შემოსვლაზე, `numeric`, გადახაზული `bytea`, `vector` და ბინარული `varbit` პარაგს შიდა ბუფერზე.
- ფარავს `bool`, ყველა მთელი სიგრძის ტიპს, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` და `numeric`-ს.
- `pg_lsn` დეკოდირდება `Uint8`-ად, `varbit` ტექსტი დეკოდირდება `Text`-ად, ორივეს `Datum`-ში არ აქვს დამოუკიდებელი ვარიანტი.
- `timestamp`-ის `infinity` და მრავალგანზომილებიანი მასივები `Datum`-ის გამოსახვის დიაპაზონის გარეთაა, დაბრუნდება `Unsupported` შეცდომა.
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：ერთგანზომილებიანი მასივის ტექსტური და ბინარული ფორმატი, ელემენტ-ელემენტად კოდირება განცხადებულ ტიპს მივლინებით.
- `encode_record_binary`、`decode_record_binary`：ანიონური კომპოზიტური `record`-ის (OID 2249) ბინარული ველის სეკვენცია, ველის მუხტი ინარჩუნება მისი ტიპის მიხედვით უცვლელად, შესაძლებელია ჩასმული იყოს `text[]` და სხვა მასივები.
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` მასივის (OID 2287) ბინარული რაუნდ-ტრიპი, მასივის სათაური და თითოეული ელემენტის სიგრძე მუდმივი სიგრძის სტრუქტურაში ედუქრდება.
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` მუდმივი სიგრძის სტრუქტურები, იყენებენ ბიგ-ენდიანი `I32`/`U32`-ს, მასივისა და კომპოზიტური რეკორდის ზებოროსები აღარ იკვეცება ხელით ბაიტის გადახრილობის მიხედვით.
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`, `_record` და `unknown`-ის სტანდარტული OID მნიშვნობრივები; `unknown` პარამეტრი ტექსტურ და ბინარულ ფორმატებშიც ტექსტად მიერთდება.

### SCRAM და MD5

- `ServerSecret`：`SCRAM-SHA-256$<იტერაციის რაოდენობა>:<მარილი>$<StoredKey>:<ServerKey>`-ის პარსინგი, გენერაცია და გამოქვეყნება.
- კლიენტი და სერვერი PBKDF2-ის წინ პაროლს ზოდავს SASLprep-ს (RFC 4013); ნორმალიზაცია შეუძლებელია, დაბრუნდება მთავარი ბაიტები, რაც შეესაბამება PostgreSQL-ის ქცევას.
- `ServerExchange`：სერვერული სამნაბიჯიანი ჰენშეიკი; `client_first` დაბრუნებს `server-first-message`-ს, `client_final` ვალიდირებს ამალავს და დაბრუნებს `server-final-message`-ს.
- `ClientExchange`：კლიენტი ჰენშეიკი; `first`, `final_message`, `verify_server_final`.
- `md5_password`：გამოიმუშავებს PostgreSQL-ის ძველ სტილის `md5(md5(password || user) || salt)` პასუხს.

### ლოგიკური კოპირება

- `ReplMsg`：`CopyBoth` ნაკადზე `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) და `HotStandbyFeedback` (`'h'`); კოდირებისას გარე `CopyData` მარკერი არ არის, `parse`-იც მის მუხტს იღებს.
- `PgOutputMsg`：`Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ასევე v2 ნაკადური ტრანზაქციები, v3 `BeginPrepare ('b')`/ორფაზიანი და v4 გაფართოებული `StreamAbort`; `Prepare` და `StreamPrepare` ერთი და იგივე სტრუქტურისაა, ორივე `flag`-ით იწყება. v2-დან ნაკადური ტრანზაქციები `Message`/`Type`/`Relation` მონიშნო ბაიტის შემდეგ `xid`-ს მოსდის და შეთავაზებულია `parse_in_stream`.
- `PgOutputVersion`：`V1`-დან `V4`-მდე; `StreamAbort` v2/v3-ში მხოლოდ `xid` და `subxid`-ს შეიცავს, v4-ში ემატება `abort_lsn` და `abort_time`, კოდირება/დეკოდირება მკაცრად ვერსიის მიხედვით აირჩევს სტრუქტურას.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` — ოთხი ტიპის სვეტის მნიშვნელობის ნულ-კოპიური წასაღები ჩარჩოს ბაიტები.
- `PgLsn`: `X/YYYYYYYY` — ჰექსადეციმალური წარმოდგენა და დეკოდირება; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` — 2000-01-01 ეპოქის ოფსეტები.
