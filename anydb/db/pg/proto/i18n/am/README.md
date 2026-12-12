# anydb_pg_proto

የ PostgreSQL v3 ላይነት ፕሮቶኮል ለኮድ ማድረግና ለመነቃቂያ የሚያገለግል ንጹሕ Rust ኮደክ፦ የፊትና የኋላ ጎን መልእክቶች፣ የ SCRAM-SHA-256 ሁለት-አቅጣጫ ማግኘት፣ ከ `anydb_base::Datum` ጋር የሚገናኙ የጽሑፍና የባይነሪ ቅርጾች፣ እንዲሁም ሎጂካዊ ኮፒን ለማስፈጸም የሚያስፈልጉት `CopyBoth` እና `pgoutput` v1–v4 ኮደኮች።

የአሲንክሮናስ ሩንታይም ላይ ምንም ጥገኝነት የለውም፤ socketም አይይዝም። መልእክቶች የተቀበሉትን ባይቶች በቀጥታ ይወስዳሉ፤ ኮድ ሲደረግ ደግሞ ጠራሚው የሚያገለግለውን `WireBuf` ይጻፋል። የአውታረ መረብ ንብርብሩ በቀጥታ ወደ የተጠራቀሙ የመላኪያ ብሎኮች ሊጽፍና በቦታው ላይ የአራት ባይቶችን ርዝመት ሊመልስ ይችላል። ስፕሊቲንግና የመልእክት ማጣመር የአውታረ መረብ ንብርብሩ ኃላፊነት ሲሆን፣ ይህ crate የአንድ ፍሬምን ባይቶች ብዛትና የፓራሜትሮችን ብዛት ብቻ ይፈትሻል።

ለተስፋፋ ጥያቄዎች የ `Parse` ፓራሜትር OIDዎች፣ የ `Bind` ፓራሜትር እሴቶችና የቅርጽ ኮዶች በተለመደ መጠን ውስጥ በቀጥታ በውስጥ ይቀመጣሉ (8 ፓራሜትሮችና 2 የቅርጽ ኮዶች)፤ እያንዳንዱ መልእክት ለእነዚህ ዝርዝሮች ለየቅድሚያ የሂፕ ሜሞሪ አይመድብም። ከውስጥ አቅሙ ሲያልፉ ብቻ ወደ ሂፕ ይመለሳሉ።

በመነሻ ደረጃ ከ v3.0 እስከ v3.2 ድረስ ይደግፋል፦ የ `CancelRequest` እና `BackendKeyData` የመለያ ቁልፍ ርዝመቶች በመስመር ላይ ከሚመጣው ርዝመት አንጻር ይተረጎማሉ፤ v3.2 ደግሞ ከ4 እስከ 256 ባይቶች የሚደርስ መለያ ቁልፍ ሊይዝ ይችላል። `PG19_PARAMETER_STATUS` PG 19 መነሻው ከተጠናቀቀ በኋላ መመለስ ያለበትን መደበኛ ፓራሜትር ይሰጣል።

## አጠቃቀም

### መልእክቶችና ፍሬሞች

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // የመነሻ ፓራሜትሮችን ለ builder ይወስዳሉ፤ ኮዱ ከሚጠናቀቅ ድረስ እንዲኖሩ ማድረግ ያስፈልጋል
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // ጥያቄውና Sync ሁለት ተከታታይ መልእክቶች ሲሆኑ፣ ተተርጓሚው ከተመሳሳይ የባይቶች ክፍል በተከታታይ ይወስዳቸዋል
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // የተስፋፉ ኢንቲጀሮች ቋሚ OID እና ትልቅ-ጫፍ ባይነሪ ቅርጽ ይጠቀማሉ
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

ሙሉ ምሳሌውን `examples/wire_round_trip.rs` ውስጥ ያገኙ።

የነቃቂያው ውጤት የግብዓት ባይቶችን ስለሚወስድ፣ ቀጣዩን ትርጓሜ ከመጀመር በፊት ቀደምትውን መልእክት መጣል ያስፈልጋል።

### ማረጋገጫ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // በተጨባጭ አሠራር verifier ከ pg_authid ይመጣል
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ቋሚ nonce ሁኔታውን እንደገና ለማስገኘት ይረዳል፤ አገልጋዩ ደግሞ ServerExchange::randomን መጠቀም ይችላል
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

