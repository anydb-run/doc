# anydb_pg_proto

Koodek v čistem Rustu za kabelski protokol PostgreSQL v3: sporočila stranke in strežnika, dvosmerno uskladnjenje SCRAM-SHA-256, besedilni in binarni formati, združljivi z `anydb_base::Datum`, ter koodeki `CopyBoth` in `pgoutput` v1–v4 za logično replikacijo.

Brez odvisnosti od asinhronega okolja, brez lastništva vtičnice. Sporočila neposredno posojajo prejeta bajtna polja; kodiranje piše v klicatelju implementiran `WireBuf`, ki ga mrežni sloj lahko neposredno zapiše v odhodne blazine iz skupnega skladišča in na mestu dopolni štiribajtno dolžino. Ovijanje in združevanje obdeluje mrežni sloj; ta paket le preveri število bajtov na okvir in število parametrov.

Pri razširenih poizvedbah so OID-ji parametrov za `Parse`, vrednosti parametrov za `Bind` in kodni znaki formatov shranjeni vgrajeno do pogostih velikosti (8 parametrov, 2 kodni znaki formatov); za te sezname se ne opravlja delovno-spominska alokacija na sporočilo. Delovno-spominska alokacija se sproži šele, ko se preseže vgrajena zmogljivost.

Faza zagona podpira od v3.0 do v3.2: dolžina ključa za `CancelRequest` in `BackendKeyData` se razčlani iz dolžine na kablu, v3.2 pa lahko nosi ključe od 4 do 256 bajtov. `PG19_PARAMETER_STATUS` navaja standardne parametre, ki jih strežnik javi po zaključenem zagonu PG 19.

## Uporaba

### Sporočila in okviri

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametri zagona so posojeni iz izgraditelja; morajo ostati živi do zaključka kodiranja
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Sporočili Query in Sync sta dve sosednji sporočili; razčlenjevalec ju zaporedno izvleče iz istega bajtnega odseka
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Razširjena celostevilna tipa uporabljata fiksni OID in binarni big-endian format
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

Glej `examples/wire_round_trip.rs` za celoten primer.

Odekodirani rezultati rabi posojene reference na vhodne bajte, zato moramo pred naslednjim razčlenjevanjem odvržiti prejšnje sporočilo.

### Autentikacija

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // V produkcijskem okolju verificator izhaja iz tabele pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksni nonce zagotovi reproducibilnost; strežniki lahko preklopijo na ServerExchange::random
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

Glej `examples/scram_handshake.rs` za celoten primer.

## API

### Zagon in sprednji del

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` v `CancelRequest` je posojen kos z dolžino od 4 do 256 bajtov. Parametri za zagon izpostavljajo dostopnike `user`, `database`, `options` in `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: številke različic protokola; `SslRequest { direct }` označi neposredno TLS povezavo, kjer je prvi bajt TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri pogajanja za zagon v PG 19.
- `StartupParamBuilder`: povezuje parametre v parih `ime\0vrednost`; `StartupParam` rabi posojen iterater bajtov.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: določi, ali se skupni znak `p` razčlani kot navadno/MD5 geslo ali SASL odgovor.

### Nazadnji del

