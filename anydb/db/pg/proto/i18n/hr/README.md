# anydb_pg_proto

PostgreSQL v3 linijski protokolni enkoder i dekodir implementiran isključivo u Rustu: podržava poruke klijenta i poslužitelja, dvosmjerni SCRAM-SHA-256 rukostisk, tekstualne i binarne formate za suradnju s `anydb_base::Datum` te enkodere i dekodere `CopyBoth` i `pgoutput` v1–v4 za logičku replikaciju.

Bez ovisnosti o asinkronom runtime okruženju; ne preuzima vlasništvo nad soketom. Poruke izravno posuđuju primljene bajtove; enkodiranje se zapisuje u `WireBuf` koji implementira pozivatelj, pa mrežni sloj može izravno upisati u grupirani predmemorijski spremnik za slanje i na licu mjesta popuniti polje duljine od četiri bajta. Formiranje okvira i spajanje obavlja mrežni sloj; ovaj crate provjerava samo broj bajtova i broj parametara po okviru.

Za proširene upite OID-ovi parametara iz `Parse`, vrijednosti parametara iz `Bind` i kodovi formata pohranjuju se inline unutar uobičajenih granica (8 parametara, 2 koda formata); za te se liste ne izvršava dodjela hrpe po poruci. Dodjela hrpe pokreće se tek kada se prekorači inline kapacitet.

Faza pokretanja podržava v3.0 do v3.2: duljina ključa u `CancelRequest` i `BackendKeyData` određuje se iz prenesene duljine, a v3.2 podržava ključeve duljine od 4 do 256 bajtova. `PG19_PARAMETER_STATUS` navodi standardne parametre koje poslužitelj treba prijaviti nakon dovršetka pokretanja PG 19.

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
  // Parametri pokretanja posuđeni su iz buildera; moraju ostati valjani dok se enkodiranje ne dovrši
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync dvije su susjedne poruke; parser ih redom izdvaja iz istog presjeka bajtova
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

Za cjelovit primjer pogledajte `examples/wire_round_trip.rs`.

Rezultati dekodiranja posuđuju se iz ulaznih bajtova, pa se prethodna poruka mora odbaciti prije sljedećeg parsiranja.

### Autentifikacija

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // U produkcijskom okruženju provjeravač potječe iz pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksni nonce jamči reproducibilnost; poslužitelj može prijeći na ServerExchange::random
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

Za cjelovit primjer pogledajte `examples/scram_handshake.rs`.

## API

### Pokretanje i prednji dio

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` u `CancelRequest` posuđeni je presjek, ograničen na duljinu od 4 do 256 bajtova. Parametri pokretanja izlažu pristupnike `user`, `database`, `options` i `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: brojevi verzija protokola; `SslRequest { direct }` označava izravnu TLS vezu, čiji je prvi bajt TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri pregovaranja o pokretanju u PG 19.
- `StartupParamBuilder`: spaja parove parametara `name\0value`; `StartupParam` posuđuje iterator bajtova.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: određuje hoće li se zajednička oznaka `p` tumačiti kao lozinka u čistom tekstu/MD5 ili kao SASL odgovor.

### Stražnji dio

