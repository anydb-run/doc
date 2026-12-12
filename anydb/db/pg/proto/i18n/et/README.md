# anydb_pg_proto

PostgreSQL v3 protokolli puhas Rust kodeerija-dekodeerija: kliendi- ja serveripooled, SCRAM-SHA-256 kahepoolne käepuristus, `anydb_base::Datum`-iga ühilduv teksti- ja binaarformaadid ning loogiliseks kopeerimiseks vajalikud `CopyBoth` ja `pgoutput` v1–v4 kodeerijad-dekodeerijad.

Ei sõltu asünkroonsest käituskeskkonnast ega hoia soketti. Sõnumid laenavad otse vastu võetud baitide; kodeerimisel kirjutatakse kutseja rakendatud `WireBuf`-i, võrgukiht võib neid otse puhverdatud saatmisplokkidesse kirjutada ja täita tagasi neljabaitise pikkuse. Fragmenteerimise ja pakettide liitmise eest vastutab võrgukiht; see crate kontrollib ainult ühe raami baite arvu ja parameetrite arvu.

Laiendatud päringute `Parse` parameetrite OID-id, `Bind` parameetrite väärtused ja vormaadikoodid salvestatakse tavaliste suuruste korral otse sisemises püsipuhvris (8 parameetrit, 2 vormaadikoodi); iga sõnum ei eralda nende loenditele eraldi mäluheapi. Alles sisemise mahutavuse ületamisel tagastatakse heapile.

Käivitamisetapp toetab v3.0 kuni v3.2: `CancelRequest` ja `BackendKeyData` võtme pikkus analüüsitakse kaabli pikkuse järgi; v3.2 võib kanda 4 kuni 256 baiti pikkust võtit. `PG19_PARAMETER_STATUS` annab standardparameetrid, mis tuleks pärast PG 19 käivitamise lõpetamist tagasi saata.

## Kasutamine

### Sõnumid ja raamid

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Käivitusparameetrid laenavad builderi; need peavad jääma ellu enne kodeerimise lõpetamist
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Päring ja Sync on kaks naabersõnumit; analüüsija võtab need järjest samast baitide lõigust
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Laiendatud täisarvud kasutavad fikseeritud OID-d ja suurotsu binaarformaati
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

Täielik näide asub failis `examples/wire_round_trip.rs`.

Dekodeerimise tulemused laenavad sisendbaitide, mistõttu tuleb eelmine sõnum enne järgmist analüüsi ära visata.

### Autentimine

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Tegelikus deployment's on verifier pärit `pg_authid`-st
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fikseeritud nonce hõlbustab korduvust; serverpoolne osa võib kasutada `ServerExchange::random`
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

Täielik näide asub failis `examples/scram_handshake.rs`.

## Liidesed

