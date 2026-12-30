# icode

Koloninė binarinio serializavimo biblioteka, skirta Rust ir JavaScript.

Rust pusėje nereikia priklausomybės nuo `serde` – kodavimo ir dekodavimo funkcijos įgyvendinamos naudojant `icode::Encode` ir `icode::Decode` išvestis; JavaScript pusėje kodavimą, dekodavimą ir statinio kodo generavimą teikia [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), o formatas suderinamas su Rust puse.

Rezultatas naudoja deterministinį mažojo pabaigos tvarkos kodavimo formatą, todėl skirtingų architektūrų ir baitų tvarkos mašinose gaunamas vienodas baitų srautas.

To pato kadrų formato atveju, prie struktūros pabaigos pridėjus laukus su numatytosiomis reikšmėmis, senosios ir naujosios struktūros gali skaityti viena kitos duomenis. Rust palaiko įvesties eilučių perėmimą naudojant `&str`.

Atnaujinant iš senojo kadrų formato, pirmiausia senuoju dekoderiu perskaitomi esami duomenys, o po to jie iš naujo koduojami naujuoju kodieriu. Abi pusės – Rust ir JavaScript – atnaujinamos sinchroniškai. Kai senasis ir naujasis formatai egzistuoja kartu, dekoderis parenkamas pagal išorinę versijos žymą; formato nustatymas tik pagal paskutinį baitą yra nepakankamas.

## Našumo vertinimas

${ ./bench.md }

## Naudojimas

### Rust

