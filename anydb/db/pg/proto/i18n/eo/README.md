# anydb_pg_proto

Pura Rust-kodilo kaj malkodilo por la v3-linia protokolo de PostgreSQL: mesaĝoj de antaŭa kaj malantaŭa flanko, duflanka manŝakado per SCRAM-SHA-256, tekstaj kaj binaraj formatoj konektitaj al `anydb_base::Datum`, kaj la kodado de `CopyBoth` kaj `pgoutput` v1–v4 bezonataj por logica kopiado.

Ne dependas de asinkrona rultempo kaj ne tenas socketon. Mesaĝoj rekte pruntedonas la ricevitajn baitojn; kodado skribas al `WireBuf` realigita de la alvokanto, kaj la reta tavolo povas rekte skribi en pultitajn sendoblokojn kaj surloke plenigi la kvarbaitan longon. Fragmentadon kaj kunligadon de mesaĝoj prizorgas la reta tavolo; ĉi tiu crate nur kontrolas la baitokvanton de unu kadro kaj la nombron de parametroj.

La OID-oj de `Parse`-parametroj, la valoroj de `Bind`-parametroj kaj la formatkodoj de etenditaj demandoj estas rekte enlinie konservataj por ordinare grandaj kvantoj (8 parametroj, 2 formatkodoj); por ĉiu mesaĝo oni ne aparte asignas amasummemoron por tiuj listoj. Nur kiam la enlinia kapacito estas superita, oni revenas al amasummemoro.

Dum la startfazo oni subtenas v3.0 ĝis v3.2: la longoj de la ŝlosiloj en `CancelRequest` kaj `BackendKeyData` estas analizataj laŭ la surkable longeco; v3.2 povas porti ŝlosilojn de 4 ĝis 256 baitoj. `PG19_PARAMETER_STATUS` donas la normajn parametrojn, kiujn PG 19 devas resendi post la fino de la starto.

## Uzo

### Mesaĝoj kaj kadroj

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startaj parametroj pruntedonas la konstruilon; ili devas resti vivantaj antaŭ ol la kodado finiĝas
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Demando kaj Sync estas du apudaj mesaĝoj; la analizilo elprenas ilin sinsekve el la sama baitsegmento
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Etenditaj entjeroj uzas fiksan OID-on kaj grandendian binaran formaton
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

Plena ekzemplo troviĝas en `examples/wire_round_trip.rs`.

La rezulto de malkodado pruntedonas la enirajn baitojn, do la antaŭa mesaĝo devas esti forĵetita antaŭ la sekva analizo.

### Aŭtentigo

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En reala deplojo, verifier devenas de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksa nonce faciligas reproduktadon; la servilo povas anstataŭe uzi ServerExchange::random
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

Plena ekzemplo troviĝas en `examples/scram_handshake.rs`.

## Interfacoj