ሙሉ ምሳሌውን `examples/scram_handshake.rs` ውስጥ ያገኙ።

## መገናኛዎች

### መነሻና ፊት ጎን

- `FeStartupPacket`፦ `StartupMessage`፣ `SSLRequest`፣ `GSSENCRequest`፣ `CancelRequest`፤ የ `CancelRequest` `secret` የተወሰደ slice ሲሆን ርዝመቱ ከ4 እስከ 256 ባይቶች ይደርሳል። የመነሻ ፓራሜትሮች `user`፣ `database`፣ `options` እና `application_name` አክሰሶሮችን ይሰጣሉ።
- `PROTOCOL_VERSION_3`፣ `PROTOCOL_VERSION_3_2`፦ የፕሮቶኮል ስሪት ቁጥሮች፤ `SslRequest { direct }` የመጀመሪያው ባይቶች በቀጥታ TLS ClientHello የሆነበትን ቀጥተኛ TLS ግንኙነት ያመለክታል።
- `PG19_PARAMETER_STATUS`፣ `SERVER_VERSION`፣ `SERVER_VERSION_NUM`፣ `CLIENT_ENCODING`፣ `DATE_STYLE`፣ `TIME_ZONE`፦ የ PG 19 መነሻ ስምምነት ፓራሜትሮች።
- `StartupParamBuilder`፦ `name\0value` የፓራሜትር ጥንዶችን ይገጥማል፤ `StartupParam` ደግሞ የእነሱን ባይቶች በተከታታይ ይወስዳል።
- `FeMessage`፦ `Query`፣ `Parse`፣ `Bind`፣ `Describe`፣ `Execute`፣ `Close`፣ `Sync`፣ `Flush`፣ `Terminate`፣ `CopyData`፣ `CopyDone`፣ `CopyFail`፣ `PasswordMessage`፣ `SaslInitialResponse`፣ `SaslResponse`።
- `AuthKind`፦ የሚካፈለውን `p` ምልክት በግልጽ/MD5 ምስጢረ ቃል ወይም በ SASL ምላሽ መሠረት እንዴት እንደሚተረጎም ይመርጣል።

### ኋላ ጎን

- `BeMessage`፦ ሁሉም `Authentication*`፣ `ParameterStatus`፣ `BackendKeyData`፣ `ReadyForQuery`፣ `RowDescription`፣ `DataRow`፣ `CommandComplete`፣ `ParseComplete`፣ `BindComplete`፣ `CloseComplete`፣ `NoData`፣ `ParameterDescription`፣ `EmptyQueryResponse`፣ `NegotiateProtocolVersion`፣ `ErrorResponse`፣ `NoticeResponse`፣ `NotificationResponse`፣ `CopyInResponse`፣ `CopyOutResponse`፣ `CopyBothResponse`፣ `CopyData`፣ `CopyDone`፣ `CopyFail`።
- `ErrorResponse`፦ ሙሉ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ፊልዶች።
- `SqlState`፦ አምስት ባይቶች ያሉት SQLSTATE፤ ተለመዱ ሁኔታዎች በተያያዙ ቋሚዎች ይቀርባሉ፤ የትራንዚክሽን ጊዜ ማብቂያ `25P04`፣ የባዶ ጊዜ ትራንዚክሽን ማብቂያ `25P03`፣ መዝጊያው አይገኝም `55P03`፣ የባዶ ጊዜ ስሪት ማብቂያ `57P05`፣ የተሳና ትራንዚክሽን `25P02`፣ የመዝጊያ ግጭት `40P01` እና በפעላት ትራንዚክሽን ውስጥ የማይፈቀድ ድርጊት `25001` ያካትታሉ።
- `FieldDescription`፦ የኮሉምን ስም፣ የጠረጴዛ OID፣ የባህሪ ቁጥር፣ የዓይነት OID፣ ስፋት፣ የዓይነት ማስተካከያ እና ቅርጽ፤ `new_array` አንድ-ልኬት የኮሉምን አሬይ ይፈጥራል፤ የኤለመንቱ ዓይነት የአሬይ OID ከሌለው `None` ይመልሳል።

### ኮድ ማድረግና ገደቦች

