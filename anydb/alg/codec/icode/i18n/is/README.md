# icode

Dálkað tvíundarröðunarbiblíótek fyrir Rust og JavaScript.

Rust-hliðin þarf ekki á `serde` að halda; kóðunar- og afkóðunarútfærslur eru útleiddar með `icode::Encode` og `icode::Decode`. JavaScript-hliðin býður upp á kóðun, afkóðun og stöðuga kóðagerð frá [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) og er samhæf við línuformin á Rust-hliðinni.

Útkoman notar ákveðið litleitni-kóðunarmynstur, þannig að vélar með mismunandi arkitektúr og baita-röð framleiða sama baitaflæði.

Undir sama rammasnið geta gömul og ný struct lesið hvort annað þegar reitar með sjálfgefinum gildum eru bætt við enda structs. Rust styður að lána strengi úr inntaki með `&str`.

Við uppfærslu frá eldri rammasniði skal fyrst lesa til staðar gögn með eldri afkóðara og endurkóða með nýjum kóðara. Uppfæra bæði Rust- og JavaScript-hluta samtímis. Þegar eldri og nýjar snið liggja hlið við hlið skal nota ytra útgáfumerki til að velja afkóðara; má ekki ákvarða snið eingönum síðasta bæi.

## Afkastamælingar

${ ./bench.md }

## Notkun

### Rust

