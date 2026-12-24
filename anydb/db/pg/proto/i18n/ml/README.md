# anydb_pg_proto

ശുദ്ധ Rust-ൽ നടപ്പാക്കിയ PostgreSQL v3 വയർ പ്രോട്ടോക്കോൾ കോഡെക്ക്: ഫ്രണ്ട്എൻഡ്, ബാക്കെൻഡ് സന്ദേശങ്ങൾ, ഇരുവശത്തുമുള്ള SCRAM-SHA-256 ഹാൻഡ്ഷേക്ക്, `anydb_base::Datum`-മായി പരസ്പരപ്രവർത്തിക്കുന്ന ടെക്സ്റ്റ്, ബൈനറി ഫോർമാറ്റുകൾ, ലോജിക്കൽ റെപ്ലിക്കേഷനായുള്ള `CopyBoth`, `pgoutput` v1–v4 കോഡെക്കുകൾ എന്നിവ പിന്തുണയ്ക്കുന്നു.

അസിങ്ക് റൺടൈം ആശ്രിതത്വമില്ല; socket ഉടമസ്ഥത സൂക്ഷിക്കുന്നില്ല. സന്ദേശങ്ങൾ സ്വീകരിച്ച ബൈറ്റുകളിൽ നിന്ന് നേരിട്ട് കടമെടുക്കുന്നു; എൻകോഡിംഗ് വിളിക്കുന്നയാൾ നടപ്പാക്കുന്ന `WireBuf`-ലേക്ക് എഴുതുന്നു, നെറ്റ്വർക്ക് ലെയറിന് അത് നേരിട്ട് പൂളിംഗ് ചെയ്ത സെൻഡ് ബഫറിലേക്ക് എഴുതി നാല് ബൈറ്റ് നീള ഫീൽഡ് അതേ സ്ഥലത്ത് പൂരിപ്പിക്കാം. ഫ്രെയിമിംഗും മേർജിംഗും നെറ്റ്വർക്ക് ലെയർ കൈകാര്യം ചെയ്യുന്നു; ഈ crate ഓരോ ഫ്രെയിമിന്റെയും ബൈറ്റ് എണ്ണവും പാരാമീറ്റർ എണ്ണവും മാത്രം പരിശോധിക്കുന്നു.

എക്സ്റ്റൻഡഡ് ക്വറിയിൽ, `Parse`-ന്റെ പാരാമീറ്റർ OID-കൾ, `Bind`-ന്റെ പാരാമീറ്റർ മൂല്യങ്ങളും ഫോർമാറ്റ് കോഡുകളും സാധാരണ വലുപ്പങ്ങൾക്കുള്ളിൽ ഇൻലൈൻ ആയി സൂക്ഷിക്കുന്നു (8 പാരാമീറ്ററുകൾ, 2 ഫോർമാറ്റ് കോഡുകൾ); ഈ ലിസ്റ്റുകൾ ഓരോ സന്ദേശത്തിനും ഹീപ്പ് അലോക്കേഷൻ നടത്തുന്നില്ല. ഇൻലൈൻ ശേഷി കവിയുമ്പോൾ മാത്രമാണ് ഹീപ്പ് അലോക്കേഷൻ സംഭവിക്കുന്നത്.

സ്റ്റാർട്ടപ്പ് ഘട്ടം v3.0 മുതൽ v3.2 വരെ പിന്തുണയ്ക്കുന്നു: `CancelRequest`-ന്റെയും `BackendKeyData`-യുടെയും കീ നീളം വയറിലെ നീളത്തിൽ നിന്ന് പാഴ്സ് ചെയ്ത് ലഭിക്കുന്നു; v3.2-ന് 4 മുതൽ 256 ബൈറ്റ് വരെയുള്ള കീകൾ വഹിക്കാം. `PG19_PARAMETER_STATUS` PG 19 സ്റ്റാർട്ടപ്പ് പൂർത്തിയായ ശേഷം സെർവർ റിപ്പോർട്ട് ചെയ്യേണ്ട സ്റ്റാൻഡേർഡ് പാരാമീറ്ററുകൾ പട്ടികപ്പെടുത്തുന്നു.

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
  // സ്റ്റാർട്ടപ്പ് പാരാമീറ്ററുകൾ builder-ൽ നിന്ന് കടമെടുക്കുന്നു; എൻകോഡിംഗ് പൂർത്തിയാകുന്നതുവരെ അവ ജീവനോടെ നിലനിൽക്കണം
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query-യും Sync-ഉം തുടർച്ചയായ രണ്ട് സന്ദേശങ്ങളാണ്; പാഴ്സർ ഒരേ ബൈറ്റ് സ്ലൈസിൽ നിന്ന് അവ ക്രമമായി വേർതിരിക്കുന്നു
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // എക്സ്റ്റൻഡഡ് ഇന്റിജറുകൾ നിശ്ചിത OID-യും ബിഗ്-എൻഡിയൻ ബൈനറി ഫോർമാറ്റും ഉപയോഗിക്കുന്നു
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

