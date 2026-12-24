# anydb_pg_proto

શુદ્ધ Rustમાં અમલમાં મૂકાયેલ PostgreSQL v3 વાયર પ્રોટોકોલ એન્કોડર/ડિકોડર: ફ્રન્ટએન્ડ અને બેકએન્ડ સંદેશો, દ્વિદિશાત્મક SCRAM-SHA-256 હેન્ડશેક, `anydb_base::Datum` સાથે પરસ્પર ક્રિયા કરતા ટેક્સ્ટ અને બાઇનરી ફોર્મેટ, તેમજ લૉજિકલ રેપ્લિકેશન માટેના `CopyBoth` અને `pgoutput` v1–v4 એન્કોડર/ડિકોડરને સપોર્ટ કરે છે.

એસિંક્રોનસ રનટાઇમ નિર્ભરતાઓ નથી અને સોકેટનું સ્વામિત્વ પણ રાખતું નથી. સંદેશો માટે પ્રાપ્ત બાઇટ્સને સીધા જ ઉધાર લેવામાં આવે છે; એન્કોડિંગ કૉલર દ્વારા અમલમાં મૂકેલા `WireBuf`માં લખાય છે, જેને નેટવર્ક લેયર સીધું જ પૂલ કરેલા સેન્ડ બફરમાં લખી શકે છે અને તે જ સ્થાને ચાર-બાઇટ લંબાઈ ફિલ્ડ ભરી શકે છે. ફ્રેમિંગ અને મર્જ નેટવર્ક લેયર દ્વારા સંભાળવામાં આવે છે; આ crate માત્ર દરેક ફ્રેમની બાઇટ સંખ્યા અને પેરામીટરની સંખ્યાની ચકાસણી કરે છે.

એક્સ્ટેન્ડેડ ક્વેરીઓ માટે, `Parse`ના પેરામીટર OID, `Bind`ના પેરામીટર મૂલ્યો અને ફોર્મેટ કોડ સામાન્ય કદની મર્યાદામાં ઇનલાઇન રીતે સંગ્રહિત થાય છે (8 પેરામીટર, 2 ફોર્મેટ કોડ); દરેક સંદેશ માટે આ યાદીઓને હીપ પર એલોકેટ કરવામાં આવતી નથી. ઇનલાઇન ક્ષમતા પાર પડે ત્યારે જ હીપ એલોકેશન થાય છે.

શરૂઆતના તબક્કામાં v3.0થી v3.2 સુધીનો સપોર્ટ છે: `CancelRequest` અને `BackendKeyData`ની કી લંબાઈ ઑનલાઇન લંબાઈમાંથી પાર્સ કરવામાં આવે છે; v3.2માં 4થી 256 બાઇટની કી રાખી શકાય છે. `PG19_PARAMETER_STATUS`માં PG 19ની શરૂઆત પૂર્ણ થયા પછી સર્વરે રિપોર્ટ કરવાના ધોરણભૂત પેરામીટરોની યાદી છે.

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
  // શરૂઆતના પેરામીટર બિલ્ડર પાસેથી ઉધાર લેવામાં આવે છે; એન્કોડિંગ પૂર્ણ થાય ત્યાં સુધી તેઓ જીવંત રહેવા જોઈએ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query અને Sync એકબીજાની બાજુમાં આવતા બે સંદેશો છે; પાર્સર તેમને એક જ બાઇટ સ્લાઇસમાંથી ક્રમશઃ બહાર કાઢે છે
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // એક્સ્ટેન્ડેડ ઇન્ટિજરો સ્થિર OID અને બિગ-એન્ડિયન બાઇનરી ફોર્મેટનો ઉપયોગ કરે છે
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

સંપૂર્ણ ઉદાહરણ માટે `examples/wire_round_trip.rs` જુઓ.

ડિકોડિંગના પરિણામો ઇનપુટ બાઇટ્સમાંથી ઉધાર લેવામાં આવે છે, તેથી આગામી પાર્સિંગ પહેલાં અગાઉનો સંદેશ ફેંકી દેવો જરૂરી છે.

### પ્રમાણીકરણ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ઉત્પાદન વાતાવરણમાં વેરિફાયર `pg_authid`માંથી આવે છે
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // સ્થિર nonce પુનરાવર્તનીયતા સુનિશ્ચિત કરે છે; સર્વર `ServerExchange::random` પર સ્વિચ કરી શકે છે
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

