# icode

Llyfrgell ddeuol drefnus colofnol ar gyfer seilio data mewn Rust a JavaScript。

Nid oes angen ar ochr Rust dros `serde`; gellir deillio weithrediadau cyfatebu a dadgyfatebu drwy `icode::Encode` a `icode::Decode`. Ar ochr JavaScript, darperir cyfatebu, dadgyfatebu a chynhyrchu cod statig gan [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), sy'n gydnaws â fformat llinell ochr Rust。

Defnyddir fformat cyfatebu endiannol bach pendant ar y cynnyrch; mae peiriannau â phensaernïaethau a drefnau baitiau gwahanol yn cynhyrchu'r un llif baitiau。

O dan yr un fformat ffram, ar ôl ychwanegu meiddiadau â gwerth rhagosodol i ol terfyn strwythur, gall strwythurau hyn a newydd darllen un yr arall. Mae Rust yn cefnogi olrhain nwyddau string o'r mewnran gyda `&str`.

Wrth ddiweddaru o'r hen fformat ffram, defnyddiwch yr heno ddatgwrdd yn gyntaf i darllen y data presennol, yna aildarllen gyda'r gwrdd newydd. Diweddarwch Rust a JavaScript ar unwaith. Pan mae'r ddau fformat yn cynnig gyda'i gilydd, defnyddiwch adnabyddyn fersiyn allanol i ddewis y datgwrdd; na ellir penderfynu'r fformat ar sail y terfynol yn unig.

## Gwerthusiad perfformiad

${ ./bench.md }

## Defnydd

### Rust

Gweler [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) am y cod cyflawn sy'n gallu rhedeg.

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

// Ar gyfer mathau nad ydynt yn gweithredu `Default`, defnyddir `#[icode(default = ...)]` i'w cychwyn pan fydd data ar goll。
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Cadwch drefn a mathau'r ffeilddiau presennol heb eu newid, a ychwanegwch ffeilddiau newydd yn unig at ben dilynol y strwythur。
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

// Mae `#[icode(default)]` ar lefel cynhwysydd yn defnyddio `Default::default()` yn ddiofyn ar gyfer ffeilddiau nad ydynt wedi'u pennu'n unigol。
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
  // 1. Cyfatebu a dadgyfatebu sylfaenol ar gyfer strwythurau ac enwadau, gan ddeillio `icode::Encode` a `icode::Decode`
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

  // 2. Ail-ddefnyddio `Buffer` i leihau neilltuo heap rhwng galwadau
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Dadgyfatebu heb gopïo drwy benthyg ffeilddiau `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Datblygiad ffeilddiau pen dilynol strwythur â chydnawsedd dwyochrol (gan gynnwys strwythurau nythol)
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

Esboniad o'r rhyngwynebau a nodweddion deilliedig:

- `encode` / `decode`: pwyntiau mynediad ar gyfer cyfatebu neu ddadgyfatebu unwaith。
- `Buffer`: ail-ddefnyddio'r buffer colofnol mewnol a chyflwr y cyfatebydd dros galwadau, gan osgoi neilltuo cof droeon。
- `Encode` / `Decode<'a>` / `DecodeOwned`: cefnogir y traitiau cyfatebu a dadgyfatebu a gynhyrchir gan y macro deillio; pan fydd y nodwedd `derive` ddiofyn wedi'i anghyfleu, dim ond y rhyngwynebau craidd a gweithrediadau â llaw y caiff eu cyfieithu。
- `#[derive(icode::Encode, icode::Decode)]`: cefnogir strwythurau enwog, strwythurau tupl, strwythurau uned ac enwadau, yn ogystal â pharamedrau oes benthyciad。

### JavaScript

Ar ochr JavaScript, darperir cyfatebu a dadgyfatebu drwy [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); gweler [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) am enghraifft lawn。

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

// 1. Defnyddio cyfansoddwyr yn uniongyrchol ar gyfer cyfatebu a dadgyfatebu colofnol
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

// 2. Datblygiad ffeilddiau pen dilynol strwythur â chydnawsedd dwyochrol
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enwadau ffeithiau prin (yn cynrychioli amrywiadau heb lawdrwydd fel bylchau)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Cynhyrchu modiwlau cyfatebu a dadgyfatebu JS ar y pryd yn seiliedig ar ddisgrifiadau rhifiadol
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

