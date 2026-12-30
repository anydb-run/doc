# icode

ለRust እና JavaScript የተዘጋጀ የኮሎም ቅርጽ ያለው የባይነሪ ሰርያላይዜሽን ላይብረሪ።

በRust ወገን `serde` ላይ ምንም ጥገኝነት የለም፤ ማስተላለፊያና ማገልገያ ተግባራትን `icode::Encode` እና `icode::Decode` በመወለድ ይገኛሉ፤ በJavaScript ወገን ደግሞ [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ማስተላለፊያና ማገልገያን እንዲሁም ስታቲክ የኮድ ምርትን ይሰጣል፣ ከRust ወገን የመስመር ቅርጽ ጋርም ይገናኛል።

የምርቱ ቅርጽ ወሳኝነት ያለው ትንሽ-መጀመሪያ ቅደም ተከተል የሚጠቀም ሲሆን፣ በተለያዩ አርክቴክቸሮችና የባይት ቅደም ተከተል ያላቸው ማሽኖች ተመሳሳይ የባይት ፍሰት ያመነጫሉ።

በአንድ የፍሬም ቅርጽ ውስጥ፣ በመዋቅር መጨረሻ ላይ መደበኛ እሴት ባላቸው ሜዳዎች ከተጨመሩ በኋላ፣ አዲሱና የቀድሞው መዋቅር እርስ በርስ መንበብ ይችላሉ። Rust በ`&str` አማካይነት ከእቀዳ ውስጥ ያሉትን ስትሪንጎች መቅዳት ይደግፋል።

ከቀድሞው የፍሬም ቅርጽ ለመሻሻል፣ መጀመሪያ በቀድሞው ዲኮደር ያሉትን መረጃዎች አንብቡ፣ ከዚያም በአዲሱ ኢንኮደር እንደገና ኢንኮድ አድርጉ። የRust እና የJavaScript ሁለቱንም ወገኖች በአንድ ጊዜ ያዘምኑ። አዲሱና የቀድሞው ቅርጾች በአንድ ጊዜ ሲኖሩ፣ ዲኮደሩን ለመምረጥ የውጭ የስሪት ስሪት መለያ ይጠቀሙ፤ ቅርጹን በመጨረሻው ባይት ብቻ መወሰን አይቻልም።

## የአፈጻጸም ግምገማ

${ ./bench.md }

## አጠቃቀም

### Rust

ሙሉውን ሊሠራ የሚችል ኮድ በ [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) ውስጥ ይመልከቱ።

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

// `Default`ን ያልተገነቡ ዓይነቶች፣ ማግለል ጊዜ ጉድለት ሲኖር `#[icode(default = ...)]` በመጠቀም ይጀምራሉ።
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// የቀድሞውን የፊልድ ቅደም ተከተልና ዓይነት ሳይቀይር፣ አዳዲስ ፊልዶችን በስትራክቹር መጨረሻ ላይ ብቻ መጨመር።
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

// በኮንቴነር ደረጃ `#[icode(default)]` ለግልጽ ያልተወሰኑ ፊልዶች በቅድመ ሁኔታ `Default::default()`ን ይጠቀማል።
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
  // 1. የስትራክቹርና የኢንሙት መሠረታዊ ኢንኮዲንግና ዲኮዲንግ፣ `icode::Encode` እና `icode::Decode`ን ማፍጠር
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

  // 2. `Buffer`ን እንደገና መጠቀም፣ በተከታታይ ጥሎች መካከል የሂፕ አሎኬሽንን መቀነስ
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. ዜሮ-ኮፒ በመጠቀም `&'a str` ፊልዶችን በመጠቀም (በመግዛት) ዲኮድ መስገር
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. በስትራክቹር መጨረሻ ላይ የሚመጡ ፊልዶች የለውጥ በሁለቱም አቅጣጫዎች ውጥኖ (የተቆጸሩ ስትራክቹሮችን ጨምሮ)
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

የኢንተርፌስና የግዕዝ ባህሪያት ማብራሪያ፡

- `encode` / `decode`፡ ለአንድ ጊዜ ሴሪያላይዜሽንና ዲሴሪያላይዜሽን የገባ ነጥብ።
- `Buffer`፡ በተከታታይ ጥሎች የውስጥ የኮሎም ቡፎሮችንና የኢንኮደር ሁኔታን እንደገና በመጠቀም ደጋግመ የሜሞሪ አሎኬሽንን ይከላከላል።
- `Encode` / `Decode<'a>` / `DecodeOwned`፡ በግዕዝ ማክሮ የተፈጠሩ የኢንኮዲንግና ዲኮዲንግ ትሬቶችን ይደግፋል፤ ግድ `derive` ባህሪ ከተገደበ መሠረታዊ ኢንተርፌስና የእጅ ስኔት ብቻ ይጽሓፋል።
- `#[derive(icode::Encode, icode::Decode)]`፡ ስማት ያላቸውን ስትራክቹሮች፣ ቱፕል ስትራክቹሮች፣ ዩኒት ስትራክቹሮችና ኢንሙቶችን ይደግፋል፤ እንዲሁም የመጠቀም ሕይወት ጊዜ ፓራሜትሮችን ያካትታል።

### JavaScript

በJavaScript በኩል የኢንኮዲንግና ዲኮዲንግ አገልግሎት በ[@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) ይቀርባል፤ ሙሉ ምሳሌ ለማየት [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js)።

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

// 1. በቀጥታ ኮምቢኔተሮችን በመጠቀም የኮሎም ኢንኮዲንግና ዲኮዲንግ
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

// 2. በስትራክቹር መጨረሻ ላይ የሚመጡ ፊልዶች የለውጥ በሁለቱም አቅጣጫዎች ውጥኖ
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. ስፓርስ አሬይ ኢንሙት (ባዶ ቦታ ምንም ፔይሎድ ያልላቸውን ቫሪያንቶች ያመለክታል)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. በቁጥር መግለጫ ላይ ተመሥሮ በፍላጎት የሚጫኑ JS ኢንኮዲንግና ዲኮዲንግ ሞዱሎችን ማፍጠር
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

የJavaScript ሞዱሎች ማብራሪያ፡

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`፡ ኢንኮዲንግና ዲኮዲንግ ለየቅርጽ ኮምቢኔተሮች ናቸው፤ ስትራክቹር፣ ቱፕልና ኢንሙት ፔይሎዶች ሁሉም ወደ ቦታ-ተከታታይ አሬይ ይመሰላሉ፣ ከፓኬጀራ ጋር በፍላጎት ትሪ-ሸኬል ማሻሻያን ይፈጣሉ።
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`፡ በቁጥር ዓይነት መግለጫ ላይ ተመሥሮ ቋሚ JS ኢንኮዲንግና ዲኮዲንግ ሞዱሎችን ያፍጣል፣ ከኮማንድ ላይ `icode2js` በቡድን ያወጣል።
- ሙሉ የዓይነት ዝርዝር፣ የስህተት ኮዶችና የኮድ ማፍጠሪያ ማብራሪያ [icode.js ሰነድ](https://atomgit.com/i18n-site/rs/tree/main/icode.js) ውስጥ ይገኛል።

## የስትራክቹር ሌውጥና ውጥኖ

መዋቅሮ

- አዲሱ መዋቅር የቀድሞውን መረጃ ሲነበብ፣ ለሚጎዱት የመጨረሻ ሜዳዎች መደበኛ እሴት ብቻ ይሞላል። ቀድሞ የተገለጸ ሜዳ ቢቆርጥ፣ ስህተት ይመለሳል።
- ቀድሞው መዋቅር አዲሱን መረጃ ሲነበብ፣ የማይታወቁትን የመጨረሻ ሜዳዎች ያሳልፋል፤ እንደገና ሲኢንኮድም እነዚህን ሜዳዎች ያስወግዳል። የተሰፋውን ሜዳ መጠበቅ ከተፈለገ፣ ሙሉውን መዋቅር የሚያውቅ ፕሮግራም እንደገና መጻፍ አለበት።
- ተመሳሳይ ዓይነት ያላቸው ሜዳዎች ቅደም ተከተላቸው ሲቀያየሩ ትርጉሙ በዝምታ ሊለወጥ ይችላል። ተራ ቱፕልዎች እና የኤነም ጭነቶች ንድፈ-ሐሳድ ሕድሕድ ወሰን የላቸውም፣ ማስፋት ሲያስፈልግ በሕድሕድ መከበብ ይቻላል። ብዙ-ቫሪያንት ኤነም በመጨረሻው ላይ ሕድሕድን የያዘ ቫሪያንት ሲጨምር ሆነ የአዲስ ቫሪያንቶች ቁጥር ዜሮ ከሆነ፣ አዲሱና ቀድሞ ያለው ስሪት በሁለቱም አቅጣጫ መንበብ ይችላሉ፤ አንድ-ቫሪያንት ኤነም ወደ ብዙ-ቫሪያንት ኤነም ሲሰፋፋ የቴግ ረዢ አደራደር ይለወጣል፣ ይህ በዚህ ዝርዝር ውስጥ አይካተትም።
- የሰብስቡን ቁልፎች ልዩነት ይጠብቁ። ከተነበበ በኋላ የተለያዩ ቁልፎች ወደ አንድ እሴት ከተዋሃዱ፣ `BTreeMap` እና `BTreeSet` `Error::DuplicateKey` ይመለሳሉ።

የአወቃቀር ባህሪያት ማብራሪያ፡

- `#[icode(default)]` (ፊልድ)፡ በስትራክቹር መጨረሻ ላይ የተጨመረን አዲስ ፊልድ ያመለክታል፣ ሲጎዳ `Default::default()`ን ይሞክራል፤ ከዚህ ባህሪ በኋላ ያሉ ለማለፍ ያልተወሰኑ ፊልዶችም `default` ወይም `skip` ማመልከታ አለባቸው።
- `#[icode(default)]` (ስትራክቹር)፡ በአሁኑ ስትራክቹር ውስጥ ለተናጠል ያልተዋቀሩና ለማለፍ ያልተወሰኑ ፊልዶችን በአንድነት `Default::default()`ን ይጠቀማሉ፤ የፊልድ ዓይነት `Default`ን ማረጋገጥ አለበት።
- `#[icode(default = መግለጫ)]`፦ ለሚጎዱ ሜዳዎች የማስጀመሪያ መግለጫ ይወስናል፤ ይህም `Default`ን ያልተግበሩ ዓይነቶችን ወይም ዜሮ ያልሆነ መደበኛ እሴት የሚፈልጉ ሁኔታዎችን ይመለከታል። በመግለጫው ውስጥ `Self` ወደ ቀድሞው መዋቅር ወይም ኢንዱሜንት ይመለከታል፤ `return` ደግሞ የዚያን ሜዳ መነሻ እሴት ብቻ ይመልሳል።
- `#[icode(skip)]`፡ የዚህን ፊልድ ኢንኮዲንግና ዲኮዲንግ ይዘልፋል፣ በዲኮዲንግ ጊዜ በ`Default::default()` ይሙላል፣ ወይም `#[icode(skip, default = መግለጫ)]`ን በማጣመር መነሻ እሴት ይወስናል።
- `#[icode(crate = መንገድ)]`፡ `icode`ን በመጠለፊያ ክሬት በመልቀቅ ጊዜ ለማክሮ ማፍጠሪያ መንገድ ይወስናል።

መላው የተወሳሰበ ሜዳ ሲጎድል፣ ነገሩ በውጫዊው ሜዳ የማስጀመሪያ ደንብ መሠረት ይገነባል። ለምሳሌ፣ `EndpointV2`ን በመጠቀም የቀድሞውን ኤንድፖይንት ሲነበቡ `port` ከጎደለ `8080` ይገኛል። መላው ኤንድፖይንት ከጎደለና ውጫዊው `#[icode(default)]`ን ከተጠቀመ፣ የተወለደው `EndpointV2::default()` የፖርቱን እሴት `0` ያደርጋል።

## የፍሬም ቅርጽ

እያንዳንዱ ሥር ያለ እሴት እንደ አንድ ፍሬም ይኢንኮዳል፤ በቅደም ተከተል የሜዳ መረጃዎችን፣ በቅድሚያ የተደረደሩ የመዋቅር መታወቂያዎችን እና በባይት ተቃራኒ ቅደም ተከተል የተጻፈውን የመታወቂያዎች ጠቅላላ ርዝመት ይይዛል። የመታወቂያዎች ቁጥሮች እና የተጠቃለሉት የሜዳዎች የድንጋጤ ብዛት ሁለቱም አጭሩን ያልተገደበ LEB128 ይጠቀማሉ።

የመዋቅር ኖድ ሳይኖርም፣ በፍሬሙ መጨረሻ `0` ይጻፋል። ለምሳሌ `()` እንደ `[0]`፣ `7u8` ደግሞ እንደ `[7, 0]` ይኢንኮዳል። አዲስ የተጨመረ የኢንዱሜንት ቫሪያንት መጀመሪያ ጊዜ መዋቅርን ቢያስገባም፣ በዚያ ፍሬም ውስጥ እስካልተጠቀመበት ድረስ የቀድሞው ቫሪያንት የፍሬም አደራደር ሳይለወጥ ይቆያል።

የመዋቅር ሜዳዎች ቡድን ኖድ የሚያመነጨው የኤለመንት ብዛቱ ከዜሮ በላይ ሲሆን ብቻ ነው፤ ባዶ ሰብስቦች፣ `Option::None` እና ዜሮ ብዛት ያላቸው የኢንዱሜንት ቫሪያንቶች ጭነት አያመነጩም፣ ኖድም አይጻፉም። ኖዱ መጀመሪያ ጠባብ ራስን `(የሜዳዎች ብዛት << 2) | (ጭነት መኖሩ << 1) | ተከታይ መኖሩ)` ይጽፋል፤ ከዚያም ተዛማጁ ምልክት 1 ከሆነ ብቻ ዜሮ ያልሆነውን የጭነት ባይቶች ብዛት እና ዜሮ ያልሆነውን የተከታይ መታወቂያ ባይቶች ብዛት ይጽፋል። የሜዳዎች ብዛት `skip`ን አያካትትም፣ ዜሮ ባይት ያላቸውን ሜዳዎች ግን ያካትታል፤ የተከታዩ ርዝመት የአሁኑን ኖድ አያካትትም።

የሚጻፉት የሜዳዎች ብዛት `w`፣ የሚነበቡት የሜዳዎች ብዛት `r`፣ የግዴለሽ ፊትኛው ክፍል ርዝመትም `p` ይሁን።

- `w < p` ከሆነ ዲኮዲንግን ይرفض።
- ካልሆነ፣ ከፊትኛው `min(w, r)` ሜዳዎችን ይነባል። ይህ ደንብ በእያንዳንዱ የተወሳሰበ ኖድ ላይ በ independientesነት ይተገበራል።
- `w <= r` ከሆነ፣ በዚህ ኖድ ውስጥ ያሉት ጭነት እና የተከታይ መታወቂያዎች ሁሉ በትክክል መጠናቀቅ አለባቸው፤ የሚቀሩት `r - w` ሜዳዎች መደበኛ እሴት ይወስዳሉ።
- `w > r` ከሆነ፣ በኖዱ ወሰን የማይታወቁትን የመጨረሻ ክፍሎች ያሳልፋል፤ የማይታወቁትን ሜዳዎች ውስጣዊ ይዘት አይተነትንም።

ይህንን ደንብ በዛፉ ከፍታ መሠረት መፈተሽ ይቻላል። የላይነት ኖዶች በሜዳዎች ብዛት የጋራ ፊትኛውን ክፍል ይወስናሉ፤ ሜዳው ዜሮ ባይቶችን ቢይዝም መኖሩን መወሰን ይቻላል። ወላጅ ኖዱ የልጁን ኖድ ራስ ከነበበ በኋላ፣ በሁለቱ ርዝመቶች መሠረት የልጁን ዛፍ ይቆርጣል፣ ከዚያም በቆረጠው ክፍል ውስጥ በድጋሚ ዲኮድ ያደርጋል። ስለዚህ ልጅ ኖዶች ምንም ያህል የመጨረሻ ሜዳዎችን ቢሞሉ ወይም ቢያሳልፉ፣ ወላጁ ኖድ ቀጣዩን ወንድም ሜዳ ከልጁ ዛፍ መጨረሻ ላይ ይነባል። እያንዳንዱ የተጎበኘ ኖድ አንድ ጊዜ ብቻ ይነበባል፤ የማይታወቅን ዛፍ የማሳለፍ ጊዜም ከዛፉ መጠን ጋር አይዛመድም።

ይህ ተስፋ የእቀዳው ፍሬም ትክክለኛ መሆኑን እና ሁለቱም ወገኖች የጋራ ፊትኛውን ክፍል እንደተስማሩት ይጠይቃል። ፍሬሙ የሜዳ ስሞችን ወይም ዓይነቶችን ስለማያስተላልፍ፣ ተመሳሳይ ስፋት ያላቸውን ሜዳዎች ቅደም ተከተል በራሱ መለየት አይችልም፤ የማይታወቁትን የመጨረሻ ሜዳዎች ውስጣዊ ትርጉምም ማረጋገጥ አይችልም።

## የሜዳ ማረጋገጫ

- በቢት የተሸፈነ ረዢ እያንዳንዱ ተጨማሪ `base + delta <= 255` መሟላት አለበት፤ በመጨረሻው ባይት ውስጥ ያልተጠቀሙ ከፍተኛ ቢቶች ዜሮ መሆን አለባቸው። ዲኮደሩ መጀመሪያ በቢት ውፍረት ሙሉ ረዢው ከመጠን እንደማይልቅ ማረጋገጥ ይችላል፤ ካልሆነ ደግሞ እያንዳንዱን ንጥረ-ነገር በተናጠል ይገምግማል።
- `PFOR` ዙራዊ መስኮት ይጠቀማል። `d = (value - base) mod 256` ይሁን። `d < 15` ከሆነ፣ ግማሽ-ባይቱ `d`ን በቀጥታ መያዝ አለበት። ለሌሎቹ እሴቶች `15` ምልክት ይጻፋል፣ የመጀመሪያው ባይትም በምልክቱ ቅደም ተከተል በመ escapes ሰንጠረዡ ውስጥ ይቀመጣል። ምልክቶች እና የሰንጠረዡ አባላት አንድ ለአንድ መዛመድ አለባቸው።
- የርዝመት ሜዳዎች በረዳት ሜዳ ውስጥ የሚቀመጡትን ርዝመት `255` ምልክት በመጠቀም ይመዝግባሉ። መጀመሪያ እያንዳንዱ የረዳት እሴት ቢያንስ `255` መሆኑን ይፈትሹ፣ ከዚያም የጠቅላላው ርዝመትን ከከፍተኛው ወሰን ይነጻጽሩ።
- የስትሪንግ ቃላት መዝገቡ መጀመሪያ የእያንዳንዱን ግቤት UTF-8 ኢንኮዲንግ ይፈትሻል፣ ከዚያም ድግምት ይፈትሻል። ተመሳሳይ ሃሽ ያላቸው ግቤቶች በባይት በባይት ይነጻጸራሉ። አዳዲስ ቁጥሮች ከ`0` ጀምሮ በመጀመሪያ የመปรากฏ ቅደም ተከተል ይጨምራሉ፤ ቀድሞ የታዩ ቁጥሮች ደግሞ እንደገና ሊጠቀሙ ይችላሉ። በዲኮዲንግ ጊዜ በየመስመሩ መጀመሪያ ቁጥሩን ይፈትሹ፣ ከዚያም በዚያ መስመር ያሉትን ባይቶች በመደመር ከከፍተኛው ወሰን ጋር ያነጻጽሩ፤ በመጨረሻም ሁሉም ግቤቶች ተጠቅመው መሆናቸውን ያረጋግጡ።
- ኢንኮደሩ በናሙና መሠረት የመጭመቂያ ዘዴን መምረጥ ይችላል። ዲኮደሩ ግን ሕጋዊነቱን በሙሉ መረጃ ወይም በማረጋገጥ የሚቻል ወሰን ብቻ መሠረት አድርጎ ይወስናል።

## የዲኮዲንግ ከፍተኛ ወሰን

`decode` እና `Buffer::decode` በመደበኛነት በሜዳዎች ወሰን መሠረት የሚራዘመውን ርዝመት ይገድባሉ፤ መደበኛው ወሰን `DEFAULT_LIMIT` (`2^24`) ነው። ለሰብስቦች በተመሳሳይ ሜዳ ያሉ በሁሉም መስመሮች የኤለመንት ብዛት ይቆጠራል፤ ለቋሚ ስፋት ያላቸው አረፋዎች ደግሞ በተራዘሙት ኤለመንቶች ብዛት ይቆጠራል፤ ለስትሪንጎች ደግሞ በተራዘመው UTF-8 ባይቶች ጠቅላላ ብዛት ይቆጠራል። የመጭመቂያ መጠን በወሰኑ ላይ ተጽዕኖ አይኖረውም።

`decode_with_limit(raw, max_len)` እና `Buffer::decode_with_limit(raw, max_len)` የዚህን ጥሪ ብቻ ይስተካክላሉ። በ64-ቢት መድረኮች `0..=2^30-1`ን መጠቀም ይቻላል፤ በ32-ቢት መድረኮች ደግሞ ከፍተኛው `2^27-1` ነው፤ ከወሰኑ ውጭ ከሆነ `Error::Len` ይመለሳል። በኢንኮዲንግ ጊዜ መደበኛው የዲኮዲንግ ከፍተኛ ወሰን አይተገበርም። ብዙ መረጃን ሲያቀርቡ፣ በሚነበበው ወገን በቂ የከፍተኛ ወሰን ይዘጋጁ ወይም በክፍሎች ኢንኮድ አድርጉ። ወሰኑ በፍሬሙ ውስጥ በተግባር የሚዲኮዱትን ሜዳዎች ብቻ ይገድባል። ለሚጎዱ ሜዳዎች መደበኛ እሴቶችን የሚገነባው የአካባቢው ኮድ ነው፤ ጥሪውን የሚያደርግ ወገን የእነዚህን ሂደቶች ወጪ እና የውጤቱን ጠቅላላ የሜሞሪ ጥቅም በተናጠል መቆጣጠር አለበት።

## መሠረታዊ ንድፍ

- ወሰን ያለው ትንሽ-ኤንዲያን ቅደም ተከተል፡ ሁሉም ኢንቲጀሮችና ፍሎቶች በቋሚ ትንሽ-ኤንዲያን ቅደም ተከተልና በቢት ስፋት መዋቅር ላይ ይኢንኮዳሉ፤ የሚፈጠረው የባይት ፍሰት ከመሣሪያው የባይት ቅደም ተከተልና የፖይንተር ስፋት ጋር ምንም ግንኙነት የለውም።
- የኮሎም ማከማቻና የባይት ጠፍጣፋ ማከፋፈል፡ ተመሳሳይ ስያሜ ያላቸው ፊልዶች በተከታታይ ይሰበሰባሉ፤ ኢንቲጀሮች (ከፍሬም መነሻ በኋላ ከተቀነሱ በኋላ) እና ፍሎቶች በውጤታማ የባይት ጠፍጣፋዎች ይከፋፈላሉ፤ ይህም ለ`zlib` እና `zstd` የአካባቢያዊ ተመሳሳይነትን ያሻሽላል።
- አዳፕቲቭ የኮሎም ኢንኮዲንግ፡ የባይት ጠፍጣፋዎች በእሴት ስርጭት መሠረት ቋሚ፣ የቢት ስፋት ማሸጊያ፣ `PFOR` የግልጽ ማሳሰቢያ ወይም የዋና ቻናልን ይምረጣሉ፤ የስትሪንግ ኮሎሞች ደግሞ በቤዝ ላይ በመመሥረት ቋሚ፣ በደረጃ የተከፋፈለ ቃላት መዝገብ እና የዋና ቁርጥራጭ ቻናል ይቀይራሉ።
- የቬክተር ፕሪሚቲቮችን ማገላቀት፡ ከአርክቴክቸር ጋር የተያያዙ የቬክተር ስኔቶች በውስጣዊ ተመጣጣኝ ኮር ትሬት ውስጥ ይሰበሰባሉ፤ ትንሽ-ኤንዲያን አርክቴክቸሮች ወደ SIMD መንገድ ይላካሉ፣ ሌሎቹ አርክቴክቸሮችና የመጨረሻ ረዥም ደግሞ ወደ ስካላር ስኔት ይመለሳሉ።
- የዲኮዲንግ ሙሉነት ማረጋገጫ፦ በወሰነኛ ደንቦች የፍሬሙን መጨረሻ፣ መደበኛ LEB128ን፣ ከዜሮ የተለዩ የኖድ ምልክቶችን አንድ ለአንድ መዛመድ፣ የሜዳ ወሰኖችን፣ በመጭመቂያ ሜዳዎች መጨረሻ ያልተጠቀሙትን ማሟያ ዜሮ ቢቶች፣ የኢንዱሜንት መለያ እሴቶችን እና የUTF-8 ትክክለኛነት ያረጋግጣል።

## የአፈጻጸም ምዘና ዝርዝር

${ ./bench/detail.md }
