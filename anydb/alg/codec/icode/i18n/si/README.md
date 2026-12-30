# icode

Rust සහ JavaScript සඳහා කොට්ඨාසාකාර ද්විමානීය සිද්ධාන්තිකරණ පුස්තකාලය.

Rust පාර්ශ්වයට `serde` ධාවනයක් අවශ්‍ය නොවේ; `icode::Encode` සහ `icode::Decode` derive macros මගින් encode/decode implementations ලබා ගනී; JavaScript පාර්ශ්වයට [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) මගින් encode/decode සහ static code generation ලබා දෙන අතර, Rust පාර්ශ්වයේ wire format සමඟ interoperable වේ.

Outputs deterministic little-endian encoding format භාවිතා කරයි; විවිද architectures සහ byte-order machines වලින් consistent byte streams නිපදවයි.

එකම frame format යටතේ, struct එකේ අවසානයට default value ඇති fields එකතු කළ පසු, පරාපුරු සහ නව structs එකිනෙකා කියවිය හැක. Rust හි `&str` මගින් input එකේ ඇති strings උරා ගත හැක.

පරාපුරු frame format එකෙන් upgrade කරන විට, පළමුව පරාපුරු decoder එකෙන් දත්ත කියවා, නව encoder එකෙන් නැවත encode කරන්න. Rust සහ JavaScript යන දෙතාර ද සමපාතව update කරන්න. පරාපුරු සහ නව formats එකම පවතියි විට, external version identifier එකක් මගින් decoder එක තෝරාගත යුතු අතර, අවසාන byte එකකින් පමණි format එක හඳුනා ගත නොහැක.

## Performance Benchmark

${ ./bench.md }

## Usage

### Rust

සම්පූර්ණයෙන් ක්‍රියාත්මක කළ හැකි කේතය [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) හි දැක්වේ.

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

// Default implement නොකරන types සඳහා, decoding විට fields miss වන විට `#[icode(default = ...)]` මගින් initialize කරයි.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// මුල් field order සහ types වෙනස් නොවන අතර, struct tail එකට new fields add කෙරේ පමණි.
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

// Container-level `#[icode(default)]` individually specify නොකළ fields සඳහා Default::default() default ලෙස භාවිතා කරයි.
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
  // 1. Structs සහ Enums සඳහා basic encode/decode, `icode::Encode` සහ `icode::Decode` derive කරයි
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

  // 2. Buffer reuse කර cross-call heap allocation අඩු කරයි
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. ශුන්ය-පිටපත් borrow decode `&'a str` ක්ෂේත්‍ර
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Struct tail field evolution bidirectional compatibility (nested structs ඇතුළුව)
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

Interfaces සහ derive attributes විස්තර:

- `encode` / `decode`: Single-pass serialization සහ deserialization entry points.
- `Buffer`: Cross-call internal column buffers සහ encoder state reuse කර, repeated memory allocation වලින් තොරවේ.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Derive macro generation සහිත encode/decode traits; default `derive` feature disable කළ විට core interfaces සහ manual implementations පමනක් compile වේ.
- `#[derive(icode::Encode, icode::Decode)]`: Named structs, tuple structs, unit structs සහ enums support කර, borrowed lifetime parameters සහිතව support කරයි.

### JavaScript

JavaScript පාර්ශ්වයට [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) මගින් encode/decode ලබා දෙන අතර, complete example [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) හි දැක්වේ.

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

// 1. Combinators මගින් directly columnar encoding සහ decoding කරයි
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

// 2. ව්‍යුහයේ අවසාන ක්ෂේත්‍ර පරිණාමය ද්විපාර්ශ්වික සුළුච්චතාව
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. ව්‍යාප්ත සැකිල්ල විනිමය (හිස් ප්‍රදේශ වාහක රහිත විචාරය නිරූපණය කරයි)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. සංඛ්‍යා විස්තරය මත අවශ්‍ය විට එකතු කරන JS en/decode ම෉ඩූල උපදේශනය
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