Heildstætt, keyrslubært kóð sést í [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Tegundir sem ekki útfæra `Default` eru upphafstilltar með `#[icode(default = ...)]` þegar gildi vantar við afkóðun.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Haltu upprunalegri röð og gerð reita óbreyttum og bættu aðeins nýjum reitum við enda byggingarinnar.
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

// Í umbúðum notar `#[icode(default)]` `Default::default()` sem sjálfgefið gildi fyrir reiti sem ekki eru sérstaklega tilgreindir.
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
  // 1. Grunnkóðun og -afkóðun fyrir byggingar og tölulista, afleidd með `icode::Encode` og `icode::Decode`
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

  // 2. Endurnýting `Buffer` til að draga úr gólfúthlutun milli kalla
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Afkóðun reita af gerðinni `&'a str` án eintöku með tilvísun
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Tvíhliða samhæfni við þróun reita í enda bygginga (þar á meðal innfelldar byggingar)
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

Lýsing á viðmótum og afleiddum eiginleikum:

- `encode` / `decode`: Aðgangspunktar fyrir eina röðun og -afritun.
- `Buffer`: Endurnýtar innri dálkabuffera og ástand kóðara milli kalla til að koma í veg fyrir endurteknar minnisúthlutanir.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Kóðunar- og afkóðunar-traits sem afleiddar makrós mynda; þegar sjálfgefinn `derive`-eiginleiki er slökkt á eru aðeins kjarnaviðmótin og handrituð útfærslar þýddar.
- `#[derive(icode::Encode, icode::Decode)]`: Styður nefndar byggingar, töffubyggingar, einliðabyggingar og tölulista, auk stutts við lífstíðavísa fyrir tilvísanir.

### JavaScript

JavaScript-hliðin býður upp á kóðun og afkóðun með [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); heildardæmi er að finna í [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Notaðu samsetjara beint til dálkakóðunar og -afkóðunar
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

// 2. Tvíhliða samhæfni við þróun reita í enda bygginga
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Tölulistar með glöppum (glöpp tákna greinar án gildis)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Mynda JS-kóðunar- og afkóðunareiningar sem innflytjast að beiðni út frá tölulegum lýsingum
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

Lýsing á JavaScript-einingum:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kóðun og afkóðun eru aðskildar sem sjálfstæðir samsetjarar; gildi bygginga, töffa og tölulista eru öll vörpuð yfir í staðsetningarröð, sem gefur pakkanum tækifæri til að skera ónotaðan kóða.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Mynda stöðugar JS-kóðunar- og afkóðunareiningar út frá tölulegum gerðarlýsingum og skila þeim út í hópum með `icode2js` í skipanalínunni.
- Heildarlisti yfir gerðir, villukóða og lýsing á kóðamyndun er að finna í [icode.js-skjölun](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Þróun og samhæfni bygginga

Structur para reita eftir staðsetningu. Haldvarið uppriflu, tegund og kóðun þeirra reita sem kóðaðir eru óskekkuð; með því að bæta við reitum með sjálfgefinum gildum við enda er lesning milli útgáfa gjörvun. Þessi regla gildir einnig fyrir neðlagða structur og structur í safnum.

- Þegar nýr struct les eldri gögn eru sjálfgefin gildi sett aðeins fyrir vantar enda-reiti. Ef reitur sem skilgreindur er til staðar er klstur kemur villa fram.
- Eldri struct sem les ný gögn sleppur óþekktum enda-reitum og hendir þeim við endurkóðun. Þegar viðbótareitar þarf að varðveita skal forrit sem skilur heildarsniðið skrifa þá aftur.
- Hliðskipti reita með sömu tegund getur breytt merkingu án merkis. Venjuleg samþætlað og enum-hleðslur hafa eiginlegra struct-mörk; þegar útgriðjun er þarft er hægt að nota struct-vafingi. Margfeldis-enum sem er breytt með því að bæta við variant sem inniheldur struct við enda og telja nýra variant er núll getur verið lesið framsíðan og afturframsíðan af gömlum og nýjum útgáfum; stækkaður stekktur variant í margfeldis-enum breytir merkingarreita uppriflu og er ekki tekið til hér.
- Halda einkennileika safndalka. Ef mismunandi dölker samþætla í sama gildi eftir lestur skila `BTreeMap` og `BTreeSet` `Error::DuplicateKey`.

Lýsing á stillingareiginleikum:

- `#[icode(default)]` (reitur): Merkir nýja reiti í enda byggingar; þegar gildi vantar er `Default::default()` kallað. Allir reitar sem ekki eru slepptir eftir þessa eiginleika verða einnig að vera merktir með `default` eða `skip`.
- `#[icode(default)]` (bygging): Virkjar `Default::default()` samræmt fyrir alla reiti í núverandi byggingu sem ekki hafa sérstaka stillingu og eru ekki slepptir; gerð reita verður að útfæra `Default`.
- `#[icode(default = útskýring)]`: Skilgreinir upphafsgildi fyrir vantar reit, hentar fyrir tegundir sem skilgreina `Default` ekki eða sem þurfa annað en núll sem sjálfgefið gildi. `Self` í útskýringunni bendir á frumlegi struct eða enum og `return` skilar aðeins upphafsgildi þess reits.
- `#[icode(skip)]`: Hunsa kóðun og afkóðun reitsins; við afkóðun er hann fylltur með `Default::default()`, eða upphafsgildi getur verið tilgreint með `#[icode(skip, default = formúla)]`.
- `#[icode(crate = slóð)]`: Tilgreinir slóð fyrir útbreiðslu makrósar þegar `icode` er endurflutt með umbúð crate.

Þegar heildarneðlagður reitur vantar er hluturinn samsettur samkvæmt upphafsgildisstöðum ytri reits. Til dæmis með `EndpointV2` í dæminu – að lesa til staðar eldri endpoint án `port` gefur `8080`. Ef endpointinn í heild vantar og ytri hluti notar `#[icode(default)]` setur afleiddur `EndpointV2::default()` gátíðuna í `0`.

## Rammasnið

Hver rotgildi er kóðað sem rammi sem geymir reitagögn, struct-lýsigögn í frumraðröð og heildarlengd lýsigagna skráð í öfugri bæiröð. Heiltölugögn í lýsigögnum og undirtal af víðum í pakkaðum reitum nota stytti ómerkt LEB128.

Þegar engir struct-hnútar eru til staðar er `0` þó skráð við enda rammans. Til dæmis: `()` kóðað í `[0]` og `7u8` kóðað í `[7, 0]`. Jafnvel þótt nýtt enum-variant innleiði struct í fyrsta skipti breytir rammasnið eldri varianta ekki svo framarlega sem ramminn notar ekki það.

Struct-reitagjúp senda hnúk aðeins þegar einingatala er stærri en núll; tóm safn, `Option::None` og núll-telja enum-varianta skapa ekki hleðslu og skrifa ekki hnúk. Hnükinn skrifar fyrst samþætta höfud `(reitafjöldi << 2) | (hleðsla << 1) | eftirþættir` og síðan ónúlla hleðslubæistöluna og ónúlla eftirþátta-bæistöluna aðeins þegar viðkomandi flaga er 1. Reita-fjöldi faldar `skip` inniheldur núllbæi reiti; eftirþátta-lengd inniheldur ekki núverandi hnúk.

Látum skrifaða reitafjölda vera `w`, lesna reitafjölda vera `r` og nauðsynlegan framlengd vera `p`.

- Ef `w < p` er afkóðun hikað.
- Annars eru fyrstu `min(w, r)` reitar lesnir. Hver neðlagður hnúkur beitir þessari reglu sjálfstætt.
- Ef `w <= r` verða hleðsla og eftirþátta-lýsing innan hnútsins að endast nákvæmlega; restin `r - w` reitar nota sjálfgefin gildi.
- Ef `w > r` er óþekktum enda-skrunum sleppt við hnútmörk án þess að túlka innri efni óþekktra reita.

Mæla er hægt að sannreyna reglunni eftir trækhæð. Lefirnir skilgreina sameiginlegan forðann af reitafjölda; jafnvel þótt reitur sé núllbæir er til staðar er hægt að greina. Foreldi les barn-hnúthöfud, skera síðan undirtréð eftir tveimur lengdum og afkóða endurtekningart í skurðinum. Því, óháð því hversu marga enda-reiti barn fyllir eða sleppir, les foreldi næsta systkyn-reit úr enda undirtrés. Hver hnúkur sem er heimsóttur er lesinn einu sinni og tími fyrir að sleppa óþekktu undirtré er óháður stærð undirtrés.

Þessi ábýr krefst þess að inntaksrammi sé gilt og að báðir aðilar hafi samkomist um sameiginlegan forða. Ramminn ber ekki reitanaöfn né tegundir, getur því ekki sjálfkraft greint reitaskipti í sömu breidd né sannreyta innri merking óþekktur enda-reita.

## Staðfesting dalka

- Hver biletta í víðpakkaðum reitum verður að uppfylla `base + delta <= 255`; ónotuð efri bitar í síðasta bæi verða að vera núll. Afkóðari getur fyrst sannað með bitabreidd að heildarreiturinn yfirfari ekki, annars skoðað grein fyrir grein.
- `PFOR` notar hringlaga glugga. Látum `d = (value - base) mod 256`. Þegar `d < 15` skal skrifa `d` beint í hálfum bæi. Efnilegar gildi skrifa merkið `15` og frumlegir báir skráðir í útskautstafla í merkisrangra. Merki og tafluhlutir verða að samsvara annaðhvorum.
- Lengdarreitar nota `255` sem merki fyrir lengdir geymdar í hjálpareitum. Fyrst skoðað að hver hjálpargildi sé minnst `255`, síðan skoðað heildarlengdarmörk.
- Strengstafla fyrst sannreynir UTF-8 kóðun hverrar færslu, síðan athugar tvítekið. Framboðsmærðir færslur með sömu hasu eru borin saman bæir fyrir bæi. Ný númer upphafast frá `0` og eykja eftir fyrsta útskipti; séð númer getur endurtekist. Við afkóðun skal fyrst athuga númer hverrar línur, síðan leggja saman bæistöluna línnu og athuga mörk, að lokum staðfesta að allar færslur séu notaðar.
- Kódari getur valið þéttnaðferð eftir dæmingu. Afkóðari ákvarðar lögleika eingönum á fullum gögnum eða sanniðum mörkum.

## Aflæsmörk

`decode` og `Buffer::decode` takmarka útþensllengd eftir reitum sjálfgefið með sjálfgefinum gildinum `DEFAULT_LIMIT` (`2^24`). Safn eru reiknað með heildareiningatala allra lína sama reits, fastarreyðar með útþensluðri einingatala og strengir með heildarútþensluðri UTF-8 bæistölunni. Þéttni hefur áhrif á ekkert mörk.

`decode_with_limit(raw, max_len)` og `Buffer::decode_with_limit(raw, max_len)` stilla aðeins núverandi kall. Á 64-bita vörðum má skilgreina `0..=2^30-1`, á 32-bita vörðum er hámarkið `2^27-1`; útfall úr bili skilar `Error::Len`. Kóðun notar ekki sjálfgefin aflæsmörk. Við meðferð mikilla gögn skal stilla næg mörk á lesaandan eða kóða í hópum. Mörk takmarka aðeins raunverulega aflausna reiti í ramm. Sjálfgefin gildi fyrir vantar reita eru smíðuð af staðbundnum kóða; kallar skal einhliða stjórna kostnaði þeirra og heildarsmiðju skila.

## Kjarnahönnun

- Ákvarðað lítill-endan röð: allar heiltölur og flotölur eru kóðaðar með föstum lítill-endan röð og bitbreidd, þannig að bítarásið er óháð bítaröð og vísbendabreidd vélbúnaðar.
- Dálkvæm geymsla og sundurliðun á bítasléttum: reitar með sama nafn eru geymdir samfleytt; heiltölur (eftir fráhjátt frá rammagrunni) og flotölur eru sundraðar eftir virkum bítasléttum til að auka staðbundna fylgni við `zlib` og `zstd`.
- Aðlögunarhæf dálkakóðun: bítasléttar velja fastagildi, bitpakkingu, `PFOR`-bætur eða upprunalega rás eftir dreifingu gilda; strengjadálkar skipta milli fastagilda, flokkaðra orðalista og upprunalegra sneiða eftir grunnstærð.
- Aðskilnaður vektorgrunnhögg: arkitektúrsbundnar vektorútfærslur eru samræmdar í einni innri kjarnatrait; lítill-endan arkitektúr beinist að SIMD-rás, en aðrir arkitektúrar og oddar lengdar snúa aftur til skalarútfærslu.
- Fullkomin aflæsingsathugun: athuga enda rammans, löglegt LEB128, tvíhliða samsögn af ekki-núll flögum hnúts, reitamörk, ónotuðir núllbæir við enda þétttrauta, enum greiningargildi og UTF-8 gildleika eftir ótvíríðum reglum.

## Ítarleg afköstmæling

${ ./bench/detail.md }
