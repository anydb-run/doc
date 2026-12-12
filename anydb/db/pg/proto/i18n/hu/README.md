# anydb_pg_proto

A tisztán Rustban megírt PostgreSQL v3 kábelprotokoll-kódoló és -dekódoló: front- és backend-üzenetek, SCRAM-SHA-256 kétirányú kézfogás, a `anydb_base::Datum`-hoz illeszkedő szöveges és bináris formátumok, valamint a logikai replikációhoz szükséges `CopyBoth` és `pgoutput` v1–v4 kódolók és dekódolók.

Nem függ aszinkron futtatórendszertől, és nem tart socketet. Az üzenetek közvetlenül a fogadott bájtokra hivatkoznak; a kódolás a hívó által megvalósított `WireBuf`-ba ír, a hálózati réteg közvetlenül a pufferelt küldési blokkokba írhatja, és helyben visszatöltheti a négybájtos hossz mezőjét. A fragmentálást és a csomagok összefűzését a hálózati réteg kezeli; ez a crate csak az egyes keretek bájtszámát és a paraméterek számát ellenőrzi.

A kiterjesztett lekérdezések `Parse` paramétereinek OID-jei, a `Bind` paramétereinek értékei és formátumkódjai a gyakori méretek esetén közvetlenül inline tárolódnak (8 paraméter, 2 formátumkód); minden üzenet nem rendel ezekhez a listákhoz külön heap-memóriát, csak az inline kapacitás túllépése esetén tér vissza a heap használatára.

Az indítási szakaszban a v3.0 és v3.2 verziók támogatottak: a `CancelRequest` és a `BackendKeyData` kulcshosszát a hálózati hossz alapján értelmezi; a v3.2 esetén 4 és 256 bájt közötti kulcs hordozható. A `PG19_PARAMETER_STATUS` megadja azokat a standard paramétereket, amelyeket a PG 19 indításának befejezése után vissza kell küldeni.

## Használat

### Üzenetek és keretek

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Az indítási paraméterek a builderre hivatkoznak; a kódolás befejezéséig érvényben kell maradniuk
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // A lekérdezés és a Sync egymást követő üzenetek; a dekódoló egymás után veszi ki őket ugyanabból a bájttartományból
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // A kiterjesztett egészértékű értékek rögzített OID-t és big-endian bináris formátumot használnak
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

A teljes példa az `examples/wire_round_trip.rs` fájlban található.

A dekódolási eredmény a bemeneti bájtokra hivatkozik, ezért az előző üzenetet a következő dekódolás előtt el kell dobni.

### Hitelesítés

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // A tényleges telepítésben a verifier a pg_authid táblából származik
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // A rögzített nonce megkönnyíti az ismételhetőséget; a szerver a `ServerExchange::random` funkciót is használhatja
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

A teljes példa az `examples/scram_handshake.rs` fájlban található.

## Interfészek

### Indítás és front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; a `CancelRequest` `secret` mezője egy birtokolt szelet, hosszakorlát 4 és 256 bájt. Az indítási paraméterekhez `user`, `database`, `options`, `application_name` hozzáférők érhetők el.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollverzió-számok; az `SslRequest { direct }` jelzi, hogy az első bájt már TLS ClientHello, azaz közvetlen TLS-kapcsolat.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: a PG 19 indítási egyeztetési paraméterei.
- `StartupParamBuilder`: `name\0value` paraméterpárokat fűz össze; a `StartupParam` ezek bájtjait iterálja.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: meghatározza, hogy a közös `p` jelölést tisztaszöveges/MD5 jelszóként vagy SASL-válaszként kell-e értelmezni.

### Backend

