# anydb_pg_proto

Hreint Rust-kóðakóðari fyrir PostgreSQL v3 símleiðarprótotöl: forspjald- og afturspjaldskilaboð, tvíhliða SCRAM-SHA-256 handfæri, texta- og tvíundargerðir sem vinna saman við `anydb_base::Datum`, og `CopyBoth` og `pgoutput` v1–v4 kóðakóðarar fyrir rökræn endurgerð.

Engin háð á ósync-runtíma, engin sóktaeign. Skilaboð lánar móttöknu bæin beint; kóðunin skrifar í `WireBuf` sem kalli innra framkvæmir, sem netlagið getur skrifað beint í safnaðar sendibufara og fyllt fjögurra-bæta lengdina í staðinn. Rammar og sameining er meðhöndluð af netlaginu; þessi krassi staðfestir aðeins bæta- og spjaldfjöldann fyrir hvern ramma.

Fyrir stökku skýrslur eru `Parse` spjald OID-ar, `Bind` spjaldgildi og formlögakóðar geymdir innra allt að almennum stærðum (8 spjald, 2 formlögakóðar); engin efnisviðgerð er gerð fyrir þessar listur. Efnisviðgerð kemur aðeins við þegar innri geymslufærsla er ofgengin.

Uppsetningarfasinn styður frá v3.0 upp í v3.2: lykils lengd fyrir `CancelRequest` og `BackendKeyData` er skráin úr þeirri lengd sem er á símleiðinni, og v3.2 getur borið lykla frá 4 upp í 256 bæta. `PG19_PARAMETER_STATUS` telur upp stöðluspjöld sem þjónusta eigi tilkynna eftir að PG 19 uppsetning er lokið.

## Notkun

### Skilaboð og rammur

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Uppsetningsspjald lánar úr byggjara; þau verða að lifa allt þar til kóðun er lokið
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query og Sync eru tvö nágrannaskilaboð; skráin dregur þau upp í röð úr sama bætusniði
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Stökku heiltölur nota fastan OID og stóra-endi tvíundargerð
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

Sjá `examples/wire_round_trip.rs` fyrir fullt dæmi.

Afkóðaðar niðurstöður lána frá inntaksbútum, svo fyrri skilaboð verða að gefa upp áður en næsta skurð er framkvæmd.

### Auðkenning

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Í raunverulegum rekstri kemur sannprófinn frá pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fastur nonce heldur hlutunum enduruppaðanlegum; þjónustar geta skipt yfir á ServerExchange::random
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

Sjá `examples/scram_handshake.rs` fyrir fullt dæmi.

## API

### Ræsing og framsíða

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` í `CancelRequest` er lánuð sneið með lengdarþröng 4 til 256 bæta. Ræsistilmörk hafa `user`, `database`, `options` og `application_name` aðganga.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: útgáfunúmer tölulegra; `SslRequest { direct }` vísar í beina TLS-tengingu þar sem fyrsti bíturinn er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ræsingarsamningstilmörk PG 19.
- `StartupParamBuilder`: tengir saman `name\0value` pörunnar af tilmörkum; `StartupParam` lánað bútaskrunara sinn.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: velur hvort `p`-merkinu sem er sameiginlegt sé skurðað sem einfalt/MD5 lykilorð eða sem SASL-svar.

### Aftursíða

- `BeMessage`: allar `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: öll `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` svið.
- `SqlState`: fimm merka SQLSTATE; algengar aðstæður eru tiltakar sem tengdar fastar; inniheldur tímamót viðskipta `25P04`, tímamót óvirksemdar í viðskiptum `25P03`, lása ekki í boði `55P03`, tímamót óvirksemdar í seðli `57P05`, óheppuð viðskipti `25P02`, dauðskúra `40P01`, og aðgerð óheimil í virkum viðskiptum `25001`.
- `FieldDescription`: nafn dálks, OID töflu, eiginleikanúmer, OID tegundar, breidd, tegundarbreytir og snið; `new_array` skapar einvíddarröð, sem skilar `None` þegar tegund einingar er án röðar OID.

### Óðun og takmarkanir

- `WireBuf`: mótunarmarkmiðað viðmót; `Vec<u8>` er sjálfgefin uppfærsla; netlagið getur framkvæmt það fyrir bufferasamfelldar sendibuffer til að skrifa skilaboð beint í buffern.
- `MAX_FRAME_LEN`: sjálfgefin takmörkun á 64 MiB á ramma; yfirskrift lengd sem fer yfir þessa takmörkun er hafnað.
- `MAX_UNAUTH_FRAME_LEN`: takmörkun á 16 KiB á ramma áður en auðkenning er lokið, til að koma í veg fyrir að óauðkenndar tengingar auki bufferanotkun.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: hámarkstakmörkun fyrir fjölda parameita, fjölda útkomudálka og fjölda röðareininga.
- `MAX_SASL_METHOD`: hámarkstakmörkun á fjölda SASL aðgerða lýstra í eina auðkenningarefna.
- `MAX_STARTUP_PACKET_LEN`: Hámarks stærð ræsispaks, samsvarandi 10000 bítum PostgreSQL.

