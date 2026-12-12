# anydb_pg_proto

PostgreSQL v3 પ્રોટોકોલ માટેનો શુદ્ધ Rust એન્કોડર-ડિકોડર: ફ્રન્ટ-એન્ડ અને બેક-એન્ડ પેકેટો, SCRAM-SHA-256 ડુપ્લેક્સ હેન્ડશેક, `anydb_base::Datum` સાથે સુસંગત ટેક્સ્ટ અને બાઇનરી ફોર્મેટો, તથા લોજિકલ રેપ્લિકેશન માટે જરૂરી `CopyBoth` અને `pgoutput` v1–v4 એન્કોડિંગ-ડિકોડિંગ.

એસિંક્રોનસ રનટાઇમ પર નિર્ભરતા નથી અને socket ધારણ કરતું નથી. પેકેટો પ્રાપ્ત બાઇટ્સને સીધા જ ઉધાર લે છે; એન્કોડિંગ આઉટપુટ કોલર દ્વારા અમલમાં મૂકેલા `WireBuf`માં થાય છે, અને નેટવર્ક સ્તર સીધું જ પૂલ કરેલા સંદેશ-બ્લોકોમાં લખીને ત્યાં જ ચાર-બાઇટ લંબાઈ ભરી શકે છે. ફ્રેગમેન્ટેશન અને પેકેટ-સ્ટિકિંગ નેટવર્ક સ્તર સંભાળે છે; આ crate માત્ર એક ફ્રેમની બાઇટ સંખ્યા અને પેરામીટરની સંખ્યાની ચકાસણી કરે છે.

એક્સ્ટેન્ડ ક્વેરીના `Parse` પેરામીટર OID, `Bind` પેરામીટર મૂલ્યો અને ફોર્મેટ કોડ સામાન્ય પ્રમાણમાં સીધા જ ઇનલાઇન રાખવામાં આવે છે (8 પેરામીટર, 2 ફોર્મેટ કોડ); દરેક સંદેશ આ સૂચિઓ માટે અલગથી હીપ મેમરી ફાળવતો નથી, અને ઇનલાઇન ક્ષમતા પાર પડે ત્યારે જ હીપ પર જાય છે.

સ્ટાર્ટઅપ તબક્કામાં v3.0થી v3.2 સુધીનું સમર્થન છે: `CancelRequest` અને `BackendKeyData`ની કી લંબાઈ ઑનલાઇન લંબાઈ અનુસાર પાર્સ થાય છે; v3.2માં 4થી 256 બાઇટની કી રાખી શકાય છે. `PG19_PARAMETER_STATUS` PG 19નું સ્ટાર્ટઅપ પૂર્ણ થયા પછી પાછા મોકલવાના ધોરણબદ્ધ પેરામીટરો આપે છે.

## ઉપયોગ

### પેકેટો અને ફ્રેમો

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // સ્ટાર્ટઅપ પેરામીટર બિલ્ડરને ઉધાર લે છે; એન્કોડિંગ પૂર્ણ થાય ત્યાં સુધી તેને જીવંત રાખવું જરૂરી છે
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query અને Sync એકબીજા પછી આવતા બે પેકેટો છે; પાર્સર તેમને બાઇટ્સના એક જ ખંડમાંથી ક્રમશઃ લે છે
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // એક્સ્ટેન્ડ ઇન્ટિજરો સ્થિર OID અને બિગ-એન્ડિયન બાઇનરી ફોર્મેટનો ઉપયોગ કરે છે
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

ડિકોડિંગનું પરિણામ ઇનપુટ બાઇટ્સને ઉધાર લે છે, તેથી આગામી પાર્સિંગ પહેલાં પાછળનું પેકેટ છોડી દેવું જરૂરી છે.

### પ્રમાણીકરણ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // વાસ્તવિક ડિપ્લોયમેન્ટમાં verifier pg_authidમાંથી મળે છે
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // સ્થિર nonce પુનરાવર્તનને સરળ બનાવે છે; સર્વર ServerExchange::randomનો ઉપયોગ કરી શકે છે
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

