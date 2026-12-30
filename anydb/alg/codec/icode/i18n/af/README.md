# icode

'n Kolombaseerde binêre serialiseringsbiblioteek vir Rust en JavaScript.

Die Rust-kant het geen afhangigheid van `serde` nie en lei kodeer- en ontkodeerimplementasies af deur `icode::Encode` en `icode::Decode`; die JavaScript-kant word deur [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) verskaf vir kodeer- en ontkodeerfunksies sowel as statiese kodegenerering, en is interoperabel met die Rust-kant se lynformaat.

Die produk gebruik 'n deterministiese little-endian-koderingsformaat, sodat verskillende argitektuur- en bytevolgorde-masjiene dieselfde bytestroom lewer.

Onder dieselfde raamformaat kan nuwe en ou strukture mekaar se data lees nadat velders met verstekwaardes aan die einde van die struktuur bygevoeg is. Rust ondersteun die gebruik van `&str` om stringe in die invoer te leen.

Wanneer van die ou raamformaat opgewaard word, lees eers die bestaande data met die ou ontkoder, en kodeer dit dan met die nuwe kodeer. Werk Rust en JavaScript gelyktydig op. Wanneer ou en nuwe formate naastenkaar bestaan, kies die ontkoder aan die hand van ’n eksterne weerga-etiket; die formaat mag nie bloot op grond van die laaste greep bepaal word nie.

## Prestasie-evaluering

${ ./bench.md }

## Gebruik

### Rust