പൂർണ്ണ ഉദാഹരണത്തിന് `examples/wire_round_trip.rs` കാണുക.

ഡീകോഡിംഗ് ഫലം ഇൻപുട്ട് ബൈറ്റുകളിൽ നിന്ന് കടമെടുക്കുന്നു, അതിനാൽ അടുത്ത പാഴ്സിംഗിന് മുമ്പ് മുൻ സന്ദേശം ഉപേക്ഷിക്കേണ്ടതുണ്ട്.

### തെളിവ്‌പരിശോധന

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // പ്രൊഡക്ഷൻ പരിസ്ഥിതിയിൽ, വെരിഫയർ pg_authid-ൽ നിന്നാണ് വരുന്നത്
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // നിശ്ചിത nonce ആവർത്തനീയത ഉറപ്പാക്കുന്നു; സെർവറിന് ServerExchange::random ലേക്ക് മാറാം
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

പൂർണ്ണ ഉദാഹരണത്തിന് `examples/scram_handshake.rs` കാണുക.

## API

### ആരംഭനം ഉം ഫ്രണ്ട്-എൻഡ് ഉം

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ലെ `secret` കടമെടുത്ത സ്ലൈസാണ്, നീളം 4 മുതൽ 256 ബൈറ്റ് വരെ പരിമിതപ്പെടുത്തിയിരിക്കുന്നു. സ്റ്റാർട്ടപ്പ് പാരാമീറ്ററുകൾ `user`, `database`, `options`, `application_name` എന്നിവയുടെ ആക്സസറുകൾ വെളിപ്പെടുത്തുന്നു.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: പ്രോട്ടോക്കോൾ പതിപ്പ് നമ്പറുകൾ; `SslRequest { direct }` നേരിട്ടുള്ള TLS കണക്ഷനെ സൂചിപ്പിക്കുന്നു, അതിന്റെ ആദ്യ ബൈറ്റ് TLS ClientHello ആണ്.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19-ൽ ആരംഭിക്കാനുള്ള ചർച്ചാ പാരാമീറ്ററുകൾ.
- `StartupParamBuilder`: `name\0value` പാരാമീറ്റർ ജോടികൾ ചേർക്കുന്നു; `StartupParam` അതിന്റെ ബൈറ്റ് ഇറ്ററേറ്റർ കടം വാങ്ങുന്നു.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: പങ്കിട്ട `p` അടയാളം പ്ലെയിൻടെക്സ്റ്റ്/MD5 പാസ്‌വേഡ് ആയി പാഴ്‌സ് ചെയ്യണോ SASL പ്രതികരണമായി പാഴ്‌സ് ചെയ്യണോ എന്ന് നിർണ്ണയിക്കുന്നു.

### ബാക്ക്-എൻഡ്

