# icode

Rust နှင့် JavaScript အတွက် ကော်လံပုံစံ ဘိုင်နာရီ စီးရီးယိုကေးရှင်း ဂွန်လမ်း။

Rust အပိုင်းတွင် `serde` မှာမဝီရော `icode::Encode` နှင့် `icode::Decode` မှတဆင့် encode/decode ကို derive လုပ်သည်။ JavaScript အပိုင်းတွင် [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ကနေ encode/decode နှင့် static code generation ကို ပံ့ပိုးပေးပြီး Rust အပိုင်း၏ wire format နှင့် ကူးပြောင်းရသုံးနိုင်သည်။

ထုတ်လုပ်ရslt သည် သေချာသော little-endian encoding format ကို အသုံးပြုပြီး architecture နှင့် byte order မတူသော machine များမှ တူညီသော byte stream ကို ထုတ်လုပ်သည်။

တစ်ခုတည်းသော frame format တွင် struct ၏ နောက်ဆုံးပိုင်းသို့ default value ပါသော field များကို ထပ်မံထည့်သွင်းပြီးနောက် အဟောင်းနှင့် အသစ် struct များအကြား အပြန်အလှန် ဖတ်ရှုနိုင်သည်။ Rust သည် `&str` ဖြင့် input ထဲမှ string များကို borrow ချက်ခေါ်နိုင်သည်။

အဟောင်း frame format မှ အသစ်သို့ upgrade လုပ်ရာတွင် ဦးစွာ အဟောင်း decoder ဖြင့် ရှိပြီးသား data ကို ဖတ်ပြီး နောက်သို့ အသစ် encoder ဖြင့် ပြန် encode လုပ်သည်။ Rust နှင့် JavaScript နှစ်ဖက်စလုံးကို တစ်ပြိုင်နက် တူညီအောင် update လုပ်ရမည်။ အဟောင်းနှင့် အသစ် format နှစ်ခု တွဲဖက်တည်ရှိနေစဉ်တွင် ပြင်ပ version identifier ဖြင့် decoder ကို ရွေးချယ်ရမည်ဖြစ်ပြီး နောက်ဆုံး byte တစ်ခုတည်းအပေါ်အခြေခံ၍ format ကို ဆုံးဖြတ်၍မရပါ။

## Performance Benchmark

${ ./bench.md }

## Usage

### Rust

ပြည့်စုံပြီး လည်ပတ်နိုင်သော ကုဒ်ကို [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) တွင် တွေ့နိုင်သည်။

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

// `Default` မ implement ထားသော types များအတွက် decode တွင် မရှိသည့်အခါ `#[icode(default = ...)]` ဖြင့် initialize လုပ်သည်။
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// မူလ field order နှင့် type များကို မပြောင်းလဲဘဲ struct နောက်ဆုံးတွင်သာ အသစ် field များကို ထည့်သွင်းသည်။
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

// Container-level `#[icode(default)]` သည် individually မ specify ထားသော fields အတွက် အလိုအလျောက် `Default::default()` ကို အသုံးပြုသည်။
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
  // 1. Struct နှင့် enum ၏ အခြေခံ encode/decode၊ `icode::Encode` နှင့် `icode::Decode` ကို derive လုပ်သည်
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

  // 2. Buffer ကို reuse လုပ်ပြီး cross-call heap allocation ကို လျှော့ချသည်
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-copy borrow decode ဖြင့် `&'a str` field များကို decode လုပ်သည်
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Struct နောက်ဆုံး field များ၏ evolution သည် bidirectional compatible (nested struct များအပါအဝင်)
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

Interface နှင့် derive attribute များ၏ ဖော်ပြချက် -

- `encode` / `decode` - တစ်ကြိမ်သား serialize နှင့် deserialize အတွက် entry point။
- `Buffer` - အကြိမ်များစွာ ကြားတွင် internal column buffer နှင့် encoder state ကို reuse လုပ်ပြီး memory allocation ထပ်ခါထပ်ခါ ဖြစ်နေမှုကို တားဆီးသည်။
- `Encode` / `Decode<'a>` / `DecodeOwned` - derive macro ဖြင့် generate လုပ်သော encode/decode trait များ။ default `derive` feature ကို disable လျှင် core interface နှင့် manual implementation များကိုသာ compile လုပ်သည်။
- `#[derive(icode::Encode, icode::Decode)]` - named struct, tuple struct, unit struct နှင့် enum များကို support လုပ်ပြီး borrow lifetime parameter ပါသော များကိုလည်း support လုပ်သည်။

### JavaScript

JavaScript အပိုင်းတွင် [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) မှ encode/decode ကို ပံ့ပိုးပေးပြီး ပြည့်စုံသော example ကို [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) တွင် ကြည့်ရှုနိုင်သည်။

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

// 1. Combinators ကို တိုက်ရိုက် အသုံးပြု၍ columnar encode နှင့် decode လုပ်သည်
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

// 2. Struct နောက်ဆုံး field များ၏ evolution သည် bidirectional compatible
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparse array enum (hole များသည် payload မပါသော variant ကို ညွှန်းဆိုသည်)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Numeric description မှ အလိုအလျောက် import သင့်သော JS encode/decode module များကို generate လုပ်သည်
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

JavaScript module များ၏ ဖော်ပြချက် -

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js` - encode/decode ကို independent combinator များအဖြစ် ခွဲထုတ်ထားပြီး struct, tuple နှင့် enum payload များကို အားလုံး positional array အဖြစ် map လုပ်ကာ bundler ၏ on-demand tree-shaking နှင့် တွဲဖက် အတိုင်းအတာ များကို ပြင်ဆင်သည်။
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js` - numeric type description မှ static JS encode/decode module များကို generate လုပ်ပြီး command-line `icode2js` မှ batch output လုပ်သည်။
- ပြည့်စုံသော type list, error codes နှင့် code generation ဖော်ပြချက်များကို [icode.js documentation](https://atomgit.com/i18n-site/rs/tree/main/icode.js) တွင် ကြည့်ရှုနိုင်သည်။

## Struct Evolution နှင့် Compatibility

Struct များသည် field များကို position အလိုက် match လုပ်သည်။ encode ပြီးသား field များ၏ sequence၊ type နှင့် encoding method များကို မပြောင်းလဲဘဲ နောက်ဆုံးပိုင်းသို့ default value ပါသော field များကို ထပ်မံထည့်သွင်းခြင်းဖြင့် ဗားရှင်းကြား ဖတ်ရှုနိုင်သည်။ ဤ rule သည် nested struct များနှင့် collection များအတွင်းရှိ struct များအပေါ်တွင်လည်း အသုံးပြုနိုင်သည်။

- အသစ် struct က အဟောင်း data ကို ဖတ်ရာတွင် မရှိသော နောက်ဆုံး column များအတွက် default value သာ ဖြည့်သွင်းသည်။ ကြိုတင်ကြေညာထားသော column ကို truncate လုပ်ပါက error ပြန်ပို့သည်။
- အဟောင်း struct က အသစ် data ကို ဖတ်ရာတွင် မသိသေးသော နောက်ဆုံး column များကို skip လုပ်ပြီး ပြန် encode လုပ်သည့်အခါ ယင်း column များကို ဖယ်ရှားပစ်သည်။ extension field များကို ထိန်းသိမ်းလိုပါက ဖွဲ့စည်းပုံအပြည့်အစုံကို သိရှိသော program တစ်ခုက ပြန် write လုပ်ရမည်။
- တူညီသော type ရှိ field များ၏ sequence ကို လဲလှယ်ခြင်းသည် အဓိပ္ပာယ်ကို အသံမထွက်ဘဲ ပြောင်းလဲစေနိုင်သည်။ ပုံမှန် tuple များနှင့် enum payload များတွင် struct နယ်နိမိတ် သီးသန့်မရှိသဖြင့် extension လုပ်လိုပါက struct ဖြင့် wrap လုပ်နိုင်သည်။ multi-variant enum ၏ နောက်ဆုံးတွင် struct ပါဝင်သော variant တစ်ခုကို ထပ်မံထည့်ပြီး variant အသစ်၏ count ကို သုညအဖြစ် သတ်မှတ်ထားပါက ဗားရှင်းအဟောင်းနှင့် အသစ်တို့အကြား bidirectional ဖတ်ရှုနိုင်သည်။ single-variant enum ကို multi-variant enum အဖြစ် extension လုပ်ခြင်းသည် label column layout ကို ပြောင်းလဲစေသဖြင့် ဤ rule တွင် မပါဝင်ပေ။
- Collection ၏ key များကို ထပ်တလဲလဲမရှိစေရန် ထိန်းသိမ်းရမည်။ ဖတ်ရှုပြီးနောက် မတူညီသော key များသည် တစ်ခုတည်းသော value အဖြစ် ပေါင်းစည်းသွားပါက `BTreeMap` နှင့် `BTreeSet` တို့က `Error::DuplicateKey` ကို ပြန်ပို့သည်။

Configuration attribute များ၏ ဖော်ပြချက် -

- `#[icode(default)]` (field) - struct နောက်ဆုံးတွင် အသစ် ထည့်သွင်းသော field များကို ဖော်ပြပြီး မရှိသည့်အခါ `Default::default()` ကို ချိတ်ဆက်သည်။ ဤ attribute ပြီးနောက် skip မဟုတ်သော fields များလည်း `default` သို့မဟုတ် `skip` ဖြင့် မှတ်သားရမည်။
- `#[icode(default)]` (struct) - current struct တွင် individually မ configure ထားသော နှင့် skip မဟုတ်သော fields အားလုံးအတွက် `Default::default()` ကို unified enable လုပ်သည်။ field type များသည် `Default` ကို implement ထားရမည်။
- `#[icode(default = expression)]`：မရှိသော field များအတွက် initialization expression ကို သတ်မှတ်ပေးသည်။ `Default` ကို implement မထားသော type များ သို့မဟုတ် non-zero default value လိုအပ်သည့် အခြေအနေများတွင် အသုံးပြုနိုင်သည်။ expression အတွင်းရှိ `Self` သည် မူလ struct သို့မဟုတ် enum ကို ညွှန်ပြပြီး `return` သည် ယင်း field ၏ initial value ကိုသာ ပြန်ပို့သည်။
- `#[icode(skip)]` - ဤ field ၏ encode နှင့် decode ကို လျစ်လျင်ပြုသည်။ decode လုပ်သည့်အခါ `Default::default()` ဖြင့် fill လုပ်သည် သို့မဟုတ် `#[icode(skip, default = expression)]` ဖြင့် initial value ကို specify လုပ်နိုင်သည်။
- `#[icode(crate = path)]` - wrapper crate မှ `icode` ကို re-export လုပ်သည့်အခါ macro expansion path ကို specify လုပ်သည်။

nested field တစ်ခုလုံး မရှိပါက ပြင်ပ field ၏ initialization rule အတိုင်း object ကို ဖန်တီးသည်။ ဥပမာအားဖြင့် `EndpointV2` ကို စဉ်းစားကြည့်လျှင် ရှိပြီးသား endpoint အဟောင်းကို ဖတ်ရာတွင် `port` မရှိပါက `8080` ကို ရရှိမည်။ endpoint တစ်ခုလုံး မရှိဘဲ ပြင်ပတွင် `#[icode(default)]` ကို အသုံးပြုထားပါက derive သော `EndpointV2::default()` က port ကို `0` အဖြစ် သတ်မှတ်မည်။

## Frame Format

root value တစ်ခုစီကို frame တစ်ခုအဖြစ် encode လုပ်ပြီး column data၊ pre-order traversal ဖြင့် စီထားသော struct metadata နှင့် byte-reverse ဖြင့် ရေးထားသည့် metadata စုစုပေါင်း length တို့ကို အစဉ်လိုက် သိမ်းဆည်းသည်။ metadata integer များနှင့် packed column anomaly count တို့တွင် အတိုဆုံး unsigned LEB128 ကို အသုံးပြုသည်။

struct node မရှိပါက frame နောက်ဆုံးတွင် `0` တစ်ခုကို ထိရောက်ရေးရမည်။ ဥပမာအားဖြင့် `()` ကို `[0]` အဖြစ်၊ `7u8` ကို `[7, 0]` အဖြစ် encode လုပ်သည်။ ထည့်သွင်းထားသော enum variant အသစ်သည် struct ကို ပထမဆုံးအကြိမ် ပါဝင်စေသော်လည်း ယင်း frame တွင် အသုံးပြုထားခြင်းမရှိပါက existing variant များ၏ frame layout သည် မပြောင်းလဲဘဲ ဆက်လက်တည်ရှိမည်။

struct column group သည် element count သုညထက်ကြီးသောအခါသာ node ကို ထုတ်လွှတ်သည်။ empty collection၊ `Option::None` နှင့် သုည count ရှိ enum variant များသည် payload မထုတ်လွှတ်သကဲ့သို့ node တွင်လည်း မရေးသွင်းပေ။ node တွင် compact header `(field_count << 2) | (has_payload << 1) | has_descendants` ကို ဦးစွာရေးပြီးနောက် သက်ဆိုင်ရာ flag သည် 1 ဖြစ်သောအခါသာ non-zero payload byte count နှင့် non-zero descendant metadata byte count တို့ကို ရေးသွင်းသည်။ field count တွင် `skip` များကို မပါဝင်စေဘဲ zero-byte field များကိုတော့ ပါဝင်စေသည်။ descendant length တွင် လက်ရှိ node ကို မပါဝင်စေပေ။

write လုပ်သော field အရေအတွက်ကို `w`၊ read လုပ်သော field အရေအတွက်ကို `r`၊ မဖြစ်မနေလိုအပ်သော prefix length ကို `p` ဟု သတ်မှတ်ပါ။

- `w < p` ဖြစ်ပါက decoding ကို ငြင်းပယ်သည်။
- ထိုသို့မဟုတ်ပါက ပထမ `min(w, r)` column များကို ဖတ်ရှုသည်။ nested node တစ်ခုစီတွင် ဤ rule ကို သီးခြားအသုံးပြုသည်။
- `w <= r` ဖြစ်ပါက လက်ရှိ node အတွင်းရှိ payload နှင့် descendant metadata တို့သည် အတိအကျ အားလုံးသုံးစွဲပြီးဖြစ်ရမည်။ ကျန်ရှိသော `r - w` field များအတွက် default value များကို အသုံးပြုသည်။
- `w > r` ဖြစ်ပါက node နယ်နိမိတ်အတိုင်း မသိသေးသော နောက်ဆုံးပိုင်းကို skip လုပ်ပြီး မသိသေးသော column များ၏ အတွင်းပိုင်းအကြောင်းအရာကို parse မလုပ်ပေ။

ဤ rule ကို tree height အလိုက် verify လုပ်နိုင်သည်။ leaf node များသည် field count အပေါ် အခြေခံ၍ shared prefix ကို သတ်မှတ်နိုင်ပြီး column တစ်ခုသည် byte သုညသာ သုံးစွဲထားသော်လည်း ၎င်းတည်ရှိမှုကို ဆုံးဖြတ်နိုင်သည်။ parent node သည် child node ၏ header ကို ဖတ်ပြီးနောက် length နှစ်ခုအပေါ် အခြေခံ၍ subtree ကို ဖြတ်ထုတ်ပြီး ထို slice အတွင်းတွင် recursively decode လုပ်သည်။ ထို့ကြောင့် child node က နောက်ဆုံး column များစွာကို ဖြည့်စွက်စေစေ သို့မဟုတ် skip လုပ်စေစေ parent node သည် subtree ၏ နောက်ဆုံးမှစ၍ နောက်ထပ် sibling column ကို ဖတ်ရှုနိုင်သည်။ ဝင်ရောက်စစ်ဆေးသော node တစ်ခုစီကို တစ်ကြိမ်တည်းသာ ဖတ်ရှုပြီး မသိသေးသော subtree ကို skip လုပ်ရန် အချိန်က subtree ၏ size နှင့် မသက်ဆိုင်ပေ။

ဤ guarantee အတွက် input frame သည် valid ဖြစ်ရမည်ဖြစ်ပြီး နှစ်ဖက်စလုံးက shared prefix ကို ကြိုတင်သဘောတူထားရမည်။ frame တွင် field name နှင့် type များ ပါဝင်ခြင်းမရှိသဖြင့် width တူညီသော field များ၏ sequence လဲလှယ်မှုကို အလိုအလျောက် ခွဲခြားနိုင်ခြင်းမရှိသကဲ့သို့ မသိသေးသော နောက်ဆုံး column များ၏ အတွင်းပိုင်း semantics ကိုလည်း verify လုပ်နိုင်ခြင်းမရှိပေ။

## Column Validation

- bit-packed column တစ်ခုစီ၏ increment တိုင်းသည် `base + delta <= 255` ဖြစ်ရမည်။ နောက်ဆုံး byte ၏ အသုံးမပြုသော high bit များသည် သုညဖြစ်ရမည်။ Decoder သည် ဦးစွာ bit width အပေါ် အခြေခံ၍ column တစ်ခုလုံး overflow မဖြစ်မည်ဟု prove လုပ်နိုင်သည်။ မဖြစ်ပါက တစ်ခုချင်းစီ စစ်ဆေးနိုင်သည်။
- `PFOR` သည် circular window ကို အသုံးပြုသည်။ `d = (value - base) mod 256` ဟု သတ်မှတ်ပါ။ `d < 15` ဖြစ်ပါက half-byte ကို `d` အဖြစ် တိုက်ရိုက်ရေးသွင်းရမည်။ ကျန် value များကို marker `15` ဖြင့် ရေးသွင်းပြီး မူလ byte များကို marker အစဉ်အတိုင်း escape table တွင် သိမ်းဆည်းရမည်။ Marker များနှင့် table entry များသည် တစ်ခုနှင့်တစ်ခု one-to-one ဖြစ်ရမည်။
- length column သည် auxiliary column တွင် သိမ်းဆည်းထားသော length ကို `255` marker ဖြင့် သတ်မှတ်သည်။ ဦးစွာ auxiliary value တစ်ခုစီသည် အနည်းဆုံး `255` ဖြစ်ကြောင်း စစ်ဆေးပြီးနောက် total length ၏ upper bound ကို စစ်ဆေးသည်။
- string dictionary သည် entry တစ်ခုစီ၏ UTF-8 encoding ကို ဦးစွာ verify လုပ်ပြီးနောက် ထပ်တလဲလဲရှိမရှိ စစ်ဆေးသည်။ hash တူညီသော candidate entry များကို byte တစ်ခုချင်း နှိုင်းယှဉ်သည်။ ID အသစ်များကို `0` မှစ၍ ပထမဆုံးပေါ်လာသော sequence အလိုက် တိုးတက်သတ်မှတ်ပြီး ရှိပြီးသား ID များကို ထပ်တလဲလဲသုံးနိုင်သည်။ Decode လုပ်ရာတွင် row တစ်ခုစီအတွက် ID ကို ဦးစွာစစ်ဆေးပြီး ယင်း row ၏ byte count ကို စုစည်းစစ်ဆေးကာ upper bound ကို စစ်ဆေးသည်။ နောက်ဆုံးတွင် entry အားလုံးကို အသုံးပြုပြီးဖြစ်ကြောင်း အတည်ပြုရမည်။
- Encoder သည် sampling အပေါ် အခြေခံ၍ compression method ကို ရွေးချယ်နိုင်သည်။ Decoder သည် complete data သို့မဟုတ် provable bound များအပေါ်သာ အခြေခံ၍ validity ကို ဆုံးဖြတ်သည်။

## Decoding Limits

`decode` နှင့် `Buffer::decode` တို့သည် column တစ်ခုချင်းစီအတွက် expanded length ကို ကန့်သတ်ရန် ပုံမှန်အားဖြင့် `DEFAULT_LIMIT` (`2^24`) ကို အသုံးပြုသည်။ Collection များအတွက် တစ် column တည်းရှိ row အားလုံး၏ element စုစုပေါင်းအရေအတွက်ဖြင့် တွက်ချက်ပြီး fixed-length array များအတွက် expanded element count ဖြင့် တွက်ချက်သည်။ String များအတွက် expanded UTF-8 byte စုစုပေါင်းအရေအတွက်ဖြင့် တွက်ချက်သည်။ Compression ratio သည် limit အပေါ် သက်ရောက်မှုမရှိပေ။

`decode_with_limit(raw, max_len)` နှင့် `Buffer::decode_with_limit(raw, max_len)` တို့သည် လက်ရှိ call တစ်ခုတည်းအတွက်သာ limit ကို ပြောင်းလဲသည်။ 64-bit platform တွင် `0..=2^30-1` ကို သတ်မှတ်နိုင်ပြီး 32-bit platform တွင် အများဆုံး `2^27-1` ဖြစ်သည်။ range အပြင်ဘက်တွင် `Error::Len` ကို ပြန်ပို့သည်။ encode လုပ်ရာတွင် default decoding limit ကို အသုံးပြုခြင်းမရှိပေ။ data အမြောက်အမြားကို ကိုင်တွယ်ရာတွင် reading side တွင် လုံလောက်သော limit ကို သတ်မှတ်ရန် သို့မဟုတ် batch ချ၍ encode လုပ်ရန် လိုအပ်သည်။ Limit သည် frame အတွင်း တကယ် decode လုပ်သော column များကိုသာ ကန့်သတ်သည်။ မရှိသော field များ၏ default value များကို local code က ဖန်တီးသဖြင့် ခေါ်ဆိုသူက ၎င်းတို့၏ overhead နှင့် result ၏ စုစုပေါင်း memory usage ကို သီးသန့် ထိန်းချုပ်ရမည်။

## Core Design

- Deterministic little-endian - integer များနှင့် float များအားလုံး fixed little-endian order နှင့် bit-width layout ဖြင့် encode လုပ်ပြီး ထွက်လာသော byte stream သည် platform byte order နှင့် pointer width နှင့် ပတ်သက်မှု မရှိ။
- Columnar storage နှင့် byte-plane splitting - အမည်တူ field များကို continuous cluster အဖြစ် store လုပ်ပြီး integers (frame-base subtraction ပြီးနောက်) နှင့် floats ကို effective byte plane များအဖြစ် split လုပ်ကာ `zlib` နှင့် `zstd` အတွက် local correlation ကို မြှင့်တင်သည်။
- Adaptive column encoding - byte plane များသည် value distribution အရ constant, bit-width packing, `PFOR` exception patching သို့မဟုတ် raw channel ကို ရွေးချယ်သည်။ String column များသည် cardinality အရ constant, banded dictionary နှင့် raw slice channel များအကြား switch လုပ်သည်။
- Vector primitive isolation - architecture-specific vector implementation များကို internal unified core trait တွင် consolidate လုပ်ပြီး little-endian architecture များအတွက် SIMD path သို့ dispatch လုပ်ကာ ကျန် architecture များနှင့် tail length များအတွက် scalar implementation သို့ fallback လုပ်သည်။
- Decode completeness validation：deterministic rule များအတိုင်း frame tail၊ canonical LEB128၊ node non-zero flag bijectivity၊ column boundary၊ compressed column ၏ နောက်ဆုံးပိုင်းတွင် အသုံးမပြုသော zero-padding bit များ၊ enum discriminant value နှင့် UTF-8 validity တို့ကို verify လုပ်သည်။

## သက်ရောက်မှု စမ်းသပ်မှု အသေးစိတ်

${ ./bench/detail.md }
