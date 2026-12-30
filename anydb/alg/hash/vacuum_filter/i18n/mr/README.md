# vacuum_filter

डायनॅमिक Vacuum Filter, उच्च लोडवरील लेखन, क्वेरी आणि डिलीशनला समर्थन देते; `no_std` आणि पोर्टेबल व्हेक्टराइझेशन परिदृश्यांसाठी तयार केलेले.

Wang & Zhou (VLDB) यांच्या Alternate Range अॅड्रेसिंग आणि सममित पेअरिंग मॅपिंगवर आधारित, स्थानिकता कायम राखताना उच्च स्लॉट वापरदराला समर्थन देते. निष्कासन साखळीची मर्यादा ओलांडल्यास सर्व बदल उलट्या क्रमाने रोलबॅक करून `Error::Full` परत केले जाते, त्यामुळे आधीच लिहिलेली कीज हरपणार नाहीत.

`Vf8` आणि `Vf16` या वेगवेगळ्या फिंगरप्रिंट रुंदी उपलब्ध असून, दोन्हीमध्ये शून्य `unsafe` व्हेक्टर-बकेट मॅचिंग कर्नेल अंतर्निहित आहे; `no_std` परिवेशात लक्ष्य प्लॅटफॉर्मचा बेसलाइन बॅकएंड आपोआप वापरला जातो.

${ ./bench.md }

## वापर

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // एक की डिलीट करा; बाकीची आधीच लिहिलेली कीज अजूनही सुलभ राहतात.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // बॅच क्वेरीमध्ये पूर्व-हॅश पुनःवापरले जातात आणि इंटरलीव्ह्ड व्हेक्टर मॅचिंग वापरले जाते.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 चुकीच्या सकारात्मक परिणामांचा दर कमी करते आणि त्याचे इंटरफेस Vf8 शी सममित राहते.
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

## इंटरफेस

`Vf8` आणि `Vf16` सममित पद्धतींचा संच उपलब्ध करून देतात:

- `with_capacity(item_n)`: लक्ष्य क्षमतेनुसार बकेट अॅरे वाटप करते; रिक्त किंवा अत्यल्प क्षमतेच्या सीमास्थितींचा स्वयंचलितपणे निपटारा करते.
- `insert_hash(hash)` / `insert_key(key)`: पूर्व-हॅश किंवा मूळ की लिहिते; निष्कासनाची मर्यादा ओलांडल्यास सर्व बदल पूर्णपणे रोलबॅक करून `Error::Full` परत करते.
- `contains_hash(hash)` / `contains_key(key)`: मुख्य आणि पर्यायी बकेटमधील फिंगरप्रिंट स्लॉट्सची समांतर मॅचिंग करते.
- `contains_batch(hash_li, out)`: इनपुट आणि आउटपुट स्लाइसमधील सामायिक प्रीफिक्सनुसार बॅच क्वेरी करते.
- `delete_hash(hash)` / `delete_key(key)`: जुळणारा फिंगरप्रिंट कॉपी हटवते आणि डिलीशन यशस्वी झाले की नाही ते परत करते.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: सध्याची स्थिती आणि फिंगरप्रिंट संग्रहणाचा खर्च वाचते.
- `clear()`: सर्व स्लॉट्स स्वच्छ करते, परंतु आधीच वाटप केलेली मेमरी जतन करून ठेवते.

## त्रुटी प्रकार

- `Error::Full`: निष्कासनाची मर्यादा गाठल्यामुळे पुढील इन्सर्शन शक्य नाही; सर्व बदल आधीच पूर्णपणे रोलबॅक केले जातात.
- `Error::CapacityOverflow`: क्षमतेची गणना पत्ता लावता येणाऱ्या मेमरीच्या मर्यादेपेक्षा जास्त आहे.

## वैशिष्ट्ये आणि अवलंबित्वे

रनटाइममध्ये व्हेक्टर इन्स्ट्रक्शन डिस्पॅच सक्रिय करण्यासाठी डीफॉल्टने `std` वैशिष्ट्य सुरू केलेले आहे; डीफॉल्ट वैशिष्ट्य बंद केल्यानंतर केवळ `alloc` वर अवलंबित्व राहते.

- [ihash](https://crates.io/crates/ihash): मूळ कीचे हॅश कॅल्क्युलेशन.
- [fearless_simd](https://crates.io/crates/fearless_simd): सुरक्षित आणि पोर्टेबल व्हेक्टर मॅचिंग.
