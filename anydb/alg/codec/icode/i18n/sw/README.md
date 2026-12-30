# icode

Maktaba ya usimbuaji wa binary wa safu kwa ajili ya Rust na JavaScript.

Upande wa Rust hauhitaji kutegemea `serde`; utekelezaji wa usimbuaji na utafsiri hutolewa kwa `icode::Encode` na `icode::Decode` zinazotumika kama macro za derive; upande wa JavaScript hutolewa na [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ambao hutoa usimbuaji, utafsiri na uzalishaji wa msimbo wa static, huku umbo la safu likiwa linganifu na upande wa Rust.

Matokeo hutumia umbo la usimbuaji la little-endian lenye uthabiti; mashine zenye miundo na mpangilio tofauti wa byte huzalisha mtiririko uleule wa byte.

Chini ya fomati ileile ya fremu, baada ya kuongeza uga wenye thamani chaguo-msingi mwishoni mwa muundo, miundo ya zamani na mpya yanaweza kusoma data ya kila moja. Rust inaruhusu kukopa mfululizo wa herufi katika ingizo kwa kutumia `&str`.

Wakati wa kupandisha kutoka muundo wa fremu wa zamani, kwanza tumia dekoda ya zamani kusoma data iliyojengwa, kisha tumia enkodea mpya kuandika upya. Sasisha Rust na JavaScript pamoja. Ukigundana na muundo wa zamani na mpya pamoja, tumia kiashiria la toleo la nje kuchagua dekoda; usitumie bit ya mwisho tu kutambua muundo.

## Tathmini ya utendaji

${ ./bench.md }

## Matumizi

### Rust

Mfano kamili unaoweza kutekelezwa unapatikana katika [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Kwa aina ambazo hazina utekelezaji wa Default, ukosefu wakati wa utafsiri huanzishwa kwa `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Orodha na aina za safu zilizopo hazibadilishwi; safu mpya huongezewa mwishoni mwa muundo pekee.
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

// `#[icode(default)]` ya kiwango cha kontena hufanya `Default::default()` iwe thamani ya kawaida kwa safu ambazo hazijapangwa kipekee.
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
  // 1. Usimbuaji na utafsiri wa msingi wa miundo na enum, kwa kutumia derive ya `icode::Encode` na `icode::Decode`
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

  // 2. Kutumia tena Buffer ili kupunguza ugawaji wa heap katika mialiko mbalimbali
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Utafsiri wa kukopa bila nakili kwa safu za `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Uendelezaji wa safu mwishoni mwa muundo wenye utangamano wa pande mbili (huku ukihujumuisha miundo iliyofungamanishwa)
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

Maelezo ya API na sifa za derive:

- `encode` / `decode`: Nyanja za kuanzia za usimbuaji na utafsiri wa mara moja.
- `Buffer`: Hutumia tena buffer ya ndani ya safu na hali ya msimbuaji katika mialiko mbalimbali, ili kuepuka kugawia kumbukumbu tena na tena.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Inaunga mkono trait za usimbuaji na utafsiri zinazozalishwa kwa macro za derive; sifa ya default `derive` inapozimwa, ni API za msingi na utekelezaji wa mikono tu huandikwa.
- `#[derive(icode::Encode, icode::Decode)]`: Inaunga mkono miundo yenye majina, miundo ya tuple, miundo ya unit na enum, pamoja na vigezo vya maisha vya kukopa.

### JavaScript

Upande wa JavaScript hutoa usimbuaji na utafsiri kupitia [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); mfano kamili unapatikana katika [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Kutumia makombineta moja kwa moja kufanya usimbuaji na utafsiri wa safu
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

// 2. Uendelezaji wa safu mwishoni mwa muundo wenye utangamano wa pande mbili
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum ya array yenye nafasi tupu (nafasi tupu inawakilisha tofauti zisizo na payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Kuzalisha moduli za JS za usimbuaji na utafsiri zinazoungwa mkono kwa kutegemea maelezo ya aina za thamani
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

Maelezo ya moduli za JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Usimbuaji na utafsiri hutenganishwa kuwa makombineta tofauti; payload ya miundo, tuple na enum zote hupangwa kuwa array za nafasi, kisha hupunguzwa kwa uhitaji kwa kutumia packer.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Huzalisha moduli za static za JS za usimbuaji na utafsiri kwa kutumia maelezo ya aina za thamani, kisha `icode2js` ya mstari wa amri huzitoa kwa wingi.
- Orodha kamili ya aina, misimbo ya makosa na maelezo ya uzalishaji wa msimbo zinatapatikana katika [dokumenti ya icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Uendelezaji na utangamano wa miundo

Miundo inalinganisha uga kwa nafasi. Udumishe mpangilio, aina na mbinu ya ukodishaji ya uga uliokodishwa tayari bila kubadilisha; kuongeza uga wenye thamani chaguo-msingi

- Muundo mpya unaposoma data ya zamani, hujaza chaguo-msingi tu kwa nguzwa za mwisho zisizo po. Nguzwa zilizoelezwa kuwepo zinakatiswa inapovutwa, matokeo ni kosa.
- Muundo wa zamani unaposoma data mpya hupita nguzwa za mwisho zisizojulikana, na wakati wa kuandika upya hutoa nguzwa hizi. Ukahitaji kuhifadhi sehemu za kuongezeka, programu inayojua muundo kamili ndiyo isisome.
- Kubadilisha mpangilio wa sehemu za aina sawa kunaweza kubadilisha maana kimya-mkimya. Tumi na mzigo wa enum hawana mipaka ya muundo tofauti; wakati wa kuongezeka, muundo unaweza kutumiwa kuwaza. Enum yenye aina nyingi inaposongwa kwa aina yenye muundo mwishoni na idadi ya aina mpya ni sifuri, toleo za zamani na mpya zinaweza kusoma kwa kila mwelekeo; enum yenye aina moja inayozidishwa kuwa enum yenye aina nyingi inabadilisha mpangilio wa nguzwa ya lebo, si katika orodha hii.
- Hifadhi unicita ya vidokezi vya seti. Ukisoma na vidokezi tofauti vikijimwiwa kuwa thamani moja, `BTreeMap` na `BTreeSet` hurejea `Error::DuplicateKey`.

Maelezo ya sifa za usanidi:

- `#[icode(default)]` (kwa safu): Huashiria safu mpya iliyoongezwa mwishoni mwa muundo; ikiwa haipo, `Default::default()` huitwa. Safu zisizopitwa zilizofuata sifa hii pia lazima ziangazwe `default` au `skip`.
- `#[icode(default)]` (kwa muundo): Hufanya `Default::default()` iwe thamani ya kawaida kwa safu zote za muundo huu ambazo hazijapangwa kipekee wala kupitwa; aina za safu hizo lazima zitekeleze `Default`.
- `#[icode(default = expression)]`: Inaainisha mlinganyo wa kuanzisha kwa sehemu isiyopo, inatumika kwa aina zisizoteleza `Default` au hali zinahitaji chaguo-msingi lisilo sifuri. `Self` katika mlinganyo inashauri muundo asili au enum, `return` inarejea thamani ya mwanzo ya sehemu hiyo pekee.
- `#[icode(skip)]`: Hupuuza usimbuaji na utafsiri wa safu hiyo; wakati wa utafsiri, `Default::default()` hutumiwa kujazisha thamani, au `#[icode(skip, default = usemelezi)]` inaweza kutumiwa kubainisha thamani ya kuanzisha.
- `#[icode(crate = njia)]`: Hutoa njia ya upanuzi wa macro inapotumia crate iliyofungwa kutoa `icode` upya.

Ukikosa sehemu kamili ya ndani, tumia kanuni za kuanzisha za sehemu ya nje kujenga object. Kwa mfano, `EndpointV2` katika mswa, ukisoma mipaka ya zamani iliyojengwa na kukosa `port`, utapata `8080`. Ukikosa sehemu ya mipaka yote na upande wa nje ukitumia `#[icode(default)]`, `EndpointV2::default()` iliyotengenezwa itaweka port kuwa `0`.

## Muundo wa Fremu

Kila thamani ya mzizi huandikwa kama fremu moja, ikihifadhi kwa mpangilio: data ya nguzwa, metadata ya muundo iliyopangwa kwa mfululizo wa mbele, na jumla ya urefu wa metadata iliyoandikwa kwa mpangilio wa kurudishia kwa byte. Namba za metadata na idadi ya makosa ya nguzwa zilizopakishwa zinatumia LEB128 isiyo na ishara yenye urefu mfupi zaidi.

Ikihamu muundo haipo kati ya fremu, `0` bado huandikwa mwishoni. Kwa mfano, `()` huandikwa kama `[0]`, `7u8` huandikwa kama `[7, 0]`. Hata aina mpya ya enum inayotaja muundo kwa mara ya kwanza, ikizingatia fremu hii hakitumii, mpangilio wa fremu ya aina zilizopo unabaki kuwa bado.

Kikundi cha nguzwa za muundo hukitaja tu ki idadi ya vipengele ikuwa zaidi ya sifuri; seti tupu, `Option::None`, na aina ya enum yenye idadi ya sifuri hazitengenezi mzigo wala kuandika nodi. Nodi huanza kuandika kichwa kifupi `(idadi ya sehemu << 2) | (zina mzigo << 1) | zina watu wa baadae`, kisha tu inaposhiriki alama zinazolingana ikuwa 1 huliandika idadi ya byti za mzigo zenye thamani isio sifuri na idadi ya byti za metadata za baadae zenye thamani isio sifuri. Idadi ya sehemu inaweka `skip` nje, inajumuisha sehemu zenye byati sifuri; urefu wa baadae haujumui nodi ya sasa.

Acha idadi ya sehemu za kuandika iwe `w`, idadi ya sehemu za kusoma iwe `r`, na urefu wa mfululizo wa lazima iwe `p`.

- Ikiwa `w < p`, kufuta hutikwa.
- Ikiwa si hivyo, soma nguzwa za kwanza `min(w, r)`. Kila nodi ya ndani hutumia kanuni hii kwa upeketi.
- Ikiwa `w <= r`, mzigo na metadata za baadae ndani ya nodi hii lazili zitumike kwa kikomo, sehemu zilizobaki `r - w` zinatumiwa chaguo-msingi.
- Ikiwa `w > r`, ruka mwisho usiostahimilika ukitumia mipaka ya nodi, usifungue maudhari ya ndani ya nguzwa zisizojulikana.

Kanuni hii inaweza kuthibitishwa kwa urefu wa mti. Nodi ya miale inajibu mfululizo wa mbele wa pamoja kwa idadi ya sehemu, hata nguzwa inachukua byati sifuri inaweza kutambuliwa ukweli wa kuwepo. Nodi ya baba inaposoma kichwa cha nodi ya mtoto, kwanza ikata mti ndani kwa urefu mbili, kisha ikifunga ndani ya kipindo hicho kwa rekurshini. Kwa hivyo, jamaishi ya nguzwa za mwisho zilizokamilika au zilirukwa, nodi ya baba inasoma nguzwa ya ndugu inayofuata kutoka mwishoni wa mtiba. Kila nodi iliyotajwa inasomwa mara moja, muda wa kuruka mtiba isiyojulikana hauhusiani na ukubwa wa mtiba.

Dhamini hii inahitaji fremu ya ingizo iwe thabiti, na pandi zote mbili zikubaliane mfululizo wa mbele wa pamoja. Fremu haitumi jina la sehemu na aina, haitambui kwa utendaji kubadilisha mpangilio wa sehemu zenye urefu sawa, wala kutia thubutu maana ya ndani ya nguzwa za mwisho zisizojulikana.

## Uthibitisho wa Nguzwa

- Kila ongezeko la nguzwa iliyoandaliwa kwa biti lazili kulinda `base + delta <= 255`, na vitu vya juu vilivyotumika katika byati ya mwisho lazili zibe sifuri. Dekoda inaweza kwanza kuthibitisha kwa upana wa biti kwamba nguzwa yote haijawazu, vinginevyo ukichunguza kwa kila kipengele.
- `PFOR` hutumia dirisha la mzunguko. Acha `d = (value - base) mod 256`. Ikiwa `d < 15`, nusu-byati lazili kuumiza `d` moja kwa moja. Thamani nyingine ziumize alama `15`, byati asilia hukumbishwa kwa mpangilio wa alama katika jedwali la kutoka. Alama na vitu vya jedwali lazili kufanana moja kwa moja.
- Nguzwa ya urefu hutumia `255` kumweka urefu ulioandaliwa katika nguzwa ya msaada. Kwanza kichunguza kwamba kila thamani ya msaada ni angalau `255`, kisha kichunguze kikomo cha urefu mzima.
- Kamusi ya sarufu kwanza huthibitisha ufungaji wa UTF-8 wa kila kitu, kisha kutafuta ripiti. Vitu vya msingi vilivyo sawa kwa hashi hulinganishwa kwa byati kwa byati. Nambari mpya huwaanzishwa kwa `0` na kuongezeka kwa mpangilio wa kuonekana kwa kwanza; nambari zilizotajwa zinaweza kurudi. Wakati wa kufuta, kila mstari kwanza kichunguze nambari, kisha kijiwelesha idadi ya byati ya mstari huo na kichunguze kikomo, mwishoni kuthibitisha kwamba vitu vyote vimetumika.
- Enkodea inaweza kuchagua njia ya kuchanika kulingana na sampuli. Dekoda inategemea data kamili au mipaka inayoweza kuthibitishwa tu kujibu uhalali.

## Vikomo vya Kufuta

`decode` na `Buffer::decode` kwa chaguo-msingi hukata urefu wa kufungua kwa nguzwa, chaguo-msingi ni `DEFAULT_LIMIT` (`2^24`). Seti inahesabiwa kwa jumla ya vipengele vya mistari yote katika nguzwa ileile, array yenye urefu imara inahesabiwa kwa idadi ya vipengele baada ya kufungua, sarufu inahesabiwa kwa jumla ya byati za UTF-8 baada ya kufungua. Kiasi cha kufyonza hakiongezi kikomo.

`decode_with_limit(raw, max_len)` na `Buffer::decode_with_limit(raw, max_len)` huathiri utumia huu tu. Jukwaa la biti 64 linaweza kufanya `0..=2^30-1`, jukwaa la biti 32 kikuu ni `2^27-1`, kwa nje ya mpaka inarejea `Error::Len`. Wakati wa kuandika, kikomo cha kufuta cha chaguo-msingi hakutumiki. Wakati wa kufanya kazi na data nyingi, laziki kweka kikomo cha kutosha upande wa kusoma au kuandika kwa makundi. Kikomo kinazingatia tu nguzwa zinazofutwa kwa ukweli ndani ya fremu. Chaguo-msingi cha sehemu zisizo po hutengenezwa na msimbo wa ndani, mtumiaji laziki kudhibiti gharama yake na ukubwa wa kumbukumbu ya matokeo kwa utengano.

## Muundo wa msingi

- Little-endian yenye uthabiti: Nambari zote kamili na za nukta-sababu husimbwa kwa mpangilio thabiti wa little-endian na upana wa bit, hivyo mtiririko wa byte unaotolewa hautegemei mpangilio wa byte wala upana wa pointer wa jukwaa.
- Uhifadhi wa safu na kugawanya data katika tambarare za byte: Safu zenye jina lifufulizo huhifadhiwa pamoja; nambari kamili (baada ya kutoa thamani ya msingi ya fremu) na nambari za nukta-sababu hugawanywa katika tambarare za byte zenye maana, jambo linaloboresha uhusiano wa karibu kwa `zlib` na `zstd`.
- Usimbuaji wa safu unaobadilika: Tambarare za byte huchagua mbinu kulingana na usambazaji wa thamani—thamani thabiti, upakaji wa upana wa bit, marekebisho ya hitilafu ya `PFOR` au njia ya awali; safu za string huchagua kati ya thamani thabiti, dikshinari ya viwango na njia ya awali ya vipande kulingana na msingi.
- Kutenganisha vitendaji vya msingi vya vekta: Utekelezaji wa vekta unaotegemea miundo hukusanywa katika trait moja ya ndani ya msingi; miundo ya little-endian haelekezwa kwenye njia za SIMD, huku miundo mingine na urefu wa mwisho ukirudi kwenye utekelezaji wa scalar.
- Uthibitisho kamili wa kufuta: kuthibitisha kwa kanuni za uhakika mwisho wa fremu, LEB128 sanifu, uhusiano wa moja kwa moja wa alama za nodi zisio sifuri, mipaka ya nguzwa, vitu vya juu vilivyotumika vya nguzwa zilizochanikwa, na uhalali wa thamani ya kutoa enum na UTF-8.

## Maelezo ya kina ya tathmini ya utendaji

${ ./bench/detail.md }
