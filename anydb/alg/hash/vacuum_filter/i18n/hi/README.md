# vacuum_filter

गतिशील Vacuum Filter, उच्च-लोड लेखन, क्वेरी और हटाने का समर्थन, `no_std` और पोर्टेबल वेक्टराइज़ेशन परिदृश्यों के लिए।

Wang & Zhou (VLDB) के Alternate Range एड्रेसिंग और सममित इनवोल्यूशन मैपिंग पर आधारित, लोकैलिटी को बनाए रखते हुए उच्च स्लॉट उपयोग दर का समर्थन। एविकशन शृंखला की सीमा पार होने पर उल्टे क्रम में सभी प्रतिस्थापनों को रोल बैक किया जाता है और `Error::Full` लौटाया जाता है, जिससे पहले से लिखे गए कीज़ हाने से सुरक्षित रहते हैं।

`Vf8` और `Vf16` की अलग-अलग फिंगरप्रिंट चौड़ाई उपलब्ध कराई जाती है, दोनों में शून्य `unsafe` वेक्टर बकट मैचिंग कर्नेल अंतर्निहित है; `no_std` पर्यावरण में स्वतः लक्ष्य प्लेटफ़ॉर्म बेसलाइन बैकएंड का उपयोग होता है।

${ ./bench.md }

## उपयोग

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // एक की हटाया जाता है, बाक़ी लिखे गए की पहुँच योग्य रहते हैं।
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // बैच क्वेरी में पूर्व-हाश मान पुनर्भुक्त होते हैं और इंटरलीव्ड वेक्टर मैचिंग का प्रयोग होता है।
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 फॉलस-पॉज़िटिव दर घटाता है, इंटरफ़ेस Vf8 के साथ सममित रहता है।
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

## इंटरफ़ेस

`Vf8` और `Vf16` सममित विधि संग्रह प्रदर्शित करते हैं:

- `with_capacity(item_n)`: लक्ष्य क्षमता के अनुसार बकट एरे का आवंटन होता है, खाली क्षमता और अत्यंत न्यून क्षमता सीमाएँ स्वतः संचालित होती हैं।
- `insert_hash(hash)` / `insert_key(key)`: पूर्व-हाश मान या मूल की लिखता है; एविकशन सीमा पार होने पर पूर्ण रोलबैक और `Error::Full` लौटता है।
- `contains_hash(hash)` / `contains_key(key)`: प्रमुख बकट और बैकअप बकट के फिंगरप्रिंट स्लॉट का समानांतर मिलान।
- `contains_batch(hash_li, out)`: इनपुट और आउटपुट स्लाइस के सामान्य प्रारंभ के आधार पर बैच क्वेरी।
- `delete_hash(hash)` / `delete_key(key)`: एक मिले हुए फिंगरप्रिंट प्रति की प्रतिलिपि को हटाता है, हटाने की सफलता लौटती है।
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: वर्तमान अवस्था और फिंगरप्रिंट स्टोरेज खर्च पढ़ता है।
- `clear()`: सभी स्लॉट खाली करता है और आवंटित स्मृति को बनाए रखता है।

## त्रुटि प्रकार

- `Error::Full`: एविकशन सीमा पहुँचने पर आगे इंसरशन संभव नहीं, सारा रोलबैक पूर्ण।
- `Error::CapacityOverflow`: क्षमता गणना एड्रेस करने योग्य स्मृति सीमा से बाहर।

## फीचर और निर्भरताएँ

मूलतः `std` फीचर सक्षम रहता है ताकि रनटाइम वेक्टर निर्देशक वितरण सक्रिय हो; डिफ़ॉल्ट फीचर बंद करने पर केवल `alloc` पर निर्भरता।

- [ihash](https://crates.io/crates/ihash): मूल की हाश गणना।
- [fearless_simd](https://crates.io/crates/fearless_simd): सुरक्षित पोर्टेबल वेक्टर मैचिंग।
