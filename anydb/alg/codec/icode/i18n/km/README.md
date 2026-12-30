# icode

ទ្រីភ្ជាប់សេរីភាព binary រូបផ្តូរ ក្បាលកម្មវិធីកម្មវិធី សម្រាប់ Rust និង JavaScript។

ខាង Rust មិនត្រូវការសម្ព័ន្ធ `serde` ទេ ដោយប្រើ `icode::Encode` និង `icode::Decode` ដើម្បីបង្កើត encode/decode; ខាង JavaScript ត្រូវបានផ្តល់ដោយ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ផ្តល់ encode/decode និង static code generation ជាមួយខាង Rust មាន wire format អាចប្រើប្រាស់គ្នាបាន។

output ប្រើ format ក្នុងលំដាប់ little-endian ដែល deterministic ម៉ាស៊ីនដែលមាន architecture និង byte order ផ្សេងគ្នា បង្កើត byte stream ដូចគ្នា។

ក្រោមទម្រង់ហ្វ្រេមដូចគ្នា បន្ទាប់ពីបន្ថែមវាលដែលមានតម្លៃលំនាំដើមនៅចុងស្ត្រុចឋាន ស្ត្រុចឋានចាស់និងថ្មីអាចអានទិន្នន័យរបស់គ្នាទៅវិញទៅមកបាន។ Rust គាំទ្រការខ្ចីយកស្ត្រីងក្នុងទិន្នន័យចូលដោយប្រើ `&str`។

នៅពេលអាប់ក្រេដទម្រង់ហ្វ្រេមចាស់ អានទិន្នន័យដែលមានស្រាប់ដោយប្រើឌីកូឌឺរចាស់ជាមុន រួចកូដឡើងវិញដោយប្រើអេនកូឌឺរថ្មី។ ធ្វើបច្ចុប្បន្នភាពទាំងភាគខាង Rust និង JavaScript ទាំងស្រុង។ នៅពេលទម្រង់ចាស់និងថ្មីរួមគ្នា ប្រើស្លាកកំណែខាងក្រៅដើម្បីជ្រើសរើសឌីកូឌឺរ ហើយមិនអាចកំណត់ទម្រង់តាមបៃតុងចុងក្រោយតែប៉ុ

## ការវាយតម្លៃ performance

${ ./bench.md }

## ការប្រើប្រាស់

### Rust

ឯកសារកូដដែលអាចដំណើរការបានទាំងស្រុងមាននៅក្នុង [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs)។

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

// ប្រភេទដែលមិន implement `Default` ពេល decode ខ្វះ ដោយប្រើ `#[icode(default = ...)]` initialize។
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// រក្សា field លំដាប់ និង type ដើម មិនផ្លាស់ប្តូរ គ្រាន់តែបន្ថែម field ថ្មីទៅចុង struct។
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

// កម្រិត container `#[icode(default)]` សម្រាប់ field ដែលមិនបានកំណត់ខុសគ្នា ប្រើ `Default::default()` ជា default។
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
  // 1. encode/decode ជាមូលដ្ឋាន សម្រាប់ struct និង enum derive `icode::Encode` និង `icode::Decode`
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

  // 2. ប្រើ `Buffer` ឡើងវិញ កាត់បន្ថយ heap allocation រវាង call
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. ប្រើ zero-copy borrow ដើម្បី decode field របស់ `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. ការវិវត្ត field ទៅចុង struct គាំទ្រទៅវិញទៅមក (រួមទាំង nested struct)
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

ការពន្យល់ interface និង derive feature:

- `encode` / `decode`: ចូល encode/decode តែម្តង។
- `Buffer`: ប្រើ column buffer ខាងក្នុង និង encoder state ឡើងវិញរវាង call កាត់បន្ថយ memory allocation ដ៏ពេញលេញ។
- `Encode` / `Decode<'a>` / `DecodeOwned`: គាំទ្រ derive macro បង្កើត encode/decode trait ពេលបិទ default `derive` feature ពេលនោះ compile តែ core interface និង manual implementation។
- `#[derive(icode::Encode, icode::Decode)]`: គាំទ្រ named struct, tuple struct, unit struct និង enum គាំទ្រ borrowing lifetime parameter។

