# anydb_pg_proto

Čistě rustový enkodér/dekodér drátového protokolu PostgreSQL v3: zprávy pro front-end i back-end, obousměrné handshake SCRAM-SHA-256, textový a binární formát napojený na `anydb_base::Datum` a kódování/dekódování `CopyBoth` a `pgoutput` v1–v4 potřebné pro logickou replikaci.

Nezávisí na asynchronním runtime a nedrží socket. Zprávy přímo přebírají přijaté bajty; při kódování se zapisuje do `WireBuf` implementovaného volajícím, takže síťová vrstva může přímo zapisovat do vyhrazených odesílacích bloků a na místě doplňovat čtyřbytekovou délku. Fragmentaci a spojování paketů zajišťuje síťová vrstva; tento crate pouze ověřuje počet bajtů v jednotlivých rámcích a počet parametrů.

OID parametrů v `Parse` rozšířeného dotazu, hodnoty parametrů v `Bind` a kódy formátů se při běžném rozsahu ukládají přímo inline (8 parametrů, 2 kódy formátů); pro tyto seznamy se u každé zprávy nealokuje samostatná paměť na heapu. Na heap se přechází až při překročení inline kapacity.

Počáteční fáze podporuje verze v3.0 až v3.2: délka klíče v `CancelRequest` a `BackendKeyData` se analyzuje podle délky v drátovém formátu; v3.2 může nést klíč o délce 4 až 256 bajtů. `PG19_PARAMETER_STATUS` uvádí standardní parametry, které má být po dokončení spuštění PG 19 vráceno.

## Použití

### Zprávy a snímky

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametry spuštění jsou odkazované z builderu; musí zůstat živé do dokončení kódování
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Dotaz a Sync jsou dvě sousední zprávy; parser je postupně odebírá ze stejného bloku bajtů
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Rozšířená celá čísla používají pevný OID a big-endian binární formát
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

Výsledek dekódování odkazuje na vstupní bajty, proto je třeba před dalším dekodováním zahořit předchozí zprávu.

### Ověření

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ve skutečném nasazení pochází verifier z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Pevný nonce usnadňuje reprodukovatelnost; server může namísto něj použít ServerExchange::random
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

## Rozhraní

### Spuštění a frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` v `CancelRequest` je odkazovací řez s délkou omezenou na 4 až 256 bajtů. Parametry spuštění poskytují přístupové metody `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: čísla verzí protokolu; `SslRequest { direct }` označuje přímé TLS spojení, kde první bajt je TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametry dohody při spuštění v PG 19.
- `StartupParamBuilder`: skládá parametrické dvojice `name\0value`; `StartupParam` iteruje nad jejich bajty odkazováním.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: podle sdílené značky `p` určuje, zda se odpověď parsuje jako heslo v otevřeném textu/MD5 nebo jako SASL odpověď.

### Backend

- `BeMessage`: všechny varianty `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletní pole `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: pětibajtový SQLSTATE; běžné podmínky jsou k dispozici jako asociované konstanty. Obsahuje čerpací limit transakce `25P04`, čerpací limit nečinné transakce `25P03`, nedostupnost zámku `55P03`, čerpací limit nečinné relace `57P05`, selhání transakce `25P02`, deadlock `40P01` a zakázaná operace v rámci aktivní transakce `25001`.
- `FieldDescription`: název sloupce, OID tabulky, číslo atributu, OID typu, šířka, modifikátor typu a formát; `new_array` vytváří sloupec jednorozměrného pole, pokud typ prvku nemá OID pole, vrací `None`.

### Kódování a omezení

- `WireBuf`: rozhraní cíle kódování, výchozí implementací je `Vec<u8>`; síťová vrstva ho může implementovat pro poolované odesílací bloky a tím zapisovat zprávy přímo do odesílacích bloků.
- `MAX_FRAME_LEN`: výchozí horní mez jednoho snímku 64 MiB; deklarovatelná délka překračující mez bude odmítnuta.
- `MAX_UNAUTH_FRAME_LEN`: horní mez jednoho snímku před dokončením ověření 16 KiB, aby se zabránilo nadměrnému rozšiřování vyrovnávací paměti u neověřených spojení.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: horní meze počtu parametrů, výsledných sloupců a prvků pole.
- `MAX_SASL_METHOD`: horní mez počtu SASL mechanismů oznámených v jednom požadavku na ověření.
- `MAX_STARTUP_PACKET_LEN`: horní limit velikosti startovního paketu, shodný s hodnotou 10000 bajtů v PostgreSQL.

