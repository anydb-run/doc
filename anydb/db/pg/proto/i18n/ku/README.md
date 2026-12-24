# anydb_pg_proto

Koder û dekodera protokola xêzî ya PostgreSQL v3 ya bi Rustê paqij: piştgiriya peyamên pêşîn û paşîn, destpêşxeriya SCRAM-SHA-256 ya du-alî, forma nivîsî û bînarî ya bi `anydb_base::Datum` re, û koderên `CopyBoth` û `pgoutput` v1–v4 ji bo kopîkirina mentîkî.

Bingeberiya domdana asînkron tune ye, xwedîtiya socketê nagire. Peyam rasterast ji byteên gihîştî tên deynkirin; kodkirin tê nivîsandin di `WireBuf`ê de ku aliyê bixwaz pêkanîna wê heye, qata torê dikare wê rasterast di tampona şandinê ya komekî de binivîse û qada dirêjahiya çar-bytean li cihê xwe tijî bike. Çarçovekirin û yekxistin ji hêla qata torê ve tên kirin; ev crate tenê hejmara bytean û parametreyan a her çarçoveyê kontrol dike.

Ji bo pirsên berfirehkirî, OID-ên parametreyên `Parse`, nirxên parametreyên `Bind` û kodên forma li gorî pîvanên asayî bi awayê inline tên hilanîn (8 parametre, 2 kodên forma); ev lîsteyên ji bo her peyamê li ser heapê nayên veqetandin. Tenê dema ku kapasîteya inline tê derbas kirin, veqetandina heapê dest pê dike.

Qonaxa destpêkirinê piştgirî ji v3.0 heta v3.2 dide: dirêjahiya mifteyê ya `CancelRequest` û `BackendKeyData` ji dirêjahiya li ser xetê tê şîrovekirin; v3.2 dikare mifteyên ji 4 heta 256 bytean hilgire. `PG19_PARAMETER_STATUS` parametreyên standard ên ku serverê divê piştî temamkirina destpêka PG 19 rapore bike, rêz dike.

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
  // Parametreyên destpêkirinê ji builder tên deynkirin; divê heta temamkirina kodkirinê sax bimînin
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query û Sync du peyamên li jêr hev in; şîrovekar wan bi rêz ji heman parçeya bytean derdixe
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Hejmarên berfirehkirî OID-a sabît û forma bînarî ya big-endian bi kar tînin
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

Ji bo nimûneyeke temam, `examples/wire_round_trip.rs` bibînin.

Encamên dekodkirinê ji byteên têketinê tên deynkirin, ji ber vê yekê berî şîrovekirina dî, divê peyama berê were avêtin.

### Naskirin

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Di jîngeha hilberînê de, verifikator ji pg_authid tê
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce-a sabît dubarebûna encaman temîn dike; server dikare biguhere bo ServerExchange::random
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

Ji bo nimûneyeke temam, `examples/scram_handshake.rs` bibînin.

## API

### Destpêk û Pêş-ber

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` di `CancelRequest`ê de parçeyeke deynkirî ye, dirêjahiya wê ji 4 heta 256 bytean sînordar e. Parametreyên destpêkirinê akseskerên `user`, `database`, `options` û `application_name` pêşkêş dikin.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: hejmarên guhertoya protokolê; `SslRequest { direct }` girêdana TLS-a rasterast nîşan dide, bytea wê ya yekem TLS ClientHello ye.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametreyên berdêliya destpêkê ya PG 19.
- `StartupParamBuilder`: cotên parametreyên `name\0value` kom dike; `StartupParam` ji iteratora bytean a wê deyn digire.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: diyar dike ka nîşana `p` ya hevpar wekî şîfreya nivîsî/MD5 an bersiva SASL tê şîrovekirin.

### Paş-ber

- `BeMessage`: hemû `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` dihewîne.
- `ErrorResponse`: hemû qadên `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE-a pênc-bytean; rewşên asayî wekî konstanteyên têkildar tên pêşkêşkirin; di nav de dema derbasbûna transaksonê `25P04`, dema derbasbûna transaksona vala `25P03`, neberdestbûna qeflê `55P03`, dema derbasbûna danûstandina vala `57P05`, têkçûna transaksonê `25P02`, deadlock `40P01`, û operasyonên qedexekirî di transaksona çalak de `25001`.
- `FieldDescription`: navê stûnê, OID-a tabloyê, hejmara taybetmendiyê, OID-a cureyê, firehî, modîfîkatorê cureyê û forma; `new_array` stûneke arraya yek-dimensiyonî diafirîne, dema cureyê hêmanan OID-a arrayê tune be, `None` vedigerîne.

### Enkoding û Sînor

- `WireBuf`: interfeysa armancê ya kodkirinê; `Vec<u8>` pêkanîna bingehîn e; qata torê dikare vê interfeysê ji bo tampona şandinê ya komekî pêk bîne û peyamê rasterast di tamponê de binivîse.
- `MAX_FRAME_LEN`: sînora bingehîn a her çarçoveyê 64 MiB ye; dirêjahiya ji vê sînorê zêdetir tê redkirin.
- `MAX_UNAUTH_FRAME_LEN`: sînora her çarçoveyê berî temamkirina nasnameyê 16 KiB e, ji bo rawestandina mezinbûna bikaranîna tamponê ji hêla girêdanên nenasnamekirî ve.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: sînorên hejmara parametreyan, hejmara stûnên encamê û hejmara hêmanên arrayê.
- `MAX_SASL_METHOD`: sînora hejmara mekanîzmayên SASL ên ku di daxwazekê ya nasnameyê de tên ragihandin.
- `MAX_STARTUP_PACKET_LEN`: pîvana herî mezin a pakêta destpêkirinê, ku bi 10000 byteên PostgreSQL re li hev e.

