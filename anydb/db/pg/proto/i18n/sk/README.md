# anydb_pg_proto

Čistá Rustová implementácia kódeku PostgreSQL v3 dratového protokolu: podporuje frontendové aj backendové správy, obojsmerné SCRAM-SHA-256 handshake, textový a binárny formát na interakciu s `anydb_base::Datum`, ako aj kódek `CopyBoth` a `pgoutput` v1–v4 pre logickú replikáciu.

Bez závislosti od asynchrónneho runtime, neudržiava vlastníctvo socketu. Správy priamo požičiavajú prijaté bajty; enkódovanie zapisuje do `WireBuf` implementovaného volajúcim, sieťová vrstva ho môže priamo zapišať do poolovaného odberného bufferu a na mieste doplniť štvorbajtové dĺžkové pole. Rámovanie a spájanie správ rieši sieťová vrstva; tento crate overuje iba počet bajtov a počet parametrov v každom rámci.

Pre rozšírené dotazy sa OID parametrov v `Parse`, hodnoty parametrov a formátové kódy v `Bind` skladujú inline v bežnom rozmere (8 parametrov, 2 formátové kódy); tieto zoznamy sa pre každú správu nepriradzujú v kope. Kopové priradenie sa spustí až po prekročení inline kapacity.

Fáza spúšťania podporuje v3.0 až v3.2: dĺžka kľúča v `CancelRequest` a `BackendKeyData` sa odvodňuje z dĺžky na drate, v3.2 znesie kľúč o dĺžke 4 až 256 bajtov. `PG19_PARAMETER_STATUS` uvádza štandardné parametre, ktoré má server nahlásiť po dokončení spúšťania PG 19.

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
  // Spúšťacie parametre sú požičané z buildera; musia zostať nažive do dokončenia enkódovania
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query a Sync sú dve susediace správy; parsovateľ ich sekvenčne extrahuje z rovnakého bajtového rezu
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Rozšírené celé čísla používajú fixné OID a big-endian binárny formát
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

Kompletný príklad nájdete v `examples/wire_round_trip.rs`.

Výsledky dekodovania sú požičané z vstupných bajtov, preto pred ďalším parsovaním musí byť predchádzajúca správa zlikvidovaná.

### Autentifikácia

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // V produkčnom prostredí pochádzajú overovatelia z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fixný nonce zabezpečuje reprodukovateľnosť; server môže prepnúť na ServerExchange::random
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

Kompletný príklad nájdete v `examples/scram_handshake.rs`.

## API

### Štart a front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` v `CancelRequest` je požičaný rezc s dĺžkovým limitom 4 až 256 bajtov. Spúšťacie parametre ponúkajú prístupové metódy pre `user`, `database`, `options` a `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: verzie dratového protokolu; `SslRequest { direct }` označuje priame TLS pripojenie, jeho prvý bajt je TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametre vyjednávania pri štarte PG 19.
- `StartupParamBuilder`: spája parametrické páry `name\0value`; `StartupParam` požičiava jeho bajtový iterátor.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: určuje, či sa zdieľaná značka `p` interpretuje ako jasné/MD5 heslo alebo SASL odpoveď.

### Back-end

- `BeMessage`: obsahuje všetky `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletné polia `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: päťbajtový SQLSTATE; bežné podmienky sú k dispozícii ako asociované konštanty; zahŕňa pretečenie času transakcie `25P04`, pretečenie času nečinné transakcie `25P03`, nedostupnosť zámocku `55P03`, pretečenie času nečinného pripojenia `57P05`, zlyhanie transakcie `25P02`, mŕtvy záber `40P01`, ako aj operácie zakázané v aktívnej transakcii `25001`.
- `FieldDescription`: názov stĺpca, OID tabuľky, číslo vlastnosti, OID typu, šírka, typový modifikátor a formát; `new_array` vytvorí stĺpec jednorozmerného poľového zoznamu, ak typ prvkov nemá OID poľového zoznamu, vráti `None`.

### Kódovanie a obmedzenia

- `WireBuf`: cieľové rozhranie pre enkódovanie; `Vec<u8>` je predvolená implementácia; sieťová vrstva môže pre poolovaný odberný buffer implementovať toto rozhranie a zapisovať správy priamo do bufferu.
- `MAX_FRAME_LEN`: predvolený limit na rám 64 MiB; deklarovaná dĺžka presahujúca tento limit bude odmietnutá.
- `MAX_UNAUTH_FRAME_LEN`: limit na rám 16 KiB pred dokončením autentifikácie, zabráni zväčšeniu využitia bufferu pri neautentifikovanom pripojení.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: horné hranice počtu parametrov, počtu výsledných stĺpcov a počtu prvkov poľového zoznamu.
- `MAX_SASL_METHOD`: horná hranica počtu SASL mechanizmov ohlásených v jednom žiadaní o autentifikáciu.
- `MAX_STARTUP_PACKET_LEN`: maximálna veľkosť spúšťacieho balíka, v súlade s 10 000 bajtmi PostgreSQL.

