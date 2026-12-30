# icode

Een kolomgebaseerde binaire serialisatiebibliotheek voor Rust en JavaScript.

De Rust-kant vereist geen `serde`-afhankelijkheid; codering en decodering worden gerealiseerd door `icode::Encode` en `icode::Decode` af te leiden. De JavaScript-kant biedt codering, decodering en statische codegeneratie via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), en is interoperabel met de Rust-kant wat betreft het draadformaat.

Het product gebruikt een deterministisch little-endian coderingsformaat, waardoor machines met verschillende architecturen en bytevolgordes een identieke byteflow produceren.

Binnen hetzelfde frameformaat kunnen nieuwe en oude structuren elkaar lezen nadat velden met standaardwaarden aan het einde van de structuur zijn toegevoegd. Rust ondersteunt het lenen van strings uit de invoer met `&str`.

Bij een upgrade van het oude frameformaat lees je eerst de bestaande gegevens met de oude decoder en codeert de nieuwe encoder ze opnieuw. Werk de Rust- en de JavaScriptkant gelijktijdig bij. Wanneer beide formaten coëxisteren, kies de decoder met een externe versie-indicator; het formaat uitsluitend op basis van de laatste byte bepalen is onvoldoende.

## Prestatietests

${ ./bench.md }

## Gebruik

### Rust

