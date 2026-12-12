# anydb_pg_proto

PostgreSQLin v3-protokollin puhdas Rust-koodattu koodaus- ja dekoodausmoduuli: etu- ja takapään viestit, SCRAM-SHA-256 -kaksisuuntainen kädenotto, `anydb_base::Datum`-tyyppiin liittyvät teksti- ja binäärimuodot sekä loogiseen kopiointiin vaadittavat `CopyBoth`- ja `pgoutput` v1–v4 -koodaukset ja -dekoodaukset.

Ei riipu asynkronisesta ajonaikaisesta ympäristöstä eikä pidä socketia hallussaan. Viestit lainaavat vastaanotettuja tavuja suoraan; koodauksen tulosteet kirjoitetaan soveltajan toteuttamaan `WireBuf`:iin, ja verkkokerros voi kirjoittaa suoraan puskuroituun lähetyslohkoon sekä täyttää paikalleen neljän tavun pituuden. Pienennys ja pakkaaminen kuuluvat verkkokerrokselle; tämä crate tarkistaa vain yhden ruudun tavumäärän ja parametrien lukumäärän.

Laajennetun kyselyn `Parse`-parametrin OID, `Bind`-parametrin arvo ja muotokoodi tallennetaan tavanomaisissa määrissä suoraan inline-merkkinä (8 parametria, 2 muotokoodia); jokainen viesti ei varaa näille listoille erillistä kasa-muistia, vaan vasta inline-kapasiteetin ylittyessä siirrytään kasaan.

Käynnistysvaihe tukee versioita v3.0–v3.2: `CancelRequest`- ja `BackendKeyData`-viestien avaimen pituus luetaan verkon pituuden mukaan; v3.2:ssa avain voi olla 4–256 tavua. `PG19_PARAMETER_STATUS` ilmoittaa standardiparametrit, jotka PG 19:n käynnistyksen jälkeen on palautettava.

## Käyttö

### Viestit ja kehykset

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Käynnistysparametrit lainaavat builderin, ja ne on pidettävä elossa koodauksen valmistumiseen asti
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ja Sync ovat vierekkäiset viestit; parseri noutaa ne peräkkäin samasta bittialueesta
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Laajennetut kokonaisluvut käyttävät kiinteää OID:tä ja big-endian-binäärimuotoa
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

Koko esimerkki on tiedostossa `examples/wire_round_trip.rs`.

Jäsennöstä saatu tulos lainaa syötebitejä, joten edellinen viesti on hylättävä ennen seuraavaa jäsennysvaihetta.

### Todennus

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Todellisessa käytössä verifier tulee pg_authid-taulusta
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Kiinteä nonce helpottaa toistettavuutta; palvelin voi käyttää sen sijasta ServerExchange::random-menetelmää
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

Koko esimerkki on tiedostossa `examples/scram_handshake.rs`.

## Käyttöliittymät

### Käynnistys ja etupää

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-viestin `secret` on lainattu viilu, jonka pituusraja on 4–256 tavua. Käynnistysparametreille on saatavilla `user`, `database`, `options` ja `application_name`-accessorit.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollan versiotunnukset; `SslRequest { direct }` merkitsee, että ensimmäinen tavu on TLS ClientHello-suora TLS-yhteys.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19:n käynnistysneuvottelun parametrit.
- `StartupParamBuilder`: yhdistää `name\0value`-parametriparit; `StartupParam` lainaa niiden bittien iteraattorin.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: valitsee, tulkitaanko jaettu `p`-merkki selkokielisen/MD5-salasanan vai SASL-vastauksen mukaan.

### Takapää

- `BeMessage`: kaikki `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: täydelliset `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-kentät.
- `SqlState`: viisitavuinen SQLSTATE, jonka yleisimmät olosuhteet on liitetty vakioilla; mukana ovat transaktion aikakatkaisu `25P04`, tyhjäntoiminnan aikakatkaisu `25P03`, lukituksen saamattomuus `55P03`, tyhjän istunnon aikakatkaisu `57P05`, epäonnistunut transaktio `25P02`, kuolonlukko `40P01` sekä aktiivisessa transaktiossa kielletyt toiminnot `25001`.
- `FieldDescription`: sarakkeen nimi, taulun OID, attribuutin numero, tyypin OID, leveys, tyypin muunnos ja esitysmuoto; `new_array` luo yhdenulotteisen taulukkosarakkeen, ja jos elementin tyyppi ei omaa taulukko-OID:ta, se palauttaa `None`.

### Koodaus ja rajoitukset

- `WireBuf`: koodauksen kohdekäyttöliittymä, jonka oletustoteutus on `Vec<u8>`; verkkokerros voi toteuttaa sen poolattuihin lähetyslohkoihin, jolloin viestit kirjoitetaan suoraan lähetyslohkoihin.
- `MAX_FRAME_LEN`: oletusarvoinen yhden kehysen yläraja on 64 MiB; jos ilmoitettu pituus ylittää rajan, kehyksestä kieltäydytään.
- `MAX_UNAUTH_FRAME_LEN`: todennuksen valmistumiseen asti yhden kehysen yläraja on 16 KiB, jotta todentamaton yhteys ei voi laajentaa puskureita.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametrien, tulosarakkeiden ja taulukkoalkioiden enimmäsmäärät.
- `MAX_SASL_METHOD`: yhden todennuspyynnön aikana ilmoitettavien SASL-mekanismien enimmäsmäärä.
- `MAX_STARTUP_PACKET_LEN`: käynnistyspaketin enimmäispituus, joka vastaa PostgreSQLin 10 000 tavua.

