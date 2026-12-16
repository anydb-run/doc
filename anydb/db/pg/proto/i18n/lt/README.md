# anydb_pg_proto

Tyras Rust koderis, skirtas PostgreSQL v3 laidinio protokole: priekinės ir galinės pusės žinutės, dvikryptis SCRAM-SHA-256 sutarimas, tekstiniai ir dvietaiškiaji formatai, bendradarbiaujantys su `anydb_base::Datum`, bei `CopyBoth` ir `pgoutput` v1–v4 koderiai loginiam duplicated.

Liko be asynchroninio veikimo laiko priklausomybių ir lizdo savininkavimo. Žinutės tiesiogiai skolinasi gautus bajtus; kodavimas rašo į kviestuvą įgyvendintą `WireBuf`, kurį tinklo sluoksnis gali tiesiogiai rašyti į bendruosius siuntimo buferius ir vietoje papildyti keturių bایتų ilgį. Rėminimas ir sujungimas atliekami tinklo sluoksnyje; šis krepšelis tik patikrina bایتų skaičius kiekviename rėmelyje ir parametrų skaičius.

Išplėstinėms užklausoms `Parse` parametrų OID, `Bind` parametrų vertės ir formato kodai saugomi įterptai iki dažniausių dydžių (8 parametrai, 2 formato kodai); šiems sąrašams nėra atliekamas keliakopinės atminties skyrimas kiekvienai žinutei. Keliakopinės atminties skyrimas prasideda tik tada, kai įterptas talpos riba persileidžiama.

Pradinė fazė palaiko nuo v3.0 iki v3.2: `CancelRequest` ir `BackendKeyData` raktų ilgis analizuojamas iš laidinio ilgio, o v3.2 gali nešti 4–256 bایتų raktus. `PG19_PARAMETER_STATUS` išvardija standartinius parametrus, kuriuos serveris privalo pranešti po PG 19 pradžios užbaigimo.

## Naudojimas

### Žinutės ir rėmeliai

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Pradinių parametrų vertės skolinamos iš kūriklo; jos turi išlikti gyvos, kol kodavimas bus baigtas
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Užklausa ir Sinkronizavimas yra dvi gretimos žinutės; analizatorius jas ištraukia iš eilės iš to pačio bایتų pjūvio
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Išplėstiniai sveikieji skaičiai naudoja fiksuotą OID ir didelio galūno dvietaiškąjį formatą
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

Pilnas pavyzdys pateikiamas `examples/wire_round_trip.rs`.

Išdekoduoti rezultatai pasiskolina iš įvesties baitų, todėl prieš kitą skaitymą ankstesnė žinutė turi būti paleista.

### Autentiškumas

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Produkcinėje aplinkoje tikrinimo įrankis kyla iš pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksuotas nonce palaiko reprodukuojamumą; serveriai gali pereiti prie ServerExchange::random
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

Pilnas pavyzdys pateikiamas `examples/scram_handshake.rs`.

## API

### Paleidimas ir front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` lauke `secret` yra paskolinta skirsnelė su ilgio apribojimu nuo 4 iki 256 baitų. Pradiniai parametrai atveria `user`, `database`, `options` ir `application_name` prieigas.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolo versijų numeriai; `SslRequest { direct }` žymi tiesioginį TLS ryšį, kurio pirmasis baitas yra TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 paleidimo derybų parametrai.
- `StartupParamBuilder`: sujungia `name\0value` parametrų poras; `StartupParam` pasiskolina jo baitų iteratorių.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: nustato, ar bendras `p` žymuo skaitomas kaip paprastas/MD5 slaptažodis ar SASL atsakymas.

### Back-end

- `BeMessage`: visi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: pilni `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` laukai.
- `SqlState`: penių baitų SQLSTATE; bendrosios sąlygos yra prieinamos kaip susijusios konstantos; įtraukiamas sandorio laiko viršijimas `25P04`, neaktyvioje sandoryje laiko viršijimas `25P03`, užrakto negalima gauti `55P03`, neaktyvios sesijos laiko viršijimas `57P05`, nepavykęs sandoris `25P02`, užsikirtimas `40P01` ir veiksmų draudimas aktyvioje sandoryje `25001`.
- `FieldDescription`: stulpelio pavadinimas, lentelės OID, atributo numeris, tipo OID, plotis, tipo modifikatorius ir formatas; `new_array` sukuria vienmatę masyvo stulpelį, grąžina `None`, kai elemento tipas neturi masyvo OID.

### Kūdimas ir ribos

- `WireBuf`: kodavimo tikslo sąsaja; `Vec<u8>` yra numatytoji įgyvendinimas; tinklo sluoksnis gali ją įgyvendinti su grupinėmis siuntimo buferiais, kad žinutės būtų rašomos tiesiai į buferį.
- `MAX_FRAME_LEN`: numatytoji rėmo riba – 64 MiB; deklaruotas ilgis, viršijantis šią ribą, atmetamas.
- `MAX_UNAUTH_FRAME_LEN`: rėmo riba – 16 KiB, kol autentifikacija nebus baigta, užkerta neautentizuotams ryšiams didinti buferio naudojimą.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: viršutinės parametrų skaičiaus, rezultatų stulpelių skaičiaus ir masyvo elementų skaičiaus ribos.
- `MAX_SASL_METHOD`: viršutinė SASL mechanizmų skaičiaus riba, skelbtų viename autentifikacijos prašyme.
- `MAX_STARTUP_PACKET_LEN`: Maksimalus pradinio paketo dydis, atitinkantis PostgreSQL 10 000 baitų.

