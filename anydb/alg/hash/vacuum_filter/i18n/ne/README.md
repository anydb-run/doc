# vacuum_filter

डाइनामिक Vacuum Filter, उच्च लोडमा लेखन, खोज र हटाना समर्थन गर्छ; `no_std` र पोर्टेबल भेक्टराइजेसन परिदृश्यहरूको लागि।

Wang & Zhou (VLDB) को Alternate Range एड्रेसिङ र सममित इन्भोल्युशन म्यापिङमा आधारित; स्थानीयता कायम राख्दै उच्च स्लट प्रयोग दर समर्थन गर्छ। निष्कासन शृङ्खला सीमा नाघेमा उल्टो क्रममा सबै प्रतिस्थापन रोलब्याक गरी `Error::Full` फिर्ता गर्छ, लेखिएका कुञ्जीहरू नहिर्नु भनी सुनिश्चित गर्छ।

`Vf8` र `Vf16` का विभिन्न फिङ्गरप्रिन्ट चौडाइहरू उपलब्ध; दुवैमा शून्य `unsafe` भेक्टर बकेट मिलान कर्नेल अंतर्निहित छ। `no_std` वातावरणमा स्वचालित रूपमा लक्ष्य प्लेटफर्मको बेसलाइन ब्याकएन्ड प्रयोग गरिन्छ।

${ ./bench.md }

## प्रयोग

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // एउटा कुञ्जी हटाउनुहोस्; बाँकी लेखिएका कुञ्जीहरू पहुँचयोग्य रहन्छन्।
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // समूहगत खोजमा पूर्व-ह्यास मानहरू पुनःप्रयोग गरी अन्तर्व्यवस्थित भेक्टर मिलान अपनाइन्छ।
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 ले गलत सकारात्मक दर घटाउँछ; इन्टरफेस Vf8 सँग सममित रहन्छ।
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## इन्टरफेस

`Vf8` र `Vf16` ले सममित विधिहरूको समुच्चय उपलब्ध गराउँछन्:

- `with_capacity(item_n)`: लक्ष्य क्षमताअनुसार बकेट सरणी आवंटन गर्छ; खाली क्षमता र अत्यन्त सानो क्षमताका सीमाहरू स्वचालित रूपमा सम्हाल्छ।
- `insert_hash(hash)` / `insert_key(key)`: पूर्व-ह्यास मान वा मूल कुञ्जी लेख्छ; निष्कासन सीमा नाघेमा पूर्ण रूपमा रोलब्याक गरी `Error::Full` फिर्ता गर्छ।
- `contains_hash(hash)` / `contains_key(key)`: मुख्य र वैकल्पिक बकेटका फिङ्गरप्रिन्ट स्लटहरू समानान्तर रूपमा मिलान गर्छ।
- `contains_batch(hash_li, out)`: इनपुट र आउटपुट स्लाइसको साझा पूर्वप्रत्ययअनुसार समूहगत खोज गर्छ।
- `delete_hash(hash)` / `delete_key(key)`: मिलान भएको एउटा फिङ्गरप्रिन्ट प्रतिलिपि हटाउँछ; सफलतापूर्वक हटाइएको वा नहटाइएको फिर्ता गर्छ।
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: वर्तमान अवस्था र फिङ्गरप्रिन्ट भण्डारण खर्च पढ्छ।
- `clear()`: सबै स्लट खाली गर्छ तर पहिले नै आवंटन गरिएको मेमोरी कायम राख्छ।

## त्रुटि प्रकारहरू

- `Error::Full`: निष्कासन सीमा पुगेकाले थप सम्मिलन गर्न सकिँदैन; सबै परिवर्तनहरू पूर्ण रूपमा रोलब्याक गरिएका छन्।
- `Error::CapacityOverflow`: क्षमता गणना सम्भव एड्रेसेबल मेमोरी सीमाभन्दा बाहिर पुगेको छ।

## विशेषताहरू र निर्भरताहरू

डिफल्ट रूपमा `std` विशेषता सक्रिय हुन्छ, जसले रनटाइममा भेक्टर निर्देश डिस्प्याच सक्षम बनाउँछ; डिफल्ट विशेषता निष्क्रिय गरेपछि केवल `alloc` मा निर्भर हुन्छ।

- [ihash](https://crates.io/crates/ihash): मूल कुञ्जीको ह्यास गणना।
- [fearless_simd](https://crates.io/crates/fearless_simd): सुरक्षित र पोर्टेबल भेक्टर मिलान।