### Tyypin OID ja Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalaari-OID:n ja taulukko-OID:n yhtenäinen kartoitus; käyttää suoraan `anydb_pg_err::OidMap`- ja `SqlType`-rakenteita eikä ylläpitä erillistä taulukko-OID-taulukkoa; `typlen` kattaa kiinteäpituiset tyypit, `cstring` on `-2` ja `vector` on muuttuvan pituinen.
- `DynamicOidMap`: oppii julkaisupään dynaamiset OID:t kopiointivirran `Type ('Y')`-viestistä ja tukee kaksisuurtaista haku `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` sekä `vector`-tyyppien OID:n tai tyypin nimen perusteella.
- `encode_datum_text`, `encode_datum_binary`: kokonaisluvut kirjoitetaan lähtövälimuistiin `itoa`:lla ja liukuluvut `zmij`:llä.
- `encode_datum_typed`: erottaa saraketyypin perusteella `inet`- ja `cidr`-tyyppien tekstiprefiksit sekä binäärisen `is_cidr`-lipun; `timestamptz`-tekstiin lisätään `+00`-siirto.
- `DecodeBuf`: tekstin ja binäärin dekoodaus; teksti ja bittijonot lainataan syötteestä, `numeric`, eskaapoidut `bytea`, `vector` sekä binääriset `varbit` lainataan sisäisestä välimuistista.
- Kattaa `bool`, kaikki kokonaislukuleveydet, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` sekä `numeric`.
- `pg_lsn` dekoodataan `Uint8`-arvoksi ja `varbit`-teksti `Text`-arvoksi; kummallakaan ei ole erillistä muunnosta `Datum`-tyypissä.
- `timestamp`-tyypin `infinity`-arvo ja moniulotteiset taulukot eivät kuulu `Datum`-esityksen piiriin; palautetaan `Unsupported`-virhe.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: yhdenulotteisten taulukoiden teksti- ja binäärimuodot, joissa jokainen alkio koodataan sen määritellyn tyypin mukaisesti.
- `encode_record_binary`, `decode_record_binary`: nimettömän komposiittityypin `record` (OID 2249) binääriset kenttäsekvenssit; kenttien sisältö säilytetään alkuperäisessä muodossaan oman tyypin mukaisesti, ja sisäkkäisiä taulukkoja kuten `text[]` voi käyttää.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record`-taulukoiden (OID 2287) binäärinen menovastavuus; taulukon otsikko ja kunkin alkion pituus käsitellään yhtenäisesti kiinteäpituisen rakenteen avulla.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-käyttöön tarkoitetut kiinteäpituiset rakenteet, joissa käytetään big-endian-muotoisia `I32`/`U32`-arvoja; taulukoiden ja komposiittitietueiden etuliitteitä ei enää leikata manuaalisesti tavusiirtymien perusteella.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`-, `_record`- ja `unknown`-tyyppien vakio-OID:t; `unknown`-parametri sidotaan sekä teksti- että binäärimuodossa tekstimuotoisesti.

### SCRAM ja MD5

- `ServerSecret`: käsittelee, muodostaa ja tulostaa muotoa `SCRAM-SHA-256$<iteraatiot>:<suola>$<StoredKey>:<ServerKey>` olevia arvoja.
- Asiakas ja palvelin soveltavat salasanaan SASLprep-standardia (RFC 4013) ennen PBKDF2:ta; jos normalisointi ei ole mahdollista, palautetaan alkuperäiset tavut, mikä on yhteensopivaa PostgreSQLin kanssa.
- `ServerExchange`: palvelimen kolmivaiheinen kätys; `client_first` palauttaa `server-first-message`-viestin ja `client_final` tarkistaa todisteen sekä palauttaa `server-final-message`-viestin.
- `ClientExchange`: asiakkaan kätys; `first`, `final_message`, `verify_server_final`.
- `md5_password`: muodostaa PostgreSQLin vanhan `md5(md5(password || user) || salt)`-vastauksen.

### Logiikkakopiointi

- `ReplMsg`: `CopyBoth`-virralla kulkevat `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ja `HotStandbyFeedback` (`'h'`); koodauksessa ulkoinen `CopyData`-merkki jätetään pois, ja `parse` ottaa vastaan ainoastaan niiden sisällön.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` sekä v2:n suoratoimiset transaktiot, v3:n `BeginPrepare ('b')`/kaksivaiheinen valmistelu ja v4:n laajennettu `StreamAbort`; `Prepare` ja `StreamPrepare` ovat saman muotoisia ja alkavat molemmat `flag`-kentällä. v2:stä alkaen suoratoimisen transaktion `xid` seuraa välittömästi `Message`/`Type`/`Relation`-merkkijonon jälkeen, ja lisäksi tarjotaan `parse_in_stream`.
- `PgOutputVersion`: `V1`–`V4`; v2:ssa ja v3:ssa `StreamAbort` sisältää vain `xid`- ja `subxid`-kentät, kun taas v4:ssä niihin lisätään `abort_lsn` ja `abort_time`. Koodaus ja dekoodaus valitsevat muotoilun tiukasti käytetyn version perusteella.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` – neljän sarakearvotyypin nollakopiointiin perustuva kehysten tavujen lainaus.
- `PgLsn`: `X/YYYYYYYY` -muotoinen heksadesimaaliesitys ja -jäsennys; `PG_EPOCH_UNIX_MICRO` ja `PG_EPOCH_UNIX_DAY` määrittelevät 2000-01-01 -ajanhetkeen perustuvan aikapersiinteen siirtymän.
