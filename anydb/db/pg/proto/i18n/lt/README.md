# anydb_pg_proto

Visiškai Rust kalba įgyvendintas PostgreSQL v3 protokolo kodavimo ir dekodavimo modulis: palaiko frontendo ir backendo pranešimus, abipusį SCRAM-SHA-256 rankos pasikeitimą, su `anydb_base::Datum` sąveikaujančius tekstinius ir dvejetainius formatus, taip pat loginiam kopijavimui skirtus `CopyBoth` ir `pgoutput` v1–v4 koduotuvus.

Neturi priklausomybių nuo asinchroninių vykdomosios aplinkų ir neperima soketo nuosavybės. Pranešimai tiesiogiai pasiskolina gautus baitus; kodavimo metu duomenys įrašomi į kviestojo implementuotą `WireBuf`, kurį tinklo sluoksnis gali tiesiogiai įrašyti į pulkuotą siuntimo buferį ir vietoje papildyti keturių baitų ilgio lauką. Kadravimą ir sujungimą vykdo tinklo sluoksnis; šis modulis tikrina kiekvieno kadro baitų skaičių ir parametrų kiekį.

Plečiamiems užklausoms `Parse` parametrų OID, `Bind` parametrų vertės ir formatų kodai saugomi tiesiogiai, jei jų kiekis neviršija įprasto dydžio (8 parametrai ir 2 formatų kodai); kiekvienam pranešimui šie sąrašai krūvoje neskiriami. Krūvos skyrimas inicijuojamas tik viršijus tiesioginio saugojimo talpą.

Pradžios etape palaikomos v3.0–v3.2 versijos: `CancelRequest` ir `BackendKeyData` raktų ilgis nustatomas iš siunčiamo ilgio; v3.2 raktas gali būti nuo 4 iki 256 baitų. `PG19_PARAMETER_STATUS` išvardija standartinius parametrus, kuriuos serveris turėtų pranešti baigęs PG 19 paleidimą.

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
  // Paleidimo parametrai pasiskolinami iš konstruktorius; jie turi išlikti galiojantys iki baigiant kodavimą
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ir Sync yra du gretimi pranešimai; analizatorius juos nuosekliai išskiria iš to paties baitų pjūvio
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Plečiami sveikieji skaičiai naudoja fiksuotą OID ir big-endian dvejetainį formatą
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

Visą pavyzdį žr. `examples/wire_round_trip.rs`.

Dekodavimo rezultatai pasiskolina iš įvesties baitų, todėl prieš pradedant kitą analizavimą ankstesnis pranešimas turi būti atmestas.

### Autentiškumas

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Gamybos aplinkoje tikrintuvas gaunamas iš pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksuotas nonce užtikrina atkuriamumą; serveris gali pereiti prie ServerExchange::random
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

Visą pavyzdį žr. `examples/scram_handshake.rs`.

## API

### Paleidimas ir front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` laukas `secret` yra pasiskolintas pjūvis, kurio ilgis turi būti nuo 4 iki 256 baitų. Paleidimo parametrai suteikia prieigą prie `user`, `database`, `options` ir `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolo versijos numeriai; `SslRequest { direct }` žymi tiesioginį TLS ryšį, kurio pirmasis baitas yra TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 paleidimo derybų parametrai.
- `StartupParamBuilder`: jungia `name\0value` parametrų poras; `StartupParam` pasiskolina jų baitų iteratorių.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: nulemia, ar bendrinamas `p` žymenis bus interpretuojamas kaip atvirasis tekstas/MD5 slaptažodis, ar SASL atsakymas.

### Back-end

- `BeMessage`: apima visus `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: visi laukai `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: penkių baitų SQLSTATE; dažniausiai pasitaikančios sąlygos pateikiamos susietomis konstantomis, įskaitant transakcijos laiko limitą `25P04`, neaktyvios transakcijos laiko limitą `25P03`, neužtikrintą spyną `55P03`, neaktyvios sesijos laiko limitą `57P05`, transakcijos klaidą `25P02`, aklavietę `40P01` ir veiksmą, draudžiamą vykstant aktyviai transakcijai, `25001`.
- `FieldDescription`: stulpelio pavadinimas, lentelės OID, atributo numeris, tipo OID, plotis, tipo modifikatorius ir formatas; `new_array` sukuria vienmačio masyvo stulpelį ir grąžina `None`, jei elemento tipui nėra masyvo OID.

### Kūdimas ir ribos

- `WireBuf`: kodavimo tikslo sąsaja; `Vec<u8>` yra numatytoji implementacija; tinklo sluoksnis gali įgyvendinti šią sąsają pulkuotam siuntimo bufriui, tiesiogiai įrašydamas pranešimus į buferį.
- `MAX_FRAME_LEN`: numatytas kiekvieno kadro viršutinis limitas – 64 MiB; pranešimai, kurių deklaruotas ilgis viršija šią ribą, atmetami.
- `MAX_UNAUTH_FRAME_LEN`: kiekvieno kadro viršutinis limitas iki autentifikacijos užbaigimo – 16 KiB, siekiant užkirsti kelią neautentifikuotų ryšių buferio naudojimo didinimui.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: atitinkamai parametrų, rezultatų stulpelių ir masyvo elementų skaičiaus viršutinės ribos.
- `MAX_SASL_METHOD`: didžiausias SASL mechanizmų skaičius, galintis būti deklaruotas viename autentifikacijos užklausoje.
- `MAX_STARTUP_PACKET_LEN`: didžiausias paleidimo paketo dydis, atitinkantis PostgreSQL 10000 baitų ribą.