Die volledige uitvoerbare kode is beskikbaar by [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Vir tipes wat nie Default implementeer nie, word ontbrekende waardes tydens ontkodering met `#[icode(default = ...)]` geïnisialiseer.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Behou die oorspronklike veldvolgorde en -tipes, en voeg nuwe velde slegs aan die einde van die struktuur by.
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

// `#[icode(default)]` op konteinervlak gebruik Default::default() as die verstekwaarde vir velde wat nie afsonderlik gespesifiseer is nie.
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
  // 1. Basiese kodeer- en ontkodeerfunksies vir strukture en enums, deur `icode::Encode` en `icode::Decode` af te lei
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

  // 2. Hergebruik Buffer om heap-alkoole tussen aanroepe te verminder
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nul-kopie-geleende ontkodering van `&'a str`-velde
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Tweerigtingversoenbare ontwikkeling van velde aan die einde van strukture (insluitend geneste strukture)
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

Beskrywing van die koppelvlak en afgeleide eienskappe:

- `encode` / `decode`: Insetpunte vir enkelslag-serialisering en -deserialisering.
- `Buffer`: Hergebruik interne kolombuffers en koderaarstatus tussen aanroepe om herhaalde geheue-alkoole te vermy.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Ondersteun kodeer- en ontkodeertraits wat deur afgeleide makro's gegenereer word; wanneer die verstek `derive`-eienskap uitgeskakel word, word slegs die kernenkoppelvlakke en handmatige implementasies saamgestel.
- `#[derive(icode::Encode, icode::Decode)]`: Ondersteun benoemde strukture, tuplestrukture, eenheidstrukture en enums, asook lewensdureparameters vir geleende verwysings.

### JavaScript

Die JavaScript-kant verskaf kodeer- en ontkodeerfunksies deur middel van [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); die volledige voorbeeld is beskikbaar by [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Gebruik direk komposiete vir kolombaseerde kodeer- en ontkodeerfunksies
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

// 2. Tweerigtingversoenbare ontwikkeling van velde aan die einde van strukture
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparse-array-enum (leë plekke verteenwoordig variante sonder lading)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Genereer JS-kodeer- en ontkodeermodules wat volgens behoefte ingevoer word, op grond van numeriese beskrywings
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

Beskrywing van JavaScript-modules:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kodeer- en ontkodeerfunksies word as onafhanklike komposiete geskei; struktuur-, tuple- en enumladings word almal na posisie-arrays gemap en saam met 'n pakketer volgens behoefte geoptimaliseer deur boom-afkap.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Genereer statiese JS-kodeer- en ontkodeermodules op grond van numeriese tipebeskrywings, en lewer dit massaal met die opdragregeprogram `icode2js`.
- Die volledige tydelys, foutkodes en kodegenereringsverduidelikings is beskikbaar in die [icode.js-dokumentasie](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Strukturele ontwikkeling en versoenbaarheid

Strukture pas velders aan hul posisie toe. Solank die volgorde, tipe en kodeermetode van reeds gekodeerde velders onveranderd bly, kan velders met verstekwaardes aan die einde bygevoeg word om leesbaarheid oor verskillende weergawes te verseker. Hierdie reël geld ook vir geneste strukture en strukture binne versamelings.

- Wanneer ’n nuwe struktuur ou data lees, word slegs die ontbrekende velders aan die einde met verstekwaardes gevul. ’n Fout word teruggegee wanneer ’n veld wat reeds verklaar is afgekap word.
- Wanneer ’n ou struktuur nuwe data lees, word onbekende velders aan die einde oorgeslaan; tydens herkodeer word hulle verwerp. Wanneer uitgebreide velders behou moet word, moet dit deur ’n program wat die volledige struktuur ken, teruggeskryf word.
- Velders met dieselfde tipe kan, indien hul volgorde omgeruil word, stilweg van betekenis verander. Gewone tuples en enum-laaie het geen afsonderlike struktuurgrense nie; gebruik ’n struktuur as omsluiting wanneer uitbreiding nodig is. Wanneer ’n multi-variant-enum ’n nuwe variant met ’n struktuur aan die einde kry en die telling van nuwe variante nul is, kan nuwe en ou weergawes in beide rigtings lees; die uitbreiding van ’n enkel-variant-enum na ’n multi-variant-enum verander egter die indeling van die etiketveld en val nie onder hierdie reël nie.
- Handhaaf die uniekheid van versamelingssleutels. Indien verskillende sleutels ná lees saamsmelt tot dieselfde waarde, gee `BTreeMap` en `BTreeSet` `Error::DuplicateKey` terug.

Beskrywing van konfigurasie-eienskappe:

- `#[icode(default)]` (veld): Merk 'n nuwe veld wat aan die einde van die struktuur gevoeg is; wanneer dit ontbreek, word `Default::default()` aangeroep. Velde ná hierdie eienskap wat nie oorgeslaan word nie, moet ook met `default` of `skip` gemerk word.
- `#[icode(default)]` (struktuur): Aktiveer `Default::default()` eenvormig vir velde in die huidige struktuur wat nie afsonderlik gekonfigureer of oorgeslaan is nie; die veldtipes moet Default implementeer.
- `#[icode(default = uitdrukking)]`: Spesifiseer ’n initialiseringsuitdrukking vir ontbrekende velders. Toepaslik vir tipes wat `Default` nie implementeer nie, of vir scenarios waar ’n nie-nul-verstekwaarde nodig is. `Self` in die uitdrukking verwys na die oorspronklike struktuur of enum; `return` gee slegs die initialwaarde van daardie veld terug.
- `#[icode(skip)]`: Ignoreer die kodeer- en ontkodeerproses van die veld; tydens ontkodering word dit met `Default::default()` gevul, of met 'n aanvanklike waarde wat deur `#[icode(skip, default = uitdrukking)]` gespesifiseer word.
- `#[icode(crate = pad)]`: Spesifiseer die pad vir makro-uitbreiding wanneer `icode` deur 'n omsluitende crate heruitgevoer word.

Wanneer ’n hele geneste veld ontbreek, word die objek volgens die initialiseringsreël van die buiteveld geskep. Neem byvoorbeeld `EndpointV2` in die voorbeeld: wanneer ’n bestaande ou eindpunt sonder `port` gelees word, word `8080` verkry. Indien die hele eindpunt ontbreek en die buiteveld `#[icode(default)]` gebruik, stel die afgeleide `EndpointV2::default()` die poort op `0`.

## Raamformaat

Elke wortelwaarde word as 'n raam gekodeer, met inhoude in die volgorde: kolomdata, struktuurmetadata in voorafgaande volgorde, en die totale metadata-lengte wat in omgekeerde bytevolgorde geskryf word. Metadata-integers en ingepakte kolom-afwykingsstellings gebruik albei die kortste ongetekende LEB128.

Selfs sonder struktuurbone word ’n `0` aan die raameinde geskryf. Byvoorbeeld: `()` word as `[0]` gekodeer en `7u8` as `[7, 0]`. Selfs wanneer ’n nuwe enumvariant ’n struktuur vir die eerste keer invoer, bly die raamindeling van bestaande variante onveranderd solank dié raam dit nie gebruik nie.

’n Struktuurveldgroep stel slegs ’n knoop uit wanneer die elementtelling groter as nul is. Leë versamelings, `Option::None` en enumvariante met ’n telling van nul genereer geen lading nie en skryf ook geen knoop nie. Die knoop skryf eers ’n kompakte kop `(veldtelling << 2) | (het_lading << 1) | het_nageslag`, en skryf daarna slegs nie-nul-ladinggrootte en nie-nul-nageslag-metadatagrootte wanneer die ooreenstemmende merke 1 is. Die veldtelling sluit `skip` uit maar sluit velders met nul grepe in; die nageslaglengte sluit die huidige knoop nie in nie.

Stel die aantal geskrewe velders op `w`, die aantal geleesde velders op `r`, en die lengte van die verpligte voorvoegsel op `p`.

- Wanneer `w < p`, word ontkodering geweier.
- Andersins word die eerste `min(w, r)` velders gelees. Hierdie reël word onafhanklik op elke geneste knoop toegepas.
- Wanneer `w <= r`, moet die lading en nageslag-metadata binne die huidige knoop presies uitgeput word; die oorblywende `r - w` velders word met verstekwaardes gevul.
- Wanneer `w > r`, word onbekende velders aan die einde volgens die knoopgrense oorgeslaan, en die interne inhoud van onbekende velders word nie ontleed nie.

Hierdie reël kan volgens boomhoogte geverifieer word. Blaaiknope bepaal die gemeenskaplike voorvoegsel aan die hand van die veldtelling; selfs wanneer ’n veld nul grepe inneem, kan bepaal word of dit voorkom. Nadat ’n ouerknoop die kop van ’n kinderknoop gelees het, sny dit eers die subboom volgens die twee lengtes uit en ontkoder dit dan rekursief binne die sny. Dus, ongeag of die kinderknoop velders aanvul of oorslaan, lees die ouerknoop die volgende broerveld vanaf die subboom se einde. Elke besoekte knoop word slegs een keer gelees, en die tyd om onbekende subbome oor te slaan, is onafhanklik van hul grootte.

Hierdie waarborg vereis dat die invoerraam geldig is en dat albei kante ’n gemeenskaplike voorvoegsel ooreenstem. Raams dra geen veldname of tipes nie; daarom kan die outomatiese herkenning van omgeskuwde velders met dieselfde breedte nie verseker word nie, en die interne semantiek van onbekende velders aan die einde kan ook nie geverifieer word nie.

## Veldvalidering

- Elke inkrement in ’n bitgepakte veld moet voldoen aan `base + delta <= 255`, en die onbenutte hoë bits van die laaste greep moet nul wees. Die ontkoder kan eers met die bitbreedte bewys dat die hele veld nie sal oorloop nie; andersins moet elke item afsonderlik nagegaan word.
- `PFOR` gebruik ’n ringvenster. Stel `d = (value - base) mod 256`. Wanneer `d < 15`, moet die nibble direk as `d` geskryf word. Ander waardes skryf die merkteken `15`, en die oorspronklike grepe word in die ontsnappingstabel volgens die merktekenvolgorde geplaas. Merktekens en tabelitems moet een-tot-een ooreenstem.
- Lengtevelders gebruik `255` as ’n merkteken vir die lengte wat in ’n hulpveld gestoor word. Eers word nagegaan dat elke hulpwaarde minstens `255` is, dan word die maksimumtotallengte nagegaan.
- Die stringwoordeboek valideer eers die UTF-8-kodeering van elke inskrywing, dan word dubbele opgespoor. Kandidate met dieselfde hash word greep vir greep vergelyk. Nuwe nommers begin by `0` en neem in die volgorde van eerste voorkoms toe; reeds gesien nommers kan herhaal word. Tydens ontkodering word per ry eers die nommer nagegaan, dan die totale greepgetal vir daardie ry opgebou en die limiet nagegaan, en laastens bevestig dat alle inskrwings gebruik is.
- Die kodeer kan op grond van steekproefneming ’n kompressiemetode kies. Die ontkoder bepaal geldigheid slegs op grond van die volledige data of bewysbare grense.

## Ontkoderingslimiet

`decode` en `Buffer::decode` beperk standaard die uitbreidingslengte per veld; die verstekwaarde is `DEFAULT_LIMIT` (`2^24`). Vir versamelings word die telling op grond van die totale aantal elemente oor alle rye in dieselfde veld bereken; vir arrays met vaste lengte op grond van die elementantalle na uitbreiding; vir stringe op grond van die totale UTF-8-greepgetal na uitbreiding. Die kompressieverhouding beïnvloed nie die limiet nie.

`decode_with_limit(raw, max_len)` en `Buffer::decode_with_limit(raw, max_len)` pas slegs die huidige oproep aan. Op 64-bis-platforms kan `0..=2^30-1` gespesifiseer word; op 32-bis-platforms is die maksimum `2^27-1`; buite hierdie reikwys word `Error::Len` teruggegee. By kodeer word die verstek-ontkoderingslimiet nie toegepas nie. By die verwerking van groot datasets moet die leeskant ’n voldoende limiet stel of data in p

## Kernontwerp

- Deterministiese little-endian-volgorde: Alle heelgetalle en dryfpuntgetalle word volgens 'n vaste little-endian-volgorde en bitbreedte gekodeer, sodat die resulterende bytestroom onafhanklik is van die platform se bytevolgorde en pointerbreedte.
- Kolombaseerde berging en opsplitsing van bytevlakke: Velde met dieselfde naam word aaneenlopend saamgegroep; heelgetalle (na aftrekking van die raambasiswaarde) en dryfpuntgetalle word volgens hul effektiewe bytevlakke opgesplits om die plaaslike korrelasie met `zlib` en `zstd` te verbeter.
- Aanpasbare kolomkodeer: Bytevlakke kies volgens die waardeverspreiding tussen konstante, bitbreedtepakking, `PFOR`-uitsonderingskorrigering of die oorspronklike kanaal; stringkolomme skakel volgens kardinaliteit tussen konstante, gekategoriseerde woordeboeke en die oorspronklike snykanaal.
- Isolasie van vektorprimitiewe: Argitektuurspesifieke vektorimplementasies word in 'n enkele interne kerntrait saamgetrek; little-endian-argitektuur word na SIMD-paaie toegewys, terwyl ander argitekture en oorblywende lengtes na skalêre implementasies terugval.
- Volledige ont-dekoderingsvalidasie: Valideer volgens deterministiese reëls die raameinde, kanonieke LEB128, biëksie van knooppunt-nie-nul-vlagge, kolomgrense, ongebruikte nul-opvulbitte aan die einde van gekomprimeerde kolomme, opsommingdiskriminatiewaardes en UTF-8-geldigheid.

## Prestasie-evalueringbesonderhede

${ ./bench/detail.md }