- `WireBuf`፦ የኮድ ማድረጊያ ዒላማ መገናኛ፤ `Vec<u8>` የነባሪው አፈጻጸም ነው፤ የአውታረ መረብ ንብርብሩ ለተጠራቀሙ የመላኪያ ብሎኮች ይህንን መገናኛ ሊያገለግልና መልእክቶቹን በቀጥታ ወደ መላኪያ ብሎኮቹ ሊጽፍ ይችላል።
- `MAX_FRAME_LEN`፦ የነባሪው የአንድ ፍሬም ከፍተኛ ወሰን 64 MiB ነው፤ ከወሰኑ በላይ የተገለጸ ርዝመት ይገደባል።
- `MAX_UNAUTH_FRAME_LEN`፦ ማረጋገጫ ከመጠናቀቁ በፊት የአንድ ፍሬም ከፍተኛ ወሰን 16 KiB ነው፤ ይህም ያልተረጋገጡ ግንኙነቶች የቡፈርን እንዳያጎዱ ይከላከላል።
- `MAX_PARAM_COUNT`፣ `MAX_FIELD_COUNT`፣ `MAX_ARRAY_LEN`፦ የፓራሜትሮች፣ የውጤት ኮሉሞች እና የአሬይ ኤለመንቶች የብዛት ከፍተኛ ወሰኖች።
- `MAX_SASL_METHOD`፦ በአንድ የማረጋገጫ ጥያቄ ውስጥ ሊታወጁ የሚችሉ የ SASL ሜካኒዝሞች ከፍተኛ ብዛት።
- `MAX_STARTUP_PACKET_LEN`：የማስጀመሪያ ፓኬት ከፍተኛ መጠን፣ ከ PostgreSQL 10000 ባይት ጋር ይስማማል።

### የዓይነት OID እና Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：የስካላር OID እና የአሬይ OID ወጥ ማገናኘት፤ `anydb_pg_err::OidMap` እና `SqlType` በቀጥታ ዳግም ሲጠቀም፣ ደጋጋሚ የአሬይ OID ሰንጠረዥ አይጠበቅም፤ `typlen` የቋሚ ስፋት ዓይነቶችን ይሸፍናል፣ `cstring` `-2` ሲሆን `vector` ደግሞ ተለዋዋጭ ስፋት ነው።
- `DynamicOidMap`：በቅዳት ፍሰት ውስጥ ካለው `Type ('Y')` አንጻር የቀረጻ ወገንን ዳይናሚክ OID ይማራል፤ በ OID ወይም በዓይነት ስም `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` እና `vector`ን በሁለት አቅጣጫ ይፈልጋል።
- `encode_datum_text`、`encode_datum_binary`：ሙሉ ቁጥሮችን `itoa`፣ ፍሎቶችን ደግሞ `zmij` በመጠቀም በቀጥታ ወደ የውጤት ቡፈር ይጽፋሉ።
- `encode_datum_typed`：በኮለም ዓይነት መሠረት የ `inet` እና `cidr`ን የጽሑፍ ቅድመ ቅጥያ እና የባይነሪ `is_cidr` ምልክት ይለያያል፤ `timestamptz` ጽሑፍ `+00` ማዛወር ይጨምራል።
- `DecodeBuf`：የጽሑፍ እና የባይነሪ ዲኮዲንግ፤ ጽሑፍ እና ባይት ስትሪንግ ከግብዓት ይወስዳሉ፣ `numeric`、የተሸፈነ `bytea`、`vector` እና የባይነሪ `varbit` ደግሞ ከውስጥ ቡፈር ይወስዳሉ።
- `bool`、የሙሉ ቁጥር ሁሉንም ስፋቶች、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` እና `numeric`ን ይሸፍናል።
- `pg_lsn` እንደ `Uint8` ይዲኮዳል፣ `varbit` ጽሑፍ ደግሞ እንደ `Text` ይዲኮዳል፤ ሁለቱም በ `Datum` ውስጥ የተለዩ ቅርጾች የሉም።
- `timestamp` የ `infinity` እና ባለብዙ ልኬት አሬዎች በ `Datum` የመግለጫ ወሰን ውስጥ አይካተቱም፤ `Unsupported` ስህተት ይመለሳል።
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：የአንድ ልኬት አሬይ የጽሑፍ እና የባይነሪ ቅርጾች፤ እያንዳንዱ አባል በተገለጸው ዓይነት መሠረት ይኮዳል።
- `encode_record_binary`、`decode_record_binary`：ያለ ስም ወቅሮ `record`（OID 2249）የባይነሪ ሜዳዎች ቅደም ተከተል፤ የሜዳዎቹ ጭነት በየዓይነቱ እንደራሱ ይቆያል፣ `text[]` እንደሆኑ አሬዎችንም ሊያካትት ይችላል።
- `encode_record_array_binary`、`decode_record_array_binary`：የ `_record` አሬይ（OID 2287）የባይነሪ መሄድና መመለስ፤ የአሬይ ራስ እና የእያንዳንዱ አባል ርዝመት በቋሚ ስፋት መዋቅር ይተነተናሉ።
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` ቋሚ ስፋት መዋቅሮች፤ ታላቅ-ወደ-ታች `I32`/`U32` ይጠቀማሉ፣ የአሬይ እና የተዋሃደ ሪኮርድ ቅድመ ቅጥያዎች ከእንግዲህ በባይት ማዛወር በእጅ አይቆረጡም።
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：የ `record`、`_record` እና `unknown` መደበኛ OID ቋሚዎች፤ የ `unknown` መለኪያ በጽሑፍ እና በባይነሪ ቅርጾች ሁለቱም በጽሑፍ ይገናኛል።