Esboniad o fodiwlau JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: mae cyfatebu a dadgyfatebu wedi'u gwahanu'n gyfansoddwyr annibynnol; mae strwythurau, tuplau a llawdrwydd enwadau i gyd yn cael eu mapio i ffeithiau safle, ac mae'r pecynnwr yn optimeiddio drwy ddiheintio ar y pryd。
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: cynhyrchu modiwlau cyfatebu a dadgyfatebu JS statig yn seiliedig ar ddisgrifiadau mathau rhifiadol, a'u cynhyrchu'n swmp gan y gweithred linellau command `icode2js`。
- Gweler [dogfennau icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js) am restr lawn o fathau, codau camgymeriad ac esboniadau cynhyrchu cod。

## Datblygiad a chydnawsedd strwythurau

Mae strwythurau yn cwrdd meiddiadau yn ôl lleoliad. Cadewch yr drefn, y math a dull gwrdd y meiddiadau wedi'u gwrdd yn unath, ac ychwanegwch feiddiadau â gwerth rhagosodol i ol terfyn ar gyfer darllen rhwng fersiynau. Mae'r rheol hon yn gweithio ar strwythurau newyniedig a strwythurau mewn casgliannau hefyd.

- Pan mae strwythur newydd yn darllen data hen, mae'n llyft gwerth rhagosodol yn unig i'r colofnau terfynol sydd ar eu collwch. Mae'n dychwelyd gwall os caiff colofn a ddiriedir ei bresenoldeb ei throsgredu.
- Pan mae strwythur hen yn darllen data newydd, mae'n hebrwng golofnau terfynol anhysbys, ac yn eu cysgud pan aildarllenir. Os oes angen cadw meiddiadau estynedig, dylai rhaglen sy'n deall y strwythur cyflawn ei ysgrifennu yn ôl.
- Gall newid trefn meiddiadau o'r un math newid ystyr yn dawel. Nid oes ffiniau strwythur annibynnol ar ddyfeddelfeydd cyffredin na llwythi rhif; wrth estynnu, gellir defnyddio strwythur i wrappio. Mae rhifau amlddull yn gallu darllen yn ddwy gyfeiriad rhwng fersiynau pan ychwanegir amgysor sy'n cynnwys strwythur at ol terfyn ac mae cyfrif yr amgysor newydd yn sero; mae estynnu rhif unamgysor i rhif amlddull yn newid gorleoliad y colofn label, ac nid yw hynny ar y rheol.
- Cadw unigrwydd allweddau casgliad. Os yw allweddau gwahanol yn cyfuno i'r un gwerth ar ôl darllen, mae `BTreeMap` ac `BTreeSet` yn dychwelyd `Error::DuplicateKey`.

Esboniad o briodoleddau gosodiad:

- `#[icode(default)]` (ffeildd): marcio ffeildd newydd a ychwanegwyd at ben dilynol strwythur; pan fydd ar goll, galw `Default::default()`. Rhaid marcio unrhyw ffeildd nad yw'n cael ei neilltuo ar ôl y briodoledd hon fel `default` neu `skip` hefyd。
- `#[icode(default)]` (strwythur): galluogi `Default::default()` yn unedig ar gyfer pob ffeildd yn y strwythur cyfredol nad yw wedi'i gosod yn unigol ac nad yw'n cael ei neilltuo; rhaid i fathau'r ffeilddiau weithredu `Default`。
- `#[icode(default = mynediad)]`: yn pennu mynediad dechrau i meiddiad collwch, yn berthnasol i fathau nad ydynt wedi gweithredu `Default` neu sefyllfaoedd sy'n angen gwerth rhagosodol an-sero. Mae `Self` yn y mynediad yn pwyntio at y strwythur neu'r rhif gwreiddiol, ac mae `return` yn dychwelyd gwerth dechrau'r meiddiad hwnnw'n unig.
- `#[icode(skip)]`: anwybyddu cyfatebu a dadgyfatebu'r ffeildd hwn; wrth ddeall, llenwch â `Default::default()`, neu defnyddiwch `#[icode(skip, default = mynegiad)]` i bennu gwerth cychwyn。
- `#[icode(crate = llwybr)]`: pennu llwybr ehangu'r macro pan fydd `icode` yn cael ei ailallforio drwy crate wedi'i lapio。

Pan fo meiddiad newyniedig cyfan yn anhrefnus, cynigir y gwrthrych yn ôl rheolau dechrau'r meiddiad allanol. Er enghraifft, gyda `EndpointV2` yn yr enghraifft, os yw `port` yn anhrefnus wrth darllen pencaith hen sydd eisoes yn bresennol, caiff `8080` ei gael. Os yw'r pencaith cyfan yn anhrefnus ac mae'r haen allanol yn defnyddio `#[icode(default)]`, bydd `EndpointV2::default()` a ddeillir yn gosod y porth i `0`.

## Fformat ffram