### Tipų OID ir Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: vienintas skaliarinių ir masyvinių OID atvaizdavimas, tiesiogiai naudojant `anydb_pg_err::OidMap` ir `SqlType` nevedant dubliuoto masyvinių OID lentelės; `typlen` apima fiksuoto pločio tipus, `cstring` yra `-2`, `vector` yra kintamo ilgio.
- `DynamicOidMap`: mokasi dinaminių OID iš leidėjo remdamasis `Type ('Y')` replikacijos sraute; palaido dvikrypšio paieškos pagal OID arba tipo pavadinimą `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ir `vector`.
- `encode_datum_text`, `encode_datum_binary`: sveikieji skaičiai užrašomi per `itoa`, o plaukiantieji kableliai – per `zmij` tiesiogiai į išvesties buferį.
- `encode_datum_typed`: remiantis stulpelio tipu skiriasi tekstinis prefiksas ir dvejetainis `is_cidr` ženkliukas tarp `inet` ir `cidr`; `timestamptz` tekstei pridedamas `+00` poslinkis.
- `DecodeBuf`: tekstinis ir dvejetainis dekodingas; teksto ir baitų eilutės paimamos iš įvesties, o `numeric`, pabėgimo formos `bytea`, `vector` ir dvejetainis `varbit` – iš vidinio buferio.
- Aprėpia `bool`, visus sveikųjų skaičių ploti, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ir `numeric`.
- `pg_lsn` dekoduojama į `Uint8`, o `varbit` tekstas – į `Text`; nei vienas neturi skirtos `Datum` variacijos.
- `infinity` reikšmė `timestamp` ir daugiamačiai masyvai yra už `Datum` išreiškiamojo diapazono ribų; grąžinama `Unsupported` klaida.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: vienmatinių masyvų tekstiniai ir dvejetainiai formatai, kiekvienas elementas koduojamas pagal jo deklarą tipą.
- `encode_record_binary`, `decode_record_binary`: anoniminių sudėtinių `record` (OID 2249) dvejetainė laukų seka; laukų duomenų dalys paliekamos nepakeistos pagal atitinkamus tipus, o tokie masyvai kaip `text[]` gali būti įdėlioti vienas į kitą.
- `encode_record_array_binary`, `decode_record_array_binary`: dvejetainis `_record` masyvų (OID 2287) dvikryptis ciklas; masyvo antraštė ir kiekvieno elemento ilgis skaitomi vienodai per fiksuoto dydžio struktūrą.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fiksuoto dydžio struktūros, naudojantys didžiojo galūninumo `I32`/`U32`; masyvų ir sudėtinių įrašų prefiksai nebekarpomi rankiniu būtu pagal baitų poslinkį.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standartinės OID konstantos `record`, `_record` ir `unknown`; `unknown` parametrai siejami kaip tekstas tiek tekstinėje, tiek dvejetainėje formatuose.

### SCRAM ir MD5

- `ServerSecret`: skaityti, generuoti ir išvesti `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Tiek klientas, tiek serveris pritaiko SASLprep (RFC 4013) slaptam žodžiui prieš PBKDF2; jei normalizacija neįmanoma, pereinama prie žalių baitų, suderinant su PostgreSQL.
- `ServerExchange`: trijų žingsnių serverio pusės susitarimo seka; `client_first` grąžina `server-first-message`, `client_final` patvirtina įrodymą ir grąžina `server-final-message`.
- `ClientExchange`: kliento pusės susitarimo seka; `first`, `final_message`, `verify_server_final`.
- `md5_password`: sukuria palegimąjį PostgreSQL `md5(md5(password || user) || salt)` atsakymą.

### Loginė replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ir `HotStandbyFeedback` (`'h'`) `CopyBoth` sraute; kodavimas praleidžia išorinį `CopyData` ženklą, o `parse` taip pat priima moksumą.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, be to v2 srauto transakcijos, v3 `BeginPrepare ('b')`/dviejų fazių ir v4-plečiamas `StreamAbort`; `Prepare` ir `StreamPrepare` turi tą pačią išdėstymą, abu prasideda nuo `flag`. Nuo v2 ir toliau srauto transakcijos `xid` deda tiesiai po `Message`/`Type`/`Relation` ženklo baito, ir pateikiama `parse_in_stream`.
- `PgOutputVersion`: nuo `V1` iki `V4`; `StreamAbort` v2/v3 nešioja tik `xid` ir `subxid`, v4 prideda `abort_lsn` ir `abort_time`; kodavimas ir dekodavimas griežtai parenka išdėstymą pagal versiją.
- `TupleData`, `TupleValue`, `OldTuple`: paskolavimas be kopijavimo kadro baitų keturiems stulpelio reikšmių tipams `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: šeštolynė `X/YYYYYYYY` rodymo ir skaičiavimo; `PG_EPOCH_UNIX_MICRO` ir `PG_EPOCH_UNIX_DAY` suteikia poslinkius nuo 2000-01-01 epochos.
