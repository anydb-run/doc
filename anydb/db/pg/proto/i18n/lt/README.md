# anydb_pg_proto

Grynas Rust koduotuvas ir dekoduotuvas, skirtas PostgreSQL v3 protokolo laidinei: front-end ir back-end pranešimai, dvikryptis SCRAM-SHA-256 rankos paspaudimas, tekstiniai ir binariniai formatai, sujungti su `anydb_base::Datum`, bei loginei replikacijai reikalingi `CopyBoth` ir `pgoutput` v1–v4 koduotuvai ir dekoduotuvai.

Ne priklauso nuo asinchroninės vykdymo aplinkos ir nelaiko socket. Pranešimai tiesiogiai pasiskolina gautus baitus; koduojant duomenys įrašomi į kviėjo įgyvendintą `WireBuf`, o tinklo sluoksnis gali tiesiogiai rašyti į pulkuojamus siuntimo blokus ir vietoje papildyti keturių baitų ilgį. Fragmentavimą ir pranešimų sulipimą tvarko tinklo sluoksnis, o šis crate tikrina vieno kadro baitų skaičių ir parametrų kiekį.

Plėtinių užklausų `Parse` parametrų OID, `Bind` parametrų reikšmės ir formato kodai esant įprastam kiekiui laikomi tiesiogiai įterptuose laukuose (8 parametrai, 2 formato kodai), todėl kiekvienam pranešimui šiems sąrašams atskirai krūva neskiriama; tik viršijus įterptą talpą grįžtama prie krūvos.

Pradžios etape palaikomos versijos nuo v3.0 iki v3.2: `CancelRequest` ir `BackendKeyData` raktų ilgis suprantamas pagal laidinėlės ilgį, o v3.2 raktas gali būti nuo 4 iki 256 baitų. `PG19_PARAMETER_STATUS` nurodo standartinius parametrus, kuriuos reikia grąžinti baigus PG 19 paleidimą.

## Naudojimas

### Pranešimai ir kadrai

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Paleidimo parametrai pasiskolina builder; iki baigiant kodavimą jis turi išlikti gyvas
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Užklausa ir Sync yra du gretimi pranešimai, todėl analizatorius juos nuosekliai išskiria iš to paties baitų segmento
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Plėtiniai sveikieji skaičiai naudoja fiksuotus OID ir big-endian binarinį formatą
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

Pilnas pavyzdys pateiktas `examples/wire_round_trip.rs`.

Dekodavimo rezultatas pasiskolina įvesties baitus, todėl prieš kitą analizavimą ankstesnis pranešimas turi būti atmestas.

### Autentifikavimas

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Realioje diegimo aplinkoje verifier gaunamas iš pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksuotas nonce palengvina atkūrimą; serveris gali naudoti ServerExchange::random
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

Pilnas pavyzdys pateiktas `examples/scram_handshake.rs`.

## Sąsajos

### Paleidimas ir front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` laukas `secret` yra pasiskolinta skiltis, ilgio riba – nuo 4 iki 256 baitų. Paleidimo parametrai suteikia prieigą prie `user`, `database`, `options` ir `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolo versijos numeriai; `SslRequest { direct }` žymi tiesioginį TLS ryšį, kai pirmasis baitas jau yra TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 paleidimo derinimo parametrai.
- `StartupParamBuilder`: jungia `name\0value` parametrų poras; `StartupParam` pasiskolina jų baitų iteratorių.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: nurodo, ar bendras `p` žymeklis interpretuojamas kaip tekstinis/MD5 slaptažodis ar SASL atsakymas.

### Back-end

