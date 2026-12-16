# anydb_pg_proto

પોસ્ટગ્રેSQL v3 વાયર પ્રોટોકોલ માટેની શુદ્ધ Rust કોડેક: ફ્રન્ટ-એન્ડ અને બેક-એન્ડ સંદેશાઓ, દ્વિદિશ SCRAM-SHA-256 હેન્ડશેક, `anydb_base::Datum` સાથે પરસ્પર કાર્યરત ટેક્સ્ટ અને બાઇનેરી ફોર્મેટો, તેમજ લોજિકલ રિપ્લિકેશન માટેના `CopyBoth` અને `pgoutput` v1–v4 કોડેકો.

કોઈ અસિંક રનટાઇમ વ્યાધિત્વ નથી, કોઈ સોકેટ માલિકીપદ નથી. સંદેશાઓ સીધી પ્રાપ્ત બાઇટ્સનો ઉપયોગ કરે છે; એન્કોડિંગ કૉલર-ઇમ્પ્લિમેન્ટેડ `WireBuf` માં લખે છે, જેને નેટવર્ક સ્તર પૂલ્ડ સેન્ડ બફરોમાં સીધું લખી શકે છે અને ચાર-બાઇટ લંબાઈની પૂર્તાઈ સ્થળે કરી શકે છે. ફ્રેમિંગ અને કોએલિસિંગ નેટવર્ક સ્તર દ્વારા સંભાળવામાં આવે છે; આ ક્રેટ માત્ર પ્રતિ-ફ્રેમ બાઇટ ગણતરી અને પેરામીટર ગણતરીની ચકાસણી કરે છે.

વિસ્તૃત ક્વેરીઓ માટે, `Parse` પેરામીટર OIDs, `Bind` પેરામીટર મૂલ્યો, અને ફોર્મેટ કોડ્સ સામાન્ય કદો સુધી ઇનલાઇન સચીવ કરવામાં આવે છે (8 પેરામીટરો, 2 ફોર્મેટ કોડ્સ); આ યાદીઓ માટે પ્રતિ-સંદેશ હીપ અલોકેશન કરવામાં આવતી નથી. હીપ અલોકેશન ફક્ત ત્યારે જ થાય છે જ્યારે ઇનલાઇન ક્ષમતા પાર થાય છે.

સ્ટાર્ટઅપ તબક્કો v3.0 થી v3.2 સુધીની સહાય કરે છે: `CancelRequest` અને `BackendKeyData` માટેની કી લંબાઈ વાયર-ઉપર લંબાઈથી પાર્સ કરવામાં આવે છે, અને v3.2 માં 4 થી 256 બાઇટ્સની કીઓ સંગત કરી શકાય છે. `PG19_PARAMETER_STATUS` માં યાદી છે કે PG 19 સ્ટાર્ટઅપ પૂર્ણ થયા બાદ સર્વરે કઈ પ્રમાણિત પેરામીટરો રિપોર્ટ કરવા જોઈએ.

## વપરાશ

### સંદેશા અને ફ્રેમ્સ

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // સ્ટાર્ટઅપ પેરામીટરો બીલ્ડરમાંથી વાપરવામાં આવે છે; એન્કોડિંગ પૂર્ણ થાય ત્યાં સુધી તેઓ સક્રિય રહેવા જોઈએ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query અને Sync બે બાજુઆડા સંદેશાઓ છે; પાર્સર તેને એક જ બાઇટ સ્લાઇસમાંથી ક્રમવાર કાઢે છે
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // વિસ્તૃત સંખ્યાઓ ન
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

પૂર્ણ ઉદાહરણ માટે `examples/wire_round_trip.rs` ની તપાસ કરો.

ડિસકોડ કરેલ પરિણામો ઇનપુટ બાઇટ્સ પરથી રિફરન્સ રાખે છે, તેથી આગામી પાર્સ કરતાં પહેલાં પૂર્વ સંદેશ ડ્રોપ કરવો પડે.

