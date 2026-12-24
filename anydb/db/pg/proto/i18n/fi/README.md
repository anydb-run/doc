# anydb_pg_proto

Täysin Rustilla toteutettu PostgreSQL v3-protokollan kooderi ja dekooderi: tukee etu- ja takapään viestejä, kaksisuuntaista SCRAM-SHA-256-kättelyä, `anydb_base::Datum`-tyypin kanssa toimivia teksti- ja binäärimuotoja sekä loogista kopiointia varten tarkoitettuja `CopyBoth`- ja `pgoutput` v1–v4 -koodereita ja -dekoodereita.

Ei asynkronisen ajoajan riippuvuuksia eikä omista sokkelia. Viestit lainaavat vastaanotettuja byteja suoraan; koodaus kirjoitetaan soittimen toteuttamaan `WireBuf`-puskuriin, jonka verkkokerros voi kirjoittaa suoraan puskuroituun lähetyspuskuriin ja täyttää

Laajennetussa kyselyssä `Parse`:n parametrien OID, `Bind`:n parametrien arvot ja muotokoodit tallennetaan inline-muodossa tyypilliseen koon rajoissa (8 parametria, 2 muotokoodia); näitä listoja ei allokoita kasalle viestikohtaisesti. Kasaallokaatio tapahtuu vain, jos inline-kapasiteetti ylitetään.

Käynnistysvaiheessa tuetaan v3.0–v3.2: `CancelRequest`- ja `BackendKeyData`-avaimen pituus päätetään verkon pituudesta, ja v3.2 tukee 4–256 tavun avaimia. `PG19_PARAMETER_STATUS` luettelee standardiparametrit, jotka palvelimen on ilmoitettava PG 19 -käynnistyksen jälkeen.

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
  // Käynnistysparametrit lainataan builder-objektista; ne on pidettävä elossa, kunnes koodaus on valmis
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ja Sync ovat kaksi vierekkäistä viestiä; purkuri lukee ne peräkkäin samasta byttileikatesta
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Laajennetut kokonaisluvut käyttävät kiinteää OID:aa ja big-endian-binäärimuotoa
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

Katso täydellinen esimerkki osoitteesta `examples/wire_round_trip.rs`.

Dekoodaustulos viittaa syötebyteihin, joten edellisen viestin on luovutettava ennen seuraavaa purkua.

### Todennus

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Tuotantoympäristössä varmentaja tulee taulukosta pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Kiinteä nonce takaa toistettavuuden; palvelin voi vaihtaa käyttämään ServerExchange::randomia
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

Katso täydellinen esimerkki osoitteesta `examples/scram_handshake.rs`.

## API

### Käynnistys ja etupää

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`:n `secret` on lainattu leike, jonka pituus on rajoitettu 4–256 tavuun. Käynnistysparametrit paljastavat `user`-, `database`-, `options`- ja `application_name`-lukijat.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollan versiotunnisteet; `SslRequest { direct }` merkitsee suoraa TLS-yhteyttä, jonka ensimmäinen tavu on TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19:n käynnistysneuvottelun parametrit.
- `StartupParamBuilder`: yhdistää `name\0value`-parametriparit; `StartupParam` lainaa sen byttien iteratorin.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: määrää, tulkitaanko jaettu `p`-kenttä selkokieliseksi/MD5-salasanaksi vai SASL-vastaukseksi.

### Takapää

- `BeMessage`: sisältää kaikki `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` ja `CopyFail` -viestityypit.
- `ErrorResponse`: täydelliset `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-kentät.
- `SqlState`: viisivuinen SQLSTATE; yleiset tilanteet tarjoillaan niihin liittyvinä vakioina; sisältäen transaktion aikakatkaisun `25P04`, tyhjään transaktioon jumitun istunnon aikakatkaisun `25P03`, lukituksen saatamattomuuden `55P03`, tyhjän istunnon aikakatkaisun `57P05`, transaktion epäonnistumisen `25P02`, kuolleen kierretilan `40P01` sekä aktiivisessa transaatiossa kielletyn toiminnon `25001`.
- `FieldDescription`: sarakkeen nimi, taulun OID, ominaisuusnumero, tyypin OID, leveys, tyypin muokkaaja ja muoto; `new_array` luo yksitaulukkosarakkeen ja palauttaa `None`, jos elementin tyyppi ei omaa taulukko-OID:ta.

### Koodaus ja rajat

- `WireBuf`: koodauksen kohderajapinta; `Vec<u8>` on oletustoteutus; verkkokerros voi toteuttaa rajapinnan poolattuja lähetyspuskureita varten ja kirjoittaa viestit suoraan puskuriin.
- `MAX_FRAME_LEN`: kehyksen oletusraja on 64 MiB; ilmoitettu pituus, joka ylittää tämän rajan, hylätään.
- `MAX_UNAUTH_FRAME_LEN`: kehyksen raja ennen varmenteen valmistumista on 16 KiB, estääkseen varmentamattomia yhteyksiä kasvattamasta puskurinkäyttöä.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametrien, tulosarakkeiden ja taulukkoelementtien enimmäismäärät.
- `MAX_SASL_METHOD`: enimmäismäärä SASL-mekanismia, jotka voidaan ilmoittaa yhdessä varmennepyynnössä.
- `MAX_STARTUP_PACKET_LEN`: käynnistyspaketin enimmäiskoko, vastaava PostgreSQLin 10 000 tavun rajaa.

