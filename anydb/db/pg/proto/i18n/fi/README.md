# anydb_pg_proto

Puhdas Rust-koodausmoduuli PostgreSQLin v3-verkkoprotokollalle: etu- ja takapääviestit, kaksisuuntainen SCRAM-SHA-256-käsitalous, teksti- ja binäärimuodot, jotka ovat yhteensopivia `anydb_base::Datum`:n kanssa, sekä `CopyBoth`- ja `pgoutput` v1–v4 -koodausmoduulit loogista replikaatiota varten.

Ei asynkronista ajonaikaa riippuvuutta, ei yhteysomistusta. Viestit lainaavat suoraan vastaanotetut tavut; koodaus kirjoittaa kutsujan toteuttamaan `WireBuf`:iin, jonka verkkokerros voi kirjoittaa suoraan poolattuihin lähetyspuskereihin ja täydentää neljän tavun pituuden paikan päällä. Kehikointi ja yhdistäminen hoidetaan verkkokerroksessa; tämä paketti validoi vain kehikokoittaiset tavumäärät ja parametrimäärät.

Laajennetuissa kyselyissä `Parse`-parametrien OID-määritelmät, `Bind`-parametrien arvot ja muotokoodit tallennetaan inline tavallisina kokoina (8 parametria, 2 muotokoodia); näitä listoja varten ei tehdä viestikohtaista pinoallogiaa. Pinoallogia alkaa vasta, kun inline-kapasiteetti ylitetään.

Käynnistysvaihe tukee v3.0:sta v3.2:een: `CancelRequest`in ja `BackendKeyData`in avainpituus analysoidaan langan pituudesta, ja v3.2 voi kantaa 4–256 tavun avaimia. `PG19_PARAMETER_STATUS` luettelee standardiparametrit, joita palvelimen tulisi raportoida, kun PG 19:n käynnistyminen on suoritettu loppuun.

## Käyttö

### Viestit ja kehikut

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Käynnistysparametrit lainataan rakentajasta; niiden täytyy pysyä elossa, kunnes koodaus on valmis
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ja Sync ovat kaksi peräkkäistä viestiä; parseri poimii ne peräkkäin samasta tavusyrystä
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Laajennetut kokonaisluvut käyttävät kiinteää OID:ia ja big-endian-binäärimuotoa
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

Kokoinen esimerkki on tiedostossa `examples/wire_round_trip.rs`.

Dekoodatut tulokset lainaavat syöttötavuja, joten edellinen viesti on hylättävä ennen seuraavaa jäsentämistä.

### Todennus

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Tuotannossa todentaja tulee taulusta pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Kiinteä nonce pitää asiat toistettavina; palvelimet voivat siirtyä ServerExchange::randomiin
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

Kokoinen esimerkki on tiedostossa `examples/scram_handshake.rs`.

## API

### Käynnistys ja etupää

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-tietotyypin `secret` on lainattu jono, jonka pituus on rajattu 4–256 tavuun. Käynnistysparametrit tarjoavat `user`, `database`, `options` ja `application_name`-pääset.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollan versiotunnukset; `SslRequest { direct }` merkitsee suoraa TLS-yhteyttä, jossa ensimmäinen tavu on TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19:n käynnistysneuvottelun parametrit.
- `StartupParamBuilder`: yhdistää `name\0value`-parametrin parit; `StartupParam` lainaa tavuibertoraattorin.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: valitsee, tulkitaanko yhteinen `p`-merkki pelkkänä/MD5-tunnus sanasanana vai SASL-vastauksena.

### Takapää

- `BeMessage`: kaikki `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kaikki `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-kentät.
- `SqlState`: viisisymbolinen SQLSTATE; yleiset ehdot ovat saatavilla assosioituina vakioiden; sisältää transaktion aikakatkaisun `25P04`, idle-tilan aikakatkaisun transaktiossa `25P03`, lukon puutteen `55P03`, idle-istunnon aikakatkaisun `57P05`, epäonnistuneen transaktion `25P02`, deadlokin `40P01` ja toimenpiteen kieltoaktiivisessa transaktiossa `25001`.
- `FieldDescription`: sarakkeen nimi, taulun OID, attribuutin numero, tyypin OID, leveys, tyypin modifikaattori ja muoto; `new_array` luo yhdenulotteisen array-sarakkeen ja palauttaa `None`:n, jos alkioiden tyypille ei ole array OIdia.

### Koodaus ja rajat

- `WireBuf`: koodauskohteen liittymä; `Vec<u8>` on oletustoteutus; verkko-osasto voi toteuttaa sen poolattujen lähetyspuskureiden avulla kirjoittaessaan viestejä suoraan puskuuriin.
- `MAX_FRAME_LEN`: oletusrajaksi 64 MiB kehusta kohti; tämän rajan ylittävä deklaroidun pituus hylätään.
- `MAX_UNAUTH_FRAME_LEN`: 16 KiB:n raja kehusta kohti ennen todennuksen valmistumista, estämällä todentamattomia yhteyksiä laajentamasta puskuurinkäyttöä.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ylärajat parametrien määrälle, tulossarakkeiden määrälle ja array-alkioiden määrälle.
- `MAX_SASL_METHOD`: yläraja SASL-mekanismien määrälle, jotka ilmoitetaan yhdessä todennuspyynnössä.
- `MAX_STARTUP_PACKET_LEN`: Suurin käynnistyspaketin koko, vastaava PostgreSQLin 10000 tavua.

