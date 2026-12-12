# anydb_pg_proto

PostgreSQL v3 വയർ പ്രോട്ടോക്കോളിനായുള്ള ശുദ്ധ Rust എൻകോഡർ-ഡികോഡർ: ഫ്രണ്ട്-എൻഡും ബാക്ക്-എൻഡുമായുള്ള പേയ്‌മെന്റുകൾ, SCRAM-SHA-256 ഇരുവശ ഹാൻഡ്‌ഷേക്ക്, `anydb_base::Datum`-നോട് ബന്ധിപ്പിച്ച ടെക്സ്റ്റ്, ബൈനറി ഫോർമാറ്റുകൾ, കൂടാതെ ലോജിക്കൽ റെപ്ലിക്കേഷന് ആവശ്യമായ `CopyBoth`, `pgoutput` v1–v4 എൻകോഡിംഗ്-ഡികോഡിംഗ്.

അസിങ്ക്രണസ് റൺടൈമിനെ ആശ്രയിക്കുന്നില്ല, socket ഉൾക്കൊള്ളുന്നില്ല. പേയ്‌മെന്റുകൾ സ്വീകരിച്ച ബൈറ്റുകൾ നേരിട്ട് ബോറോ ചെയ്യുന്നു; എൻകോഡിങ് കോൾ ചെയ്യുന്നവർ നടപ്പിലാക്കുന്ന `WireBuf`-ലേക്ക് എഴുതുന്നു, നെറ്റ്‌വർക്ക് ലെയർക്ക് പൂൾ ചെയ്ത സെൻഡ് ബ്ലോക്കുകളിൽ നേരിട്ട് എഴുതി സ്ഥലത്തുതന്നെ നാല്-ബൈറ്റ് ദൈർഘ്യം തിരികെ നിറയ്ക്കാം. ഫ്രാഗ്മെന്റേഷനും പാകറ്റ് സ്ടിക്കിംഗും നെറ്റ്‌വർക്ക് ലെയർ കൈകാര്യം ചെയ്യുന്നു; ഈ crate ഏക ഫ്രെയിമിലെ ബൈറ്റ് എണ്ണവും പാരാമീറ്റർ എണ്ണവും മാത്രം പരിശോധിക്കുന്നു.

എക്സ്‌റ്റൻഡഡ് ക്വറികളിലെ `Parse` പാരാമീറ്റർ OID-കളും `Bind` പാരാമീറ്റർ മൂല്യങ്ങളും ഫോർമാറ്റ് കോഡുകളും സാധാരണ വ്യാപ്തിയിൽ നേരിട്ട് ഇൻലൈനായി സൂക്ഷിക്കുന്നു (8 പാരാമീറ്ററുകൾ, 2 ഫോർമാറ്റ് കോഡുകൾ); ഓരോ മെസേജും ഈ ലിസ്റ്റുകൾക്കായി വെറും ഹീപ്പ് മെമ്മറി അലോകേറ്റ് ചെയ്യുന്നില്ല; ഇൻലൈൻ കപ്പാസിറ്റി കവിയുമ്പോൾ മാത്രം ഹീപ്പിലേക്ക് മടങ്ങും.

ആരംഭ ഘട്ടത്തിൽ v3.0 മുതൽ v3.2 വരെ പിന്തുണയ്ക്കുന്നു: `CancelRequest`, `BackendKeyData` എന്നിവയിലെ കീ ദൈർഘ്യം ഓൺലൈൻ ദൈർഘ്യം അനുസരിച്ച് പാർസ് ചെയ്യുന്നു; v3.2-ൽ 4 മുതൽ 256 ബൈറ്റ് വരെ കീ ഉണ്ടായേക്കാം. `PG19_PARAMETER_STATUS` PG 19 ആരംഭം പൂർത്തിയായ ശേഷം തിരികെ അയയ്ക്കേണ്ട സ്റ്റാൻഡേർഡ് പാരാമീറ്ററുകൾ നൽകുന്നു.

## ഉപയോഗം

