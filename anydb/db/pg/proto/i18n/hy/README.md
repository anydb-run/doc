# anydb_pg_proto

Զուտ Rust-ով իրականացված PostgreSQL v3 գծային արձանագրության կոդավորիչն ու ապակոդավորիչը՝ աջակցում է առաջնային և հետնային հաղորդագրություններին, երկկողմանի SCRAM-SHA-256 ձեռքի սեղմմանը, `anydb_base::Datum`-ի հետ փոխգործակցող տեքստային և բինար ձևաչափերին, ինչպես նաև տրամաբանական կրկնօրինակման համար նախատեսված `CopyBoth`-ի և `pgoutput` v1–v4 կոդավորիչներին։

Չունի ասինխրոն ռունտայմի կախվածություններ և չի պահում socket-ի սեփականությունը։ Հաղորդագրություններն անմիջապես վերցնում են ստացված բայթերը․ կոդավորման արդյունքը գրվում է կանչող կողմի իրականացրած `WireBuf`-ում, իսկ ցանցային շերտը կարող է այն անմիջապես գրել պուլային ուղարկման բուֆեր և տեղում լրացնել չորսբայթանոց երկարության դաշտը։ Ֆրեմավորումն ու միավորումը կատարում է ցանցային շերտը․ այս crate-ը ստուգում է միայն յուրաքանչյուր ֆրեյմի բայթերի և պարամետրերի քանակը։

Ընդլայնված հարցումների դեպքում `Parse`-ի պարամետրերի OID-ները, `Bind`-ի պարամետրերի արժեքներն ու ձևաչափի կոդերը պահվում են ներգծային ձևով՝ համապատասխանելով սովորական չափերին (8 պարամետր, 2 ձևաչափի կոդ)․ այս ցանկերի համար յուրաքանչյուր հաղորդագրության ժամանակ կուտակային հատկացում չի կատարվում։ Կուտակային հատկացումը գործարկվում է միայն ներգծային տարողությունը գերազանցելու դեպքում։

Գործարկման փուլում աջակցվում են v3.0-ից մինչև v3.2 տարբերակները՝ `CancelRequest`-ի և `BackendKeyData`-ի բանալիների երկարությունը որոշվում է օնլայն երկարությունից, իսկ v3.2-ը կարող է տեղավորել 4-ից մինչև 256 բայթ բանալի։ `PG19_PARAMETER_STATUS`-ը թվարկում է այն ստանդարտ պարամետրերը, որոնք սերվերը պետք է հաղորդի PG 19-ի գործարկումն ավարտելուց հետո։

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
  // Գործարկման պարամետրերը վերցվում են builder-ից․ դրանք պետք է մնան կենդանի մինչև կոդավորման ավարտը
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query-ն ու Sync-ը հարևան երկու հաղորդագրություններ են․ վերլուծիչը դրանք հաջորդաբար քաղում է նույն բայթային կտորից
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Ընդլայնված ամբողջ թվերը օգտագործում են ֆիքսված OID և մեծ-վերև բինար ձևաչափ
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

Ամբողջական օրինակի համար նայեք `examples/wire_round_trip.rs`-ին։

Ապակոդավորման արդյունքները վերցվում են մուտքային բայթերից, ուստի նախորդ հաղորդագրությունը պետք է լքել մինչև հաջորդ վերլուծությունը։

### Նույնականացում

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Արտադրական միջավայրում ստուգիչը վերցվում է pg_authid-ից
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ֆիքսված nonce-ը երաշխավորում է կրկնելիությունը․ սերվերը կարող է անցնել ServerExchange::random-ին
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

Ամբողջական օրինակի համար նայեք `examples/scram_handshake.rs`-ին։

## API

### Գործարկում և Առաջնային մաս

- `FeStartupPacket`՝ `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`․ `CancelRequest`-ի `secret`-ը վերցված կտոր է՝ 4-ից մինչև 256 բայթ երկարությամբ։ Գործարկման պարամետրերը տրամադրում են `user`, `database`, `options` և `application_name` հասանելիության մեթոդներ։
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`՝ արձանագրության տարբերակի համարներ․ `SslRequest { direct }`-ը նշանակում է ուղղակի TLS կապ, որի առաջին բայթը TLS ClientHello-ն է։
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`՝ PG 19 գործարկման բանակցային պարամետրեր։
- `StartupParamBuilder`՝ միավորում է `name\0value` պարամետրերի զույգերը․ `StartupParam`-ը վերցնում է դրանց բայթային իտերատորը։
- `FeMessage`-ը՝ `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`։
- `AuthKind`՝ որոշում է, թե կիսված `p` պիտակը պետք է վերլուծվի որպես պարզ տեքստ/MD5 գաղտնաբառ, թե՝ SASL արձագանք։

