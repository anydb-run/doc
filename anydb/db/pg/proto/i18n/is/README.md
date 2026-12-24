# anydb_pg_proto

PostgreSQL v3-línuprótókol fyrir kóðun og afkóðun, algerlega útfærður í Rust: styður skilaboð frá forni og baki, tvíhliða SCRAM-SHA-256-samþykki, texta- og tvíundirsnið sem virka með `anydb_base::Datum`, auk kóðunar- og afkóðunarfjölita fyrir `CopyBoth` og `pgoutput` v1–v4 sem notaðir eru í rökfræðilegri afritun.

Engin háð á ósamhliða keyrsluumhverfi og ekkert eignarhald á netfötum. Skilaboð lána beint tækindi sem borist hafa; við kóðun er skrifað í `WireBuf` sem kallandinn útfærir, svo netlagið getur skrifað það beint í safnað sendibuffur og fyllt fjögurra baita lengdarsviðið á staðnum. Rammanáskipti og samruni er höndluð af netlaginu; þessi crate sannreynir aðeins fjölda baita og stika í hverjum ramma.

Fyrir víkkaðar fyrirspurnir eru stikar-OID í `Parse`, gildi stika og sniðkóðar í `Bind` geymdir ílínulega að venjulegum stærðum (8 stikar, 2 sniðkóðar); þessir listar fái ekki minnisúthlutun á haug fyrir hvort skilaboð. Minnisúthlutun á haug á sér aðeins stað þegar innlínurúmið er of lítið.

Í ræsifasa styður v3.0 til v3.2: lykkillengd í `CancelRequest` og `BackendKeyData` er lestin út frá lengdum á netinu, v3.2 ber lykla frá 4 til 256 baita. `PG19_PARAMETER_STATUS` telur upp staðlaða stika sem þjónninn á að tilkynna eftir að PG 19-ræsingunni er lokið.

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
  // Ræsingarstikur lána úr byggjara; þær verða að vera á lífi þar til kóðuninni er lokið
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query og Sync eru tvö aðliggjandi skilaboð; greinirinn sækir þau í röð úr sama baitaskeri
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Víkkaðar heiltölur nota fasta OID og stór-end-tvíundarsnið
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

Afkóðunarniðurstöður lána úr inntakstæindunum, þannig að undanfarin skilaboð verða að vera felld niður áður en næsta greining á sér stað.

### Auðkenning

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Í framleiðslumhverfi kemur sannvottunin frá pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fastur nonce tryggir enduruppkvæmanleika; þjónninn getur skipt yfir í ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` í `CancelRequest` er lánað skera og má vera 4 til 256 baita að lengd. Ræsingarstikur hafa aðgangsvísarar fyrir `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: útgáfunúmer prótókolisins; `SslRequest { direct }` merkir beint TLS-samband, þar sem fyrsti baiturinn er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ræsingarsamningstilmörk PG 19.
- `StartupParamBuilder`: sameinar `name\0value` stikupör; `StartupParam` lænar frá byte-útvarpari hennar.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ákveður hvort sameiginlegt `p`-merki sé túlkað sem greinilegt/MD5-lykilorð eða sem SASL-svar.

### Aftursíða

- `BeMessage`: inniheldur öll `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` og `CopyFail`.
- `ErrorResponse`: öll `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` svið.
- `SqlState`: fimm baita SQLSTATE; algeng skilyrði eru til boða sem tengdir fastar; þar á meðal er viðskiptatímót `25P04`, óvirkt viðskiptatímót `25P03`, ófáanleg læs `55P03`, óvirk sess tímót `57P05`, viðskiptagallur `25P02`, dauðalæs `40P01` og bannaðir aðgerðir í gangandi viðskiptum `25001`.
- `FieldDescription`: dálkanafn, tafla-OID, eiginleikanúmer, tegund-OID, breidd, tegundarbreytir og snið; `new_array` myndar einvíða fylkisdálk og skilar `None` ef tegund þáts er án fylki-OID.

### Óðun og takmarkanir

- `WireBuf`: viðmót fyrir kóðunarmarkmið; `Vec<u8>` er sjálfgefin útfærsla; netlagið getur útfært viðmótið fyrir safnað sendibuffur og skrifað skilaboð beint í buffurina.
- `MAX_FRAME_LEN`: sjálfgefin hámarkslengd á ramma er 64 MiB; tilkynnt lengd yfir þetta mark verður hafnað.
- `MAX_UNAUTH_FRAME_LEN`: hámarkslengd á ramma áður en sannvottun er lokið er 16 KiB, til að koma í veg fyrir að ósannvottuð sambind stækki buffurnotkun óhóflega.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: hámark fyrir fjölda stika, niðurstöðudálka og fylkjaþátta.
- `MAX_SASL_METHOD`: hámark fjölda SASL-aðferða sem tilkynntar eru í einni sannvottunarbeiningu.
- `MAX_STARTUP_PACKET_LEN`: hámarksstærð ræsingarpakka, í samræmi við 10000 baita mörk PostgreSQL.