De volledige, uitvoerbare code is te vinden in [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Voor typen die Default niet implementeren, wordt bij ontbrekende data tijdens het decoderen geïnitialiseerd via `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Behoud de oorspronkelijke veldvolgorde en -typen ongewijzigd; voeg nieuwe velden alleen toe aan het einde van de structuur.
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

// Container-niveau `#[icode(default)]` gebruikt standaard Default::default() voor velden die niet afzonderlijk zijn gespecificeerd.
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
  // 1. Basis-codering en -decodering voor structuren en enumeraties, door `icode::Encode` en `icode::Decode` af te leiden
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

  // 2. Buffer hergebruiken om heap-allocaties tussen aanroepen te verminderen
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-copy lenen en decoderen van `&'a str`-velden
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Bidirectionele compatibiliteit voor evolutie van velden aan het einde van structuren (inclusief geneste structuren)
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

Uitleg over interfaces en afgeleide eigenschappen:

- `encode` / `decode`: entreepunten voor eenmalige serialisatie en deserialisatie.
- `Buffer`: hergebruik interne kolombuffers en encoderstatus over meerdere aanroepen, om herhaalde geheugenallocaties te voorkomen.
- `Encode` / `Decode<'a>` / `DecodeOwned`: coderings- en decoderingstraiten ondersteund door afgeleide macros; wanneer de `derive`-functie is uitgeschakeld, worden alleen de kerninterfaces en handmatige implementaties gecompileerd.
- `#[derive(icode::Encode, icode::Decode)]`: ondersteunt benoemde structuren, tupelstructuren, unitstructuren en enumeraties, inclusief lenende levensduurparameters.

### JavaScript

De JavaScript-kant biedt codering en decodering via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); een volledig voorbeeld zie [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Gebruik direct combinatoren voor kolomgebaseerde codering en decodering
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

// 2. Bidirectionele compatibiliteit voor evolutie van velden aan het einde van structuren
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumeratie met sparse arrays (gaten vertegenwoordigen varianten zonder payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Genereren van JS-coderings- en -decoderingsmodules op basis van numerieke beschrijvingen, on-demand te importeren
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

Uitleg over JavaScript-modules:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: codering en decodering zijn gescheiden in onafhankelijke combinatoren; structuren, tupels en enumeratiepayloads worden allemaal gemapt naar positie-arrays, in combinatie met packers voor on-demand tree-shaking.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: genereren statische JS-coderings- en -decoderingsmodules op basis van numerieke typebeschrijvingen, batchgewijs uitgevoerd via de command-line tool `icode2js`.
- Een volledige lijst van typen, foutcodes en uitleg over codegeneratie zie de [icode.js-documentatie](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Structuurevolutie en compatibiliteit

Structuren matchen velden op positie. Houd de volgorde, typen en coderingswijze van de reeds gecodeerde velden ongewijzigd; voeg velden met standaardwaarden toe aan het einde om over versies heen te kunnen lezen. Deze regel geldt eveneens voor geneste structuren en structuren in collecties.

- Wanneer een nieuwe structuur oude gegevens leest, worden alleen ontbrekende staartkolommen opgevuld met standaardwaarden. Een kolom waarvan de aanwezigheid is verklaard maar die is afgekapt, levert een fout op.
- Een oude structuur die nieuwe gegevens leest, slaat onbekende staartkolommen over en gooit ze weg bij opnieuw coderen. Wanneer uitgebreide velden behouden moeten worden, moet een programma dat de volledige structuur kent ze terugschrijven.
- Het verwisselen van de volgorde van velden van hetzelfde type kan de betekenis stilzwijgend wijzigen. Gewone tupels en enum-belastingen kennen geen afzonderlijke structuurgrenzen; bij uitbreiding kun je een structuromhulling gebruiken. Een enum met meerdere varianten kan bidirectioneel gelezen worden door een variant met structuur aan het einde toe te voegen, mits de telling van de nieuwe variant nul is; het uitbreiden van een enum met één variant naar een enum met meerdere varianten wijzigt de indeling van de labelkolom en valt hierbuiten.
- Houd de uniciteit van collectiesleutels in stand. Wanneer verschillende sleutels na het lezen samenvoegen tot dezelfde waarde, retourneren `BTreeMap` en `BTreeSet` `Error::DuplicateKey`.

Uitleg over configuratie-attributen:

- `#[icode(default)]` (veld): markeert een nieuw toegevoegd veld aan het einde van een structuur; bij ontbreken wordt `Default::default()` aangeroepen. Velden na dit attribuut die niet worden overgeslagen, moeten eveneens `default` of `skip` markeren.
- `#[icode(default)]` (structuur): schakelt voor alle velden in de huidige structuur die niet afzonderlijk zijn geconfigureerd en niet worden overgeslagen, uniform `Default::default()` in. Het veldtype moet `Default` implementeren.
- `#[icode(default = expressie)]`: specificeer een initialisatie-expressie voor ontbrekende velden, van toepassing op typen die `Default` niet implementeren of scenario's waar een niet-nulstandaardwaarde nodig is. `Self` in de expressie wijst naar de oorspronkelijke structuur of enum; `return` geeft alleen de initiële waarde van dat veld terug.
- `#[icode(skip)]`: negeert de codering en decodering van dit veld; bij het decoderen wordt het gevuld met `Default::default()`, of in combinatie met `#[icode(skip, default = expressie)]` wordt een initiële waarde gespecificeerd.
- `#[icode(crate = pad)]`: specificeert het macro-expansiepad wanneer `icode` via een wrapper-crate wordt heruitgegeven.

Wanneer een geheel genest veld ontbreekt, wordt het object opgebouwd volgens de initialisatieregels van het buitenste veld. In het voorbeeld `EndpointV2` ontbreekt `port` bij het lezen van een bestaand oud eindpunt en wordt `8080` verkregen. Als het gehele eindpunt ontbreekt en de buitenlaag `#[icode(default)]` gebruikt, stelt de gegenereerde `EndpointV2::default()` de poort in op `0`.

## Frameformaat

Elke wortelwaarde wordt gecodeerd als een frame en bevat achtereenvolgens kolomgegevens, structuormetadata in voorwaartse volgorde en de totale metadatalengte, weggeschreven in omgekeerde bytevolgorde. Meta-gegevens-integers en het aantal uitzonderingen in gebundelde kolommen gebruiken allemaal de kortste ongetekende LEB128.

Wanneer er geen structuurnodes zijn, wordt aan het frame-einde nog steeds een `0` geschreven. Bijvoorbeeld: `()` wordt gecodeerd als `[0]`, `7u8` als `[7, 0]`. Zelfs wanneer een nieuw enum-variant een structuur voor het eerst introduceert, blijft de frame-indeling van bestaande varianten ongewijzigd, mits dit frame die structuur niet gebruikt.

Structuurkolumnegroepen emittenu nodes alleen wanneer het elementenaantal groter is dan nul; lege collecties, `Option::None` en enum-varianten met nul telling produceren geen belasting en schrijven geen node. Een node schrijft eerst een compacte kop `(veldenaantal << 2) | (belasting aanwezig << 1) | nakomelingen aanwezig`, daarna alleen wanneer het desbetreffende vlagje op 1 staat, de niet-nul belastingbytes en de niet-nul nakomelingenmetadatabytes. Het veldenaantal sluit `skip` uit en omvat velden van nul bytes; de nakomelingenlengte omvat de huidige node niet.

Stel het aantal geschreven velden op `w`, het aantal gelezen velden op `r` en de lengte van het verplichte prefix op `p`.

- Wanneer `w < p`, wordt het decoderen geweigerd.
- Lees anders de eerste `min(w, r)` kolommen. Elke geneste node past deze regel onafhankelijk toe.
- Wanneer `w <= r`, moeten de belasting en nakomelingenmetadata binnen deze node exact opgebruikt zijn; de resterende `r - w` velden gebruiken standaardwaarden.
- Wanneer `w > r`, sla onbekende staartkolommen over op nodegrenzen zonder de interne inhoud van onbekende kolommen te parseren.

Deze regel kan per boomhoogte geverifieerd worden. Bladnogen bepalen het gemeenschappelijke prefix op basis van het veldenaantal; zelfs wanneer kolommen nul bytes innemen, kan vastgesteld worden of ze aanwezig zijn. Nadat een oudernode de kop van een kindnode heeft gelezen, snijdt deze eerst de subboom af op basis van de twee lengtes en decodeert daarna recursief binnen de slice. Of een kindnode nu staartkolommen aanvult of over slaat, de oudernode leest de volgende broerkolom vanaf het einde van de subboom. Elke bezochte node wordt slechts één keer gelezen; de tijd om onbekende subbomen over te slaan is onafhankelijk van de subboomgrootte.

Deze garantie vereist dat het invoerframe geldig is en dat beide partijen het gemeenschappelijke prefix overeenkomen. Frames dragen geen veldnamen of typen; de herordenen van velden van gelijke breedte kan niet automatisch worden herkend, noch kan de interne semantiek van onbekende staartkolommen worden geverifieerd.

## Kolomvalidatie

- Elke delta in een bitgepakte kolom moet voldoen aan `base + delta <= 255`; de ongebruikte hoge bits in de laatste byte moeten nul zijn. Een decoder kan eerst de bitbreedte gebruiken om te bewijzen dat de hele kolom niet overloopt, anders per item controleren.
- `PFOR` gebruikt een ringvenster. Stel `d = (value - base) mod 256`. Wanneer `d < 15`, moet de halfbyte `d` direct schrijven. Overige waarden schrijven het markering `15`; de oorspronkelijke bytes worden in markeringvolgorde in de escapetafel opgeslagen. Markeringen en tabelitems moeten één-op-één corresponderen.
- Lengtekolommen markeren de in een bijstekolom opgeslagen lengte met `255`. Controleer eerst dat elke bijstewaarde minstens `255` bedraagt, daarna het totale lengtelimiet.
- Een stringdictionary valideert eerst de UTF-8-codering van elk item en controleert daarna op duplicaten. Kandidaatitems met gelijke hash worden byte-voor-byte vergeleken. Nieuwe nummers beginnen bij `0` en lopen in volgorde van eerste voorkomst op; reeds geziene nummers mogen herhaald worden. Bij het decoderen controleert elke rij eerst het nummer, daarna worden de bytes van die rij opgeteld en de limiet gecontroleerd, en ten slotte wordt bevestigd dat alle items zijn gebruikt.
- Een encoder kan op basis van steekproeven de compressiemethode kiezen. Een decoder bepaalt de geldigheid uitsluitend op basis van volledige gegevens of bewijsbare grenzen.

## Decodelimiet

`decode` en `Buffer::decode` beperken standaard de uitgerolde lengte per kolom, met een standaardwaarde van `DEFAULT_LIMIT` (`2^24`). Collecties worden berekend op het totale elementenaantal over alle rijen in dezelfde kolom; vaste-arrays op het aantal uitgerolde elementen; strings op het totale aantal uitgerolde UTF-8 bytes. Compressieverhouding beïnvloedt het limiet niet.

`decode_with_limit(raw, max_len)` en `Buffer::decode_with_limit(raw, max_len)` passen alleen deze aanroep aan. Op 64-bits platforms kan `0..=2^30-1` worden gespecificeerd; op 32-bits platforms is het maximum `2^27-1`; buiten bereik retourneert `Error::Len`. Bij encodage wordt de standaard decodelimiet niet toegepast. Bij het verwerken van grote datahoeveelheden moet aan de leeszijde een voldoende limiet worden ingesteld of in batches worden gecodeerd. Het limiet beperkt alleen de in het frame daadwerkelijk gedecodeerde kolommen. Standaardwaarden voor ontbrekende velden worden door lokale code opgebouwd; de aanroeper moet de overhead en de totale geheugeis van het resultaat apart controleren.

## Kernontwerp

- Deterministische little-endian volgorde: alle gehele getallen en drijvende-kommagetallen worden gecodeerd volgens een vaste little-endian volgorde en bitbreedte, waardoor de geproduceerde byteflow onafhankelijk is van de bytevolgorde en pointerbreedte van het platform.
- Kolomgebaseerde opslag en bytevlak-splitsing: velden met dezelfde naam worden continu geclusterd opgeslagen; gehele getallen (na frame-referentievermindering) en drijvende-kommagetallen worden opgesplitst in effectieve bytevlakken, wat de lokale correlatie voor `zlib` en `zstd` verbetert.
- Adaptieve kolomcodering: bytevlakken kiezen op basis van de waardeverdeling tussen constanten, bitbreedte-packaging, `PFOR`-uitzonderingspatches of het ruwe kanaal; stringkolommen schakelen op basis van kardinaliteit tussen constanten, ingedeelde woordenboeken en ruwe slice-kanalen.
- Isolatie van vectorprimitieven: architectuurspecifieke vectorimplementaties zijn geconsolideerd in een interne, uniforme kern-trait; little-endian architecturen worden toegewezen aan SIMD-paden, terwijl andere architecturen en restlengtes terugvallen op scalaire implementaties.
- Volledige decodagevalidatie: validatie volgens deterministische regels van het frame-einde, canonieke LEB128, bijectie van niet-nul vlaggen van nodes, kolommen, ongebruikte nul-gevulde bits aan het eind van gecomprimeerde kolommen, enum-discriminanties en UTF-8-geldigheid.

## Details van de prestatietests

${ ./bench/detail.md }
