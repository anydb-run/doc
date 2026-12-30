# icode

Et kolonnebasert binært serialiseringsbibliotek for Rust og JavaScript.

Rust-siden krever ingen avhengighet til `serde`; koding og dekoding implementeres ved å derivere `icode::Encode` og `icode::Decode`. JavaScript-siden får koding, dekoding og statisk kodegenerering fra [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), og er kompatibel med Rust-sidens wire-format.

Produktet bruker et deterministisk little-endian-kodingsformat, slik at maskiner med ulik arkitektur og byteordning produserer identiske bytestrømmer.

Med samme rammeformat kan gamle og nye strukturer lese hverandre etter at felter med standardverdier er lagt til i enden av strukturen. Rust støtter låning av strenger i inndataen med `&str`.

Når du oppgraderer fra et gammelt rammeformat, les først eksisterende data med den gamle dekoderen og koder deretter på nytt med den nye koderen. Oppdater både Rust- og JavaScript-siden synkront. Når gamle og nye formater koeksisterer, bruk en ekstern versjonsidentifikator for å velge dekoderen; du må ikke bestemme formatet kun på grunnlag av det siste byte.

## Ytelsesmålinger

${ ./bench.md }

## Bruk

### Rust

Se [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) for fullt fungerende kode.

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

// For typer som ikke implementerer Default, brukes `#[icode(default = ...)]` til å initialisere manglende verdier under dekoding.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Behold den opprinnelige rekkefølgen og typene til feltene, og legg bare til nye felt i slutten av structen.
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

// `#[icode(default)]` på container-nivå gjør at felt som ikke er spesifisert separat, standardmessig bruker `Default::default()`.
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
  // 1. Grunnleggende koding og dekoding av structs og enum, med derivasjon av `icode::Encode` og `icode::Decode`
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

  // 2. Gjenbruk av Buffer for å redusere heap-allokeringer mellom anrop
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nullkopieringslån for å dekode `&'a str`-felt
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Toveiskompatibel feltutvikling i slutten av structs (inkludert nestede structs)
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

Beskrivelse av grensesnitt og derivasjonsegenskaper:

- `encode` / `decode`: Inngangspunkter for én serialisering og deserialisering.
- `Buffer`: Gjenbruker interne kolonnebuffere og koder tilstand mellom anrop for å unngå gjentatte minneallokeringer.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Støtter trait-interfaces for koding og dekoding som genereres av derivasjonsmakroer. Når standard-`derive`-egenskapen er deaktivert, kompileres bare kjerne-grensesnittene og manuelle implementasjoner.
- `#[derive(icode::Encode, icode::Decode)]`: Støtter navngitte structs, tuple-structs, unit-structs og enum, samt livsløpsparametere for lån.

### JavaScript