- `BeMessage`: vse `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: polni `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` polji.
- `SqlState`: petbajtni SQLSTATE; pogosti pogoji so na voljo kot povezane konstante; vključuje časovni iztekmek transakcije `25P04`, časovni iztekmek pri čakanju v transakciji `25P03`, klen ni na voljo `55P03`, časovni iztekmek mirujoče seje `57P05`, neuspešna transakcija `25P02`, mrtvo klenje `40P01` in operacija ni dovoljena v aktivni transakciji `25001`.
- `FieldDescription`: ime stolpca, OID mize, štota atributa, OID tipe, širina, modifikator tipe in oblika; `new_array` ustvari enodimenzionalni poljski stolpec in vrne `None`, če tip elementa nima OID-ja polja.

### Kodiranje in omejitve

- `WireBuf`: vmesnik ciljnega kodiranja; `Vec<u8>` je privzeta implementacija; omrežni sloj ga lahko implementira za skupinske oddajalne puferje, da piše sporočila neposredno v pufer.
- `MAX_FRAME_LEN`: privzeta omejitev na okvir 64 MiB; objavljena dolžina, ki presega to omejitev, je zavrnjena.
- `MAX_UNAUTH_FRAME_LEN`: omejitev na okvir 16 KiB pred dokončano overitvijo, preprečuje, da bi neoverjene povezave povečale porabo puferjev.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: zgornje omejitve za število parametrov, število stolpcev rezultatov in število elementov polja.
- `MAX_SASL_METHOD`: zgornja omejitev za število mehanizmov SASL, ki so navedeni v eni overitveni zahtevi.
- `MAX_STARTUP_PACKET_LEN`: Največja velikost začetnega paketa, ustreza 10000 bajtom PostgreSQL-ja.

### OID-ji tipov in Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: poenoten preslikavanje med skalarnimi in poljskimi OID-ji, neposredna ponovna uporaba `anydb_pg_err::OidMap` in `SqlType` brez vzdrževanja duplikatne tabele poljskih OID-jev; `typlen` zajema tipe z fiksno širino, `cstring` je `-2`, `vector` je spremenljive dolžine.
- `DynamicOidMap`: uči dinamične OID-je iz objavitelja na podlagi `Type ('Y')` v replicacijskem toku; podpira obojestransko iskanje po OID-ju ali imenu tipe za `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` in `vector`.
- `encode_datum_text`, `encode_datum_binary`: celoštevilske vrednosti se zapišejo prek `itoa`, decimalne pa prek `zmij` neposredno v izhodni buffer.
- `encode_datum_typed`: glede na tip stolpca razlikuje predpono besedila in dvojiški `is_cidr` znak med `inet` in `cidr`; besedilu `timestamptz` doda odmik `+00`.
- `DecodeBuf`: dekodiranje besedila in dvojiškega zapisa; niza besedila in bajtni niza posojujejo iz vhoda, `numeric`, izprti `bytea`, `vector` in dvojiški `varbit` pa posojujejo iz notranjega bufferja.
- Prikriti so `bool`, vse širine celih števil, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` in `numeric`.
- `pg_lsn` se dekodira v `Uint8`, besedilo `varbit` pa v `Text`; nobeden od njiju nima posameznega varianta v `Datum`.
- `infinity` za `timestamp` in večrazsežni seznamsi so izven razpona, ki ga lahko izrazi `Datum`; vrne se napaka `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: besedilni in dvojiški formati za enorazsežne seznamsi, pri katerih se vsak element kodira glede na njegov razglašeni tip.
- `encode_record_binary`, `decode_record_binary`: dvojiška zaporedja polj za anonimno sestavljeno `record` (OID 2249); vsebine polj ostanejo nespremenjene glede na oziromne tipe, seznamsi, kot so `text[]`, pa so lahko vgrajeni.
- `encode_record_array_binary`, `decode_record_array_binary`: dvojiški krožni potek za seznamsi `_record` (OID 2287); glava seznama in dolžina vsakega elementa se razčlanijo enakomerno prek strukture s fiksno velikostjo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strukture s fiksno velikostjo v `zerocopy`, ki uporabljajo `I32`/`U32` v big-endian zaporedju; predpone seznama in sestavljenih zapisov se ne sečijo več ročno po odstopu bajta.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardne konstante OID za `record`, `_record` in `unknown`; parametri tipa `unknown` se vežejo kot besedilo v besedilnem in dvojiškem formatu.

### SCRAM in MD5

- `ServerSecret`: razčleni, generira in izda `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Tudi odjemalec kot strežnik uporabita SASLprep (RFC 4013) na geslo pred PBKDF2; če normalizacije ni mogoče izvesti, se uporabi surovih bajti, skladno s PostgreSQL.
- `ServerExchange`: trokorakni postopek izmenjave na strani strežnika; `client_first` vrne `server-first-message`, `client_final` preveri dokaz in vrne `server-final-message`.
- `ClientExchange`: postopek izmenjave na strani odjemalca; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generira odgovor v zapuščeni obliki PostgreSQL `md5(md5(password || user) || salt)`.

### Logična replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) in `HotStandbyFeedback` (`'h'`) na toku `CopyBoth`; kodiranje izpusti zunanjo oznako `CopyData`, `parse` pa prav tako sprejme obremenilo.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, poleg tega striming transakcije v2, v3 `BeginPrepare ('b')`/dvo-fazna in razširjen v4 `StreamAbort`; `Prepare` in `StreamPrepare` delita enako postavitev, oba začenjeta z `flag`. Od v2 naprej striming transakcije postavijo `xid` neposredno za oznaknim bajtom `Message`/`Type`/`Relation`, na voljo pa je tudi `parse_in_stream`.
- `PgOutputVersion`: `V1` do `V4`; `StreamAbort` v v2/v3 vsebuje samo `xid` in `subxid`, v4 doda `abort_lsn` in `abort_time`; kodiranje in odkodiranje strogo izbereta postavitev glede na različico.
- `TupleData`, `TupleValue`, `OldTuple`: posojanje bajtov okvira brez kopiranja za štiri tipe vrednosti stolpcev `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: heksadecimalni prikaz in razčlančevanje `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` in `PG_EPOCH_UNIX_DAY` zagotavljata odmika od začetne točke 2000-01-01.