### Tegundar OID og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: sameinuð yfirlit á milli skalara- og röðar OID, endurnýtir beint `anydb_pg_err::OidMap` og `SqlType` án þess að viðhalda tvinndri röðar OID töflu; `typlen` nær yfir fastbreiddartegundir, `cstring` er `-2`, `vector` er breytanleg breidd.
- `DynamicOidMap`: lærir óskeyttar OID frá gefanda byggð á `Type ('Y')` í endurgreiningarafleimi; styður tvíhliðaleita eftir OID eða tegundarnafni fyrir `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector`.
- `encode_datum_text`, `encode_datum_binary`: Heiltölur eru skráðar með `itoa` og fllutjandi tölur með `zmij` beint í úttaksmengið.
- `encode_datum_typed`: Greinir á milli textafrumtölu og tvíundarmerkið `is_cidr` fyrir `inet` og `cidr` eftir dalsgerð; bætir við `+00` tímumun við `timestamptz` texta.
- `DecodeBuf`: Texta- og tvíundarþýðing; texta- og bytstrengir lána frá inntaki, en `numeric`, endrunnarfarin `bytea`, `vector` og tvíund `varbit` lána frá innri mengi.
- Fjallar um `bool`, allar heilatalubreiðir, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` þýðist sem `Uint8` og `varbit` texti þýðist sem `Text`; hvorki hefur eigin frágrip í `Datum`.
- `infinity` fyrir `timestamp` og fjölvíddarröðir falla utan útskýranlegs sviðs `Datum`; `Unsupported` villa er skiluð.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Texta- og tvíundarsnið fyrir einrar víddar röðir, skráir hverja röðinlið eftir tilgreindri gerð.
- `encode_record_binary`, `decode_record_binary`: Tvíundarröð réttastaða fyrir nafnlausan samþætta `record` (OID 2249); réttastaðadögnin er haldin eftir eigin gerð, og röðir eins og `text[]` geta verið giskaðar inn.
- `encode_record_array_binary`, `decode_record_array_binary`: Tvíundarhringferð fyrir `_record` röðir (OID 2287); röðarhausið og lengd hverrar röðinliðar eru greindar samræmt með faststórri byggingu.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` faststórar byggingar með stóra endanum (big-endian) `I32`/`U32`; röðar- og samþættra-skjala-afstæður eru ekki lengur skurnar handvirkt eftir bytaporti.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Staðlaðar OID fastar fyrir `record`, `_record` og `unknown`; `unknown` talsmunir eru bundnir sem texti í bæði texta- og tvíundarsniði.

### SCRAM og MD5

- `ServerSecret`: Greina, útbúa og útgefa `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Bæði skjali og þjónusta beita SASLprep (RFC 4013) við lykilorðið áður en PBKDF2; ef efnisjöfnun er ekki möguleg er farið til baka að heiðum bytum, samræmi við PostgreSQL.
- `ServerExchange`: Þriggja skrefa handfesta á þjónustuhliðinni; `client_first` skilar `server-first-message`, `client_final` staðfestir sögnina og skilar `server-final-message`.
- `ClientExchange`: Handfesta á skjalahliðinni; `first`, `final_message`, `verify_server_final`.
- `md5_password`: framleiðir svörið við eldri PostgreSQL: `md5(md5(password || user) || salt)`.

### Logísk endurgerð

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) á `CopyBoth` straumi; kóðun sleppur ytra `CopyData` tákni og `parse` tekur jafnframt við viðfangið.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, plús straumræðir í v2, `BeginPrepare ('b')`/tvístig í v3 og útvíkkt `StreamAbort` í v4; `Prepare` og `StreamPrepare` deila sömu byggingu, báðar byrja með `flag`. Frá v2 og síðar setja straumræðir `xid` strax eftir merkingarbýti `Message`/`Type`/`Relation`, og `parse_in_stream` er í boði.
- `PgOutputVersion`: `V1` til `V4`; `StreamAbort` bærir aðeins `xid` og `subxid` í v2/v3, í v4 bætast `abort_lsn` og `abort_time` við; kóðun og aukóðun veldur ströngu að byggingunni samkvæmt útgáfu.
- `TupleData`, `TupleValue`, `OldTuple`: lendur án afritunar á rammabyrta fyrir fjórar gildistegundir slúðra: `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hexadecímerking og greining á `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` veita frávik frá tímapunktinum 2000-01-01.
