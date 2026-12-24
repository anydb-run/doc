# anydb_pg_proto

Koder/dekoder žičnega protokola PostgreSQL v3, povsem implementiran v Rustu: podpira sporočila od odjemalca in strežnika, dvosmerni ročni stisk SCRAM-SHA-256, besedilne in binarne formate za medsebojno delovanje z `anydb_base::Datum` ter koderje/dekoderje `CopyBoth` in `pgoutput` v1–v4 za logično kopiranje.

Ni odvisnosti od asinhronega runtimea in ne prevzame lastništva vtičnice. Sporočila neposredno izposojajo prejete bite; kodiranje piše v `WireBuf`, ki ga implementira klicatelj, omrežna plast pa lahko to neposredno zapiše v pulirani pošiljalni predpomnilnik in na mestu dopolni štiribajtno polje dolžine. Okvirjanje in združevanje obvladuje omrežna plast; ta crate preverja le število bajtov in parametrov v vsakem okviru.

Pri razširjenih poizvedbah se OID-ji parametrov v `Parse`, vrednosti parametrov v `Bind` in kode formatov za pogoste velikosti shranjujejo vgrajeno (8 parametrov, 2 kode formatov); ti seznami se za vsako sporočilo ne alokajo na kupu. Alokacija na kupu se sproži šele, ko se preseže vgrajena kapaciteta.

Faza zagona podpira v3.0 do v3.2: dolžina ključa v `CancelRequest` in `BackendKeyData` se ugotovi iz dolžine, prebrane iz toka; v3.2 omogoča ključe od 4 do 256 bajtov. `PG19_PARAMETER_STATUS` navaja standardne parametre, ki jih strežnik poroča po dokončanem zagonu PG 19.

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
  // Začetni parametri so izposojeni iz konstruktorja; morajo ostati veljavni, dokler kodiranje ni končano.
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query in Sync sta dve sosednji sporočili; razčlenjevalnik ju zaporedoma izvleče iz istega reza bajtov.
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Razširjene celoštevilske vrednosti uporabljajo fiksni OID in big-endian binarni format.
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

Za celoten primer si oglejte `examples/wire_round_trip.rs`.

Rezultati dekodiranja izposojajo vhodne bite, zato je treba prejšnje sporočilo zavreči pred naslednjim razčlenjevanjem.

### Autentikacija

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // V produkcijskem okolju se validator črpa iz pg_authid.
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksni nonce zagotavlja ponovljivost; strežnik lahko preklopi na ServerExchange::random.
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

Za celoten primer si oglejte `examples/scram_handshake.rs`.

## API

### Zagon in sprednji del

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` v `CancelRequest` je izposojen rez z dolžino od 4 do 256 bajtov. Začetni parametri ponujajo dostopnike za `user`, `database`, `options` in `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: številki različic protokola; `SslRequest { direct }` označuje neposredno TLS povezavo, katere prvi bajt je TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri pogajanja za zagon v PG 19.
- `StartupParamBuilder`: sestavlja pare parametrov `name\0value`; `StartupParam` izposoja iterater po bajtih.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: določa, ali se skupni označevalnik `p` razčleni kot geslo v ravnem besedilu/MD5 ali kot odziv SASL.

### Nazadnji del

