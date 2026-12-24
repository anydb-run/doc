# anydb_pg_proto

PostgreSQL v3 sare-protokoloaren kodetzaile-dekodetzailea, Rust hutsean gauzatua: aurrealdeko eta atzealdeko mezuak, SCRAM-SHA-256 bi-noranzko eskukada-egikaritza, `anydb_base::Datum`-arekin elkarrekin eragiteko testu- eta binario-formatuak, eta erreplikazio logikorako `CopyBoth` eta `pgoutput` v1–v4 kodetzaile-dekodetzaileak jartzen ditu eskura.

Ez du asinkro runtime menpekortasunik, ez du socketaren jabetza ere hartzen. Mezuak jasotako byteak zuzenean mailegu hartzen ditu; kodetzean, deitzaileak gauzatutako `WireBuf`-era idazten da, sare-geruzak igerituta poolatutako bidalketa-bufferrean zuzenean idaz ditzakeela eta lau byteko luzera-eremua in situ berriro bete dezakeela. Frame-izatea eta batzea sare-geruzak kudeatzen ditu; crate honek frame bakoitzeko byte kopurua eta parametro kopurua egiaztatu besterik ez du egiten.

Kontsulta hedatuetan, `Parse`-ren parametro OIDak, `Bind`-en balioak eta formatu-kodeak tamaina arrunten arabera inline edo barran biltegiratzen dira (8 parametro eta 2 formatu-kode); zerrenda hauek ez dira mezu bakoitzerako heap-an esleitzen. Heap-esleipena inline edukiera gainditzean bakarrik gertatzen da.

Abiarazte-faseak v3.0-tik v3.2ra bitartekoa onartzen du: `CancelRequest` eta `BackendKeyData`-ko giltza-luzera lineako luzeratik deskonposatzen da; v3.2k 4 eta 256 byte arteko giltzak garraia ditzake. `PG19_PARAMETER_STATUS`-ek PG 19 abiaraztea amaitu ondoren zerbitzariak jakinarazi beharreko parametro estandarrak zerrendatzen ditu.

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
  // Abiarazte-parametroak builder-etik maileguan hartzen dira; kodetzea amaitu arte bizirik egon behar dute
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query eta Sync mezu ondoz ondokoak dira; analisatzaileak byte-tarte berean berdin jarraian ateratzen ditu
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Zenbaki oso hedatuak OID finko eta big-endian binario-formatu erabiltzen ditu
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

`examples/wire_round_trip.rs`-n begiratu adibide osoa.

Dekodetze-emaitzek sarrerako byteak maileguan hartzen dituzte; beraz, aurreko mezua hurrengo analisatzean bota egin behar da.

### Autentifikazioa

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ekoizpen-ingurunean, egiaztatzailea pg_authid-etik dator
  let salt = b"01233456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce finkoak errepikagarritasuna bermatzen du; zerbitzariak `ServerExchange::random`-ra alda dezake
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

`examples/scram_handshake.rs`-n begiratu adibide osoa.

## API

### Abioa eta Aurrealdea

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-eko `secret` maileguan hartutako tarte bat da, eta 4 eta 256 byte arteko luzera mugatua du. Abiarazte-parametroek `user`, `database`, `options` eta `application_name` sarbide-funtzioak eskaintzen dituzte.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokoloaren bertsio-zenbakiak; `SslRequest { direct }` markatzaileak TLS zuzeneko konexioa adierazten du, eta haren lehen bytea TLS ClientHello bat da.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 abio-kexka parametroak.
- `StartupParamBuilder`: `name\0value` parametro-pareak elkartzen ditu; `StartupParam`-ek haien byte-erakorrari maileguan erreferentzia egiten dio.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: partekatutako `p` markatzailea testu argi/MD5 pasahitz gisa edo SASL erantzun gisa deskonposatu behar den erabakitzen du.

### Atzealdea

