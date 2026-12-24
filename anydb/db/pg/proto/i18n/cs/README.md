# anydb_pg_proto

Čistě v Rustu implementovaný enkodér/dekodér linkového protokolu PostgreSQL v3: podporuje zprávy front-endu i back-endu, obousměrné SCRAM-SHA-256 handshake, textové i binární formáty interoperabilní s `anydb_base::Datum` a enkodéry/dekodéry `CopyBoth` a `pgoutput` v1–v4 pro logickou replikaci.

Nezávisí na asynchronním runtime a nevlastní socket. Zprávy přímo přebírají přijaté bajty; při kódování se zapisuje do `WireBuf` implementovaného volajícím, síťová vrstva ho může přímo zapřít do poolované odesílací vyrovnávací paměti a na místě doplnit čtyřbytečné pole délky. Framování a slučování zajišťuje síťová vrstva; tento crate pouze ověřuje počet bajtů a parametrů v každém rámci.

U rozšířených dotazů jsou OID parametrů v `Parse`, hodnoty parametrů a kódy formátů v `Bind` uloženy inline pro běžné velikosti (8 parametrů, 2 kódy formátů); tyto seznamy se pro každou zprávu nealokují na heapu. Heapová alokace se spustí pouze při překročení inline kapacity.

Fáze inicializace podporuje v3.0 až v3.2: délka klíče v `CancelRequest` a `BackendKeyData` se odvozuje z délky přenesené v protokolu; v3.2 zvládne klíč o délce 4 až 256 bajtů. `PG19_PARAMETER_STATUS` uvádí standardní parametry, které by měl server hlásit po dokončení inicializace PG 19.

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
  // Parametry inicializace přebírají z builderu; musí zůstat platné až do dokončení kódování
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query a Sync jsou dvě sousední zprávy; parser je postupně extrahuje ze stejného řezu bajtů
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Rozšířená celá čísla používají pevné OID a big-endianový binární formát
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

Úplný příklad najdete v `examples/wire_round_trip.rs`.

Výsledek dekódování si vypůjčuje data ze vstupních bajtů, proto je nutné před dalším parsováním předchozí zprávu zahodit.

### Autentizace

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ve produkčním prostředí pochází ověřovatel z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Pevný nonce zaručuje reprodukovatelnost; server lze přepnout na ServerExchange::random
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

Úplný příklad najdete v `examples/scram_handshake.rs`.

## API

### Start a front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` v `CancelRequest` je vypůjčený řez s délkou omezenou na 4 až 256 bajtů. Parametry spuštění poskytují přístupy k `user`, `database`, `options` a `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: verze protokolu; `SslRequest { direct }` označuje přímé TLS spojení, jehož prvním bajtem je TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametry vyjednávání startupu PG 19.
- `StartupParamBuilder`: skládá dvojice parametrů `name\0value`; `StartupParam` si vypůjčuje jejich iterátor bajtů.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: určuje, zda se sdílená značka `p` rozparsuje jako heslo v prostém textu/MD5, nebo jako odpověď SASL.

### Back-end

- `BeMessage`: obsahuje všechny `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletní pole `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: pětibajtový SQLSTATE; běžné podmínky jsou uvedeny jako související konstanty; patří mezi ně překročení časového limitu transakce `25P04`, překročení časového limitu nečinné transakce `25P03`, nedostupnost zámku `55P03`, překročení časového limitu nečinné relace `57P05`, selhání transakce `25P02`, uzamčení `40P01` a operace zakázané v aktivní transakci `25001`.
- `FieldDescription`: název sloupce, OID tabulky, číslo atributu, OID typu, šířka, typový modifikátor a formát; `new_array` vytváří sloupec jednorozměrného pole a vrací `None`, pokud typ prvků nemá OID pole.

### Kódování a limity

- `WireBuf`: rozhraní pro cíl kódování; výchozí implementací je `Vec<u8>`; síťová vrstva může toto rozhraní implementovat pomocí sdíleného vysílacího bufferu a zapisovat zprávy přímo do něj.
- `MAX_FRAME_LEN`: výchozí horní mez pro každý rámec je 64 MiB; rámec s deklarovanou délkou překračující tuto mez bude odmítnut.
- `MAX_UNAUTH_FRAME_LEN`: horní mez pro každý rámec před dokončením ověření je 16 KiB, což brání neověřenému spojení v nadměrném využití bufferu.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: horní meze pro počet parametrů, počet sloupců výsledku a počet prvků pole.
- `MAX_SASL_METHOD`: horní mez pro počet mechanismů SASL oznámených v jednom požadavku na ověření.
- `MAX_STARTUP_PACKET_LEN`: maximální velikost paketu spuštění, shodná s hodnotou 10000 bajtů v PostgreSQL.