સંપૂર્ણ ઉદાહરણ માટે `examples/scram_handshake.rs` જુઓ.

## API

### સ્ટાર્ટઅપ અને ફ્રન્ટ-એન્ડ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`માં રહેલો `secret` એક ઉધાર લેવાયેલ સ્લાઇસ છે, જેની લંબાઈ 4થી 256 બાઇટ સુધી મર્યાદિત છે. શરૂઆતના પેરામીટરો `user`, `database`, `options` અને `application_name` એક્સેસર્સ પ્રદાન કરે છે.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: પ્રોટોકોલ વર્ઝન નંબરો; `SslRequest { direct }` સીધા TLS કનેક્શનને સૂચવે છે અને તેનો પહેલો બાઇટ TLS ClientHello હોય છે.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 સ્ટાર્ટઅપ વાટાઘાટ પેરામીટર્સ.
- `StartupParamBuilder`: `name\0value` પેરામીટર જોડીઓને જોડે છે; `StartupParam` તેના બાઇટ ઇટરેટરને ઉધાર લે છે.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: નક્કી કરે છે કે શેર કરાયેલ `p` ટૅગને પ્લેન-ટેક્સ્ટ/MD5 પાસવર્ડ તરીકે કે SASL પ્રતિભાવ તરીકે પાર્સ કરવો છે.

### બેક-એન્ડ