- `BeMessage`: `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` eta `CopyFail` mezu guztiak biltzen ditu.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` eremu guztiak ditu.
- `SqlState`: bost byteko SQLSTATE; ohiko egoerak konstante lotuekin eskaintzen dira; tartean daude transakzioaren denbora-muga `25P04`, esaldi hutsaren denbora-muga `25P03`, blokeoa ezin erabilgarri `55P03`, esaldi hutsaren denbora-muga `57P05`, transakzioaren porrota `25P02`, blokeo mutua `40P01` eta esaldi aktibo batean debekatutako eragiketak `25001`.
- `FieldDescription`: zutabe-izena, taularen OIDa, atributu-zenbakia, motaren OIDa, zabalera, motaren modifikatzailea eta formatua; `new_array`-k dimentsio bakarreko zutabe bat sortzen du, eta elementu-motak array-erako OIDarik ez badu, `None` itzultzen du.

### Kodeketa eta mugak

- `WireBuf`: kodetzeko helburuaren interfazea; `Vec<u8>` da berezko implementazioa; sare-geruzak poolatutako bidalketa-bufferreko implementazioa egiten du interfaze hau, mezuak zuzenean bufferrean idazteko.
- `MAX_FRAME_LEN`: frame bakoitzerako lehenetsitako muga 64 MiB da; adierazitako luzera muga hau gainditzen badu, baztertuko da.
- `MAX_UNAUTH_FRAME_LEN`: autentifikazioa amaitu aurretiko frame bakoitzerako muga 16 KiB da, autentifikatu gabeko konexioek buferraren erabilera handitzea eragotziteko.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametro kopuruaren, emaitza-zutabeen kopuruaren eta array-elementuen kopuruaren gehieneko mugek.
- `MAX_SASL_METHOD`: autentifikazio-eskaera bakarrean iragar daitezkeen SASL mekanismoen gehieneko kopurua.
- `MAX_STARTUP_PACKET_LEN`: abiarazte-paketearen gehieneko tamaina, PostgreSQL-en 10000 byte-ekiko bat datorrena.

### Mota O

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: eskalarren eta arrayen OIDen arteko mapaketa bateratua; `anydb_pg_err::OidMap` eta `SqlType` berrerabiltzen ditu zuzenean, arrayen OIDen taula bikoiztu beharrik gabe; `typlen` luzera finkokoak gainidazten ditu, `cstring`-ek `-2` balioa du, eta `vector`-ek luzera aldatzailea adierazten du.
- `DynamicOidMap`: erreplikatze-korriko `Type ('Y')` mezu bidez argitatzailearengandik OID dinamikoak jasotzen ditu; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` eta `vector` moten bilaketa bikoitzia eutsi du, OID edo motaren izenaren arabera
- `encode_datum_text`, `encode_datum_binary`: zenbaki osoak `itoa` bidez eta hamarren zenbakiak `zmij` bidez zuzenean irteera-buferrera idazten dira
- `encode_datum_typed`: zutabearen motaren arabera, `inet` eta `cidr` testu-erpinak eta binario `is_cidr` sinala bereizten dira; `timestamptz`-en testuari `+00` desplazamendua gehitzen zaio
- `DecodeBuf`: testu eta binario deskodifikazioa; testua eta byte-kateak sarrera-buferratik mailedituta, `numeric`, `bytea` ezkutua, `vector` eta binario `varbit` barne-buferratik mailedituta
- `bool`, zenbaki-osoko guztien zabalera, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` eta `numeric` estaltzen ditu
- `pg_lsn` `Uint8` gisa deskodikatzen da, `varbit` testua `Text` gisa deskodikatzen da; biek `Datum`-en mailean bere adiera ez dute
- `timestamp`-en `infinity` eta anizuneko arrayak `Datum`-en irudika dezakeen mailean kanpo daude; `Unsupported` akatsa itzuliko du
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: unibektoko arrayen testu eta binario formatua, elementu bakoitza bere mota deklaratuaren arabera kodekatuz
- `encode_record_binary`, `decode_record_binary`: anonimo konposatu-mota `record`-ren (OID 2249) binario eremu-sekuentzia; eremu-kargak motaren arabera bezala gordetzen dira, `text[]` bezalako arrayak txertka daitezke
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` arrayen (OID 2287) binario joan-etorria; arrayaren goiburua eta elementu bakoitzaren tamaina egitura tamaina finko bidez modu unibertsalean irakurtzen dira
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: bite handiko `I32`/`U32` `zerocopy` egitura tamaina finkoak; array eta konposatu-recorden aurretestuak ez dira orain byte-desplazamenduz eskuz ebakiz
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` eta `unknown`-ren estanderrak OID konstanteak; `unknown` parametroa testu eta binario formatuetan testu modura adierazten da

### SCRAM eta MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` formatua irakurri, sortu eta ateratzen du
- bezeroa eta zerbitzaria PBKDF2 aurretik pas ahitza SASLprep (RFC 4013) normalizazioa aplikatzen dute; normalizatu ezin bada, byte gorrietara itzul daiteke, PostgreSQL-i egin diona bezala
- `ServerExchange`: hiru pausoko zerbitzari-eskuekunea; `client_first` `server-first-message`-a itzulitzen du, `client_final` froga egiaztatu eta `server-final-message`-a itzulitzen du
- `ClientExchange`: bezero-aldeko eskutuketa; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL zaharreko `md5(md5(password || user) || salt)` erantzuna sortzen du

### `# Errepikazio logikoa`

- `ReplMsg`: `CopyBoth` korriko `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) eta `HotStandbyFeedback` (`'h'`); kodekatzean kanpo `CopyData` marka utzita, `parse`-k ere karga berari onartzen du
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, eta v2 korriko transakzioak, v3 `BeginPrepare ('b')`/bi-fase transakzioa eta v4 hedatu `StreamAbort`; `Prepare` eta `StreamPrepare` antzeko antolaketa dute, `flag`-ekin hasten dira. v2-tik aurrera, korriko transakzioek `xid` `Message`/`Type`/`Relation` marka byteen ondokoan jartzen dute, eta `parse_in_stream` ematen dute
- `PgOutputVersion`: `V1`-etik `V4`-ra; `StreamAbort` v2/v3-n `xid` eta `subxid` baino ez du, v4-ak `abort_lsn` eta `abort_time` gehitzen ditu; kodekatze eta deskodatzeak bertsioaren arabera aukeratu antolaketa modu zorrotzan
- `TupleData`, `TupleValue`, `OldTuple`: lau zutabe-balio moten `'n'`, `'u'`, `'t'`, `'b'` marka-byteen kopia gabe maile
- `PgLsn`: `X/YYYYYYYY` hexadizimal erakustea eta irakurketa; `PG_EPOCH_UNIX_MICRO` eta `PG_EPOCH_UNIX_DAY` 2000-01-01 epokaren aurrean desplazamenduak ematen dituzte
