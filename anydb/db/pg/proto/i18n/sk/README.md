# anydb_pg_proto

Čistý Rustový enkóder a dekóder drôtového protokolu PostgreSQL v3: správy na strane klienta a servera, obojsmerné dohadovanie SCRAM-SHA-256, prepojenie s textovým a binárnym formátom `anydb_base::Datum` ako aj enkódovanie a dekódovanie `CopyBoth` a `pgoutput` v1–v4 potrebné na logickú replikáciu.

Nezávisí na asynchrónnom runtime a neuchováva socket. Správy priamo požičiavajú prijaté bajty; pri kódovaní sa zapisuje do `WireBuf` implementovaného volajúcim, pričom sieťová vrstva môže priamo zapisovať do vyčlenených odosielacích blokov a na mieste dopĺňať štyrojbajtovú dĺžku. Fragmentáciu a spájanie správ zabezpečuje sieťová vrstva; tento crate iba overuje počet bajtov v rámci jednej rámiky a počet parametrov.

OID parametrov `Parse` pri rozšírených dopytoch, hodnoty parametrov `Bind` a kódy formátov sa pri bežnom rozsahu ukladajú priamo inline (8 parametrov, 2 kódy formátov); pre každú správu sa pre tieto zoznamy nealokuje samostatná pamäť na hale; až pri prekročení inline kapacity sa prejde na haldu.

Fáza spúšťania podporuje verzie v3.0 až v3.2: dĺžka kľúča v `CancelRequest` a `BackendKeyData` sa analyzuje podľa dĺžky v prenosovom formáte; v3.2 môže obsahovať kľúč s dĺžkou od 4 do 256 bajtov. `PG19_PARAMETER_STATUS` uvádza štandardné parametre, ktoré sa majú po dokončení spustenia PG 19 vrátiť.

## Použitie

### Správy a rámiky

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametre spustenia požičiava z buildera; pred dokončením kódovania ich treba udržať v platnosti
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Dopyt a Sync sú dve susedné správy; parser ich postupne odoberá z rovnakého úseku bajtov
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Rozšírené celé čísla používajú pevný OID a big-endian binárny formát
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

Úplný príklad nájdete v `examples/wire_round_trip.rs`.

Výsledok dekódovania požičiava vstupné bajty, preto je potrebné pred ďalším parsovaním predchádzajúcu správu odhodiť.

### Autentifikácia

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // V skutočnom nasadení pochádza verifier z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Pevný nonce uľahčuje reprodukovateľnosť; server môže namiesto neho použiť ServerExchange::random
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

Úplný príklad nájdete v `examples/scram_handshake.rs`.

## Rozhrania

### Spustenie a strana klienta

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` v `CancelRequest` je požičaný reťzec s dĺžkou od 4 do 256 bajtov. Parametre spustenia poskytujú prístupové metódy `user`, `database`, `options` a `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: verzie protokolu; `SslRequest { direct }` označuje priame TLS spojenie, pri ktorom je prvý bajt hneď TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametre dohadovania pri spustení PG 19.
- `StartupParamBuilder`: spája dvojice parametrov `name\0value`; `StartupParam` požičiava iterátor po ich bajtoch.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: určuje, či sa spoločná značka `p` analyzuje ako heslo v plain/MD5 tvare alebo ako odpoveď SASL.

### Strana servera

- `BeMessage`: všetky `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletné polia `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: päťbajtový SQLSTATE; bežné podmienky sú k dispozícii ako asociačné konštanty; zahŕňa vypršanie časového limitu transakcie `25P04`, vypršanie časového limitu neaktívnej transakcie `25P03`, nedostupnosť zámky `55P03`, vypršanie časového limitu neaktívnej relácie `57P05`, zlyhanú transakciu `25P02`, deadlock `40P01` a operáciu zakázanú v rámci aktívnej transakcie `25001`.
- `FieldDescription`: názov stĺpca, OID tabuľky, číslo atribútu, OID typu, šírka, typové modifikátory a formát; `new_array` vytvorí stĺpec s jednorozmerným poľom a ak typ prvkov nemá OID poľa, vráti `None`.

### Kódovanie a obmedzenia

- `WireBuf`: rozhranie cieľa kódovania; predvolená implementácia je `Vec<u8>`. Sieťová vrstva ho môže implementovať pre vyčlenené odosielacie bloky, čím sa správy zapisujú priamo do nich.
- `MAX_FRAME_LEN`: predvolená horná hranica jednej rámiky je 64 MiB; rámik s deklarovanou dĺžkou prekračujúcou túto hranicu sa odmietne.
- `MAX_UNAUTH_FRAME_LEN`: horná hranica jednej rámiky pred dokončením autentifikácie je 16 KiB, čím sa zabráňuje zväčšovaniu vyrovnávacích búferov neovereným spojením.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: horné hranice počtu parametrov, výsledných stĺpcov a prvkov poľa.
- `MAX_SASL_METHOD`: horná hranica počtu mechanizmov SASL oznámených v jednej žiadosti o autentifikáciu.
- `MAX_STARTUP_PACKET_LEN`: horná hranica štartovacieho balíka, zhodná s hodnotou 10000 bajtov v PostgreSQL.