- `BeMessage`: obuhvaća sve `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` i `CopyFail`.
- `ErrorResponse`: sva polja `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: petobajtni SQLSTATE; uobičajeni uvjeti dostupni su kao povezane konstante; uključuje istek vremena za transakciju `25P04`, istek vremena neaktivne transakcije `25P03`, nedostupnost zaključavanja `55P03`, istek vremena neaktivne sesije `57P05`, neuspjeh transakcije `25P02`, mrtvo zaključavanje `40P01` te operacije zabranjene u okviru aktivne transakcije `25001`.
- `FieldDescription`: naziv stupca, OID tablice, broj atributa, OID tipa, širina, modifikator tipa i format; `new_array` stvara stupac jednodimenzionalnog niza i vraća `None` kada tip elemenata nema OID niza.

### Kodiranje i ograničenja

- `WireBuf`: sučelje za enkodiranje; `Vec<u8>` zadana je implementacija; mrežni sloj može implementirati ovo sučelje za grupirani predmemorijski spremnik za slanje i izravno upisati poruke u spremnik.
- `MAX_FRAME_LEN`: zadani gornji prag po okviru iznosi 64 MiB; okviri s navedenom duljinom iznad praga odbijaju se.
- `MAX_UNAUTH_FRAME_LEN`: gornji prag po okviru prije dovršetka provjere autentičnosti iznosi 16 KiB, čime se sprječava preraštravanje predmemorijskih spremnika kod neprovjerenih veza.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: gornji pragovi za broj parametara, broj stupaca rezultata i broj elemenata niza.
- `MAX_SASL_METHOD`: gornji prag za broj SASL mehanizama prijavljenih u jednom zahtjevu za provjeru autentičnosti.
- `MAX_STARTUP_PACKET_LEN`: najveća veličina pokretnog paketa, usklađena s PostgreSQLovih 10000 bajtova.

### OID-ovi tipova i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ujednačeno preslikavanje između OID-ova skalarne vrijednosti i niza, koje izravno ponovno koristi `anydb_pg_err::OidMap` i `SqlType` bez održavanja duplikirane tablice OID-ova nizova; `typlen` pokriva tipove fiksne duljine, `cstring` ima vrijednost `-2`, a `vector` označava tipove promjenjive duljine.
- `DynamicOidMap`: Na temelju `Type ('Y')` u toku kopiranja uči dinamičke OID-ove od izdavača; podržava dvosmjerno pretraživanje po OID-u ili nazivu tipa za `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` i `vector`.
- `encode_datum_text`, `encode_datum_binary`: Cijeli brojevi izravno se zapisuju u izlazni međuspremnik pomoću `itoa`, a pomični brojevi pomoću `zmij`.
- `encode_datum_typed`: Ovisno o tipu stupca razlikuje tekstualne prefikse za `inet` i `cidr` te binarni zastor `is_cidr`; tekstualnom zapisu `timestamptz` dodaje pomak `+00`.
- `DecodeBuf`: Tekstualno i binarno dekodiranje; tekstualni i bajtovni nizovi posuđuju se iz ulaza, dok se `numeric`, ekscipirani `bytea`, `vector` i binarni `varbit` posuđuju iz internog međuspremnika.
- Obuhvaća `bool`, sve širine cijelih brojeva, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` i `numeric`.
- `pg_lsn` se dekodira kao `Uint8`, a tekstualni `varbit` kao `Text`; nijedan od njih nema zasebnu varijantu u `Datum`.
- `infinity` za `timestamp` te višedimenzionalni nizovi izvan su opsega onoga što se može izraziti u `Datum`; vraća se pogreška `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Tekstualni i binarni formati jednodimenzionalnih nizova; svaki element kodira se zasebno prema tipu navedenom u njegovoj deklaraciji.
- `encode_record_binary`, `decode_record_binary`: Binarni slijed polja anonimnog složeno tipa `record` (OID 2249); korisni podaci svakog polja ostaju nepromijenjeni prema svojem tipu, a nizovi poput `text[]` mogu biti ugniježđeni.
- `encode_record_array_binary`, `decode_record_array_binary`: Binarna enkodacija i dekodiranje niza `_record` (OID 2287); zaglavlje niza i duljina svakog elementa ujednačeno se obrađuju pomoću struktura fiksne duljine.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` strukture fiksne duljine koje koriste big-endian `I32`/`U32`; prefiksi nizova i složenih zapisa više se ne izdvajaju ručno proračunavanjem pomaka bajtova.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standardne OID konstante za `record`, `_record` i `unknown`; parametar `unknown` u tekstualnom i binarnom formatu veže se kao tekst.

### SCRAM i MD5

- `ServerSecret`: Parsira, generira i ispisuje `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klijent i poslužitelj prije izvođenja PBKDF2 normaliziraju lozinku primjenom SASLprepa (RFC 4013); ako normalizacija nije moguća, vraća se izvorni niz bajtova, u skladu s ponašanjem PostgreSQLa.
- `ServerExchange`: Trokorakovo rukovanje na poslužitelju; `client_first` vraća `server-first-message`, a `client_final` provjerava dokaz i vraća `server-final-message`.
- `ClientExchange`: rukovanje na klientskoj strani; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Generira odgovor starijeg PostgreSQLa u obliku `md5(md5(password || user) || salt)`.

### Logička replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`) u toku `CopyBoth`; pri enkodiranju izostavlja se vanjska oznaka `CopyData`, a `parse` također prihvaća takav korisni podatak.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kao i v2 tokovne transakcije, v3 `BeginPrepare ('b')`/dvostupanjsko potvrđivanje i v4 proširenje `StreamAbort`; `Prepare` i `StreamPrepare` dijele isti raspored, a oba počinju `flag`. Od v2 tokovne transakcije smještaju `xid` neposredno iza bajtova oznaka `Message`/`Type`/`Relation` i nude `parse_in_stream`.
- `PgOutputVersion`: Od `V1` do `V4`; `StreamAbort` u v2/v3 sadrži samo `xid` i `subxid`, dok v4 dodaje `abort_lsn` i `abort_time`; enkodiranje i dekodiranje strogo odabiru raspored prema verziji.
- `TupleData`, `TupleValue`, `OldTuple`: Beskopirno posuđuju bajtove okvira za četiri tipa vrijednosti stupaca: `'n'`, `'u'`, `'t'` i `'b'`.
- `PgLsn`: Prikaz i parsiranje heksadecimalnog zapisa u obliku `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` navode pomake u odnosu na eru 2000-01-01.
