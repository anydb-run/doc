# anydb_pg_proto

Čisti Rustov enkoder i dekoder za liniji protokol PostgreSQLa v3: poruke prednjeg i stražnjeg dijela, dvosmjerno rukovanje SCRAM-SHA-256, tekstualni i binarni formati za spajanje s `anydb_base::Datum`, te enkodiranje i dekodiranje `CopyBoth` i `pgoutput` v1–v4 potrebni za logičku replikaciju.

Ne ovisi o asinkronom runtimeu i ne drži socket. Poruke izravno posuđuju primljene bajtove; kodiranje se upisuje u `WireBuf` koji implementira pozivatelj, a mrežni sloj može izravno pisati u grupirane blokove za slanje i na licu mjesta dopuniti četverobajtnu duljinu. Fragmentaciju i spajanje poruka zadržava mrežni sloj; ovaj crate provjerava samo broj bajtova u pojedinom okviru i broj parametara.

OID-ovi parametara `Parse` u proširenim upitima te vrijednosti i formatni kodovi parametara `Bind` pohranjuju se izravno inline u uobičajenim opsezima (8 parametara i 2 formatna koda); za svaku poruku se za te popise ne dodjeljuje zasebna memorija na hrpi. Na hrpu se prelazi tek kada se prekorači inline kapacitet.

U fazi pokretanja podržane su verzije od v3.0 do v3.2: duljina ključeva u `CancelRequest` i `BackendKeyData` parsira se prema duljini na mreži, a v3.2 može nositi ključeve od 4 do 256 bajtova. `PG19_PARAMETER_STATUS` navodi standardne parametre koje treba poslati nakon dovršetka pokretanja PG-a 19.

## Upotreba

### Poruke i okviri

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametri pokretanja posuđuju se iz buildera i moraju ostati na snazi dok kodiranje nije dovršeno
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Upit i Sync dvije su susjedne poruke; parser ih redom izdvaja iz istog dijela bajtova
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Prošireni cijeli brojevi koriste fiksni OID i big-endian binarni format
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

Potpuni primjer pogledajte u `examples/wire_round_trip.rs`.

Rezultat dekodiranja posuđuje ulazne bajtove, pa prethodnu poruku treba odbačiti prije sljedećeg parsiranja.

### Autentikacija

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // U stvarnom okruženju verifier dolazi iz pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksni nonce olakšava reproducibilnost; poslužitelj može umjesto njega upotrijebiti ServerExchange::random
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

Potpuni primjer pogledajte u `examples/scram_handshake.rs`.

## Sučelja

### Pokretanje i prednji dio

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` u `CancelRequest` posuđeni je rez s ograničenjem duljine od 4 do 256 bajtova. Parametri pokretanja nude pristupnike `user`, `database`, `options` i `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: brojevi verzije protokola; `SslRequest { direct }` označava izravnu TLS vezu čiji je prvi bajt odmah TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri za pregovaranje pri pokretanju PG-a 19.
- `StartupParamBuilder`: spaja parove parametara u obliku `name\0value`; `StartupParam` posuđuje iteraciju nad njegovim bajtovima.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: određuje hoće li se zajednička oznaka `p` parsirati kao lozinka u otvorenom tekstu/MD5 ili kao SASL odgovor.

### Stražnji dio

