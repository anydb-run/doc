# icode

Rustille ja JavaScriptille suunnattu sarakemuotoinen binäärisarjastuskirjasto.

Rust-puoli ei vaadi `serde`-riippuvuutta, vaan koodaus- ja dekoodauss toteutetaan `icode::Encode`- ja `icode::Decode`-traitien johdolla. JavaScript-puoli käyttää [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) -pakettia koodaukseen, dekoodaukseen ja staattisen koodin generointiin; se on yhteensopiva Rust-puolen linjamuodon kanssa.

Tuloste käyttää determinististä little-endian-koodausmuotoa, joten eri arkkitehtuurilla ja bittijärjestyksellä varustetut koneet tuottavat identtisen bittivirran.

Samassa kehyksen muodossa, kun rakenteen loppuun lisataan oletusarvoilla varustettuja kenttiä, vanhat ja uudet rakenteet pystyvät lukemaan toistensa dataa. Rust tukee merkkijonojen lainaamista syötteestä `&str`-tyypillä.

Vanhan kehyksen muodon päivittämisessä lue ensin olemassa oleva data vanhalla dekodeerijalla ja koodaa se uudelleen uudella kodeerijalla. Päivitä Rust- ja JavaScript-puoli synkronisesti. Kun vanha ja uusi muoto ovat olemassa samanaikaisesti, valitse dekodeerija ulkoisen versiotunnuksen perusteella; pelkkä viimeinen tavu ei riitä muodon tunnistamiseen.

## Suorituskykyarvio

${ ./bench.md }

## Käyttö

### Rust