### OID typů a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: jednotné mapování mezi OID skalárů a polí přímo využívá `anydb_pg_err::OidMap` a `SqlType`, takže není třeba udržovat duplicitní tabulku OID polí; `typlen` přepisuje pevně dlouhé typy, `cstring` má hodnotu `-2` a `vector` je proměnně dlouhý.
- `DynamicOidMap`: Na základě zprávy `Type ('Y')` v replikačním toku se učí dynamické OID od publikujícího systému; podporuje dvousměrné vyhledávání podle OID nebo názvu typu pro `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector`.
- `encode_datum_text`, `encode_datum_binary`: Celá čísla se zapisují přímo do výstupního vyrovnávacího prostředku přes `itoa` a čísla s plovoucí řádovou čárkou přes `zmij`.
- `encode_datum_typed`: Podle typu sloupce rozlišuje textové prefixy `inet` a `cidr` oraz binární příznak `is_cidr`; k textu `timestamptz` přikládá posun `+00`.
- `DecodeBuf`: Dekódování textu i binárních dat; text a řetězce bajtů jsou vypůjčeny z vstupu, zatímco `numeric`, escapeovaná `bytea`, `vector` a binární `varbit` jsou vypůjčeny z interního vyrovnávacího prostředku.
- Zahrnuje `bool`, všechny šířky celých čísel, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- `pg_lsn` se dekoduje jako `Uint8` a textový `varbit` jako `Text`; ani jeden z nich nemá ve `Datum` vlastní variantu.
- `infinity` u `timestamp` a vícerozměrná pole přesahují rozsah vyjádřitelný v `Datum`; vrací se chyba `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Textové a binární formáty jednorozměrných polí, kde se jednotlivé prvky kódují postupně podle deklarovaného typu každého z nich.
- `encode_record_binary`, `decode_record_binary`: Binární posloupnost polí pro anonymní složený typ `record` (OID 2249); zatížení jednotlivých polí se ponechává beze změny dle jejich typu a pole jako `text[]` mohou být vnořena.
- `encode_record_array_binary`, `decode_record_array_binary`: Binární přenos dat pro pole `_record` (OID 2287); hlavička pole i délka každého prvku se jednotně analyzují pomocí struktur pevné velikosti.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Struktury pevné velikosti pro `zerocopy` využívající big-endian `I32`/`U32`; prefixy polí a složených záznamů se již neřezou ručně pomocí bajtových posunů.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standardní konstanty OID pro `record`, `_record` a `unknown`; parametr `unknown` je v textovém i binárním formátu svázán s textem.

### SCRAM a MD5

- `ServerSecret`: Parzuje, generuje a vypisuje `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klient i server před provedením PBKDF2 aplikují na heslo normalizaci SASLprep (RFC 4013); pokud normalizace selže, vrátí se k původním bajtům, v souladu s chováním PostgreSQL.
- `ServerExchange`: Tříkrokové serverové ruční podání; `client_first` vrátí `server-first-message` a `client_final` ověří důkaz a vrátí `server-final-message`.
- Klientské handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Generuje odpověď ve formátu `md5(md5(password || user) || salt)` pro starší verze PostgreSQL.

### Logická replikace

- `ReplMsg`: Na toku `CopyBoth` zahrnuje `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) a `HotStandbyFeedback` (`'h'`); při kódování se vynechává vnější značka `CopyData` a `parse` tuto zátěž rovněž přijímá.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, dále tokové transakce ve v2, `BeginPrepare ('b')`/dvoustupňové potvrzení ve v3 a v4 rozšířený `StreamAbort`; `Prepare` a `StreamPrepare` sdílejí stejné uspořádání a oba začínají `flag`. Od v2 jsou u tokových transakcí `xid` umístěny hned za bajty značek `Message`/`Type`/`Relation` a k dispozici je `parse_in_stream`.
- `PgOutputVersion`: `V1` až `V4`; `StreamAbort` ve v2/v3 nese pouze `xid` a `subxid`, v4 se přidává `abort_lsn` a `abort_time`; kódování i dekódování vybírají uspořádání striktně podle verze.
- `TupleData`, `TupleValue`, `OldTuple`: Zero-copy vypůjčení bajtů rámce pro čtyři typy hodnot sloupců `'n'`, `'u'`, `'t'` a `'b'`.
- `PgLsn`: Zobrazení a parsování formátu `X/YYYYYYYY` v hexadecimálním tvaru; `PG_EPOCH_UNIX_MICRO` a `PG_EPOCH_UNIX_DAY` poskytují posuny vzhledem k epoše 2000-01-01.
