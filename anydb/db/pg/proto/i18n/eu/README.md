# anydb_pg_proto

Hutsik Rustean PostgreSQL-en v3 kable-protokolorako kodek: aurrealdeko eta atzeraldeko mezuak, bidirektzionaleko SCRAM-SHA-256 elkar-egiaztapena, `anydb_base::Datum`-ekin elkartragarriak diren testu eta binario formatuak, eta errepikazio logikorako `CopyBoth` eta `pgoutput` v1–v4 kodekak.

Ez dago runtime asinkronoren mendekotasunik, ez socketen jabetzarik. Mezuak jaso diren byteak zuzenean maileguan hartzen ditu; kodeketa deitzaileak implementatutako `WireBuf`-era idazten da, zeina sare mailak zuzenean poolatutako bidalketa buferrerako idaz dezakeen eta lau byte-ko luzera tokuan bete dezakeen. Markatzea eta elkartzea sare mailak kudeatzen ditu; krate honek markako byte kopuruak eta parametro kopuruak balioztatzen ditu soilik.

Kontsulta hedatuetarako, `Parse` parametro OIDsak, `Bind` parametro balioak eta formatu kodeak zuzenean gordetzen dira tamaino arrunten artean (8 parametro, 2 formatu kode); ez da mezuka heap eskuratzea egiten zerrenda hauekengatik. Heap eskuratzea soilik abiarazten da zuzenean gordutako gaitasuna gainditzen denean.

Abiapasok v3.0-tik v3.2-ra onartzen du: `CancelRequest` eta `BackendKeyData`-rako gakoaren luzera kablean zehazkitako luzeratik parseatzen da, eta v3.2-ak 4-tik 256 byte-ko gakoak garraiatu ditzakete. `PG19_PARAMETER_STATUS` zerrendak zerbitzari batek PG 19 abiapasa amaituta txertatu behar dituen parametro estandarrak.

## Erabilerak

### Mezuak eta markak

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Abiapasoko parametroak builder-aren maileguan hartzen dira; bizi izan behar dute kodeketa amaitu arte
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query eta Sync mezu adiacente bi dira; analizatzaileak sekuentzialki ateratzen ditu byte-tarte berean
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Zenbaki oso hedatuak OID finko eta big-endian binario formatua erabiltzen dute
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

Ikus `examples/wire_round_trip.rs` adibide osoa izateko.

Deskodeatutako emaitzek sarrerako byteak maileguan dituzte, beraz, aurreko mezua askatu behar da hurrengo parse aurretik.

### Autentifikazioa

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ekoizpeneko kasuan, egiaztatzailea pg_authid-ri datorkio
  let salt = b"01233456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce finkoak gauza reproduzibleak mantentzen ditu; zerbitzariak ServerExchange::random-ra pasa ahal dute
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

Ikus `examples/scram_handshake.rs` adibide osoa izateko.

## API

### Abioa eta Aurrealdea

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-eko `secret` maileguan den zatia da, 4 eta 256 byte arteko muga luzearekin. Abio-parametroek `user`, `database`, `options` eta `application_name` atzipenak eskaintzen dituzte.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolo-bertsio zenbakiak; `SslRequest { direct }` TLS zuzeneko konektzioa adierazten du, non byte lehenengoa TLS ClientHello den.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 abio-kexka parametroak.
- `StartupParamBuilder`: `name\0value` parametro-pareak kateatzen ditu; `StartupParam`-ek bere byte-enakadorea maileguan du.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: partekaturiko `p` markatzailea modu lauan/MD5 pasahitz gisa edo SASL erantzun gisa parseatzen den aukeratzen du.

### Atzealdea

- `BeMessage`: denak `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` osoko eremuak.
- `SqlState`: SQLSTATE bost bytekoa; baldintza ohikoak konstante lotu gisa eskuragarri daude; transakzio maierako `25P04`, transakzioan inaktibo maierako `25P03`, blokeo eskuragarri ez dagoen `55P03`, saio inaktibo maierako `57P05`, transakzio hutsa `25P02`, blokeo hila `40P01` eta aktibo transakzioan ez baimenatutako eragiketa `25001` barne hartzen ditu.
- `FieldDescription`: zutabe-izena, taula OID-a, ezaugarri-zenbakia, mota OID-a, zabalera, mota-modifikatzailea eta formatua; `new_array` dimentsio bateko matritz-zutabea sortzen du, `None` itzultzen du elementu motak matritz OID-a ez duenean.

### Kodeketa eta mugak

- `WireBuf`: kodeketa-helburu interfazea; `Vec<u8>` lehenetsitako inplementazioa da; sare mailak inplementa dezake bidalketa bufer-pilakenduetarako mezuak buferrean zuzenean idazteko.
- `MAX_FRAME_LEN`: markako muga lehenetsia 64 MiB; muga hori gainditzen duen deklaraturako luzeera ukatzen da.
- `MAX_UNAUTH_FRAME_LEN`: autenticazioa amaitu arteko 16 KiB markako muga, autendikatutako konexioek bufer erabilera handitzeari ekiteko.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametro kopuruaren, emaitza zutabe kopuruaren eta matritz elementu kopuruaren goi-mugak.
- `MAX_SASL_METHOD`: autenticazio eskaera bakarrean iragarritako SASL mekanismo kopuruaren goi-muga.
- `MAX_STARTUP_PACKET_LEN`: Hasiera paketearen tamaina maximoa, PostgreSQL-en 10000 byteak berdintzen dituena.