- `BeMessage`: minden `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: teljes `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` mezőkkel.
- `SqlState`: ötbájtos SQLSTATE; a gyakori esetekhez kapcsolódó konstansok állnak rendelkezésre; tartalmazza a tranzakciós időtúllépést `25P04`, az inaktív tranzakciós időtúllépést `25P03`, a nem elérhető zárat `55P03`, az inaktív munkamenet időtúllépését `57P05`, a sikertelen tranzakciót `25P02`, a halott zárat `40P01` és az aktív tranzakción belül tiltott műveletet `25001`.
- `FieldDescription`: oszlopnév, táblázat OID-je, attribútumszám, típus OID-je, szélesség, típusmódosító és formátum; a `new_array` egydimenziós tömbös oszlopot hoz létre, és ha az elemtípusnak nincs tömb OID-je, `None`-t ad vissza.

### Kódolás és korlátok

- `WireBuf`: a kódolás célinterfésze; alapértelmezés szerint a `Vec<u8>` a megvalósítás. A hálózati réteg a pufferelt küldési blokkokra is megvalósíthatja, így az üzenetek közvetlenül a küldési blokkokba írhatók.
- `MAX_FRAME_LEN`: alapértelmezett egykeretes felső határ 64 MiB; a deklarált hossz túllépése esetén elutasítás.
- `MAX_UNAUTH_FRAME_LEN`: a hitelesítés befejezése előtti egykeretes felső határ 16 KiB, hogy az ellenőrizetlen kapcsolatok ne növelhessék a pufferméretet.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: a paraméterek, eredményoszlopok és tömbelemek számának felső határa.
- `MAX_SASL_METHOD`: az egy hitelesítési kérelemben bejelentett SASL-mechanizmusok maximális száma.
- `MAX_STARTUP_PACKET_LEN`: az indítási csomag maximális hossza, megegyezik a PostgreSQL 10000 bájtos értékével.

### Típusok OID-je és Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: a skalár- és tömb-OID-ek egységes leképezése; közvetlenül az `anydb_pg_err::OidMap` és az `SqlType` használata, ismétlődő tömb-OID-táblát nem tartanak fenn; a `typlen` rögzített hosszúságú típusokra vonatkozik, a `cstring` értéke `-2`, a `vector` pedig változó hosszúságú.
- `DynamicOidMap`: a másolási áramlásban szereplő `Type ('Y')` üzenet alapján megtanulja a kiadó oldal dinamikus OID-jeit, és OID vagy típusnév alapján kétirányúan lekérdezheti az `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` és `vector` típusokat.
- `encode_datum_text`, `encode_datum_binary`: egész számokat az `itoa`, lebegőpontos számokat a `zmij` használatával közvetlenül a kimeneti pufferbe írja.
- `encode_datum_typed`: az oszloptípus alapján megkülönbözteti az `inet` és a `cidr` szöveges előtagját, valamint a bináris `is_cidr` jelzőbitjét; a `timestamptz` szövegéhez `+00` időeltolást fűz.
- `DecodeBuf`: szöveges és bináris dekódolás; a szöveg és a bájtsor a bemenetet használja kölcsön, a `numeric`, az escape-elt `bytea`, a `vector` és a bináris `varbit` pedig a belső pufferből olvasz.
- Felülírja a `bool`, az összes egész szám szélesség, a `float4`/`float8`, a `text`, a `bytea`, a `uuid`, a `timestamp`, a `timestamptz`, a `date`, a `time`, a `timetz`, az `interval`, a `vector`, a `jsonb`, a `pg_lsn`, a `bit`/`varbit`, az `inet`/`cidr` és a `numeric` típusokat.
- A `pg_lsn` `Uint8` alakúra dekódolódik, a `varbit` szöveges formája `Text` alakúra; egyiknek sincs különálló változata a `Datum`-ban.
- A `timestamp` `infinity` értéke és a többdimenziós tömbök nem tartoznak a `Datum` reprezentációs határain belül, ezért `Unsupported` hibát ad vissza.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: az egydimenziós tömbök szöveges és bináris formátumai; az elemeket sorban, a deklarált típusuk szerint kódolja.
- `encode_record_binary`, `decode_record_binary`: a névtelen összetett `record` (OID 2249) bináris mezősorozata; a mezők terhei eredeti típusuk szerint maradnak, és ágyazott `text[]` tömbök is előfordulhatnak.
- `encode_record_array_binary`, `decode_record_array_binary`: a `_record` tömb (OID 2287) bináris oda-vissza konverziója; a tömbfejet és az egyes elemek hosszát egyaránt rögzített hosszúságú struktúrák interpretálják.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` rögzített hosszúságú struktúrák, nagy végű `I32`/`U32` mezőkkel; a tömbök és összetett rekordok előtagját már nem kell kézzel bájtonkénti eltolással szeletelni.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: a `record`, a `_record` és az `unknown` típusok szabványos OID-állandói; az `unknown` paramétert szöveges és bináris formátumban egyaránt szöveges kötés szerint kezeli.

### SCRAM és MD5

- `ServerSecret`: a `SCRAM-SHA-256$<iterációszám>:<só>$<StoredKey>:<ServerKey>` formátum értelmezése, létrehozása és kiírása.
- A kliens és a szerver a PBKDF2 előtt SASLprep-et (RFC 4013) alkalmaz a jelszóra; ha a normalizálás nem lehetséges, az eredeti bájtokra esik vissza, a PostgreSQLgel összhangban.
- `ServerExchange`: a szerver háromlépcsős kézfogása; a `client_first` a `server-first-message` üzenetet adja vissza, a `client_final` pedig ellenőrzi az igazolást és a `server-final-message` üzenetet adja vissza.
- `ClientExchange`: a kliens kézfogása; `first`, `final_message`, `verify_server_final`.
- `md5_password`: a PostgreSQL régi `md5(md5(password || user) || salt)` válaszának létrehozása.

### Logikai replikáció

- `ReplMsg`: a `CopyBoth` áramlás `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) és `HotStandbyFeedback` (`'h'`) üzenetei; kódoláskor nincs külső `CopyData` jelölés, a `parse` szintén csak a terhelést fogadja.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, valamint a v2 folyamatos tranzakciói, a v3 `BeginPrepare ('b')`/kétlépcsős és a v4 bővített `StreamAbort` üzenetei; a `Prepare` és a `StreamPrepare` elrendezése megegyezik, mindkettő `flag` mezővel kezdődik. A v2-től a folyamatos tranzakciók a `Message`/`Type`/`Relation` jelölőbájtok után közvetlenül az `xid`-t tartalmazzák, és a `parse_in_stream` is rendelkezésre áll.
- `PgOutputVersion`: `V1`–`V4`; a `StreamAbort` v2/v3 esetén csak `xid` és `subxid` mezőket tartalmaz, v4-ben pedig `abort_lsn` és `abort_time` is hozzáadódik; a kódolás és a dekódolás szigorúan a verzió szerinti elrendezést követi.
- `TupleData`、`TupleValue`、`OldTuple`: `'n'`、`'u'`、`'t'`、`'b'` négyféle oszlopérték nulla másolással (zero-copy) kölcsönöz keretbájtokat.
- `PgLsn`: `X/YYYYYYYY` hexadecimális megjelenítés és elemzés; `PG_EPOCH_UNIX_MICRO` és `PG_EPOCH_UNIX_DAY` megadja a 2000-01-01-i epochához viszonyított eltolódást.