## ઇન્ટરફેસ

### સ્ટાર્ટઅપ અને ફ્રન્ટ-એન્ડ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`નો `secret` ઉધાર લેલો સ્લાઇસ છે અને તેની લંબાઈ 4થી 256 બાઇટ સુધી મર્યાદિત છે. સ્ટાર્ટઅપ પેરામીટર માટે `user`, `database`, `options` અને `application_name` એક્સેસર્સ ઉપલબ્ધ છે.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: પ્રોટોકોલ સંસ્કરણના નંબરો; `SslRequest { direct }` સૂચવે છે કે પહેલો બાઇટ જ TLS ClientHello છે અને સીધું TLS કનેક્શન સ્થાપિત થાય છે.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 સ્ટાર્ટઅપ નેગોશિયેશનના પેરામીટરો.
- `StartupParamBuilder`: `name\0value` પેરામીટર જોડીઓ જોડે છે; `StartupParam` તેના બાઇટ્સને ઉધાર લઈને ઇટરેટ કરે છે.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: સામાન્ય `p` ટૅગને પ્લેન-ટેક્સ્ટ/MD5 પાસવર્ડ અથવા SASL પ્રતિભાવ તરીકે પાર્સ કરવાની પસંદગી.

### બેક-એન્ડ

- `BeMessage`: તમામ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: સંપૂર્ણ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ફિલ્ડો.
- `SqlState`: પાંચ-બાઇટ SQLSTATE; સામાન્ય પરિસ્થિતિઓ માટે સંબંધિત કોન્સ્ટન્ટ્સ ઉપલબ્ધ છે. તેમાં ટ્રાન્ઝેક્શન ટાઇમઆઉટ `25P04`, ઇનએક્ટિવ ટ્રાન્ઝેક્શન ટાઇમઆઉટ `25P03`, લૉક ઉપલબ્ધ નહીં `55P03`, ઇનએક્ટિવ સેશન ટાઇમઆઉટ `57P05`, નિષ્ફળ ટ્રાન્ઝેક્શન `25P02`, ડેડલૉક `40P01` અને સક્રિય ટ્રાન્ઝેક્શનમાં નિષિદ્ધ ઑપરેશન `25001` સામેલ છે.
- `FieldDescription`: કૉલમનું નામ, ટેબલ OID, એટ્રિબ્યુટ નંબર, ટાઇપ OID, પહોળાઈ, ટાઇપ મોડિફાયર અને ફોર્મેટ; `new_array` એક-પરિમાણીય એરે કૉલમ બનાવે છે, અને તત્ત્વના ટાઇપ પાસે એરે OID ન હોય તો `None` પાછું આપે છે.

### એન્કોડિંગ અને મર્યાદાઓ

- `WireBuf`: એન્કોડિંગનો ટાર્ગેટ ઇન્ટરફેસ; `Vec<u8>` તેનું ડિફૉલ્ટ અમલીકરણ છે. નેટવર્ક સ્તર પૂલ કરેલા સંદેશ-બ્લોકો માટે તેનું અમલીકરણ કરી શકે છે, જેથી પેકેટો સીધા જ સંદેશ-બ્લોકોમાં લખી શકાય.
- `MAX_FRAME_LEN`: ડિફૉલ્ટ રીતે એક ફ્રેમની મહત્તમ મર્યાદા 64 MiB છે; જાહેર કરેલી લંબાઈ આ મર્યાદાથી વધુ હોય તો તેને નકારી કાઢવામાં આવે છે.
- `MAX_UNAUTH_FRAME_LEN`: પ્રમાણીકરણ પૂર્ણ થાય ત્યાં સુધી એક ફ્રેમની મહત્તમ મર્યાદા 16 KiB છે, જેથી અપ્રમાણિત કનેક્શન બફરને અતિશય મોટું ન બનાવી શકે.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: પેરામીટરો, પરિણામ કૉલમો અને એરે તત્ત્વોની મહત્તમ સંખ્યા.
- `MAX_SASL_METHOD`: એક પ્રમાણીકરણ અનુરોધમાં જાહેર કરી શકાય તેવા SASL મિકેનિઝમોની મહત્તમ સંખ્યા.
- `MAX_STARTUP_PACKET_LEN`: સ્ટાર્ટઅપ પેકેટની મહત્તમ મર્યાદા, PostgreSQL ના 10000 બાઇટ સાથે સુસંગત.

