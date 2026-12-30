# icode

Rust आणि JavaScript यांसाठी कॉलम-आधारित द्विआधारी serialization ग्रंथालय.

Rust बाजूला `serde` वर अवलंबून राहण्याची गरज नाही, `icode::Encode` व `icode::Decode` derive करून एनकोडिंग/डिकोडिंग अंमलबजावणी मिळते; JavaScript बाजूस [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) कडून एनकोडिंग/डिकोडिंग व स्थिर कोड जनन मिळते, Rust बाजूच्या wire format सोबत परस्परसुसंगत.

उत्पादन निश्चित little-endian encoding format वापरते; वेगवेगळ्या architecture व byte-order यांत्रिकांमधून समान byte-stream मिळते.

त्याच फ्रेम फॉरमॅटमध्ये, स्ट्रक्टच्या शेवटी डिफॉल्ट व्हॅल्यू असलेलं फील्ड जोडल्यानंतर, जुनं आणि नवं स्ट्रक्ट एकमेकांना वाचू शकतात. Rust मध्ये `&str` वापरून इनपुटमधील स्ट्रिंग्सचा भाड्याने वापर करता येतो.

जुन्या फ्रेम फॉरमॅटवरून अपग्रेड करताना, आधी जुन्या डिकोडरने आधीच असलेलं डेटा वाचा, मग नव्या इन्कोडरने पुन्हा इन्कोड करा. Rust आणि JavaScript दोन्ही बाजू अद्ययावत करा. जुन्या आणि नव्या फॉरमॅट एकाच वेळी असताना, बाह्य व्हर्सन आयडेंटिफायरने डिकोडर निवडा; फक्त शेवटच्या बाइटवरून फॉरमॅट ठरवता येत नाही.

## प्रदर्शन मूल्यमापन

${ ./bench.md }

## वापर

### Rust

पूर्णपणे चालवता येणारा कोड [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) येथे पाहा।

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

// `Default` implement नसलेल्या प्रकारांसाठी, डिकोडिंग दरम्यान value विलोपित असताना `#[icode(default = ...)]` द्वारे init मूल्य ठरवा.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// मूळ field क्रम व प्रकार न बदलता, फक्त संरचनेच्या शेवटी नवीन field जोडा.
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

// कंटेनर-स्तरीय `#[icode(default)]` वेगळ्याने निर्दिष्ट नसलेल्या fields साठी default च्या रूपाने `Default::default()` वापरते.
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
  // 1. संरचना व enum मूलभूत एनकोडिंग/डिकोडिंग, `icode::Encode` व `icode::Decode` derive करा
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

  // 2. `Buffer` पुनर्वापर करून call-दरम्यान heap allocation कमी करा
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. zero-copy borrow डिकोड `&'a str` field
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. संरचना-शेवटीच्या field evolution द्विदिशी सुसंगत (nested संरचनांसह)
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

इंटरफेस व derive feature माहिती:

- `encode` / `decode`: single-shot serialization व deserialization प्रवेशबिंदू.
- `Buffer`：विविध calls दरम्यान आंतरिक column buffer व encoder स्थिती पुनर्वापर करून, dub memory allocation टाळते.
- `Encode` / `Decode<'a>` / `DecodeOwned`: derive macro जनित एनकोडिंग/डिकोडिंग traits समर्थित; default `derive` feature बंद असताना फक्त core interface व manual implementations compile होतात.
- `#[derive(icode::Encode, icode::Decode)]`: named struct, tuple struct, unit struct व enum समर्थित; borrow lifetime parameter सह उपलब्ध.

### JavaScript

JavaScript बाजूस [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) द्वारे एनकोडिंग/डिकोडिंग उपलब्ध; संपूर्ण उदाहरण [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) पाहा.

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

// 1. combinator थेट वापरून कॉलम-आधारित encoding व decoding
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

// 2. संरचना-शेवटीच्या field evolution द्विदिशी सुसंगत
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. sparse array enum (खाली म्हणजे payload नसलेले variant दर्शवते)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. संख्यात्मक वर्णनावरून on-demand import JS एनकोडिंग/डिकोडिंग module जनन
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

