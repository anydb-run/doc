# ordkey

सङ्ग्रह इन्जिन, इन्डेक्स स्तर र वस्तु मेटाडाटाका लागि क्रम-सुरक्षित द्वैत-प्रतिबिम्ब टुपल कुञ्जी एन्कोडिङ पुस्तकालय, `no_std` र शुद्ध सुरक्षित Rust को समर्थन गर्छ, [fearless_simd](https://crates.io/crates/fearless_simd) को सहायताले शून्य-बाइट स्क्यान र बिट-व्युत्क्रम त्वरण गर्छ।

एक-प्रति-एकता, पूर्वपद-रहितता र कठोर क्रम-सुरक्षित समासकाल्यता पूरा गर्छ, कुनै पनि टुपल जोडा एकल रूपमा विलोम डिकोड हुन्छ, सार्वपर्यक विभाजन-चिह्न वा छेड-छाड अनुमान राखिँदैन।

## विशेषता

- स्थिर-चौडा संख्यात्मक पूर्ण-क्रम प्रतिबिम्ब: अचिन्ह पूर्णसंख्या, चिन्ह-बिट-उल्ट्याइसहितको चिह्नित पूर्णसंख्या, IEEE-754 पूर्ण-क्रम तैर्यमान र बूलियन मानहरू समेटिन्छ, साथै बिट-व्युत्क्रमसहितको कठोर अवरोही भिन्त पनि समर्थित छ
- चर-चौडा बाइट शून्य-एस्केप एन्कोडिङ: आरोही क्रममा `0x00` लाई `0x00 0xFF` मा एस्केप गरी `0x00 0x00` ले समापन गरिन्छ, सामान्य शून्य-बाइट-रहित इनपुटले केवल 2 बाइट थप खर्च गर्छ, अवरोही क्रम यसको सटीक बिट-पूरक हुन्छ
- सटीक पूर्वपद-माथिको सीमा: `prefix_end` र `bytes_prefix_bounds` ले न्यूनतम परस्पर-विरोधीसी माथिको सीमा गणना गर्छन्, समग्र `0xFF` इनपुटले स्पष्ट रूपमा `None` फर्काउँछ, मौन लपिटो नभएको सुनिश्चित गर्छ
- कठोर विनियम डिकोडिङ: `KeyCursor` र बाइट डिकोडरले छेड-छाड, गैर-कानुनी एस्केप, गैर-कानुनी बूलियन मान र अन्त्यमा गन्दु बाइट अस्वीकार गर्छ
- शून्य `unsafe` कार्यान्वयन, `no_std` थप `alloc` वातावरणमा सञ्चालन गर्न सकिन्छ

## प्रयोग अभ्यास

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // संयोजन वस्तु संस्करण टुपल एन्कोड गर्छ: (डोमेन लेबल, बकेट नम्बर, वस्तु कुञ्जी, अवरोही टाइमस्ट्याम्प)।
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

  // सटीक अर्ध-खुला पूर्वपद अन्तराल गणना गर्छ, विभाजन-चिह्न सन्निविध सकेट-स्क्यानको आधार हुन्छ।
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

## इन्टरफेस विवरण

- `KeyEncoder`: श्रृंखला-आधारित टुपल एन्कोडर, आधारभूत प्रकारका आरोही र अवरोही भिन्त, समापन बाइट शृंख्ला र असमापन पूर्वपद लेखन समर्थन गर्छ
- `KeySink`: एन्कोडर आउटपुट अमूर्तता, डिफाल्ट कार्यान्वयन `Vec<u8>`
- `KeyCursor`: शून्य-कपी अनुक्रमिक डिकोडर, `finish` ले अन्त्यमा अवशेष बाइट नभएको कठोर रूपमा प्रमाणित गर्छ
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: स्वतन्त्र बाइट क्षेत्र एन्कोड-डिकोड फलनहरू
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: सटीक अर्ध-खुला पूर्वपद माथिको सीमा, स्थान-मा वर्धन, प्रत्यक्ष उत्तराधिकारी र अन्तराल गणना फलनहरू
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: स्थिर-चौडा स्ट्याक ऐरे शून्य-आवंडन एन्कोड-डिकोड फलनहरू
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: भेकटराइज्ड बाइट स्क्यान र बिट-व्युत्क्रम सहायक फलनहरू
- `Error`: एन्कोडिङ र डिकोडिङ त्रुटी एनुमेरेसन, `Display` र `core::error::Error` कार्यान्वयन गर्छ