- `BeMessage`: તમામ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`નો સમાવેશ કરે છે.
- `ErrorResponse`: સંપૂર્ણ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ફિલ્ડ્સ.
- `SqlState`: પાંચ-બાઇટ SQLSTATE; સામાન્ય પરિસ્થિતિઓ સંબંધિત કોન્સ્ટન્ટ્સ તરીકે ઉપલબ્ધ છે; તેમાં ટ્રાન્ઝેક્શન ટાઇમઆઉટ `25P04`, ઇન્વૉલ્વ્ડ ટ્રાન્ઝેક્શન ટાઇમઆઉટ `25P03`, લૉક ઉપલબ્ધ નથી `55P03`, ઇન્વૉલ્વ્ડ સેશન ટાઇમઆઉટ `57P05`, ટ્રાન્ઝેક્શન ફેલિયર `25P02`, ડેડલૉક `40P01`, અને સક્રિય ટ્રાન્ઝેક્શનમાં નિષિદ્ધ ઓપરેશન `25001` સામેલ છે.
- `FieldDescription`: કૉલમનું નામ, ટેબલ OID, એટ્રિબ્યુટ નંબર, ટાઇપ OID, પહોળાઈ, ટાઇપ મોડિફાયર અને ફોર્મેટ; `new_array` એક-પરિમાણીય એરે કૉલમ બનાવે છે અને જો એલિમેન્ટ ટાઇપ માટે એરે OID ન હોય તો `None` પરત કરે છે.

### એન્કોડિંગ અને મર્યાદાઓ

- `WireBuf`: એન્કોડિંગ ટાર્ગેટ ઇન્ટરફેસ; `Vec<u8>` ડિફૉલ્ટ અમલીકરણ છે; નેટવર્ક લેયર પૂલ કરેલા સેન્ડ બફર માટે આ ઇન્ટરફેસનું અમલીકરણ કરી શકે છે અને સંદેશોને સીધા જ બફરમાં લખી શકે છે.
- `MAX_FRAME_LEN`: દરેક ફ્રેમ માટે ડિફૉલ્ટ મહત્તમ મર્યાદા 64 MiB છે; આ મર્યાદાથી વધુ જાહેર કરાયેલી લંબાઈ ધરાવતા સંદેશો નકારી કાઢવામાં આવશે.
- `MAX_UNAUTH_FRAME_LEN`: પ્રમાણીકરણ પૂર્ણ થાય ત્યાં સુધી દરેક ફ્રેમ માટે મહત્તમ મર્યાદા 16 KiB છે, જેથી અપ્રમાણીકૃત કનેક્શન બફરના ઉપયોગને વધારવાનું રોકી શકાય.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: પેરામીટરોની સંખ્યા, પરિણામ કૉલમોની સંખ્યા અને એરે એલિમેન્ટ્સની સંખ્યા માટેની મહત્તમ મર્યાદાઓ.
- `MAX_SASL_METHOD`: એક જ પ્રમાણીકરણ અનુરોધમાં જાહેર કરી શકાય તેવા SASL મિકેનિઝમ્સની મહત્તમ સંખ્યા.
- `MAX_STARTUP_PACKET_LEN`: શરૂઆતના પેકેટની મહત્તમ કદ, જે PostgreSQLની 10000 બાઇટની મર્યાદા સાથે સુસંગત છે.

### ટાઈપ OIDs અને ડેટમ

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: સ્કેલર અને એરે OID વચ્ચેનું એકીકૃત મેપિંગ, જે `anydb_pg_err::OidMap` અને `SqlType`ને સીધા પુનઃઉપયોગ કરે છે અને એરે OIDની પુનરાવર્તિત યાદીઓ જાળવવાની જરૂર રાખતું નથી; `typlen` સ્થિર-લંબાઈના ટાઇપ્સને ઓવરરાઇટ કરે છે, `cstring` માટે `-2` અને `vector` માટે ચલ-લંબાઈ છે.
- `DynamicOidMap` : નકલ પ્રવાહમાં રહેલા `Type ('Y')` ના આધારે પ્રકાશક પાસેથી ગતિશીલ OID શીખે છે; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` અને `vector` માટે OID અથવા પ્રકારના નામ અનુસાર દ્વિમાર્ગી શોધને સમર્થન આપે છે.
- `encode_datum_text`, `encode_datum_binary` : પૂર્ણાંકો `itoa` દ્વારા અને ફ્લોટિંગ-પોઇન્ટ સંખ્યાઓ `zmij` દ્વારા સીધી આઉટપુટ બફરમાં લખાય છે.
- `encode_datum_typed` : કૉલમના પ્રકારના આધારે `inet` અને `cidr` ના ટેક્સ્ટ પ્રીફિક્સ તથા બાઇનરી `is_cidr` ફ્લેગ વચ્ચે ભેદ કરે છે; `timestamptz` ના ટેક્સ્ટમાં `+00` ઑફસેટ ઉમેરે છે.
- `DecodeBuf` : ટેક્સ્ટ અને બાઇનરી ડિકોડિંગ; ટેક્સ્ટ અને બાઇટ સ્ટ્રિંગ્સ ઇનપુટમાંથી ઉધાર લે છે, જ્યારે `numeric`, એસ્કેપ કરેલા `bytea`, `vector` અને બાઇનરી `varbit` આંતરિક બફરમાંથી ઉધાર લે છે.
- `bool`, તમામ પૂર્ણાંક પહોળાઈઓ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` અને `numeric` ને આવરી લે છે.
- `pg_lsn` ને `Uint8` માં ડિકોડ કરાય છે અને `varbit` ટેક્સ્ટને `Text` માં ડિકોડ કરાય છે; `Datum` માં આ બંને માટે કોઈ વિશિષ્ટ વેરિએન્ટ નથી.
- `timestamp` નું `infinity` તથા બહુપરિમાણીય એરે `Datum` ની અભિવ્યક્તિની સીમાની બહાર છે; તેથી `Unsupported` ત્રુટિ પાછી મળશે.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary` : એકપરિમાણીય એરેના ટેક્સ્ટ અને બાઇનરી ફોર્મેટ છે, જે દરેક એલિમેન્ટને તેના જાહેર કરાયેલા પ્રકાર અનુસાર એક પછી એક એન્કોડ કરે છે.
- `encode_record_binary`, `decode_record_binary` : અનામિક કમ્પોઝિટ પ્રકાર `record` (OID 2249) ની બાઇનરી ફિલ્ડ સિલસિલો છે; દરેક ફિલ્ડનો પેલોડ તેના પ્રકાર અનુસાર જેવો તેવો જાળવવામાં આવે છે, અને `text[]` જેવા એરે નેસ્ટ કરી શકાય છે.
- `encode_record_array_binary`, `decode_record_array_binary` : `_record` એરે (OID 2287) નું બાઇનરી આગળ-પાછળ રૂપાંતરણ છે; એરે હેડર અને દરેક એલિમેન્ટની લંબાઈ સ્થિર-પ્રમાણના સ્ટ્રક્ચર દ્વારા એકસરખી રીતે વિશ્લેષિત થાય છે.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead` : મોટા-એન્ડિયન `I32`/`U32` ધરાવતા `zerocopy` સ્થિર-પ્રમાણના સ્ટ્રક્ચર છે; એરે અને કમ્પોઝિટ રેકોર્ડના પ્રીફિક્સ હવે બાઇટ ઑફસેટ દ્વારા મેન્યુઅલ રીતે સ્લાઇસ કરવામાં આવતા નથી.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID` : `record`, `_record` અને `unknown` માટેના પ્રમાણભૂત OID કોન્સ્ટન્ટ છે; `unknown` પેરામીટર ટેક્સ્ટ અને બાઇનરી બંને ફોર્મેટમાં ટેક્સ્ટ તરીકે બાંધાયેલો છે.

