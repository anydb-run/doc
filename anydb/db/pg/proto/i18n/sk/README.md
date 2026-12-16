# anydb_pg_proto

Čistý Rust kódek pre drátový protokol PostgreSQL v3: front-endové a back-endové správy, obojsmerné podanie SCRAM-SHA-256, textové a binárne formáty interoperujúce s `anydb_base::Datum` a kódky `CopyBoth` a `pgoutput` v1–v4 pre logickú replikáciu.

Žiadna závislosť na asynchrónnom runtime-u, žiadne vlastníctvo socketu. Správy priamo požičiavajú prijaté bajty; kódovanie zapisuje do `WireBuf` implementovaného volajúcim, ktorý vrstva siete môže priamo zapísať do poolovaných odosielaných bufferoch a na mieste doplniť štvorbajtovú dĺžku. Rámovanie a zlúčovanie rieši vrstva siete; tento crate iba overuje počet bajtov a parametrov pre každý rám.

Pre rozšírené dotazy sa OID-y parametrov `Parse`, hodnoty parametrov `Bind` a formátové kódy ukladajú inline do bežných veľkostí (8 parametrov, 2 formátové kódy); pre tieto zoznamy sa neposkytuje alokácia v kope pre každú správu. Alokácia v kope sa spúšťa len pri prekročení inline kapacity.

Úvodná fáza podporuje v3.0 až v3.2: dĺžka kľúča pre `CancelRequest` a `BackendKeyData` sa dekoduje z dĺžky na drátovom rozhraní a v3.2 dokáže niesť kľúče od 4 do 256 bajtov. `PG19_PARAMETER_STATUS` obsahuje zoznam štandardných parametrov, ktoré by mal server hlásiť po dokončení úvodnej fázy PG 19.

## Použitie

### Správy a rámy

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametre úvodnej fáky sa požičiavajú z builderu; musia byť v platnosti dovtedy, kým sa dokončí kódovanie
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query a Sync sú dve susedné správy; parser ich extrahuje postupne z toho istého bajtového rezu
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

Pozrite si `examples/wire_round_trip.rs` ako úplný príklad.

Rozkódované výsledky požičiavajú údaje zo vstupných bajtov, preto pred ďalším rozborom musí byť predchádzajúca správa uvoľnená.

### Autentifikácia

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // V produkčnom prostredí pochádza overiteľ z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Pevný nonce zaistí reprodukovateľnosť; servery môžu prejsť na ServerExchange::random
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

Pozrite si `examples/scram_handshake.rs` ako úplný príklad.

## API

### Štart a front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; pole `secret` v `CancelRequest` je požičaný úsek s limitom dĺžky 4 až 256 bajtov. Štartové parametre vystavujú prístupové metódy `user`, `database`, `options` a `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: čísla verzií protokolu; `SslRequest { direct }` označuje priame TLS spojenie, kde prvý bajt je TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametre vyjednávania pri štarte PG 19.
- `StartupParamBuilder`: spája páry parametrov `name\0value`; `StartupParam` požičiava svoj bajtový iterátor.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: určuje, či sa zdieľaný znak `p` parsovanie ako obyčajné/MD5 heslo alebo ako SASL odpoveď.

### Back-end

- `BeMessage`: všetky typy `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: úplný súbor polí `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: päťznakový kód SQLSTATE; bežné stavy sú dostupné ako asociované konštanty; zahŕňa expiráciu transakcie `25P04`, nečinnosť v transakcii `25P03`, nedostupnosť zámkov `55P03`, nečinnosť relácie `57P05`, zlyhanie transakcie `25P02`, mŕtvy cyklus `40P01` a operáciu nepovolenú v aktívnej transakcii `25001`.
- `FieldDescription`: názov stĺpca, OID tabuľky, číslo atribútu, OID typu, šírka, modifikátor typu a formát; `new_array` vytvorí stĺpec jednorozmerného poľa, pričom vracia `None`, ak elementárny typ nemá OID poľa.

### Kódovanie a obmedzenia

- `WireBuf`: rozhranie cieľa kódovania; `Vec<u8>` je predvolmená implementácia; sietová vrstva ho môže implementovať pre bufferi z poolu na odosielanie a tým písať správy priamo do bufferu.
- `MAX_FRAME_LEN`: predvolmený limit rámu 64 MiB; deklaratívna dĺžka presahujúca tento limit sa odmieta.
- `MAX_UNAUTH_FRAME_LEN`: limit rámu 16 KiB pred dokončením autentifikácie, zabraňujúc neautorizovaným pripojeniam rozširovať použitie bufferov.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: horné limity počtu parametrov, počtu stĺpcov výsledkov a počtu prvkov poľa.
- `MAX_SASL_METHOD`: horný limit počtu SASL mechanizmov oznamovaných v jednom žiadaní o autentifikáciu.
- `MAX_STARTUP_PACKET_LEN`: maximálna veľkosť štartovacieho paketu, zodpovedajúca 10000 bajtom PostgreSQL.

