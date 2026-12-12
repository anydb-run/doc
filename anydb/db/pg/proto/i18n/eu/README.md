# anydb_pg_proto

PostgreSQL v3 wire-protocolaren Rust hutsezko kodetza-deskodetzailea: aurrealdeko eta atzealdeko mezuek, SCRAM-SHA-256 eskuko esku-hartze bikoitza, `anydb_base::Datum`-rekin lotutako testu- eta binario-formatuak, eta kopia logikorako behar diren `CopyBoth` eta `pgoutput` v1–v4 kodetza-deskodetzeak.

Ez du exekuzio-egonaldia asinkronorik behar, ez du soketarik gordetzen. Mezuak jasotako byteak zuzenean mailegura hartzen dituzte; kodetzean, deitzaileak inplementatutako `WireBuf`-ra idazten da, eta sare-geruzak zuzenean idaz ditzake bidalketa-bloke poolatuetan, bertan lau byteko luzera berrezarrita. Fragmentazioa eta paketeen itsaspena sare-geruzak kudeatzen du; crate honek markako byte kopurua eta parametro kopurua baino ez ditu egiaztatzen.

Kontsulta hedatuetako `Parse` parametroen OIDak, `Bind` parametroen balioak eta formatu-kodeak zuzenean barruan gordetzen dira tamainarrunteko neurrietan (8 parametro, 2 formatu-kode); mezu bakoitzak ez du metaketa-memoria bereizirik esleitzen zerrenda horietarako, eta barruko gaitasuna gainditzean soilik metaketa-memorian oinarritzen da.

Abiarazte-faseak v3.0-tik v3.2ra bitarteko bertsioak onartzen ditu: `CancelRequest` eta `BackendKeyData`-ren giltza-luzerak lineako luzeraren arabera deskodetzen dira; v3.2k 4tik 256 byte arteko giltzak daramatzake. `PG19_PARAMETER_STATUS`-ek PG 19 abiaraztea amaitu ondoren bidali beharreko parametro estandarrak ematen ditu.

## Erabilera

### Mezuak eta markak

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Abiarazte-parametro
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query eta Sync mezu adosmenak dira; analisatzaileak byte-tarte berean daudenak, ordena jarraian irabiltzen ditu
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Zenbaki osoko hedapenek OID finkoa eta big-endian binario-forma erabiltzen dute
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

Adibide osorako, ikusi `examples/wire_round_trip.rs`.

Deskodetze-emaitzak sarrerako byte-ak mailegunetan ditu; beraz, aurreko mezua hurrengo analisia abian utzi aurretik kendu behar da.

### Autentifikazioa

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Benetako instalazioetan, verificatzailea pg_authid-tik dator
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce finkoak errepikapena errazten du; zerbitzariak ServerExchange::random erabil dezake ordez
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

Adibide osorako, ikusi `examples/scram_handshake.rs`.

## Interfazeak

### Abiaraztea eta aurrealdea

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-ren `secret` eremuak slice mailegunez doa, 4 eta 256 byte arteko murrizketarekin. Abiarazte-parametroek `user`, `database`, `options` eta `application_name` sarbide-herramentzak eskaintzen dituzte.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolo-bertsio-zenbakiak; `SslRequest { direct }`-k lehen bytea zuzenean TLS ClientHello den TLS zuzeneko konexioa markatzen du.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 abiarazte-negoziazio-parametroak.
- `StartupParamBuilder`: `name\0value` parametro-pareak elkartzen ditu; `StartupParam`-ek bere byte-ak mailegunetan ditu iteratzea egiteko.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: partekatutako `p` markagailuaren arabera, testu argiko/MD5 pasahitzaren ala SASL erantzunaren deskodetzea aukeratzen du.

### Atzealdea

