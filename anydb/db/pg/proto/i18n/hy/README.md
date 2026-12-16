# anydb_pg_proto

Մաքուր Rust կոդեկ PostgreSQL v3-ի լարային պրոտոկոլի համար: front-end և back-end հաղորդագրություններ, երկկողմանի SCRAM-SHA-256 ձեռնարկ, տեքստային և երկուական ձևավորումներ, որոնք փոխադարձապես աշխատում են `anydb_base::Datum`-ի հետ, ինչպես նաև `CopyBoth` և `pgoutput` v1–v4 կոդեկները լոգիկական փոխանցման համար:

Առանց async ռաունթային ժամանակի, առանց արտադրականության: Հաղորդագրությունները ուղղակիորեն փոխադարձ են ընդունված բայթների հետ; կոդավորումը գրում է օգտատիրոջ կողմից իրականացված `WireBuf`-ում, որը ցանցային շերտը կարող է ուղղակիորեն գրել բաժանված արտագրական հոսքերում և տեղում լցնել չորս բայթանոց երկարությունը: Շրջագծումը և միացումը մշակվում են ցանցային շերտով: այս փաթեթը միայն ստուգում է յուրաքանչյուր շրջագծի բայթերի և պարամետրերի քանակը:

Չափային հարցումների համար `Parse` պարամետրերի OID-երը, `Bind` պարամետրերի արժեքները և ձևավորման կոդերը պահվում են ուղղակիորեն սովորական չափերի մինչև (8 պարամետր, 2 ձևավորման կոդ): այս ցանկերի համար յուրաքանչյուր հաղորդագրության հատկանցում չի կատարվում: Հատկանցումը գործարկվում է միայն, երբ ուղղակի տարածքը գերազանցվում է:

Գործարկման փուլը աջակցում է v3.0-ից մինչև v3.2: `CancelRequest` և `BackendKeyData` բանալիների երկարությունը վերլուծվում է լարային երկարությունից, և v3.2-ը կարող է անհավատել 4-ից 256 բայթանոց բանալիներ: `PG19_PARAMETER_STATUS`-ը ցուցում է ստանդարտ պարամետրերը, որոնք սերվերը պետք է հաշվետվի PG 19-ի գործարկումից հետո:

## Կիրառում

### Հաղորդագրություններ և Շրջագծեր

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Գործարկման պարամետրերը փոխադարձ են builder-ից: դրանք պետք է մնան ապրող մինչև կոդավորման ավարտը
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query և Sync-ը երկու կից հաղորդագրություններ են: վերլուծիչը դրանք հաջորդապես անհավատում է նույն բայթային փաթեթից
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Չափային ամբողջ թվերը օգտագործում են նվազեցված OID և մեծ-ստորին երկուական ձևավորում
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

Տե՛ս `examples/wire_round_trip.rs`-ը լրիվ օրինակի համար։

Զիգծված արդյունքները հղումներ են մուտքի բայթերին, ուստի նախորդ հաղորդագրությունը պետք է հրա՛ջվել հաջորդ վերլուծման առաջ։

### Նույնականացում

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Գործնականում վերիֆիկատորը հաճախ գալիս է pg_authid-ից
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Փոխանցված nonce-ը ապահովում է վերարտադրելիությունը. սերվերները կարող են անցնել ServerExchange::random-ի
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

Տե՛ս `examples/scram_handshake.rs`-ը լրիվ օրինակի համար։

## ԱՊԻ

### Գործարկում և Առաջնային մաս