### Tegundar OID og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: samræmd kortun milli OID-talna fyrir stakgildi og fylki, endurnýtir beint `anydb_pg_err::OidMap` og `SqlType` án þess að viðhalda endurteknum töflum yfir fylki-OID; `typlen` yfirskrifar fasta lengd tegunda, `cstring` er `-2` og `vector` er breytileg lengd.
- `DynamicOidMap`: lærir dynamíska OID frá útgáfuaðila byggt á `Type ('Y')` í afritunastreymi; styður tvíhliða leit eftir OID eða gerðarnafni fyrir `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector`.
- `encode_datum_text`, `encode_datum_binary`: heiltölur skrifast beint í úttakarbúreið í gegnum `itoa`, fleytistölur í gegnum `zmij`.
- `encode_datum_typed`: greinir textaforsíðu og tvíundaleiðandi `is_cidr` vörðu fyrir `inet` og `cidr` eftir dálagagerð; bætir `+00` tímabilsútskipti við `timestamptz` texta.
- `DecodeBuf`: texta- og tvíundaleiðandi aflúsun; texti og bytufirir eru lánuð frá inntaki, en `numeric`, frátekið `bytea`, `vector` og tvíundaleiðandi `varbit` eru lánuð frá innri búreið.
- Gerir ráð fyrir `bool`, öllum heiltölubreiddum, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` aflús í `Uint8`, `varbit` texti aflús í `Text`; hvorkt hefur sérstaka afleikningu í `Datum`.
- `infinity` í `timestamp` og fjölvíð fylki eru framar en `Datum` getur skilað; `Unsupported` villuskilaboð verða aflátn.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: einsnúð fyri texta- og tvíundaleiðandi form, stök kóðuð eitt og eitt eftir ákveðinni gerð hvers staks.
- `encode_record_binary`, `decode_record_binary`: tvíundaleiðandi reitaraðanir ónafngreindrar samansettgerðar `record` (OID 2249); reitabúir geymdur óbreyttur eftir gerð hvers, fylki eins og `text[]` geta verið nestuð.
- `encode_record_array_binary`, `decode_record_array_binary`: tvíundaleiðandi hringferill `_record` fylkja (OID 2287); fylkihöfuð og lengd hvers staks greind samstætt með faststærðar byggingar.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: faststærðar `zerocopy` byggingar með stóra-endingu `I32`/`U32`; forsíðir fylkja og samansettar skrár kláruðar ekki lengra handvirkt eftir bytuplássum.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: staðlaðar OID-fastur fyrir `record`, `_record` og `unknown`; `unknown` breytur bundnar sem texti í báðum texta- og tvíundaleiðandi formum.

### SCRAM og MD5

- `ServerSecret`: greinir, myndar og gefur út `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Báðir netnautur og þjónustumaður nota SASLprep (RFC 4013) staðlun á aðgangsorðinu áður en PBKDF2 er keyrt; ef staðlun mistakist, er falið á frumlegum bytum, í samræmi við hegðun PostgreSQL.
- `ServerExchange`: þriggja skrefa handþungi þjónustuaðila; `client_first` skilar `server-first-message`, `client_final` staðfestir sögn og skilar `server-final-message`.
- `ClientExchange`: Handfesta á skjalahliðinni; `first`, `final_message`, `verify_server_final`.
- `md5_password`: myndar eldri PostgreSQL svar `md5(md5(password || user) || salt)`.

### Logísk endurgerð

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) í `CopyBoth` streymi; ytri `CopyData` merki er sleppt við kóðun, `parse` tekur einnig við þessari greymi.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, auk v2 streymisatvinnuskránir, v3 `BeginPrepare ('b')`/tvíþáttuskránir og v4 útvíkkunnar `StreamAbort`; `Prepare` og `StreamPrepare` deila sömu röðun, báðar byrja á `flag`. Frá v2 eru streymisatvinnuskránir með `xid` beint á eftir `Message`/`Type`/`Relation` merkjabytum og veita `parse_in_stream`.
- `PgOutputVersion`: `V1` til `V4`; `StreamAbort` ber aðeins `xid` og `subxid` í v2/v3, v4 bætir við `abort_lsn` og `abort_time`; kóðun og aflús velja röðun stràngt eftir útgáfu.
- `TupleData`, `TupleValue`, `OldTuple`: núllafritunarlánun rammabytja fyrir fjórar dálagagildagerðir `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: sexundatakmarkað sýning og greining `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` veita útskipti miðað við 2000-01-01 byrjunarpunkt.
