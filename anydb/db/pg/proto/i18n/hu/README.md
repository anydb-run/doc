# anydb_pg_proto

Tiszta Rust implementációjú PostgreSQL v3 vezetékes protokoll kódolóbontó: front- és hátsóoldali üzenetek, kéthelyirányú SCRAM-SHA-256 kézfogás, `anydb_base::Datum`-mal működő szöveges és bináris formátumok, valamint logikai reprodukcióra szolgáló `CopyBoth` és `pgoutput` v1–v4 kódolóbontók támogatása.

Aszinkron futtató függőség nélkül, nem tartja a socket tulajdonjogát. Az üzenetek közvetlenül az érkezett byte-okat kölcsönzik; a kódolás a hívó által implementált `WireBuf`-ba ír, a hálózati réteg közvetlenül a pooltolt küldőpufferbe írhatja, és helyben feltölti a négy byte-os hosszmezőt. A keretezés és az összevonás a hálózati réteg feladata; ez a crate csak a kerenkénti byte-számot és a paraméterszámot ellenőrzi.

Kiterjesztett lekérdezések esetén a `Parse` paraméter OID-jei, a `Bind` paraméterértékei és formátumkódjai gyakori méretekkel inline tárolásra kerülnek (8 paraméter, 2 formátumkód); ezek a listák üzenetenként nem kapnak heap-allokációt. Heap-allokáció csak akkor indul, ha az inline kapacitás túl van lépve.

Az indítási fázis a v3.0–v3.2 verziókat támogatja: a `CancelRequest` és `BackendKeyData` kulcshosszát a vezetékes hosszából számolják ki, a v3.2 4–256 byte-os kulcsokat tud viszelni. A `PG19_PARAMETER_STATUS` felsorolja azokat a standard paramétereket, amelyeket a szerver a PG 19 indítás befejezése után jelentenie kell.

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
  // Az indítási paramétereket a builder-től kölcsönzik; kódolási befejezésig életben kell maradniuk
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // A Query és a Sync két szomszédos üzenet; a dekódoló ugyanazon byte-szeletből vonja ki őket sorban
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // A kiterjesztett egész típusok fix OID-dal és nagybyterendű bináris formátummal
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

Lásd a `examples/wire_round_trip.rs` fájlt a teljes példához.

A dekódolt eredményeket az bemeneti byte-aktól kölcsönzik, ezért a következő dekódolás előtt el kell dobni az előző üzenetet.

### Hitelesítés

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Production környezetben az ellenőrző pg_authid-ból származik
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fixált nonce a reprodukálhatóságot garantálja; a szerver átkapcsolhat a ServerExchange::random-ra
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

Lásd a `examples/scram_handshake.rs` fájlt a teljes példához.

## API

### Indítás és Előlap

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; a `CancelRequest` `secret` mezője kölcsönzött szelet, hossza 4–256 byte között korlátozott. Az indítási paraméterek `user`, `database`, `options` és `application_name` hozzáférést biztosítanak.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollverziószámok; az `SslRequest { direct }` közvetlen TLS-kapcsolatot jelöl, amely első byte-a a TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: a PG 19 indítási tárgyalási paraméterei.
- `StartupParamBuilder`: `name\0value` paraméterpárokat fűz össze; a `StartupParam` byte-iterátorától kölcsönzik.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: meghatározza, hogy a megosztott `p` jelzőt szöveges/MD5 jelszóként vagy SASL-válaszként kell-e elemezni.

### Hátlap

- `BeMessage`: tartalmazza az összes `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` üzenetet.
- `ErrorResponse`: teljes `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` mezők.
- `SqlState`: ötbájtes SQLSTATE; a gyakori állapotok asszociált konstansokként érhetők el; magában foglalja a tranzakciós időtúlést `25P04`, üresjáratú tranzakciós időtúlést `25P03`, nem elérhető zárolást `55P03`, üresjáratú munkamenet-idsőtlét `57P05`, tranzakció-sikertelenséget `25P02`, csempeszködést `40P01`, valamint az aktív tranzakcióban megtiltott műveleteket `25001`.
- `FieldDescription`: oszlop név, táblázat OID, attribútumszám, típus OID, szélesség, típusmódosító és formátum; a `new_array` egydimenziós tömeggázoslopot hoz létre, ha a elemtípusnak nincs tömeg OID-ja, `None`-t ad vissza.

### Kódolás és korlátok

- `WireBuf`: kódolási célfelület; a `Vec<u8>` az alapértelmezett implementáció; a hálózati réteg pooltolt küldőpufferekhez implementálhatja ezt a felületet, az üzenetek közvetlenül a pufferbe íródnak.
- `MAX_FRAME_LEN`: kerenkénti alapértelmezett felső határ 64 MiB; az ezt meghaladó deklarált hossz elutasításra kerül.
- `MAX_UNAUTH_FRAME_LEN`: hitelesítés befejezése előtti kerenkénti felső határ 16 KiB, megakadályozza, hogy nem hitelesített kapcsolatok a pufferhasználatot növeljék.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: a paraméterszám, az eredményoszlop-szám és a tömeg-elemek számának felső korlátjai.
- `MAX_SASL_METHOD`: egyetlen hitelesítési kérelmben hirdethető SASL-mechanizmusok számának felső korlátja.
- `MAX_STARTUP_PACKET_LEN`: indítócsomag maximális mérete, a PostgreSQL 10000 byte-jával megegyezően.

