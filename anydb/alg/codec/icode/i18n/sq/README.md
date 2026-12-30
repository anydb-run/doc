# icode

Bibliotekë serializimi binar kolonar, e orientuar për Rust dhe JavaScript.

Anija Rust nuk kërkon varësi ndaj `serde`; kodimi dhe dekodimi derivohen përmes `icode::Encode` dhe `icode::Decode`. Anija JavaScript ofron kodim/dekodim dhe gjenerim statik të kodit përmes [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), me format të linjës të përshtatshëm me anijen Rust.

Prodhimi përdor format kodimi deterministik me rend të vogël-parë; makinat me arkitektura dhe rend byte-sh të ndryshëm prodhojnë të njëjtin tërang byte-sh.

Në të njëjtën formë kornize, pasi të shtohen fusha me vlera paracaktuar në fund të strukturës, strukturat e vjetra dhe të reja mund t'i lexojnë njëra tjetrën. Rusti mbështet huazimin e vargjeve nga hyrja me `&str`.

Kur kalohet nga një formë kornize e vjetër, fillëso me dekoderin e vjetër për të lexuar të dhënat ekzistuese, pastaj rikodifikoj me koduesin e ri. Përditëso sinkronisht në të dy anët: Rust dhe JavaScript. Kur formatet e vjetra dhe të reja koekzistojnë, përdor një shenjë versioni të jashtëm për të zgjedhur dekoderin; nuk mjafton vetëm biletin e fundit për të përcaktuar formatin.

## Vlerësimi i performancës

${ ./bench.md }

## Përdorimi

### Rust

