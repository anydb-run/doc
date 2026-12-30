# ordkey

स्टोरेज इंजन, इंडेक्स लेयर और ऑब्जेक्ट मेटाडेटा के लिए क्रम-संरक्षी द्विपक्षीय टपल-की एन्कोडिंग लाइब्रेरी, जो `no_std` और पूर्णतः सुरक्षित Rust का समर्थन करती है, और [fearless_simd](https://crates.io/crates/fearless_simd) के माध्यम से ज़ीरो-बाइट स्कैनिंग तथा बिटवाइज़ इन्वर्जन को तेज़ करती है।

एकैकीता, प्रीफ़िक्स-मुक्तता और सख्त क्रम-संरक्षी आइसोमॉर्फ़िज़्म को पूरा करती है; किसी भी टपल के जोड़ को अद्वितीय रूप से प्रतिलोमित किया जा सकता है, बिना किसी ह्यूरिस्टिक डेलीमिटर या कटौती-आधारित अनुमान के।

## विशेषताएँ

- निश्चित-चौड़ाई संख्यात्मक पूर्ण-क्रम मैपिंग: असंकेतित पूर्णांक, साइन-बिट उलटे संकेतित पूर्णांक, IEEE-754 पूर्ण-क्रम फ़्लोटिंग-पॉइंट और बूलिय
- लंबाई-परिवर्तनीय बाइट ज़ीरो-एस्केप एन्कोडिंग: आरोही क्रम में `0x00` को `0x00 0xFF` में एस्केप किया जाता है और `0x00 0x00` से समाप्त किया जाता है; सामान्य शून्य-बाइट-रहित इनपुट केवल 2 बाइट का ओवरहेड जोड़ता है, अवरोही क्रम इसका सटीक बिटवाइज़ पूरक होता है
- सटीक उपसर्ग ऊपरी सीमा: `prefix_end` और `bytes_prefix_bounds` न्यूनतम परस्पर-अपवर्जी ऊपरी सीमा की गणना करते हैं; पूर्ण `0xFF` इनपुट स्पष्ट रूप से `None` लौटाता है, जिससे मौन रैपअराउंड से बचा जाता है
- कठोर मानक डिकोडिंग: `KeyCursor` और बाइट डिकोडर ट्रंकेशन, अवैध एस्केप, अवैध बूलियन मान और अंतिम अव्यवस्थित बाइट्स को अस्वीकार करते हैं
- शून्य `unsafe` कार्यान्वयन, `no_std` और `alloc` वातावरण में चलाया जा सकता है

## उपयोग प्रदर्शन

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // संयुक्त ऑब्जेक्ट संस्करण टुपल एन्कोड करें: (डोमेन टैग, बकेट संख्या, ऑब्जेक्ट की, अवरोही टाइमस्टैम्प)।
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // सटीक अर्ध-खुला उपसर्ग अंतराल की गणना करें, जो डिलीमिटर कोलैप्सिंग स्किप-स्कैन का समर्थन करता है।
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## इंटरफ़ेस विवरण

- `KeyEncoder`: चेन करने योग्य टुपल एन्कोडर, बुनियादी प्रकारों के आरोही और अवरोही संस्करणों, समाप्त बाइट स्ट्रिंग और असमाप्त उपसर्ग लेखन का समर्थन करता है
- `KeySink`: एन्कोडर आउटपुट एब्स्ट्रैक्शन, डिफ़ॉल्ट कार्यान्वयन `Vec<u8>`
- `KeyCursor`: ज़ीरो-कॉपी क्रमिक डिकोडर, `finish` अंतिम अवशिष्ट बाइट्स का सख़्त सत्यापन करता है
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: स्वतंत्र बाइट-फ़ील्ड एन्कोडिंग/डिकोडिंग फ़ंक्शन
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: सटीक अर्ध-खुला उपसर्ग ऊपरी सीमा, इन-प्लेस वृद्धि, प्रत्यक्ष उत्तराधिकारी और अंतराल गणना फ़ंक्शन
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: निश्चित-लंबाई स्टैक ऐरे के लिए ज़ीरो-एलोकेशन एन्कोडिंग/डिकोडिंग फ़ंक्शन
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: वेक्टराइज़्ड बाइट स्कैनिंग और बिटवाइज़ इन्वर्जन सहायक फ़ंक्शन
- `Error`: एन्कोडिंग और डिकोडिंग त्रुटि एनम, `Display` और `core::error::Error` को लागू करता है
