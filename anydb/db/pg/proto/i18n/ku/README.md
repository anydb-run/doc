# anydb_pg_proto

Dekoder û kodkerê bi tevahî Rustî ji bo protokola xeta PostgreSQL v3: peyamên aliyê pêşîn û paşîn, desthevkirina du-alî ya SCRAM-SHA-256, formên nivîskî û bînarî yên girêdayî `anydb_base::Datum`, û kodkirina `CopyBoth` û `pgoutput` v1–v4 ku ji bo kopiyakirina lojîkî hewce ne.

Bêyî girêdayîbûna bi runtimea asînkron, bêyî xwedîkirina socketê. Peyam rasterast ji byteên wergirtî deyn digirin; kodkirin tê nivîsandin bo `WireBuf`ê ku aliyê gazîker wê pêk tîne, qata torê dikare rasterast wan bişîne blokeyên şandinê yên poolkirî û li cihê xwe dirêjahiya çar-byteî vegere. Parçekirin û girêdana paketan berpirsiyariya qata torê ye; ev crate tenê hejmara bytean a her çarçoveyekê û hejmara parametreyan kontrol dike.

OID-ên parametreyên `Parse` yên pirsên berfirehkirî, nirxên parametreyên `Bind` û kodên formatê di pîvanên asayî de rasterast di cih de tên hilanîn (8 parametre, 2 kodên formatê); her peyamek bîra heapa cuda ji bo van lîstikan nayê veqetandin; tenê dema ku kapasîteya cihî derbas bibe, vegere heapê.

Qonaxa destpêkê ji v3.0 heta v3.2 piştgirî dike: dirêjahiya mifteyên `CancelRequest` û `BackendKeyData` li gorî dirêjahiya li ser torê tê şîfrekirin; v3.2 dikare mifteyek ji 4 heta 256 bytean bixe nav xwe. `PG19_PARAMETER_STATUS` parametreyên standard ên ku piştî temamîbûna destpêka PG 19 divê bên vegerandin diyar dike.

## Bikaranîn

### Peyam û çarçove

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametreyên destpêkê ji builderê deyn digirin; berî ku kodkirin biqede divê hîn jî bijîn
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Pirs û Sync du peyamên li aliyê hev in; şîfrepêk wan yek bi yek ji heman beşa bytean derdixe
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Hejmarên berfirehkirî bi OID-a sabît û formata bînarî ya big-endian tên bikaranîn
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

Mînaka temam di `examples/wire_round_trip.rs` de ye.

Encama dekodkirinê ji byteên têketinê deyn digire, ji ber vê yekê berî şîfrekirina peyama din divê peyama berê were avêtin.

### Ronahîkirin

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Di bicihkirina rastîn de verifier ji pg_authid tê
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce-a sabît ji bo dubarekirina encaman hêsan e; server dikare biguhezîne bo ServerExchange::random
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

Mînaka temam di `examples/scram_handshake.rs` de ye.

## Navgîn

### Destpêk û aliyê pêşîn

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ya `CancelRequest` sliceek deynkirî ye, dirêjahiya wê ji 4 heta 256 bytean sînordar e. Parametreyên destpêkê aksesorerên `user`, `database`, `options` û `application_name` pêşkêş dikin.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: hejmarên guhertoya protokolê; `SslRequest { direct }` nîşan dide ku byteya yekem rasterast TLS ClientHello ye û girêdana TLS ya rasterast e.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametreyên danûstandina destpêka PG 19.
- `StartupParamBuilder`: cotên parametreyên `name\0value` li hev dide; `StartupParam` ji iterasyona byteên wê deyn digire.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: nîşana `p` ya hevpar dihilbijêre ku wekî şîfreya nivîskî/MD5 an wekî bersiva SASL were şîfrekirin.

### Aliyê paşîn

- `BeMessage`: hemû `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: hemû qadên `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE-a pênc-byteî; şertên bi awayekî pir tên bikaranîn wekî konstanteyên têkildar tên pêşkêşkirin; di nav de derengmûniya transaksiyonê `25P04`, derengmûniya transaksiyonê ya bêkar `25P03`, neberdestbûna kilîdê `55P03`, derengmûniya sessiona bêkar `57P05`, transaksiyona têkçûyî `25P02`, deadlock `40P01` û operasyona qedexe di nav transaksiyona çalak de `25001`.
- `FieldDescription`: navê stûnê, OID-a tabloyê, hejmara taybetmendiyê, OID-a cureyê, firehî, modîfîkera cureyê û format; `new_array` stûneke arraya yek-dimensiyonî diafirîne, dema ku cureya hêmanan OID-a arrayê tune be, `None` vedigerîne.

### Kodkirin û sînordarî

- `WireBuf`: navgîna armancê ya kodkirinê, `Vec<u8>` pêkanîna bingehîn e; qata torê dikare wê ji bo blokeyên şandinê yên poolkirî pêk bîne, da ku peyam rasterast bên nivîsandin di blokeyên şandinê de.
- `MAX_FRAME_LEN`: sînora bingehîn a her çarçoveyekê 64 MiB e; dirêjahiya ragihandî dema derbasî vê sînorê bibe, tê redkirin.
- `MAX_UNAUTH_FRAME_LEN`: sînora her çarçoveyekê berî temamîbûna ronahîkirinê 16 KiB e, da ku girêdanên nehatine ronahîkirin bufferan mezin nekin.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: sînorên hejmara parametreyan, stûnên encamê û hêmanên arrayê.
- `MAX_SASL_METHOD`: sînorê hejmara mekanîzmayên SASL ên ku di daxwazekeke ronahîkirinê de tên ragihandin.
- `MAX_STARTUP_PACKET_LEN`: sînorê herî bilind ê pakêta destpêkê ye, ku bi 10000 baytên PostgreSQL re yek e.

