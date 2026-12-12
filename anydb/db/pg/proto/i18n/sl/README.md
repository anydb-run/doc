# anydb_pg_proto

Čisti Rustov kodirnik in dekodirnik za protokol PostgreSQL v3: sporočila med odjemalcem in strežnikom, dvosmerni ročni stisk SCRAM-SHA-256, besedilni in binarni formati, povezani s `anydb_base::Datum`, ter kodiranje in dekodiranje `CopyBoth` in `pgoutput` v1–v4, ki ju zahteva logično kopiranje.

Ne uporablja asinhronega runtimea in ne drži vtičnice. Sporočila neposredno izposojajo prejete bite; pri kodiranju se piše v `WireBuf`, ki ga implementira klicatelj, omrežna plast pa lahko neposredno piše v združena pošiljna bloka in na mestu zapolni štiribajtno dolžino. Fragmentacija in spajanje paketov ureja omrežna plast; ta crate preverja le število bajtov v posamezni sličici in število parametrov.

OID-ji parametrov `Parse` pri razširjenih poizvedbah ter vrednosti in kode formatov parametrov `Bind` se pri običajnih velikostih shranjujejo neposredno v vrstico (8 parametrov, 2 kodi formatov); za vsako sporočilo se za te sezname ne alokira ločeno pomnilnika na kupu. Na kup se se vrne le, če se preseže kapaciteta vrstice.

Med začetno fazo so podprte različice od v3.0 do v3.2: dolžina ključev v `CancelRequest` in `BackendKeyData` se razčleni glede na dejansko dolžino; v3.2 lahko ključ obsega od 4 do 256 bajtov. `PG19_PARAMETER_STATUS` navaja standardne parametre, ki jih je treba vrniti po končanem zagonu PG 19.

## Uporaba

### Sporočila in sličice

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametri za zagon si izposojajo graditelj; do končanega kodiranja morajo ostati veljavni
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Poizvedba in Sync sta zaporedni sporočili, razčlenjevalnik pa ju zaporedoma vzame iz istega območja bajtov
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Razširjena celoštevilska vrednost uporablja fiksni OID in big-endian binarni format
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

Poln primer je v `examples/wire_round_trip.rs`.

Izidi dekodiranja si izposojajo vhodne bite, zato je treba prejšnje sporočilo zavreči pred naslednjim razčlenjevanjem.

### Avtentikacija

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // V dejanski namestitvi verifier prihaja iz pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksni nonce olajša reprodukcijo; strežnik lahko uporabi ServerExchange::random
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

Poln primer je v `examples/scram_handshake.rs`.

## Vmesniki

### Zagon in odjemalec

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` v `CancelRequest` je izposojen rez z dolžino od 4 do 256 bajtov. Parametri za zagon zagotavljajo dostop do `user`, `database`, `options` in `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: različici protokola; `SslRequest { direct }` označuje neposredno povezavo TLS, pri kateri je prvi bajt že TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri za zagon in usklajevanje PG 19.
- `StartupParamBuilder`: sestavlja pare parametrov `name\0value`; `StartupParam` si izposoja iterater bajtov.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: določa, ali se skupna oznaka `p` razčleni kot besedilo/MD5 geslo ali kot odziv SASL.

### Strežnik