### OID typov a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: jednotná mapa medzi OID skalárov a OID poľových zoznamov, bezprostredne reálne `anydb_pg_err::OidMap` a `SqlType`, bez potreby udržiavať duplicitnú tabuľku OID poľových zoznamov; `typlen` pokrýva typy pevnej dĺžky, `cstring` je `-2`, `vector` je premenlivá dĺžka.
- `DynamicOidMap`: Na základe správy `Type ('Y')` v replikačnom prúde sa dynamické OID načítajú od vydavateľa; podporuje sa obojsmerné vyhľadávanie podľa OID alebo názvu typu pre `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector`.
- `encode_datum_text`, `encode_datum_binary`: Celé čísla sa zapisujú priamo do výstupného buffera cez `itoa`, kedy čísla s pohyblivou desatinnou čiarkou cez `zmij`.
- `encode_datum_typed`: Podľa typu stĺpca rozlišuje textové prefixy `inet` a `cidr` ako aj binárny príznak `is_cidr`; textovému formátu `timestamptz` pripája časové posun `+00`.
- `DecodeBuf`: Textové aj binárne dekódovanie; text a bajtové reťazce sa požičiavajú zo vstupu, zatiaľ `numeric`, escapeovane kódovaný `bytea`, `vector` a binárny `varbit` sa požičiavajú z interného buffera.
- Zahŕňa `bool`, všetky šírky celých čísel, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- `pg_lsn` sa dekoduje do `Uint8`, textový `varbit` do `Text`; žiadny z dvoch nemá vo `Datum` vyhradenú variantu.
- Hodnota `infinity` typu `timestamp` aj viacrozmerné pole presahujú rozsah, ktorý dokáže `Datum` reprezentovať; vráti sa chyba `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Textový aj binárny formát jednorozmerného poľa, pričom každý prvok sa kóduje podľa typu deklarovaného pre daný prvok.
- `encode_record_binary`, `decode_record_binary`: Binárna séria polí anonymného zloženého typu `record` (OID 2249); náplň každého poľa sa zachováva v pôvodnom tvare podľa jeho typu, pole ako `text[]` možno hĺbkovo vnášať.
- `encode_record_array_binary`, `decode_record_array_binary`: Binárna tam a späť pre pole `_record` (OID 2287); hlavička poľa aj dĺžka každého prvku sa jednotne analyzujú cez štruktúru s pevnou veľkosťou.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` štruktúry s pevnou veľkosťou používajúce big-endian `I32`/`U32`; prefixy polí a zložených záznamov sa už neručne krájajú cez bajtové posuny.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Štandardné OID konštanty pre `record`, `_record` a `unknown`; parameter `unknown` sa v textovom aj binárnom formáte viaže na text.

### SCRAM a MD5

- `ServerSecret`: Analyzuje, generuje a vypisuje hodnotu `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klient aj server pred výpočtom PBKDF2 aplikujú na heslo normalizáciu SASLprep (RFC 4013); ak normalizácia nie je možná, použijú sa pôvodné bajty, v súlade s chovaním PostgreSQL.
- `ServerExchange`: Trojkrokové handshakovanie na strane servera; `client_first` vráti `server-first-message`, `client_final` overí dôkaz a vráti `server-final-message`.
- `ClientExchange`: klientsky handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Generuje odpoveď `md5(md5(password || user) || salt)` zo starších verzií PostgreSQL.

### Logická replikácia

- `ReplMsg`: Na prúde `CopyBoth` správy `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) a `HotStandbyFeedback` (`'h'`); pri kódovaní sa vynecháva vonkajšia značka `CopyData`, `parse` rovnako akceptuje aj takúto náplň.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ako aj tokové transakcie v2, `BeginPrepare ('b')`/dvojstupňové potvrdenie v3 a rozšírený `StreamAbort` v4; `Prepare` a `StreamPrepare` zdieľajú rovnaký layout a obe začínajú polom `flag`. Od v2 tokové transakcie umiestňujú `xid` hneď za bajty značiek `Message`/`Type`/`Relation` a poskytujú `parse_in_stream`.
- `PgOutputVersion`: `V1` až `V4`; `StreamAbort` vo v2/v3 nese iba `xid` a `subxid`, v4 sa pridávajú `abort_lsn` a `abort_time`; kódovanie aj dekódovanie si layout prísne vyberajú podľa verzie.
- `TupleData`, `TupleValue`, `OldTuple`: Null-copy požičiavanie bajtov rámica pre štyri typy hodnôt stĺpca `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: Hexadecimálne zobrazenie a analýza formátu `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` a `PG_EPOCH_UNIX_DAY` poskytujú posun oproti ére 2000-01-01.
