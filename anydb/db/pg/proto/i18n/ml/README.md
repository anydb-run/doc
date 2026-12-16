# anydb_pg_proto

പുരിസ്റ്റ് Rust codec, PostgreSQL v3 വയർ പ്രോട്ടോക്കോളിനായുള്ള: ഫ്രണ്ട്-എൻഡും ബാക്ക്-എൻഡും സന്ദേശങ്ങൾ, ദ്വിദിശാപര SCRAM-SHA-256 ഹാൻഡ്ഷേക്ക്, `anydb_base::Datum`-മായി കൂടിയുള്ള text- ഉം binary- ഫോർമാറ്റുകൾ, ലോജിക്കൽ റിപ്ലിക്കേഷന് `CopyBoth` ഉം `pgoutput` v1–v4 codec-കളും.

അസിങ്ക് റണ്‍റ്റൈം ആശ്രിതില്ല, സോക്കറ്റ് ownership ഇല്ല. സന്ദേശങ്ങൾ സ്വീകരിച്ച bytes നേരിട്ടു borrow ചെയ്യുന്നു; encoding caller-implemented `WireBuf`-ൽ എഴുതപ്പെടുന്നു, network layer pooled send buffers-ൽ നേരിട്ട് എഴുതി നാല്-ബൈറ്റ് length നേരിടെ backfill ചെയ്യാം. Framing-ും coalescing-ും network layer കൈകാര്യം ചെയ്യുന്നു; ഈ crate per-frame byte counts-ഉം parameter counts-ഉം മാത്രം validate ചെയ്യുന്നു.

Extended queries-ക്ക്, `Parse` parameter OIDs, `Bind` parameter values, format codes സാധാരണ സൈസുകൾക്ക് inline സംരക്ഷിക്കപ്പെടുന്നു (8 parameters, 2 format codes); ഈ ലിസ്റ്റുകൾക്ക് per-message heap allocation ഇല്ല. Inline capacity അതിലംബിച്ചാൽ മാത്രം heap allocation നടക്കുന്നു.

Startup phase v3.0 മുതൽ v3.2 വരെ പിന്തുണയ്ക്കുന്നു: `CancelRequest`-ഉം `BackendKeyData`-യുടെയും key length on-wire length-ൽ നിന്ന് parse ചെയ്യപ്പെടുന്നു, v3.2-ൽ 4 മുതൽ 256 bytes വരെയുള്ള key-കൾ ഉണ്ടാകാം. `PG19_PARAMETER_STATUS` PG 19 startup പൂർത്തിയായ ശേഷം സർവേർ റിപ്പോർട്ട് ചെയ്യാവുന്ന standard parameters ലിസ്റ്റ് ചെയ്യുന്നു.

## ഉപയോഗം

### സന്ദേശങ്ങളും ഫ്രെയിമുകളും

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup params builder-ൽ നിന്ന് borrow ചെയ്യുന്നു; encoding പൂർത്തീകരിക്കാൻവരെ അവ ജീവിതാധാരയുണ്ടായിരിക്കണം
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ഉം Sync-ും അടുത്തടുത്ത രണ്ട് സന്ദേശങ്ങളാണ്; parser ഒരേ byte slice-ൽ നിന്ന് തുടർച്ചയായി അവ വേർതിരിക്കുന്നു
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integers നിശ്ചിത OID-ഉം big-endian binary ഫോർമാറ്റും ഉപയോഗിക്കുന്നു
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

`examples/wire_round_trip.rs`-ൽ പൂർണ്ണ ഉദാഹരണം കാണുക.

ഡീകോഡ് ചെയ്ത ഫലങ്ങൾ input bytes-ൽ നിന്ന് borrow ചെയ്യുന്നതിനാൽ, അടുത്ത parse-ന് മുൻപ് മുൻ സന്ദേശം drop ചെയ്യേണ്ടതുണ്ട്.

### തെളിവ്‌പരിശോധന

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // പ്രൊഡക്ഷനിൽ, verifier pg_authid-ൽ നിന്ന് ആണ് വരുന്നത്
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ഒരു fixed nonce വിശ്വസനീയത നിലനിർത്തുന്നു; servers ServerExchange::random-ലേക്ക് മാറ്റാം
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

