# anydb_pg_proto

Kodekê Rust-a saf ji bo protokola wire-ê PostgreSQL v3: peyamên front-end û back-end, destgûyîna du-alî ya SCRAM-SHA-256, formatên metnî û binerî yên ku bi `anydb_base::Datum` re dixebitin, û kodekan `CopyBoth` û `pgoutput` v1–v4 ji bo replîkasyona lojîkî.

Girtoka hevkêşeya async tune, xwedîkarîya socket tune. Peyam rasterast ji byte-yên wergirtî ve dayin; encoding li ser `WireBuf`-ê ku ji aliyê bixwazkera ve hatiye me, dinivîse, ku qatka torê dikare rasterast di nav buffer-ên şandina pooled de bixe û dirêjahiya çar-byte-yî li ciha xwe ve bi xwe bigire. Framing û coalescing ji aliyê qatka torê ve tên birêvebirin; ev crate tenê hejmarê byte-yên her frame û hejmarê parametreyan dîqet lê dinirxîne.

Ji bo pirsên berfirehkirî, OIDs-ên parametreyên `Parse`, nirxên parametreyên `Bind`, û kodên formatê heta mezinahiyên giştî (8 parametre, 2 kodên formatê) bi awayê inline tên tomarkirin; ji bo van lîsteyan allocation-ê heap-ê li ser her peyamî nayê kirin. Allocation-ê heap-ê tenê dema kapasîteya inline zêde bibe dest pê dike.

Faza destpêkirinê v3.0 heta v3.2 piştgirî dide: dirêjahiya kîlîdê ji bo `CancelRequest` û `BackendKeyData` ji dirêjahiya ser wire tê parsiyî, û v3.2 dikare kîlîdên 4 heta 256 byte bihewîne. `PG19_PARAMETER_STATUS` lîsteya parametreyên standard e ku server divê piştî temamîbûna destpêkirina PG 19 rapore bike.

## Bikaranîn

### Peyam û Frame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametreyên destpêkirinê ji builder ve dayin; ew divê heta temamîbûna encoding zindî bimînin
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query û Sync du peyamên cemşî ne; parser ew bi rêz ve ji heman slice-ê byte derdixe
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Hejmarên berfirehkirî OID-ek sabît û formatê binerî big-endian bikar tînin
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

Ji bo namûneyeke temam, li `examples/wire_round_trip.rs` binêre.

Encamên şifrejiyayî ji berhevên daxuyandinê stêdin, ji ber vê yekê divê pênaseya berê berî parsetina wiç were deynî.

### Naskirin

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Di hawldana rastîn de, verifier ji pg_authid tê girtin
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce-ya sabît paşguherîna encaman parastin dike; serveran dikarin derbasî ServerExchange::random bin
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

Ji bo mînakek temam, li `examples/scram_handshake.rs` binêre.

## API