### Typy OID a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: jednotné mapovanie skalárnych a poliakových OID, priamo využívajúce `anydb_pg_err::OidMap` a `SqlType`, bez udržiavania duplicitnej tabuľky poliakových OID; `typlen` prepisuje typy s pevnou dĺžkou, `cstring` má hodnotu `-2` a `vector` je premennej dĺžky.
- `DynamicOidMap`: na základe `Type ('Y')` v replikačnom prúde zisťuje dynamické OID strany vydávania a umožňuje obojsmerné vyhľadávanie podľa OID alebo názvu typu pre `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector`.
- `encode_datum_text`, `encode_datum_binary`: celé čísla sa pomocou `itoa` a čísla s pohyblivou rádovou čiarkou pomocou `zmij` zapisujú priamo do výstupného vyrovnávacieho búfera.
- `encode_datum_typed`: podľa typu stĺpca rozlišuje textové prefixy a binárny príznak `is_cidr` pre `inet` a `cidr`; textovým hodnotám `timestamptz` pridáva posun `+00`.
- `DecodeBuf`: dekódovanie textu a binárnych údajov; text a reťazce bajtov využívajú vstup, zatiaľ čo `numeric`, escapeovane zakódovaný `bytea`, `vector` a binárny `varbit` využívajú vnútorný vyrovnávací búfer.
- Prepísané sú typy `bool`, všetky šírky celých čísel, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- `pg_lsn` sa dekóduje ako `Uint8` a textová podoba `varbit` sa dekóduje ako `Text`; ani jeden z nich nemá v `Datum` samostatnú variantu.
- `infinity` typu `timestamp` ani viacrozmerné polia nepatria medzi hodnoty reprezentované v `Datum`, preto sa vracia chyba `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: textové a binárne formáty jednorozmerných polí, v ktorých sa každý prvok kóduje podľa svojho deklarovaného typu.
- `encode_record_binary`, `decode_record_binary`: binárna postupnosť polí anonymného zloženého typu `record` (OID 2249), pričom náplň polí sa ponecháva v pôvodnej podobe podľa ich typu a môžu byť vnorené polia, napríklad `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: binárny prenos poli `_record` (OID 2287), pri ktorom sa hlavička poľa aj dĺžka každého prvku analyzujú pomocou jednotnej štruktúry s pevnou dĺžkou.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: štruktúry `zerocopy` s pevnou dĺžkou používajúce veľko-endiánové `I32`/`U32`; prefixy polí a zložených záznamov už nie je potrebné ručne rozdeľovať pomocou bajtových posunov.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: štandardné konštanty OID pre `record`, `_record` a `unknown`; parametre typu `unknown` sa v textovom aj binárnom formáte viažu ako text.

### SCRAM a MD5

- `ServerSecret`: analyzuje, generuje a vypisuje hodnoty `SCRAM-SHA-256$<počet iterácií>:<soľ>$<StoredKey>:<ServerKey>`.
- Klient aj server pred aplikovaním PBKDF2 spracujú heslo pomocou SASLprep (RFC 4013); ak normalizácia nie je možná, prejdú na pôvodné bajty, rovnako ako PostgreSQL.
- `ServerExchange`: trojkrokové dohodnutie na strane servera; `client_first` vracia `server-first-message` a `client_final` overuje dôkaz a vracia `server-final-message`.
- `ClientExchange`: dohodnutie na strane klienta; zahŕňa `first`, `final_message` a `verify_server_final`.
- `md5_password`: generuje starú odpoveď PostgreSQL vo formáte `md5(md5(password || user) || salt)`.

### Logická replikácia

- `ReplMsg`: správy `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) a `HotStandbyFeedback` (`'h'`) v prúde `CopyBoth`; pri kódovaní neobsahujú vonkajšiu značku `CopyData` a `parse` rovnako prijíma iba ich náplň.
- `PgOutputMsg`: správy `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ako aj v2 prúdové transakcie, v3 `BeginPrepare ('b')`/dvojfázové transakcie a v4 rozšírený `StreamAbort`; rozloženie `Prepare` a `StreamPrepare` je rovnaké a obe začínajú `flag`. Od v2 nasleduje po bajtoch značiek `Message`/`Type`/`Relation` priamo `xid` a k dispozícii je aj `parse_in_stream`.
- `PgOutputVersion`: verzie `V1` až `V4`; `StreamAbort` obsahuje vo v2/v3 iba `xid` a `subxid`, zatiaľ čo v4 pridáva `abort_lsn` a `abort_time`; kódovanie a dekódovanie prísne volia rozloženie podľa konkrétnej verzie.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` – štyri typy hodnôt stĺpcov požičiavajúce bajty rámca bez kopírovania
- `PgLsn`: zobrazenie a parsovanie v hexadecimálnom tvare `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` uvádzajú posun od epochy 2000-01-01