### Mota O

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: eskalar eta array OIDen arteko maletzapen bateratua, `anydb_pg_err::OidMap` eta `SqlType` zuzenean berrerabiliz array OID taula bikoiztu bat mantentzen gabe; `typlen` finko-zabalera motak estaltzen ditu, `cstring` `-2` da, eta `vector` aldagarriko luzerakoa da.
- `DynamicOidMap`: errepikazio-urrereko `Type ('Y')` oinarritzat hartuta, editorearen OID dinakikoak ikasten ditu; OID edo motaren izenaren bidez bi norabidetako bilaketa eusten die `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` eta `vector`-rako.
- `encode_datum_text`, `encode_datum_binary`: zenbaki osoak `itoa` bidez idazten dira eta koma mugikorrak `zmij` bidez, zuzenean irteera-buferrera.
- `encode_datum_typed`: zutabe-motaren arabera bereizten du testu aurrezpena eta bitario `is_cidr` bandera `inet` eta `cidr` artean; `timestamptz` testuari `+00` desplazamendua gehitzen dio.
- `DecodeBuf`: testu eta bitario deskodetzea; testu eta byte kateak sarrera-tik mailegatzen dira, eta `numeric`, iheskita dagoen `bytea`, `vector` eta bitario `varbit` barruko buferra-tik mailegatzen dira.
- `bool`, zenbaki oso guztien zabalera, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` eta `numeric` estaltzen ditu.
- `pg_lsn` `Uint8`-ra deskodetzen da eta `varbit` testua `Text`-ra deskodetzen da; batak ere ez du berezko bertsiorik `Datum`-en.
- `timestamp`-rako `infinity` eta multidimentsioko matrizeak `Datum`-ek adieraz dezakeen tartea gainditzen dute; `Unsupported` akatsa itzultzen da.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: unidimentsioko matrizientzako testu eta bitario formatuak, elementu bakoitza bere deklaraturiko motaren arabera koderatuz.
- `encode_record_binary`, `decode_record_binary`: konposatu anonimo `record` baten (OID 2249) bitario eremu-sekuentzia; eremu kargaak mota bakoitzaren arabera bezala gordetzen dira, eta `text[]` bezalako matrizeak itsatsita egon daitezke.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` matrizientzako (OID 2287) bitario joan-etorri; matrizearen goiburua eta elementu bakoitzaren luzeera tamaina finkoko egitura baten bidez modu uniformean analizatzen dira.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` tamaina finkoko egiturak, big-endian `I32`/`U32` erabiliz; matrizeen eta konposatu-erregistroen aurrezpenak ez dira aurreik byte desplazamenduz eskuz mozten.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` eta `unknown`-rentzako OID konstante estandarrak; `unknown` parametroak testu gisa lotzen dira testu eta bitario formatuetan.

### SCRAM eta MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` deskribatu, sortu eta emititu.
- Bezeroak eta zerbitzariak, bien kasuan, SASLprep (RFC 4013) aplikatzen diote pasahitzari PBKDF2 aurretik; normalizazioa ez badago posible, iruzin byteetara itzultzen dira, PostgreSQL-ekin bat.
- `ServerExchange`: hiru urratseko zerbitzari-aldeko eskutuketa; `client_first`-ek `server-first-message` itzultzen du, eta `client_final`-ek froga egiaztatzen du eta `server-final-message` itzultzen du.
- `ClientExchange`: bezero-aldeko eskutuketa; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL historikoko `md5(md5(password || user) || salt)` erantzuna sortzen du.

### `# Errepikazio logikoa`

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), eta `HotStandbyFeedback` (`'h'`) `CopyBoth` fluxuan; kodifikazioak kanpoko `CopyData` markatzailea ezabatzen du, eta `parse`-k, halaber, karga onartzen du.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, gainera v2 transakzio-fluxuak, v3 `BeginPrepare ('b')`/bi-fazikoa, eta v4 hedatutako `StreamAbort`; `Prepare` eta `StreamPrepare` egitura bera partekatzen dute, biak `flag`-ekin hasten dira. v2-tik aurrera, transakzio-fluxuek `xid` jartzen dute `Message`/`Type`/`Relation` markatzaile-eremutik gero, eta `parse_in_stream` eskaintzen da.
- `PgOutputVersion`: `V1`-tik `V4`-ra; `StreamAbort`-k v2/v3-an `xid` eta `subxid` baino ez du eraman, v4-k `abort_lsn` eta `abort_time` gehitzen ditu; kodifikazioak eta deskodifikazioak egitura zehatzki hautatzen dute bertsioz bertsio.
- `TupleData`, `TupleValue`, `OldTuple`: marra-byteen kop
- `PgLsn`: `X/YYYYYYYY`-ren erakusketa eta analisie hexadesinalak; `PG_EPOCH_UNIX_MICRO`-k eta `PG_EPOCH_UNIX_DAY`-k 2000-01-01 epochetik tarteak ematen dituzte.