### പേയ്‌മെന്റുകളും ഫ്രെയിമുകളും

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ആരംഭ പാരാമീറ്ററുകൾ builder-നെ ബോറോ ചെയ്യുന്നു; എൻകോഡിങ് പൂർത്തിയാകുന്നതുവരെ അവ ജീവിതക്ഷമത നിലനിർത്തണം
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query, Sync എന്നിവ തൊട്ടടുത്ത രണ്ട് പേയ്‌മെന്റുകളാണ്; പാർസർ അതേ ബൈറ്റ് സെഗ്മെന്റിൽനിന്ന് അവ ക്രമമായി വായിക്കുന്നു
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // എക്സ്‌റ്റൻഡഡ് ഇന്റിജറുകൾ സ്ഥിര OID-ഉം ബിഗ്-എൻഡിയൻ ബൈനറി ഫോർമാറ്റും ഉപയോഗിക്കുന്നു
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

മുഴുവൻ ഉദാഹരണവും `examples/wire_round_trip.rs`-ൽ കാണുക.

ഡികോഡിംഗ് ഫലം ഇൻപുട്ട് ബൈറ്റുകളെ ബോറോ ചെയ്യുന്നതിനാൽ, അടുത്ത പാർസിങ്ങിന് മുമ്പ് മുൻ പേയ്‌മെന്റ് ഉപേക്ഷിക്കണം.

### അംഗീകാരം

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // യഥാർഥ ഡിപ്ലോയ്‌മെന്റിൽ verifier pg_authid-ൽനിന്നാണ് ലഭിക്കുന്നത്
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // സ്ഥിര nonce ആവർത്തനസാധ്യത വർധിപ്പിക്കുന്നു; സെർവർക്ക് ServerExchange::random ഉപയോഗിക്കാം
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

മുഴുവൻ ഉദാഹരണവും `examples/scram_handshake.rs`-ൽ കാണുക.

## ഇന്റർഫേസുകൾ

### ആരംഭവും ഫ്രണ്ട്-എൻഡും

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ലെ `secret` ബോറോ ചെയ്ത സ്ലൈസാണ്, ദൈർഘ്യ പരിധി 4 മുതൽ 256 ബൈറ്റ് വരെ. ആരംഭ പാരാമീറ്ററുകൾ `user`, `database`, `options`, `application_name` ആക്‌സസറുകൾ നൽകുന്നു.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: പ്രോട്ടോക്കോൾ പതിപ്പ് നമ്പറുകൾ; `SslRequest { direct }` ആദ്യ ബൈറ്റ് തന്നെ TLS ClientHello ആയിരിക്കുന്ന നേരിട്ടുള്ള TLS കണക്ഷൻ സൂചിപ്പിക്കുന്നു.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ആരംഭ നെഗോഷിയേഷൻ പാരാമീറ്ററുകൾ.
- `StartupParamBuilder`: `name\0value` പാരാമീറ്റർ ജോഡികൾ ചേർക്കുന്നു; `StartupParam` അതിന്റെ ബൈറ്റ് ഇറ്ററേഷൻ ബോറോ ചെയ്യുന്നു.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: പങ്കിട്ട `p` ടാഗ് പ്ലെയിൻ‌ടെക്സ്റ്റ്/MD5 പാസ്‌വേഡായോ SASL പ്രതികരണമായോ പാർസ് ചെയ്യണമെന്ന് തിരഞ്ഞെടുക്കുന്നു.

### ബാക്ക്-എൻഡ്

- `BeMessage`: എല്ലാ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: പൂർണ്ണ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ഫീൽഡുകൾ.
- `SqlState`: അഞ്ച്-ബൈറ്റ് SQLSTATE; സാധാരണ ഉപയോഗിക്കുന്ന അവസ്ഥകൾ അനുബന്ധ കോൺസ്റ്റന്റുകളായി നൽകുന്നു. ട്രാൻസാക്ഷൻ ടൈമൗട്ട് `25P04`, ഇൻആക്ടീവ് ട്രാൻസാക്ഷൻ ടൈമൗട്ട് `25P03`, ലോക്ക് ലഭ്യമല്ല `55P03`, ഇൻആക്ടീവ് സെഷൻ ടൈമൗട്ട് `57P05`, പരാജയപ്പെട്ട ട്രാൻസാക്ഷൻ `25P02`, ഡെഡ്‌ലോക്ക് `40P01`, സജീവ ട്രാൻസാക്ഷനുള്ളിൽ നിരോധിച്ച ഓപ്പറേഷൻ `25001` എന്നിവ ഉൾപ്പെടുന്നു.
- `FieldDescription`: കോളം പേര്, ടേബിൾ OID, അട്രിബ്യൂട്ട് നമ്പർ, ടൈപ്പ് OID, വീതി, ടൈപ്പ് മോഡിഫയർ, ഫോർമാറ്റ്; `new_array` ഒരു-ഡൈമെൻഷണൽ ആറേ കോളം സൃഷ്ടിക്കുന്നു; എലമെന്റ് ടൈപ്പിന് ആറേ OID ഇല്ലെങ്കിൽ `None` തിരികെ നൽകുന്നു.