### Հետադարձ հատված

- `BeMessage`՝ ներառում է բոլոր `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` հաղորդագրությունները։
- `ErrorResponse`՝ ամբողջական `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` դաշտերը։
- `SqlState`՝ հնգբայթանոց SQLSTATE․ տարածված վիճակները տրամադրվում են կապակցված հաստատունների տեսքով․ ներառում է գործարքի ժամանակի սպասումը՝ `25P04`, դատարկ գործարքի ժամանակի սպասումը՝ `25P03`, արգելափակման անհասանելիությունը՝ `55P03`, դատարկ նստաշրջանի ժամանակի սպասումը՝ `57P05`, գործարքի ձախողումը՝ `25P02`, մահացու կապը՝ `40P01`, ինչպես նաև գործող գործարքի ժամանակ արգելված գործողությունը՝ `25001`։
- `FieldDescription`՝ սյունակի անուն, աղյուսակի OID, հատկության համար, տեսակի OID, լայնություն, տեսակի մոդիֆիկատոր և ձևաչափ․ `new_array`-ը ստեղծում է մեկչափանի ցուցակի սյունակ և, երբ տարրերի տեսակը չունի ցուցակի OID, վերադարձնում է `None`։

### Կոդավորում և սահմանափակումներ

- `WireBuf`՝ կոդավորման նպատակի ինտերֆեյս․ `Vec<u8>`-ը լռելյայն իրականացումն է․ ցանցային շերտը կարող է իրականացնել այս ինտերֆեյսը պուլային ուղարկման բուֆերի համար՝ հաղորդագրություններն անմիջապես գրելով բուֆեր։
- `MAX_FRAME_LEN`՝ յուրաքանչյուր ֆրեյմի լռելյայն վերին սահմանը 64 MiB է․ այս սահմանը գերազանցող հայտարարված երկարությունները մերժվում են։
- `MAX_UNAUTH_FRAME_LEN`՝ մինչև հավաստագրման ավարտը յուրաքանչյուր ֆրեյմի վերին սահմանը 16 KiB է՝ չհավաստագրված կապերի կողմից բուֆերի օգտագործման չափազանցման կանխելու համար։
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`՝ պարամետրերի քանակի, արդյունքի սյունակների քանակի և ցուցակի տարրերի քանակի վերին սահմանները։
- `MAX_SASL_METHOD`՝ մեկ հավաստագրման խնդրանքում հայտարարվող SASL մեխանիզմների առավելագույն քանակը։
- `MAX_STARTUP_PACKET_LEN`՝ գործարկման փաթեթի առավելագույն չափը, որը համապատասխանում է PostgreSQL-ի 10000 բայթին։

### Տիպի OID-ներ և Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`՝ սկալյար և ցուցակային OID-ների միասնական համապատասխանեցում, որն անմիջապես վերօգտագործում է `anydb_pg_err::OidMap`-ն ու `SqlType`-ը՝ առանց ցուցակային OID-ների կրկնվող աղյուսակներ պահպանելու․ `typlen`-ը գերգրում է ֆիքսված երկարությամբ տեսակները, `cstring`-ը՝ `-2` է, իսկ `vector`-ը՝ փոփոխական երկարությամբ։
- `DynamicOidMap`՝ հիմնված կրկնօրինակման հոսքում գտնվող `Type ('Y')` հաղորդագրության վրա՝ հրապարակողից դինամիկ OID-եր սովորելու մեխանիզմ. աջակցում է `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` և `vector` տեսակների երկկողմանի փնտրտուքները ըստ OID-ի կամ տեսակի անվան։
- `encode_datum_text`, `encode_datum_binary`՝ ամբողջ թվերը `itoa`-ի, իսկ ճավարային թվերը `zmij`-ի միջոցով անմիջապես գրվում են ելքային բուֆեր։
- `encode_datum_typed`՝ սյունակի տեսակի համաձայն տարբերակում է `inet`-ի և `cidr`-ի տեքստային նախածանցները, ինչպես նաև բինար `is_cidr` նշանը. `timestamptz` տեքստին ավելացնում է `+00` ժամային շեղում։
- `DecodeBuf`՝ տեքստային և բինար ապակոդավորում. տեքստն ու բայթային շարքերը վերցվում են մուտքային տվյալներից, իսկ `numeric`, էսկապված `bytea`, `vector` և բինար `varbit`
- Ներառում է `bool`-ը, բոլոր ամբողջ լայնությունները, `float4`/`float8`-ը, `text`-ը, `bytea`-ը, `uuid`-ը, `timestamp`-ը, `timestamptz`-ը, `date`-ը, `time`-ը, `timetz`-ը, `interval`-ը, `vector`-ը, `jsonb`-ը, `pg_lsn`-ը, `bit`/`varbit`-ը, `inet`/`cidr`-ը և `numeric`-ը։
- `pg_lsn`-ը խտացվում է որպես `Uint8`, `varbit`-ի տեքստը՝ որպես `Text`. Երկուսն էլ `Datum`-ում չունեն առանձին տարբերակ։
- `timestamp`-ի `infinity`-ն ու բազմաչափ զանգվածները գերազանցում են `Datum`-ի արտահայտվող շրջանը. վերադարձվում է `Unsupported` սխալ։
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`. մեկչափ զանգվածների տեքստային և երկուական ձևաչափեր. յուրաքանչյուր տարր կոդավորվում է առանձին, ըստ իրի խոշտակված տիպի։
- `encode_record_binary`, `decode_record_binary`. անանուն բաղադրյալ տիպ `record`-ի (OID 2249) երկուական դաշտերի հաջորդականություն. յուրաքանչյուր դաշտի բեռը պահպանվում է ըստ իրի տիպի, `text[]` և այլ զանգվածներ կարող են թափանցվել։
- `encode_record_array_binary`, `decode_record_array_binary`. `_record` զանգվածների (OID 2287) երկուական հետադարձ փոխանցում. զանգվածի սկզբանիշն ու յուրաքանչյուր տարրի երկարությունը միավորված վերլուծվում են ֆիքսված չափի կառույցների միջոցով։
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`. `zerocopy` ֆիքսված չափի կառույցներ բազմաբայթային `I32`/`U32` կարգով. զանգվածների ու բաղադրյալ հղումների սկզբանիշները այլևս ձեռքով չեն կտրվում բայթային տեղաշարժերով։
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`. `record`-ի, `_record`-ի և `unknown`-ի ստանդարտ OID հաստատուններ. `unknown` պարամետրը և՛ տեքստային, և՛ երկուական ձևաչափերում կապվում է որպես տեքստ։

### SCRAM և MD5

- `ServerSecret`. վերլուծում, առաջադրում և արտաբերում `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`։
- Կլիենտն ու սերվերը PBKDF2-ի կատարման առաջ իրենց գաղտնաբառին կիրառում են SASLprep (RFC 4013) նորմավորում. եթե նորմավորումն անհնար է, անցնում են ի սկզբանե բայթեր, ինչը համապատասխանում է PostgreSQL-ի վարվածքին։
- `ServerExchange`. երեք քայլանոց սերվերային ձեռքաշարժ. `client_first`-ը վերադարձնում է `server-first-message`-ը, `client_final`-ը ստուգում է ապացույցը և վերադարձնում `server-final-message`-ը։
- `ClientExchange`. Կլայենտային կողմի handshake; `first`, `final_message`, `verify_server_final`։
- `md5_password`. առաջադրում է նախորդային PostgreSQL-ի `md5(md5(password || user) || salt)` պատասխանը։

### Լոճիկական վերահաղորդում

- `ReplMsg`. `CopyBoth` հոսքում `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) և `HotStandbyFeedback` (`'h'`) հաղորդագրություններ. կոդավորման ժամանակ արտաքին `CopyData` նշանը թողնվում է, `parse`-ը նույնպես ընդունում է այս բեռը։
- `PgOutputMsg`. `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ինչպես նաև v2 հոսանքային գործարքներ, v3 `BeginPrepare ('b')`/երկու փուլանոց գործարքներ և v4-ի ընդլայնված `StreamAbort`. `Prepare` և `StreamPrepare`-ը բաժանում են նույն դասավորությունը, երկուսն էլ սկսվում են `flag`-ից։ V2-ից ի վեր հոսանքային գործարքները `xid`-ը տեղադրում են `Message`/`Type`/`Relation` նշանի բայթի անմիջապես հետո և ապահովում են `parse_in_stream`։
- `PgOutputVersion`. `V1`-ից `V4`. `StreamAbort`-ը v2/v3-ում կրում է միայն `xid` և `subxid`, v4-ում ավելանում են `abort_lsn` և `abort_time`. Կոդավորումն ու խտացումը խիստ ըստ տարբերակի են ընտրում դասավորությունը։
- `TupleData`, `TupleValue`, `OldTuple`. չորս սյունակային արժեքի տիպերի՝ `'n'`, `'u'`, `'t'`, `'b'` ֆրեի բայթերի անպատճեն փոխառում։
- `PgLsn`. `X/YYYYYYYY`-ի տասսուրոնչական ցուցադրումն ու վերլուծումը. `PG_EPOCH_UNIX_MICRO` և `PG_EPOCH_UNIX_DAY` ապահովում են 2000-01-01 սկզբնական կետի նկատմամբ անջատումներ։