Koko toimiva koodi löytyy osoitteesta [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// Tyypeille, joille ei ole toteutettu Default-traitia, puuttuvat kentät alustetaan dekoodauksessa `#[icode(default = ...)]`-attribuutilla.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Säilytä alkuperäinen kenttien järjestys ja tyypit muuttumattomina; lisää uudet kentät ainoastaan rakenteen loppuun.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// Koko rakenteen tason `#[icode(default)]` käyttää Default::default() oletuksena kentille, joille ei ole määritetty erillistä arvoa.
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. Rakenteiden ja enumien peruskoodaus ja -dekoodaus `icode::Encode`- ja `icode::Decode`-traitien johdolla
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. Bufferin kierrätys kutsujen välisen pinnoitusallokaation vähentämiseksi
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nollakopiointinen `&'a str`-kenttien viittauksena dekoodaus
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Rakenteen loppuun lisättyjen kenttien kaksisuuntainen yhteensopivuus (myös sisäkköisissä rakenteissa)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

Rajapintojen ja johdettavien ominaisuuksien kuvaus:

- `encode` / `decode`: yksittäisen sarjastuksen ja desarjastuksen pääsykohdat.
- `Buffer`: kierrättää sisäiset sarakkepuskurit ja koodaustilan kutsujen välillä, jotta muistia ei allokoita uudelleen.
- `Encode` / `Decode<'a>` / `DecodeOwned`: johdettavien makrojen tuottamat koodaus- ja dekoodaus-traitit. Kun oletusominaisuus `derive` on poistettu käytöstä, käännetään vain keskeiset rajapinnat ja manuaaliset toteutukset.
- `#[derive(icode::Encode, icode::Decode)]`: tukee nimettyjä rakenteita, tuplerakenteita, yksikkörakenteita ja enumia sekä viittauselinaikaparametreja.

### JavaScript

JavaScript-puoli käyttää [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) -pakettia koodaukseen ja dekoodaukseen. Täydellinen esimerkki löytyy osoitteesta [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. Sarakemuotoisen koodauksen ja dekoodauksen suorittaminen kombinaattoreilla
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. Rakenteen loppuun lisättyjen kenttien kaksisuuntainen yhteensopivuus
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Harva taulukkoenum (tyhjät kohdat kuvaavat kuormattomia variaanteja)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Numeeristen kuvausten perusteella generoidut JS-koodaus- ja -dekoodausmoduulit, ladattavissa tarvittaessa
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

JavaScript-moduulien kuvaus:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: koodaus ja dekoodaus erotetaan omiksi kombinaattoreikseen. Rakenteiden, tupelten ja enumien kuormat kartoitetaan paikkataulukoiksi, ja pakkaaja suorittaa puunleikkausoptimoinnin tarpeen mukaan.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generoivat staattisia JS-koodaus- ja -dekoodausmoduuleja numeeristen tyyppikuvausten perusteella. Ne tuotetaan komentosarjatyökalulla `icode2js` erikseen.
- Täydellinen tyyppiluettelo, virhekoodit ja koodin generointia koskevat ohjeet löytyvät osoitteesta [icode.js-dokumentointi](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Rakenteen kehitys ja yhteensopivuus

Rakenteet ottavat kentät vastaamaan aseman perusteella. Säilytä koodattujen kenttien järjestys, tyypit ja koodausmuodot muuttumattomina, ja lisää loppuun oletusarvoilla varustettuja kenttiä, jotta versioita voi lukea toisistaan. Tätä sääntöä koskee myös sisäkkäiset rakenteet ja joukoissa olevat rakenteet.

- Kun uusi rakenne lukee vanhaa dataa, se täyttää oletusarvot vain puuttuviin loppusarakkeisiin. Jos deklaroidun olemassa olevan sarakkeen on katkaise, palautetaan virhe.
- Vanha rakenne ohittaa tuntemattomat loppusarakkeet lukien uutta dataa, ja uudelleenkodeerauksessa nämä sarakkeet häviävät. Jos laajennettuja kenttiä halutaan säilyttää, takaisin kirjoittamisen tulee tehdä ohjelma, joka tuntee koko rakenteen.
- Saman tyyppisten kenttien järjestyksen vaihto voi vaiettaa muuttaa merkitystä. Tavalliset tuple-t ja enum-muodot eivät omaa itsenäistä rakenteen rajaa; laajennustarpeessa niitä voi wrappata rakenteella. Monivarianttisissa enummissa, kun loppuun lisataan rakennetta sisältävä variantti ja uuden variantin lukumäärä on nolla, vanha ja uusi versio pystyvät lukemaan toisensa molemmin suunnin. Yksivarianttisen enummin laajentaminen monivarianttisiksi muuttaa label-sarakkeen layoutia, ja tämä ei kuulu edellä kuvattuun sääntöön.
- Säilytä joukon avaimien uniikkuus. Jos lukuun johtuu niin, että eri avaimet yhdistyvät samaan arvoon, `BTreeMap` ja `BTreeSet` palauttavat `Error::DuplicateKey`-virheen.

Määritysattribuuttien kuvaus:

- `#[icode(default)]` (kenttä): merkitsee rakenteen loppuun lisätyn kentän. Kun kenttä puuttuu, kutsutaan `Default::default()`. Myös tämän attribuutin jälkeiset kentät, joita ei ohiteta, on merkittävä `default`- tai `skip`-attribuutilla.
- `#[icode(default)]` (rakenne): ottaa käyttöön `Default::default()` kaikille tämän rakenteen kentille, joille ei ole määritetty erillistä arvoa eikä niitä ole ohitettu. Kenttien tyyppien on toteutettava `Default`.
- `#[icode(default = lauseke)]`: Määrittää puuttuvalle kenttälle alustava lauseke. Soveltuu tyypille, joka ei toteuta `Default`-raitaa, tai tilanteisiin, joissa tarvitaan nollasta poikkeava oletusarvo. Lausekkeessa `Self` viittaa alkuperäiseen rakenteeseen tai enummiin, ja `return` palauttaa vain kyseisen kentän alkuperäisen arvon.
- `#[icode(skip)]`: ohittaa kentän koodauksen ja dekoodauksen. Dekoodauksessa kenttä täytetään `Default::default()`-arvolla, tai alkuarvo voidaan määrittää yhdistämällä `#[icode(skip, default = ilmaisu)]`.
- `#[icode(crate = polku)]`: määrittää makron laajennuspolun, kun `icode` tuodaan uudelleen paketoituneen crate:n kautta.

Kun koko sisäkkäinen kenttä puuttuu, kohde konstruoitaa ulomman kentän alustussääntöjen mukaan. Esimerkissä `EndpointV2`-tapauksessa, kun lukee olemassa olevan vanhan endpointin, puuttuva `port` saa arvon `8080`. Jos koko endpoint puuttuu ja ulkoinen taso käyttää `#[icode(default)]`, deklaroitu `EndpointV2::default()` asettaa portin arvoksi `0`.

## Kehyksen muoto

Jokainen juuriarvo koodataan omaksi kehykseksi, joka sisältää peräkkäin saraketiedot, esijärjestyksessä (preorder) järjestetyt rakenteiden metadata ja metadataan kokonaispituus tavuissa käänteisessä järjestyksessä. Metadatan kokonaisluvut ja pakattujen sarakkeiden poikkeusluvut käyttävät lyhyintä unsigned LEB128-koodia.

Kun rakenteen solmuja ei ole, kehyksen loppuun kirjoitetaan silti `0`. Esimerkiksi `()` koodataan `[0]`-muodossa ja `7u8` `[7, 0]`-muodossa. Vaikka uusi enum-variantti esittäisi rakenteen ensi kertaa, vanhojen varianttien kehyslayout pysyy muuttumattomana, jos kyseinen kehys ei käytä sitä.

Rakenteen sarakeryhmä lähettää solmun vain, kun elementin luku on suurempi kuin nolla; tyhjät joukot, `Option::None` ja nollaluvun enum-variantit eivät produkoita payloadia eikä kirjoita solmuta. Solmu kirjoittaa ensin tiukan headerin `(kenttien_lkm << 2) | (payload_ole << 1) | (jälkeläisiä_ole)`, ja sen jälkeen kirjoittaa nollasta poikkeavat payloadin tavumäärä ja jälkeläisten metadatan tavumäärä vain, kun vastaava lippu on 1. Kenttien luku ei sisällä `skip`-kenttiä, mutta sisältää nollatavuiset kentät; jälkeläisten pituuden luku ei sisällä kyseistä solmua.

Oletetaan, että kirjoitettujen kenttien lukumäärä on `w`, luettujen kenttien lukumäärä on `r` ja pakollisen etuliitteen pituus on `p`.

- Kun `w < p`, dekodeeraus hylätään.
- Muuten lue ensimmäiset `min(w, r)` saraketta. Jokainen sisäinen solmu soveltaa tätä sääntöä itsenäisesti.
- Kun `w <= r`, tämän solmun payload ja jälkeläisten metadata on käytettävä täsmälleen loppuun, ja jäljelle jäävien `r - w` kenttää käytetään oletusarvoja.
- Kun `w > r`, ohita tuntematon loppu osan solmurajojen mukaan äläkä jäle tuntemattomien sarakkeiden sisältöä.

Tämä sääntö voidaan validoida puun korkeuden perusteella. Lehtisolmu määrittää yhteisen etuliitteen kenttien lukumäärän perusteella; se voidaan tunnistaa myös silloin, kun sarake käyttää nollaa tavua. Vanhemmansolmu lukeen lapsisolmun headerin jälkeen katkeaa ensin alipuu kahden pituuden mukaan ja dekodeeaa sen jälkeen rekursiivisesti leikkauksen sisällä. Siten riippumatta siitä, kuinka monta loppusaraketta lapsisolmu täyttää tai ohittaa, vanhemman solmu lukee seuraavan sisaruskennan alipuu loppumiskohdasta. Jokainen käynyt solmu luetaan vain kerran, ja tuntemattoman alipuun ohitusajan ei ole merkitystä alipuu koon suhteen.

Tämä takaus edellyttää, että syötteen kehys on validi ja että molemmat osapuolet ovat sopineet yhteisestä etuliitteestä. Kehys ei sisällä kenttien nimiä eikä tyyppejä, joten samaa leveyttä olevien kenttien järjestyksen vaihtoa ei voi tunnistaa automaattisesti, eikä tuntemattomien loppusarakkeiden sisäistä semantiikkaa voi validoida.

## Sarakkeiden validointi

- Pakattujen bittien sarakkeen jokaisen deltaarvon on täytettävä ehto `base + delta <= 255`, ja viimeisen tavun käyttämättömät ylhät bitit on oltava nollia. Dekodeerija voi ensin todistaa bitileveyden perusteella, ettei koko sarake ylitä, muuten se tarkistaa kohdistetusti.
- `PFOR` käyttää rengasikkunaa. Olkoon `d = (value - base) mod 256`. Kun `d < 15`, puolitavu kirjoitetaan suoraan arvolla `d`. Muille arvoille kirjoitetaan merkki `15`, ja alkuperäinen tavu tallennetaan escape-tauluun merkkien järjestyksessä. Merkkien ja taulun tietueiden välillä on oltava yksi yhteen vastaavuus.
- Pituussarake käyttää `255`-merkkiä pituuksille, jotka on tallennettu apusarakkeeseen. Tarkista ensin, että jokainen apusarakkeen arvo on vähintään `255`, ja tarkista sitten kokonaispituuden yläraja.
- Merkkijonoiden sanakirjassa validoidaan ensin jokaisen tietueen UTF-8-koodaus, ja tehdään duplikaattitarkistus. Samaa hashia sisältävät ehdokastietuet verrataan tavuittain. Uudet tunnistenumerot lähtevät `0`:sta ja kasvavat esintyyntymisjärjestyksessä; jo nähtyjä numeroita voidaan toistaa. Dekodeerauksessa tarkistetaan rivittain ensin tunnusnumero, sitten kumuloidaan rivin tavumäärä ja tarkistetaan yläraja, ja lopuksi varmistetaan, että kaikki tietueet on käytetty.
- Kodeerija voi valita kompressiotavan näytteenoton perusteella. Dekodeerija käyttää vain kokonaista dataa tai todistettavia rajoja legitimisyyden määrittelyyn.

## Dekoodausraja

`decode` ja `Buffer::decode` rajoittavat oletuksena laajennetun pituuden sarakkeittain, oletusarvona `DEFAULT_LIMIT` (`2^24`). Joukot lasketaan saman sarakkeen kaikkien rivojen elementtien kokonaismääräksi, kiinteän pituuden taulukot laajennettujen elementtien lukumääräksi, ja merkkijonot laajennettujen UTF-8-tavuiksi. Kompressiotehokkuus ei vaikuta rajoihin.

`decode_with_limit(raw, max_len)` ja `Buffer::decode_with_limit(raw, max_len)` säätävät vain kyseistä kutsua. 64-bittisellä alustalla voi määrittää `0..=2^30-1`, 32-bittisellä enintään `2^27-1`; alueen ulkopuolella palautetaan `Error::Len`. Koodauksessa ei käytetä oletusdekodeerausrajoja. Suurten dataeräiden käsittelyssä lukuportaalla on asetettava riittävät rajat tai koodattava erissä. Raja koskee vain kehysessä todella dekoodattuja sarakkeita. Puuttuvien kenttien oletusarvot rakennetaan paikallisella koodilla, ja kutsujan tulee hallita erikseen niiden kustannukset ja tuloksen kokonaismuistinkulutus.

## Ydinsuunnittelu

- Deterministinen little-endian-järjestys: kaikki kokonais- ja liukuluvut koodataan kiinteällä little-endian-järjestyksellä ja bittileveydellä. Tuloksena oleva bittivirta ei riipu alustan bittijärjestyksestä eikä osoittimien leveydestä.
- Sarakemuotoinen tallennus ja bittitasojen hajoittelu: samannimiset kentät sijoitetaan vierekkäin. Kokonaisluvut (kehyksen referenssiarvosta tehty vähennys) ja liukuluvut jaetaan merkityksellisiin bittitasoihin, mikä parantaa paikallista korrelaatiota `zlib`- ja `zstd`-pakkauksille.
- Mukautuva sarakkeiden koodaus: bittitasot valitsevat arvojen jakautumisen perusteella joko vakioarvon, bittileveydellä pakkaamisen, `PFOR`-poikkeamien korjauslohkon tai alkuperäisen kanavan. Merkkijonosarakkeet vaihtavat perustan mukaan vakioarvojen, luokitellun sanaston ja alkuperäisen leikkeen välillä.
- Vektoriprimitiivien eristäminen: arkkitehtuurista riippuvat vektoritoteutukset kootaan sisäiseen yhtenäiseen ydin-traitiin. Little-endian-arkkitehtuurit ohjataan SIMD-reitille, kun taas muut arkkitehtuurit ja loppuosat palautuvat skalaariseen toteutukseen.
- Dekoodauksen täydellinen validointi: validoida determinististen sääntöjen mukaan kehyksen loppu, kanoninen LEB128, solmujen nollasta poikkeavien lippujen bijektio, sarakkeiden rajat, pakattujen sarakkeiden käyttämättömät nollat täydennysbitit, enum-diskriminanttiarvot ja UTF-8-validius.

## Suorituskykyarvion yksityiskohdat

${ ./bench/detail.md }