### Típus OID-ok és Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skálár- és tömeg-OID-ök közötti egységes leképezés, közvetlenül az `anydb_pg_err::OidMap` és a `SqlType` újrafelhasználásával, nem szükséges külön tömeg-OID-táblát karbantartani; a `typlen` fix hosszúságú típusokat fed le, a `cstring` `-2`, a `vector` változó hosszúságú.
- `DynamicOidMap`: A replikációs áramlatban szereplő `Type ('Y')` üzenet alapján dinamikus OID-eket tanul a kiadótól; az `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` és `vector` típusok kétirányú keresését teszi lehetővé OID vagy típusnév alapján.
- `encode_datum_text`, `encode_datum_binary`: Az egész számokat `itoa`, a lebegőpontos számokat `zmij` segítségével írja közvetlenül a kimeneti pufferbe.
- `encode_datum_typed`: Az oszloptípus alapján megkülönbözteti az `inet` és a `cidr` szöveges előtagját, valamint a bináris `is_cidr` jelzőjét; a `timestamptz` szöveges alakjához `+00` időeltolást jegyez.
- `DecodeBuf`: Szöveges és bináris dekódolás; a szöveget és a bájtsorokat a bemenetről kölcsönzi, míg a `numeric`, a kódolt `bytea`, a `vector` és a bináris `varbit` értékeket a belső pufferből.
- Le fedez a `bool`, az összes egész típus szélességét, a `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` és `numeric` típusokat.
- A `pg_lsn` `Uint8`-ként, a `varbit` szöveges formája `Text`-ként kerül dekódolásra; mindkettőnek sincs saját változata a `Datum` típusban.
- A `timestamp` `infinity` értéke és a többdimenziós tömbök túlmutatnak a `Datum` által kifejezhető tartományon; ilyenkor `Unsupported` hibát ad vissza.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Egydimenziós tömbök szöveges és bináris formátumai; az elemeket deklarált típusuk szerint, egyenként kódolják.
- `encode_record_binary`, `decode_record_binary`: A névtelen, összetett `record` típus (OID 2249) bináris mezősorozata; a mezők terheit típusuk szerint változatlanul őrzi, és a `text[]` stb. tömbök ágyazhatók.
- `encode_record_array_binary`, `decode_record_array_binary`: A `_record` tömb (OID 2287) bináris irányú konvertálása; a tömbfej és az egyes elemek hossza egyaránt rögzített méretű struktúrával kerül értelmezésre.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Nagy végű `I32`/`U32` értékeket használó, `zerocopy` alapú, rögzített méretű struktúrák; a tömbök és összetett rekordok előtagjait már nem bájtonkénti eltolással kell kézzel szeletelni.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: A `record`, a `_record` és az `unknown` típusok szabványos OID-állandói; az `unknown` paraméter szöveges és bináris formátumban egyaránt szövegként kerül lekötésre.

### SCRAM és MD5

- `ServerSecret`: Elemzi, generálja és kiírja az `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` szerkezetet.
- Az ügyfél és a szerver a PBKDF2 végrehajtása előtt mindkét esetben SASLprep (RFC 4013) szerinti normalizálást alkalmaz a jelszóra; ha a normalizálás nem lehetséges, az eredeti bájtokra lép vissza, összhangban a PostgreSQL viselkedésével.
- `ServerExchange`: Háromlépcsős szerveroldali kézfogás; a `client_first` visszaküldi a `server-first-message` üzenetet, a `client_final` ellenőrzi az igazolást, majd visszaküldi a `server-final-message` üzenetet.
- `ClientExchange`: kliensoldali kézfogás; `first`, `final_message`, `verify_server_final`.
- `md5_password`: A régi PostgreSQL `md5(md5(password || user) || salt)` válaszát generálja.

### Logikai replikáció

- `ReplMsg`: A `CopyBoth` áramlaton áramló `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) és `HotStandbyFeedback` (`'h'`); kódoláskor a külső `CopyData` címkét elhagyja, a `parse` szintén elfogadja ezt a terhelést.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, valamint v2 áramlatú tranzakciók, v3 `BeginPrepare ('b')`/kétlépcsős commit és v4-ben bővített `StreamAbort`; a `Prepare` és a `StreamPrepare` ugyanazt az elrendezést használja, mindkettő `flag` előtaggal kezdődik. A v2-től az áramlatú tranzakciók a `xid`-t közvetlenül a `Message`/`Type`/`Relation` címkebájtok után helyezik el, és biztosítják a `parse_in_stream` funkciót.
- `PgOutputVersion`: `V1`–`V4`; a `StreamAbort` v2/v3 esetén csak `xid` és `subxid` értékeket tartalmaz, a v4 pedig új `abort_lsn` és `abort_time` mezőket vezet be; a kódolás és dekódolás szigorúan a verzió szerinti elrendezést választja.
- `TupleData`, `TupleValue`, `OldTuple`: A négy oszlopérték-típus (`'n'`, `'u'`, `'t'`, `'b'`) keretbájtaiból másolás nélküli kölcsönzést végez.
- `PgLsn`: A `X/YYYYYYYY` hexadecimális megjelenítése és értelmezése; a `PG_EPOCH_UNIX_MICRO` és a `PG_EPOCH_UNIX_DAY` a 2000-01-01-i korszakhoz viszonyított eltolódásokat adja meg.