### Käivitamine ja klient

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-i `secret` on laenatud lõik, mille pikkus on piiratud 4–256 baidiga. Käivitusparameetrid pakuvad juurdepääsu parameetritele `user`, `database`, `options` ja `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolli versiooninumbrid; `SslRequest { direct }` märgib, et esimene bait on juba TLS ClientHello, s.t. otse TLS-ühendus.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 käivitamise läbirääkimiste parameetrid.
- `StartupParamBuilder`: ühendab parameetripaarid kujul `name\0value`; `StartupParam` laenab nende baitide iteratsiooni.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: määrab, kas jagatud `p`-märgi analüüsitakse kui tava/MD5-parooli või SASL-vastust.

### Server

- `BeMessage`: kõik `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: täielikud väljad `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: viiebaitine SQLSTATE; levinud tingimused on esitatud seotud konstantidena: tehingu aegumine `25P04`, tühja tehingu aegumine `25P03`, lukustuse kättesaamatus `55P03`, tühja sessiooni aegumine `57P05`, ebaõnnestunud tehing `25P02`, surnud lukk `40P01` ja keelatud toiming aktiivses tehingus `25001`.
- `FieldDescription`: veeru nimi, tabeli OID, atribuudi number, tüübi OID, laius, tüübi modifikaator ja vormaat; `new_array` loob ühemõõtmelise massiivveeru, tagastades `None`, kui elementide tüübil puudub massiivi OID.

### Kodeerimine ja piirangud

- `WireBuf`: kodeerimise sihtliides; `Vec<u8>` on vaikimisi rakendus. Võrgukiht võib seda rakendada puhverdatud saatmisplokkide jaoks, et kirjutada sõnumid otse saatmisplokkidesse.
- `MAX_FRAME_LEN`: vaikimisi ühe raami ülempiir on 64 MiB; sellest suuremat pikkust lükatakse tagasi.
- `MAX_UNAUTH_FRAME_LEN`: enne autentimise lõpetamist kehtiv ühe raami ülempiir on 16 KiB, et vältida ebaautentitud ühenduste puhvri suurendamist.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parameetrite, tulemveergude ja massiivielementide arvupiirangud.
- `MAX_SASL_METHOD`: ühe autentimispäringu korral teatatavate SASL-mehhanismide maksimaalne arv.
- `MAX_STARTUP_PACKET_LEN`: käivituspaketi maksimaalne suurus, vastavalt PostgreSQLi 10000 baitile.

### Tüüpide OID ja Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalaar- ja massiivi-OID-ide ühtne kaardistamine, kasutades otse `anydb_pg_err::OidMap`-i ja `SqlType`-i ilma korduvat massiivi-OID-ide tablit üles hoidmata; `typlen` asendab fikseeritud laiusega tüüpe, `cstring` on `-2` ja `vector` on muutliku pikkusega.
- `DynamicOidMap`: õpib replikatsioonivoos esinevatest `Type ('Y')`-st väljastaja dünaamilisi OID-sid ning võimaldab OID või tüübinime järgi kahesuunalist päringut väärtuste `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ja `vector` kohta.
- `encode_datum_text`, `encode_datum_binary`: täisarvud kirjutatakse otse väljundpuhvrisse `itoa` abil, ujukomakohad aga `zmij` abil.
- `encode_datum_typed`: eristab veerusisese tüübi põhjal `inet`-i ja `cidr`-i tekstiprefikseid ning binaarset `is_cidr`-i märki; `timestamptz`-i teksti juurde lisatakse nihke `+00`.
- `DecodeBuf`: teksti- ja binaardekodeerimine; teksti ja baitide jada puhul laenutatakse sisendit, `numeric`, escape'itud `bytea`, `vector` ja binaarne `varbit` puhul aga sisemist puhvrit.
- Üle kirjutab `bool`-i, kõik täisarvulaiused, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ja
- `pg_lsn` dekodeeritakse kui `Uint8`, `varbit` tekstidekodeerimine annab `Text`, mõlemal puudub `Datum`-is eraldi variant.
- `timestamp`i `infinity` ja mitmemõõtmelised massiivid jäävad `Datum`i esituse ulatusest välja, tagastatakse `Unsupported` viga.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ühemõõtmeliste massiivide tekst- ja binärvorm, elementi kaupa kodeerimine deklaritud tüübi järgi.
- `encode_record_binary`, `decode_record_binary`: anonüümse liitstruktuuri `record` (OID 2249) binaarsed väljajärjestused; väljade kasutlik koormus säilitatakse igaühe vastava tüübi kohaselt ning võimalik on pesastada näiteks `text[]` massiive.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` massiivi (OID 2287) binaarne ringkäik; massiivi päis ja iga elemendi pikkus analüüsitakse ühtlaselt fikse pikkusega struktuuriga.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fikse pikkusega struktuurid, mis kasutavad suurotsalist `I32`/`U32`; massiivide ja liitstruktuuride eesliiteid ei lõigata enam käsitsi baitide nihe põhjal.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ja `unknown` standard OID-d; `unknown` parameeter sidutakse nii teksti- kui ka binaarformaadis tekstina.

### SCRAM ja MD5

- `ServerSecret`: `SCRAM-SHA-256$<iteratsioonide_arv>:<sool>$<StoredKey>:<ServerKey>` vormingu analüüsimine, genereerimine ja väljund.
- Klient ja server rakendavad enne PBKDF2 paroolile SASLprep'i (RFC 4013); normaliseerimise võimatuse korral kasutatakse algupäraseid baidid, sarnaselt PostgreSQL'ile.
- `ServerExchange`: serveri poolne kolmeastmeline käepigistus; `client_first` tagastab `server-first-message`, `client_final` kontrollib tõendit ja tagastab `server-final-message`.
- `ClientExchange`: kliendi käepigistus; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL' vanemaealise `md5(md5(password || user) || salt)` vastuse genereerimine.

### Loogiline kopeerimine

- `ReplMsg`: `CopyBoth` voos esinevad `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ja `HotStandbyFeedback` (`'h'`); kodeerimisel välise `CopyData` märgist ei kasutata ning `parse` võtab samuti vastu selle kasuliku koormuse.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` ning v2 voogedastatavad transaktsioonid, v3 `BeginPrepare ('b')`/kaheastmeline kinnitamine ja v4 laiendatud `StreamAbort`; `Prepare` ja `StreamPrepare` on sama paigutusega ning mõlemad algavad `flag`-iga. Alates v2 järgneb voogedastatava transaktsiooni `xid` kohe pärast `Message`/`Type`/`Relation` märgibaiti ning on saadaval ka `parse_in_stream`.
- `PgOutputVersion`: `V1` kuni `V4`; v2/v3 puhul sisaldab `StreamAbort` ainult `xid` ja `subxid`, v4 lisab `abort_lsn` ja `abort_time`; kodeerimine ja dekodeerimine valivad paigutuse rangelt versiooni järgi.
- `TupleData`, `TupleValue`, `OldTuple`: neli veerguväärtuse tüüpi `'n'`, `'u'`, `'t'`, `'b'` – nullkopeerimisel raamibaitide laenamine.
- `PgLsn`: `X/YYYYYYYY` kuuekümnendsüsteemis kuvamine ja parsimine; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` annavad 2000-01-01 ajastu nihke.