JavaScript module माहिती:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: एनकोडिंग/डिकोडिंग स्वतंत्र combinator म्हणून वेगळे; struct, tuple व enum payload सर्व positional array मध्ये map होतात, bundler सोबत on-demand tree-shaking शक्य.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`：संख्यात्मक प्रकार वर्णनाने static JS एनकोडिंग/डिकोडिंग module जनित होते, व command-line `icode2js` द्वारे बॅच output होते.
- संपूर्ण प्रकार सूची, error codes व code generation माहिती [icode.js दस्तऐवज](https://atomgit.com/i18n-site/rs/tree/main/icode.js) पाहा.

## संरचना evolution व सुसंगती

स्ट्रक्ट फील्ड्स लागणीनुसार मॅच करतात. इन्कोड केलेल्या फील्ड्सचा क्रम, टाइप आणि इन्कोडिंग पद्धत बदलू नका; शेवटी डिफॉल्ट व्हॅल्यू असलेलं फील्ड जोडलं तरी व्हर्सनच्या आतून वाचणं शक्य राहील. ही नियम नेस्टेड स्ट्रक्ट्स आणि सेटमधील स्ट्रक्ट्ससाठीही लागू होतात.

- नवं स्ट्रक्ट जुनं डेटा वाचताना, फक्त कमतर असलेल्या शेवटच्या कॉलम्ससाठी डिफॉल्ट व्हॅल्यू भरली जाते. घोषित असलेले कॉलम ट्रंकेट केल्यास त्रुटी परतते.
- जुनं स्ट्रक्ट नवं डेटा वाचताना अज्ञात शेवटच्या कॉलम्स वरून पुढे जाते आणि पुनः इन्कोड करताना त्या कॉलम्स टाकून देते. एक्सटेंशन फील्ड्स जतन करायच्या असल्यास, पूर्ण स्ट्रक्टची माहिती असलेलं प्रोग्रॅमच पुन्हा लिहिलं पाहिजे.
- त्याच टाइपची फील्ड्स क्रमाने बदलल्यास अर्थ चुकीने बदलू शकतो. साधी ट्यूपल्स आणि इन्म टायप्लोडजला स्वतंत्र स्ट्रक्ट बॉर्डर नसतो; एक्सटेंशन हवी असल्यास स्ट्रक्टने वेप करू शकता. मल्टी-व्हेरिएंट इन्मच्या शेवटी स्ट्रक्ट असलेला व्हेरिएंट जोडला आणि नव्या व्हेरिएंटची संख्या शून्य असेल, तर जुन्या आणि नव्या व्हर्सन एकमेकांना वाचू शकतात; सिंगल-व्हेरिएंट इन्मला मल्टी-व्हेरिएंट इन्ममध्ये रुपांतरीत केल्यास लेबल कॉलम लॅआउट बदलतो, यात ते मोडत नाही.
- सेटमधील कींची एकदमपणा जपून ठेवा. वाचल्यानंतर वेगवेगळ्या की एकच व्हॅल्यूत मर्ज झाल्यास, `BTreeMap` आणि `BTreeSet` हे `Error::DuplicateKey` परतवतात.

configuration attribute माहिती:

- `#[icode(default)]`（field）：संरचनेच्या शेवटी नवीन field mark करतो; मूल्य अनुपस्थित असताना `Default::default()` call होते; या attribute नंतरच्या non-skip fields लाही `default` किंवा `skip` mark करणे आवश्यक.
- `#[icode(default)]`（struct）：सध्याच्या struct मध्ये स्वतंत्रपणे configure न केलेल्या व skip न केलेल्या fields साठी एकसमान `Default::default()` सक्रिय होते; field प्रकाराने `Default` implement करावे लागते.
- `#[icode(default = एक्सप्रेशन)]`: कमतर फील्डसाठी इनिशायझेशन एक्सप्रेशन specifty करता येतं, `Default` implement न केलेले टाइप्स किंवा नॉन-झिरो डिफॉल्ट व्हॅल्यू हवे असलेल्या स्थितींसाठी. एक्सप्रेशनमधील `Self` हे मूळ स्ट्रक्ट किंवा इन्मकडे संदर्भित करते, `return` हे फक्त त्या फील्डची पहिली व्हॅल्यू परतवते.
- `#[icode(skip)]`: त्या field ची encoding व decoding ignore; डिकोडिंग दरम्यान `Default::default()` ने भरण, किंवा `#[icode(skip, default = expression)]` लावून initial मूल्य निर्दिष्ट करता येते.
- `#[icode(crate = path)]`：wrapping crate द्वारे `icode` re-export करताना macro expansion path निर्दिष्ट करतो.

संपूर्ण नेस्टेड फील्ड कमतर असल्यास, बाह्य फील्डच्या इनिशायझेशन नियमानुसार ऑब्जेक्ट तयार केला जातो. उदाहरणातील `EndpointV2` च्या बाबतीत, आधीच असलेला जुना एंडपॉइंट वाचताना `port` कमतर असल्यास `8080` मिळेल. संपूर्ण एंडपॉइंट कमतर असून बाह्य फील्डमध्ये `#[icode(default)]` वापरलं असेल, तर derive केलेला `EndpointV2::default()` पोर्ट `0` करेल.

