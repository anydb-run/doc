# anydb_pg_proto

Pura Rusta kodililo por la PostgreSQL v3 drata protokolo: antaŭfrontaj kaj malantaŭfrontaj mesaĝoj, bidirekta SCRAM-SHA-256 saluto, tekstaj kaj binaraj formoj interagantaj kun `anydb_base::Datum`, kaj `CopyBoth` kaj `pgoutput` v1–v4 kodililoj por logika replikado.

Neniu asinkrona rulummedio, neniu sokla posedo. Mesaĝoj direkte pruntas la ricevitajn bajtojn; la kodo skribas al vokanto-implantita `WireBuf`, kiun la retstrato povas rekte skribi en kolektitajn sendobufrojn kaj replenigi la kvar-bajan longon en loko. Kadrigado kaj koalesco estas traktataj de la retstrato; ĉi tiu krato kontrolas nur la bajtkvantojn kaj parametrikvantojn por ĉiu kadro.

Por etenditaj demandoj, `Parse` parametraj OIDs, `Bind` parametrovaloroj, kaj formatkodoj estas stokitaj enloke ĝis la komuna grandeco (8 parametroj, 2 formatkodoj); neniu per-mesaĝa stala aloko estas farata por ĉi tiuj listoj. Stala aloko aktivigas nur kiam la enloka kapacito estas superita.

La ekfazo subtenas v3.0 ĝis v3.2: la ŝlosilolongo por `CancelRequest` kaj `BackendKeyData` estas analizata de la surdrata longo, kaj v3.2 povas porti ŝlosilojn de 4 ĝis 256 bajtoj. `PG19_PARAMETER_STATUS` listigas la standardajn parametrojn, kiujn servilo devas raporti post kiam la PG 19-ekfazo finiĝas.

## Uzado

### Mesaĝoj kaj Kadroj

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Ekfazaj parametroj pruntas de la konstruilo; ili devas resti vivaj ĝis la kodo finiĝas
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query kaj Sync estas du najbaraj mesaĝoj; la analizilo eltiras ilin sekve de la sama bajta tranĉo
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Etenditaj entjeroj uzas fiksan OID kaj granda-endan binaran formaton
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

Vidu `examples/wire_round_trip.rs` por kompleta ekzemplo.

Malkifitaj rezultoj prenas de la eniraj bajtoj, do la antaŭa mesaĝo devas esti forigita antaŭ la sekva analizo.

### Aŭtentikigo

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En produktado, la verifilo venas de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fikse nonce tenas la aferojn reproducteblaj; serviloj povas ŝanĝi al ServerExchange::random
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

Vidu `examples/scram_handshake.rs` por kompleta ekzemplo.

## API

### Ekstarto kaj Antaŭa Fako

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; la `secret` en `CancelRequest` estas prenita tranĉo kun longolimo de 4 ĝis 256 bajtoj. Ekstartaj parametroj malkaŝas `user`, `database`, `options` kaj `application_name` alirojn.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolajn versiumerojn; `SslRequest { direct }` markas rektan TLS-konekton kie la unua bajto estas la TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ekstartaj negocaj parametroj de PG 19.
- `StartupParamBuilder`: konkatenas `name\0value` parametrajn geparojn; `StartupParam` prenas sian bajtan iterilon.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: elektas ĉu la komuna `p` markero analizatas kiel simpla/MD5 pasvorto aŭ kiel SASL-respondo.

### Malantaŭa Fako

- `BeMessage`: ĉiuj `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: plene difinitaj kampoj `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: kvinbajta SQLSTATE; oftaj kondicioj estas haveblaj kiel asociaj konstantoj; enhavas transakcian tempolimon `25P04`, neaktivan ene de transakcio tempolimon `25P03`, nehaveblan ŝlosilon `55P03`, neaktivan sesian tempolimon `57P05`, fiaskintan transakcion `25P02`, mortan blokadon `40P01`, kaj nepermesitan operacion en aktivaj transakcioj `25001`.
- `FieldDescription`: kolumna nomo, tabla OID, atributa numero, tipa OID, larĝeco, tipa modifilo, kaj formo; `new_array` produktas unudimensian arajn kolumnon, revenante `None` kiam la elementtipo ne havas arajn OID-n.

### Kodado kaj Limoj

- `WireBuf`: interfaco por koda celo; `Vec<u8>` estas la defaŭta implemento; la retstrato povas implementi ĝin por kolektitaj sendaj buferoj, por skribi mesaĝojn rekte en la buferon.
- `MAX_FRAME_LEN`: defaŭta limo por ĉiu kadro de 64 MiB; deklarita longo, kiu superas ĉiun limon, estas rifuzita.
- `MAX_UNAUTH_FRAME_LEN`: limo por ĉiu kadro de 16 KiB antaŭ ol aŭtentiko pleniĝas, preventante neaŭtentigitajn konektojn de plifortigo de bufera uzado.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: supremaj limoj por la nombro de parameteroj, la nombro de rezultaj kolumoj, kaj la nombro de araj elementoj.
- `MAX_SASL_METHOD`: suprema limo por la nombro de SASL-mekanismoj reklamitaj en unuopa aŭtentika peto.
- `MAX_STARTUP_PACKET_LEN`: Maksimuma grandeco de starta pakaĵo, kongrua kun 10000 bajtoj de PostgreSQL.