### SCRAM እና MD5

- `ServerSecret`：`SCRAM-SHA-256$<የውቀት ቁጥር>:<የጨው>$<StoredKey>:<ServerKey>`ን ይተነትናል፣ ይፈጥራል እና ይወጣል።
- ክላይንት እና ሰርቨር ከ PBKDF2 በፊት ለስሜት SASLprep（RFC 4013）ይተገብራሉ፤ መደበኛ ማድረግ ሲያልቻል ወደ መጀመሪያው ባይት ይመለሳሉ፣ ከ PostgreSQL ጋር ይስማማል።
- `ServerExchange`：የሰርቨር ሦስት-ደረጃ ማግኘት፤ `client_first` `server-first-message`ን ይመልሳል፣ `client_final` ማስረጃውን ያረጋግጣል እና `server-final-message`ን ይመልሳል።
- `ClientExchange`：የክላይንት ማግኘት፤ `first`、`final_message`、`verify_server_final`።
- `md5_password`：የ PostgreSQLን የቀድሞ ዘመን `md5(md5(password || user) || salt)` ምላሽ ይፈጥራል።

### ሎጂካዊ ቅዳት

- `ReplMsg`：በ `CopyBoth` ፍሰት ላይ ያሉ `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) እና `HotStandbyFeedback` (`'h'`)፤ በመኮዳት ጊዜ የውጭ `CopyData` ምልክት አይኖርም፣ `parse`ም የዚያን ጭነት ይቀበላል።
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`፣ እንዲሁም የv2 ፍሰታዊ ትራንዝክሽኖች፣ v3 `BeginPrepare ('b')`/ሁለት-ደረጃ እና v4 ተዛማጅ `StreamAbort`፤ `Prepare` እና `StreamPrepare` ተመሳሳይ አወቃቀር ሲኖራቸው ሁለቱም በ `flag` ይጀምራሉ። ከv2 ጀምሮ ፍሰታዊ ትራንዝክሽኖች በ `Message`/`Type`/`Relation` ምልክት ባይቶች በኋላ `xid`ን ይከተላሉ፣ `parse_in_stream`ንም ይሰጣሉ።
- `PgOutputVersion`：ከ `V1` እስከ `V4`፤ `StreamAbort` በv2/v3 `xid` እና `subxid` ብቻ ሲኖረው፣ v4 `abort_lsn` እና `abort_time`ን ይጨምራል፤ መኮዳትና ዲኮዲንግ በትክክል በቅርጸት መሠረት አወቃቀሩን ይመርጣል።
- `TupleData`፣ `TupleValue`፣ `OldTuple`፦ `'n'`፣ `'u'`፣ `'t'`፣ `'b'` የሚብሉት አራት የኮለም እሴቶች በዜሮ-ኮፒ ሁኔታ ከፍሬም ባይቶችን ይጠቀሙ።
- `PgLsn`፦ `X/YYYYYYYY` ሄክሳዲሲማል ማሳየት እና መተርጎም፤ `PG_EPOCH_UNIX_MICRO`፣ `PG_EPOCH_UNIX_DAY` ከ2000-01-01 ጀምሮ የኬልንዲር ልዩነት ይሰጣሉ።
