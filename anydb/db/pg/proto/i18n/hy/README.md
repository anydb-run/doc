# anydb_pg_proto

PostgreSQL v3 գծային արձանագրության զուտ Rust կոդավորիչ-ապակոդավորիչ՝ առաջային և հետին կողմերի հաղորդագրություններ, SCRAM-SHA-256 երկկողմանի համաձայնեցում, `anydb_base::Datum`-ի հետ համատեղելի տեքստային և բինար ձևաչափեր, ինչպես նաև տրամաբանական պատճենման համար անհրաժեշտ `CopyBoth`-ի և `pgoutput` v1–v4 կոդավորիչ-ապակոդավորիչներ։

Չի կախվում ասինխրոն ռունտայմից և չի պահում socket-ը։ Հաղորդագրություններն անմիջապես վերցնում են ստացված բայթերը․ կոդավորման արդյունքը գրվում է կանչող կողմի իրականացրած `WireBuf`-ում, իսկ ցանցային շերտը կարող է այն ուղղակի գրել պուլային ուղարկման բլոկի մեջ և տեղում հետգրել չորսբայթանոց երկարությունը։ Մասնատումն ու փաթեթների կպչումը կարգավորում է ցանցային շերտը․ այս crate-ը ստուգում է միայն մեկ կադրի բայթերի քանակն ու պարամետրերի թիվը։

Ընդլայնված հարցման `Parse` պարամետրերի OID-ները, `Bind` պարամետրերի արժեքներն ու ձևաչափի կոդերը սովորական ծավալներում ուղղակիորեն պահվում են ներդրված (inline)՝ (8 պարամետր, 2 ձևաչափի կոդ), յուրաքանչյուր հաղորդագրություն այդ ցանկերի համար առանձին heap հիշողություն չի հատկացնում. միայն inline տարողությունը գերազանցելիս է վերադառնում heap-ին։

Գործարկման փուլում աջակցվում են v3.0-ից մինչև v3.2 տարբերակները․ `CancelRequest`-ի և `BackendKeyData`-ի բանալիների երկարությունները մեկնաբանվում են փոխանցված երկարության համաձայն, իսկ v3.2-ը կարող է պարունակել 4-ից 256 բայթ բանալի։ `PG19_PARAMETER_STATUS`-ը ներկայացնում է PG 19-ի գործարկումն ավարտելուց հետո հետադարձ ուղարկվող ստանդարտ պարամետրերը։

## Օգտագործում

### Հաղորդագրություններ և կադրեր

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Գործարկման պարամետրերը վերցնում են builder-ից և պետք է մնան ողջ մինչև կոդավորման ավարտը
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Հարցումն ու Sync-ը հարևան երկու հաղորդագրություններ են, և վերլուծիչը դրանք հաջորդաբար վերցնում է միևնույն բայթերի հատվածից
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Ընդլայնված ամբողջ թվերը օգտագործում են հաստատուն OID և մեծ-վերև բինար ձևաչափ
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

Ամբողջական օրինակը տեղադրված է `examples/wire_round_trip.rs`-ում։

Ապակոդավորման արդյունքը վերցնում է մուտքային բայթերը, ուստի նախորդ հաղորդագրությունը պետք է թողնել մինչև հաջորդ վերլուծությունը։

### Հավաստագրում

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Իրական տեղակայման դեպքում verifier-ը վերցվում է pg_authid-ից
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Հաստատուն nonce-ը հեշտացնում է կրկնելիությունը․ սերվերը կարող է փոխարենը օգտագործել ServerExchange::random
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

Ամբողջական օրինակը տեղադրված է `examples/scram_handshake.rs`-ում։

## Միջերեսներ

### Գործարկում և առաջային կողմ

- `FeStartupPacket`՝ `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`․ `CancelRequest`-ի `secret`-ը վերցված սլայս է, որի երկարության սահմանափակումը 4-ից 256 բայթ է։ Գործարկման պարամետրերը տրամադրում են `user`, `database`, `options` և `application_name` հասանելիության մեթոդներ։
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`՝ արձանագրության տարբերակի համարներ. `SslRequest { direct }`-ը նշում է ուղղակի TLS կապը, որի առաջին բայթը հենց TLS ClientHello-ն է։
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`՝ PG 19-ի մեկնարկային բանակցությունների պարամետրեր։
- `StartupParamBuilder`՝ միացնում է `name\0value` պարամետրային զույգերը. `StartupParam`-ը փոխառում է դրա բայթերը՝ կրկնելու համար։
- `FeMessage`՝ `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`։
- `AuthKind`՝ ընտրում է, թե ընդհանուր `p` նշիչը ինչպես մեկնաբանել՝ որպես բացահայտ/MD5 գաղտնաբառ, թե որպես SASL պատասխան։