Kodi i plotë dhe i ekzekutueshëm mund të gjendet në [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Llojet që nuk zbatojnë `Default`, kur mungon dekodimi, inicializohen përmes `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Ruaj rendin dhe llojet e fushave origjinale të paprekura; shto fusha të reja vetëm në fund të strukturës.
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

// `#[icode(default)]` në nivel konteneri përdor `Default::default()` si vlerë parazgjedhjeje për fushat që nuk janë specifikuar veçanërisht.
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
  // 1. Kodim/dekodim bazë për struktura dhe enum, derivim i `icode::Encode` dhe `icode::Decode`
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

  // 2. Ripërdorimi i Buffer, redukton shpërndarjen në heap midis thirrjeve
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Dekodim me thirrje zero-copy për fushat `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evolucioni i fushave të fundit të strukturës me pajtueshmëri dy-drejtimore (përfshirë strukturat e butuara)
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

Shpjegimi i interfaseve dhe veçorive të derivuara:

- `encode` / `decode`: Hyrja e serilizimit dhe deserilizimit për një vetëm operacion.
- `Buffer`: Ripërdorimi i buferit të brendshëm të kolonave dhe gjendjes së koduesit midis seancave, shmang shpërndarjen e përsëritur të memorjes.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Trait-et e kodimit/dekodimit që mbështesin makrot e derivuara; kur veçoria e parazgjedhjes `derive` çaktivizohet, kompilohet vetëm interfaqi i bërthamës dhe implementimi manual.
- `#[derive(icode::Encode, icode::Decode)]`: Mbështek struktura me emër, struktura tuple, struktura unit dhe enum, si dhe parametra jetëvaje me thirrje.

### JavaScript

Anija JavaScript ofron kodim/dekodim përmes [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); shembulli i plotë gjendet në [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Përdorim i drejtpërdrejtë i kombinatorëve për kodim/dekodim kolonash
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

// 2. Evolucioni i fushave të fundit të strukturës me pajtueshmëri dy-drejtimore
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum me array sparsë (boshtinat nënkësojnë variante pa barrë)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Gjenerimi i moduleve JS të kodimit/dekodimit, të importuara sipas kërkesës, bazuar në përshkrime numerike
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

Shpjegimi i moduleve JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kodimi dhe dekodimi të ndarë si kombinatorë të pavarur; struktura, tuple dhe barrët e enum-ve maphen në array-e pozicionale, në bashkëpunim me optimizimin tree-shaking sipas kërkesës së packer-it.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Gjenerimi i moduleve statikë JS të kodimit/dekodimit bazuar në përshkrime numerike llojesh, me dalje në grup përmes komandes `icode2js`.
- Lista e plotë e llojeve, kodet e gabimeve dhe shpjegimet e gjenerimit të kodit gjenden në [dokumentacioni i icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolucioni i strukturës dhe pajtueshmëria

Strukturat përputhin fushat sipas vendit. Duke ruajtur pa ndryshuar rendin, tipin dhe mënyrën e kodimit të fushave të koduara më parë, mjafton të shtosh fusha me vlera paracaktuar në fund për lexim mes versioneve. Ky rregull vlen poashtu për strukturat e fshehuara dhe strukturat brenda koleksioneve.

- Kur një strukturë e re lexon të dhëna të vjetra, plotëson vetëm me vlera paracaktuar kolonat e mbrapshta që mungojnë. Nëse një kolonë e shpallur ekzistuese është praruar, kthehet gabim.
- Një strukturë e vjetër që lexon të dhëna të reja anason kolonat e mbrapshta të panjohura, dhe gjatë rikodifikimit i hedhin këto kolona. Kur duhen ruajtur fushat zgjeruese, programi që njeh strukturën e plotë duhet t'i shkruajë përsëri ato.
- Ndryshimi i rendit të fushave me të njëjtë tip mund të ndryshojë kuptimin në heshtje. Tuplat e zakonshme dhe ngarkesat e numerimeve nuk kanë kufij strukturash të pavarur; kur kërkohet zgjerim, mund të përdoret mbështjellje me strukturë. Kur një numerim me shumë variante shton në fund një variant që përmban strukturë dhe numri i variantit të ri është zero, versionet e vjetra dhe të reja mund të lexojnë njëri tjetrin; zgjerimi i një numerimi me variant të vetëm në një me shumë variante ndryshon renditjen e kolonës së etiketës dhe nuk përfshihet këtu.
- Ruaj unicitetin e çelësve të koleksionit. Nëse pas leximit çelësë të ndryshëm bashkohen në të njëjtën vlerë, `BTreeMap` dhe `BTreeSet` kthejnë `Error::DuplicateKey`.

Shpjegimi i vetive të konfigurimit:

- `#[icode(default)]` (fushë): Shënon fushat e reja të fundit të strukturës; kur mungojnë, thërrret `Default::default()`. Fushat jo-skip pas kësaj vetie gjithashtu duhet të shënohen me `default` ose `skip`.
- `#[icode(default)]` (strukturë): Aktivizon `Default::default()` në mënyrë të përgjithshme për fushat e strukturës aktuale që nuk janë konfiguruar veçanërisht dhe nuk janë skip; lloji i fushës duhet të zbatojë `Default`.
- `#[icode(default = shprehje)]`: Përcakton shprehje nismuese për fushat që mungojnë, e përshtatshme për tipet që nuk implementojnë `Default` ose për skenat ku kërkohet vlerë paracaktuar jo-zero. `Self` brenda shprehjes tregon strukturën ose numerimin origjinal; `return` kthen vetëm vlerën fillestare të atij fushë.
- `#[icode(skip)]`: Ignoron kodimin dhe dekodimin e kësaj fushë; gjatë dekodimit plotësohet me `Default::default()`, ose kombinuar me `#[icode(skip, default = shprehje)]` për të specifikuar vlerë fillestare.
- `#[icode(crate = rrugë)]`: Specifikon rrugën e zgjerimit të makros kur `icode` re-eksportohet përmes një crate mbështetëse.

Kur i mungon një fushë e fshehur e plotë, objekti ndërtet sipas rregullave të nismës së fushës së jashtme. Për shembull, me `EndpointV2` nga shembullin, leximi i një piku të vjetër ekzistues pa `port` jep `8080`. Nëse i mungon pika e plotë dhe jashtë përdoret `#[icode(default)]`, `EndpointV2::default()` i përshpallur e vendos portin në `0`.

## Forma e kornizës

Çdo vlerë rrëzhi kodohet si një kornizë, që ruajt në rradhë të dhënat e kolonave, metadhenat e strukturave në rend paracaktimi, dhe gjatësinë totale të metadhënave të shkruarë në rend të anasjellur të bajteve. Numrat e metadhënave dhe numërimet e anomalive të kolonave të mbivendosura përdorin LEB128 pa shenjë më të shkurtër.

Kur nuk ka nyje strukturash, në fund të kornizës shkruhet prapë një `0`. P.sh. `()` kodohet si `[0]`, `7u8` kodohet si `[7, 0]`. Edhe nëse një variant i ri i numerimit i sjell strukturën për herë të parë, aq sa kjo kornizë nuk e përdor atë, renditja e kornizës për variantet ekzistuese mbetet e pandryshuar.

Gruppet e kolonave të strukturave emetojnë nyje vetëm kur numri i elementeve është më i madh se zero; koleksionet bosh, `Option::None` dhe variantet e numerimeve me numër zero nuk prodhon ngarkesë dhe nuk shkruajnë nyje. Një nyje shkruan fillësisht një krye kompakt `(numri_i_fushave << 2) | (ka_ngarkesë << 1) | ka_pasardhës`, pastaj shkruan numrin e bajteve të ngarkesës jo-zero dhe numrin e bajteve të metadhënave pasardhëse jo-zero vetëm kur shenja përkatëse është 1. Numri i fushave përjashton `skip` dhe përfshin fushat me bajt zero; gjatësia e pasardhësve nuk përfshin nyjen e rëndë.

Le të jetë numri i fushave të shkruara `w`, numri i fushave të lexuara `r` dhe gjatësia e parapartës së detyrueshme `p`.

- Kur `w < p`, dekodimi refuzohet.
- Ndryshe, lexohen `min(w, r)` kolonat e para. Çdo nyje e fshehur zbaton këtë rregull në mënyrë të pavarur.
- Kur `w <= r`, ngarkesa dhe metadhenat pasardhëse brenda kësaj nyje duhet të përdoren saktësisht deri në fund; fushat e mbetura `r - w` përdorin vlera paracaktuar.
- Kur `w > r`, anaset fundin e panjohur sipas kufijve të njësive, pa e analizuar përmbajtjen e brendshme të kolonave të panjohura.

Ky rregull mund të verifikohet sipas lartësisë së pemës. Nyjet gishtore përcaktojnë paracaktimin e përbashkët nga numri i fushave; edhe nëse një kolonë zë zero bajt, mund të përcaktohet nëse ekziston. Pas leximit të kryes së nyjes së fëmijës, nyja prind s'parë e pretë inën nën pemën sipas dy gjatësive, pastaj e dekodon rekursivisht brenda copës. Pra, pavarësisht se sa kolona fundore plotëson ose anason fëmija, prindi lexon kolonën tjetër vëllazni nga fundi i nënpemës. Çdo nyje e vizituar lexohet vetëm një herë; koha për të anuar një nënpemë të panjohur është e pavarur nga madhësia e nënpemës.

Ky garantim kërkon që korniza e hyrjes të jetë e vlefshme dhe që të dy palët të kenë marrëveshje rreth parapartës së përbashkët. Korniza nuk mbart emrat dhe tipet e fushave, prandaj nuk mund të identifikojë automatikisht ndërrimin e rendit të fushave me gjerësi të njëjtë, as të verifikojë kuptimin e brendshëm të kolonave fundore të panjohura.

## Validimi i kolonave

- Çdo rritje në kolonat e mbivendosura me bite duhet të plotësojë `base + delta <= 255`, dhe bitet e lartë të papërdorura të bajtit fundor duhet të jenë zero. Dekoderi mund fillësisht të dëshmojë me gjerësinë e biteve se e gjithë kolona nuk do të tejkalojë; përndryshe, kontrollojë element me element.
- `PFOR` përdor dritare rrethore. Le `d = (value - base) mod 256`. Kur `d < 15`, gjysma-baji duhet të shkruaj direkt `d`. Vlerat e tjera shkruajnë shenjën `15`, dhe bajti origjinal ruhet në tabelën e largimit sipas rendit të shenjave. Shenjat dhe hyrjet e tabelës duhet të korrespondojnë një-për-një.
- Kolona e gjatësisë përdor `255` si shenjë për gjatësitë e ruajtura në një kolonë ndihmëse. S'parë kontrollo se çdo vlerë ndihmëse është së paku `255`, pastaj kontrollo kufirin e sipërm të gjatësisë totale.
- Dicionari i vargjeve s'parë validon kodimin UTF-8 të çdo hyrjeje, pastaj kontrollo për përsërditje. Hyrjet kandidat me të njëjtë hashe krahasohen bajt me bajt. Numrat e rinj fillojnë nga `0` dhe rriten sipas rendit të shfaqjes së parë; numrat e paraparë mund të përsëriten. Gjatë dekodimit, rresht me rresht, s'parë kontrollo numrin, pastaj akumulosh numrin e bajteve të atij rreshti dhe kontrollo kufirin, dhe fundësisht konfirmo që të gjitha hyrjet janë përdorur.
- Koduesi mund të zgjedhë metodën e kompresimit bazuar në mostër. Dekoderi vendos vlefshmërinë vetëm bazuar në të dhënat e plota ose kufij të provueshëm.

## Kufijtë e dekodimit

`decode` dhe `Buffer::decode` kufizojnë gjatësinë e zhvilluar sipas kolonës në mënyrë paracaktuar, me vlerën paracaktuar `DEFAULT_LIMIT` (`2^24`). Koleksionet llogariten sipas numrit total të elementeve në të gjitha rreshtet e të njëjtës kolone, array-et me gjatësi fikse sipas numrit të elementeve pas zhvillimit, dhe vargjat sipas numrit total të bajteve UTF-8 pas zhvillimit. Njehësia e kompresimit nuk ndikon kufizimin.

`decode_with_limit(raw, max_len)` dhe `Buffer::decode_with_limit(raw, max_len)` rregullojnë vetëm thirrjen aktuale. Në platformat 64-bit mund të specifikohet `0..=2^30-1`, në 32-bit maksimumi është `2^27-1`; vlerat jashtë kufirit kthejnë `Error::Len`. Gjatë kodimit nuk zbatohet kufiri paracaktuar i dekodimit. Kur punohet me të dhëna me vëllim të madh, duhet të vendosen kufij të mjaftueshëm në anën e leximit ose të kodohet me grupe. Kufiri kufizon vetëm kolonat që dekodohen faktikisht në kornizë. Vlerat paracaktuar për fushat që mungojnë ndërtohen nga kodi lokal; thirrësi duhet t'i kontrollojë veçmas shpenzimin e tyre dhe zënia totale e memorjes së rezultit.

## Dizajni i bërthamës

- Rendi i vogël-parë deterministik: Të gjitha numrat e plotë dhe numrat me presje lundruese kodojnë sipas rendit të fiksur të vogël-parë dhe layout-it të gjerësisë së bitëve; tëranga i byte-ve i prodhuar nuk varet nga rendi i byte-ve ose gjerësia e treguesve të platformës.
- Ruajtje kolonash dhe ndarje sipas planeve të byte-ve: Fushat me emër të njëjtë ruhen me klasterizim të vazhdueshëm; numrat e plotë (pas zbritjes së bazës së kornizës) dhe numrat me presje lundruese ndahen sipas planeve të byte-ve të vlefshme, duke rritur korelacionin lokal për `zlib` dhe `zstd`.
- Kodim adaptiv kolonash: Planet e byte-ve zgjedhin vlera konstante, paketim gjerësie bitësh, patch `PFOR` për anomali ose kanal origjinal bazuar në shpërndarjen e vlerave; kolonat e string-eve ndryshojnë midis konstante, fjalor të ndarë sipas niveleve dhe kanalit origjinal të copës bazuar në bazën.
- Izolimi i primitive-ve vektoriale: Implementimet vektoriale të lidhura me arkitekturën konvergohen në një trait të përbashkët të brendshëm; arkitekturat little-endian dërgohen te shtegu SIMD, arkitekturat e tjera dhe gjatësitë e fundit kthehen te implementimi skalar.
- Verifikim i plotë i dekodimit: verifikim sipas rregullave deterministe të fundit të kornizës, LEB128 kanonike, bijeksionit të shenjave jo-zero të njësive, kufijve të kolonave, bitet e mbushjes zero të papërdorura në fund të kolonave të kompresuara, vlerave të diskriminuesit të numerimit dhe vlefshmërisë së UTF-8.

## Detajet e vlerësimit të performancës

${ ./bench/detail.md }