## फ्रेम फॉरमॅट

प्रत्येक रूट व्हॅल्यू एका फ्रेम म्हणून इन्कोड होते; क्रमाने कॉलम डेटा, प्री-ऑर्डरमधील स्ट्रक्ट मेटाडेटा, आणि बाइट-रिव्हर्समध्ये लिहिलेला मेटाडेटा एकूण लांबी. मेटाडेटा इंटिजर्स आणि पैक्ड कॉलम एरर काउंट्स दोन्ही shortest unsigned LEB128 वापरतात.

स्ट्रक्ट नोड नसल्यासही, फ्रेमच्या शेवटी एक `0` लिहिण्यात येतो. उदा. `()` चे `[0]` आणि `7u8` चे `[7, 0]` इन्कोड होते. नव्या इन्म व्हेरिएंटने पहिल्यांदा स्ट्रक्ट introduce केले असले तरी, त्या फ्रेममध्ये त्याचा वापर झाला नसेल, तर मूळ व्हेरिएंट्सचा फ्रेम लॅआउट बदलत नाही.

स्ट्रक्ट कॉलम ग्रुप फक्त एलिमेंट काउंट शून्य नसताना नोड emit करतात; रिकामा सेट, `Option::None` आणि शून्य-काउंट इन्म व्हेरिएंट्स payload किंवा नोड लिहित नाहीत. नोड आधी compact header `(फील्ड्सची संख्या << 2) | (payload आहे << 1) | descendant आहे` लिहितो, मग फक्त संबंधित flag 1 असताना non-zero payload बायट्स आणि non-zero descendant मेटाडेटा बायट्स लिहितात. फील्ड्सची संख्या `skip` मोजत नाही, zero-byte फील्ड्स मोजते; descendant लांबीमध्ये सध्याच्या नोडचा समावेश नसतो.

लिहिण्यात आलेल्या फील्ड्सची संख्या `w`, वाचलेल्या फील्ड्सची संख्या `r`, आणि आवश्यक prefix लांबी `p` मानूया.

- `w < p` असल्यास डिकोडिंग नाकारली जाते.
- अन्यथा आधीच्या `min(w, r)` कॉलम्स वाचले जातात. प्रत्येक नेस्टेड नोडसाठी हा नियम स्वतंत्रपणे लागू होतो.
- `w <= r` असल्यास, या नोडमधील payload आणि descendant मेटाडेटा नेमके वापरले जावेत; उरलेल्या `r - w` फील्ड्स डिफॉल्ट व्हॅल्यू घेतात.
- `w > r` असल्यास, नोड बॉर्डरनुसार अज्ञात शेवटचा भाग वरून पुढे जावे; अज्ञात कॉलम्सचा अंतर्गत मजबूद वाचला जात नाही.

या नियमाची शंभर-उंचीनुसार पडताळणी करता येते. Leaf नोड फील्ड्सच्या संख्येने common prefix ठरवतात, कॉलम शून्य बायट्स घेत असले तरी ते उपस्थित आहे की नाही ते ठरवता येते. वडील नोड मुल नोडचा header वाचल्यानंतर, दोन लांबीनुसार subtree कापून, त्या slice मध्ये recursively decode करते. त्यामुळे मुल नोड कितीही शेवटच्या कॉलम्स complete किंवा skip करून, वडील नोड subtree संपल्याच्या ठिकाणी पुढील sibling कॉलम वाचतो. प्रत्येक भेटलेला नोड फक्त एकदा वाचला जातो; अज्ञात subtrees skip करण्याचा वेळ subtree आकाराशी संबंधित नाही.

हा guarantee इनपुट फ्रेम valid असावा आणि दोन्ही बाजू common prefix एकांदा ठरवलेला असावा, यावर अवलंबून आहे. फ्रेममध्ये फील्ड नाव आणि टाइप्स नसतात, त्यामुळे same-width फील्ड क्रमबदल स्वतःपेक्षा ओळखायला मिळत नाही, आणि अज्ञात शेवटच्या कॉलम्सची अंतर्गत semantics verify करता येत नाही.

## कॉलम वैधता-पडताळणी