- `BeMessage`: `Authentication*` guztiak, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` eremu guztiak ditu.
- `SqlState`: bost byteko SQLSTATE bat da; ohiko baldintzak konstante erlazionatuetan ematen dira; transakzio-muga `25P04`, transakzio inaktiboaren muga `25P03`, blokeoa erabilgarri gabe `55P03`, saio inaktiboaren muga `57P05`, transakzio hutsa `25P02`, hilda-egoera `40P01` eta transakzio aktiboan eragiketak desgaituta `25001` barne hartzen ditu.
- `FieldDescription`: zutabe-izena, taularen OID, atributu-zenbakia, motaren OID, zabalera, motaren modifikatzailea eta formatua; `new_array`-k dimentsio bakarreko array-zutabea sortzen du, eta elementu-motak array-OID ez badu, `None` itzultzen du.

### Kodetzea eta mugak

- `WireBuf`: kodetze-helburuaren interfazea da; `Vec<u8>` inplementazio lehenetsia da; sare-geruzak pool-eko bidalketa-blokeetarako inplementa dezake, mezuak zuzenean bidalketa-blokeetara idazteko.
- `MAX_FRAME_LEN`: frame bakoitzaren lehenetsitako muga 64 MiB da; adierazitako luzera mugatik gaindikoen mezuak baztertzen da.
- `MAX_UNAUTH_FRAME_LEN`: autentifikazioa amaitu aurretako frame bakoitzaren muga 16 KiB da, autentifikatu gabeko konexioek bufer-ehundura ez handitzeko.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametroen, emaitza-zutaben eta array-elementuen zenbaki-mugak.
- `MAX_SASL_METHOD`: autentifikazio-eskaera bakar batean adieraz daitezkeen SASL mekanismoen kopuru-muga.
- `MAX_STARTUP_PACKET_LEN`: hasieratzeko paketearen gehieneko luzera, PostgreSQL-eko 10000 byteekin bat datorrena.

### Moten OIDak eta Datumak

- `array_oid`, `element_oid`, `is_array_oid` eta `type_len`: eskalarren eta arrayen OIDen mapaketa bateratua; zuzenean berrerabiltzen ditu `anydb_pg_err::OidMap` eta `SqlType`, ez du arrayen OIDen taula bikoitzik mantentzen; `typlen`-ek zabalera finkoko motak gainidazten ditu, `cstring`-ek `-2` balioa du eta `vector`-ek, berriz, luzera aldakorra.
- `DynamicOidMap`: kopiatze-fluxuko `Type ('Y')` bidez argitaratzailearen OID dinamikoak ikasten ditu, eta OIDaren edo motaren izenaren arabera bi noranzkoetan bilatzen ditu `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` eta `vector`.
- `encode_datum_text` eta `encode_datum_binary`: zenbaki osoak `itoa` bidez eta zenbaki flotagarriak `zmij` bidez zuzenean irteera-buferra idazten dira.
- `encode_datum_typed`: zutabeko motaren arabera bereizten ditu `inet` eta `cidr` moten testu-prefixuak eta binario `is_cidr` bandera; `timestamptz` testuari `+00` desplazamendua gehitzen zaio.
- `DecodeBuf`: testuaren eta binarioaren deskodetzea; testuak eta byte-kateek sarrera mailegatu egiten dute, `numeric`, ihes-seinalezko `bytea`, `vector` eta binario `varbit`-ek, berriz, barne-buferra mailegatu egiten dute.
- `bool`, zenbaki osoen guztizko zabalera, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` eta `numeric` estaltzen ditu.
- `pg_lsn` `Uint8` gisa deskodetzen da, `varbit` testua `Text` gisa; bietan ez dago bariantza independentea `Datum`-en.
- `timestamp`-en `infinity` eta anitz-dimentsioko arrayak ez daude `Datum`-ren adierazpen-eremuan; `Unsupported` errore bat itzultzen da.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: unidimentsioko arrayen testu- eta binario-formatuak; elementu bakoitza deklaraturiko motaren arabera kodetzen da.
- `encode_record_binary`, `decode_record_binary`: izen gabeko `record` konposatuaren (OID 2249) binario-zelai-sekuentzia; zelai-kargak mota bakoitzaren araberako jatorrizko formatan mantentzen dira, eta `text[]` bezalako arrayak sar daitezke.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` arrayaren (OID 2287) binario-joan-etorria; arrayaren burua eta elementu bakoitzaren luzera luzera finkoko egiturek deskodetzen dituzte.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` luzera finkoko egiturak, big-endi `I32`/`U32` erabiliz; arrayen eta erregistro konposatuen prefixoak ez dira orain eskuarki byte-desplazamenduen arabera zatitzen.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` eta `unknown` moten OID konstante estandarrak; `unknown` parametroa testu- eta binario-formatu bietan testu gisa lotzen da.

### SCRAM eta MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterazio-kopurua>:<gatzua>$<StoredKey>:<ServerKey>` deskodetzea, sortzea eta ateratzea.
- Bezeroak eta zerbitzariak SASLprep (RFC 4013) aplikatzen diote pasahitzari PBKDF2 aurretik; normalizatu ezin denean, jatorrizko byteetara itzultzen da, PostgreSQL-rekin bat etorriz.
- `ServerExchange`: zerbitzariaren hiru-urratsoko eskukada; `client_first`-ek `server-first-message` itzultzen du, eta `client_final`-ek frogapena egiaztatu ondoren `server-final-message` itzultzen du.
- `ClientExchange`: bezeroaren eskukada; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQLren zaharreko `md5(md5(password || user) || salt)` erantzuna sortzen du.

### Kopiatze logikoa

- `ReplMsg`: `CopyBoth` fluxuan `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) eta `HotStandbyFeedback` (`'h'`); kodetzean ez du kanpoko `CopyData` etiketarik, eta `parse`-k karga bera jasotzen du.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, bai eta v2ko fluxuko transakzioak, v3ko `BeginPrepare ('b')`/bi-etapakoa eta v4ko hedatutako `StreamAbort` ere; `Prepare` eta `StreamPrepare` formatu bera dute, eta biak `flag`-ekin hasten dira. v2-tik aurrera, fluxuko transakzioek `Message`/`Type`/`Relation` etiketen byteen ondoren `xid` daramate, eta `parse_in_stream` eskaintzen da.
- `PgOutputVersion`: `V1`-tik `V4`-ra; `StreamAbort`-ek v2/v3-n `xid` eta `subxid` besterik ez ditu, eta v4-n `abort_lsn` eta `abort_time` gehitzen dira; kodetzea eta deskodetzeak bertsioaren arabera aukeratutako formatuari zorrotz jarraitzen diote.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` lau zutabe-balio motek zero-kopia bidez frame byteak mailekatzen dituzte.
- `PgLsn`: `X/YYYYYYYY` hamarrebasen erakusketa eta analisia; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY`-k 2000-01-01eko garaiko desplazamenduak ematen dituzte.
