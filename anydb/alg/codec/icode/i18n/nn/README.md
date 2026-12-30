# icode

Eit kolonnært binærserialiseringsbibliotek for Rust og JavaScript.

Rust-sida krev ingen avhengigheit av `serde` og avleider kodings- og dekodingsimplementasjonar via `icode::Encode` og `icode::Decode`; JavaScript-sida leverer koding, dekoding og statisk kodingsgenerering via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), med kompatibelt linjeformat med Rust-sida.

Produktet bruker eit deterministisk liten-endian-kodingsformat; maskiner med ulike arkitekturar og byteordn gjev identiske bytestrøumar.

Med same rammeformat kan gamle og nye strukturar lese kvarandre etter at felt med standardverdiar er tilføygde i slutten av strukturen. Rust gjer det mogleg å låne strengar i inndata med `&str`.

Ved oppgradering frå gammalt rammeformat les ein fyrst ut eksisterande data med den gamle dekoderen og kodar dei på nytt med den nye koderen. Rust- og JavaScript-sida må haldest synkroniserte. Når gamle og nye format eksisterer samstundes, velj dekoder med eit ytre versjonsmerke; formatet kan ikkje avgjerast berre ut frå det siste byte.

## Ytingstest

${ ./bench.md }

## Bruk

### Rust