- `BeMessage`: vključuje vse `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` in `CopyFail`.
- `ErrorResponse`: vsa polja `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: petbajtni SQLSTATE; pogosti pogoji so na voljo kot povezane konstante; mednje sodijo potek časa za transakcijo `25P04`, potek časa za neaktivno transakcijo `25P03`, nedostopna zaklenica `55P03`, potek časa za neaktivno sejo `57P05`, prekinjena transakcija `25P02`, zastoj `40P01` in operacije, prepovedane v aktivni transakciji `25001`.
- `FieldDescription`: ime stolpca, OID tabele, številka atributa, OID tipa, širina, modifikator tipa in format; `new_array` ustvari enodimenzionalni stolpec matrike, če tip elementa nima OID-ja za matriko, pa vrne `None`.

### Kodiranje in omejitve

- `WireBuf`: vmesnik cilja kodiranja; privzeta implementacija je `Vec<u8>`; omrežna plast lahko za pulirani pošiljalni predpomnilnik implementira ta vmesnik in sporočila neposredno zapiše v predpomnilnik.
- `MAX_FRAME_LEN`: privzeta zgornja meja na okvir znaša 64 MiB; če izjavljena dolžina preseže to mejo, se zavrne.
- `MAX_UNAUTH_FRAME_LEN`: zgornja meja na okvir pred dokončano avtentikacijo znaša 16 KiB, da se prepreči povečanje porabe predpomnilnika pri neavtentificiranih povezavah.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: zgornje meje za število parametrov, rezultatnih stolpcev in elementov matrike.
- `MAX_SASL_METHOD`: zgornja meja za število mehanizmov SASL, ki se jih lahko naznani v eni avtentikacijski zahtevki.
- `MAX_STARTUP_PACKET_LEN`: največja velikost začetnega paketa, skladna s 10000 bajti v PostgreSQLu.

### OID-ji tipov in Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: enoten preslikovalnik med OID-ji skalarjev in matrik, ki neposredno ponovno uporablja `anydb_pg_err::OidMap` in `SqlType`, zato ni treba vzdrževati podvojene tabele OID-jev za matrike; `typlen` obsega tipe s stalno dolžino, `cstring` je `-2`, `vector` pa je spremenljive dolžine.
- `DynamicOidMap`: prek `Type ('Y')` v replikacijskem toku od izdajatelja nauči dinamične OID-je; podpira dvosmerno iskanje po OID-ju ali imenu tipa za `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` in `vector`.
- `encode_datum_text`, `encode_datum_binary`: celoštevilske vrednosti prek `itoa`, plavajoče vrednosti prek `zmij` neposredno zapišejo v izhodni medpomnilnik.
- `encode_datum_typed`: glede na tip stolpca razlikuje besedilni predponi za `inet` in `cidr` ter binarno zastavico `is_cidr`; za besedilni zapis `timestamptz` doda odmik `+00`.
- `DecodeBuf`: dekodiranje besedila in binarnih podatkov; besedila in byte nizi so posojeni iz vhoda, `numeric`, escapirano `bytea`, `vector` in binarni `varbit` pa so posojeni iz notranjega medpomnilnika.
- Pokriva `bool`, vse celoštevilske širine, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` in `numeric`.
- `pg_lsn` se dekodira v `Uint8`, besedilni `varbit` pa v `Text`; v `Datum` nista imenovana posamezna variant.
- `infinity` za `timestamp` in večdimenzijske matrike presegajo obseg, ki ga `Datum` zmore izraziti; vrne se napaka `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: besedilni in binarni format enodimenzionalnih matrik, kodiranje po deklariranem tipu vsakega elementa.
- `encode_record_binary`, `decode_record_binary`: binarni zaporedji polj za anonymni kompleksni tip `record` (OID 2249); obremenja polj se ohranijo glede na njihov tip, matrike kot `text[]` pa so lahko vgnezdene.
- `encode_record_array_binary`, `decode_record_array_binary`: binarni povratni pretok za matriko `_record` (OID 2287); glava matrike in dolžina vsakega elementa se analizirata prek fiksno velikih struktur.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fiksno velike strukture z big-endian `I32`/`U32`; predponi matrik in kompleksnih posnetkov se ne sekirajo več ročno po bajtnih odmikih.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardne OID konstante za `record`, `_record` in `unknown`; parameter `unknown` se v besedilnem in binarnem formatu veže kot besedilo.

### SCRAM in MD5

- `ServerSecret`: razčlani, generira in izpiše `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Odjemalniška in strežniška stran sta pred izvedbo PBKDF2 geslu uporabita normalizacijo SASLprep (RFC 4013); če normalizacija ni mogoča, se uporabi izvoren bytestring, v skladu z obnašanjem PostgreSQL.
- `ServerExchange`: trokorakni strežniški roka; `client_first` vrne `server-first-message`, `client_final` preveri dokazilo in vrne `server-final-message`.
- `ClientExchange`: postopek izmenjave na strani odjemalca; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generira odgovor `md5(md5(geslo || uporabnik) || sol)` starejših različic PostgreSQL.

### Logična replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) in `HotStandbyFeedback` (`'h'`) v toku `CopyBoth`; pri kodiranju se izpusti zunanja oznaka `CopyData`, `parse` pa prav tako spreme to obremenilo.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ter v2 pretok transakcij, v3 `BeginPrepare ('b')`/dvofazni zagon in v4 razširjen `StreamAbort`; `Prepare` in `StreamPrepare` delita enako postavitev, oba začenjata s `flag`. Od v2 naprej pretok transakcij `xid` postavi neposredno za označno bajto `Message`/`Type`/`Relation` in ponuja `parse_in_stream`.
- `PgOutputVersion`: od `V1` do `V4`; `StreamAbort` v v2/v3 nosi le `xid` in `subxid`, v4 doda `abort_lsn` in `abort_time`; kodiranje in dekodiranje strogo izbereta postavitev glede na različico.
- `TupleData`, `TupleValue`, `OldTuple`: brezkopno posojanje bajtnih okvirov za štiri tipe vrednosti stolpcev `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: šestnajsteri prikaz in analiza `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` in `PG_EPOCH_UNIX_DAY` omogočata odmika glede na epoko 2000-01-01.
