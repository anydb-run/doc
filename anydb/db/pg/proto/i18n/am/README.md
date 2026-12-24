# anydb_pg_proto

በRust ብቻ የተጻፈ የPostgreSQL v3 የወረ መስመር ፕሮቶኮል ኢንኮደር/ዲኮደር፦ የፊት-ወገንና የኋላ-ወገን መልእክቶችን፣ የሁለት-አቅጣጫ SCRAM-SHA-256 ማገናኘትን፣ ከ`anydb_base::Datum` ጋር የሚሠራ የጽሑፍና የባይነሪ ቅርጾችን፣ እንዲሁም ለአመክንዮ ማቅዘን የሚጠቀሙትን `CopyBoth` እና `pgoutput` v1–v4 ኢንኮደር/ዲኮደሮችን ይደግፋል።

የአሲንክሮኒስ ሩንታይም ጥገኝነት የለውም፣ የsocket ባለቤትነትንም አይይዝ። መልእክቶች የተቀበሉትን ባይቶች በቀጥታ ይወስዳሉ፤ ኢንኮዲንግ ውጤቱን ግን ጠራጊው የሚያገኘው `WireBuf` ይጻፋል፤ የአውታረ መረብ ንብርብሩ ይህንን በቀጥታ ወደ የተጠራቀመ የመላኪያ ቡፈር ሊጽፈውና የአራት-ባይት ርዝመት ፊልዱን በቦታው ሊሞላው ይችላል። ፍሬም መከፋፈልና ማዋሃድ የአውታረ መረብ ንብርብሩ ይሠራል፤ ይህ crate የእያንዳንዱን ፍሬም ባይት ብዛትና የመለኪያዎችን ብዛት ብቻ ይፈትሻል።

ለተስፋፉ ጥያቄዎች፣ የ`Parse` መለኪያ OIDዎች፣ የ`Bind` መለኪያ እሴቶችና የቅርጽ ኮዶች በተለመደ መጠን በቀጥታ ይከማቻሉ (8 መለኪያዎች፣ 2 የቅርጽ ኮዶች)፤ እነዚህ ዝርዝሮች ለእያንዳንዱ መልእክት በሂፕ ላይ አይሰጡም። በሂፕ ላይ ማስገደድ የሚጀምረው ከቀጥታው አቅም በላይ ሲሆን ብቻ ነው።

የመነሻ ደረጃ v3.0 እስከ v3.2 ድረስ ይደግፋል፦ የ`CancelRequest` እና የ`BackendKeyData` ቁልፍ ርዝመቶች ከመስመር ላይ ርዝመት ከመረጃ ይታሰራሉ፤ v3.2 ከ4 እስከ 256 ባይቶች የሚሆን ቁልፍ ሊይዝ ይችላል። `PG19_PARAMETER_STATUS` PG 19 መነሻው ከተጠናቀቀ በኋላ ሰርቨሩ ሊያሳውቃቸው የሚገባቸውን መደበኛ መለኪያዎች ዝርዝር ያቀርባል።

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
  // የመነሻ መለኪያዎቹ ከbuilder የተወሰዱ ናቸው፤ ኢንኮዲንጉ ከሚጠናቀቅ በፊት ሕያው መሆን አለባቸው
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query እና Sync ሁለት ተከታታይ መልእክቶች ናቸው፤ ፓርሰሩ ከተመሳሳይ የባይት ክፍል በቅደም ተከተል ይወስዳቸዋል
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // የተስፋፉ ኢንቲጀሮች ቋሚ OID እና ትልቅ-ወደ-ትንሽ ባይነሪ ቅርጽ ይጠቀማሉ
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

ሙሉ ምሳሌን ለማየት `examples/wire_round_trip.rs`ን ይመልከቱ።

የዲኮዲንግ ውጤቶች ከግብዓት ባይቶች የተወሰዱ ስለሆኑ፣ ቀጣዩን ፓርሲንግ ከመጀመሩ በፊት ቀደምት መልእክቱን መሰረዝ አለብዎት።

### ማረጋገጫ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // በምርት አካባቢ፣ ማረጋገጫው ከpg_authid ይመጣል
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ቋሚው nonce ዳግም ሊፈጠር የሚችል ውጤት ያረጋግጣል፤ ሰርቨሩ ወደ ServerExchange::random ሊቀይር ይችላል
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

ሙሉ ምሳሌን ለማየት `examples/scram_handshake.rs`ን ይመልከቱ።

## API

### መነሻና ፊት ጎን