### OID typov a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: unifikované mapovanie medzi skalárnymi a polovými OID; priamo využíva `anydb_pg_err::OidMap` a `SqlType` bez nutnosti udržiavať duplicitnú tabuľku polových OID; `typlen` pokrýva typy s fixnou šírkou, `cstring` má hodnotu `-2`, `vector` je typ s premennou dĺžkou.
- `DynamicOidMap`: naučí sa dynamické OID od publikujúceho na základe `Type ('Y')` v replikačnom prúde; podporuje obojsmerné vyhľadávanie podľa OID alebo názvu typu pre `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector`.
- `encode_datum_text`, `encode_datum_binary`: celočíselné hodnoty sa zapisujú cez `itoa` a desetiné čísla cez `zmij` priamo do výstupného buffera.
- `encode_datum_typed`: rozlišuje textový prefix a binárnu `is_cidr` priradzu medzi `inet` a `cidr` na základe typu stĺpca; pridáva offset `+00` k textu `timestamptz`.
- `DecodeBuf`: dekódovanie textového a binárneho formátu; reťazce textu a bajtov sa požičiavajú zo vstupu, zatiaľ čo `numeric`, escapované `bytea`, `vector` a binárne `varbit` sa požičiavajú z interného buffera.
- Pokrýva `bool`, všetky celčíselné šírky, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- `pg_lsn` sa dekoduje do `Uint8` a text `varbit` sa dekoduje do `Text`; ani jeden nemá v `Datum` vyhradenú variantu.
- `infinity` pre `timestamp` a viacrozmerné polia sú mimo vyjadriteľného rozsahu `Datum`; vracia sa chyba `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: textové a binárne formáty pre jednorozmerné polia, ktoré enkódujú každý prvok podľa jeho deklarovaného typu.
- `encode_record_binary`, `decode_record_binary`: binárny rad polí pre anonymný kompozitný `record` (OID 2249); obsahy polí sa ponechávajú tak, ako sú, podľa ich príslušných typov, a polia ako `text[]` sa môžu hniezdiť.
- `encode_record_array_binary`, `decode_record_array_binary`: binárny round-trip pre polia `_record` (OID 2287); hlavička poľa a dĺžka každého prvku sa parsovajú jednotne cez fixnú štruktúru.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: fixné štruktúry `zerocopy` používajúce big-endian `I32`/`U32`; prefíxy polí a kompozitných záznamov sa už nekrájajú manuálne podľa bajtového offsetu.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: štandardné OID konštanty pre `record`, `_record` a `unknown`; parametre `unknown` sa viažu ako text v textovom aj binárnom formáte.

### SCRAM a MD5

- `ServerSecret`: parsovanie, generovanie a výpis `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klient aj server aplikujú SASLprep (RFC 4013) na heslo pred PBKDF2; ak normalizácia nie je možná, použijú sa surové bajty, čo je v súlade s PostgreSQL.
- `ServerExchange`: trojkrokový serverový handshake; `client_first` vráti `server-first-message`, `client_final` overí dôkaz a vráti `server-final-message`.
- `ClientExchange`: klientsky handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: vytvára staršiu odpoveď PostgreSQL vo formáte `md5(md5(password || user) || salt)`.

### Logická replikácia

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), a `HotStandbyFeedback` (`'h'`) v prúde `CopyBoth`; kódovanie vynecháva vonkajší označovač `CopyData` a `parse` rovnako prijíma payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, okrem toho streamovacie transakcie v2, dvojfázové `BeginPrepare ('b')` v3 a rozšírený `StreamAbort` v4; `Prepare` a `StreamPrepare` zdieľajú rovnakú štruktúru, obe začínajúce parametrom `flag`. Od verzie v2 streamovacie transakcie umiestňujú `xid` hneď za značkujúcim bajtom `Message`/`Type`/`Relation` a je poskytnutá funkcia `parse_in_stream`.
- `PgOutputVersion`: od `V1` až po `V4`; `StreamAbort` obsahuje iba `xid` a `subxid` v v2/v3, v4 pridáva `abort_lsn` a `abort_time`; kódovanie aj dekodovanie prísne vyberajú rozloženie podľa verzie.
- `TupleData`, `TupleValue`, `OldTuple`: pôžička bajtov rámu bez kopírovania pre štyri typy hodnôt stĺpcov `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: zobrazenie a parsovanie vo formáte `X/YYYYYYYY` v šestnástkovej sústave; `PG_EPOCH_UNIX_MICRO` a `PG_EPOCH_UNIX_DAY` poskytujú posuny od epochy 2000-01-01.