- `BeMessage`: എല്ലാ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` എന്നിവ ഉൾക്കൊള്ളുന്നു.
- `ErrorResponse`: പൂർണ്ണമായ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ഫീൽഡുകൾ.
- `SqlState`: അഞ്ച് ബൈറ്റ് SQLSTATE; സാധാരണ വ്യവസ്ഥകൾ അനുബന്ധ കോൺസ്റ്റന്റുകളായി നൽകിയിരിക്കുന്നു; ഇവയിൽ ട്രാൻസാക്ഷൻ ടൈംഔട്ട് `25P04`, ഐഡിൾ ട്രാൻസാക്ഷൻ ടൈംഔട്ട് `25P03`, ലോക്ക് ലഭ്യമല്ല `55P03`, ഐഡിൾ സെഷൻ ടൈംഔട്ട് `57P05`, ട്രാൻസാക്ഷൻ പരാജയം `25P02`, ഡെഡ്‌ലോക്ക് `40P01`, കൂടാതെ സജീവ ട്രാൻസാക്ഷനിൽ നിരോധിച്ചിരിക്കുന്ന പ്രവർത്തനം `25001` എന്നിവ ഉൾപ്പെടുന്നു.
- `FieldDescription`: നിരയുടെ പേര്, ടേബിൾ OID, ആട്രിബ്യൂട്ട് നമ്പർ, ടൈപ്പ് OID, വീതി, ടൈപ്പ് മോഡിഫയർ, ഫോർമാറ്റ്; `new_array` ഒരു ഡൈമൻഷണൽ അറേ നിര സൃഷ്ടിക്കുന്നു, എലമെന്റ് ടൈപ്പിന് അറേ OID ഇല്ലാത്തപ്പോൾ `None` തിരികെ നൽകുന്നു.

### എൻകോഡിംഗും ലിമിറ്റുകളും

- `WireBuf`: എൻകോഡിംഗ് ടാർഗെറ്റ് ഇന്റർഫേസ്; `Vec<u8>` സ്ഥിരസ്ഥിതി നടപ്പാക്കലാണ്; നെറ്റ്വർക്ക് ലെയറിന് പൂൾ ചെയ്ത സെൻഡ് ബഫറിനായി ഈ ഇന്റർഫേസ് നടപ്പാക്കാം, സന്ദേശം നേരിട്ട് ബഫറിലേക്ക് എഴുതാം.
- `MAX_FRAME_LEN`: ഓരോ ഫ്രെയിമിന്റെയും സ്ഥിരസ്ഥിതി പരിധി 64 MiB; ഇതിലധികമുള്ള പ്രഖ്യാപിത നീളം നിരസിക്കപ്പെടും.
- `MAX_UNAUTH_FRAME_LEN`: ഓതന്റിക്കേഷൻ പൂർത്തിയാകുന്നതിന് മുമ്പുള്ള ഓരോ ഫ്രെയിമിന്റെയും പരിധി 16 KiB, ഓതന്റിക്കേറ്റ് ചെയ്യാത്ത കണക്ഷനുകൾ ബഫർ ഉപയോഗം വീർപ്പിക്കുന്നത് തടയാൻ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`：പാരാമീറ്റർ എണ്ണം, ഫലത്തിലെ കോളങ്ങളുടെ എണ്ണം, ആറേ ഘടകങ്ങളുടെ എണ്ണം എന്നിവയുടെ പരമാവധി പരിധി.
- `MAX_SASL_METHOD`：ഒരു ഓതന്റിക്കേഷൻ അഭ്യർത്ഥനയിൽ അറിയിക്കാവുന്ന SASL മെക്കാനിസങ്ങളുടെ എണ്ണത്തിന്റെ പരമാവധി പരിധി.
- `MAX_STARTUP_PACKET_LEN`：സ്റ്റാർട്ടപ്പ് പാക്കറ്റിന്റെ പരമാവധി വലുപ്പം, PostgreSQL-ന്റെ 10000 ബൈറ്റുകളുമായി ഒത്തുപോകുന്നു.