- `FeStartupPacket`-ը՝ `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ի մեջ `secret`-ը փոխառված կտոր է՝ 4-ից 256 բայթ երկարությամբ սահմանափակմամբ։ Գործարկման պարամետրերը բացահայտում են `user`, `database`, `options` և `application_name` հասանելիությունները։
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`՝ մարտահղումի տարբերակների համարներ; `SslRequest { direct }` նշանակում է ուղղակի TLS կապ, որտեղ առաջին բայթը TLS ClientHello-ն է։
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`՝ PG 19 գործարկման բանակցային պարամետրեր։
- `StartupParamBuilder`-ը՝ միացնում է `name\0value` պարամետրերի զույգերը; `StartupParam`-ը փոխառում է իր բայթերի իտերատորը։
- `FeMessage`-ը՝ `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`։
- `AuthKind`-ը՝ ընտրում է, թե ընդհանուր `p` նշանը մեկնաբանվի որպես սովորական/MD5 պարոլ, թե SASL պատասխան։

### Հետադարձ հատված

- `BeMessage`՝ բոլոր `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` տարբերակները։
- `ErrorResponse`՝ ամբողջական `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` դաշտեր։
- `SqlState`՝ հինգբայթանոց SQLSTATE; տարածված պայմանները հասանելի են որպես արդյունավոր հաստատուններ; ներառում է գործընթացի ժամկետանցումը `25P04`, անգործ ակտիվ գործընթացի ժամկետանցումը `25P03`, թարգավորման չհասանելիությունը `55P03`, անգործ նիստի ժամկետանցումը `57P05`, անհաջող գործընթացը `25P02`, մեռուցիչ լոկերը `40P01` և ակտիվ գործընթացում արգելված գործողությունը `25001`։
- `FieldDescription`՝ սյունակի անվանումը, tabli OID, հատկանիշի համարը, տիպի OID, լայնությունը, տիպի փոխարկիչը և ձևաչափը; `new_array`-ը մեկչափ զանգվածի սյունակ է, որը կանչում է `None`, երբ տարրի տիպը չունի զանգվածի OID։

### Կոդավորում և սահմանափակումներ

- `WireBuf`՝ կոդավորման նպատակային ինտերֆեյս; `Vec<u8>`-ը չկարգավորված իրականացումն է; ցանցային շերտը կարող է այն իրականացնել ծալված ուղարկման հիշողության հատվածների համար՝ սովորաբար գրառումները ուղիղ հիշողության հատվածի մեջ գրելու համար։
- `MAX_FRAME_LEN`՝ նախնական կառուցվածքի սահմանափակումը 64 MiB; այս սահմանից ավելի մեծ վեր հայտնված երկարությունը մերժվում է։
- `MAX_UNAUTH_FRAME_LEN`՝ ստուգումի ավարտից առաջ կառուցվածքի սահմանափակումը 16 KiB, խուսափում է անստուգված ծանցումների կողմից հիշողության չափանիշների բարձրացումից։
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`՝ պարամետրերի քանակի, արդյունքի սյունակների քանակի և զանգվածի տարրերի քանակի վերին սահմաններ։
- `MAX_SASL_METHOD`՝ մեկ ստուգումի հարցման մեջ առաջարկված SASL մեխանիզմների քանակի վերին սահման։
- `MAX_STARTUP_PACKET_LEN`՝ առավելագույն սկսման փաթեթի չափը, համապատասխանում է PostgreSQL-ի 10000 բայթին։

### Տիպի OID-ներ և Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`՝ սկալյար և զանգվածային OID-ների միասնական համապատասխանում, ուղիղ վերաօգտագործում է `anydb_pg_err::OidMap`-ը և `SqlType`-ը՝ առանց պահպանելու կրկնվող զանգվածային OID աղյուսակ; `typlen`-ը ծածկում է ֆիքսված լայնության տիպերը, `cstring`-ը `-2` է, `vector`-ը փոփոխական երկարության։
- `DynamicOidMap`՝ ստանում է դինամիկ OID-ներ հրապարակողից՝ հենվելով ռեպլիկացման հոսքում `Type ('Y')`-ի վրա; ապահովում է կրկնակողմնյան որոնում OID-ով կամ տիպի անվանմամբ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` և `vector`-ի համար։
- `encode_datum_text`, `encode_datum_binary`. Ամբողջ թվերը գրվում են `itoa`-ի միջոցով, իսկ շարժական կոմա թվերը՝ `zmij`-ի միջոցով, ուղղակիորեն արձակագրային բուֆերի մեջ։
- `encode_datum_typed`. Հիմնվելով սյունակի տեսակի վրա՝ տարբերում է `inet`-ի և `cidr`-ի տեքստային նախածանցն ու երկվեցնոսային `is_cidr` դասընկերը; `timestamptz`-ի տեքստին ավելացնում է `+00` շեղում։
- `DecodeBuf`. Երկվեցնոսային և տեքստային հայեցում; տեքստային և բայթային շարքերը օգտագործում են մուտքայինը, իսկ `numeric`-ը, փախուստային `bytea`-ն, `vector`-ը և երկվեցնոսային `varbit`-ը՝ ներքին բուֆերը։
- Ընդգրկում է `bool`-ը, բոլոր ամբողջ թվերի լայնությունները, `float4`/`float8`-ը, `text`-ը, `bytea`-ն, `uuid`-ն, `timestamp`-ը, `timestamptz`-ը, `date`-ը, `time`-ը, `timetz`-ը, `interval`-ը, `vector`-ը, `jsonb`-ը, `pg_lsn`-ը, `bit`/`varbit`-ը, `inet`/`cidr`-ը և `numeric`-ը։
- `pg_lsn`-ը հայեցվում է որպես `Uint8`, իսկ `varbit` տեքստը՝ որպես `Text`; երկուսն էլ չունեն հատուկ տարբերակ `Datum`-ում։
- `timestamp`-ի `infinity`-ն ու բազմաչափ զանգվածները գերազանցում են `Datum`-ի իրագործելի սահմանները; վերադարձվում է `Unsupported` սխալ։
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`. Մեկչափ զանգվածների տեքստային և երկվեցնոսային ձևաչափեր, որտեղ յուրաքանչյուր տարրը կոդավորվում է ըստ դրա հռչակված տեսակի։
- `encode_record_binary`, `decode_record_binary`. Անանուն համադրված `record`-ի (OID 2249) երկվեցնոսային դաշտերի հաջորդականություն; դաշտերի բաժինները պահպանվում են ըստ իրենց տեսակների, իսկ զանգվածներ, ինչպիսին է `text[]`, կարող են ներդնվել։
- `encode_record_array_binary`, `decode_record_array_binary`. `_record` զանգվածների (OID 2287) երկվեցնոսային զուգահեռ ուղևորություն; զանգվածի վերնագիրն ու յուրաքանչյուր տարրի երկարությունը մեկարարվում են ֆիքսված չափի ստրուկտուրայի միջոցով։
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`. `zerocopy` ֆիքսված չափի ստրուկտուրաներ՝ օգտագործում են big-endian `I32`/`U32`; զանգվածի և համադրված ձանձրի նախածանցերը արդեն չեն կտրվում ձեռքով բայթային շեղմամբ։
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`. `record`-ի, `_record`-ի և `unknown`-ի ստանդարտ OID հաստատուններ; `unknown` պարամետրերը միավորվում են որպես տեքստ թե՝ տեքստային, թե՝ երկվեցնոսային ձևաչափերում։

