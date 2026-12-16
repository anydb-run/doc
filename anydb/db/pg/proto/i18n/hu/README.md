# anydb_pg_proto

Tiszta Rust-ban írt kódoló/lefejező a PostgreSQL v3-as hálózati protokolljához: front-end és back-end üzenetek, kétpólusú SCRAM-SHA-256 kézfogás, a `anydb_base::Datum`-mal együttműködő szöveges és bináris formátumok, valamint a logikai replikációhoz szolgáló `CopyBoth` és `pgoutput` v1–v4 kódolók.

Nincs függősége aszinkron futtatórendszertől, és nem veszi birtokba a csatlakozást. Az üzenetek közvetlenül kölcsönzik a fogadott bájtokat; a kódolás egy, a hívó által megvalósított `WireBuf`-ba ír, amelyet a hálózati réteg közvetlenül beírhat a csoportosított küldőpufferekbe, majd helyben pótolhatja a négybájtos hossz mezőjét. A keretezést és az üzenetek összevonását a hálózati réteg kezeli; ez a könyvtár csak az egyes keretek bájtszámát és a paraméterek számát ellenőrzi.

Bővített lekérdezések esetén a `Parse` paraméter OID-jeit, a `Bind` paraméterértékeit és a formátumkódokat a gyakori méretekig (8 paraméter, 2 formátumkód) inline tárolják; ezekhez a listákhoz üzenetenként nem történik heap-allokáció. A heap-allokáció csak akkor indul el, ha az inline kapacitás megtelik.

A bejelentkezési szakasz a v3.0 és v3.2 közötti verziókat támogatja: a `CancelRequest` és a `BackendKeyData` kulcsának hosszát a hálózati üzenetben szereplő hossz alapján értelmezi, a v3.2 pedig 4–256 bájtos kulcsokat is tartalmazhat. A `PG19_PARAMETER_STATUS` felsorolja azokat a standard paramétereket, amelyeket egy szervernek a PG 19-es bejelentkezés befejezése után jelentenie kell.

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
  // A bejelentkezési paraméterek a builderből kölcsönöznek; a kódolás befejezéséig érvényben maradniuk kell
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // A Query és a Sync két szomszédos üzenet; az elemző egymás után vonja ki őket ugyanabból a bájtszeletből
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // A bővített egész számok rögzített OID-t és big-endian bináris formátumot használnak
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

A teljes minta a `examples/wire_round_trip.rs` fájlban tekinthető meg.

A dekódolt eredmények az bemeneti bájtokra hivatkoznak, ezért a következő értelmezés előtt az előző üzenetet el kell dobni.

### Hitelesítés

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Éles környezetben az ellenőrző a pg_authid táblából származik
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fix nonce teszi reprodukálhatóvá a folyamatot; a szerverek átválthatnak ServerExchange::random-re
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

A teljes minta a `examples/scram_handshake.rs` fájlban tekinthető meg.

## API

### Indítás és Előlap

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; a `CancelRequest`-ban szereplő `secret` egy kölcsönzött tömb, amelynek hossza 4 és 256 bájtonak kell lennie. Az indítási paraméterek `user`, `database`, `options` és `application_name` hozzáférőket tesznek lehetővé.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollverziószámok; az `SslRequest { direct }` közvetlen TLS-kapcsolatot jelöl, amelynek első bájtja a TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: a PG 19 indítási tárgyalási paraméterei.
- `StartupParamBuilder`: `name\0value` paraméterpárokat köt össze; a `StartupParam` bájit-iterátorát kölcsönben tartja.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: meghatározza, hogy a megosztott `p` jelölést sima/MD5 jelszóként vagy SASL-válaszként értelmezzük-e.

### Hátlap

- `BeMessage`: mind az `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` üzenettípus.
- `ErrorResponse`: az összes `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` mező.
- `SqlState`: ötbájtos SQLSTATE; a gyakori feltételek asszociált konstansként érhetők el; tartalmazza a `25P04` tranzakciós időtúllépést, a `25P03` inaktív tranzakcióban történt időtúllépést, a `55P03` nem elérhető zárolást, a `57P05` inaktív munkamenet-időtúllépést, a `25P02` sikertelen tranzakciót, a `40P01` deadlockot, valamint a `25001` aktív tranzakcióban nem engedélyezett műveletet.
- `FieldDescription`: oszlopnev, tábla OID, attribútumszám, típus OID, szélesség, típusmódosító és formátum; az `new_array` egydimenziós tördloszlopot hoz létre, ha az elem típusának nincs tördlos OID-ja, akkor `None`-t ad vissza.

### Kódolás és korlátok

- `WireBuf`: kódolási cél interfész; az alapértelmezett implementáció a `Vec<u8>`; a hálózati réteg implementálhatja a pooled küldőpufferekre, hogy közvetlenül írjon üzeneteket a bufferbe.
- `MAX_FRAME_LEN`: keretenkénti alapértelmezett korlát 64 MiB; a e korlátot meghaladó bejelentett hossz elutasítást kap.
- `MAX_UNAUTH_FRAME_LEN`: hitelesítés befejezése előtt keretenkénti 16 KiB korlát, amely megakadályozza, hogy a hitelesítetlen kapcsolatok növeljék a buffer-kihasználást.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: felső korlátok a paraméterszámra, az eredményoszlop-számra és a tördlelem-számra.
- `MAX_SASL_METHOD`: felső korlát az adott hitelesítési kérelemben hirdetett SASL-mechanizmusok számára.
- `MAX_STARTUP_PACKET_LEN`: a maximális startup-csomag mérete, amely megegyezik a PostgreSQL 10000 bájtjával.