### પ્રમાણીકરણ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // પ્રોડક્શનમાં, વેરિફાયર pg_authid થી મળે છે
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // નિયત નોન્સ બાબતો પુનઃઉત્પન્ન રાખે છે; સર્વર ServerExchange::random પર સ્વિચ કરી શકે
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

પૂર્ણ ઉદાહરણ માટે `examples/scram_handshake.rs` ની તપાસ કરો.

## API

### સ્ટાર્ટઅપ અને ફ્રન્ટ-એન્ડ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` માંનો `secret` એ એક બોરોડ સ્લાઇસ છે જેની લંબાઈ મર્યાદા 4 થી 256 બાઇટ છે. સ્ટાર્ટઅપ પેરામીટર્સ `user`, `database`, `options`, અને `application_name` એક્સેસર્સ પૂરી પાડે છે.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: પ્રોટોકોલ વર્ઝન નંબર્સ; `SslRequest { direct }` ડાયરેક્ટ TLS કનેક્શન ચિહ્નિત કરે છે જ્યાં પ્રથમ બાઇટ TLS ClientHello છે.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 સ્ટાર્ટઅપ વાટાઘાટ પેરામીટર્સ.
- `StartupParamBuilder`: `name\0value` પેરામીટર જોડીઓને જોડે છે; `StartupParam` તેનું બાઇટ ઈટેરેટર બોર કરે છે.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: નક્કી કરે છે કે શેર કરેલ `p` માર્કરનું પ્લેન/MD5 પાસવર્ડ અથવા SASL રિસ્પોન્સ તરીકે પાર્સિંગ થાય છે.

### બેક-એન્ડ