### OID typů a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: jednotné mapování skalárních a poleových OID; přímo využívá `anydb_pg_err::OidMap` a `SqlType` a neudržuje duplicitní tabulku poleových OID; `typlen` přepisuje pevně šířkové typy, `cstring` má hodnotu `-2`, `vector` je proměnně dlouhý.
- `DynamicOidMap`: na základě `Type ('Y')` v replikačním toku učí dynamická OID publikující strany; obousměrné vyhledávání `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector` podle OID nebo názvu typu.
- `encode_datum_text`, `encode_datum_binary`: celá čísla se pomocí `itoa` a desetinná čísla pomocí `zmij` zapisují přímo do výstupní vyrovnávací paměti.
- `encode_datum_typed`: podle typu sloupce rozlišuje textový prefix a binární příznak `is_cidr` pro `inet` a `cidr`; u textové reprezentace `timestamptz` přidává posun `+00`.
- `DecodeBuf`: dekódování textu a binárních dat; text a řetězce bajtů odkazují na vstup, zatímco `numeric`, escape-ovaný `bytea`, `vector` a binární `varbit` využívají interní vyrovnávací paměť.
- Přepisuje `bool`, všechny šířky celých čísel, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- `pg_lsn` se dekóduje jako `Uint8` a textová reprezentace `varbit` jako `Text`; oba typy nemají v `Datum` samostatnou variantu.
- `infinity` u `timestamp` a vícerozměrná pole nespadají do rozsahu reprezentace `Datum`, vrací se chyba `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: textové a binární formáty jednorozměrných polí, kde se každý prvek kóduje podle deklarovaného typu.
- `encode_record_binary`, `decode_record_binary`: binární posloupnost polí anonymního složeného typu `record` (OID 2249); náplň polí se ponechává beze změny podle jejich typu, lze do nich vkládat pole jako `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: binární přenos pole `_record` (OID 2287); hlavička pole a délka každého prvku se jednotně analyzují pomocí struktury s pevnou délkou.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktury s pevnou délkou pro `zerocopy`, používající big-endian `I32`/`U32`; prefixy polí a složených záznamů již není nutné ručně řezat podle bajtových posunů.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardní konstanty OID pro `record`, `_record` a `unknown`; parametr `unknown` se v textovém i binárním formátu váže jako text.

### SCRAM a MD5

- `ServerSecret`: parsování, generování a výstup `SCRAM-SHA-256$<počet iterací>:<sůl>$<StoredKey>:<ServerKey>`.
- Klient i server před aplikací PBKDF2 zpracují heslo pomocí SASLprep (RFC 4013); pokud normalizace není možná, použijí se původní bajty, stejně jako v PostgreSQL.
- `ServerExchange`: třífázové navázání spojení na straně serveru; `client_first` vrací `server-first-message`, `client_final` ověří důkaz a vrátí `server-final-message`.
- `ClientExchange`: navázání spojení na straně klienta; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generuje starší odpověď PostgreSQL ve tvaru `md5(md5(password || user) || salt)`.

### Logická replikace

- `ReplMsg`: na toku `CopyBoth` zahrnuje `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) a `HotStandbyFeedback` (`'h'`); při kódování neobsahuje vnější značku `CopyData` a `parse` rovněž přijímá pouze její náplň.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, dále tokové transakce v2, `BeginPrepare ('b')`/dvoufázové transakce v3 a rozšíření `StreamAbort` v4; rozvržení `Prepare` a `StreamPrepare` je shodné, oba začínají `flag`. Od v2 následuje za značkovými bajty `Message`/`Type`/`Relation` u tokových transakcí přímo `xid` a je k dispozici `parse_in_stream`.
- `PgOutputVersion`: `V1` až `V4`; `StreamAbort` obsahuje ve v2/v3 pouze `xid` a `subxid`, v4 přidává `abort_lsn` a `abort_time`; kódování i dekódování striktně volí rozvržení podle verze.
- `TupleData`, `TupleValue`, `OldTuple`: čtyři typy hodnot sloupců `'n'`, `'u'`, `'t'`, `'b'` zapůjčují bajty rámce bez kopírování.
- `PgLsn`: hexadecimální zobrazení a analýza ve formátu `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` a `PG_EPOCH_UNIX_DAY` uvádějí posun od epochy 2000-01-01.