### Tyypin OIDs ja Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: yhdistetty kartutus skaalari- ja array-OIDien välillä, käyttäen suoraan uudelleen `anydb_pg_err::OidMap`in ja `SqlType`in ilman erillistä array OID -taulua; `typlen` kattaa kiinteäleveydetyypit, `cstring` on `-2`, `vector` on muuttuvan pituuden.
- `DynamicOidMap`: oppii dynaamiset OIDit julkaisijalta replicoinnin virtauksen `Type ('Y')`-perusteella; tukee kaksisuuntaista hakua OID:llä tai tyypin nimellä kohdissa `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ja `vector`.
- `encode_datum_text`, `encode_datum_binary`: kokonaisluvut kirjoitetaan `itoa`-funktiolla ja liukuluvut `zmij`-funktiolla suoraan tulostuspuskuriin.
- `encode_datum_typed`: erottaa `inet`- ja `cidr`-tyyppien välillä tekstiprefiksin ja binäärisen `is_cidr`-lipun saraketyypin perusteella; lisää `timestamptz`-tekstiin `+00`-siirron.
- Teksti- ja binääridekoodaus; teksti- ja merkkijonot lainataan syötteestä, kun taas `numeric`, kaavoitetut `bytea`, `vector` ja binääriset `varbit` lainataan sisäisestä puskurista.
- Kattaa `bool`, kaikki kokonaislukuleveydet, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` sekä `numeric`.
- `pg_lsn` dekoodataan `Uint8`-tyypiksi ja `varbit`-teksti `Text`-tyypiksi; kummallakaan ei ole omaa erillistä varianttia `Datum`-tyypissä.
- `timestamp`-tyypin `infinity` sekä moniulotteiset taulukot ylittävät `Datum`-tyypin esityskyvyn; tällöin palautetaan `Unsupported`-virhe.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: yhdenulotteisten taulukoiden teksti- ja binäärimuodot, joissa kukin alkio koodataan sen ilmoitetun tyypin mukaisesti.
- `encode_record_binary`, `decode_record_binary`: anonyymin koostetun `record`-tyypin (OID 2249) binäärinen kenttäjärjestys; kenttien sisältö säilytetään ennallaan omien tyyppiensä mukaisesti, ja esimerkiksi `text[]`-tyyppiset taulukot voivat olla sisäkkäisiä.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record`-tyyppisten taulukoiden (OID 2287) binäärinen menopaluu; taulukon otsikko ja kunkin alkion pituus käsitellään yhtenäisesti kiinteäkokoisen struktuurin avulla.
- `zerocopy`-käyttöön tarkoitetut kiinteäkokoiset struktuurit big-endian-muotoisilla `I32`/`U32`-arvoilla; taulukko- ja koostetun rekordin etuliitteitä ei enää leikata manuaalisesti tavun siirton perusteella.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardi-OID-vakiot `record`-, `_record`- ja `unknown`-tyypeille; `unknown`-parametrit sitotaan tekstiksi sekä teksti- että binäärimuodossa.

### SCRAM ja MD5

- Luo, käsittele ja tuota `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`-arvoja.
- Sekä asiakas että palvelin soveltavat SASLprep-standardia (RFC 4013) salasanaan ennen PBKDF2-laskentaa; jos normalisointi ei ole mahdollista, siirrytään raakabiteihin PostgreSQL-yhteensopivasti.
- Kolmivaiheinen palvelinpään käsittely; `client_first` palauttaa `server-first-message`-viestin, ja `client_final` tarkistaa todisteen sekä palauttaa `server-final-message`-viestin.
- Asiakaspään käsittely; `first`, `final_message`, `verify_server_final`.
- `md5_password`: tuottaa perinnepohjaisen PostgreSQLin `md5(md5(password || user) || salt)` -vastauksen.

### Logiikkareplikaatio

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ja `HotStandbyFeedback` (`'h'`) `CopyBoth`-virtauksessa; koodaus jättää ulkoinen `CopyData`-merkin pois, ja `parse` hyväksyy vastaavasti vain kuorman.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, sekä v2-streaming-sovellukset, v3 `BeginPrepare ('b')`/kivaiheinen ja v4-laajennettu `StreamAbort`; `Prepare` ja `StreamPrepare` jakavat saman rakenteen, molemmat alkavat `flag`-merkillä. V2-versiosta alkaen streaming-sovellukset sijoittavat `xid` suoraan `Message`/`Type`/`Relation`-merkitsymbolin jälkeen, ja `parse_in_stream` on määritelty.
- `PgOutputVersion`: `V1`–`V4`; `StreamAbort` sisältää vain `xid`- ja `subxid`-kentät v2/v3-versioissa, v4 lisää `abort_lsn`- ja `abort_time`-kentät; koodaus ja dekoodaus valitsevat rakenteen tarkasti version mukaan.
- `TupleData`, `TupleValue`, `OldTuple`: puitettavujen nollakopioinninen lainaus neljälle sarakkeen arvon tyypille `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: `X/YYYYYYYY`-muodon heksadesimaalinen näyttäminen ja jäsennys; `PG_EPOCH_UNIX_MICRO` ja `PG_EPOCH_UNIX_DAY` tarjoavat siirtymät 2000-01-01 -epokista.
