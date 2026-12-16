# anydb_pg_proto

Čisti Rust kodek za PostgreSQL v3 žični protokol: poruke prednjeg i zadnjeg kraja, bidirekcijski SCRAM-SHA-256 handshake, tekstualni i binarni formati koji rade u saradnji sa `anydb_base::Datum`, kao i `CopyBoth` i `pgoutput` v1–v4 kodeci za logičku replikaciju.

Bez zavisnosti od asinhronog radnog okruženja, bez posedovanja soketa. Poruke direktno pozajmljuju primljene bajtove; kodiranje piše u `WireBuf` koji pozivač implementira, a mrežni sloj može direktno da upiše u pulišane bafrere za slanje i popuni četvorobajtnu dužinu na licu mesta. Okviranje i spajanje obrađuje mrežni sloj; ovaj krate samo validira broj bajtova po okviru i broj parametara.

Za proširene upite, OID-ovi parametara `Parse`, vrednosti parametara `Bind` i kodovi formata čuvaju se u inline formi do uobičajenih veličina (8 parametara, 2 kodova formata); ne vrši se alokacija u nizu po poruci za ove liste. Alokacija u nizu se javlja tek kada se prekorači inline kapacitet.

Faza pokretanja podržava od v3.0 do v3.2: dužina ključa za `CancelRequest` i `BackendKeyData` se analizira iz dužine na žici, a v3.2 može da prenese ključeve od 4 do 256 bajtova. `PG19_PARAMETER_STATUS` navodi standardne parametre koje server treba da prijavi nakon što pokretanje PG 19 završi.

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
  // Parametri pokretanja se pozajmljuju iz buildera; moraju ostati živi dok kodiranje ne završi
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync su dve susedne poruke; parser ih izdvaja redom iz istog bajtnog niza
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Prošireni celobrojni podaci koriste fiksni OID i big-endian binarni format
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

Погледајте `examples/wire_round_trip.rs` за комплетан пример.

Одекодовани резултати позајmljuју од улазних бајтова, па се претходна порука мора убацити пре наредног парсирања.

### Аутентификација

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У продукцији, верификатор долази из pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксиран nonce чини ствари репродуктивним; сервери могу прећи на ServerExchange::random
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

Погледајте `examples/scram_handshake.rs` за комплетан пример.

## API

### Покрећење и предњи део

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` у `CancelRequest` је позајmljени срез са ограничењем дужине од 4 до 256 бајтова. Параметри покретања излажу акесоре за `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: бројеви верзија протокола; `SslRequest { direct }` означава директну TLS везу где први бајт представља TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри прегорања покретања PG 19.
- `StartupParamBuilder`: конкатенује парове параметара `name\0value`; `StartupParam` позајmlja свој бајтни итератор.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: одређује да ли се заједнички `p` маркер парсира као обична/MD5 лозинка или као SASL одговор.

### Задњи део

- `BeMessage`: sve `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: puna skupina polja `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: petobajtni SQLSTATE; česti uslovi dostupni su kao asocijativne konstante; obuhvata istek transakcije `25P04`, istek neaktivnosti u transakciji `25P03`, nedostupni zaključ `55P03`, istek neaktivne sesije `57P05`, neuspešna transakcija `25P02`, mrtva blokada `40P01` i operacija zabranjena u aktivnoj transakciji `25001`.
- `FieldDescription`: naziv kolone, OID tabele, broj atributa, OID tipa, širina, modifikator tipa i format; `new_array` generiše kolonu jednodimenzionog niza, vraćajući `None` kada tip elementa nema OID niza.

### Kodiranje i ograničenja

- `WireBuf`: interfejs cilja kodiranja; `Vec<u8>` je podrazumevana implementacija; mrežni sloj može ga implementirati za grupisane bufere slanja kako bi se poruke direktno pisale u bfer.
- `MAX_FRAME_LEN`: podrazumevano ograničenje po frejmu od 64 MiB; deklarirana dužina koja prekoračuje ovo ograničenje odbijena je.
- `MAX_UNAUTH_FRAME_LEN`: ograničenje po frejmu od 16 KiB pre završetka autentičacije, sprečava nepotvrđene konekcije da uveličaju korišćenje bufera.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: gornja ograničenja za broj parametara, broj kolona rezultata i broj elemenata niza.
- `MAX_SASL_METHOD`: gornje ograničenje za broj SASL mehanizama najavljenih u jednoj autentičarskoj poruci.
- `MAX_STARTUP_PACKET_LEN`: Maksimalna veličina pokretačke poruke, usklađeno sa PostgreSQL-ovih 10000 bajtova.