### Tyypin OIDs ja Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: yhtenäinen kartoitus skaalarin ja taulukon OID:iden välillä, joka käyttää suoraan `anydb_pg_err::OidMap`:aa ja `SqlType`:ää ilman erillisen taulukko-OID-taulukon ylläpitoa; `typlen` kattaa kiinteän pituuden tyypit, `cstring` on `-2` ja `vector` on muuttuvan pituuden.
- `DynamicOidMap`: oppii julkaisijalta dynaamisia OID-arvoja kopiointivirran `Type ('Y')`-kentän perusteella; tukee `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ja `vector`-tyyppien kaksisuuntaista hakua OID:n tai tyypin nimen mukaan.
- `encode_datum_text`, `encode_datum_binary`: kokonaisluvut kirjoitetaan suoraan lähtövälimuistiin `itoa`-funktiolla ja liukuluvut `zmij`-funktiolla.
- `encode_datum_typed`: erottaa saraketyypin perusteella `inet`- ja `cidr`-tyyppien tekstiprefiksit sekä binäärisen `is_cidr`-merkin; lisää `timestamptz`-tekstiin `+00`-siirron.
- `DecodeBuf`: teksti- ja binääridekoodaus; teksti ja bittijonot lainataan syötteestä, kun taas `numeric`, eskaapoidut `bytea`, `vector` ja binääriset `varbit` lainataan sisäisestä välimuistista.
- Kattaa `bool`, kaikki kokonaislukuleveydet, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` sekä `numeric`.
- `pg_lsn` dekoodataan `Uint8`-arvoksi ja `varbit`-teksti `Text`-arvoksi; kummallakaan ei ole omaa erillistä varianttia `Datum`-tyypissä.
- `timestamp`-tyypin `infinity` sekä moniulotteiset taulukot ylittävät `Datum`-tyypin esityskyvyn; palautetaan `Unsupported`-virhe.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: yhdenulotteisten taulukoiden teksti- ja binäärimuodot, joissa kukin alkio koodataan erikseen sen deklaroidun tyypin mukaisesti.
- `encode_record_binary`, `decode_record_binary`: nimettömän `record`-komposiittityypin (OID 2249) binääriset kenttäsekvenssit; kunkin kentän data säilytetään alkuperäisessä muodossa sen tyypin mukaisesti, ja esimerkiksi `text[]`-taulukot voivat olla sisäkkäisiä.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record`-taulukon (OID 2287) binääriset sisään- ja uloskoodaukset; taulukon pää sekä kunkin alkion pituus käsitellään yhtenäisesti kiinteäkokoisten rakenteiden avulla.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ison päädyn `I32`/`U32`-arvoja käyttävät `zerocopy`-kiinteäkokoiset rakenteet; taulukoiden ja komposiittitietueiden etuliitteitä ei enää leikata manuaalisesti tavusiirtymien perusteella.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`-, `_record`- ja `unknown`-tyyppien vakio-OID-arvot; `unknown`-parametri sidotaan sekä teksti- että binäärimuodossa tekstiksi.

### SCRAM ja MD5

- `ServerSecret`: luo, generoi ja tulostaa muodon `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Sekä asiakas että palvelin soveltavat salasanaan SASLprep-standardin (RFC 4013) normalisointia ennen PBKDF2:n suorittamista; jos normalisointi ei onnistu, käytetään alkuperäisiä tavuja PostgreSQLin käyttäytymisen mukaisesti.
- `ServerExchange`: kolmivaiheinen palvelimen käsikähmä; `client_first` palauttaa `server-first-message`-viestin ja `client_final` tarkistaa todisteen sekä palauttaa `server-final-message`-viestin.
- Asiakaspään käsittely; `first`, `final_message`, `verify_server_final`.
- `md5_password`: luo vanhan PostgreSQLin `md5(md5(password || user) || salt)`-vastauksen.

### Logiikkareplikaatio

- `ReplMsg`: `CopyBoth`-virran `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ja `HotStandbyFeedback` (`'h'`); koodauksessa ulkoinen `CopyData`-merkki jätetään pois, ja `parse` hyväksyy myös tällaisen hyötykuorman.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` sekä v2:n suoratoistotapahtumat, v3:n `BeginPrepare ('b')`/kaksivaiheinen committi ja v4:n laajennettu `StreamAbort`; `Prepare` ja `StreamPrepare` käyttävät samaa muotoa ja alkavat molemmat `flag`-kentästä. V2:sta lähtien suoratoistotapahtumat sijoittavat `xid`-arvon heti `Message`-/`Type`-/`Relation`-merkkien perään ja tarjoavat `parse_in_stream`-toiminnon.
- `PgOutputVersion`: `V1`–`V4`; v2:ssa ja v3:ssa `StreamAbort` sisältää vain `xid`- ja `subxid`-arvot, kun taas v4 lisää `abort_lsn`- ja `abort_time`-arvot; koodaus ja dekoodaus valitsevat muodon tarkasti version perusteella.
- `TupleData`, `TupleValue`, `OldTuple`: lainaavat nollakopiointina kehyksen tavuja neljälle sarakkeen arvotyypille `'n'`, `'u'`, `'t'` ja `'b'`.
- `PgLsn`: `X/YYYYYYYY`-muodon hexaesitys ja -purku; `PG_EPOCH_UNIX_MICRO` ja `PG_EPOCH_UNIX_DAY` tarjoavat siirtymiä 2000-01-01-ajanlaskun alusta.