### Tipų OID ir Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: vienodas skaliarinių ir masyvų OID atitikimas, tiesiogiai naudojantis `anydb_pg_err::OidMap` ir `SqlType`, todėl nereikia palaikyti atskiro masyvų OID sąrašo; `typlen` perrašo fiksuoto ilgio tipus, `cstring` reikšmė yra `-2`, o `vector` – kintamo ilgio.
- `DynamicOidMap`: kopijavimo srauto `Type ('Y')` pagrindu iš leidėjo aptinkamas dinamiškas OID; palaiko `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ir `vector` abipusę paiešką pagal OID arba tipo pavadinimą.
- `encode_datum_text`, `encode_datum_binary`: sveikieji skaičiai per `itoa`, plaukiantysis kablelis per `zmij` tiesiogiai įrašomi į išvesties buferį.
- `encode_datum_typed`: pagal stulpelio tipą atskiriami `inet` ir `cidr` – jų tekstinis priešpriešis bei `is_cidr` binarinis žymuo; `timestamptz` tekstui pridedamas `+00` poslinkis.
- `DecodeBuf`: tekstinis ir binarinis dekodavimas; tekstas ir baitynių seka skolinami iš įvesties, o `numeric`, pabėgimo `bytea`, `vector` ir binarinis `varbit` – iš vidinio buferio.
- Apima `bool`, visus sveikojo skaičiaus plotius, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` bei `numeric`.
- `pg_lsn` dekoduojamas į `Uint8`, `varbit` tekstas dekoduojamas į `Text`; abu neturi savų atskirų variantų `Datum`.
- `timestamp` `infinity` ir daugiamačiai masyvai išeina už `Datum` išreiškimo ribų; grąžinama `Unsupported` klaida.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: vienmatys masyvai – tekstinis ir binarinis formatas, kiekvienas elementas koduojamas pagal jo paskelbtą tipą.
- `encode_record_binary`, `decode_record_binary`: anonišinio sudėtinio tipo `record` (OID 2449) laukų binarinė seka; kiekvieno lauko turinys paliekamas pagal savo tipą, `text[]` ir pan. masyvai gali būti įterpti.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` masyvų (OID 2287) binarinis suktinis; masyvo antraštė ir kiekvieno elemento ilgis išskaidomi per fiksuoto dydžio struktūras.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: didžiosios eilės `I32`/`U32` `zerocopy` fiksuoto dydžio struktūros; masyvų ir sudėtinių įrašų antraštės nebeapipjaustomos rankiniu būdu per baitynių poslinkius.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standartiniai `record`, `_record` ir `unknown` OID konstantos; `unknown` parametras tiek tekstiniame, tiek binariniame formate siejamas su tekstu.

### SCRAM ir MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` išskaidymas, generavimas ir išvedimas.
- Klientas ir serveris prieš PBKDF2 vykdymą slaptvardžiui taiko SASLprep (RFC 4013) normalizavimą; jei normalizuoti neįmanoma, grįžtama prie pradinių baitynių, atitinkant PostgreSQL elgseną.
- `ServerExchange`: trijų žingsnių serverio rankos paspaudimas; `client_first` grąžina `server-first-message`, `client_final` patvirtina įrodymą ir grąžina `server-final-message`.
- `ClientExchange`: kliento pusės susitarimo seka; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generuoja senosios PostgreSQL `md5(md5(password || user) || salt)` atsakymą.

### Loginė replikacija

- `ReplMsg`: `CopyBoth` sraute `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ir `HotStandbyFeedback` (`'h'`); koduojant paliekamas išorinis `CopyData` ženklas, `parse` tuo pačiu priima šį turinį.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, bei v2 srautiniai sandoriai, v3 `BeginPrepare ('b')`/dvių fazių sandoriai ir v4 išplėstas `StreamAbort`; `Prepare` ir `StreamPrepare` dalijasi tuo pačiu išdėstymu, abu prasideda `flag`. Nuo v2 srautiniuose sandoriuose `xid` stovi tiesiai po `Message`/`Type`/`Relation` ženklų baitynių, ir pateikiama `parse_in_stream`.
- `PgOutputVersion`: `V1` iki `V4`; `StreamAbort` v2/v3 neša tik `xid` ir `subxid`, v4 pridėtas `abort_lsn` ir `abort_time`; kodavimas ir dekodingas griežtai pagal versiją renka išdėstymą.
- `TupleData`, `TupleValue`, `OldTuple`: keturiems stulpelio verčių tipams `'n'`, `'u'`, `'t'`, `'b'` rėmo baityniai skolinami nulinio kopijavimo būdu.
- `PgLsn`: `X/YYYYYYYY` šešioliktainio formato rodymas ir skaidymas; `PG_EPOCH_UNIX_MICRO` ir `PG_EPOCH_UNIX_DAY` pateikia poslinkius nuo 2000-01-01 epochos.