### Type OIDs and Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`：സ്കെലാർ, ആറേ OID എന്നിവയ്ക്കിടയിലുള്ള ഏകീകൃത മാപ്പിംഗ്, `anydb_pg_err::OidMap`-ഉം `SqlType`-ഉം നേരിട്ട് പുനരുപയോഗിക്കുന്നു; ആവർത്തിക്കുന്ന ആറേ OID പട്ടിക സൂക്ഷിക്കേണ്ടതില്ല; `typlen` നിശ്ചിത നീളമുള്ള തരങ്ങളെ ഉൾക്കൊള്ളുന്നു, `cstring` `-2` ആണ്, `vector` വേരിയബിൾ നീളമുള്ളതാണ്.
- `DynamicOidMap`: പകർപ്പുപ്രവാഹത്തിലെ `Type ('Y')` അടിസ്ഥാനമാക്കി പ്രസാധകനിൽനിന്ന് ഡൈനാമിക OID-കൾ പഠിക്കുന്നു; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector` എന്നിവെ OID അല്ലെങ്കിൽ ടൈപ്പ് പേര് അനുസരിച്ച് ഇരുദിശയിലും തിരയാൻ സാധിക്കുന്നു.
- `encode_datum_text`, `encode_datum_binary`: പൂർണ്ണസംഖ്യകൾ `itoa` ഉപയോഗിച്ചും ദശാംശസംഖ്യകൾ `zmij` ഉപയോഗിച്ചും നേരിട്ട് ഔട്ട്പുട്ട് ബഫറിൽ എഴുതുന്നു.
- `encode_datum_typed`: കോളം ടൈപ്പ് അനുസരിച്ച് `inet`, `cidr` എന്നിവയുടെ ടെക്സ്റ്റ് പ്രീഫിക്സുകളും ബൈനറി `is_cidr` ഫ്ലാഗും വേർതിരിക്കുന്നു; `timestamptz` ടെക്സ്റ്റിന് `+00` ഓഫ്‌സെറ്റ് ചേർക്കുന്നു.
- `DecodeBuf`: ടെക്സ്റ്റ്, ബൈനറി ഡീകോഡിംഗ്; ടെക്സ്റ്റും ബൈറ്റ് സ്ട്രിങ്ങുകളും ഇൻപുട്ടിൽനിന്ന് ഉപയോഗിക്കുന്നു, എന്നാൽ `numeric`, എസ്കേപ്പ് ചെയ്ത `bytea`, `vector`, ബൈനറി `varbit` എന്നിവ ആന്തരിക ബഫറിൽനിന്ന് ഉപയോഗിക്കുന്നു.
- `bool`, എല്ലാ പൂർണ്ണസംഖ്യാ വീതികളും, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, `numeric` എന്നിവ ഉൾപ്പെടുന്നു.
- `pg_lsn`-നെ `Uint8` ആയി ഡീകോഡ് ചെയ്യുന്നു; `varbit` ടെക്സ്റ്റിനെ `Text` ആയി ഡീകോഡ് ചെയ്യുന്നു; `Datum`-ൽ ഇവ രണ്ടിനും പ്രത്യേക വേരിയന്റുകളില്ല.
- `timestamp`-ന്റെ `infinity`-ഉം ബഹുമാന ആറേക്കുകളും `Datum`-ന് പ്രകടിപ്പിക്കാനാകുന്ന പരിധിക്ക് പുറത്താണ്; `Unsupported` പിശക് തിരികെ നൽകും.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ഏകമാന ആറേക്കുകളുടെ ടെക്സ്റ്റ്, ബൈനറി ഫോർമാറ്റുകൾ; ഓരോ എലിമെന്റും അതിന്റെ പ്രഖ്യാപിത ടൈപ്പ് അനുസരിച്ച് വ്യക്തമായി എൻകോഡ് ചെയ്യുന്നു.
- `encode_record_binary`, `decode_record_binary`: അനോണിമസ് കോംപൗണ്ട് ടൈപ്പായ `record`-ന്റെ (OID 2249) ബൈനറി ഫീൽഡ് ക്രമം; ഓരോ ഫീൽഡിന്റെയും പേലോഡ് അതിന്റെ ടൈപ്പ് അനുസരിച്ച് യഥാവത്തായി സൂക്ഷിക്കുന്നു; `text[]` പോലുള്ള ആറേക്കുകൾ നെസ്റ്റ് ചെയ്യാം.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ആറേക്കിന്റെ (OID 2287) ബൈനറി ഫോർമാറ്റിലെ ഇരുദിശാ പരിവർത്തനം; ആറേക്ക് ഹെഡറും ഓരോ എലിമെന്റിന്റെയും ദൈർഘ്യവും സ്ഥിരക്കെട്ട സ്ട്രക്ചറുകൾ ഉപയോഗിച്ച് ഏകീകൃതമായി പാർസ് ചെയ്യുന്നു.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ബിഗ്-എൻഡിയൻ `I32`/`U32` ഉപയോഗിക്കുന്ന `zerocopy` സ്ഥിരക്കെട്ട സ്ട്രക്ചറുകൾ; ആറേക്കുകളുടെയും കോംപൗണ്ട് റെക്കോർഡുകളുടെയും പ്രീഫിക്സുകൾ ഇനി ബൈറ്റ് ഓഫ്‌സെറ്റുകൾ ഉപയോഗിച്ച് കൈകൊണ്ട് സ്ലൈസ് ചെയ്യില്ല.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, `unknown` എന്നിവയുടെ സ്റ്റാൻഡേർഡ് OID കോൺസ്റ്റന്റുകൾ; `unknown` പരാമീറ്റർ ടെക്സ്റ്റ്, ബൈനറി ഫോർമാറ്റുകൾ രണ്ടിലും ടെക്സ്റ്റായി ബന്ധിപ്പിക്കുന്നു.

### SCRAM and MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` പാർസ് ചെയ്യുകയും സൃഷ്ടിക്കുകയും ഔട്ട്പുട്ട് ചെയ്യുകയും ചെയ്യുന്നു.
- ക്ലയന്റും സർവറും PBKDF2 നടപ്പാക്കുന്നതിന് മുമ്പ് പാസ്‌വേഡിന് SASLprep (RFC 4013) നോർമലൈസേഷൻ പ്രയോഗിക്കുന്നു; നോർമലൈസ് ചെയ്യാൻ കഴിയാത്തപ്പോൾ പ്രാഥമിക ബൈറ്റുകൾക്ക് തിരികെ മാറുന്നു; ഇത് PostgreSQL-ന്റെ പെരുമാറ്റവുമായി ഒത്തുചേരുന്നു.
- `ServerExchange`: മൂന്ന് ഘട്ടങ്ങളിലുള്ള സർവർ ഹാൻഡ്‌ഷേക്ക്; `client_first`-് `server-first-message` തിരികെ നൽകുന്നു; `client_final` പ്രൂഫ് പരിശോധിച്ച് `server-final-message` തിരികെ നൽകുന്നു.
- `ClientExchange`: ക്ലയന്റ്-സൈഡ് ഹാൻഡ്ഷേക്ക്; `first`, `final_message`, `verify_server_final`.
- `md5_password`: പഴയ PostgreSQL-ന്റെ `md5(md5(password || user) || salt)` പ്രതികരണം സൃഷ്ടിക്കുന്നു.