- `FeStartupPacket`፦ `StartupMessage`፣ `SSLRequest`፣ `GSSENCRequest`፣ `CancelRequest`፤ በ`CancelRequest` ውስጥ ያለው `secret` የተወሰደ ክፍል ሲሆን ርዝመቱ ከ4 እስከ 256 ባይቶች መካከል መሆን አለበት። የመነሻ መለኪያዎቹ `user`፣ `database`፣ `options` እና `application_name` አክሰሶሮችን ያቀርባሉ።
- `PROTOCOL_VERSION_3`፣ `PROTOCOL_VERSION_3_2`፦ የፕሮቶኮል ስሪት ቁጥሮች፤ `SslRequest { direct }` ቀጥተኛ TLS ግንኙነትን ያመለክታል፣ የመጀመሪያው ባይትም TLS ClientHello ነው።
- `PG19_PARAMETER_STATUS`፣ `SERVER_VERSION`፣ `SERVER_VERSION_NUM`፣ `CLIENT_ENCODING`፣ `DATE_STYLE`፣ `TIME_ZONE`፦ የ PG 19 መነሻ ስምምነት ፓራሜትሮች።
- `StartupParamBuilder`፦ `name\0value` የመለኪያ ጥንዶችን ይገጣጥማል፤ `StartupParam` የባይት ኢተሬተሩን ይወስዳል።
- `FeMessage`፦ `Query`፣ `Parse`፣ `Bind`፣ `Describe`፣ `Execute`፣ `Close`፣ `Sync`፣ `Flush`፣ `Terminate`፣ `CopyData`፣ `CopyDone`፣ `CopyFail`፣ `PasswordMessage`፣ `SaslInitialResponse`፣ `SaslResponse`።
- `AuthKind`፦ የሚካፈለው `p` ምልክት እንደ ግልጽ/MD5 ምስጢር ወይም እንደ SASL ምላሽ እንዲተረጎም ይወስናል።

### ኋላ ጎን