JavaScript ම෉ඩූල විස්තර:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js` — en/decode ක්‍රියාකාරීතා ස්වාධීන සංයෝජක ලෙස වෙන් කර ඇත; සංකර්ම, ටූප්ලි සහ විනිමය වාහක ආයතම ස්ථාන සැකිල්ල වලට සිතියම්ගත කර ඇති අතර, පැකරය සමඟ අවශ්‍ය විට ෂාකා ඉවත් කිරීමේ වර්ධනය සිදු කරයි.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js` — සංඛ්‍යාක වර්ග විස්තරය මත ස්ථිතික JS en/decode ම෉ඩූල උපදේශනය කරන අතර, `icode2js` වේදිකා අවදාන මගින් පරිමාණුකව නිකුත් කරයි.
- සම්පූර්ණ වර්ග ලැයිස්තුව, දෝෂ කේත සහ කේත උපදේශනය විස්තර [icode.js ඡේද්‍ය](https://atomgit.com/i18n-site/rs/tree/main/icode.js) බලන්න.

## ව්‍යුහ අභිවර්ධනය සහ සංයෝජනීයතාව

Structs fields position අනුව match කරයි. encode කර ඇති fields හි අනුපිළිවෙල, වර්ග සහ encode කරන ආකාරය වෙනස් නොකර, අවසානයට default value ඇති fields එකතු කිරීමෙන් cross-version කියවීම සිදු කළ හැක. මෙම නීති nested structs සහ collections තුළ ඇති structs වලට ද අදාළයි.

- නව struct එක පරාපුරු දත්ත කියවන විට, නොමැති tail columns සඳහා default values පුරවයි. දැනට පැවතිය යුතු column එකක් truncated වූ විට error වක් ගනු ලැබේ.
- පරාපුරු struct එක නව දත්ත කියවන විට නොදනු tail columns skip කර, නැවත encode කරන විට එම columns නැත. Extended fields පවත්වා ගත යුතු විට, සම්පූර්ණ structure දන්නා program එකකින් නැවත ලිය යුතුය.
- එකම වර්ගයේ fields හි අනුපිළිවෙල මාරු කිරීමෙන් අර්ථය නිහඬව වෙනස් විය හැක. සාමාන්‍ය tuples සහ enum payloads වල ස්වාධීන struct boundary නොමැත; expand කරන විට struct wrapper එකක් භාවිතා කරන්න පුළුවන්. Multi-variant enums වල අවසානයට struct එකක් අඩංගු variant එකක් එකතු කර, නව variant count ශුන්‍ය වූ විට, පරාපුරු සහ නව versions දෙමුහුදු කියවීම සිදු කළ හැක; single-variant enum එකක් multi-variant enum එකක් බවට වෙනස් කිරීමෙන් tag column layout වෙනස් වන අතර, එය මෙහි ඇතුළත් නොවේ.
- Collections වල keys uniqueness පවත්වා ගන්න. කියවා අවසානයේ වෙනස් keys එකම value එකක් බවට එකතු වූ විට, `BTreeMap` සහ `BTreeSet` `Error::DuplicateKey` ආරි කරයි.

වින්‍යාස ගුණාංග විස්තර:

- `#[icode(default)]` (පදය): ව්‍යුහයේ අවසානයේ නව එකතු කළ පද නිමැද්දර කරයි; නොමැති විට `Default::default()` හඳවයි; මෙම ගුණාංගයෙන් පසු ඉවත් නොකළ පද ද `default` හෝ `skip` ලෙස නිමැද්දර කළ යුතුය.
- `#[icode(default)]` (ව්‍යුහය): වර්තමාන ව්‍යුහයේ වෙනම වින්‍යාස නොකළ හා ඉවත් නොකළ පද සඳහා `Default::default()` සක්‍රීය කරයි; පද වර්ගය `Default` ක්‍රියාකාරී කළ යුතුය.
- `#[icode(default = expression)]`: නොමැති fields සඳහා initialization expression එකක් නියම කරයි. `Default` implement නොකළ types සහ zero නොවන default values අවශ්‍ය අවස්ථා සඳහා පැහැදිලි. Expression එකේ `Self` මුල් struct හෝ enum වෙතින් නිල කරයි, `return` එම field එකේ initial value පමණි ආරි කරයි.
- `#[icode(skip)]`: මෙම පදයේ en/decode ක්‍රියාකාරීතාව අස්වැලයි; decode කිරීමේදී `Default::default()` මගින් පිරවයි; හෝ `#[icode(skip, default = ප්‍රකාශනය)]` සමඟ ආර්ථක අගයක් නිර්ණය කරයි.
- `#[icode(crate = මාර්ගය)]`: ඇසුරුම් crate මගින් `icode` නැවත එකතු කිරීමේදී මැක්‍රෝ ප්‍රසාරණ මාර්ගය නිර්ණය කරයි.

සම්පූර්ණ nested field එකක් නොමැති විට, ඔවුරුත් field එකේ initialization නීති අනුව object එක construct කරයි. උදාහරණයේ `EndpointV2` භාවිතා කරමින්, පවතින පරාපුරු endpoint එකකින් `port` නොමැති විට `8080` ලැබේ. endpoint එක සම්පූර්ණයෙන් නොමැති අතර ඔවුරුත් `#[icode(default)]` භාවිතා කළ විට, derived `EndpointV2::default()` port `0` බවට සකසයි.

## Frame Format

සෑම root value එකක්ම frame එකක් ලෙස encode වන අතර, ක්‍රමවත් columns දත්ත, pre-order struct metadata, සහ byte reverse order වලින් ලියන ලද metadata මුළු දිගය අඩංගු වේ. Metadata integers සහ packed column anomaly counts shortest unsigned LEB128 භාවිතා කරයි.

Struct nodes නොමැති විට, frame අවසානයේ `0` එකක් තවම ලියයි. උදා: `()` `[0]` ලෙස encode වේ, `7u8` `[7, 0]` ලෙස encode වේ. නව enum variant එකක් struct එකක් පළමු වරට introduce කරන විට, මෙම frame එකේ එය භාවිතා නොකළ විට, පවතින variants හි frame layout වෙනස් නොවේ.

Struct column groups element count ශුන්‍යයට වඩා වැඩි විට පමණි nodes emit කරයි; සුං collections, `Option::None`, සහ zero-count enum variants payload නොමි නිපදුනු නොමැති nodes ලියයි. Node එක මුලින් compact header `(field_count << 2) | (has_payload << 1) | has_descendants` ලියන අතර, අදාල flags 1 වූ විට පමණි non-zero payload byte count සහ non-zero descendant metadata byte count ලියයි. Field count එකේ `skip` ආන්දු වී ඇත, zero-byte fields ඇතුළත් වේ; descendant length එකේ ආන්දු node එක ඇතුළත් නොවේ.

ලියන fields සංඛ්‍යාව `w`, කියවන fields සංඛ්‍යාව `r`, අනිවාර්ය prefix දිග `p` ලෙස සලකනු ලේ.

- `w < p` විට decode reject කරයි.
- ඊට අමතරව, පළමු `min(w, r)` columns කියවයි. සෑම nested node එකක්ම මෙම නීතිය ස්වාධීනව අදාළ කරයි.
- `w <= r` විට, මෙම node එක තුළ payload සහ descendant metadata හරියටම exhaust විය යුතු අතර, ඉතිරි `r - w` fields default values භාවිතා කරයි.
- `w > r` විට, node boundaries අනුව නොදනු trailing content skip කරන අතර, නොදනු columns හි internal content parse නොකරයි.

මෙම නීතිය tree height අනුව verify කළ හැක. Leaf nodes field count මගින් common prefix නියම කරයි; column එකක් zero bytes භාවිතා කළත් එය පවතී ද නැත ද නිගමනය කළ හැක. Parent node එක child node header කියවූ පසු, දිග දෙක අනුව subtree එක slice කර, slice තුළ recursive decode කරයි. එබැවින්, child node එක tail columns කීයක් පුරවයි හෝ skip කරයි ද නොතකා, parent node එක subtree අවසානයෙන් එළඹෙන sibling column කියවයි. සෑම visited node එකක්ම වරක් පමණි කියවන අතර, නොදනු subtree skip කරන වේලාව subtree ආකාරයෙන් ස්වාධීනයි.

මෙම ගරාන්ටි input frame එක valid වීම සහ දෙපාර්ශවය common prefix එක එකඟ වීම අවශ්‍යයි. Frame එක field names සහ types භාර නොදරයි, එම නිසා same-width fields reorder කිරීම automatically හඳුනා ගත නොහැක, නොදනු tail columns හි internal semantics validate කිරීමට ද නොහැක.

## Column Validation

- Bit-packed columns වල සෑම delta එකක්ම `base + delta <= 255` සපුරාලිය යුතු අතර, අවසාන byte එකේ භාවිතා නොකළ high bits ශුන්‍ය විය යුතුය. Decoder එක bit width මගින් column මුළුමනින්ම overflow නොවන බව පළමුව ඉටහන් කළ හැක, එසේ නොකළ විට item by item check කරයි.
- `PFOR` circular window භාවිතා කරයි. `d = (value - base) mod 256` ලෙස ගනු ලේ. `d < 15` විට, nibble එකට `d` සරලව ලියා ඇත. අනෙක් values සඳහා marker `15` ලියන අතර, මුල් bytes marker අනුපිළිවෙලෙන් escape table එකට ගබඩා කරයි. Markers සහ table entries එකිනෙකා එක-ට-එකක් ලෙස අදාළ විය යුතුය.
- Length columns auxiliary column එකේ length values සඳහා `255` marker භාවිතා කරයි. පළමුව සෑම auxiliary value එකක්ම `255` ට වඩා හෝ සමාන බව check කර, ඊට පසු total length upper limit check කරයි.
- String dictionary එක මුලින් සෑම entry එකේම UTF-8 encoding validate කර, ඊට පසු duplicate check කරයි. Hash එකම වූ candidate entries byte by byte සසඳයි. New indices `0` සිට first appearance අනුව වර්ධනය වන අතර, දැන දුටු indices නැවත භාවිතා කළ හැක. Decode කරන විට, row-wise index check කර, එම row හි byte count එකතු කර limit check කර, අවසානයේ සෑම entry එකක්ම භාවිතා වූ බව තහවුරු කරයි.
- Encoder sampling මත compression method තෝරාගත හැක. Decoder complete data හෝ provable bounds මත පමණි validity නිගමනය කරයි.

## Decode Limits

`decode` සහ `Buffer::decode` default වශයෙන් column-wise expanded length limit කරයි, default value `DEFAULT_LIMIT` (`2^24`) වේ. Collections එකම column එකේ සියලු rows හි element මුළු සංඛ්‍යාව අනුව ගණනය කරයි, fixed-length arrays expanded element count අනුව, strings expanded UTF-8 byte මුළු අගය අනුව. Compression ratio limit එකට බලපෑම් නොකරයි.

`decode_with_limit(raw, max_len)` සහ `Buffer::decode_with_limit(raw, max_len)` මෙම call එකට පමණි adjust කරයි. 64-bit platforms වල `0..=2^30-1` specify කරන්න පුළුවන්, 32-bit platforms වල අධිකම `2^27-1` වන අතර, range වෙන් කළ විට `Error::Len` ආරි කරයි. Encoding විට default decode limit apply නොකරයි. විශාල batch දත්ත සැකසන විට, reading end එකේ සැලලි limit එකක් සකසන්න හෝ batch-wise encode කරන්න. Limit එක frame එකේ actually decode වන columns පමණි constraint කරයි. නොමැති fields හි default values local code මගින් construct කරන අතර, caller එක එයේ overhead සහ results හි total memory usage වෙන වෙනම control කළ යුතුය.

## මූලික නිර්මාණය

- නිර්ණේය කුඩා-අගය අනුපිළිවෙල: සියලුම පූර්ණ සංඛ්‍යා සහ චලමාල සංඛ්‍යා ස්ථිර කුඩා-අගය අනුපිළිවෙල සහ අංක විශාලත්ව පිහිටුවීමෙන් en/decode කරයි; නිපදවන තන්තු දෘශ්‍යය තීරුක අනුපිළිවෙල සහ අනුශීලක දිග මත පරිමාණව නොවේ.
- තීරුක ගබඩා කිරීම සහ තන්තු තල විසන්ධනය: එකම නාමයේ පද සම්බන්ධීකරණයෙන් ගබඩා කර ඇත; පූර්ණ සංඛ්‍යා (ෆ්‍රේම මූලික අඩවීමෙන් පසු) සහ චලමාල සංඛ්‍යා ඵලදායී තන්තු තල වලට විසන්ධනය කර ඇති අතර, `zlib` සහ `zstd` සඳහා ස්ථානීය සම්බන්ධතාවය වර්ධනය කරයි.
- අනුවර්තී තීරු en/decode: තන්තු තල අගය ව්‍යාප්තයට අනුව නියතය, අංක ප්‍රමාණ ඇසුරුම් කිරීම, `PFOR` අපේක්ෂා patch හෝ මූලික පථ තෝරා ගනී; අකුරු තීරු මූලික සංඛ්‍යාවට අනුව නියතය, භාගාංශ දේවචනා සහ මූලික ඡේද පථ අතර මාරු කරයි.
- සංයුත මූලික ඊයා ඊයාව: ව්‍යුහ-සම්බන්ධ සංයුත ක්‍රියාකාරීතා අන්තර්ගත එකම ලේ trait තුළ ඒකාබද්ධ කර ඇත; කුඩා-අගය ව්‍යුහය SIMD පථයට හැරවයි, ඉතිරි ව්‍යුහ සහ අවසාන දිග ලක්ෂ්‍ය ක්‍රියාකාරීතාවට ආපසු යයි.
- Decode complete validation: frame tail, canonical LEB128, node non-zero flag bijection, column boundaries, compressed columns හි tail unused zero-padded bits, enum discriminant values, සහ UTF-8 validity deterministic rules අනුව validate කරයි.

## ඵලදායීත්ව අගය කිරීම විස්තර

${ ./bench/detail.md }