### Starto kaj antaŭa flanko

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; la `secret` de `CancelRequest` estas pruntedonita tranĉaĵo kun longo inter 4 kaj 256 baitoj. La startaj parametroj disponigas alirejojn al `user`, `database`, `options` kaj `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: versiaj numeroj de la protokolo; `SslRequest { direct }` markas rektan TLS-konekton, ĉe kiu la unua baito jam estas TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: startaj interkonsentaj parametroj de PG 19.
- `StartupParamBuilder`: kunmetas parametrajn parojn `name\0value`; `StartupParam` pruntedonas iteraĵon de iliaj baitoj.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: elektas, ĉu la komuna marko `p` estu analizata kiel klaraŭda/MD5-parolo aŭ kiel SASL-respondo.

### Malantaŭa flanko

- `BeMessage`: ĉiuj `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletaj kampoj `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: kvinbaita SQLSTATE; oftaj kondiĉoj estas disponeblaj per asociitaj konstantoj; inter ili estas transakcia tempolimo `25P04`, tempolimo por senaktiva transakcio `25P03`, ne disponebla bloko `55P03`, tempolimo por senaktiva sesio `57P05`, malsukcesa transakcio `25P02`, blokiĝo `40P01` kaj malpermesita operacio en aktiva transakcio `25001`.
- `FieldDescription`: nomo de kolumno, tablo-OID, atributa numero, tipo-OID, larĝo, tipmodifilo kaj formato; `new_array` generas unudimensian vicolonon, kaj se la elementtipo ne havas vico-OID-on, ĝi redonas `None`.

### Kodado kaj limoj

- `WireBuf`: interfaco por kodado; `Vec<u8>` estas la defaŭlta realigo. La reta tavolo povas realigi ĝin por pultitaj sendoblokoj, tiel ke mesaĝoj povas esti rekte skribataj en ili.
- `MAX_FRAME_LEN`: defaŭlta supro de unu kadro estas 64 MiB; deklarita longo superanta tiun supron estas rifuzata.
- `MAX_UNAUTH_FRAME_LEN`: supro de unu kadro antaŭ la fino de aŭtentigo estas 16 KiB, por eviti, ke neaŭtentigita konekto tro grandigu la buferon.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: suproj de la nombro de parametroj, rezultkolumnoj kaj vicoelementoj.
- `MAX_SASL_METHOD`: supro de la nombro de SASL-mekanismoj anoncitaj en unu aŭtentiga peto.
- `MAX_STARTUP_PACKET_LEN`: maksimuma longo de la starta paketo, kongrua kun la 10000 bajtoj de PostgreSQL.

### Tipooj, OID-oj kaj Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: unuigita mapado de skalaraj kaj vektoraj OID-oj, reuzante rekte `anydb_pg_err::OidMap` kaj `SqlType`, sen prizorgado de duobla tabelo de vektoraj OID-oj; `typlen` kovras tipojn kun fiksa larĝo, `cstring` estas `-2`, `vector` estas variabla.
- `DynamicOidMap`: laŭ `Type ('Y')` en la kopifluo lernas la dinamajn OID-ojn de la publikiga flanko, kaj laŭ OID aŭ tipo nomo duflanke serĉas `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` kaj `vector`.
- `encode_datum_text`, `encode_datum_binary`: entjeroj skribas rekte en la eligan buferon per `itoa`, flosnumeroj per `zmij`.
- `encode_datum_typed`: laŭ la koltipo distingas la tekstan prefikson de `inet` kaj `cidr` kaj la binaran flagon `is_cidr`; al la teksto de `timestamptz` aldonas la ofseton `+00`.
- `DecodeBuf`: tekstaj kaj binaraj malkodado; teksto kaj bajtserio pruntedonas la enigon, dum `numeric`, eskapita `bytea`, `vector` kaj binara `varbit` pruntedonas internan buferon.
- Kovras `bool`, ĉiujn entjerlarĝojn, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` kaj `numeric`.
- `pg_lsn` malkodas kiel `Uint8`, teksto de `varbit` malkodas kiel `Text`; ambaŭ ne havas apartajn variantojn en `Datum`.
- `infinity` de `timestamp` kaj plurdimensiaj vektoroj ne estas en la esprimkapablo de `Datum`; redonas eraron `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekstaj kaj binaraj formatoj de unudimensiaj vektoroj, kie ĉiu elemento estas kodata laŭ sia deklarita tipo.
- `encode_record_binary`, `decode_record_binary`: binara kampsinsekvenco por anonima kompunda `record` (OID 2249); kampaj ŝarĝoj konserviĝas senŝanĝe laŭ siaj propraj tipoj, kaj povas enhavi nestitajn vektorojn kiel `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: binara send-ricevo de vektoro `_record` (OID 2287); la vektora kapon kaj la longon de ĉiu elemento unue analizatas per strukturo kun fiksa longo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-strukturoj kun fiksa longo, uzantaj grand-endajn `I32`/`U32`; la prefiksoj de vektoroj kaj kompundaj registroj ne plu tranĉiĝas permane per bajtaj ofsetoj.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardaj OID-konstantoj por `record`, `_record` kaj `unknown`; parametroj de tipo `unknown` ligatas kiel teksto en ambaŭ tekstaj kaj binaraj formatoj.

### SCRAM kaj MD5

- `ServerSecret`: analizas, generas kaj eligas `SCRAM-SHA-256$<iteracioj>:<salo>$<StoredKey>:<ServerKey>`.
- La kliento kaj la servilo aplikas SASLprep (RFC 4013) al la pasvorto antaŭ PBKDF2; se normaligo ne eblas, ili revenas al la originalaj bajtoj, kongrue kun PostgreSQL.
- `ServerExchange`: tripa manŝakado de la servila flanko; `client_first` redonas `server-first-message`, `client_final` kontrolas la pruvon kaj redonas `server-final-message`.
- `ClientExchange`: manŝakado de la kliento; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generas la malnovstilan respondon de PostgreSQL `md5(md5(password || user) || salt)`.

### Logika kopiado

- `ReplMsg`: sur la `CopyBoth`-fluoj `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) kaj `HotStandbyFeedback` (`'h'`); dum kodado ne havas la eksteran markon `CopyData`, kaj `parse` same ricevas nur ĝian ŝarĝon.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kaj fluaj transakcioj de v2, `BeginPrepare ('b')`/dufazaj de v3 kaj la etendita `StreamAbort` de v4; `Prepare` kaj `StreamPrepare` havas identan aranĝon, ambaŭ komenciĝantaj per `flag`. Ekde v2, fluaj transakcioj sekvas la markajn bajtojn de `Message`/`Type`/`Relation` per `xid` kaj provizas `parse_in_stream`.
- `PgOutputVersion`: de `V1` ĝis `V4`; en v2/v3 `StreamAbort` enhavas nur `xid` kaj `subxid`, dum v4 aldonas `abort_lsn` kaj `abort_time`; kodado kaj malkodado strikte elektas la aranĝon laŭ la versio.
- `TupleData`, `TupleValue`, `OldTuple`: la kvar kolumnvaloroj `'n'`, `'u'`, `'t'`, `'b'` nulkopie pruntas bajtojn de la kadro.
- `PgLsn`: sesdek-kupra montrado kaj analizo de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` donas la ofsetojn de la epoko 2000-01-01.