### എൻകോഡിങ്ങും പരിധികളും

- `WireBuf`: എൻകോഡിംഗ് ലക്ഷ്യ ഇന്റർഫേസ്; `Vec<u8>` ആണ് ഡിഫോൾട്ട് നടപ്പിലാക്കൽ. നെറ്റ്‌വർക്ക് ലെയർക്ക് പൂൾ ചെയ്ത സെൻഡ് ബ്ലോക്കുകൾക്കായി ഇത് നടപ്പിലാക്കി പേയ്‌മെന്റുകൾ നേരിട്ട് സെൻഡ് ബ്ലോക്കുകളിൽ എഴുതാം.
- `MAX_FRAME_LEN`: ഡിഫോൾട്ട് ഏക-ഫ്രെയിം പരിധി 64 MiB; പ്രഖ്യാപിത ദൈർഘ്യം ഈ പരിധി കവിയുന്നുവെങ്കിൽ നിരസിക്കും.
- `MAX_UNAUTH_FRAME_LEN`: അംഗീകാരം പൂർത്തിയാകുന്നതിന് മുമ്പുള്ള ഏക-ഫ്രെയിം പരിധി 16 KiB; അംഗീകരിക്കാത്ത കണക്ഷനുകൾ ബഫർ വലുതാക്കുന്നത് ഒഴിവാക്കുന്നതിനായി.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: പാരാമീറ്ററുകൾ, ഫല കോളങ്ങൾ, ആറേ എലമെന്റുകൾ എന്നിവയുടെ പരമാവധി എണ്ണം.
- `MAX_SASL_METHOD`: ഒരു അംഗീകാര അഭ്യർഥനയിൽ പ്രഖ്യാപിക്കാവുന്ന SASL മെക്കാനിസങ്ങളുടെ പരമാവധി എണ്ണം.
- `MAX_STARTUP_PACKET_LEN`: സ്റ്റാർട്ടപ്പ് പാക്കറ്റിന്റെ പരമാവധി നീളം; PostgreSQL-ലെ 10000 ബൈറ്റുമായി പൊരുത്തപ്പെടുന്നു.

