# anydb_pg_proto

Kodek v čistém Rustu pro protokolové rozhraní PostgreSQL v3: zprávy pro front-end i back-end, dvousměrné SCRAM-SHA-256 handshake, textové i binární formáty spolupracující s `anydb_base::Datum` a kodeky `CopyBoth` a `pgoutput` v1–v4 pro logickou replikaci.

Bez závislosti na asynchronním runtimu, bez ownership socketu. Zprávy přímo zapůjčují přijaté bajty; kódování zapisuje do `WireBuf` implementovaného volající stranou, které síťová vrstva může zapsat přímo do poolovaných odesílacích bufferů a in-place doplnit čtyřbajtovou délku. Framing a seskupování řeší síťová vrstva; tento crate jen ověřuje počty bajtů a parametrů pro každý rám.

U rozšířených dotazů se OIDy parametrů `Parse`, hodnoty parametrů `Bind` a kódy formátů ukládají inline až do běžných velikostí (8 parametrů, 2 kódy formátů); pro tyto seznamy se neprovádí žádná alokace na heapu pro každou zprávu. Alokace na heapu nastane až při překročení inline kapacity.

Fáze spuštění podporuje v3.0 až v3.2: délka klíče pro `CancelRequest` a `BackendKeyData` se analyzuje z délky v protokolu, a v3.2 unese klíče o velikosti 4 až 256 bajtů. `PG19_PARAMETER_STATUS` uvádí standardní parametry, které by server měl hlásit po dokončení spuštění PG 19.

## Použití

### Zprávy a rámy

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametry spuštění se zapůjčují od builderu; musí zůstat živé až do dokončení kódování
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query a Sync jsou dvě sousední zprávy; parser je extrahuje po sobě ze stejného bajtového řetězce
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Rozšířené celá čísla používají pevný OID a big-endian binární formát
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

Viz `examples/wire_round_trip.rs` pro úplný příklad.

Dekódovaná data odkazují na vstupní bajty, proto musí být předchozí zpráva uvolněna před dalším parsováním.

### Autentizace

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // V produkčním prostředí pochází verifier z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Pevný nonce zajišťuje reprodukovatelnost; servery mohou přepnout na ServerExchange::random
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

Viz `examples/scram_handshake.rs` pro úplný příklad.

## API

### Start a front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; v `CancelRequest` je `secret` borrowed slice s omezením délky 4 až 256 bajtů. Parametry startupu nabízejí přístupové metody `user`, `database`, `options` a `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: čísla verzí protokolu; `SslRequest { direct }` označuje přímé TLS připojení, kde je první bajt TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametry vyjednávání startupu PG 19.
- `StartupParamBuilder`: propojuje parametrické páry `name\0value`; `StartupParam` zapůjčuje svůj byteový iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: určuje, zda se sdílená značka `p` parsovaná jako prosté/MD5 heslo nebo jako SASL odpověď.

### Back-end

- `BeMessage`: všechny varianty: `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletní sada polí `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: pätibytové SQLSTATE; běžné podmínky jsou k dispozici jako asociované konstanty; zahrnuje časový limit transakce `25P04`, časový limit nečinnosti v transakci `25P03`, nedostupnost zámku `55P03`, časový limit nečinné relace `57P05`, neúspěšnou transakci `25P02`, deadlock `40P01` a operaci zakázanou v aktivní transakci `25001`.
- `FieldDescription`: název sloupce, OID tabulky, číslo atributu, OID typu, šířka, modifikátor typu a formát; `new_array` vytvoří sloupec jednorozměrného pole, vrací `None`, pokud typ elementu nemá OID pole.

### Kódování a limity

- `WireBuf`: rozhraní cíle kódování; `Vec<u8>` je výchozí implementace; síťová vrstva ho může implementovat pro poolované odesílací buffery, aby psala zprávy přímo do bufferu.
- `MAX_FRAME_LEN`: výchozí omezení 64 MiB na rámec; deklarovaná délka přesahující tuto hranici je zamítnuta.
- `MAX_UNAUTH_FRAME_LEN`: omezení 16 KiB na rámec před dokončením autentizace, které zabraňuje neautentizovaným připojením v rozšiřování využití bufferu.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: horní limity pro počet parametrů, počet sloupců výsledku a počet prvků pole.
- `MAX_SASL_METHOD`: horní limit pro počet SASL mechanismů oznamovaných v jedné autentizační žádosti.
- `MAX_STARTUP_PACKET_LEN`: Maximální velikost startovacího paketu, odpovídající 10 000 bajtům PostgreSQL.

