# anydb_pg_proto

Hreint Rust kóðunar- og afkóðunarverkfæri fyrir PostgreSQL v3-línuprótol: fram- og afturhluta skilaboð, tvíhliða SCRAM-SHA-256-undirbirging, texta- og tvíundirform í tengslum við `anydb_base::Datum`, og kóðun/afkóðun `CopyBoth` og `pgoutput` v1–v4 sem rökfræðileg afritun krefst.

Ekki háð ósamhliða keyrsluumhverfi, heldur ekki socket. Skilaboð lána beint mótteknum bytes; kóðun skrifar í `WireBuf` sem kallandinn útfærir, og netlagið getur skrifað beint í safnaðar sendiblokkir og fyllt aftur fjögurra bytes lengd á staðnum. Skipting og samloðun skilaboða er ábyrgð netlagsins; þessi crate sannreynir aðeins fjölda bytes í einum ramma og fjölda stika.

OID fyrir `Parse`-stikur, gildi `Bind`-stika og formkóðar við víkkaðar fyrirspurnir eru geymdir beint í innfelldri geymslu fyrir algengar stærðir (8 stikur, 2 formkóðar); hver skilaboðastefna úthlutar ekki sérstakri haugminni fyrir þessar listur. Aðeins þegar innfelld geymsla nær hámarki er farið yfir á haug.

Ræsistig stuðlar við v3.0 til v3.2: lykkillengd í `CancelRequest` og `BackendKeyData` er túlkuð út frá lengd á netinu; v3.2 getur borið 4 til 256 bytes lykla. `PG19_PARAMETER_STATUS` gefur upp staðlaðar stikur sem eiga að vera sendar aftur að lokinni ræsingu PG 19.

## Notkun

### Skilaboð og rammar

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Ræsingarstikur lána úr byggjara og verða að vera á lífi þar til kóðun er lokið
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Fyrirspurn og Sync eru tvö skilaboð í röð; greinirinn tekur þau hvort eftir annað úr sama bytes-svæði
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Víkkað heiltal notar fasta OID og stór-endanlegt tvíundirform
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

Fullt dæmi er í `examples/wire_round_trip.rs`.

Afkóðunarniðurstaða lænir inntaksbytes, þannig að fyrra skilaboðið verður að vera fyrgefið áður en næsta greining hefst.

### Auðkenning

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Í raunverulegri uppsetningu kemur verifier frá pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fastur nonce auðveldar endurgerð; þjónninn getur notað ServerExchange::random í staðinn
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

Fullt dæmi er í `examples/scram_handshake.rs`.

## Viðmót

### Ræsing og framhluti

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` í `CancelRequest` er lánaður sniður, lengd takmörkuð við 4 til 256 bytes. Ræsingarstikur bjóða aðgang að `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: útgáfunúmer prótolls; `SslRequest { direct }` merkir beint TLS-tengingu þar sem fyrsta byte er strax TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ræsingarstikur til samnings við PG 19.
- `StartupParamBuilder`: sameinar `name\0value`-stikupör; `StartupParam` lænir úr bytes-ítrun þess.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: velur hvort sameiginlegt `p`-merki sé túlkað sem klártexta-/MD5-lykilorð eða SASL-svörun.

### Afturhluti

- `BeMessage`: allar `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: öll sviðin `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: fimm bytes SQLSTATE; algengar aðstæður eru boðaðar með tengdum föstum gildum; inniheldur viðskiptatímamörk `25P04`, tímamörk óvirks viðskipta `25P03`, ófáanlegt læs `55P03`, tímamörk óvirks samspils `57P05`, misteknu viðskipti `25P02`, fastlæsi `40P01` og óleyfð aðgerð innan virks viðskipta `25001`.
- `FieldDescription`: dálkanafn, tafla-OID, eiginleikanúmer, tegundar-OID, breidd, tegundarumbreyting og form; `new_array` býr til einvíða fylkisdálk, en ef tegundin hefur ekkert fylki-OID skilar hún `None`.

### Kóðun og takmarkanir

- `WireBuf`: viðmót fyrir kóðunarmarkmið; `Vec<u8>` er sjálfgefin útfærsla. Netlagið getur útfært hana fyrir safnaðar sendiblokkir og þannig skrifað skilaboð beint í sendiblokkirnar.
- `MAX_FRAME_LEN`: sjálfgefið hámark fyrir einn ramma er 64 MiB; lengd sem tilkynnt er yfir hámarkið er hafnað.
- `MAX_UNAUTH_FRAME_LEN`: hámark fyrir einn ramma áður en auðkenning er lokið er 16 KiB, til að koma í veg fyrir að óauðkennd tenging stækki bufferta.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: hámark fyrir fjölda stika, niðurstaðudálka og fylkjaþátta.
- `MAX_SASL_METHOD`: hámark fyrir fjölda SASL-aðferða sem tilkynnt er í einni auðkenningarfyrirspurn.
- `MAX_STARTUP_PACKET_LEN`: Hámarksstærð ræsingarpakka, í samræmi við 10000 baita við PostgreSQL.