- bit-packed कॉलममधील प्रत्येक delta साठी `base + delta <= 255` असणं आवश्यक आहे, आणि शेवटच्या बाइटमधील वापरलेले नसलेले high bits शून्य असणं आवश्यक आहे. डिकोडर आधी bit-width ने संपूर्ण कॉलम overflow होत नाही याची पडताळणी करू शकतो, अन्यथा per-item तपासणी करावी.
- `PFOR` ring window वापरतो. `d = (value - base) mod 256` मानूया. `d < 15` असताना, nibble मध्ये `d` थेट लिहिणे आवश्यक आहे. इतर व्हॅल्यूसाठी marker `15` लिहितात, आणि मूळ बायट्स marker क्रमाने escape table मध्ये ठेवतात. Marker आणि table entries एक-एकाने match करायला हवीत.
- लांबी कॉलम `255` marker वापरून auxiliary कॉलममध्ये लांबी ठेवते. आधी प्रत्येक auxiliary व्हॅल्यू किमान `255` असणं तपासून, मग एकूण लांबी limit तपासा.
- स्ट्रिंग डिक्शनरी आधी प्रत्येक entry ची UTF-8 encoding तपासते, मग duplicate तपासते. hash समान असलेल्या candidate entries byte-by-byte तुलना करतात. नव्या indices `0` पासून first-occurrence क्रमाने वाढतात; आधी आलेले indices पुन्हा वापरले जाऊ शकतात. डिकोड करताना, प्रत्येक line आधी index तपासून, त्या line ची byte संख्या cumulative करून limit तपासून, आणि शेवटी सर्व entries वापरल्या आहेत याची पुष्टी करू.
- इन्कोडर sampling आधारे compression पद्धत निवडू शकतो. डिकोडर फक्त संपूर्ण डेटा किंवा demonstrable limit वर legitimate ठरवतो.

## डिकोडिंग मर्यादा

`decode` आणि `Buffer::decode` मध्ये default ने column-by-column expand लांबी limit लागते, default व्हॅल्यू `DEFAULT_LIMIT` (`2^24`). सेट्समध्ये त्या column मधील सर्व lines ची एकूण element संख्या, fixed-length arrays मध्ये expanded element संख्या, आणि स्ट्रिंग्समध्ये expanded UTF-8 byte एकूण यांच्यानुसार calculate केले जाते. Compression ratio limit ला प्रभावी करत नाही.

`decode_with_limit(raw, max_len)` आणि `Buffer::decode_with_limit(raw, max_len)` फक्त या call साठी adjust करतात. 64-bit प्लॅटफॉर्मवर `0..=2^30-1` specifty करता येतो, 32-bit प्लॅटफॉर्मवर कमाल `2^27-1` असतो, या range वरून जाण्यास `Error::Len` परतते. इन्कोड करताना default decode limit apply केली जात नाही. मोठ्या bulk डेटा हाताळताना, read बाजूला पुरेशी limit set करणे किंवा batches मध्ये encode करणे आवश्यक आहे. Limit फ्रेममध्ये actually decode केलेल्या कॉलम्सवरच constraint लागते. कमतर फील्ड्सच्या डिफॉल्ट व्हॅल्यू स्थानिक code ने construct होतात, caller ला त्यांचा overhead आणि outcome ची एकूण memory उपयोग स्वतंत्रपणे control करायला लागते.

## मूलभूत डिझाइन

- निश्चित little-endian：सर्व integer व float fixed little-endian क्रम व bit-width layout नुसार encode केले जातात; तयार byte-stream प्लॅटफॉर्म byte-order व pointer width वर अवलंबून नसते.
- कॉलम-आधारित storage व byte-plane विभाजन：समान नावाचे fields सलग cluster मध्ये साठवले जातात; integer (frame baseline subtraction नंतर) व float significant byte-plane नुसार विभाजित, `zlib` व `zstd` साठी local correlation वाढवते.
- Adaptive कॉलम encoding：byte-plane value distribution नुसार constant, bit-width packing, `PFOR` exception patch किंवा raw channel निवडतो; string कॉलम cardinality नुसार constant, bucketed dictionary व raw slice channel मध्ये switch करते.
- Vector primitive विलगीकरण：architecture-आधारित vector implementation आंतरिक एकसंगत core trait मध्ये centralize केले जाते; little-endian architecture SIMD path वर dispatch होते, उर्वरित architecture व tail-length scalar implementation वर fallback होते.
- डिकोडिंग completeness verification: deterministic नियमानुसार frame ending, canonical LEB128, node non-zero flag bijection, कॉलम बॉर्डर, compressed कॉलम शेवटी unused zero-padded bits, इन्म discriminant आणि UTF-8 validity यांची तपासणी करा.

## प्रदर्शन मूल्यमापन तपशील

${ ./bench/detail.md }