- `BeMessage`: svi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: potpuna polja `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: petobajtni SQLSTATE; često korišteni uvjeti dostupni su putem povezanih konstanti: istek transakcije `25P04`, istek neaktivne transakcije `25P03`, nedostupnost zaključavanja `55P03`, istek neaktivne sesije `57P05`, neuspjela transakcija `25P02`, mrtvo zaključavanje `40P01` te onemogućene operacije unutar aktivne transakcije `25001`.
- `FieldDescription`: naziv stupca, OID tablice, broj atributa, OID tipa, širina, modifikator tipa i format; `new_array` generira stupac s jednodimenzionalnim nizom, a ako tip elementa nema OID niza, vraća `None`.

### Kodiranje i ograničenja

- `WireBuf`: sučelje za cilj kodiranja; `Vec<u8>` zadana je implementacija. Mrežni sloj može ga implementirati za grupirane blokove za slanje te izravno upisati poruke u te blokove.
- `MAX_FRAME_LEN`: zadani gornji prag za pojedinačni okvir iznosi 64 MiB; okviri čija je deklarirana duljina veća od praga odbijaju se.
- `MAX_UNAUTH_FRAME_LEN`: gornji prag za pojedinačni okvir prije dovršetka autentikacije iznosi 16 KiB, čime se sprječava povećavanje međuspremnika kod neautentificiranih veza.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: gornji pragovi za broj parametara, stupaca rezultata i elemenata niza.
- `MAX_SASL_METHOD`: gornji prag za broj SASL mehanizama navedenih u jednom zahtjevu za autentikaciju.
- `MAX_STARTUP_PACKET_LEN`: gornja granica paketa za pokretanje, usklađena s PostgreSQLovih 10000 bajtova.

### OID-ovi tipova i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ujednačeno preslikavanje skalarnih i nizovnih OID-ova; izravno ponovna uporaba `anydb_pg_err::OidMap` i `SqlType` bez održavanja duplikirane tablice nizovnih OID-ova; `typlen` nadjačava tipove fiksne širine, `cstring` ima vrijednost `-2`, a `vector` je promjenjive duljine.
- `DynamicOidMap`: uči dinamičke OID-ove izdavača na temelju `Type ('Y')` u toku kopiranja te omogućuje dvosmjerno pretraživanje po OID-u ili nazivu tipa za `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` i `vector`.
- `encode_datum_text`, `encode_datum_binary`: cijeli brojevi izravno se upisuju u izlazni međuspremnik pomoću `itoa`, a pomični zarez pomoću `zmij`.
- `encode_datum_typed`: prema tipu stupca razlikuje tekstualne prefikse za `inet` i `cidr` te binarni zastavnik `is_cidr`; tekstu `timestamptz` dodaje se pomak `+00`.
- `DecodeBuf`: dekodiranje teksta i binarnih podataka; tekst i nizovi bajtova koriste ulaz, dok `numeric`, ekscapirani `bytea`, `vector` i binarni `varbit` koriste interni međuspremnik.
- Obuhvaća `bool`, sve širine cijelih brojeva, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` i `numeric`.
- `pg_lsn` se dekodira kao `Uint8`, a tekstualni `varbit` kao `Text`; nijedan od njih nema zasebnu varijantu u `Datum`.
- `infinity` tipa `timestamp` i višedimenzionalni nizovi nisu obuhvaćeni izražajnim rasponom `Datum`, pa se vraća pogreška `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekstualni i binarni formati jednodimenzionalnih nizova, pri čemu se svaki element kodira prema deklariranom tipu.
- `encode_record_binary`, `decode_record_binary`: binarni slijed polja anonimnog složenog tipa `record` (OID 2249); podaci polja ostaju netaknuti prema vlastitim tipovima, a moguće je ugnijezditi nizove poput `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: binarna enkodacija i dekodiranje niza `_record` (OID 2287); zaglavlje niza i duljina svakog elementa razlažu se pomoću strukture fiksne duljine.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` strukture fiksne duljine koje koriste big-endian `I32`/`U32`; prefiksi nizova i složenih zapisa više se ne izdvajaju ručno proračunavanjem pomaka bajtova.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardne konstante OID-a za `record`, `_record` i `unknown`; parametar `unknown` u tekstualnom i binarnom formatu veže se kao tekst.

### SCRAM i MD5

- `ServerSecret`: razlaže, generira i ispisuje `SCRAM-SHA-256$<broj iteracija>:<sol>$<StoredKey>:<ServerKey>`.
- Klijent i poslužitelj primjenjuju SASLprep (RFC 4013) na lozinku prije PBKDF2; ako normalizacija nije moguća, vraćaju se izvorni bajtovi, u skladu s PostgreSQLom.
- `ServerExchange`: trokorakni rukostisak poslužitelja; `client_first` vraća `server-first-message`, a `client_final` provjerava dokaz i vraća `server-final-message`.
- `ClientExchange`: rukostisak klijenta; `first`, `final_message` i `verify_server_final`.
- `md5_password`: generira stariji PostgreSQLov odgovor `md5(md5(password || user) || salt)`.

### Logička replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`) u toku `CopyBoth`; pri enkodiranju ne uključuje vanjsku oznaku `CopyData`, a `parse` također prima samo njegovo korisno opterećenje.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kao i v2 strujne transakcije, v3 `BeginPrepare ('b')`/dvofazno pripremanje i v4 proširenje `StreamAbort`; `Prepare` i `StreamPrepare` imaju isti raspored, a oba počinju poljem `flag`. Od v2 strujna transakcija slijedi odmah nakon bajtova oznaka `Message`/`Type`/`Relation` i pruža `parse_in_stream`.
- `PgOutputVersion`: od `V1` do `V4`; `StreamAbort` u v2/v3 sadrži samo `xid` i `subxid`, dok v4 dodaje `abort_lsn` i `abort_time`; enkodacija i dekodacija strogo odabiru raspored prema verziji.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` – četiri vrste vrijednosti stupaca, nultokopijsko posuđivanje bajtova okvira.
- `PgLsn`: `X/YYYYYYYY` – prikaz i analiza u heksadecimalnom obliku; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` – pomak epoke 2000-01-01.