### OID typů a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: unifikované mapování mezi OID skalárních a polí, přímo využívající `anydb_pg_err::OidMap` a `SqlType` bez udržování duplicity tabulky OID polí; `typlen` pokrývá typy s pevnou šířkou, `cstring` je `-2`, `vector` je proměnné délky.
- `DynamicOidMap`: učí dynamické OID od publikátora na základě `Type ('Y')` v replikačním proudu; podporuje obojsměrné vyhledávání podle OID nebo názvu typu pro `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector`.
- `encode_datum_text`, `encode_datum_binary`: celá čísla se zapisují přes `itoa` a reálná čísla přes `zmij` přímo do výstupního bufferu.
- `encode_datum_typed`: rozlišuje textový prefix a binární přepínač `is_cidr` mezi `inet` a `cidr` podle typu sloupce; k textu `timestamptz` připojí offset `+00`.
- Textové i binární dekódování; textové a binární řetězce se půjčují z vstupu, zatímco `numeric`, escapovaný `bytea`, `vector` a binární `varbit` se půjčují z interního bufferu.
- Pokrývá `bool`, všechny celočíselné šířky, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- `pg_lsn` se dekóduje do `Uint8` a textový `varbit` se dekóduje do `Text`; žádný z nich nemá v `Datum` vlastní variantu.
- `infinity` pro `timestamp` a vírozměrná pole přesahují rozsah vyjádřitelný v `Datum`; vrací se chyba `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: textové a binární formáty pro jednorozměrná pole; každý prvek se kóduje podle svého deklarového typu.
- `encode_record_binary`, `decode_record_binary`: binární posloupnost polí pro anonymní kompozitní `record` (OID 2249); obsah polí se zachovává beze změny dle jejich typů a pole jako `text[]` se mohou vnořovat.
- `encode_record_array_binary`, `decode_record_array_binary`: binární round-trip pro pole `_record` (OID 2287); hlavička pole i délka každého prvku se parsojí jednotně pomocí struktury pevné velikosti.
- Struktury pevné velikosti v režimu `zerocopy` využívající big-endian `I32`/`U32`; prefixy polí i kompozitních záznamů se již neřízou ručně podle bajtového posunu.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardní konstanty OID pro `record`, `_record` a `unknown`; parametry `unknown` se vazují jako text v textovém i binárním formátu.

### SCRAM a MD5

- Parsování, generování a vydání `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klient i server aplikují na heslo SASLprep (RFC 4013) před PBKDF2; pokud normalizace není možná, použijí se surové bajty, v souladu s PostgreSQL.
- Třífázové serverové handshake; `client_first` vrací `server-first-message`, `client_final` ověří důkaz a vrátí `server-final-message`.
- Klientské handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: vytvoří starou odpověď PostgreSQL ve formátu `md5(md5(password || user) || salt)`.

### Logická replikace

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) a `HotStandbyFeedback` (`'h'`) v toku `CopyBoth`; kódování vynechává vnější značku `CopyData` a `parse` rovněž přijímá datový obsah.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, k tomu v2 proudové transakce, v3 `BeginPrepare ('b')`/dvoufázové a rozšířené v4 `StreamAbort`; `Prepare` a `StreamPrepare` sdílejí stejnou strukturu, oba začínají značkou `flag`. Od v2 dále proudové transakce umísťují `xid` ihned za bajt značky `Message`/`Type`/`Relation` a k dispozici je `parse_in_stream`.
- `PgOutputVersion`: `V1` až `V4`; `StreamAbort` v v2/v3 nese pouze `xid` a `subxid`, v4 přidává `abort_lsn` a `abort_time`; kódování i dekodování přísně volí strukturu podle verze.
- `TupleData`, `TupleValue`, `OldTuple`: půjčování bajtů rámu bez kopírování pro čtyři typy hodnot sloupců `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: zobrazení a parsování v šestnáctkovém tvaru `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` a `PG_EPOCH_UNIX_DAY` poskytují posuny od epochy 2000-01-01.