### Tîp, OID û Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`: nexşandina yekgirtî ya OID-ên skaler û OID-ên rêzefîlmê; rasterast `anydb_pg_err::OidMap` û `SqlType` ji nû ve tên bikaranîn, bêyî ku tabloyeke dubare ya OID-ên rêzefîlmê were parastin; `typlen` tîpên bi dirêjahiya sabît digire, `cstring` `-2` e, `vector` jî bi dirêjahiya guherbar e.
- `DynamicOidMap`: li gorî `Type ('Y')` di herikîna kopiyê de OID-ên dînamîk ên aliyê belavker fêr dibe û li gorî OID an navê tîpê, bi awayekî dualî `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` û `vector` vedikole.
- `encode_datum_text`、`encode_datum_binary`: hejmarên tam bi `itoa` û hejmarên xalî bi `zmij` rasterast dikevin tampona derketinê.
- `encode_datum_typed`: li gorî tîpa stûnê, pêşgirê nivîsî yê `inet` û `cidr` û nîşana `is_cidr` ya bînarî cuda dike; ji bo `timestamptz` di nivîsê de zêdekirina `+00` tê kirin.
- `DecodeBuf`: dekodkirina nivîsî û bînarî; ji bo nivîs û rêzeya baytan têketin tên deynkirin, lê `numeric`、`bytea` ya destdaşînkirî、`vector` û `varbit` ya bînarî tampona hundirîn deyn dikin.
- `bool`、hemû firehiyên hejmarên tam、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` û `numeric` tên vegirtin.
- `pg_lsn` wek `Uint8` tê dekodkirin, `varbit` ya nivîsî jî wek `Text` tê dekodkirin; her du di `Datum` de guhertoyên serbixwe nînin.
- `infinity` ya `timestamp` û rêzefîlmên pir-dimensiyonî di navbera temsîla `Datum` de nînin; xeletiya `Unsupported` tê vegerandin.
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`: formên nivîsî û bînarî yên rêzefîlmeke yek-dimensiyonî ne; her hêman li gorî tîpa ragihandî tê kodkirin.
- `encode_record_binary`、`decode_record_binary`: rêzeqadên bînarî yên `record` a bênav (OID 2249); barê her qadê li gorî tîpa xwe bi awayekî aslî tê parastin û dikare rêzefîlmên wek `text[]` di nav xwe de bigire.
- `encode_record_array_binary`、`decode_record_array_binary`: veguhastina bînarî ya rêzefîlma `_record` (OID 2287); serê rêzefîlmê û dirêjahiya her hêmanê bi avahiyeke bi dirêjahiya sabît tên şîfrekirin.
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`: avahiyên `zerocopy` yên bi dirêjahiya sabît in ku `I32`/`U32` yên big-end bikar tînin; pêşgirên rêzefîlm û tomarkirina pêkhatî êdî bi destan li gorî ofseta baytan nayên parçekirin.
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`: konstanteyên standard ên OID ji bo `record`、`_record` û `unknown` in; parametreya `unknown` di her du formên nivîsî û bînarî de wek girêdana nivîsî tê bikaranîn.

### SCRAM û MD5

- `ServerSecret`: `SCRAM-SHA-256$<hejmara dubarekirinan>:<xwê>$<StoredKey>:<ServerKey>` şîfre dike, diafirîne û derdixe.
- berî PBKDF2, xerîdar û server şîfreyê bi SASLprep (RFC 4013) derbas dikin; dema standardkirin ne mimkun be, vegerandina baytên aslî tê kirin, bi awayekî lihevhatî bi PostgreSQL re.
- `ServerExchange`: destpêka sê-gavî ya serverê; `client_first` `server-first-message` vedigere, `client_final` îspatê piştrast dike û `server-final-message` vedigere.
- `ClientExchange`: destpêka xerîdar; `first`、`final_message`、`verify_server_final`.
- `md5_password`: bersiva kevn a PostgreSQL ya `md5(md5(password || user) || salt)` diafirîne.

### Kopîkirina mantiqî

- `ReplMsg`: di herikîna `CopyBoth` de `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) û `HotStandbyFeedback` (`'h'`); dema kodkirin nîşana derveyî ya `CopyData` nayê zêdekirin, `parse` jî tenê barê wê werdigire.
- `PgOutputMsg`: `Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`、herwiha tranzaksiyonên herikbar ên v2、`BeginPrepare ('b')`/du-qonaxên v3 û `StreamAbort` ya berfirehkirî ya v4; avahiyên `Prepare` û `StreamPrepare` yek in û her du jî bi `flag` dest pê dikin. Ji v2 û pê ve, tranzaksiyonên herikbar piştî baytên nîşanên `Message`/`Type`/`Relation` rasterast `xid` dihewînin û `parse_in_stream` jî pêşkêş dikin.
- `PgOutputVersion`: ji `V1` heta `V4`; `StreamAbort` di v2/v3 de tenê `xid` û `subxid` dihewîne, lê di v4 de `abort_lsn` û `abort_time` jî tên zêdekirin; kodkirin û dekodkirin bi tundî li gorî guhertoyê avahiyê hilbijêrin.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` yên çar cureyên nirxên stûnê yên bi çerçoveyên bajanan ên sifir-kopî deyn dikin.
- `PgLsn`：nîşandan û şirovekirina heksadesîmalî ya `X/YYYYYYYY`；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` dûrbûna serdemê ya 2000-01-01 nîşan didin.