### પ્રકાર OID અને Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: સ્કેલર OID અને એરે OID માટેનું એકીકૃત મેપિંગ; સીધું જ `anydb_pg_err::OidMap` અને `SqlType` નો પુનઃપ્રયોગ કરે છે, તેથી દોહરાવાતી એરે OID તાલિકા જાળવવાની જરૂર નથી; `typlen` સ્થિર-લંબાઈના પ્રકારોને ઓવરરાઇટ કરે છે, `cstring` માટે `-2` અને `vector` માટે ચલ-લંબાઈ.
- `DynamicOidMap`: કોપી સ્ટ્રીમમાં આવતા `Type ('Y')` આધારે પબ્લિશર તરફના ડાયનેમિક OID શીખે છે અને OID અથવા પ્રકારના નામ દ્વારા `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` તથા `vector` માટે દ્વિદિશાત્મક ક્વેરી કરે છે.
- `encode_datum_text`, `encode_datum_binary`: પૂર્ણાંકો માટે `itoa` અને ફ્લોટિંગ-પોઇન્ટ માટે `zmij` નો ઉપયોગ કરીને સીધાં જ આઉટપુટ બફરમાં લખે છે.
- `encode_datum_typed`: કૉલમના પ્રકાર અનુસાર `inet` અને `cidr` ના ટેક્સ્ટ પ્રીફિક્સ તથા બાઇનરી `is_cidr` ફ્લેગમાં તફાવત કરે છે; `timestamptz` ના ટેક્સ્ટમાં `+00` ઑફસેટ ઉમેરે છે.
- `DecodeBuf`: ટેક્સ્ટ અને બાઇનરી ડિકોડિંગ; ટેક્સ્ટ અને બાઇટ સ્ટ્રિંગ ઇનપુટને બોરો કરે છે, જ્યારે `numeric`, એસ્કેપ કરેલ `bytea`, `vector` અને બાઇનરી `varbit` આંતરિક બફરને બોરો કરે છે.
- `bool`, તમામ પૂર્ણાંક પહોળાઈઓ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` અને `numeric` ને ઓવરરાઇટ કરે છે.
- `pg_lsn` ને `Uint8` તરીકે ડિકોડ કરે છે અને `varbit` ના ટેક્સ્ટને `Text` તરીકે ડિકોડ કરે છે; આ બંનેના `Datum` માં અલગ વેરિયન્ટ નથી.
- `timestamp` ના `infinity` અને બહુપરિમાણીય એરે `Datum` ના અભિવ્યક્તિ-પરાસમાં આવતા નથી, તેથી `Unsupported` ત્રુટિ પાછી આપે છે.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: એકપરિમાણીય એરેના ટેક્સ્ટ અને બાઇનરી ફોર્મેટ; દરેક એલિમેન્ટને તેના જાહેર કરેલા પ્રકાર અનુસાર કોડ કરે છે.
- `encode_record_binary`, `decode_record_binary`: અનામિક કમ્પોઝિટ `record` (OID 2249) ની બાઇનરી ફિલ્ડ-ક્રમ; ફિલ્ડના પેલોડને તેમના પ્રકાર અનુસાર જેમ તેમ જ રાખે છે અને `text[]` જેવા એરેને નેસ્ટ કરી શકાય છે.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` એરે (OID 2287) નું બાઇનરી ઇન-આઉટ; એરે હેડર અને દરેક એલિમેન્ટની લંબાઈ સ્થિર-લંબાઈની સ્ટ્રક્ચર દ્વારા વિશ્લેષિત થાય છે.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` સ્થિર-લંબાઈની સ્ટ્રક્ચર, જે બિગ-એન્ડિયન `I32`/`U32` નો ઉપયોગ કરે છે; એરે અને કમ્પોઝિટ રેકોર્ડના પ્રીફિક્સ હવે હાથથી બાઇટ ઑફસેટ અનુસાર સ્લાઇસ કરવાના નથી.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` અને `unknown` માટેનાં પ્રમાણભૂત OID કોન્સ્ટન્ટ; `unknown` પેરામીટર ટેક્સ્ટ અને બાઇનરી બંને ફોર્મેટમાં ટેક્સ્ટ તરીકે બાઇન્ડ થાય છે.