### OID-týpur og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Samræmd kortun skalar- og fylkja-OID; beitt er beint á `anydb_pg_err::OidMap` og `SqlType` án þess að viðhalda endurteknum fylkja-OID-töflum; `typlen` yfirskrifar tegundir með föstu lengd, `cstring` er `-2` og `vector` er með breytilegri lengd.
- `DynamicOidMap`: Lærir virkum OID frá birtingaraðilanum út frá `Type ('Y')` í afritunarstreymi og leitar tvíhliða eftir `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector` með OID eða tegundarnafni.
- `encode_datum_text`, `encode_datum_binary`: Heiltölur eru skrifaðar beint í úttakshlaðann með `itoa` og flotölur með `zmij`.
- `encode_datum_typed`: Greinir textaforskeyti og tvíundarmerkið `is_cidr` fyrir `inet` og `cidr` eftir dálkargerð; texta fyrir `timestamptz` er bætt við `+00` hliðrun.
- `DecodeBuf`: Afkóðun texta og tvíundar; texti og bætistrengir lána inntak, en `numeric`, flýtt `bytea`, `vector` og tvíundar-`varbit` lána innra hlað.
- Yfirskrifar `bool`, allar heiltölubreiddir, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` er afkóðað sem `Uint8` og texta-`varbit` sem `Text`; hvorugt hefur sérstaka afbrigði í `Datum`.
- `infinity` í `timestamp` og fjölvíddarfylki falla ekki innan úttakssviðs `Datum` og skila villunni `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Texta- og tvíundarform einfaldra fylkja; hvert atriði er kóðað eftir tilgreindri tegund.
- `encode_record_binary`, `decode_record_binary`: Tvíundarröð sviða fyrir nafnlausa samsetta `record`-tegund (OID 2249); gögn sviðanna eru varðveitt óbreytt og fylki á borð við `text[]` má fletta inn í þau.
- `encode_record_array_binary`, `decode_record_array_binary`: Tvíundarferli fyrir `_record`-fylki (OID 2287); fylkjaheaddi og lengd hvers atriðis eru greind með einingulri stöðulgerð.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-stöðulgerðir sem nota stór-endi `I32`/`U32`; forskeyti fylkja og samsettra skráa eru ekki lengur skorið með handvirku bætistegreiningu.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Staðlaðir OID-fastar fyrir `record`, `_record` og `unknown`; `unknown`-færibreytur eru bundnar sem texta bæði í texta- og tvíundarformi.

### SCRAM og MD5

- `ServerSecret`: Greinir, myndar og úttakar `SCRAM-SHA-256$<útfallafjöldi>:<lofn>$<StoredKey>:<ServerKey>`.
- Bæði viðskiptavinurinn og þjónninn beita SASLprep (RFC 4013) að lykilorðinu áður en PBKDF2 er keyrt; ef staðlað er ómögulegt er farið aftur til upprunalegra baita, í samræmi við PostgreSQL.
- `ServerExchange`: Þriggja skrefa handabati þjónsins; `client_first` skilar `server-first-message` og `client_final` sannar sönnuninni og skilar `server-final-message`.
- `ClientExchange`: Handabati viðskiptavinarins; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Myndar gömlu PostgreSQL-svörunina `md5(md5(password || user) || salt)`.

### Rökfræðileg afritun

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) í `CopyBoth`-streymi; við kóðun er ytri `CopyData`-merkinu sleppt og `parse` tekur einnig við efninu.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, auk streymtra viðskipta úr v2, `BeginPrepare ('b')`/tvítrinna viðskipta úr v3 og útvíklaðs `StreamAbort` úr v4; `Prepare` og `StreamPrepare` hafa sömu uppbyggingu og byrja báðir á `flag`. Frá v2 og fram kemur `xid` beint eftir merkjabaits `Message`/`Type`/`Relation` í streymtum viðskiptum og `parse_in_stream` er boðið.
- `PgOutputVersion`: `V1` til `V4`; í v2/v3 inniheldur `StreamAbort` aðeins `xid` og `subxid`, en v4 bætir `abort_lsn` og `abort_time` við; kóðun og afkóðun velja uppbyggingu nákvæmlega eftir útgáfu.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` – fjögur tegundir dálagagilda; nólkrópuslån rammafræga.
- `PgLsn`: `X/YYYYYYYY` – hexadezimalsýning og -túlkun; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` veita tímamarksfrávikið frá 2000-01-01.