### OIDên Type û Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: nexşandina yekgirtî di navbera OID-ên skaler û arrayê de, rasterast `anydb_pg_err::OidMap` û `SqlType` ji nû ve bi kar tîne, bêyî hewcedariya parastina tabloyên dubare yên OID-ên arrayê; `typlen` cureyên bi dirêjahiya sabît digire ser xwe, `cstring` `-2` e, `vector` guherbar e.
- `DynamicOidMap`: li ser binaseya `Type ('Y')` di herika replîkasyonê de, OID dinamik ji weşer ve tê fîtkirin; lêgerîna du-alî li gorî OID an navê tipê ji bo `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` û `vector` pirosîn tê.
- `encode_datum_text`, `encode_datum_binary`: hejmarên tam bi rêya `itoa` û hejmarên xal-guherbar bi rêya `zmij` rasterast di pîvana derketinê de tên nivîsîn.
- `encode_datum_typed`: li gorî tipê stûnê, pêşbenda nivîsî ya `inet` ji ya `cidr` ve cuda tê kirin û nîşana binary `is_cidr` tê dîtin; ji bo nivîsîya `timestamptz` cudahiya `+00` tê zêdekirin.
- `DecodeBuf`: şîfrejenîna nivîsî û binary; nivîsî û zencîrên bayê ji derketinê tên bikaranîn, lê `numeric`, `bytea`-ya guherandî, `vector` û binary `varbit` ji pîvana navxweyî tên bikaranîn.
- `bool`, her firehîya hejmarên tam, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` û `numeric` di bin de ne.
- `pg_lsn` wekî `Uint8` tê şîfrejenîn, `varbit`-ya nivîsî wekî `Text` tê şîfrejenîn; her du di `Datum` de guherberek xweyî tune ye.
- `infinity` ya `timestamp` û rêzikên pir-alî derê navbera diyarkirî ya `Datum` derdikevin; şaxteya `Unsupported` dê vegere.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: forma nivîsî û ya binary ya rêzika yek-alî, her eleman li gorî tipê xwe yê diyarkirî teker-teker tên kodkirin.
- `encode_record_binary`, `decode_record_binary`: rêza alanên binary yên tipê hevgirtî yê bê-nav `record` (OID 2249); barê her alana li gorî xwe wekî ye tên parastin, rêzikên wekî `text[]` dikarin nav xwe de bin.
- `encode_record_array_binary`, `decode_record_array_binary`: rêje-vedîtina binary ya rêzika `_record` (OID 2287); sereka rêzikê û dirêjahiya her elemanê bi rêya strukturên firehîya sabît bi awayekî yekgirtî tên şîfrendin.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strukturên firehîya sabît yên `zerocopy` bi `I32`/`U32`-ya big-end; pêşbendên rêzik û recordên hevgirtî êdî bi rêya cûdahiya bayê bi dest nayên qismkirin.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: neguherbarên OID-ya standard a `record`, `_record` û `unknown`; parametreya `unknown` di forma nivîsî û binary de wekî nivîsî tê girêdan.

### SCRAM û MD5

- `ServerSecret`: şîfrendin, afirandin û derxistina `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Hem kiryar û hem xizmetguzar berî bicihanîna PBKDF2-ê normalîzasyona SASLprep (RFC 4013) li ser şîfrê dike; heke normalîzekirin nebe, berî bayên orîjînal tê vegerandin, li gorî tevgera PostgreSQLê.
- `ServerExchange`: destxwînana xizmetguzarê ya sê-gavî; `client_first` `server-first-message` vedigerîne, `client_final` sîbîtana piştrast dike û `server-final-message` vedigerîne.
- `ClientExchange`: dest-pêngiya aliyê clientê; `first`, `final_message`, `verify_server_final`.
- `md5_password`: bersiva `md5(md5(password || user) || salt)` ya versiyona kevn a PostgreSQLê çêdike.

### Replicationsa Lojîkî

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) û `HotStandbyFeedback` (`'h'`) ser herika `CopyBoth`; dema kodkirinê nîşana derveyî `CopyData` tê teriandin, `parse` jî vê barê qebûl dike.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, û guncanên herikî yên v2, `BeginPrepare ('b')`/guncana du-qonaxî ya v3 û `StreamAbort` ya firehkirî ya v4; `Prepare` û `StreamPrepare` heman rêxistineyê parûstinê, her du bi `flag` destpê dike. Ji v2 ve, guncanên herikî `xid` rasterast piştî bayên nîşana `Message`/`Type`/`Relation` dixin, û `parse_in_stream` peyda dike.
- `PgOutputVersion`: ji `V1` heta `V4`; `StreamAbort` di v2/v3 de tenê `xid` û `subxid` hildigire, v4 `abort_lsn` û `abort_time` nû zêde dike; kodkirin û şîfrejenîn rêxistineyê bi awayekî hişk li gorî versiyonê hildibijêrin.
- `TupleData`, `TupleValue`, `OldTuple`: bikaranîna bê-kopyayê ya bayên çerçeyê ji bo çar tipên nirxê stûnê `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: nîşandan û şîfrendina hevsanga `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` û `PG_EPOCH_UNIX_DAY` cudahiya li hûrgelî serdema 2000-01-01 peyda dikin.