### Բեքենդ

- `BeMessage`՝ բոլոր `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`։
- `ErrorResponse`՝ ամբողջական `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` դաշտեր։
- `SqlState`՝ հինգ բայթանոց SQLSTATE, հաճախ օգտագործվող պայմանները տրամադրվում են կապված հաստատուններով. ներառում է գործարքի ժամանակի սպառումը `25P04`, անգործ գործարքի ժամանակի սպառումը `25P03`, կողպեքի անհասանելիությունը `55P03`, անգործ սեսիայի ժամանակի սպառումը `57P05`, ձախողված գործարքը `25P02`, փակուղին `40P01` և ակտիվ գործարքում արգելված գործողությունը `25001`։
- `FieldDescription`՝ սյունակի անուն, աղյուսակի OID, ատրիբուտի համար, տիպի OID, լայնություն, տիպի մոդիֆիկատոր և ձևաչափ. `new_array`-ը ստեղծում է միաչափ զանգվածի սյունակ, եթե տարրի տիպը չունի զանգվածի OID, վերադարձնում է `None`։

### Կոդավորում և սահմանափակումներ

- `WireBuf`՝ կոդավորման թիրախի ինտերֆեյս, `Vec<u8>`-ը լռելյայն իրականացումն է. ցանցային շերտը կարող է այն իրականացնել փուլավորված ուղարկման բլոկների համար՝ դրանով իսկ հաղորդագրությունն ուղղակիորեն գրելով ուղարկման բլոկի մեջ։
- `MAX_FRAME_LEN`՝ մեկ կադրի լռելյայն վերին սահմանը 64 MiB. հայտարարված երկարությունը սահմանը գերազանցելու դեպքում մերժվում է։
- `MAX_UNAUTH_FRAME_LEN`՝ նույնականացումն ավարտելուց առաջ մեկ կադրի վերին սահմանը 16 KiB՝ չնույնականացված կապերի կողմից բուֆերի ուռճացումից խուսափելու համար։
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`՝ պարամետրերի, արդյունքի սյունակների և զանգվածի տարրերի քանակի վերին սահմաններ։
- `MAX_SASL_METHOD`՝ մեկ նույնականացման հարցումում հայտարարվող SASL մեխանիզմների քանակի վերին սահմանը։
- `MAX_STARTUP_PACKET_LEN`․ մեկնարկային փաթեթի առավելագույն չափը, որը համապատասխանում է PostgreSQL-ի 10000 բայթին։

### Տիպերի OID-ներն ու Datum-ները

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`․ սկալյար և զանգվածային OID-երի միասնական արտապատկերումը, անմիջապես վերօգտագործելով `anydb_pg_err::OidMap`-ն ու `SqlType`-ը, առանց զանգվածային OID-երի կրկնվող աղյուսակ պահպանելու․ `typlen`-ը ծածկում է հաստատուն երկարությամբ տիպերը, `cstring`-ը՝ `-2`, `vector`-ը՝ փոփոխական երկարությամբ։
- `DynamicOidMap`․ պատճենման հոսքի `Type ('Y')`-ի հիման վրա սովորում է հրապարակող կողմի դինամիկ OID-երը և OID-ի կամ տիպի անվանման միջոցով երկկողմանի որոնում է `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` ու `vector`։
- `encode_datum_text`、`encode_datum_binary`․ ամբողջ թվերը `itoa`-ով, իսկ կողմնորոշիչները `zmij`-ով՝ անմիջապես գրվում են ելքային բուֆեր։
- `encode_datum_typed`․ սյունակի տիպի համաձայն տարբերակում է `inet`-ի և `cidr`-ի տեքստային նախածանցներն ու բինար `is_cidr` նշանը․ `timestamptz`-ի տեքստին ավելացվում է `+00` շեղումը։
- `DecodeBuf`․ տեքստային և բինար ապակոդավորում․ տեքստն ու բայթային շղթաները օգտագործում են մուտքային տվյալները, իսկ `numeric`-ը, էսկապավորված `bytea`-ն, `vector`-ը և բինար `varbit`-ը՝ ներքին բուֆերը։
- Ծածկվում են `bool`-ը, ամբողջ թվերի բոլոր լայնությունները, `float4`/`float8`-ը, `text`-ը, `bytea`-ն, `uuid`-ը, `timestamp`-ը, `timestamptz`-ը, `date`-ը, `time`-ը, `timetz`-ը, `interval`-ը, `vector`-ը, `jsonb`-ն, `pg_lsn`-ը, `bit`/`varbit`-ը, `inet`/`cidr`-ը և `numeric`-ը։
- `pg_lsn`-ը ապակոդավորվում է որպես `Uint8`, իսկ `varbit`-ի տեքստը՝ որպես `Text`․ `Datum`-ում դրանք ինքնուրույն տարբերակներ չունեն։
- `timestamp`-ի `infinity`-ն ու բազմաչափ զանգվածները չեն ընդգրկվում `Datum`-ի արտահայտման սահմաններում և հետ են բերում `Unsupported` սխալ։
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`․ մեկչափ զանգվածների տեքստային և բինար ձևաչափերը, որոնք տարրերը կոդավորում են ըստ դրանց հայտարարված տիպերի։
- `encode_record_binary`、`decode_record_binary`․ անանուն կոմպոզիտային `record`-ի (OID 2249) բինար դաշտերի հաջորդականությունը․ դաշտերի բեռը պահպանվում է իր տիպի ձևով, և կարող են ներդրվել `text[]`-ի նման զանգվածներ։
- `encode_record_array_binary`、`decode_record_array_binary`․ `_record` զանգվածի (OID 2287) բինար մուտքային-ելքային փոխանցումը․ զանգվածի գլխավորը և յուրաքանչյուր տարրի երկարությունը միասնականորեն վերլուծվում են հաստատուն երկարությամբ կառուցվածքով։
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`․ `zerocopy` հաստատուն երկարությամբ կառուցվածքներ՝ մեծավերջ `I32`/`U32`-ով․ զանգվածների և կոմպոզիտային գրառումների նախածանցներն այլևս ձեռքով չեն կտրվում բայթային շեղումներով։
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`․ `record`-ի, `_record`-ի և `unknown`-ի ստանդարտ OID հաստատունկները․ `unknown` պարամետրը և տեքստային, և բինար ձևաչափերում կապվում է որպես տեքստ։

### SCRAM և MD5

- `ServerSecret`․ վերլուծում, ստեղծում և արտածում է `SCRAM-SHA-256$<իտերացիաների թիվ>:<աղ>$<StoredKey>:<ServerKey>`։
- Հաճախորդն ու սերվերը PBKDF2-ից առաջ գաղտնաբառի վրա կիրառում են SASLprep (RFC 4013)․ եթե կանոնավորումն անհնար է, վերադառնում են սկզբնական բայթերին՝ PostgreSQL-ի համաձայն։
- `ServerExchange`․ սերվերի եռփուլ ձեռքամեկնում․ `client_first`-ը վերադարձնում է `server-first-message`, իսկ `client_final`-ը ստուգում է ապացույցը և վերադարձնում `server-final-message`։
- `ClientExchange`․ հաճախորդի ձեռքամեկնում․ `first`、`final_message`、`verify_server_final`։
- `md5_password`․ ստեղծում է PostgreSQL-ի հին ոճի `md5(md5(password || user) || salt)` արձագանքը։

### Տրամաբանական պատճենում

- `ReplMsg`․ `CopyBoth` հոսքի `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) և `HotStandbyFeedback` (`'h'`)․ կոդավորման դեպքում արտաքին `CopyData` նշանը չի ավելացվում, իսկ `parse`-ն նույնպես ընդունում է դրա բեռը։
- `PgOutputMsg`․ `Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`, ինչպես նաև v2 հոսքային գործարքներ, v3 `BeginPrepare ('b')`/երկփուլ գործարքներ և v4 ընդլայնված `StreamAbort`․ `Prepare`-ի և `StreamPrepare`-ի դասավորությունը նույնն է և սկսվում է `flag`-ով։ V2-ից սկսած հոսքային գործարքները `Message`/`Type`/`Relation` նշանների բայթերից անմիջապես հետո պարունակում են `xid` և ապահովում են `parse_in_stream`։
- `PgOutputVersion`․ `V1`-ից մինչև `V4`․ `StreamAbort`-ը v2/v3-ում պարունակում է միայն `xid` և `subxid`, իսկ v4-ում ավելացվում են `abort_lsn` և `abort_time`․ կոդավորումն ու ապակոդավորումը խիստ ըստ տարբերակի են ընտրում դասավորությունը։
- `TupleData`-ը, `TupleValue`-ը, `OldTuple`-ը՝ `'n'`, `'u'`, `'t'`, `'b'` չորս տեսակի սյունակի արժեքների համար զրոյական կոպիայով կադրի բայթեր։
- `PgLsn`՝ `X/YYYYYYYY` տեսակի 16-իկ ցուցադրում և վերլուծություն; `PG_EPOCH_UNIX_MICRO`-ը, `PG_EPOCH_UNIX_DAY`-ը՝ 2000-01-01 էպոխի տեղաշեղումներ։