Komplett, køyrbar kode finst i [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Typer utan `Default`-implementasjon initialiserast via `#[icode(default = ...)]` ved mangelande felt under dekoding.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Behald opphavleg feldordning og typar uendra; legg berre til nye felt i strukturen sin ende.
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

// Kontainernivå `#[icode(default)]` brukar `Default::default()` som standard for felt som ikkje er individuelt spesifiserte.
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
  // 1. Grunnleggjande koding og dekoding for strukturar og enumar; avleie av `icode::Encode` og `icode::Decode`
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

  // 2. Gjenbruk av Buffer for å redusere hauasigneringar mellom kall
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Lån-dekoding utan kopiering av `&'a str`-felt
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Tovegs kompatibilitet ved feldutvikling i strukturen sin ende (inkludert innskjetna strukturar)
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

Gjennomgang av grensesnitt og avlei-eigenskapar:

- `encode` / `decode`: Inngangspunkt for éin gong serialisering og deserialisering.
- `Buffer`: Gjenbruk av interne kolonnehuker og kodarstatus mellom kall; unngår gjenteken minnetilskrivning.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Kodings- og dekodingstrett som støttar avlei-makrogenerering; når standard `derive`-eigenskapen er deaktivert, blir berre kjernegrensesnitt og manuelle implementasjonar kompilerade.
- `#[derive(icode::Encode, icode::Decode)]`: Støttar namngjevne strukturar, tupelstrukturar, einheitsstrukturar og enumar, med støtte for lånlivstidsparametrar.

### JavaScript

JavaScript-sida leverer koding og dekoding via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); fullt døme i [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Bruk kombinatorar direkte for kolonnær koding og dekoding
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

// 2. Tovegs kompatibilitet ved feldutvikling i strukturen sin ende
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparsam array-enum (tomrom indikerer variant utan last)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generer JS-kodings- og -dekodingsmodular for import på baget, basert på numeriske typeskildringar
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

Gjennomgang av JavaScript-modular:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Koding og dekoding er skildre som uavhengige kombinatorar; strukturar, tuple og enum-last kartleggast til posisjonsarrayar, med pakkarbasert treklippsoptimering på baget.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Genererer statiske JS-kodings- og -dekodingsmodular frå numeriske typeskildringar; batch-utskrift via kommandolinje-verktøyet `icode2js`.
- Full typeliste, feilkodar og kodingsgenereringsdokumentasjon finnast i [icode.js-dokumentasjonen](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Strukturell utvikling og kompatibilitet

Strukturar samsvarar felt etter posisjon. Halde rekkjefølgje, type og koding for allereie koda felt uendra, og tilføy felt med standardverdiar i slutten for kryssversjonslesing. Denne regelen gjeld òg for inngrepande strukturar og strukturar i samlingar.

- Når ein ny struktur les gamle data, blir det berre fyllt inn standardverdiar for manglande sluttkolonnar. Ei feil blir returnert dersom ein erklært eksisterande kolonne er avkorta.
- Ei gamal struktur som les nye data sleiper ukjende sluttkolonnar, og ved nykoding blir desse kolonnane forkastade. Når utvidingsfelt skal verne, bør programmet som kjenner heile strukturen skrive dei att.
- Å bytte rekkjefølgje på felt av same type kan stille endre meiningsinnhald. Vanlege tuppelar og variantlast har ingen eigne strukturgrenser; ved behov for utviding kan ein bruke ein strukturpakke. Eit fleirevariantenummer kan lesast i begge retningane mellom gamal og ny versjon når ein variant med struktur er tilføyg i slutten og telinga av nye variantar er null. Utviding av eittvariantenummer til fleirevariantenummer endrar etikettkolonneplasseringa og er ikkje dekt her.
- Hald unikeksam for samlingsnøkklar. Dersom ulike nøklar smeltar saman til same verdi etter lesing, returnerer `BTreeMap` og `BTreeSet` `Error::DuplicateKey`.

Gjennomgang av konfigurasjonseigenskapar:

- `#[icode(default)]` (felt): Merkar nye felt i strukturen sin ende; ved mangel kallast `Default::default()`. Ikkje-skippa felt etter denne eigenskapen må også markerast med `default` eller `skip`.
- `#[icode(default)]` (struktur): Aktiverr `Default::default()` samla for felt i den noverande strukturen som ikkje er individuelt konfigurerte og ikkje er hoppa over; felttypen må implementere `Default`.
- `#[icode(default = uttrykk)]`: spesifiserer initieringsuttrykk for manglande felt, brukbart for typar som ikkje implementerar `Default` eller situasjonar der ein ikkje-null standardverdi er naudsynt. `Self` i uttrykket peikar på den opphavlege strukturen eller enumerasjonen, og `return` gjev berre startverdien for det aktuelle feltet.
- `#[icode(skip)]`: Ignorerer koding og dekoding av dette feltet; ved dekoding fyllast det med `Default::default()`, eller i samanheng med `#[icode(skip, default = uttrykk)]` for å spesifisere startverdi.
- `#[icode(crate = sti)]`: Spesifiserer makroekspansjonsstien når `icode` blir omeksportert via ein vrap-crate.

Når heile eit inngrepa felt manglar, konstruer objektet etter initieringsreglane for det ytre feltet. Med `EndpointV2` i dømet som døme, gjev lesing av ein eksisterande gammal ende utan `port` `8080`. Dersom heile endepunktet manglar og det ytre brukar `#[icode(default)]`, set den avleidda `EndpointV2::default()` porten til `0`.

## Rammeformat

Kvar rotverdi blir koda som ein ramme som lagra i rekkjefølgje: kolonndata, struct-metadata i førehandsrekkefølge, og den totale metadatlengda skrive i omvendt byterekkefølge. Metadata-integer og unntaksreknarar for pakka kolonnar brukar kortaste usignalerte LEB128.

Når det ikkje er nokon strukturknute, skriv ein likevel eitt `0` i rammeslutt. Til døme koder `()` som `[0]` og `7u8` som `[7, 0]`. Sjølv om ein ny variant for fyrste gong innfører ein struktur, held rammeløysinga for eksisterande variantar seg uendra så lenge denne rammen ikkje brukar han.

Ei strukturkolonnegruppe sender ut ein knute berre når elementtelinga er større enn null; tomme samlingar, `Option::None` og nulltelt-enum-variantar skaper ingen last og skriv ingen knute. Knuten skriv fyrst eit kompakt hode `(felttal << 2) | (har_last << 1) | har_avkom)`, deretter skriv han ikkje-null lastbytetall og ikkje-null avkom-metadata-bytetall berre når tilsvarende flagg er 1. Felttal ekskluderer `skip` og inkluderer null-byte-felt; avkomslengd inkluderer ikkje den aktuelle knuten.

Lad talet på skrive felt vere `w`, talet på lesne felt vere `r`, og lengda på det obligatoriske prefixet vere `p`.

- Når `w < p`, nekter dekodinga.
- Ellers les ein dei første `min(w, r)` kolonnane. Kvart inngrepa knute gjev denne regelen uavhengig.
- Når `w <= r`, må lasten og avkom-metadataen i denne knuten bli heilt oppbrukt, og dei attverande `r - w` felta brukar standardverdiar.
- Når `w > r`, sleiper ein ukjende sluttar ved knutegrenser utan å tolke indre innhald i ukjende kolonnar.

Regelen kan verifiserast etter trehøgde. Bladknutar fastset det felles prefixet ved felttal; sjølv om ein kolonne opnar null byte, kan ein avgjerre om ho finst. Etter at ein forelderknute har lese barnknutane sine hode, kuttar han fyrst ut deltraen etter dei to lengdene og dekodar rekursivt i det omskorne. Derfor, uavhengig av kor mange sluttkolonnar ein barnknute fyller eller sleiper, les forelderknuten alltid neste syskjenkolonne frå slutten av deltraen. Kvart vitja knute blir berre lese éin gong, og tida for å sleppe ein ukjend deltre er uavhengig av deltra sin storleik.

Denne tryggleiken krev at inngangsrammen er gyldig og at begge partar er samde om det felles prefixet. Rammen bær ikkje feltnamn eller typar; ho kan ikkje automatisk kjenne att omordning av like breie felt og kan heller ikkje verifisera indre semantikk i ukjende sluttkolonnar.

## Kolonneverifisering

- Kvar inkrement i ein bit-pakta kolonne må tilfredsstille `base + delta <= 255`; ikkje brukte øvste bitar i siste byte må vere null. Dekoderen kan fyrst bevise med bitbreid at heile kolonnen ikkje vil overskride, elles sjekke element for element.
- `PFOR` brukar eit sirkulært vindu. Lat `d = (verdi - base) mod 256`. Når `d < 15`, må halvbyte skrive `d` direkte. Andre verdiar skriv merket `15`, og opphavlege byte lagrast i unntakstabellen i merkerordre. Merk og tabellposter må svare éin til éin.
- Lengdekolonner brukar `255` til å markere lengder lagrade i hjelpekolonner. Først sjekk at kvar hjelpeverdi er minst `255`, deretter sjekk den totale lengderesta.
- Strengordbøker validerer fyrst UTF-8-kodinga for kvar post og deretter sjekkar for duplikat. Kandidatpostar med same hash blir samanlikna byte for byte. Nye nummer startar frå `0` og aukar i rekkefølgje av fyrste framkomst; sedde nummer kan gjenta seg. Ved dekoding sjekkar ein fyrst nummret for kvar linje, deretter summerer ein byte-talet for linja og sjekkar grensa, til slutt stadst at alle postar er brukte.
- Kodarar kan velje kompresjonsmetode basert på uttaking. Dekodarar avgjer gyldigheit berre ut heile data eller beviselege grenser.

## Dekoderingsgrenser

`decode` og `Buffer::decode` set standardvis utvida lengd per kolonne, med standardverdi `DEFAULT_LIMIT` (`2^24`). Samlingar blir rekna ut frå totalt elementtal for alle rader i same kolonne, fastlengde-arrayer frå utvida elementtal, strengar frå totalt utvida UTF-8 bytetall. Komprimeringsgrad påverkar ikkje grensa.

`decode_with_limit(raw, max_len)` og `Buffer::decode_with_limit(raw, max_len)` justerer berre dette auaket. 64-bits plattformer kan spesifisere `0..=2^30-1`, 32-bits plattformer maks `2^27-1`, utanfor omgrep gjev `Error::Len`. Ved koding gjeld ikkje standard dekodegrens. Ved handstering av store datamengder må ein setje nokre grenser på lesesida eller koda i partar. Grensa bind berre kolonnar som faktisk dekodast i rammen. Standardverdiar for manglande felt blir konstruerte av lokal kode; kallande part må skilje og styre overhaldet og minnebruket for heile resultatet.

## Kjarnedesign

- Deterministisk liten endian: Alle heiltal og flyttal kodes i fast liten endian-ordning og bitbreidd-layout; bytestrømmen er uavhengig av plattformens byteordning og peikarar breidde.
- Kolonnær lagring og byteplan-oppspalting: Felt med same namn lagrast samanhengjande; heiltal (etter ramme-base-subtraksjon) og flyttal splittast i effektive byteplan, som aukar lokal korrelasjon for `zlib` og `zstd`.
- Adaptiv kolonekoding: Byteplana vel konstant, bitbreiddspakking, `PFOR`-unntaksbrot eller råkanal basert på verdifordeling; strengkolonnar bytter mellom konstant, bandasert ordbok og rå-skjeringskanal basert på kardinalitet.
- Isolasjon av vektorprimivar: Arkitekturavhengige vektorimplementasjonar samlast i ein internasjonal samla kjernetrett; liten-endian-arkitekturar sendst til SIMD-bane, andre arkitekturar og ende-lengder fell tilbake til skalarimplementasjon.
- Fullstendig dekoderingsverifisering: i følgje deterministiske reglar validerer ein rammeslutt, kanonisk LEB128, bijeksjon for ikkje-null flagg på knutar, kolonnegrenser, ikkje brukte null-padding-bitar i komprimerte kolonnesluttar, enum-diskriminantar og UTF-8-gyldigheit.

## Ytingstest i detalj

${ ./bench/detail.md }