`examples/scram_handshake.rs`-ൽ പൂർണ്ണ ഉദാഹരണം കാണുക.

## API

### ആരംഭനം ഉം ഫ്രണ്ട്-എൻഡ് ഉം

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ലെ `secret` 4 മുതൽ 256 ബൈറ്റ് വരെയുള്ള നീള പരിമിതിയോടെ ഒരു borrowed slice ആണ്. Startup parameters-ൽ `user`, `database`, `options`, `application_name` accessors ലഭ്യമാണ്.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocol version numbers; `SslRequest { direct }` ആദ്യ ബൈറ്റ് TLS ClientHello ആയ straight TLS കണക്ഷൻ അടയാളപ്പെടുത്തുന്നു.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19-ൽ ആരംഭിക്കാനുള്ള ചർച്ചാ പാരാമീറ്ററുകൾ.
- `StartupParamBuilder`: `name\0value` parameter pairs സംയോജിപ്പിക്കുന്നു; `StartupParam` അതിന്റെ byte iterator-നെ borrow ചെയ്യുന്നു.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: shared `p` marker-നെ plain/MD5 password അതോ SASL response അതോ എന്ന് parse ചെയ്യാനാണോ എന്ന് തിരഞ്ഞെടുക്കുന്നു.

### ബാക്ക്-എൻഡ്

- `BeMessage`: എല്ലാ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` സന്ദേശങ്ങൾ.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` — എല്ലാ ഫീൽഡുകളും.
- `SqlState`: അഞ്ച് ബൈറ്റ് SQLSTATE; സാധാരണ conditions associated constants ആയി ലഭ്യമാണ്; transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle session timeout `57P05`, failed transaction `25P02`, deadlock `40P01`, active transaction-ൽ operation disallowed `25001` എന്നിവ ഉൾപ്പെടുന്നു.
- `FieldDescription`: column name, table OID, attribute number, type OID, width, type modifier, format; `new_array` ഒരു ഒന്ന്-മാറ്റമാന array column ഉണ്ടാക്കുന്നു; element type-യ്ക്ക് array OID ഇല്ലെങ്കിൽ `None` തിരികെ നൽകുന്നു.

### എൻകോഡിംഗും ലിമിറ്റുകളും

- `WireBuf`: encoding target interface; `Vec<u8>` default implementation; network layer pooled send buffers-ന് implement ചെയ്യാവുന്നതായതിനാൽ messages നേരിട്ട് buffer-ലേക്ക് എഴുതാം.
- `MAX_FRAME_LEN`: default per-frame limit 64 MiB; ഈ limit-േക്കാൾ വലിയ declared length reject ചെയ്യുന്നു.
- `MAX_UNAUTH_FRAME_LEN`: authentication complete ആകുന്നതിന് മുൻപുള്ള per-frame limit 16 KiB; unauthenticated connections buffer usage വിപുലീകരിക്കുന്നത് തടയുന്നു.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parameter count, result column count, array element count എന്നിവയുടെ upper limits.
- `MAX_SASL_METHOD`: ഒരു single authentication request-ൽ advertise ചെയ്യുന്ന SASL mechanisms-ന്റെ എണ്ണത്തിന്റെ upper limit.
- `MAX_STARTUP_PACKET_LEN`: maximum startup packet size, PostgreSQL-ന്റെ 10000 bytes-ന് തുല്യം.

