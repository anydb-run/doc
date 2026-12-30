# icode

Leabharlann sreathachaidh dà-àireamhach colbhach airson Rust agus JavaScript.

Chan eil feum aig taobh Rust air `serde`; thèid an sreathachadh is an t-ais-sreathachadh a chrìochnachadh tro `icode::Encode` agus `icode::Decode` a thàinig bho `derive`; tha taobh JavaScript a’ toirt seachad sreathachadh, ais-sreathachadh agus gineadh còd stèidhichte tro [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), co-chòrdail ri cruth sreath taobh Rust.

Tha an toradh a’ cleachdadh cruth sreathachaidh lùbte-beag-dhearbhach; bidh mheasarain le ailtireachdan is òrdughan bhith-bhìcean eadar-dhealaichte a’ gineadh an aon shruth bhith-bhìcean.

Ann an aon fhòrm frèama, às dèidh raointean le luachan àbhaisteach a chur aig deireadh structair, faodaidh an structar ùr agus an structar seann dàta a leughadh bho chèile. Tha Rust a’ toirt taic do `&str` gus sreathan san t-susbaint a ghabhail mar iasad.

Nuair a nì thu ùrachadh bho fhoirm frèama shaor, cleachd an seann dhì-chòdaiche an toiseach gus an dàta a th’ ann mar-thà a leughadh, agus an uair sin cleachd an còdaiche ùr gus a chòdachadh a-rithist. Dèan ùraichean synchro air Rust agus JavaScript aig an aon àm. Nuair a bhios an dà fhoirm ann còmhla, cleachd comharra dhreach bhon taobh a-muigh gus an dì-chòdaiche a thaghadh; chan urrainnear an fhoirm a dhearbhadh le bhith dìreach a’ coimhead air a’ bhìotag mu dheireadh.

## Deuchainn coileanaidh

${ ./bench.md }

## Cleachdadh

### Rust