Mae pob gwerth gwreiddin yn cael ei gwrdd fel ffram, yn storio data colofn, metaddata strwythur mewn trawsyd blaenorol, a chyfanswm hyd y metaddata wedi'i ysgrifennu mewn trefn drosglwiad byth, yn y drefn honno. Defnyddir LEB128 di-ailiad crynoafol ar gyfer cyfanrifau metaddata a nifer gwantal colofnoedd wedi'u pacylo.

Pan na bod nod strwythur, mae `0` yn dal yn cael ei ysgrifennu yn ol y ffram. Er enghraifft, mae `()` yn cael ei gwrdd fel `[0]`, ac `7u8` fel `[7, 0]`. Hyd yn oed os yw amgysor rhif newydd yn cyflwyno strwythur am y tro cyntaf, os nad yw'r ffram honno yn ei ddefnyddio, mae gorleoliad ffram yr amgysorion presennol yn aros yn unath.

Mae grŵp colofnau strwythur yn onglu nod yn unig pan fo cyfrif elfen yn fwy na sero; nid yw casgliadau gwag, `Option::None`, na amgysorion rhif gyda chyfrif sero yn cynhyrchu llwyth nac yn ysgrifennu nod. Mae nod yn ysgrifennu pen crynoafol `(nifer_meiddiadau << 2) | (llwyth << 1) | (gwahaniaethau)` yn gyntaf, yna yn unig pan fo'r arwydd cyfatebol yn 1, yn ysgrifennu nifer o bythiau llwyth an-sero a nifer o bythiau metaddata gwahaniaeth an-sero. Mae nifer meiddiadau yn esblygu `skip`, yn cynnwys meiddiadau bythiau sero; nid yw hyd gwahaniaethau yn cynnwys y nod cyfredol.

Gadewch i `w` fod nifer y meiddiadau sydd yn cael eu ysgrifennu, i `r` fod nifer y meiddiadau sydd yn cael eu darllen, ac i `p` fod hyd yr rhagosod gorfodol.

- Wrth `w < p`, gwrthod datgwrdd.
- Fel arall, darllen y `min(w, r)` colofn gyntaf. Mae pob nod newyniedig yn gweithredu'r rheol hon yn annibynnol.
- Wrth `w <= r`, rhaid i llwyth a metaddata gwahaniaethau y nod hwnnw gael eu defnyddio'n gywre, a defnyddir gwerthoedd rhagosodol i'r `r - w` meiddiad sydd ar eu cychwyn.
- Wrth `w > r`, hebrwng y terfynol anhysbys yn ôl ffiniau nod, heb ddatgwrdd cynnwys mewnol colofnau anhysbys.

Gellir dilysu'r rheol hon yn ôl uchder y goeden. Mae nodiadau dail yn penderfynu'r rhagosod cyffredin yn ôl nifer meiddiadau; hyd yn oed pan fo colofn yn cymryd bythiau sero, gellir penderfynu ei bresenoldeb. Ar ôl i nod rhiant ddarllen pen nod plentyn, torrhwyd y dan-god yn ôl y ddau hyd yn gyntaf, yna gweithgynydd datgwrdd o fewn y toriad. Felly, waeth pa mor sawl colofn terfynol mae nod plentyn yn eu llyft neu yn eu hebrwng, mae nod rhiant yn darllen yr adwyddol colofn yn dilyn y dan-god. Mae pob nod a fydd wedi'i ymweld yn cael ei darllen unwaith yn unig, a amser hebrwng dan-god anhysbys yn annibynnol ar faint y dan-god.

Mae'r sicrwydd hwn yn gofyn bod y ffram mewnran yn dalid, a bod y ddwy ochr yn cytuno ar yr rhagosod cyffredin. Nid yw ffram yn cludo enw meiddiad na math, ac nid oes modd adnabod newid trefn meiddiadau o'r un lled yn awtomatig, nac yn gwirio gwerthfawroli mewnol colofnau terfynol anhysbys.

## Gwirio colofnau