- `BeMessage`: visi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: visi laukai `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: penkių baitų SQLSTATE; dažniausiai pasitaikančios sąlygos pateikiamos susietomis konstantomis: transakcijos laukimo laikas `25P04`, neaktyvios transakcijos laukimo laikas `25P03`, užraktas nepasiekiamas `55P03`, neaktyvios sesijos laukimo laikas `57P05`, nepavykusi transakcija `25P02`, aklavietė `40P01` ir veikiančioje transakcijoje draudžiama operacija `25001`.
- `FieldDescription`: stulpelio pavadinimas, lentelės OID, atributo numeris, tipo OID, plotis, tipo modifikatorius ir formatas; `new_array` sukuria vienmačio masyvo stulpelį, o jei elemento tipas neturi masyvo OID, grąžinama `None`.

### Kodavimas ir apribojimai

- `WireBuf`: kodavimo tikslų sąsaja; `Vec<u8>` yra numatytasis įgyvendinimas. Tinklo sluoksnis gali ją įgyvendinti pulkuojamiems siuntimo blokams, kad pranešimai būtų tiesiogiai rašomi į siuntimo blokus.
- `MAX_FRAME_LEN`: numatytasis vieno kadro dydžio viršutinis limitas – 64 MiB; jei deklaruotas ilgis viršija šį limitą, užklausa atmetama.
- `MAX_UNAUTH_FRAME_LEN`: vieno kadro dydžio viršutinis limitas iki autentifikavimo – 16 KiB, kad neautentifikuotas ryšys negalėtų pernelyg išplėsti buferio.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametrų, rezultatų stulpelių ir masyvo elementų skaičiaus viršutiniai limitai.
- `MAX_SASL_METHOD`: didžiausias SASL mechanizmų skaičius, kurį galima paskelbti vienoje autentifikavimo užklausoje.
- `MAX_STARTUP_PACKET_LEN`: pradinio paketo dydžio viršutinė riba, atitinkanti PostgreSQL 10000 baitų.

### Tipų OID ir Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: vieningas skaliarinių ir masyvų OID atvaizdavimas, tiesiogiai naudojamas `anydb_pg_err::OidMap` ir `SqlType`, be atskiros masyvų OID lentelės; `typlen` apima fiksuoto dydžio tipus, `cstring` yra `-2`, o `vector` – kintamo dydžio.
- `DynamicOidMap`: remdamasi kopijavimo sraute esančiu `Type ('Y')`, išmoksta publikavimo pusės dinamiškus OID ir dvikryptiškai ieško pagal OID arba tipo pavadinimą: `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ir `vector`.
- `encode_datum_text`, `encode_datum_binary`: sveikuosius skaičius įrašo į išvesties buferį naudodama `itoa`, o slankiąją kablelio – `zmij`.
- `encode_datum_typed`: pagal stulpelio tipą atskiria `inet` ir `cidr` tekstinį priešdėlį bei binarinį `is_cidr` flagą; `timestamptz` tekstui pridedamas `+00` poslinkis.
- `DecodeBuf`: tekstinis ir binarinių duomenų dekodavimas; tekstui ir baitų sekoms pasiskolinama įvestis, o `numeric`, suekskaluotam `bytea`, `vector` ir binariniam `varbit` – vidinis buferis.
- Užtikrina `bool`, visus sveikųjų skaičių plotumus, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ir `numeric`.
- `pg_lsn` dekoduojamas kaip `Uint8`, `varbit` tekstas – kaip `Text`; abiem `Datum` struktūroje nėra atskirų variantų.
- `timestamp` reikšmė `infinity` ir daugiamačiai masyvai nepatenka į `Datum` išreiškimo sritį, todėl grąžinama `Unsupported` klaida.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: vienmačių masyvų tekstinis ir dvejetainis formatai, kiekvienas elementas koduojamas pagal deklaruotą tipą.
- `encode_record_binary`, `decode_record_binary`: anoniminio sudėtinio `record` (OID 2249) dvejetainis laukų seka; kiekvieno lauko duomenys paliekami nepakitę pagal atitinkamą tipą, gali būti įterpti tokių kaip `text[]` masyvai.
- `encode_record_array_binary`, `decode_record_array_binary`: tipo `_record` (OID 2287) masyvo dvejetainis perdavimas abiem kryptimis; masyvo antraštė ir kiekvieno elemento ilgis vienodai analizuojami fiksuoto ilgio struktūra.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fiksuoto ilgio struktūros, naudojant didžiojo galo `I32`/`U32`; masyvų ir sudėtinių įrašų priešdėliai nebeskaidomi rankiniu būdu pagal baitų poslinkius.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standartinės `record`, `_record` ir `unknown` OID konstantos; `unknown` parametras tiek teksto, tiek dvejetainiame formate pririšamas kaip tekstas.

### SCRAM ir MD5

- `ServerSecret`: analizuoja, generuoja ir išveda `SCRAM-SHA-256$<iteracijų skaičius>:<druska>$<StoredKey>:<ServerKey>`.
- Prieš taikant PBKDF2 klientas ir serveris slaptažodį apdoroja pagal SASLprep (RFC 4013); jei normalizavimas neįmanomas, grįžtama prie originalių baitų, kaip ir PostgreSQL.
- `ServerExchange`: serverio trijų žingsnių rankos paspaudimas; `client_first` grąžina `server-first-message`, o `client_final` patikrina įrodymą ir grąžina `server-final-message`.
- `ClientExchange`: kliento rankos paspaudimas; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generuoja senąjį PostgreSQL atsakymą `md5(md5(password || user) || salt)`.

### Loginė replikacija

- `ReplMsg`: per `CopyBoth` srautą – `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ir `HotStandbyFeedback` (`'h'`); koduojant išorinis `CopyData` žymenis nepridedamas, o `parse` taip pat priima tik jo naudingąjį krūvį.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, taip pat v2 srautinės transakcijos, v3 `BeginPrepare ('b')`/dviejų etapų operacijos ir v4 papildomas `StreamAbort`; `Prepare` ir `StreamPrepare` turi vienodą išdėstymą, pradedantįsi nuo `flag`. Nuo v2 srautinės transakcijos `xid` iškart seka po `Message`/`Type`/`Relation` žymenų baitų, be to pateikiamas `parse_in_stream`.
- `PgOutputVersion`: nuo `V1` iki `V4`; v2 ir v3 `StreamAbort` turi tik `xid` bei `subxid`, v4 papildomai – `abort_lsn` ir `abort_time`; kodavimas ir dekodavimas griežtai parenka išdėstymą pagal versiją.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` – keturių stulpelio reikšmių tipų nulinio kopijavimo rėmo baitų pasiskolinimas.
- `PgLsn`: `X/YYYYYYYY` šešioliktainis rodymas ir skaidymas; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` nurodo 2000-01-01 epochos poslinkį.