### Type OIDs and Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: scalar and array OIDs-ന് മidden unified mapping; duplicate array OID table maintain ചെയ്യാതെ `anydb_pg_err::OidMap` and `SqlType` directly reuse ചെയ്യുന്നു; `typlen` fixed-width types-നെ cover ചെയ്യുന്നു, `cstring` is `-2`, `vector` is variable-length.
- `DynamicOidMap`: replication stream-ൽ `Type ('Y')`-ന്റെ അടിസ്ഥാനത്തിൽ publisher-ൽ നിന്ന് dynamic OIDs പഠിക്കുന്നു; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector` എന്നിവയ്ക്ക് OID അല്ലെങ്കിൽ type name വെച്ച് bidirectional lookup support ചെയ്യുന്നു.
- `encode_datum_text`, `encode_datum_binary`: പൂർണ്ണസംഖ്യകൾ `itoa` വഴിയും ദശാംശസംഖ്യകൾ `zmij` വഴിയും ഔട്ട്പുട്ട് ബഫറിലേക്ക് നേരിട്ട് എഴുതിക്കുന്നു.
- `encode_datum_typed`: കോളം ടൈപ്പിന്റെ അടിസ്ഥാനത്തിൽ `inet`-ഉം `cidr`-ഉം തമ്മിലുള്ള ടെക്സ്റ്റ് പ്രിഫിക്സിനെയും ബൈനറി `is_cidr` ഫ്ലാഗിനെയും തിരിച്ചറിയിക്കുന്നു; `timestamptz` ടെക്സ്റ്റിന് `+00` ഓഫ്സറ്റ് ചേർക്കുന്നു.
- `DecodeBuf`: ടെക്സ്റ്റും ബൈനറി ഡികോഡിംഗും; ടെക്സ്റ്റും ബൈറ്റ് സ്ട്രിംഗുകളും ഇൻപുട്ടിൽ നിന്ന് റഫറൻസ് എടുക്കുന്നു, എന്നാൽ `numeric`, എസ്കേപ്പ് ചെയ്ത `bytea`, `vector`, ബൈനറി `varbit` എന്നിവ ഐന്റണൽ ബഫറിൽ നിന്ന് റഫറൻസ് എടുക്കുന്നു.
- `bool`, എല്ലാ ഇന്റീജർ വീദുകളും, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, `numeric` എന്നീ ടൈപ്പുകൾ ഉൾപ്പെടുന്നു.
- `pg_lsn` നെ `Uint8` ആയി ഡികോഡ് ചെയ്യുകയും `varbit` ടെക്സ്റ്റ് `Text` ആയി ഡികോഡ് ചെയ്യുകയും ചെയ്യുന്നു; ഇവ രണ്ടിനും `Datum`-ൽ പ്രത്യേക വേരിയന്റ് ഇല്ല.
- `timestamp`-നുള്ള `infinity`യും മൾട്ടിഡിമെൻഷണൽ അറേകളും `Datum`-ന്റെ പ്രകടിപ്പിക്കാവുന്ന പരിധി അതീതമാണ്; `Unsupported` എറർ തിരച്ചിലിക്കുന്നു.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ഏക-മാന അറേകൾക്കുള്ള ടെക്സ്റ്റും ബൈനറി ഫോർമാറ്റുകളും; ഓരോ എലമെന്റും അതിന്റെ പ്രഖ്യാപിത ടൈപ്പിനനുസരിച്ച് എൻകോഡ് ചെയ്യുന്നു.
- `encode_record_binary`, `decode_record_binary`: അപേക്ഷണരഹിതമായ കംപോസിറ്റ് `record`-ിനുള്ള (OID 2249) ബൈനറി ഫീൽഡ് ക്രമം; ഓരോ ഫീൽഡ് പേലോഡും അതിന്റെ ടൈപ്പിനനുസരിച്ച് മാറ്റമില്ലാതെ നിലനിർത്തുന്നു, `text[]` തുടങ്ങിയ അറേകൾ റിസേറ്റ്ഡ് ആകാം.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` അറേകൾക്കുള്ള (OID 2287) ബൈനറി റൗണ്ട്-ട്രിപ്പ്; അറേ ഹെഡറും ഓരോ എലമെന്റ് നീളവും ഫിക്സ്ഡ്-സൈസ് സ്ട്രക്ട് വഴി ഒരേപോലെ പേഴ്സ് ചെയ്യുന്നു.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ബിഗ്-എൻഡിയൻ `I32`/`U32` ഉപയോഗിക്കുന്ന `zerocopy` ഫിക്സ്ഡ്-സൈസ് സ്ട്രക്ചറുകൾ; അറേയും കംപോസിറ്റ്-റെക്കോർഡ് ഹെഡറുകളും ഇനി മാനുവലായി ബൈറ്റ് ഓഫ്സറ്റിൽ ഛേദിച്ചു കൈകാര്യം ചെയ്യില്ല.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, `unknown` എന്നിവയ്ക്കുള്ള സ്റ്റാൻഡേർഡ് OID സ്ഥിരാങ്കങ്ങൾ; `unknown` പാരാമീറ്ററുകൾ ടെക്സ്റ്റ് ഉം ബൈനറി ഫോർമാറ്റുകളിലും ടെക്സ്റ്റ് ആയി ബൈൻഡ് ചെയ്യുന്നു.