### SCRAM અને MD5

- `ServerSecret` : `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` નું વિશ્લેષણ, નિર્માણ અને આઉટપુટ કરે છે.
- ક્લાયન્ટ અને સર્વર બંને PBKDF2 અનુષ્ઠાન કરતાં પહેલાં પાસવર્ડ પર SASLprep (RFC 4013) નોર્મલાઇઝેશન લાગુ કરે છે; જો નોર્મલાઇઝેશન શક્ય ન હોય, તો મૂળ બાઇટ્સ પર પાછા ફરવામાં આવે છે, જે PostgreSQL ના વર્તન સાથે સુસંગત છે.
- `ServerExchange` : ત્રણ-પગલાંનું સર્વર હેન્ડશેક છે; `client_first` `server-first-message` પાછું આપે છે અને `client_final` પુરાવાની ચકાસણી કરીને `server-final-message` પાછું આપે છે.
- `ClientExchange`: ક્લાયન્ટ-સાઈડ હેન્ડશેક; `first`, `final_message`, `verify_server_final`.
- `md5_password` : જૂના સંસ્કરણના PostgreSQL માટેનું `md5(md5(password || user) || salt)` પ્રતિભાવ બનાવે છે.

### લોજિકલ રિપ્લિકેશન

- `ReplMsg` : `CopyBoth` પ્રવાહ પરના `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) અને `HotStandbyFeedback` (`'h'`) છે; એન્કોડિંગ વખતે બાહ્ય `CopyData` ટૅગ છોડી દેવામાં આવે છે અને `parse` પણ આ પેલોડ સ્વીકારે છે.
- `PgOutputMsg` : `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, તેમજ v2 સ્ટ્રીમિંગ ટ્રાન્ઝેક્શન, v3 `BeginPrepare ('b')`/ટૂ-ફેઝ કમિટ અને v4માં ઉમેરાયેલું `StreamAbort`; `Prepare` અને `StreamPrepare` સમાન લેઆઉટ ભાગીસૂત છે અને બંને `flag` થી શરૂ થાય છે. v2 થી, સ્ટ્રીમિંગ ટ્રાન્ઝેક્શન `Message`/`Type`/`Relation` ટૅગ બાઇટ્સ પછી સીધું `xid` મૂકે છે અને `parse_in_stream` પણ પૂરું પાડે છે.
- `PgOutputVersion` : `V1` થી `V4` સુધી; v2/v3 માં `StreamAbort` માત્ર `xid` અને `subxid` ધરાવે છે, જ્યારે v4 માં `abort_lsn` અને `abort_time` ઉમેરાયા છે; એન્કોડિંગ અને ડિકોડિંગ સંસ્કરણ અનુસાર લેઆઉટની ચોક્કસ પસંદગી કરે છે.
- `TupleData`, `TupleValue`, `OldTuple` : ચાર કૉલમ-મૂલ્ય પ્રકારો `'n'`, `'u'`, `'t'`, `'b'` ના ફ્રેમ બાઇટ્સને ઝીરો-કોપી રીતે ઉધાર લે છે.
- `PgLsn` : `X/YYYYYYYY` નું હેક્સાડેસિમલ પ્રદર્શન અને વિશ્લેષણ; `PG_EPOCH_UNIX_MICRO` અને `PG_EPOCH_UNIX_DAY` 2000-01-01 યુગની સાપેક્ષ ઑફસેટ પૂરાં પાડે છે.