### SCRAM և MD5

- `ServerSecret`. Վերլուծել, ստեղծել և արձակել `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`։
- Կլայենտն ու սերվերը երկուսն էլ PBKDF2-ից առաջ կիրառում են SASLprep-ը (RFC 4013) գաղտնաբառին; եթե խտանացում հնարավոր չէ, ապա օգտագործվում են անփոփոխ բայթերը՝ PostgreSQL-ին համապատասխան։
- `ServerExchange`. Խառաջյան կողմի երեք քայլանոց handshake; `client_first`-ը վերադարձնում է `server-first-message`, իսկ `client_final`-ը ստուգում է ապացույցը և վերադարձնում է `server-final-message`։
- `ClientExchange`. Կլայենտային կողմի handshake; `first`, `final_message`, `verify_server_final`։
- `md5_password`: կառուցում է ժառանգական PostgreSQL `md5(md5(password || user) || salt)` պատասխանը.

### Լոճիկական վերահաղորդում

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) և `HotStandbyFeedback` (`'h'`) `CopyBoth` հոսքի վրա. Կոդավորումը չի ներառնում արտաքին `CopyData` նշանը, իսկ `parse`-ը նույնպես ընդունում է բեռը.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ավելի՝ v2 հոսքային գործարքներ, v3 `BeginPrepare ('b')`/երկու փուլանոց և v4-ի ընդլայնված `StreamAbort`. `Prepare` և `StreamPrepare` նույն ձևաչաֆն են ունեցնում, ամեն դեպքում սկսվում են `flag`-ից. v2-ից սկսած հոսքային գործարքները `xid`-ը տեղադրում են `Message`/`Type`/`Relation` նշանի բայթի անմիջապես հետո, և մատչելի է `parse_in_stream`-ը.
- `PgOutputVersion`: `V1`-ից մինչև `V4`. `StreamAbort`-ը v2/v3-ում պարունակում է միայն `xid` և `subxid`, v4-ում ավելացվում են `abort_lsn` և `abort_time`. Կոդավորումը և կոդալուծումը խիստ ըստ տարբերակի ընտրում են ձևաչաֆը.
- `TupleData`, `TupleValue`, `OldTuple`՝ չորս սյունակի արժեքների տեսակների `'n'`, `'u'`, `'t'`, `'b'` համար շրջանակի բայթերի zero-copy օգտագործում.
- `PgLsn`՝ `X/YYYYYYYY`-ի 16-ական համակարգի ցուցադրում և վերլուծում. `PG_EPOCH_UNIX_MICRO` և `PG_EPOCH_UNIX_DAY` ապահովում են շեղումներ 2000-01-01 էպոխից.