- Rhaid i bob cynnydd mewn colofn wedi'i pacylo mewn bitiau fodloni `base + delta <= 255`, ac rhaid i'r bitiau uchaf an-defnyddiedig yn y terfynol gael eu gosod i sero. Gall y datgwrdd ddefnyddio lled bit gyntaf i ddangos na fydd y colofn cyfan yn gorlif, fel arall gwiriwch eleni eu cychwyn.
- Mae `PFOR` yn defnyddio ffenestr cylchol. Gadewch `d = (gwerth - base) mod 256`. Pan fo `d < 15`, rhaid i'r hanner-byth ysgrifennu `d` yn uniongyrchol. Ar gyfer gwerthoedd eraill, ysgrifennwch arwydd `15`, a storiwch y bythiau gwreiddiol yn ôl trefn yr arwyddion mewn tabl gwrthbrynu. Rhaid i arwyddion a rhanelli'r tabl fod mewn cyfrif un-i-un.
- Mae colofn hydoedd yn defnyddio `255` fel arwydd ar hydau a storir mewn colofn gymhag. Gwirio yn gyntaf bod pob gwerth cymhag o leiaf `255`, yna gwirio'r terfyn cyfaint hydau.
- Gwirio yn gyntaf gwrdd UTF-8 pob rhanell mewn geiriad string, yna gwirio ar atal arbrofion. Cymharir rhanelli amgysor sydd â phrybderau cyffredin byth ar byth. Mae rhifion newydd yn dechrau o `0` ac yn cynyddu yn ôl trefn ymddangos cyntaf; gall rhifion a welwyd ailadrodd. Wrth ddatgwrdd, gwiriwch rhif yn gynntaf ar bob llinell, yna casglwch nifer bythiau'r llinell honno ac gwiriwch y terfyn, a thystewch yn ol bod pob rhanell wedi'i defnyddio.
- Gall y gwrdd ddefnyddio samplu i ddewis dull cywasgu. Mae'r datgwrdd yn gwneid dim ond ar sail data cyflawn neu ffiniau gellir eu profi i benderfynu dilysrwydd.

## Terfynau datgwrdd

Mae `decode` a `Buffer::decode` yn gosod terfyn hydoedd esblygu fesul colofn yn rhagosodol, gyda gwerth rhagosodol o `DEFAULT_LIMIT` (`2^24`). Defnyddir cyfanswm nifer elfenau'r holl linellau mewn un colofn ar gyfer casgliadau, defnyddir nifer elfenau wedi'u hadlewyrchu ar gyfer araeau hyd ffin, a defnyddir cyfanswm bythiau UTF-8 wedi'u hadlewyrchu ar gyfer nwyddau string. Nid yw gyfradd cywasgu yn effeithio ar y terfyn.

Mae `decode_with_limit(raw, max_len)` a `Buffer::decode_with_limit(raw, max_len)` yn addasu'r alw hon am ei hun yn unig. Gall platfformau 64-bit nodi `0..=2^30-1`, mae platfformau 32-bit yn fwyaf `2^27-1`, a dychwelyd `Error::Len` am amryw. Nid defnyddir terfyn datgwrdd rhagosodol wrth wrdd. Wrth trin data mawr, rhaid gosod terfyn digonol ar y pen darllen neu wrdd mewn partiau. Mae'r terfyn yn cyfyngu dim ond colofnau a ddatgwrddir yn y ffram. Mae gwerthoedd rhagosodol meiddiadau collwch yn cael eu cynigi gan god lleol; rhaid i'r alwddi reoli eu cost a chyfanswm gofod cof yr allbwn yn annibynnol.

## Dyluniad craidd

- Endiannol bach pendant: mae pob rhif cyfan a rhif fflyd yn cael eu cyfatebu yn ôl endiannol bach pendant a lled bit sefydlog, felly mae'r llif baitiau a gynhyrchir yn annibynnol ar drefn baitiau a lled pointer y platfform。
- Storio colofnol a rhaniad plân baitiau: mae ffeilddiau â'r un enw yn cael eu casglu'n gyfagos; mae rhifau cyfan (ar ôl tynnu'r sail ffrâm) a rhifau fflyd yn cael eu rhannu'n blânau baitiau effeithiol, gan wella perthnasedd lleol ar gyfer `zlib` a `zstd`。
- Cyfatebu colofnau addasol: mae plânau baitiau yn dewis cysonion, pecynnu lled bit, atgyweiriadau eithriad `PFOR` neu sianel wreiddiol yn ôl dosbarthiad y gwerthoedd; mae colofnau stringau yn newid rhwng cysonion, geiriadur wedi'i rannu yn ystodau a sianel darnau gwreiddiol yn ôl y sylfaen。
- Ymwahanu gweithrediadau fector: mae gweithrediadau fector sy'n ddibynnol ar bensaernïaeth yn cael eu crynhoi mewn trait craidd unedig; mae pensaernïaethau endiannol bach yn cael eu hanfon i'r llwybr SIMD, tra bod pensaernïaethau eraill a hydau olaf yn dychwelyd i weithrediadau sgalar。
- Gwirio cyflawnrwydd datgwrdd: gwiriwch ol y ffram, LEB128 cyffredinol, bijecteiddiad arwyddion an-sero nod, ffiniau colofn, bitiau zero-iawn terfynol colofn wedi'i chywasgu, gwerth benderfynol rhif, a dilysrwydd UTF-8, yn ôl rheolau deterministig.

## Manylion gwerthusiad perfformiad

${ ./bench/detail.md }