Tha an còd iomlan a ghabhas ruith ri fhaighinn ann am [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Airson seòrsaichean nach eil a’ cur an gnìomh `Default`, thèid an toirt gu buil le `#[icode(default = ...)]` nuair a bhios dàta a dhìth aig ùine ais-sreathachaidh.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Cùm òrdugh is seòrsa nan raointean tùsail gun atharrachadh; cuir raointean ùra aig deireadh an structair a-mhàin.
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

// Aig ìre comharra, cleachdaidh `#[icode(default)]` `Default::default()` mar roghainn àbhaisteach airson raointean nach deach ainmeachadh fa leth.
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
  // 1. Sreathachadh is ais-sreathachadh bunaiteach airson structaran agus enum; tarraing bho `icode::Encode` agus `icode::Decode`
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

  // 2. Ath-chleachd `Buffer` gus àite-ìmpidh stàca eadar gairmean a lùghdachadh
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Ais-sreathachadh gun lethbhreac tro iasad `&'a str` airson raointean
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Co-chòrdalachd dà-thaobhach airson leasachadh raointean aig deireadh structair (structaran nestichte a’ gabhail a-steach)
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

Mìneachadh air eadar-aghaidhean is feartan tarraingte:

- `encode` / `decode`: prìomh phuingean airson aon turas sreathachaidh is ais-sreathachaidh.
- `Buffer`: ath-chleachd am bufer colbh a-staigh is staid an sreathaiche thar iomadh turas, gus àite-ìmpidh cuimhne ath-aithris a sheachnadh.
- `Encode` / `Decode<'a>` / `DecodeOwned`: tha iad a’ toirt taic do na trait sreathachaidh is ais-sreathachaidh a ghintear le macrò tarraing; nuair a thèid an gnìomh `derive` àbhaisteach a chur dheth, cha tèid ach an t-eadar-aghaidh iomaill agus na coileanaidhean làimhe a chur ri chèile.
- `#[derive(icode::Encode, icode::Decode)]`: a’ toirt taic do structaran ainmichte, structaran tuple, structaran aonad agus enum, agus do pharamadairean beatha-iasad.

### JavaScript

Tha taobh JavaScript a’ toirt seachad sreathachadh is ais-sreathachadh tro [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); chithear an eisimpleir iomlan ann am [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Cleachd comasaichean gu dìreach airson sreathachadh is ais-sreathachadh colbhach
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

// 2. Co-chòrdalachd dà-thaobhach airson leasachadh raointean aig deireadh structair
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum le array caochlaideach (comharrachadh gun luchd airson roghainnean gun phàigheadh)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Gineadh modalan JS sreathachaidh is ais-sreathachaidh a thèid a thoirt a-steach a rèir riatanas, stèidhichte air tuairisgeulan àireamhach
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

Mìneachadh air modalan JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: tha an sreathachadh agus an t-ais-sreathachadh air an sgaradh gu comasaichean fa leth; mapaidh structaran, tuple agus luchdan enum uile gu arrayan suidheachaidh, agus thèid an optamachadh a rèir riatanas tro phacaidichean.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: gineadh modalan JS sreathachaidh is ais-sreathachaidh stèidhichte tro thuairisgeulan seòrsa àireamhach, agus thèid an cur a-mach ann am buidhnean tro `icode2js` air an loidhne-àithne.
- Chithear liosta iomalan nan seòrsaichean, còdan mearachd agus mìneachadh air gineadh còd ann am [dòchas icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Leasachadh structair is co-chòrdalachd

Tha structaran a’ cothlamadh raointean a rèir suidheachaidh. Ma chumas tu òrdugh, seòrsa agus dòigh chòdachaidh nan raointean chòdaichte mar-thà seasmhach, agus ma chuireas tu raointean le luachan àbhaisteach aig an deireadh, faodar leughadh thar dhreachan. Tha an riaghailt seo a’ buntainn cuideachd do structaran nestichte agus structaran taobh a-staigh cruinneachaidhean.

- Nuair a leughas structar ùr seann dhàta, cha tèid luach àbhaisteach a chur anns na colbhan deireannach a tha a dhìth a-mhàin. Ma thèid colbh a chaidh a chur an cèill a bhith ann a ghearradh, thèid mearachd a thilleadh.
- Nuair a leughas structar seann dhàta ùr, leigeas e seachad colbhan deireannach neo-aithnichte; nuair a thèid a chòdachadh a-rithist, thèid na colbhan sin a chaitheamh. Ma tha feum air raointean leudachaidh a chumail, bu chòir do phrògram aig a bheil tuairisgeul air an structar iomlan an dàta a sgrìobhadh air ais.
- Faodaidh atharrachadh òrduigh raointean den aon sheòrsa brìgh atharrachadh gu sàmhach. Chan eil crìochan structair fa leth aig tuples àbhaisteach no phayloadan enumeration; ma tha leudachadh ri dhèanamh, faodar structar a chleachdadh mar chòmhdach. Airson enumeration ioma-ghnèitheach, ma chuirear gnè aig a bheil structar aig an deireadh agus ma tha àireamh nan ghnèithean ùra co-ionann ri neoni, faodaidh dreachan ùra agus sean leughadh anns gach taobh; ma thèid enumeration aon-ghnèitheach a leudachadh gu enumeration ioma-ghnèitheach, atharraichidh seo leudachadh a’ cholbh chomharrachaidh, chan eil seo fo smachd na riaghailt seo.
- Cum uniqueachd iuchraichean cruinneachaidh. Ma nì iuchraichean eadar-dhealaichte co-argamaid chun an aon luach às dèidh leughadh, thilleadh `BTreeMap` agus `BTreeSet` `Error::DuplicateKey`.

Mìneachadh air feartan rèiteachaidh:

- `#[icode(default)]` (raon): comharraich raon ùr a chaidh a chur aig deireadh structair; nuair a bhios e a dhìth, thèid `Default::default()` a ghairm; feumaidh raointean nach eil air an seachnadh às dèidh an fheart seo cuideachd a bhith air an comharrachadh le `default` no `skip`.
- `#[icode(default)]` (structair): cuir `Default::default()` an gnìomh gu coitcheann airson raointean san structair seo nach deach an rèiteachadh fa leth agus nach eil air an seachnadh; feumaidh seòrsa an raoin `Default` a chur an gnìomh.
- `#[icode(default = abairt)]`: Sònraich abairt tòiseachaidh airson raon a tha a dhìth, iomchaid do sheòrsaichean nach eil a’ cur an cèill `Default` no far a bheil feum air luach àbhaisteach nach eil neoni. Ann an abairt, tha `Self` a’ comharrachadh an structair no an enumeration tùsail; chan eil `return` a’ tilleadh ach luach tòiseachaidh an raoin sin.
- `#[icode(skip)]`: seachain sreathachadh is ais-sreathachadh an raoin seo; nuair a thèid e a dh’ais-sreathachadh, lìon e le `Default::default()`, no ainmich luach toiseachaidh le `#[icode(skip, default = abairt)]`.
- `#[icode(crate = slighe)]`: nuair a thèid `icode` a ath-mhoillteadh tro chrate pasgaidh, ainmich an t-slighe airson leudachadh a’ mhacrò.

Ma tha an raon nestichte gu lèir a dhìth, cruthaich an object a rèir riaghailtean tòiseachaidh an raoin a-muigh. Mar eisimpleir, ann an `EndpointV2` san eisimpleir, nuair a leughas seann phuing-cheangail a th’ ann mar-thà le `port` a dhìth, gheibhear `8080`. Ma tha a’ phuing-cheangail gu lèir a dhìth agus ma tha `#[icode(default)]` air a chleachdadh aig an ìre a-muigh, chuireadh `EndpointV2::default()` a thig bho dhòthainn `0` mar phort.

## Fòrm frèama

Tha gach luach-rìoghail air a chòdachadh mar aon fhèam, a' cumail an dàta colbhan, meata-dhàta structaran ann an òrdugh ro-làimh, agus fad iomlan a' mheata-dhàta air a sgrìobhadh ann an òrdugh bho bhìotag gu bhiotag, ann an sreath. Cleachdar LEB128 gun chomharra as giorra airson àireamhan meata-dhàta agus airson àireamh nan eas-òrdughan anns na colbhan pacaidte.

Fiù ’s nuair nach eil nód structair ann, sgrìobhar `0` aig deireadh an fhrèama fhathast. Mar eisimpleir, còdaichear `()` mar `[0]` agus `7u8` mar `[7, 0]`. Fiù ’s ma bheir gnè ùr de enumeration a-steach structar airson a’ chiad uair, mura cleachd am frèam seo e, fuirichidh leudachadh frèama nan ghnèithean tùsail seasmhach.

Cha tèid nód a sgaoileadh airson buidheann colbhan structair ach ma tha àireamh nam buadhan nas motha na neoni. Cha dèan cruinneachaidhean falamh, `Option::None` no gnèithean enumeration le àireamh neoni payload no nód sam bith. An toiseach sgrìobhar ceann-cumhang `(raointean << 2) | (payload ann << 1) | (fo-sgaoilte ann)`; an uair sin, dìreach nuair a tha an comharra co-fhreagarrach na 1, sgrìobhar fad nam bìodagan payload nach eil neoni agus fad mheadhainneachd fo-sgaoilte nach eil neoni. Tha an àireamh raointean a’ toirt a-mach `skip` a-mach, ach a’ gabhail a-steach raointean le bìodag neoni; chan eil fad nan fo-sgaoilte a’ gabhail a-steach an nód làithreach.

Biodh `w` na àireamh raointean air an sgrìobhadh, `r` na àireamh raointean air an leughadh, agus `p` na fhaid an ro-ràdh riatanach.

- Ma tha `w < p`, dèan diùltadh air an deicheadachadh.
- Air neo, leugh a’ chiad `min(w, r)` colbhan. Cuir an riaghailt seo an sàs gu neo-eisimeileach air gach nód nestichte.
- Ma tha `w <= r`, feumaidh payload agus meadhainneachd fo-sgaoilte an nód seo a dhol às gu tur; cleachd luachan àbhaisteach airson nan `r - w` raointean a tha air fhàgail.
- Ma tha `w > r`, leig seachad an deireadh neo-aithnichte a rèir chrìochan an nód, gun susbaint bhroinn nan colbhan neo-aithnichte a phar-seinneadh.

Faodar an riaghailt seo a dhearbhadh a rèir àirde na crann. Aig nód-duilleag, tha an àireamh raointean a' dearbhadh an ro-ràdh choitcheann; fiù's ma ghabhas colbh bìodag neoni, faodar dearbhadh a bheil e ann no nach eil. Às dèidh don nód athair ceann-cumhang nód cloinne a leughadh, gearraich an sub-crann an toiseach a rèir an dà fhaid, agus an uair sin dìchòdaich gu h-aisireachd taobh a-staigh na gearraidh. Mar sin, ge bith cia mheud colbh de

Tha an ghealladh seo a' iarraidh gun deach frèaman a-steach a dhearbhadh mar dligheach, agus gum biodh an dà thaobh a' còrdadh ris a' aon ro-rèidh. Chan eil ainmean raointean no seòrsaichean aig frèaman, mar sin chan urrainnear ath-òrdugh raointean leud co-ionann a aithneachadh gu fèin-ghnìomhach, is chan urrainnear brìgh bhroinn nan colbhan mu dheireadh nach eil aithnichte a dhearbhadh.

## Dhearbhadh colbhan

- Feumaidh gach àrdachadh ann an colbh bìodag-phacaidte `base + delta <= 255` a choileanadh, agus feumaidh na bitichean àrda nach eil air an cleachdadh sa bhìotag mu dheireadh a bhith na neoni. Faodaidh an deicheadair an toiseach dearbhadh le leud a’ bhìodag nach rachaidh an colbh gu lèir thar na crìche; air neo, dèan sgrùdadh air gach eileamaid fa leth.
- Cleachdaidh `PFOR` fuinneag chearcallach. Biodh `d = (value - base) mod 256`. Ma tha `d < 15`, feumar an leth-bhìotag a sgrìobhadh dìreach mar `d`. Airson nan luachan eile, sgrìobhar an comharra `15` agus stòrasar am bìotag tùsail san taigh-èiginn a rèir òrdugh nan comharran. Feumaidh comharra agus earrann den taigh-èiginn a bhith ann an co-fhreagairt aon
- Tha colbh na fhaide a' cleachdadh `255` mar chomharra air an fhaid a tha air a stòradh anns a' cholbh chuideachaidh. An toiseach, dèan sgrùdadh gu bheil gach luach cuideachaidh co-dhiù `255`; an uair sin, dèan sgrùdadh air uachdar iomlan na faide.
- Ann am bràistreach sreathan, dèan dearbhadh an toiseach air còdachadh UTF-8 gach earrainn, an uair sin sgrùdadh air dùblachaidhean. Nìthear coimeas bait ri bait earrainnean aig a bheil an aon hash. Thòisichear àireamhan ùra bho `0` agus tèid an cur ri chèile a rèir òrdugh a' chiad nochdadh; faodar àireamhan a chunnaicheadh roimhe ath-aithris. Nuair a thathar a' de-chòdachadh, sgrùdair an àireamh anns gach sreath an toiseach, an uair sin cruinnichibh àireamh nan bait sa shreath agus dèan sgrùdadh air an uachdar, agus mu dheireadh dèan cinnteach gun deach a h-uile earrann a chleachdadh.
- Faodaidh an còdaiche dòigh brùthaidh a thaghadh a rèir sùbail a' samplaich. Chan eil an de-chòdaiche ach a' dearbhadh dligheachd stèidhichte air dàta làn no crìochan a ghabhas dearbhadh.

## Uachdar de-chòdachaidh

Gu àbhaisteach, bidh `decode` agus `Buffer::decode` a' cur uachdar air fhad leudachaidh gach colbh; is e `DEFAULT_LIMIT` (`2^24`) an luach àbhaisteach. Airson cruinneachaidhean, thèid àireamh a dhèanamh a rèir iomlan nan eileamaidean anns na sreathan uile den aon cholbh; airson arrayan le fhad seasmhach, a rèir àireamh nan eileamaidean às dèidh leudachaidh; agus airson sreathan, a rèir iomlan nan bait UTF-8 às dèidh leudachaidh. Chan eil ìre brùthaidh a' toirt buaidh air na crìochan.

Tha `decode_with_limit(raw, max_len)` agus `Buffer::decode_with_limit(raw, max_len)` a' atharrachadh an gairm seo a-mhàin. Air farsaingan 64-bit, faodar `0..=2^30-1` a shònrachadh; air farsaingan 32-bit, is e `2^27-1` an luach as motha. Ma thèid a-mach fo sgèile, thèid `Error::Len` a thilleadh. Chan eil uachdar de-chòdachaidh àbhaisteach ga chur an sàs aig àm còdachaidh. Nuair a thathar a' làimhseachadh mòran dhàta, feumar uachdar iomchaidh a shuidheachadh aig an taobh leughaidh no an dàta a chòdachadh ann am pàirtean. Chan eil an t-uachdar a' cur crìoch air ach na colbhan a thathar a' de-chòdachadh gu dligheach sa fhrèam. Thèid luachan àbhaisteach airson raointean a tha a dhìth a chruthachadh le còd ionadail; feumaidh an neach-gairm cosgais agus iomlan cuimhne an toraidh a stiùireadh fa leth.

## Prìomh dhealbhadh

- Lùbte-beag dearbhach: thèid àireamhan slàn is àireamhan deàrrsach uile a shreathachadh a rèir òrdugh lùbte-beag is leud-bhìt seasmhach; chan eil an sruth bhith-bhìcean a thèid a ghineadh an urra ri òrdugh bhith-bhìcean no leud-puingear an àrd-ùrlair.
- Stòradh colbhach is sgoltadh plèana bhith-bhìcean: thèid raointean le an aon ainm a chruinneachadh còmhla; thèid àireamhan slàn (às dèidh foillseachadh bun-loidhne a’ fhrèim) agus àireamhan deàrrsach a sgoltadh a rèir plèanaichean bhith-bhìcean èifeachdach, gus co-dhàimh ionadail a mheudachadh airson `zlib` agus `zstd`.
- Sreathachadh colbhach inbheach: taghaidh plèanaichean bhith-bhìcean modh a rèir sgaoileadh nan luachan — luachan seasmhach, pacadh leud-bhìt, leasachadh exception `PFOR`, no sianal tùsail; airson colbhan teacsa, taghaidh iad eadar luachan seasmhach, clàran air an roinn a rèir ìre agus sliotan tùsail a rèir bunait.
- Sgaradh phrìomh-ghnìomhan vector: thèid coileanaidhean vector a tha an urra ris an ailtireachd a chruinneachadh ann an trait iomaill aon-ghnèitheach a-staigh; thèid ailtireachdan lùbte-beag a chur gu slighe SIMD, agus thèid ailtireachdan eile agus fad-tail a thilleadh gu coileanadh scalar.
- Dearbhadh coileanta de-chòdachaidh: a rèir riaghailtean cinnteach, dèan dearbhadh air deireadh a' fhrèim, LEB128 àbhaisteach, dà-ghluasad comharra neo-nollag nan nòd, crìochan nan colbh, baitan neoni neo-chleachdte aig deireadh colbhan brùthte, luachan sgaraidh earrann

## Mion-fhiosrachadh mu dheuchainn coileanaidh

${ ./bench/detail.md }