JavaScript-siden får koding og dekoding fra [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode). Fullstendig eksempel finnes i [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Bruk kombinatorer direkte for kolonnebasert koding og dekoding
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

// 2. Toveiskompatibel feltutvikling i slutten av structs
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparsomme arrays for enum (hull representerer varianter uten nyttelast)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generer JS-moduler for koding og dekoding som importeres ved behov, basert på numeriske beskrivelser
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

Beskrivelse av JavaScript-modulene:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Koding og dekoding er skilt ut som uavhengige kombinatorer. Structs, tupler og enum-nyttelaster mappes alle til posisjonsbaserte arrays, og pakkerne utfører behovsstyrt tree-shaking.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Genererer statiske JS-moduler for koding og dekoding ut fra beskrivelser av numeriske typer, og skriver dem ut i batcher ved hjelp av kommandolinjeverktøyet `icode2js`.
- Fullstendig typeoversikt, feilkoder og dokumentasjon om kodegenerering finnes i [icode.js-dokumentasjonen](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Strukturutvikling og kompatibilitet

Strukturer samsvarer med felter etter posisjon. Hold rekkefølgen, typen og kodingen av allerede kodete felter uendret, og legg til felter med standardverdier i enden for kryssversjonslesing. Denne regelen gjelder også for innlagte strukturer og strukturer i samlinger.

- Når en ny struktur leser gamle data, fylles det bare standardverdier for manglende slutt-kolonner. Hvis en deklarert kolonne er kuttet, returneres en feil.
- Når en gammel struktur leser nye data, hoppes ukjente slutt-kolonner over, og disse kolonnene forkastes ved nykoding. Når utvidelsefelt skal beholdes, bør et program som forstår hele strukturen skrive dem tilbake.
- Å bytte rekkefølgen på felter av samme type kan stille endre betydningen. Vanlige tupler og enum-innhold har ingen uavhengige strukturgrenser; ved behov for utvidelse kan man pakke med en struktur. For multi-variant enums: når en variant som inneholder en struktur legges til i enden og tellingen for den nye varianten er null, er det mulig å lese i to retninger mellom gamle og nye versjoner; å utvide en enkelt-variant enum til en multi-variant enum endrer merkekolonnens layout, og dekkes ikke her.
- Oppretthold unikaliteten av samlingstaster. Hvis forskjellige taster slås sammen til samme verdi etter lesing, returnerer `BTreeMap` og `BTreeSet` `Error::DuplicateKey`.

Beskrivelse av konfigurasjonsegenskaper:

- `#[icode(default)]` (felt): Markerer et nytt felt i slutten av en struct. Når verdien mangler, kalles `Default::default()`. Felt som kommer etter denne egenskapen og ikke skal hoppes over, må også markeres med `default` eller `skip`.
- `#[icode(default)]` (struct): Aktiverer `Default::default()` for alle felt i den aktuelle structen som ikke er konfigurert separat og ikke skal hoppes over. Felttypene må implementere `Default`.
- `#[icode(default = uttrykk)]`: spesifiserer et inicialiseringsuttrykk for manglende felter, gjeldende for typer som ikke har implementert `Default` eller tilfeller der standardverdien skal være noe annet enn null. `Self` i uttrykket peker på den opprinnelige strukturen eller enum-en, og `return` returnerer bare startverdien for det aktuelle feltet.
- `#[icode(skip)]`: Ignorerer koding og dekoding av feltet. Under dekoding fylles verdien med `Default::default()`, eller en spesifisert initialverdi ved bruk av `#[icode(skip, default = uttrykk)]`.
- `#[icode(crate = sti)]`: Angir sti for makroekspansjon når `icode` eksporteres på nytt gjennom en innpakket crate.

Når hele det innlagte feltet mangler, konstrueres objektet etter initialiseringsreglene for det ytre feltet. Med `EndpointV2` i eksemplet som eksempel, gir lesing av et eksisterende gammelt endepunkt som mangler `port` `8080`. Hvis hele endepunktet mangler og det ytre bruker `#[icode(default)]`, vil den avledede `EndpointV2::default()` sette porten til `0`.

## Rammeformat

Hver rotverdi kodes som en ramme, som inneholder kolonnedata, strukturmatafor i for-rekkefølge, og total metadatalengde skrevet i omvendt byteordning. Metadatalengder og pakket kolonne-unntakstall bruker alle korteste upresignede LEB128.

Når det ikke finnes strukturlnoder, skrives fortsatt en `0` i enden av rammen. For eksempel kodes `()` som `[0]`, og `7u8` kodes som `[7, 0]`. Selv om en ny tilføyd enum-variant for første gang introduserer en struktur, så lenge denne rammen ikke bruker den, forblir rammens layout for eksisterende varianter uendret.

Strukturens kolonnegrupper sender bare noder når elementtallet er større enn null; tomme samlinger, `Option::None` og enum-varianter med null tell produserer ingen last og skriver ingen noder. Node skriver først en kompakt header `(felt_antall << 2) | (har_last << 1) | har_barn`, og deretter skriver den ikke-null byteantall for last og ikke-null byteantall for etterkommer-metadata kun når tilsvarende flagg er 1. Feltantallet ekskluderer `skip` og inkluderer null-byte-felter; etterkommerlengden inkluderer ikke den aktuelle noden.

La antallet skrevne felter være `w`, antallet leste felter være `r`, og lengden på det obligatoriske prefikset være `p`.

- Hvis `w < p`, forkastes dekodingen.
- Ellers leses de første `min(w, r)` kolonnene. Hver innlagt node appliserer denne regelen uavhengig.
- Når `w <= r`, må lasten og etterkommer-metadata innenfor denne noden nøyaktig oppbrukes, og de gjenstående `r - w` feltene bruker standardverdier.
- Når `w > r`, hoppes ukjente slutt over i henhold til nodens grenser uten å analysere det indre innholdet av ukjente kolonner.

Denne regelen kan verifiseres ved trærnøyde. Bladknuter bestemmer det felles prefikset etter feltantall, og selv hvis en kolonne okkuperer null byte, kan dens tilstedeværelse fastslås. Etter at en foreldrenode leser barne-nodens header, kuttet den ut undertrøet etter de to lengdene, deretter dekodes rekursivt i skivet. Uansett hvor mange slutt-kolonner barnenoden fyller opp eller hopper over, leser foreldrenoden den neste søskenkolonne fra slutten av undertrøet. Hver besøkt node leses bare én gang; tid for å hoppe over et ukjent undertrøe er uavhengig av undertrøets størrelse.

Denne garantien krever at inntaksrammen er gyldig og at begge parter er enige om det felles prefikset. Rammen bærer ikke feltnavn og typer, så den kan ikke automatisk gjenkjenne omordning av like brede felter, og den kan ikke verifisere den indre semantikken for ukjente slutt-kolonner.

## Kolonnevalidering

- Hver delta i en bit-pakket kolonne må oppfylle `base + delta <= 255`, og ubrukte øvre biter i det siste byte må være null. Dekoderen kan først bevisse at hele kolonnen ikke vil få overflow basert på bitbredde, ellers kontrolleres det punkt for punkt.
- `PFOR` bruker et sirkulært vindu. La `d = (value - base) mod 256`. Når `d < 15`, må nibble skrive `d` direkte. Andre verdier skriver markøren `15`, og originale bytes lagres i escape-tabellen i markørrekkefølge. Markører og tabellposter må stemme é til é.
- Lengdekolonner bruker `255` som markør for lengder lagret i hjelpekolonner. Først kontrolleres at hver hjelpeverdi er minst `255`, deretter kontrolleres øvre grense for total lengde.
- Strengdiktarionerer først UTF-8-kodingen for hver post, deretter sjekkes for duplisater. Kandidatposter med samme hash sammenlignes byte for byte. Ny nummerering starter fra `0` og økes i forekomstrekkefølge; allerede sete nummer kan gjentas. Ved dekoding kontrolleres først nummer rad for rad, deretter oppsamles byteantallet for raden og øvre grense sjekkes, til slutt bekreftes at alle poster har blitt brukt.
- Koderen kan velge komprimeringsmetode basert på uttak. Dekoderen fastslår gyldighet basert kun på komplette data eller bevisbare grenser.

## Dekodingsgrenser

`decode` og `Buffer::decode` begrenser utvidelselengde per kolonne som standard, med standardverdi `DEFAULT_LIMIT` (`2^24`). Samlinger beregnes etter total elementtelling over alle rader i samme kolonne; arrayer med fast lengde beregnes etter utvidet elementtelling; strenger beregnes etter total utvidet UTF-8 byteantall. Komprimeringsgrad påvirker ikke grensen.

`decode_with_limit(raw, max_len)` og `Buffer::decode_with_limit(raw, max_len)` justerer kun dette oppropet. 64-bit plattformer kan spesifisere `0..=2^30-1`, 32-bit plattformer maks `2^27-1`, utenfor intervallet returneres `Error::Len`. Koding bruker ikke standard dekodegrense. Ved å behandle store partier må tilstrekkelige grenser settes på lesesiden eller koding gjøres i partier. Grensen begrenser bare kolonner som faktisk dekodes i rammen. Standardverdier for manglende felter konstrueres av lokal kode; kalleren må separat kontrollere deres overhead og total minnebruk for resultatene.

## Kjerndesign

- Deterministisk little-endian: Alle heltall og flyttall kodes med fast little-endian-ordning og bitbredde, slik at bytestrømmen er uavhengig av plattformens byteordning og peikerbredde.
- Kolonnebasert lagring og oppdeling av byteplan: Felt med samme navn lagres kontinuerlig samlet. Heltall (etter subtraksjon av rammens referanseverdi) og flyttall deles opp i effektive byteplan for å forbedre den lokale korrelasjonen med hensyn til `zlib` og `zstd`.
- Adaptiv kolonnekoding: Byteplan velger automatisk mellom konstanter, pakking med variabel bitbredde, `PFOR`-feilpatcher eller rå kanaler basert på verdifordelingen. Strengkolonner velger mellom konstanter, oppdelte ordbøker og råsnutter basert på kardinaliteten.
- Isolasjon av vektorprimitiver: Arkitekturspesifikke vektorimplementasjoner samles i en enhetlig intern kjerne-trait. Little-endian-arkitekturer sendes til SIMD-stier, mens øvrige arkitekturer og restlengder faller tilbake på skalarimplementasjoner.
- Kompletthetskontroll for dekoding: verifiser rammens sluttdel, kanonisk LEB128, node ikke-null flagg-bijeksjon, kolonnegrenser, ubrukte utfyllingsbiter i enden av komprimerte kolonner, enum-diskriminanter og UTF-8-gyldighet.

## Detaljer om ytelsesmålinger

${ ./bench/detail.md }