### Tipaj OID-oj kaj Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: unuigita mapo inter skalaj kaj aroaj OIDoj, reuzante rekte `anydb_pg_err::OidMap` kaj `SqlType` sen reteno de duplikata aroa OID-tabelo; `typlen` kovras fiks-ampleksajn tipojn, `cstring` estas `-2`, `vector` estas variabla-amplekso.
- `DynamicOidMap`: lernas dinamikajn OIDojn de la eldonanto laŭ `Type ('Y')` en la replikiga fluo; subtenas du-direktan serĉon laŭ OID aŭ tipa nomo por `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, kaj `vector`.
- `encode_datum_text`, `encode_datum_binary`: entjeroj skribiĝas per `itoa` kaj frakcioj per `zmij` rekte en la elfila buferon.
- `encode_datum_typed`: distinkcias la tekstan prefikson kaj la binaran `is_cidr`-flagon inter `inet` kaj `cidr` laŭ la kolumna tipo; aldonas `+00`-deŝifon al la teksto de `timestamptz`.
- `DecodeBuf`: tekstaj kaj binaraj malkodoj; tekstaj kaj bajtaj signaturoj pruntas de la enigo, dum `numeric`, elŝapitaj `bytea`, `vector`, kaj binara `varbit` pruntas de interna bufero.
- Kovras `bool`, ĉiujn entjerajn larĝecojn, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, kaj `numeric`.
- `pg_lsn` malkodas al `Uint8` kaj `varbit`-teksto malkodas al `Text`; neniu el ili havas specialan varianton en `Datum`.
- `infinity` por `timestamp` kaj plurdimensiaj masivoj estas ekster la eksprezebla gamo de `Datum`; `Unsupported`-eraro revenas.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekstaj kaj binaraj formatoj por unudimensiaj masivoj, kodante ĉiun elementon laŭ ĝia deklarita tipo.
- `encode_record_binary`, `decode_record_binary`: binara kampo-serio por anonima kunkomponita `record` (OID 2249); kampo-ŝarĝoj konserviĝas neŝanĝitaj laŭ iliaj respektivaj tipoj, kaj masivoj kiel `text[]` povas esti enmetitaj.
- `encode_record_array_binary`, `decode_record_array_binary`: binara round-trip por `_record`-masivoj (OID 2287); la masiva kapo kaj la longo de ĉiu elemento analizatas unue per fiksgrandeca strukturo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fiksgrandecaj strukturoj uzantaj grandan finon `I32`/`U32`; masivaj kaj kunkomponitaj `record`-prefiksoj ne plu tranĉatas mane laŭ bajta deŝifo.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardaj OID-konstantoj por `record`, `_record`, kaj `unknown`; `unknown`-parametroj ligitas kiel teksto en ambaŭ tekstaj kaj binaraj formatoj.

### SCRAM kaj MD5

- `ServerSecret`: analizas, generas, kaj emitas `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klien kaj servilo aplikas SASLprep (RFC 4013) al la pasvorto antaŭ PBKDF2; se normaligo ne eblas, oni revenas al la krudaj bajtoj, konsistente kun PostgreSQL.
- `ServerExchange`: triŝtupa servila sakopremo; `client_first` revenas `server-first-message`, `client_final` kontrolas la pruvon kaj revenas `server-final-message`.
- `ClientExchange`: klienta sakopremo; `first`, `final_message`, `verify_server_final`.
- `md5_password`: productas la malnovan PostgreSQL-respondon `md5(md5(password || user) || salt)`.

### Logika Replikado

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), kaj `HotStandbyFeedback` (`'h'`) sur `CopyBoth`-fluo; la kodigo forigas la eksteran `CopyData`-markilon, kaj `parse` same akceptas la ŝargon.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, pluse v2-fluojaj transakcioj, v3 `BeginPrepare ('b')`/dufaza, kaj v4-ekstendita `StreamAbort`; `Prepare` kaj `StreamPrepare` havas la saman agordon, ambaŭ komenciĝantaj per `flag`. Ekde v2, fluojaj transakcioj metas `xid` tuj post la `Message`/`Type`/`Relation`-marka bajto, kaj `parse_in_stream` estas disponebla.
- `PgOutputVersion`: de `V1` ĝis `V4`; `StreamAbort` enhavas nur `xid` kaj `subxid` en v2/v3, v4 aldonas `abort_lsn` kaj `abort_time`; la kodigo kaj dekodigo strikte elektas la agordon laŭ versio.
- `TupleData`, `TupleValue`, `OldTuple`: sen-kopia preno de kadraj bajtoj por la kvar kolumnaj valoraj tipoj `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: dekseksa montrado kaj analizo de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` kaj `PG_EPOCH_UNIX_DAY` provizas devaloĝojn de la 2000-01-01-epoko.