### SCRAM and MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` പേഴ്സ് ചെയ്ത്, ജനറേറ്റ് ചെയ്ത്, പുറപ്പെടുവിക്കുക.
- ക്ലയന്റും സെർവറും PBKDF2-ന് മുമ്പ് പാസ്‌വേഡിന് SASLprep (RFC 4013) പ്രയോഗിക്കുന്നു; നോർമലൈസേഷൻ സാധ്യമല്ലെങ്കിൽ, PostgreSQL-ൽ നിന്ന് വ്യത്സനമില്ലാതെ റോ ബൈറ്റുകളിലേക്ക് തിരിച്ചുപോകുന്നു.
- `ServerExchange`: മൂന്ന് ഘട്ട സെർവർ-സൈഡ് ഹാൻഡ്ഷേക്ക്; `client_first` `server-first-message` തിരിച്ചു നൽകുന്നു, `client_final` പ്രൂഫ് വെരിഫൈ ചെയ്ത് `server-final-message` തിരിച്ചു നൽകുന്നു.
- `ClientExchange`: ക്ലയന്റ്-സൈഡ് ഹാൻഡ്ഷേക്ക്; `first`, `final_message`, `verify_server_final`.
- `md5_password`: പാദ്രമിതമായ PostgreSQL `md5(md5(password || user) || salt)` മറുപടി പുറപ്പെടുവിക്കുന്നു.

### ലോജിക്കൽ റിപ്പ്ലിക്കേഷൻ

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), `HotStandbyFeedback` (`'h'`) എന്നിവ ഒരു `CopyBoth` സ്റ്റ്രീമിൽ; എൻകോഡിംഗ് ബാഹ്യ `CopyData` ഘടകം ഒഴിവാക്കുന്നു, `parse` ഇതുപോലെ പേയ്ലോഡ് സ്വീകരിക്കുന്നു.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` എന്നിവയോടൊപ്പം v2 സ്റ്റ്രീമിംഗ് ട്രാൻസാക്ഷനുകൾ, v3 `BeginPrepare ('b')`/രണ്ട്-ഘട്ടം, v4-വിപുലീകരിച്ച `StreamAbort`; `Prepare`-ഉം `StreamPrepare`-ഉം ഒരേ ഘടന പങ്കിടുന്നു, രണ്ടും `flag`-తో തുടങ്ങുന്നു. v2 മുതൽ, സ്റ്റ്രീമിംഗ് ട്രാൻസാക്ഷനുകൾ `Message`/`Type`/`Relation` ഘടക ബൈറ്റിന് ശേഷം `xid` നേരിട്ട് സ്ഥാപിക്കുന്നു, `parse_in_stream` നൽകുന്നു.
- `PgOutputVersion`: `V1` മുതൽ `V4` വരെ; `StreamAbort` v2/v3-ൽ `xid`-ഉം `subxid`-ഉം മാത്രമേ താങ്ങൂ, v4-ൽ `abort_lsn`-ഉം `abort_time`-ഉം ചേരുന്നു; എൻകോഡിംഗും ഡിക്യോഡിംഗും പതിപ്പ് അനുസരിച്ച് ഘടന കർശനമായി തിരഞ്ഞെടുക്കുന്നു.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` എന്ന നാല് കോളം മൂല്യ തരങ്ങൾക്കായി ഫ്രേം ബൈറ്റുകളുടെ സീരോ-കോപ്പി ലോണിംഗ്.
- `PgLsn`: `X/YYYYYYYY`-ന്റെ ഹെക്സഡെസിമൽ പ്രദർശനവും പാർസിംഗും; `PG_EPOCH_UNIX_MICRO`-ഉം `PG_EPOCH_UNIX_DAY`-ഉം 2000-01-01 ഏപ്പോക്ക് മുതലുള്ള ഓഫ്സറ്റുകൾ നൽകുന്നു.