- `BeMessage`: બધા `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: સંપૂર્ણ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ફીલ્ડ્સ.
- `SqlState`: પાંચ-બાઈટ SQLSTATE; સામાન્ય સ્થિતિઓ સંબંધિત અચળાંક તરીકે ઉપલબ્ધ છે; વ્યવહાર સમયસીમા `25P04`, વ્યવહારમાં રહિંતા સમયસીમા `25P03`, લોક ઉપલબ્ધ નથી `55P03`, રહિત સેશન સમયસીમા `57P05`, નિષ્ફળ વ્યવહાર `25P02`, ડેડલોક `40P01`, અને સક્રિય વ્યવહારમાં વધો ક્રિયા નિષેધિત `25001` સમાવિષ્ટ છે.
- `FieldDescription`: સ્તંભ નામ, ટેબલ OID, એટ્રિબ્યુટ સંખ્યા, ટાઈપ OID, પહોળાઈ, ટાઈપ મોડિફાયર, અને ફોર્મેટ; `new_array` એક-પરિમાણીય એરેય ક્ષેત્ર ઉત્પન્ન કરે છે, જ્યારે તત્વ ટાઈપ પાસે કોઈ એરેય OID ન હોય ત્યારે `None` પરત કરે છે.

### એન્કોડિંગ અને મર્યાદાઓ

- `WireBuf`: એન્કોડિંગ લક્ષ્ય ઇન્ટરફેસ; `Vec<u8>` ડિફૉલ્ટ અમલ છે; નેટવર્ક સ્તર પૂલ કરેલ મોકલ બફર માટે તેનું અમલ કરી શકે છે જેથી સંદેશાઓ સીધા બફરમાં લખાઈ શકે.
- `MAX_FRAME_LEN`: ડિફૉલ્ટ ફ્રેમ-દર-મર્યાદો 64 MiB; આ મર્યાદો કરતા વધુ સૂચિત લંબાઈ નકારવામાં આવે છે.
- `MAX_UNAUTH_FRAME_LEN`: પ્રમાણીકરણ પૂર્ણ થવા પહેલાં ફ્રેમ-દર-મર્યાદો 16 KiB, જે અપ્રમાણિત કનેક્શનો દ્વારા બફર વપરાશ વધારવામાંથી રોકી રાખે છે.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: પેરામીટર સંખ્યા, પરિણામ સ્તંભ સંખ્યા, અને એરેય તત્વ સંખ્યા પરની ઊંચલી મર્યાદાઓ.
- `MAX_SASL_METHOD`: એક જ પ્રમાણીકરણ વિનંતીમાં જાહેર કરેલ SASL મિકેનિઝમની સંખ્યા પરની ઊંચલી મર્યાદો.
- `MAX_STARTUP_PACKET_LEN`: મહત્તમ સ્ટાર્ટઅપ પેકેટ માપ, PostgreSQL ના 10000 બાઈટ સાથે સુસંગત.

### ટાઈપ OIDs અને ડેટમ

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: સ્કેલર અને એરેય OIDs વચ્ચે સુસંગત મેપિંગ, `anydb_pg_err::OidMap` અને `SqlType` ને સીધાં પુનઃવપાર કરીને દોરવાનું એરેય OID કોષ્ટક જાળવ્યા વિના; `typlen` નિશ્ચિત-પહોળાઈનાં ટાઈપને આવરી લે છે, `cstring` છે `-2`, `vector` ચલ-લંબાઈનું છે.
- `DynamicOidMap`: રિપ્લિકેશન સ્ટ્રીમમાં `Type ('Y')` ના આધારે પ્રકાશક પરથી ડાયનેમિક OIDs શીખે છે; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, અને `vector` માટે OID અથવા ટાઈપ નામથી દ્વિદિશીય શોધને સમર્થન આપે છે.
- `encode_datum_text`, `encode_datum_binary`: એન્ટિજરો `itoa` દ્વારા અને ફ્લોટ્સ `zmij` દ્વારા સીધા આઉટપુટ બફરમાં લખવામાં આવે છે.
- `encode_datum_typed`: કૉલમના પ્રકારના આધારે `inet` અને `cidr` વચ્ચે ટેક્સ્ટ પ્રિફિક્સ અને બાઈનરી `is_cidr` ફ્લેગનો તફાવત સ્પષ્ટ કરે છે; `timestamptz` ટેક્સ્ટમાં `+00` ઓફસેટ ઉમેરે છે.
- `DecodeBuf`: ટેક્સ્ટ અને બાઈનરી ડિકોડિંગ; ટેક્સ્ટ અને બાઈટ સ્ટ્રિંગ્સ ઇનપુટમાંથી કોરી લે છે, જ્યારે `numeric`, escaped `bytea`, `vector`, અને બાઈનરી `varbit` અંતરિત બફરમાંથી કોરી લે છે.
- `bool`, તમામ ઇન્ટિજર વિડ્થ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, અને `numeric` સમાવે છે.
- `pg_lsn` નું ડિકોડિંગ `Uint8` તરફ થાય છે અને `varbit` ટેક્સ્ટનું ડિકોડિંગ `Text` તરફ થાય છે; બંનેમાં `Datum` માં કોઈ સમર્પિત વેરિયન્ટ નથી.
- `timestamp` માટે `infinity` અને બહુપરિમાણીય એરેઓ `Datum` ના વ્યક્ત કરવામાં આવેલા સ્કૂપથી બહાર છે; `Unsupported` એરર પાછી આપવામાં આવે છે.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: એક-પરિમાણીય એરેઓ માટે ટેક્સ્ટ અને બાઈનરી ફોર્મેટ, દરેક ઘટકને તેના વ્યાખ્યાયિત પ્રકાર પ્રમાણે એનકોડ કરવામાં આવે છે.
- `encode_record_binary`, `decode_record_binary`: અપનામ composite `record` (OID 2249) માટે બાઈનરી ફીલ્ડ સિક્વન્સ; ફીલ્ડ પેલોડ્સ તેમના અનુક્રમિત પ્રકાર પ્રમાણે અદૃગ્ધારી રાખવામાં આવે છે, અને `text[]` જેવા એરેઓ નેસ્ટેડ હોઈ શકે છે.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` એરેઓ (OID 2287) માટે બાઈનરી રાઉન્ડ-ટ્રિપ; એરે હેડર અને દરેક ઘટકની લંબાઈ એક નિશ્ચિત-સાઈઝ સ્ટ્રક્ટ દ્વારા એકસરખી રીતે પાર્સ કરવામાં આવે છે.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: બિગ-એન્ડિયન `I32`/`U32` વાપરતા `zerocopy` નિશ્ચિત-સાઈઝ સ્ટ્રક્ટ્સ; એરે અને composite-record પ્રિફિક્સ હવે મેન્યુઅલ્લી બાઈટ ઓફસેટ વડે સ્લાઈસ કરવામાં નથી આવતા.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, અને `unknown` માટે પ્રમાણભૂત OID કોન્સ્ટન્ટ્સ; `unknown` પેરામીટર્સ ટેક્સ્ટ અને બાઈનરી બંને ફોર્મેટ્સમાં ટેક્સ્ટ તરીકે બાઉન્ડ થાય છે.