### Típus OID-ok és Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: egységes leképezés a skalár és tördlos OID-ok között, közvetlenül újrahasználva az `anydb_pg_err::OidMap`-et és a `SqlType`-et, külön tördlos OID-tábla nélkül; a `typlen` a rögzített szélességű típusokra vonatkozik, a `cstring` értéke `-2`, a `vector` változó hosszúságú.
- `DynamicOidMap`: dinamikus OID-okat tanul ki a publikátorról a replikációs áram `Type ('Y')` üzenete alapján; kétirányú keresést támogat OID vagy típushozzá alapján `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` és `vector` típusokra.
- `encode_datum_text`, `encode_datum_binary`: a számok az `itoa` függvénnyel, a lebegőpontos értékek pedig a `zmij` függvénnyel íródnak közvetlenül a kimeneti pufforba.
- `encode_datum_typed`: az oszlop típusa alapján osztoztat a szöveges előtag és a bináris `is_cidr` jelző között az `inet` és a `cidr` esetében; a `timestamptz` szöveghez `+00` időzóna-eltolrást fűz.
- `DecodeBuf`: szöveges és bináris dekódolás; a szöveges és bájlsztringek a bemenetből kölcsönöznek, míg a `numeric`, az escape-elt `bytea`, a `vector` és a bináris `varbit` egy belső pufforból.
- Le-fedi a `bool`, az összes egész típusméretet, a `float4`/`float8`-t, a `text`-et, a `bytea`-t, a `uuid`-t, a `timestamp`-ot, a `timestamptz`-t, a `date`-ot, a `time`-t, a `timetz`-t, az `interval`-t, a `vector`-t, a `jsonb`-t, a `pg_lsn`-t, a `bit`/`varbit`-et, az `inet`/`cidr`-t, valamint a `numeric`-et.
- A `pg_lsn` `Uint8`-ra dekódolódik, a `varbit` szöveg pedig `Text`-re; semelyiküknek sincs szentelt variánsa a `Datum`-ban.
- A `timestamp` `infinity` értéke és a többdimenziós tömbök túlmutatnak a `Datum` kifejezőképességi határain; `Unsupported` hiba adódik vissza.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: egydimenziós tömbök szöveges és bináris formátumai, minden elemet a deklarált típusa szerint kódolva.
- `encode_record_binary`, `decode_record_binary`: névtelen kompozit `record` bináris mezősorozata (OID 2249); a mezők tartalmát a saját típusuk szerint változatlanul hagyják, és tömbök, például `text[]` is beágyazhatók.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` tömbök bináris oda-vissza átalakítása (OID 2287); a tömbfejléc és az egyes elemek hossza egy rögzített méretű struktúrán keresztül kerül egységesen elemzésre.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` rögzített méretű struktúrák big-endian `I32`/`U32` típusokkal; a tömb- és kompozit record-előtagokat már nem kell kézzel bájteltolás alapján kivágni.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: a `record`, `_record` és `unknown` szabványos OID-állandói; az `unknown` paramétereket mind szöveges, mind bináris formátumban szövegként kötik.

### SCRAM és MD5

- `ServerSecret`: a `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` kódbontása, generálása és kibocsátása.
- A kliens és a szerver egyaránt SASLprep (RFC 4013) normalizálást alkalmaz a jelszóra PBKDF2 előtt; ha a normalizálás nem lehetséges, a nyers bájlokra esik vissza, összhangban a PostgreSQL-lel.
- `ServerExchange`: háromlépcsős szerveroldali kézfogás; a `client_first` egy `server-first-message` választ ad vissza, a `client_final` pedig hitelesíti a bizonyítékot és `server-final-message` választ ad vissza.
- `ClientExchange`: kliensoldali kézfogás; `first`, `final_message`, `verify_server_final`.
- A `md5_password` a PostgreSQL örökölt `md5(md5(password || user) || salt)` választ generálja.

### Logikai replikáció

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) és `HotStandbyFeedback` (`'h'`) egy `CopyBoth` adatfolyamon; a kódolás elhagyja a külső `CopyData` jelölőt, a `parse` pedig szintén a terhelést fogadja el.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, továbbá a v2 áramló tranzakciók, a v3 `BeginPrepare ('b')`/két fázisú, és a v4-ben kiterjesztett `StreamAbort`; a `Prepare` és a `StreamPrepare` ugyanazt a elrendezést használja, mindkettő a `flag`-gal kezdődik. A v2-től kezdődően az áramló tranzakciók az `xid`-t közvetlenül a `Message`/`Type`/`Relation` jelölőbajt után helyezik el, és a `parse_in_stream` is rendelkezésre áll.
- `PgOutputVersion`: `V1`-től `V4`-ig; a `StreamAbort` v2/v3-ban csak `xid`-t és `subxid`-et tartalmaz, a v4-hoz hozzáadódik az `abort_lsn` és az `abort_time`; a kódolás és a dekódolás verziónként szigorúan rögzített elrendezést választ.
- `TupleData`, `TupleValue`, `OldTuple`: a négy oszlopérték-típus (`'n'`, `'u'`, `'t'`, `'b'`) esetén a keretbájtok nullmásolatú kölcsönzése.
- `PgLsn`: a `X/YYYYYYYY` hexadecimális megjelenítése és elemzése; a `PG_EPOCH_UNIX_MICRO` és a `PG_EPOCH_UNIX_DAY` a 2000-01-01 epochától mért eltolásokat biztosít.