- `BeMessage`፦ ሁሉንም `Authentication*`፣ `ParameterStatus`፣ `BackendKeyData`፣ `ReadyForQuery`፣ `RowDescription`፣ `DataRow`፣ `CommandComplete`፣ `ParseComplete`፣ `BindComplete`፣ `CloseComplete`፣ `NoData`፣ `ParameterDescription`፣ `EmptyQueryResponse`፣ `NegotiateProtocolVersion`፣ `ErrorResponse`፣ `NoticeResponse`፣ `NotificationResponse`፣ `CopyInResponse`፣ `CopyOutResponse`፣ `CopyBothResponse`፣ `CopyData`፣ `CopyDone` እና `CopyFail` ይጠቃል።
- `ErrorResponse`፦ ሙሉ የ`S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ፊልዶች።
- `SqlState`፦ አምስት-ባይት SQLSTATE፤ ተለመዱ ሁኔታዎች በተያያዙ ቋሚዎች ቀርበዋል፤ የትራንዚክሽን ጊዜ ማለፍ `25P04`፣ የባዶ ጊዜ ትራንዚክሽን ጊዜ ማለፍ `25P03`፣ መዝጊያው አይገኝም `55P03`፣ የባደ ስሪት ጊዜ ማለፍ `57P05`፣ የትራንዚክሽን ስህተት `25P02`፣ የሞት ግጭት `40P01` እና በቀጥታ የሚሠራ ትራንዚክሽን ውስጥ የተከለከለ ድርጊት `25001` ይካተታሉ።
- `FieldDescription`፦ የኮለም ስም፣ የጠረጴዛ OID፣ የባህሪ ቁጥር፣ የዓይነት OID፣ ስፋት፣ የዓይነት ማሻሻያ እና ቅርጽ፤ `new_array` አንድ-ልኬት የኮለም አረፋ ይፈጥራል፣ የአካል ዓይነት የአረፋ OID ከሌለው `None` ይመልሳል።

### ኮድ ማድረግና ገደቦች

- `WireBuf`፦ የኢንኮዲንግ ዒላማ ኢንተርፌስ፤ `Vec<u8>` መነሻው ትግበራ ነው፤ የአውታረ መረብ ንብርብሩ ለተጠራቀመ የመላኪያ ቡፈር ይህንን ኢንተርፌስ ሊተገብርና መልእክቶቹን በቀጥታ ወደ ቡፈሩ ሊጽፍ ይችላል።
- `MAX_FRAME_LEN`፦ ለእያንዳንዱ ፍሬም መነሻው ከፍተኛ ወሰን 64 MiB ነው፤ ከዚህ ወሰን በላይ የተገለጸ ርዝመት ይጠረገማል።
- `MAX_UNAUTH_FRAME_LEN`፦ ማረጋገጫ ከመጠናቀቁ በፊት ለእያንዳንዱ ፍሬም ከፍተኛ ወሰን 16 KiB ነው፤ ይህም ያልተረጋገጡ ግንኙነቶች የቡፈር አጠቃቀምን እንዳያሳድጉ ይከላከላል።
- `MAX_PARAM_COUNT`፣ `MAX_FIELD_COUNT`፣ `MAX_ARRAY_LEN`፦ የመለኪያዎች ብዛት፣ የውጤት ኮለሞች ብዛት እና የአረፋ አባላት ብዛት ከፍተኛ ወሰኖች።
- `MAX_SASL_METHOD`፦ በአንድ የማረጋገጫ ጥያቄ ውስጥ ሊታወጁ የሚችሉ የSASL ዘዴዎች ከፍተኛ ብዛት።
- `MAX_STARTUP_PACKET_LEN`፦ የመነሻ ፓኬት ከፍተኛ መጠን፣ ከPostgreSQL 10000 ባይቶች ጋር ይስማማል።

### የዓይነት OID እና Datum

- `array_oid`፣ `element_oid`፣ `is_array_oid`፣ `type_len`፦ ለስኬላር እና ለአረፋ OIDዎች ያለው ወጥ ማሰሪያ፤ `anydb_pg_err::OidMap` እና `SqlType`ን በቀጥታ ይጠቀማል፣ ደጋግሞ የሚጠቀሙ የአረፋ OID ሰንጠረዦችን መጠበቅ አያስፈልግም፤ `typlen` ቋሚ-ርዝመት ያላቸውን ዓይነቶች ይሸፍናል፣ `cstring` `-2` ሲሆን `vector` ደግሞ ተለዋዋጭ-ርዝመት ነው።
- `DynamicOidMap`፦ በቅዳሜ ፍሰት ውስጥ ያለው `Type ('Y')` መሠረት ከታዋቂው ዳይናሚክ OID ይማራል፤ `i8`፣ `u8`፣ `u16`፣ `u32`፣ `u64`፣ `i128`፣ `u128` እና `vector`ን በOID ወይም በዓይነት ስም ለሁለት አቅጣጫዊ ማግኘት ይደግፋል።
- `encode_datum_text`፣ `encode_datum_binary`፦ ምህዋሮች በ`itoa`፣ የሰሌዳ ቁጥሮች ደግሞ በ`zmij` በቀጥታ ወደ የውጤት ቡፈር ይጻፋሉ።
- `encode_datum_typed`፦ በኮለም ዓይነት መሠረት `inet` እና `cidr` የጽሑፍ ቅድመ-ቅጥያዎችን እንዲሁም የባይናሪ `is_cidr` ምልክት ይለያያል፤ ለ`timestamptz` ጽሑፍ `+00` የማዛወሪያ ይጨምራል።
- `DecodeBuf`፦ የጽሑፍ እና የባይናሪ ዲኮዲንግ፤ ጽሑፍ እና የባይት ሕብረቁምፊዎች ከእታወቁ ይወሰዳሉ፣ `numeric`፣ የተሸፈነ `bytea`፣ `vector` እና የባይናሪ `varbit` ግን ከውስጣዊ ቡፈር ይወሰዳሉ።
- `bool`፣ ሁሉንም የምህዋር ስፋቶች፣ `float4`/`float8`፣ `text`፣ `bytea`፣ `uuid`፣ `timestamp`፣ `timestamptz`፣ `date`፣ `time`፣ `timetz`፣ `interval`፣ `vector`፣ `jsonb`፣ `pg_lsn`፣ `bit`/`varbit`፣ `inet`/`cidr` እና `numeric`ን ያካትታል።
- `pg_lsn` ወደ `Uint8` ይዲኮዳል፣ `varbit` ጽሑፍ ደግሞ ወደ `Text` ይዲኮዳል፤ ሁለቱም በ`Datum` ውስጥ የራሳቸው ልዩ ቅርጽ የላቸውም።
- `timestamp` `infinity` እና ብዙ-ልኬት አረፋዎች ከ`Datum` የሚገለጽበትን ወሰን ያልፋሉ፤ `Unsupported` ስህተት ይመለሳል።
- `encode_array_text`፣ `decode_array_text`፣ `encode_array_binary`፣ `decode_array_binary`፦ የአንድ-ልኬት አረፋዎች የጽሑፍ እና የባይናሪ ቅርጾች፤ እያንዳንዱ አባል በተገለጸው ዓይነት ተከታታይ ይኮዳል።
- `encode_record_binary`፣ `decode_record_binary`፦ ስም የሌላቸው የተዋሃዱ ዓይነት `record` (OID 2249) የባይናሪ ሜዳዎች ቅደም ተከተል፤ እያንዳንዱ ሜዳ ጭነት በዓይነቱ እንደራሱ ይቆያል፣ `text[]` እንደሆኑ አረፋዎችም ውስጥ ሊዋሃዱ ይችላሉ።
- `encode_record_array_binary`፣ `decode_record_array_binary`፦ `_record` አረፋ (OID 2287) የባይናሪ መሄድና መመለስ፤ የአረፋው ራስ እና የእያንዳንዱ አባል ርዝመት በቋሚ-መጠን መዋቅሮች በአንድነት ይተረጎማሉ።
- `ArrayHead`፣ `ArrayDimHead`፣ `RecordHead`፣ `RecordFieldHead`፦ ትልቅ-ጫፍ `I32`/`U32` የሚጠቀሙ `zerocopy` ቋሚ-መጠን ያላቸው መዋቅሮች፤ የአረፋዎች እና የተዋሃዱ መዝገቦች ቅድመ-ቅጥያዎች ከእንግዲህ በባይት ርቀት በእጅ አይቆረጡም።
- `RECORD_OID`፣ `RECORD_ARRAY_OID`፣ `UNKNOWN_OID`፦ ለ`record`፣ `_record` እና `unknown` መደበኛ OID ቋሚዎች፤ `unknown` መለኪያ በጽሑፍ እና በባይናሪ ቅርጾች ሁለቱም ለጽሑፍ ይታጠጋል።

### SCRAM እና MD5

- `ServerSecret`፦ `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`ን ይተረጉማል፣ ይፈጥራል እና ይወጣል።
- ደንበኛውና አገልጋዩ PBKDF2ን ከመፈጸማቸው በፊት ለስላሳውን በSASLprep (RFC 4013) ያደራጃሉ፤ ማደራጀት ካልተቻለ ወደ መጀመሪያው ባይት ይመለሳሉ፣ ይህም ከPostgreSQL ተግባር ጋር ይስማማል።
- `ServerExchange`፦ ሦስት-ደረጃ የአገልጋይ ማገናኘት፤ `client_first` `server-first-message`ን ይመልሳል፣ `client_final` ማስረጃውን ያረጋግጣል እና `server-final-message`ን ይመልሳል።
- `ClientExchange`：የክላይንት ማግኘት፤ `first`、`final_message`、`verify_server_final`።
- `md5_password`፦ የአሮጌውን PostgreSQL `md5(md5(password || user) || salt)` ምላሽ ይፈጥራል።

### ሎጂካዊ ቅዳት

- `ReplMsg`፦ በ`CopyBoth` ፍሰት ላይ ያሉ `XLogData` (`'w'`)፣ `PrimaryKeepalive` (`'k'`)፣ `StandbyStatusUpdate` (`'r'`) እና `HotStandbyFeedback` (`'h'`)፤ በመኮዳት ጊዜ የውጭውን `CopyData` ምልክት ይተዋል፣ `parse`ም ይህን ጭነት ይቀበላል።
- `PgOutputMsg`፦ `Begin`፣ `Commit`፣ `Origin`፣ `Message ('M')`፣ `Type`፣ `Relation`፣ `Insert`፣ `Update`፣ `Delete`፣ `Truncate`፣ እንዲሁም v2 የፍሰት ትራንዝክሽኖች፣ v3 `BeginPrepare ('b')`/ሁለት-ደረጃ ማስረጃ እና v4 የተሰፋው `StreamAbort`፤ `Prepare` እና `StreamPrepare` ተመሳሳይ አወቃቀርን ይጋራሉ፣ ሁለቱም በ`flag` ይጀምራሉ። ከv2 ጀምሮ የፍሰት ትራንዝክሽኖች `xid`ን ከ`Message`/`Type`/`Relation` ምልክት ባይቶች በቀጥታ በኋላ ያስቀምጣሉ፣ እንዲሁም `parse_in_stream`ን ይሰጣሉ።
- `PgOutputVersion`፦ `V1` እስከ `V4`፤ `StreamAbort` በv2/v3 ውስጥ `xid` እና `subxid`ን ብቻ ይይዛል፣ v4 ደግሞ `abort_lsn` እና `abort_time`ን ይጨምራል፤ መኮዳትና መተረጎም በትክክል በቅርጸት መጠን አወቃቀሩን ይመርጣሉ።
- `TupleData`፣ `TupleValue`፣ `OldTuple`፦ ለአራቱ የኮለም እሴት ዓይነቶች `'n'`፣ `'u'`፣ `'t'` እና `'b'` የፍሬም ባይቶችን ያለመቅዳት ይወስዳሉ።
- `PgLsn`፦ `X/YYYYYYYY` ሄክሳደሲማል ቅርጽን ያሳያል እና ይተረጉማል፤ `PG_EPOCH_UNIX_MICRO` እና `PG_EPOCH_UNIX_DAY` ከ2000-01-01 ዘመን ጀምሮ ያሉ ርቀቶችን ይሰጣሉ።