- `BeMessage`: vsi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: vsa polja `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: petbajtni SQLSTATE; pogosto uporabljene pogoje zagotavljajo povezane konstante. Mednje sodijo pretečenje časa transakcije `25P04`, pretečenje časa neaktivne transakcije `25P03`, nedostopna ključavnica `55P03`, pretečenje časa neaktivne seje `57P05`, neuspešna transakcija `25P02`, zastoj `40P01` in nedovoljena operacija znotraj aktivne transakcije `25001`.
- `FieldDescription`: ime stolpca, OID tabele, številka atributa, OID tipa, širina, modifikator tipa in format; `new_array` ustvari stolpec z enodimenzionalno matriko, pri čemer vrne `None`, če elementarni tip nima OID-ja matrike.

### Kodiranje in omejitve

- `WireBuf`: vmesnik za kodiranje; privzeta implementacija je `Vec<u8>`. Omrežna plast ga lahko implementira za združena pošiljna bloka, da lahko sporočila neposredno piše vanje.
- `MAX_FRAME_LEN`: privzeta zgornja meja za posamezno sličico je 64 MiB; zahteve z navedeno dolžino nad to mejo se zavrnejo.
- `MAX_UNAUTH_FRAME_LEN`: zgornja meja za posamezno sličico pred končano avtentikacijo je 16 KiB, da se prepreči povečevanje predpomnilnikov pri neavtentificiranih povezavah.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: zgornje meje za število parametrov, rezultatnih stolpcev in elementov matrike.
- `MAX_SASL_METHOD`: zgornja meja za število mehanizmov SASL, ki se jih naznani v enem zahtevku za avtentikacijo.
- `MAX_STARTUP_PACKET_LEN`: zgornja meja paketa za zagon, skladna s 10000 bajti v PostgreSQL.

### Tipi OID in Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: enotno preslikovanje skalarne in matrične OID, pri čemer se neposredno ponovno uporabita `anydb_pg_err::OidMap` in `SqlType`, brez vzdrževanja podvojene tabele OID-ov matrik; `typlen` nadomešča tipe s stalno dolžino, `cstring` ima vrednost `-2`, `vector` pa je spremenljive dolžine.
- `DynamicOidMap`: na podlagi `Type ('Y')` v toku kopiranja uči dinamične OID-ove izdajatelja ter po OID-u ali imenu tipa omogoča dvosmerno iskanje tipov `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` in `vector`.
- `encode_datum_text`, `encode_datum_binary`: celoštevilske vrednosti se z `itoa`, plavajoče pa z `zmij` neposredno zapišejo v izhodni predpomnilnik.
- `encode_datum_typed`: glede na tip stolpca razlikuje besedilni predponi za `inet` in `cidr` ter binarno zastavico `is_cidr`; besedilu tipa `timestamptz` doda premik `+00`.
- `DecodeBuf`: dekodiranje besedilnih in binarnih podatkov; besedilo in niz bajtov izposojata vhodne podatke, `numeric`, pobegnjene vrednosti `bytea`, `vector` in binarni `varbit` pa izposojajo notranji predpomnilnik.
- Nadomešča `bool`, vse širine celih števil, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` in `numeric`.
- `pg_lsn` se dekodira kot `Uint8`, besedilni `varbit` pa kot `Text`; oba nimata ločene različice v `Datum`.
- `infinity` pri `timestamp` in večdimenzionalne matrike niso zajete z reprezentacijo `Datum`, zato se vrne napaka `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: besedilni in binarni formati enodimenzionalnih matrik, pri katerih se vsak element kodira glede na deklarirani tip.
- `encode_record_binary`, `decode_record_binary`: binarna zaporedja polj anonimnega sestavljenega tipa `record` (OID 2249), pri čemer se podatkovna polja ohranijo v nespremenjeni obliki glede na svoje tipe; dovoljene so gnezdene matrike, kot je `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: binarna pretvorba matrike `_record` (OID 2287); začetek matrike in dolžino vsakega elementa enotno razčlenjuje struktura s stalno dolžino.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strukture s stalno dolžino za `zerocopy`, ki uporabljajo veliki končni format `I32`/`U32`; predpone matrik in sestavljenih zapisov se zato ne razčlenjujejo več ročno po bajtovnih premikih.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardne konstante OID za `record`, `_record` in `unknown`; parametri tipa `unknown` se tako v besedilnem kot v binarnem formatu vežejo kot besedilo.

### SCRAM in MD5

- `ServerSecret`: razčlenjevanje, ustvarjanje in izpis `SCRAM-SHA-256$<število iteracij>:<sol>$<StoredKey>:<ServerKey>`.
- Odjemalec in strežnik pred PBKDF2 na geslo nanašata SASLprep (RFC 4013); če normalizacija ni mogoča, se ohrani izvirni niz bajtov, skladno s PostgreSQL.
- `ServerExchange`: tr korakov strežnikovega ročnega stiska; `client_first` vrne `server-first-message`, `client_final` pa preveri dokaz in vrne `server-final-message`.
- `ClientExchange`: ročni stisk odjemalca; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ustvari staro PostgreSQLovo odgovorno vrednost `md5(md5(password || user) || salt)`.

### Logično kopiranje

- `ReplMsg`: na toku `CopyBoth` vključuje `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) in `HotStandbyFeedback` (`'h'`); pri kodiranju nima zunanje oznake `CopyData`, `parse` pa prav tako sprejema samo njegovo uporabno obremenitev.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, pa tudi tokovne transakcije različice v2, `BeginPrepare ('b')`/dvofazno pripravljanje različice v3 in razširjeni `StreamAbort` različice v4; `Prepare` in `StreamPrepare` imata enako postavitev, pri čemer se oba začenjata z `flag`. Od različice v2 se po bajtovih oznakah `Message`/`Type`/`Relation` neposredno nahaja `xid` pri tokovnih transakcijah; na voljo je tudi `parse_in_stream`.
- `PgOutputVersion`: od `V1` do `V4`; `StreamAbort` ima v različicah v2/v3 le `xid` in `subxid`, v različici v4 pa se jima dodata `abort_lsn` in `abort_time`. Kodiranje in dekodiranje strogo izbirata postavitev glede na različico.
- `TupleData`, `TupleValue`, `OldTuple`: štiri vrste vrednosti stolpcev `'n'`, `'u'`, `'t'`, `'b'` – pozajemanje bajtov okvira brez kopiranja.
- `PgLsn`: prikaz in razčlenjevanje šestnajstišterinskega zapisa `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` in `PG_EPOCH_UNIX_DAY` dajeta zamik epohe za 2000-01-01.