Visą veikiančią kodų programą galite rasti [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Tipams, kurie neįgyvendina `Default`, trūkstamos reikšmės dekoduojamos pradinamos naudojant `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Išlaikykite pradinę laukų tvarką ir tipus, o naujus laukus pridėkite tik struktūros gale.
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

// Konteinerio lygio `#[icode(default)]` nurodo, kad atskirai nenurodytiems laukams pagal numatytąjį nustatymą bus naudojamas `Default::default()`.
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
  // 1. Bazinis struktūrų ir enumeracijų kodavimas bei dekodavimas, išvedant `icode::Encode` ir `icode::Decode`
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

  // 2. Pakartotinis `Buffer` naudojimas, siekiant sumažinti krūvos paskirstymą tarp kvietimų
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nulinio kopijavimo pasiskolinimas dekoduojant `&'a str` laukus
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Abipusis suderinamumas keičiant struktūros gale esančius laukus (įskaitant įterptas struktūras)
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

Sąsajos ir išvestinių savybių paaiškinimas:

- `encode` / `decode`: vienkartinio serializavimo ir deserializavimo įėjimo taškai.
- `Buffer`: vidinis kolonų buferis ir koduoklio būsena pakartotinai naudojami tarp kvietimų, todėl išvengiama pasikartojančio atminties paskirstymo.
- `Encode` / `Decode<'a>` / `DecodeOwned`: palaiko išvestinių makrogeneruojamų kodavimo ir dekodavimo trait; išjungus numatytąją `derive` savybę, kompiliuojamos tik pagrindinės sąsajos ir rankiniu būdu įgyvendinti variantai.
- `#[derive(icode::Encode, icode::Decode)]`: palaiko vardinias struktūras, tuple struktūras, unit struktūras ir enumeracijas, taip pat leidžia naudoti pasiskolinimo gyvavimo ciklo parametrus.

### JavaScript

JavaScript pusėje kodavimą ir dekodavimą teikia [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); visą pavyzdį rasite [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Tiesioginis koloninis kodavimas ir dekodavimas naudojant kombinatorius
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

// 2. Abipusis suderinamumas keičiant struktūros gale esančius laukus
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Retasios masyvo enumeracijos (tuščios vietos žymi variantus be naudos)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Pagal skaitinius aprašymus generuojami JS kodavimo ir dekodavimo moduliai, importuojami tik prireikus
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

JavaScript modulių paaiškinimas:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodavimas ir dekodavimas atskirti į nepriklausomus kombinatorius; struktūrų, tuple ir enumeracijų nauda atvaizduojama kaip pozicijų masyvai, o pakavimo modulis prireikus optimizuoja medį.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: pagal skaitinius tipų aprašymus generuojami statiniai JS kodavimo ir dekodavimo moduliai, o komandinės eilutės įrankis `icode2js` juos masiškai išveda.
- Visą tipų sąrašą, klaidų kodus ir kodo generavimo paaiškinimus rasite [icode.js dokumentacijoje](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Struktūros evoliucija ir suderinamumas

Struktūros laukus atitinka pagal poziciją. Laikant nekeistam jau koduotų laukų tvarką, tipus ir kodavimo būdą, pabaigoje pridėjus laukus su numatytoji reikšmėmis, galima skaityti per versijas. Ši taisyklė taikoma ir įdėmoms struktūroms, ir struktūroms kolekcijose.

- Kai nauja struktūra skaito senus duomenis, ji prideda numatytąsias reikšmes tik trūkstantiems pabaigos stulpeliams. Jei deklaruotas egzistuojantis stulpelis yra nutrauktas, grąžinama klaida.
- Sena struktūra, skaitanti naujus duomenis, praleidžia nežinomus pabaigos stulpelius ir perkodavimui juos atmeta. Kai reikia išlaikyti plėtinio laukus, juos turi išsaugoti programa, žinanti pilną struktūrą.
- Tas pačių tipų laukų tvarkos pasikeitimas gali tyliniai pakeisti prasmę. Paprasti tūpai ir enum krūviai neturi nepriklausomos struktūros ribos; kai reikia plėsti, galima naudoti struktūros apvalkalą. Kai daugiavariantui enum gale pridėjamas variantas, apimantis struktūrą, ir naujų variantų skaičius lygus nuliui, senos ir naujos versijos gali skaityti viena kitos duomenis abiem kryptimis; vienavariantį enum išplėlus į daugiavariantį keičiasi žymės stulpelio išdėstymas, ir tai čia netaikoma.
- Išlaikykite kolekcijos raktų unikalumą. Jei po skaitymo skirtingi raktai susijungia į tą pačią reikšmę, `BTreeMap` ir `BTreeSet` grąžina `Error::DuplicateKey`.

Konfigūracijos savybių paaiškinimas:

- `#[icode(default)]` (laukas): žymi naujai struktūros gale pridėtą lauką; trūkstant reikšmės, iškviečiamas `Default::default()`; po šia savybe einantys nepraleidžiami laukai taip pat turi būti pažymėti `default` arba `skip`.
- `#[icode(default)]` (struktūra): dabartinėje struktūroje visiems atskirai nenustatytiems ir nepraleidžiamiems laukams vieningai įjungia `Default::default()`; laukų tipai turi įgyvendinti `Default`.
- `#[icode(default = reikškinys)]`: trūkstantiems laukams nurodo inicializavimo reikškinį; taikoma tipams, nenaudojantiems `Default`, arba scenarijams, kai reikia ne nulinės numytosios reikšmės. Reikškinys `Self` nurodo originalią struktūrą ar enum, o `return` grąžina tik to lauko pradinę reikšmę.
- `#[icode(skip)]`: ignoruoja lauko kodavimą ir dekodavimą; dekoduojant laukas užpildomas naudojant `Default::default()` arba, kartu naudojant `#[icode(skip, default = išraiška)]`, nurodoma pradinė reikšmė.
- `#[icode(crate = kelias)]`: nurodo makro išplėtimo kelią, kai `icode` perimamas per apgaubiančią crate.

Kai visas įdėtas laukas trūksta, objektas konstruojamas pagal išorinio lauko inicializavimo taisykles. Pavyzdžiui, `EndpointV2` atveju, skaitant esamą seną galinį tašką be `port`, gaunama `8080`. Jei visas galinis taškas trūksta ir išorėje naudojamas `#[icode(default)]`, išvestasis `EndpointV2::default()` nustatys portą į `0`.

## Rėmo formatas

Kiekviena šaknies reikšmė koduojama kaip rėmas, kuriame iš eilės saugoma: stulpelių duomenys, pirminės eilės tvarka išdėstyta struktūrų metaduomenis ir metaduomenų bendras ilgis, užrašytas baitais atvirkštine tvarka. Metaduomenų sveikieji skaičiai ir supakuotų stulpelių išimčių skaičiai naudoja trumpiausią be ženklo LEB128.

Kai struktūros mazgų nėra, rėmo pabaigoje vis tiek rašomas `0`. Pavyzdžiui, `()` koduojamas kaip `[0]`, o `7u8` – kaip `[7, 0]`. Net jei naujai pridėtas enum variantas pirmą kartą įvedą struktūrą, kol šis rėmas jos nenaudoja, esamų variantų rėmo išdėstymas lieka nepakitęs.

Struktūros stulpelių grupės mazgus išsiunčia tik tada, kai elementų skaičius didesnis už nulį; tuščios kolekcijos, `Option::None` ir nulio skaičiaus enum variantai nepada krūvio ir nerašo mazgų. Mazgas pirmiausia rašo kompaktišką antraštę `(laukų_skaičius << 2) | (yra_krūvis << 1) | yra_palikėjai`, tada – tik atitinkamam žymui būnant 1 – rašo nelygų nuliui krūvio baitų skaičių ir nelygą nuliui palikėjų metaduomenų baitų skaičių. Laukų skaičiui neįskaičiuojama `skip`, bet įskaičiuojami nulinio bailažiu laukai; palikėjų ilgis neįskaičiuoja esamo mazgio.

Tegu rašomų laukų skaičius yra `w`, skaitomų laukų skaičius – `r`, o privalomo prefikso ilgis – `p`.

- Kai `w < p`, dekodavimas atmetamas.
- Kitaip, skaitomi pirmieji `min(w, r)` stulpeliai. Kiekvienas įdėtas mazgas šią taisyklę taiko nepriklausomai.
- Kai `w <= r`, šio mazgo viduje esantys krūvio ir palikėjų metaduomenys turi būti būtent išnaudoti, o likę `r - w` laukai naudoja numatytąsias reikšmes.
- Kai `w > r`, nežinoma pabaiga praleidžiama pagal mazgų ribas, nežinomų stulpelių vidinis turinys neanalizuojamas.

Šią taisyklę galima patikrinti pagal medžio aukštį. Lapas bendrą prefiksą nustato pagal laukų skaičių, net jei stulpelis užima nulį baitų. Tėvinis mazgas, perskaitęs vaiko antraštę, pirmiausia pagal du ilgius iškirpė pomedį, tada rekursiškai dekoduoja skirtyje. Todėl, nesvarbu, kiek pabaigos stulpelių vaikas užpildo ar praleidžia, tėvinis mazgas sekanį brolį stulpelį skaito iš pomedžio pabaigos. Kiekvienas aplankytas mazgas skaitomas tik kartą; nežinomo pomedžio praleidimo laikas nepriklauso nuo pomedžio dydžio.

Ši garantija reikalauja, kad įėjimo rėmas būtų validus ir kad abi pusės derinasi dėl bendro prefikso. Rėmas neturi laukų pavadinimų ir tipų, todėl negali automatiškai atpažinti to paties pločio laukų perkėlimo ir negali patikrinti nežinomų pabaigos stulpelių vidinės semantikos.

## Stulpelių validavimas

- Kiekvienas bitinės pakuotės stulpelio prieaugis turi tenkinti `base + delta <= 255`; paskutinio baimo nenaudami aukšti bitai turi būti lygūs nuliui. Dekoderis gali pirmiausia pagal bitų plotį įrodyti, kad visas stulpelis neperšoka ribos, kitaip – tikrinti elementą po elemento.
- `PFOR` naudoja žiedinį langą. Tegul `d = (value - base) mod 256`. Kai `d < 15`, pusė baimo tiesiog rašoma `d`. Likusios reikšmės rašomos žymuo `15`, o originalūs baitai į išbėgimo lentelę įdedami pagal žymų tvarką. Žymai ir lentelės įrašai turi atitikti vien prie vieną.
- Ilgio stulpeliai `255` žymiu nurodo ilgius, saugomus pagalbinėje stulpelyje. Pirmiausia patikrinama, kad kiekviena pagalbinė reikšmė bent `255`, tada – bendro ilgio riba.
- Teksto žodynas pirmiausia validavoja kiekvieno įrašo UTF-8 kodavimą, tada – dubliavimą. Kandidatai su tuo pačiu hash'iu lyginami baitas po bайте. Nauji numeriai pradedami nuo `0` ir didinami pagal pirmojo pasirodymo tvarką; jau matyti numeriai gali kartotis. Dekoduojant kiekvienai eilutei pirmiausia tikrinamas numeris, tada kaupiama toje eilutėje baitų skaičius ir tikrinama riba, galiausiai patvirtinama, kad visi įrašai panaudoti.
- Koduotojas gali pagal imčių pasirinkimą pasirinkti suspaudimo būdą. Dekoderis teisėtumą nustato tik remdamasis pilna duomenimis arba įrodomomis ribomis.

## Dekodavimo ribos

`decode` ir `Buffer::decode` numatytoji riba apriboja išplėstinį ilgį pagal stulpelį; numatytoji reikšmė – `DEFAULT_LIMIT` (`2^24`). Kolekcijos skaičiuojamos pagal visų to paties stulpelio eilučių elementų bendrą skaičių; fikso ilgio masyvos – pagal išplėstą elementų skaičių; tekstai – pagal išplėstą bendrą UTF-8 baitų skaičių. Suspaudimo santykis ribos nekeičia.

`decode_with_limit(raw, max_len)` ir `Buffer::decode_with_limit(raw, max_len)` keičia tik šį kvietimą. 64 bitų platformose galima nurodyti `0..=2^30-1`, 32 bitų platformose – daugiausia `2^27-1`; neįėjus į intervalą grąžinama `Error::Len`. Koduojant numatytoji dekodavimo riba netaikoma. Apdorojant didelius duomenų kiekius, skaitymo pusėje reikia nustatyti pakankamą ribą arba koduoti porcijomis. Riba riboja tik rėme iš tiesų dekoduojamus stulpelius. Trūkstamų laukų numatytosios reikšmės konstruojamos vietine kode; kvietimo autorius turi atskirai kontroliuoti jų kaštą ir rezultato bendrą atminties naudojimą.

## Pagrindinis dizainas

- Deterministinė mažojo pabaigos tvarka: visi sveikieji skaičiai ir slankieji skaičiai koduojami pagal fiksuotą mažojo pabaigos tvarką ir bitų plotį, todėl gaunamas baitų srautas nepriklauso nuo platformos baitų tvarkos ar rodyklių pločio.
- Koloninė saugykla ir baitų plokštumų suskaidymas: vienodo pavadinimo laukai kaupiami greta; sveikieji skaičiai (atlikus kadrų bazinę atimtį) ir slankieji skaičiai suskaidomi pagal veiksmingus baitų plokštumus, taip didinant vietinę koreliaciją su `zlib` ir `zstd`.
- Adaptacinis kolonų kodavimas: baitų plokštumoms pagal reikšmių pasiskirstymą pasirenkamos konstantos, bitų pločio pakavimas, `PFOR` išimčių pataisos arba originalusis kanalas; stringų kolonoms pagal bazę perjungiamos konstantos, segmentuotas žodynas ir originalusis pjūvio kanalas.
- Vektorinių operacijų izoliavimas: architektūrai priklausomos vektorinės implementacijos sutelktos viename vidiniame bendrame trait; mažojo pabaigos architektūros nukreipiamos į SIMD kelią, o kitos architektūros ir likusios ilgio dalys grįžta prie skaliarinių implementacijų.
- Pilnas dekodavimo validavimas: pagal deterministines taisykles patikrinami rėmo pabaiga, kanoninis LEB128, mazgų nelygio nuliui žymų bijekcija, stulpelių ribos, suspaustų stulpelių pabaigoje nenaudami nuliais papildyti bitai, enum diskriminatoriaus reikšmės ir UTF-8 tikrumas.

## Išsamus našumo vertinimas

${ ./bench/detail.md }