### SCRAM અને MD5

- `ServerSecret`: `SCRAM-SHA-256$<ઇટેરેશન_કાઉન્ટ>:<સોલ્ટ>$<StoredKey>:<ServerKey>` નું વિશ્લેષણ, નિર્માણ અને આઉટપુટ કરે છે.
- ક્લાઇન્ટ અને સર્વર PBKDF2 પહેલાં પાસવર્ડ પર SASLprep (RFC 4013) લાગુ કરે છે; નોર્મલાઇઝ કરી શકાય નહીં ત્યારે મૂળ બાઇટ પર પાછા ફરે છે, PostgreSQL સાથે સુસંગત રીતે.
- `ServerExchange`: સર્વરનું ત્રણ-પગલું હેન્ડશેક; `client_first` ને `server-first-message` પાછી આપે છે અને `client_final` પુરાવાની ચકાસણી કરીને `server-final-message` પાછી આપે છે.
- `ClientExchange`: ક્લાઇન્ટનું હેન્ડશેક; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL ના જૂના `md5(md5(password || user) || salt)` રેસ્પોન્સનું નિર્માણ કરે છે.

### લૉજિકલ રેપ્લિકેશન

- `ReplMsg`: `CopyBoth` સ્ટ્રીમ પરના `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) અને `HotStandbyFeedback` (`'h'`); એન્કોડિંગ વખતે બાહ્ય `CopyData` ટૅગ સામેલ નથી કરતું અને `parse` પણ તેના પેલોડને જ સ્વીકારે છે.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, તેમજ v2 સ્ટ્રીમ્ડ ટ્રાન્ઝેક્શન, v3 `BeginPrepare ('b')`/ટૂ-ફેઝ અને v4 એક્સ્ટેન્ડેડ `StreamAbort`; `Prepare` અને `StreamPrepare` નું લેઆઉટ સમાન છે અને બંને `flag` થી શરૂ થાય છે. v2 થી સ્ટ્રીમ્ડ ટ્રાન્ઝેક્શન `Message`/`Type`/`Relation` ટૅગ બાઇટ પછી સીધું જ `xid` રાખે છે અને `parse_in_stream` પણ પૂરું પાડે છે.
- `PgOutputVersion`: `V1` થી `V4`; v2/v3 માં `StreamAbort` માત્ર `xid` અને `subxid` ધરાવે છે, જ્યારે v4 માં `abort_lsn` અને `abort_time` ઉમેરાય છે; એન્કોડિંગ અને ડિકોડિંગ સખત રીતે વર્ઝન અનુસાર લેઆઉટ પસંદ કરે છે.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` ચાર પ્રકારના કૉલમ મૂલ્યો માટે ઝીરો-કૉપી રીતે ફ્રેમ બાઇટ્સ ઉધાર લેવા.
- `PgLsn`: `X/YYYYYYYY` હેક્સેડેસિમલ રજૂઆત અને વિશ્લેષણ; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` 2000-01-01 યુગના ઑફસેટ આપે છે.