### JavaScript

ខាង JavaScript ត្រូវបានផ្តល់ encode/decode ដោយ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ឧទាហរណ៍ពេញមួយមើល [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js)។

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

// 1. ប្រើ combinator ផ្ទាល់ សម្រាប់ columnar encode និង decode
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

// 2. ការវិវត្ត field ទៅចុង struct គាំទ្រទៅវិញទៅមក
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. sparse array enum (hole តំណាង variant គ្មាន payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. បង្កើត JS encode/decode module ដែល import តាមការត្រូវការ ដោយ numeric description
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

ការពន្យល់ JavaScript module:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: encode/decode បំបែកជា combinator ឯករាជ្យ struct, tuple និង enum payload ទាំងអស់ map ជា position array ដូចស៊ី bundler tree-shaking តាមការត្រូវការ។
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: បង្កើត static JS encode/decode module ដោយ numeric type description និង ដោយ command line `icode2js` បង្កើត batch ទិន្នន័យ។
- បញ្ជី type ពេញមួយ error code និងការពន្យល់ code generation មើល [icode.js ឯកសារណែនាំ](https://atomgit.com/i18n-site/rs/tree/main/icode.js)។

## ការវិវត្ត struct និង ភាពឯកសេរី

រចនាសម្ព័ន្ធផ្គូផ្គងវាលតាមទីតាំង។ រក្សាលំដាប់ ប្រភេទ និងវិធីសាស្ត្រអ៊ិនកូដរបស់វាលដែលបានអ៊ិនកូដឱ្យនៅដដែល ហើយបន្ថែមវាលដែលមានតម្លៃលំនាំដើមនៅចុងបញ្ចប់ គឺអាចអានឆ្លងកំណែបាន។ ច្បាប់នេះក៏អនុវត្តចំពោះរចនាសម្ព័ន្ធបង្កប់ និងរចនាសម្ព័ន្ធក្នុងសំណុំផងដែរ។

- នៅពេលរចនាសម្ព័ន្ធថ្មីអានទិន្នន័យចាស់ វាបំពេញតម្លៃលំនាំដើមសម្រាប់តែជួរឈរចុងបញ្ចប់ដែលខ្វះប៉ុណ្ណោះ។ នៅពេលជួរឈរដែលបានប្រកាសថាមានត្រូវបានកាត់ខ្លី វាត្រឡប់កំហុសវិញ។
- រចនាសម្ព័ន្ធចាស់អានទិន្នន័យថ្មីនឹងរំលងជួរឈរចុងបញ្ចប់ដែលមិនស្គាល់ ហើយនៅពេលអ៊ិនកូដឡើងវិញ ជួរឈរទាំងនោះនឹងត្រូវបានបោះបង់ចោល។ នៅពេលត្រូវការរក្សាទុកវាលពង្រីក គួរតែសរសេរត្រឡប់វិញដោយកម្មវិធីដែលយល់ដឹងពីរចនាសម្ព័ន្ធពេញលេញ។
- ការប្ដូរលំដាប់វាលដែលមានប្រភេទដូចគ្នា អាចផ្លាស់ប្ដូរអត្ថន័យដោយស្ងាត់ៗ។ ទូទៅធម្មតា និងបន្ទុក enum មិនមានព្រំដែន struct ដាច់ដោយឡែកទេ ពេលត្រូវពង្រីក អាចប្រើ struct វេចខ្ចប់បាន។ ចំពោះ enum ប្រភេទច្រើន ពេលបន្ថែមប្រភេទដែលមាន struct នៅចុងបញ្ចប់ ហើយចំនួនប្រភេទថ្មីស្មើសូន្យ កំណែចាស់ និងកំណែថ្មីអាចអានគ្នាទៅវិញទៅមកបានទាំងសងខាង។ ការពង្រីក enum ប្រភេទតែមួយទៅជា enum ប្រភេទច្រើន នឹងផ្លាស់ប្ដូរការរៀបចំជួរឈរស្លាក ដូច្នេះមិនស្ថិតក្នុងករណីនេះទេ។
- រក្សាភាពមិនដូចគ្នារបស់សោសំណុំ។ ប្រសិនបើក្រោយពេលអាន សោដែលខុសគ្នាត្រូវបានរួមបញ្ចូលទៅជាតម្លៃតែមួយ `BTreeMap` និង `BTreeSet` នឹងត្រឡប់ `Error::DuplicateKey`។

ការពន្យល់ config attribute:

- `#[icode(default)]` (field): គ្រោង field ថ្មីដែលបន្ថែមទៅចុង struct ពេលខ្វះ ប្រើ `Default::default()`; field ដែលមិន skip បន្ទាប់ពី attribute នេះ ក៏ត្រូវគ្រោង `default` ឬ `skip` ផងដែរ។
- `#[icode(default)]` (struct): សម្រាប់ struct បច្ចុប្បន្ន ដែល field មិនបាន config ខុសគ្នា និងមិន skip បើក `Default::default()` ជាមួយគ្នា field type ត្រូវ implement `Default`។
- `#[icode(default = កន្សោម)]`៖ កំណត់កន្សោមចាប់ផ្ដើមសម្រាប់វាលដែលខ្វះ ស័ក្តិសមសម្រាប់ប្រភេទដែលមិនបានអនុវត្ត `Default` ឬករណីដែលត្រូវការតម្លៃលំនាំដើមមិនស្មើសូន្យ។ `Self` ក្នុងកន្សោមសំដៅទៅលើ struct ឬ enum ដើម ហើយ `return` គ្រាន់តែត្រឡប់តម្លៃចាប់ផ្ដើមរបស់វាលនោះប៉ុណ្ណោះ។
- `#[icode(skip)]`: មិន encode/decode field នេះ ពេល decode បំពេញដោយ `Default::default()` ឬប្រើ `#[icode(skip, default = រូបមន្ត)]` កំណត់ init value។
- `#[icode(crate = ផ្លូវ)]`: ពេល wrap crate re-export `icode` កំណត់ macro expansion path។

ពេលវាលដាក់ជាន់ទាំងមូលខ្វះ វត្ថុត្រូវបានសាងសង់តាមច្បាប់ចាប់ផ្ដើមរបស់វាលខាងក្រៅ។ យក `EndpointV2` ក្នុងឧទាហរណ៍ជាឧទាហរណ៍ ពេលអាន endpoint ចាស់ដែលមានស្រាប់ ប្រសិនបើខ្វះ `port` នឹងទទួលបាន `8080`។ ប្រសិនបើ endpoint ទាំងមូលខ្វះ ហើយវាលខាងក្រៅប្រើ `#[icode(default)]` នោះ `EndpointV2::default()` ដែលបានបង្កើតនឹងកំណត់ port ជា `0`។

## ទម្រង់ហ្វ្រេម

តម្លៃឫសនីមួយៗត្រូវបានអ៊ិនកូដជាហ្វ្រេមមួយ ដោយរៀបចំតាមលំដាប់នូវទិន្នន័យជួរ មេទាតាស្ត្រុចឈុតដែលត្រូវបានរៀបតាមលំដាប់មុន និងប្រវែងសរុបនៃមេទាតាដែលសរសេរតាមលំដាប់បៃបញ្ច្រាស។ ទាំងចំនួនគត់មេទាតា និងចំនួនកំហុសនៃជួរដែលបានវេចខ្ចប់ សុទ្ធតែប្រើ LEB128 គ្មានសញ្ញាដែលខ្លីបំផុត។

នៅពេលគ្មានថ្នាំងស្ត្រុចឈុត ចុងហ្វ្រេមនៅតែសរសេរ `0` មួយ។ ឧទាហរណ៍ `()` ត្រូវបានអ៊ិនកូដជា `[0]` ហើយ `7u8` ត្រូវបានអ៊ិនកូដជា `[7, 0]`។ ទោះបីជាប្រភេទបន្ថែមថ្មីនៃអង្គចុចបានណែនាំស្ត្រុចឈុតជាលើកដំបូងក៏ដោយ ប្រសិនបើហ្វ្រេមនេះមិនបានប្រើវា នោះប្លង់ហ្វ្រេមរបស់ប្រភេទចាស់នៅតែមិនផ្លាស់ប្តូរ។

ក្រុមជួរស្ត្រុចឈុតបញ្ចេញថ្នាំងតែនៅពេលចំនួនធាតុធំជាងសូន្យប៉ុណ្ណោះ។ សំណុំទទេ `Option::None` និងប្រភេទបន្ថែមអង្គចុចដែលមានចំនួនសូន្យ មិនបង្កើតបន្ទុក និងមិនសរសេរថ្នាំងឡើយ។ ថ្នាំងត្រូវសរសេរជាដំបូងនូវក្បាលបង្រួម `(ចំនួនវាល << 2) | (មានបន្ទុក << 1) | មានកូន` បន្ទាប់មក តែនៅពេលសញ្ញាសម្គាល់ដែលត្រូវគ្នាមានតម្លៃ 1 ទើបសរសេរចំនួនបៃនៃបន្ទុកដែលមិនមែនសូន្យ និងចំនួនបៃនៃមេទាតាកូនដែលមិនមែនសូន្យ។ ចំនួនវាលមិនរាប់បញ្ចូល `skip` ប៉ុន្តែរាប់បញ្ចូលវាលដែលមានបៃសូន្យ។ ប្រវែងកូនមិនរាប់បញ្ចូលថ្នាំងបច្ចុប្បន្នទេ។

កំណត់ឱ្យចំនួនវាលដែលសរសេរជា `w` ចំនួនវាលដែលអានជា `r` និងប្រវែងផ្នែកមុខដែលចាំបាច់ជា `p`។

- នៅពេល `w < p` ត្រូវបដិសេធការឌិកូដ។
- បើមិនដូច្នោះទេ ត្រូវអានជួរ `min(w, r)` ដំបូង។ ថ្នាំងបង្កប់នីមួយៗអនុវត្តច្បាប់នេះដោយឯករាជ្យ។
- នៅពេល `w <= r` បន្ទុកនិងមេទាតាបន្តពូជនៅក្នុងថ្នាំងនេះត្រូវតែត្រូវបានប្រើអស់យ៉ាងត្រឹមត្រូវ ហើយវាលចំនួន `r - w` ដែលនៅសល់ត្រូវប្រើតម្លៃស្តង់ដារ។
- នៅពេល `w > r` ត្រូវលោតផុតផ្នែកចុងក្រោយដែលមិនស្គាល់តាមព្រំដែនថ្នាំង ដោយមិនវិភាគខ្លឹមសារខាងក្នុងនៃជួរដែលមិនស្គាល់។

គោលការណ៍នេះអាចត្រូវបានផ្ទៀងផ្ទាត់តាមកម្ពស់ដើមឈើ។ ថ្នាំងស្លឹកកំណត់បុព្វបទរួមតាមចំនួនវាល ហើយទោះបីជាជួរមួយមិនប្រើទំហំទិន្នន័យសូន្យក៏ដោយ ក៏នៅតែអាចកំណត់បានថាវាមានឬអត់។ បន្ទាប់ពីថ្នាំងឪពុកអានក្បាលថ្នាំងកូន វាបំបែកដើមឈើកូនជាមុនតាមប្រវែងពីរ រួចធ្វើការវិភាគកូដបន្តនៅក្នុងផ្នែកដែលបានបំបែកនោះ។ ដូច្នេះ ទោះបីជាថ្នាំងកូនបំពេញឬលោតផុតជួរចុងក្រោយចំនួនប៉ុន្មានក៏ដោយ ថ្នាំងឪពុកនៅតែអានជួរបងប្អូនបន្ទាប់ពីចុងដើមឈើកូន។ ថ្នាំងដែលត្រូវបានចូលដល់នីមួយៗត្រូវបានអានតែម្តងប៉ុណ្ណោះ ហើយពេលវេលាដែលចំណាយក្នុងការលោតផុតដើមឈើកូនដែលមិនស្គាល់មិនពឹងលើទំហំរបស់វាទេ។

ការធានានេះតម្រូវឱ្យហ្វ្រេមបញ្ចូលមានសុពលភាព និងឱ្យភាគីទាំងពីរយល់ស្របគ្នាអំពីបុព្វបទរួម។ ហ្វ្រេមមិនផ្ទុកឈ្មោះវាលនិងប្រភេទទេ ដូច្នេះវាមិនអាចកំណត់ដោយស្វ័យប្រវត្តិថាតើវាលដែលមានទទឹងដូចគ្នាត្រូវបានប្តូរលំដាប់ឬអត់ ហើយក៏មិនអាចផ្ទៀងផ្ទាត់អត្ថន័យខាងក្នុងនៃជួរចុងក្រោយដែលមិនស្គាល់បានដែរ។

## ការផ្ទៀងផ្ទាត់ជួរ

- ការកើនឡើងនីមួយៗនៃជួរដែលបានបង្កប់ប៊ីតត្រូវតែបំពេញ `base + delta <= 255` ហើយប៊ីតខាងលើដែលមិនត្រូវបានប្រើនៅក្នុងបៃតុងចុងក្រោយត្រូវតែជាសូន្យ។ ឧបករណ៍វិភាគកូដអាចប្រើទទឹងប៊ីតដើម្បីបញ្ជាក់ជាមុនថាជួរទាំងមូលនឹងមិនលើសដែនទេ បើមិនដូច្នោះត្រូវពិនិត្យម្តងមួយៗ។
- `PFOR` ប្រើបង្គោលរង្វង់។ កំណត់ `d = (value - base) mod 256`។ នៅពេល `d < 15` ពាក់កណ្តាលបៃតុងត្រូវតែត្រូវបានសរសេរដោយផ្ទាល់ជា `d`។ តម្លៃដែលនៅសល់ត្រូវសរសេរសញ្ញាសម្គាល់ `15` ហើយបៃតុងដើមត្រូវត្រូវបានរក្សាទុកក្នុងតារាងរត់គេចតាមលំដាប់សញ្ញាសម្គាល់។ សញ្ញាសម្គាល់និងធាតុក្នុងតារាងត្រូវតែមានទំនាក់ទំនងមួយទល់នឹងមួយ។
- ជួរប្រវែងប្រើ `255` ដើម្បីសម្គាល់ប្រវែងដែលត្រូវបានរក្សាទុកក្នុងជួរជំនួយ។ ដំបូងត្រូវពិនិត្យថាតម្លៃជំនួយនីមួយៗមានតម្លៃយ៉ាងហោចណាស់ `255` រួចពិនិត្យដែនកំពូលនៃប្រវែងសរុប។
- ឃ្លាំងពាក្យស្ត្រីងត្រូវផ្ទៀងផ្ទាត់កូដ UTF-8 របស់ធាតុនីមួយៗជាមុន រួចទើបពិនិត្យភាពមិនធ្លាប់មាន។ ធាតុបេក្ខភាពដែលមានហាសដូចគ្នាត្រូវបានប្រៀបធៀបម្តងមួយបៃតុង។ លេខសម្គាល់ថ្មីចាប់ពី `0` ហើយកើនឡើងតាមលំដាប់ការបង្ហាញលើកដំបូង ខណៈលេខសម្គាល់ដែលធ្លាប់មានអាចត្រូវបានប្រើឡើងវិញ។ នៅពេលវិភាគកូដ ត្រូវពិនិត្យលេខសម្គាល់ម្តងមួយបន្ទាត់ជាមុន រួចបូកសរុបប៊ីតរបស់បន្ទាត់នោះនិងពិនិត្យដែនកំពូល ហើយចុងក្រោយបញ្ជាក់ថាធាតុទាំងអស់ត្រូវបានប្រើហើយ។
- ឧបករណ៍កូដអាចជ្រើសរើសវិធីសាស្ត្របង្ហាប់តាមការយកសំណាក។ ឧបករណ៍វិភាគកូដត្រឹមតែពឹងលើទិន្នន័យពេញលេញ ឬដែនកំពូលដែលអាចបញ្ជាក់បាន ដើម្បីកំណត់ភាពស្របច្បាប់។

## ដែនកំពូលនៃការវិភាគកូដ

`decode` និង `Buffer::decode` តាមស្តង់ដារកំណត់ប្រវែងពង្រីកតាមដែនកំពូលនៃជួរ ដោយមានតម្លៃស្តង់ដារជា `DEFAULT_LIMIT` (`2^24`)។ សំណុំត្រូវបានគណនាតាមចំនួនធាតុសរុបនៃបន្ទាត់ទាំងអស់ក្នុងជួរដូចគ្នា អារេដែលមានទំហំថេរត្រូវបានគណនាតាមចំនួនធាតុបន្ទាប់ពីពង្រីក ហើយស្ត្រីងត្រូវបានគណនាតាមចំនួនប៊ីត UTF-8 សរុបបន្ទាប់ពីពង្រីក។ អត្រាបង្ហាប់មិនប៉ះពាល់ដល់ដែនកំពូលទេ។

`decode_with_limit(raw, max_len)` និង `Buffer::decode_with_limit(raw, max_len)` កែតម្រូវតែការហៅប្រើលើកនេះប៉ុណ្ណោះ។ លើវេទិកា 64 ប៊ីត អាចកំណត់តម្លៃ `0..=2^30-1` ខណៈលើវេទិកា 32 ប៊ីត តម្លៃអតិបរមាគឺ `2^27-1` ហើយបើលើសដែននេះ នឹងប្រគល់ `Error::Len`។ នៅពេលកូដ ដែនកំពូលវិភាគកូដស្តង់ដារមិនត្រូវបានអនុវត្តទេ។ នៅពេលដំណើរការទិន្នន័យបរិមាណច្រើន ត្រូវកំណត់ដែនកំពូលឱ្យបានគ្រប់គ្រាន់នៅខាងអាន ឬកូដជាដំណាក់កាល។ ដែនកំពូលនេះកំណត់តែជួរដែលត្រូវបានវិភាគកូដជាក់ស្តែងក្នុងហ្វ្រេមប៉ុណ្ណោះ។ តម្លៃស្តង់ដារសម្រាប់វាលដែលខ្វះត្រូវបានបង្កើតដោយកូដនៅទីតាំងប្រើប្រាស់ ហើយភាគីហៅប្រើត្រូវគ្រប់គ្រងដោយឡែកពីចំណាយនិងប្រើប្រាស់អង្គចងចាំសរុបរបស់លទ្ធផល។

## ការរចនាស្នូល

- កំណត់ little-endian: ចំនួនគត់ និង floating point ទាំងអស់ encode តាម fixed little-endian និង bit width layout បង្កើត byte stream មិនពឹង platform byte order និង pointer width។
- Columnar storage និង byte plane បំបែក: field ឈ្មោះដូចគ្នា រក្សាជាប់គ្នា ចំនួនគត់ (តាម frame base subtraction) និង floating point បំបែកតាម valid byte plane បង្កើន local correlation សម្រាប់ `zlib` និង `zstd`។
- Adaptive column encoding: byte plane ជ្រើស constant, bit width packing, `PFOR` exception patch ឬ raw channel តាម value distribution; string column ប្តូរ constant, bucketed dictionary និង raw slice channel តាម cardinality។
- Vector primitive ប្តូរ: architecture-related vector implementation ប្រមូលផ្តុំក្នុង internal unified core trait little-endian architecture dispatch ទៅ SIMD path architecture ផ្សេង និង tail length fallback ទៅ scalar implementation។
- ការផ្ទៀងផ្ទាត់ភាពពេញលេញនៃការវិភាគកូដ៖ ផ្ទៀងផ្ទាត់ចុងហ្វ្រេម ការប្រើ LEB128 តាមស្តង់ដារ ភាពមិនសូន្យនិងភាពមួយទល់នឹងមួយនៃសញ្ញាសម្គាល់ថ្នាំង ព្រំដែនជួរ ប៊ីតសូន្យបំពេញដែលមិនត្រូវបានប្រើនៅចុងជួរបង្ហាប់ តម្លៃសម្រាប់កំណត់បញ្ជីជម្រើស និងភាពសុពលភាព UTF-8 តាមគោលការណ៍ដែលកំណត់ច្បាស់។

## ការវាយតម្លៃ performance លម្អិត

${ ./bench/detail.md }