### തരം OID-ഉം Datum-ഉം

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: സ്കെയ്ലർ OID-കളും ആറേ OID-കളുമുള്ള ഏകീകൃതമായ മാപ്പിംഗ്; `anydb_pg_err::OidMap`, `SqlType` എന്നിവ നേരിട്ട് പുനഃപ്രയോഗിക്കുന്നു, ആവർത്തിത ആറേ OID പട്ടികകൾ നിലനിർത്തുന്നില്ല; `typlen` സ്ഥിരവീതിയുള്ള തരങ്ങളെ മറക്കുന്നു, `cstring`-ന് `-2`, `vector`-ന് വേരിയബിൾ നീളം.
- `DynamicOidMap`: റെപ്ലിക്കേഷൻ സ്ട്രീമിലെ `Type ('Y')` അനുസരിച്ച് പബ്ലിഷർ വശത്തെ ഡൈനാമിക് OID-കൾ പഠിക്കുന്നു; OID അല്ലെങ്കിൽ തരപ്പേര് അനുസരിച്ച് `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector` എന്നിവയ്ക്കായി ഇരുദിശ ക്വറികൾ നടത്തുന്നു.
- `encode_datum_text`, `encode_datum_binary`: പൂർണ്ണസംഖ്യകൾ `itoa` ഉപയോഗിച്ച്, ഫ്ലോട്ടിംഗ് പോയിന്റുകൾ `zmij` ഉപയോഗിച്ച് ഔട്ട്പുട്ട് ബഫറിൽ നേരിട്ട് എഴുതുന്നു.
- `encode_datum_typed`: കോളം തരം അനുസരിച്ച് `inet`, `cidr` എന്നിവയുടെ ടെക്സ്റ്റ് പ്രീഫിക്സുകളും ബൈനറി `is_cidr` ഫ്ലാഗും വേർതിരിക്കുന്നു; `timestamptz` ടെക്സ്റ്റിൽ `+00` ഓഫ്‌സെറ്റ് ചേർക്കുന്നു.
- `DecodeBuf`: ടെക്സ്റ്റ്, ബൈനറി ഡീകോഡിംഗ്; ടെക്സ്റ്റും ബൈറ്റ് സ്ട്രിങ്ങുകളും ഇൻപുട്ടിൽ നിന്ന് ബോർക് ചെയ്യുന്നു, `numeric`, എസ്കേപ്പ് ചെയ്ത `bytea`, `vector`, ബൈനറി `varbit` എന്നിവ ആന്തരിക ബഫറിൽ നിന്ന് ബോർക് ചെയ്യുന്നു.
- `bool`, എല്ലാ പൂർണ്ണസംഖ്യാ വീതികളും, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, `numeric` എന്നിവ മറക്കുന്നു.
- `pg_lsn`-നെ `Uint8` ആയി ഡീകോഡ് ചെയ്യുന്നു; `varbit` ടെക്സ്റ്റിനെ `Text` ആയി ഡീകോഡ് ചെയ്യുന്നു; `Datum`-ൽ ഇവയ്ക്ക് സ്വതന്ത്ര വേരിയന്റുകളില്ല.
- `timestamp`-ലെ `infinity`-ഉം ബഹുവിമാന ആറേകളും `Datum`-ന്റെ പ്രതിനിധാന പരിധിയിൽപ്പെടുന്നില്ല; `Unsupported` തെറ്റ് തിരികെ നൽകുന്നു.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ഏകവിമാന ആറേകളുടെ ടെക്സ്റ്റ്, ബൈനറി ഫോർമാറ്റുകൾ; ഓരോ എലിമെന്റും പ്രഖ്യാപിത തരം അനുസരിച്ച് എൻകോഡ് ചെയ്യുന്നു.
- `encode_record_binary`, `decode_record_binary`: അനാമിക കോംപൗണ്ട് `record` (OID 2249)-ന്റെ ബൈനറി ഫീൽഡ് ക്രമം; ഫീൽഡ് പെയ്‌ലോഡുകൾ അവയുടെ സ്വന്തം തരങ്ങളിൽ അതേപടി നിലനിർത്തുന്നു, `text[]` പോലുള്ള ആറേകൾ നെസ്റ്റ് ചെയ്യാം.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ആറേ (OID 2287)-ന്റെ ബൈനറി റൗണ്ട്ട്രിപ്പ്; ആറേ ഹെഡറും ഓരോ എലിമെന്റിന്റെയും നീളവും സ്ഥിരവീതിയുള്ള സ്ട്രക്ചറുകൾ ഉപയോഗിച്ച് വിശകലനം ചെയ്യുന്നു.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` സ്ഥിരവീതിയുള്ള സ്ട്രക്ചറുകൾ; ബിഗ്-എൻഡിയൻ `I32`/`U32` ഉപയോഗിക്കുന്നു. ആറേകളുടെയും കോംപൗണ്ട് റെക്കോർഡുകളുടെയും പ്രീഫിക്സുകൾ ഇനി ബൈറ്റ് ഓഫ്‌സെറ്റുകൾ കണക്കാക്കി കൈകൊണ്ട് സ്ലൈസ് ചെയ്യാതെയാണ്.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, `unknown` എന്നിവയുടെ സ്റ്റാൻഡേർഡ് OID കോൺസ്റ്റന്റുകൾ; `unknown` പരാമീറ്റർ ടെക്സ്റ്റ്, ബൈനറി ഫോർമാറ്റുകളിലും ടെക്സ്റ്റ് ബൈൻഡിങ്ങായി പ്രവർത്തിക്കുന്നു.

### SCRAM-ഉം MD5-ഉം

- `ServerSecret`: `SCRAM-SHA-256$<iteration_count>:<salt>$<StoredKey>:<ServerKey>` പാർസ് ചെയ്യുക, ജനറേറ്റ് ചെയ്യുക, ഔട്ട്പുട്ട് ചെയ്യുക.
- PBKDF2-ന് മുമ്പ് ക്ലയന്റും സർവറും പാസ്‌വേഡിൽ SASLprep (RFC 4013) പ്രയോഗിക്കുന്നു; നോർമലൈസ് ചെയ്യാൻ കഴിയാത്തപ്പോൾ PostgreSQL-നോട് പൊരുത്തപ്പെടുന്ന വിധത്തിൽ ഒറിജിനൽ ബൈറ്റുകളിലേക്ക് ഫോൾബാക്ക് ചെയ്യുന്നു.
- `ServerExchange`: സർവർ വശത്തെ മൂന്ന് ഘട്ട ഹാൻഡ്‌ഷേക്ക്; `client_first`-് `server-first-message` തിരികെ നൽകുന്നു, `client_final` പ്രൂഫ് പരിശോധിച്ച് `server-final-message` തിരികെ നൽകുന്നു.
- `ClientExchange`: ക്ലയന്റ് ഹാൻഡ്‌ഷേക്ക്; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL-ന്റെ പഴയ `md5(md5(password || user) || salt)` പ്രതികരണം ജനറേറ്റ് ചെയ്യുന്നു.

### ലോജിക്കൽ റെപ്ലിക്കേഷൻ

- `ReplMsg`: `CopyBoth` സ്ട്രീമിലെ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), `HotStandbyFeedback` (`'h'`) എന്നിവ; എൻകോഡ് ചെയ്യുമ്പോൾ പുറംതോടിലെ `CopyData` ടാഗ് ഉൾപ്പെടുത്തുന്നില്ല, `parse`-ഉം അതിന്റെ പെയ്‌ലോഡ് മാത്രമേ സ്വീകരിക്കുന്നുള്ളൂ.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, കൂടാതെ v2 സ്ട്രീമിംഗ് ട്രാൻസാക്ഷനുകൾ, v3 `BeginPrepare ('b')`/രണ്ട്-ഘട്ട പ്രിപ്പേർ, v4 വിപുലീകരണമായ `StreamAbort` എന്നിവ; `Prepare`, `StreamPrepare` എന്നിവയുടെ ലേഔട്ട് ഒന്നുതന്നെയാണ്, രണ്ടും `flag`-നോടെ ആരംഭിക്കുന്നു. v2 മുതൽ സ്ട്രീമിംഗ് ട്രാൻസാക്ഷനുകൾ `Message`/`Type`/`Relation` ടാഗ് ബൈറ്റുകൾക്ക് തൊട്ടുപിന്നാലെ `xid` ഉൾപ്പെടുത്തുകയും `parse_in_stream` നൽകുകയും ചെയ്യുന്നു.
- `PgOutputVersion`: `V1` മുതൽ `V4` വരെ; v2/v3-ൽ `StreamAbort`-ന് `xid`, `subxid` എന്നിവ മാത്രമേ ഉള്ളൂ, v4-ൽ `abort_lsn`, `abort_time` എന്നിവ കൂടി ചേർക്കുന്നു; എൻകോഡിംഗ്, ഡീകോഡിംഗ് എന്നിവ പതിപ്പ് അനുസരിച്ച് ലേഔട്ട് കൃത്യമായി തിരഞ്ഞെടുക്കുന്നു.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` എന്ന നാല് തരം കോളം മൂല്യങ്ങൾ സീറോ-കോപ്പി ബോറോമായി ഫ്രെയിം ബൈറ്റുകൾ ഉപയോഗിക്കുന്നു.
- `PgLsn`：`X/YYYYYYYY` ഹെക്സാഡെസിമൽ ഡിസ്പ്ലേയും പാർസിംഗും；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` എന്നിവ 2000-01-01 എപ്പോക്കിൽനിന്നുള്ള ഓഫ്‌സെറ്റുകൾ നൽകുന്നു.