### OID-ovi tipova i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ujedinjena mapa između skalarne i OID-ove niza, direktno ponovo koristi `anydb_pg_err::OidMap` i `SqlType` bez održavanja dupliranog tabele OID-ova niza; `typlen` pokriva tipove fiksne širine, `cstring` je `-2`, `vector` je promenljive dužine.
- `DynamicOidMap`: uči dinamičke OID-ove od izdavaoca na osnovu `Type ('Y')` u toku replikacije; podržava dvosmerni pregled po OID-u ili nazivu tipa za `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` i `vector`.
- `encode_datum_text`, `encode_datum_binary`: celi brojevi se upisuju putem `itoa`, a decimalni brojevi putem `zmij` direktno u izlazni bafer.
- `encode_datum_typed`: razlikuje tekstualni prefiks i binarnu oznaku `is_cidr` između `inet` i `cidr` na osnovu tipa kolone; dodaje `+00` pomak na tekst `timestamptz`.
- Dekodiranje teksta i binarnog formata; tekstualni i bajtni nizovi referenciraju se iz ulaza, dok `numeric`, eskapirani `bytea`, `vector` i binarni `varbit` referenciraju se iz internog bafera.
- Obuhvata `bool`, sve širine celih brojeva, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` i `numeric`.
- `pg_lsn` se dekoduje u `Uint8`, a tekstualni `varbit` dekoduje se u `Text`; nijedan od njih nema posvećenu varijantu u `Datum`.
- `infinity` za `timestamp` i višedimenzioni nizovi su izvan `Datum`-ovog izrazljivog opsega; vraća se greška `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekstualni i binarni formati za jednodimenzione nizove, pri čem se svaki element kodira prema njegovom deklarisanom tipu.
- `encode_record_binary`, `decode_record_binary`: binarna sekvenca polja za anonimnu kompozitnu `record` (OID 2249); sadržaj polja zadržava se nepromenjen prema respektivnim tipovima, a nizovi kao što je `text[]` mogu biti ugnežđeni.
- `encode_record_array_binary`, `decode_record_array_binary`: binarni pun ciklus za nizove `_record` (OID 2287); zaglavlje niza i dužina svakog elementa parsiraju se uniformno putem strukture fiksne veličine.
- `zerocopy` strukture fiksne veličine koje koriste big-endian `I32`/`U32`; prefiksi nizova i kompozitnih zapisa više se ne seku ručno po bajtnom pomaku.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardne OID konstante za `record`, `_record` i `unknown`; parametri tipa `unknown` vezuju se kao tekst u oba tekstualnom i binarnom formatu.

### SCRAM i MD5

- Parsiranje, generisanje i izdavanje `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klijent i server primenjuju SASLprep (RFC 4013) na lozinku pre PBKDF2; ako normalizacija nije moguća, koristi se sirovi bajtovi, u skladu sa PostgreSQL-om.
- Trokorakni rukoprez na serveru; `client_first` vraća `server-first-message`, `client_final` proveri dokaz i vraća `server-final-message`.
- Rukoprez na klijentu; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generiše odgovor nasleđenog PostgreSQL-a `md5(md5(password || user) || salt)`.

### Logička replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`) na `CopyBoth` toku; kodiranje izostavlja spoljni `CopyData` marker, a `parse` takođe prihvata opterećenje.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kao i v2 strim transakcije, v3 `BeginPrepare ('b')`/dvofazni i v4-šireni `StreamAbort`; `Prepare` i `StreamPrepare` dele isti raspored, oboje počinjući sa `flag`. Od v2 navede, strim transakcije postavljaju `xid` odmah nakon marker bajta `Message`/`Type`/`Relation`, a `parse_in_stream` je dostavljen.
- `PgOutputVersion`: od `V1` do `V4`; `StreamAbort` nosi samo `xid` i `subxid` u v2/v3, v4 dodaje `abort_lsn` i `abort_time`; kodiranje i dekodiranje strogo selektuju raspored po verziji.
- `TupleData`, `TupleValue`, `OldTuple`: korišćenje bajtova okvira bez kopiranja za četiri tipa vrednosti kolona `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: heksadecimski prikaz i parsiranje `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` daju pomerenja od epohe 2000-01-01.