### ലോജിക്കൽ റിപ്പ്ലിക്കേഷൻ

- `ReplMsg`: `CopyBoth` പ്രവാഹത്തിലെ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), `HotStandbyFeedback` (`'h'`) എന്നിവ; എൻകോഡ് ചെയ്യുമ്പോൾ പുറംതോടിലെ `CopyData` ടാഗ് ഒഴിവാക്കുന്നു, `parse`-ഉം ഈ പേലോഡ് സ്വീകരിക്കുന്നു.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, കൂടാതെ v2 സ്ട്രീം ട്രാൻസാക്ഷനുകൾ, v3-ലെ `BeginPrepare ('b')`/രണ്ട് ഘട്ട കമ്മിറ്റ്, v4-ൽ ചേർത്ത `StreamAbort` എന്നിവ; `Prepare`, `StreamPrepare` എന്നിവ ഒരേ ലേഔട്ട് പങ്കിടുന്നു; രണ്ടും `flag` ഉപയോഗിച്ച് ആരംഭിക്കുന്നു. v2 മുതൽ സ്ട്രീം ട്രാൻസാക്ഷനുകൾ `Message`/`Type`/`Relation` ടാഗ് ബൈറ്റുകൾക്കു പിന്നാലെ `xid` നൽകുകയും `parse_in_stream` സൗകര്യം ഒരുക്കുകയും ചെയ്യുന്നു.
- `PgOutputVersion`: `V1` മുതൽ `V4` വരെ; v2/v3-ൽ `StreamAbort`-് `xid`, `subxid` എന്നിവ മാത്രമേ ഉൾക്കൊള്ളൂ; v4-ൽ `abort_lsn`, `abort_time` എന്നിവ പുതുതായി ചേർത്തു; എൻകോഡിങ്ങും ഡീകോഡിങ്ങും പതിപ്പ് അനുസരിച്ച് ലേഔട്ട് കൃത്യമായി തിരഞ്ഞെടുക്കുന്നു.
- `TupleData`, `TupleValue`, `OldTuple`: നാല് കോളം മൂല്യ ടൈപ്പുകളായ `'n'`, `'u'`, `'t'`, `'b'` എന്നിവയുടെ ഫ്രെയിം ബൈറ്റുകൾ സീരോ-കോപ്പി രീതിയിൽ ഉപയോഗിക്കുന്നു.
- `PgLsn`: `X/YYYYYYYY` എന്ന ഹെക്സാഡെസിമൽ രൂപത്തിലുള്ള പ്രദർശനവും പാർസിങ്ങും; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` എന്നിവ 2000-01-01 എപ്പോക്കിനെ അപേക്ഷിച്ച് ഓഫ്‌സെറ്റുകൾ നൽകുന്നു.