### Destpêk û Pêş-ber

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` di `CancelRequest` de perçeyek qeraz-ker e bi sînor-ê dirêjahî ji 4 heya 256 byte. Parametreyên destpêkê `user`, `database`, `options`, û `application_name` accessors pêşkêş dikin.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: hejmarên versiyona protokolê; `SslRequest { direct }` nîşana girêdana TLS ya rasterast dide ku byte-ya yekem ClientHello-ya TLS e.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametreyên berdêliya destpêkê ya PG 19.
- `StartupParamBuilder`: cotên parametreyên `name\0value` li dû hev datîne; `StartupParam` iterator-ê xwe yê byte-an qeraz dike.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: hilbijêriya ku nîşana `p` ya hevpar wekî şîfr-ek sade/MD5 an bersiva SASL tê xwendin.

### Paş-ber

- `BeMessage`: all `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: hemû qadên `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE ya pênc-bytî; şertên gelemperî wekî constantên girêdayî hene; di nav de timoutê tranzaksiyonê `25P04`, timoutê xalîbûnê di tranzaksiyonê de `25P03`, kilîdkirin nepeyda `55P03`, timoutê sêşona xalidî `57P05`, têkçûbûna tranzaksiyonê `25P02`, deadlock `40P01`, û operasyona qedexekirî di tranzaksiyona çalak de `25001`.
- `FieldDescription`: navê stûnê, OIDê tabloyê, hejmara taybetmendiyê, OIDê type, firehî, guherînerê type, û forma; `new_array` stûnek ji rêze-yek-demînî çêdike, gava typeê hêmanê OIDê rêzeyê tune be `None` vedigere.

### Enkoding û Sînor

- `WireBuf`: rûyê çarçoveya armancê; `Vec<u8>` domahîna bingehîn e; qata torê dikare ji bo bufferên şandina komekî wê bicihbîne da ku nûsarên rast di nav bufferê de binivîsin.
- `MAX_FRAME_LEN`: sînorê bingehîn ji bo her çerxê 64 MiB; dirêjîyeke dayîn ku ji vir zêdetir be tê redkirin.
- `MAX_UNAUTH_FRAME_LEN`: sînorê her çerxê 16 KiB berî ku autêntîkasyon temam bibe, ji bo astengkirina girêdanên neautêntîkekirî ku bikaranîna bufferê mezintir bikin.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: sînorên jorîn li ser hejmara parametreyan, hejmara stûnên encamê, û hejmara hêmanên rêzeyê.
- `MAX_SASL_METHOD`: sînorê jorîn li ser hejmara mekanîzmayên SASL ên di daxwazekî autêntîkasyonê de.
- `MAX_STARTUP_PACKET_LEN`: Mezinahiya herî zêde ya pakêta destpêkê, wekî 10000 bytên PostgreSQL.

### OIDên Type û Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: naverkara yekgirtî di navbera OIDên skalar û rêzeyî de, rasterast `anydb_pg_err::OidMap` û `SqlType` dubare bikar tîne bêyî ku tabloyekî dubareyî OIDên rêzeyê parve bike; `typlen` typeên firehî sabît vedibire, `cstring` `-2` ye, `vector` dirêjî guhêrbar e.
- `DynamicOidMap`: OIDên dînamîk ji belavkerê li ser bingeha `Type ('Y')` di herêla dubarekirinê de fêr dibe; lihevhatina du-alî li ser OID an navê type ji bo `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, û `vector` piştevaniyê dike.
- `encode_datum_text`, `encode_datum_binary`: hejmarên tam bi rêya `itoa` û hejmarên xalê bi rêya `zmij` rasterast di nava buffera derbestê de tên nivîsandin.
- `encode_datum_typed`: li ser bingeha cûreya stûnê, pêşgotina nivîsê û bandora `is_cidr` a bînary di navbera `inet` û `cidr` de cuda dike; li nivîsa `timestamptz` serjûma `+00` zêde dike.
- `DecodeBuf`: şifrejenîna nivîsê û bînary; rênivîsên nivîsê û baytê ji daxuyangê stendinê dikin, lê `numeric`, `bytea`ya revandî, `vector`, û `varbit`a bînary ji buffera navxweyî stendinê dikin.
- Cûreyên `bool`, hemû firehiya hejmarên tam, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, û `numeric` digire.
- `pg_lsn` dibe `Uint8` û nivîsa `varbit` dibe `Text`; tu yek ji wan di `Datum` de guhertoyek taybet nîne.
- `infinity` ji bo `timestamp` û rêzenivîsên pir-pîvanî ji sînorê ravekirina `Datum` derbas dibin; xeata `Unsupported` tê vegerandin.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formata nivîsê û bînary ji bo rêzenivîsên yek-pîvanî, her eleman li gorî cûreya wê ya diyarkirî tê şifrekirin.
- `encode_record_binary`, `decode_record_binary`: rêzeyê qadên bînary ji bo `record`ê hevgirêdayî bê-nav (OID 2249); naverokên qadan wekî neyên guhertin li gorî cûreya wan a hevgirêdayî tên parastin, û rêzenivîs wek `text[]` dikarin di nav de bin.
- `encode_record_array_binary`, `decode_record_array_binary`: gerdûna bînary ji bo rêzenivîsên `_record` (OID 2287); sernavê rêzenivîsê û dirêjahiya her elemanê bi awayekî yekgirtî bi rêya struktûrekî bi mezinahiya sabît tên şînkirin.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktûrên `zerocopy` bi mezinahiya sabît ku `I32`/`U32`yên big-endian bi kar tînin; pêşgotinên rêzenivîs û `record`a hevgirêdayî êdî bi dest bi berhevkirina baytê nayên şikandin.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: nûmarên sabît OID ên standard ji bo `record`, `_record`, û `unknown`; parametreyên `unknown` di her du forma nivîsê û bînary de wekî nivîs tên girêdan.

### SCRAM û MD5

- `ServerSecret`: şînkirin, çêkirin, û derxistina `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Hem client û hem server beriya PBKDF2 li ser şîfre SASLprep (RFC 4013) digihînin; eger normalîzekirin neyê kirin, vedigerin ber baytên xav, li gorî PostgreSQL.
- `ServerExchange`: dest-pêngiya aliyê serverê sê-gavî; `client_first` `server-first-message` dide vegerandin, `client_final` îsbatê wê derbas dike û `server-final-message` dide vegerandin.
- `ClientExchange`: dest-pêngiya aliyê clientê; `first`, `final_message`, `verify_server_final`.
- `md5_password`: bersiva mîrasî ya PostgreSQL `md5(md5(password || user) || salt)` çêdike.

### Replicationsa Lojîkî

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), û `HotStandbyFeedback` (`'h'`) li ser axa `CopyBoth`-ê; kodkirin nîşana derveyî `CopyData`-yê dûr dixe, û `parse` jî wekhevî hêza (payload) qabûl dike.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, herwiha vêranberên v2 yên streaming, v3 `BeginPrepare ('b')`/du-pêve, û v4-girêdayî `StreamAbort`; `Prepare` û `StreamPrepare` heman rêzeyê parve dikin, her du jî ji `flag` dest pê dikin. Ji v2 ve, vêranberên streaming `xid`-yê rasterê piştî byte-a nîşana `Message`/`Type`/`Relation` danîn, û `parse_in_stream` hate peyda kirin.
- `PgOutputVersion`: ji `V1` heta `V4`; `StreamAbort` tenê `xid` û `subxid` li ser xwe anîne di v2/v3-an de, v4 `abort_lsn` û `abort_time` zêde dike; kodkirin û vekodkirin bi qatî rêzeyê li gorî versiyonê hilbijêrin.
- `TupleData`, `TupleValue`, `OldTuple`: borandana bê-kopî ya byteên çerxê ji bo çar cureyên nirxên stûnê `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: nîşandina hexadecimal û şiroveya `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` û `PG_EPOCH_UNIX_DAY` dûrbûnên ji epoch-a 2000-01-01 peyda dikin.
