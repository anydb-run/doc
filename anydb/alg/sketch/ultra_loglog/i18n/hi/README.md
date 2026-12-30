# ultra_loglog

`no_std` एवं `alloc` का समर्थन करने वाली UltraLogLog आधार-अनुमान लाइब्रेरी, Otmar Ertl द्वारा VLDB 2024 में प्रस्तावित 8-बिट रजिस्टर कोडिंग एवं बंद-रूप FGRA अनुमानक के कार्यान्वयन के साथ।

[fearless_simd](https://crates.io/crates/fearless_simd) का उपयोग कर रजिस्टर मर्ज के लिए वेक्टर्सित त्वरण, [libm](https://crates.io/crates/libm) से मानक-लाइब्रेरी-रहित गणितीय गणना, [ihash](https://crates.io/crates/ihash) से डिफ़ॉल्ट बाइट हैशिंग।

## प्रदर्शन परीक्षण

Apple Silicon रिलीज़ बिल्ड में बेचमार्क परीक्षण के मापित परिणाम नीचे दिए गए हैं।

मर्ज थ्रूपुट (वेक्टर्सित एवं स्केलर संदर्भ कार्यान्वयन की तुलना):

- `p=10` (1024-बाइट रजिस्टर): वेक्टर्सित `91.5 ns` (`11.19 GB/s`), स्केलर `941.9 ns`, त्वरण `10.30x`
- `p=12` (4096-बाइट रजिस्टर): वेक्टर्सित `370.9 ns` (`11.04 GB/s`), स्केलर `4150.9 ns`, त्वरण `11.19x`
- `p=14` (16384-बाइट रजिस्टर): वेक्टर्सित `1488.4 ns` (`11.01 GB/s`), स्केलर `26190.1 ns`, त्वरण `17.60x`

एकल एवं चतुर्-विस्तारित बैच इंसर्शन थ्रूपुट (10 लाख यादृच्छिक 64-बिट हैश):

- `p=10`: एकल `1.75 ns/op` (`570.5 M/s`), बैच `1.59 ns/op` (`630.5 M/s`)
- `p=12`: एकल `2.32 ns/op` (`431.2 M/s`), बैच `2.16 ns/op` (`463.4 M/s`)
- `p=14`: एकल `3.79 ns/op` (`263.6 M/s`), बैच `3.44 ns/op` (`290.7 M/s`)

सटीकता परीक्षण (आधार `100000`, 256 स्वतंत्र परीक्षण-समूह):

- `p=10` (मौलिक 1024 बाइट): औसत विचलन `-0.034%`, मापित सापेक्ष मानक त्रुटि `2.304%`, सैद्धांतिक मान `2.444%`, सम-मौलिक HyperLogLog सैद्धांतिक मान `3.250%`
- `p=12` (मौलिक 4096 बाइट): औसत विचलन `-0.162%`, मापित सापेक्ष मानक त्रुटि `1.200%`, सैद्धांतिक मान `1.222%`, सम-मौलिक HyperLogLog सैद्धांतिक मान `1.625%`

## विशेषताएँ

- सटीकता पैरामीटर सीमा `4..=20` पर प्रतिबन्धित है; सीमा से बाहर या सटीकता असंगति पर स्पष्ट रूप से त्रुटि लौटती है
- एकेलर-बाइट रजिस्टर `(k << 2) | h` से कोडेड, `0` खाली स्लॉट दर्शाता है, ऊपरी 6 बिट मुख्य रैंक दर्शाते हैं, निचले 2 बिट द्वितीयक इतिहास-बिट दर्शाते हैं
- इंसर्शन एवं मर्ज दोनों में समान रजिस्टर स्थानांतरण नियम साझा किए जाते हैं; विनिमय, सम्बद्धता एवं समवर्ती नियमों का पालन होता है
- मर्ज कोर शाखा-रहित वेक्टर निर्देशकों द्वारा कार्यान्वित, स्केलर संदर्भ कार्यान्वयन के साथ बाइट-दर-बाइट तुल्य
- जादुई-मान, संस्करण, सँचायी फ़ील्ड एवं रजिस्टर वैधता जाँच के साथ अंतर्निहित अनुक्रमणित स्वरूप; शून्य-कॉपी उधार-दृश्य से सीधा अनुमान का समर्थन
- शुद्ध सुरक्षित Rust कार्यान्वयन, शून्य `unsafe`

## उपयोग प्रदर्शन

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // दो स्वतंत्र स्केच में समान-अवयवों वाला कुंजी-समूह लिखें।
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // वेक्टर्सित रजिस्टर मर्ज का उपयोग करें।
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // अनुक्रमणित करें और शून्य-कॉपी उधार-दृश्य से मान्यता एवं पठन करें।
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## इंटरफ़ेस विवरण

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: सटीकता सीमाएँ एवं अनुक्रमणित शीर्षक-लंबाई स्थिरांक
- `UltraLogLog`: परिवर्तनीय आधार-अनुमान स्केच, जो `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref` उपलब्ध कराता है
- `UltraLogLogRef`: अनुक्रमणित बाइट पर आधारित शून्य-कॉपी केवल-पठन दृश्य, जो `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty` उपलब्ध कराता है
- `merge_bytes`: वेक्टर निर्देशकों पर आधारित in-place रजिस्टर-बाइट मर्ज फ़ंक्शन
- `merge_bytes_scalar`, `merge_reg_scalar`: स्केलर संदर्भ मर्ज फ़ंक्शन, तुल्यता मान्यता एवं तुलना परीक्षण हेतु
- `Error`: पैरामीटर मान्यता, मर्ज एवं अनुक्रमण-विरोधी विफलता पर लौटाई जाने वाली त्रुटि-सूची; `Display` एवं `core::error::Error` कार्यान्वित