### SCRAM અને MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` નું પાર્સિંગ, જનરેશન, અને નિકાસ.
- ક્લાયન્ટ અને સર્વર બંને PBKDF2 પહેલાં પાસવર્ડ પર SASLprep (RFC 4013) લાગુ પાડે છે; જો નોર્માલાઈઝેશન શક્ય ન હોય, તો PostgreSQL ના સાંકેપીકરણ પ્રમાણે ક્રાઈટ બાઈટ્સ પર પરત જવામાં આવે છે.
- `ServerExchange`: ત્રણ-પગલાંનું સર્વર-સાઈડ હેન્ડશેક; `client_first` `server-first-message` પાછું આપે છે, `client_final` પ્રૂફ ચકાસે છે અને `server-final-message` પાછું આપે છે.
- `ClientExchange`: ક્લાયન્ટ-સાઈડ હેન્ડશેક; `first`, `final_message`, `verify_server_final`.
- `md5_password`: પુરાતન PostgreSQL `md5(md5(password || user) || salt)` રિસ્પોન્સ ઉત્પન્ન કરે છે.

### લોજિકલ રિપ્લિકેશન

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), અને `HotStandbyFeedback` (`'h'`) એ `CopyBoth` સ્ટ્રીમ પર; એન્કોડિંગ બહારના `CopyData` સંકેતને અવગણે છે, અને `parse` પણ પેલોય્ડને સ્વીકારે છે.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ઉપરાંત v2 સ્ટ્રિમિંગ ટ્રાન્ઝેક્શન, v3 `BeginPrepare ('b')`/બે-ક્રમ, અને v4-વિસ્તારિત `StreamAbort`; `Prepare` અને `StreamPrepare` એક જ લેઆઉટ શેર કરે છે, બંને `flag` થી શરૂ થાય છે. v2 પછી, સ્ટ્રિમિંગ ટ્રાન્ઝેક્શન `Message`/`Type`/`Relation` સંકેત બાઈટની તરત પછી `xid` મૂકે છે, અને `parse_in_stream` પૂરું પાડવામાં આવે છે.
- `PgOutputVersion`: `V1` થી `V4`; v2/v3 માં `StreamAbort` માત્ર `xid` અને `subxid` ધરાવે છે, v4 માં `abort_lsn` અને `abort_time` ઉમેરાય છે; એન્કોડિંગ અને ડિકોડિંગ પ્રત્યેક વર્ઝન મુજબ કડક લેઆઉટ પસંદ કરે છે.
- `TupleData`, `TupleValue`, `OldTuple`: ચાર કોલમ વેલ્યૂ ટાઈપ્સ `'n'`, `'u'`, `'t'`, `'b'` માટે ફ્રેમ બાઈટ્સનું સેરો-કોપી બોરોઈંગ.
- `PgLsn`: `X/YYYYYYYY` નું હેક્સેડિશલ પ્રદર્શન અને પાર્સિંગ; `PG_EPOCH_UNIX_MICRO` અને `PG_EPOCH_UNIX_DAY` 2000-01-01 ઇપોકથી ઓફસેટ્સ પૂરું પાડે છે.
