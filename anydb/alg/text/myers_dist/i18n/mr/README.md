# myers_dist

`no_std` समर्थित करणारी Myers बिट-समांतर एडिट डिस्टन्स आणि Ukkonen पट्टीदार वेटेड Levenshtein डिस्टन्स लायब्रेरी, यात [fearless_simd](https://crates.io/crates/fearless_simd) वर आधारित सामायिक उपसर्ग-परसर्ग काढण्याची सुविधा अंगभूत आहे.

एकक-लाभ परिदृश्यांसाठी Myers बिट-समांतर मार्ग, अऋण सानुकूलित वेट आणि थ्रेशोल्ड ट्रंकेशन परिदृश्यांसाठी Ukkonenचा असममित पट्टीदार डायनॅमिक प्रोग्रामिंग; सिमॅन्टिक्स PostgreSQL मधील `levenshtein` व `levenshtein_less_equal` शी सुसंगत आहे.

## कार्यक्षमता मूल्यांकन

मूल्यांकन पर्यावरण Apple M2 Max; `bench` कॉन्फिग फायल वापरून (पूर्ण लिंकिंग सक्षम असताना ऑप्टिमाइझेशन) प्रत्यक्ष चाचण्या घेण्यात आल्या, सर्व पथांचे व्हेरिफिकेशन फिंगरप्रिंट समान आहेत.

- ASCII लांबी 16: Myers 63.12 ns, स्केलर डायनॅमिक प्रोग्रामिंग 250.68 ns (3.97 पट सुधारणा)
- ASCII लांबी 64: Myers 277.41 ns, स्केलर डायनॅमिक प्रोग्रामिंग 3581.13 ns (12.91 पट सुधारणा)
- ASCII लांबी 128: Myers 857.79 ns, स्केलर डायनॅमिक प्रोग्रामिंग 18604.90 ns (21.69 पट सुधारणा)
- ASCII लांबी 255: Myers 2176.60 ns, स्केलर डायनॅमिक प्रोग्रामिंग 69448.55 ns (31.91 पट सुधारणा)
- Unicode लांबी 16: कॅरेक्टर स्लाइस 80.02 ns, स्ट्रिंग 122.71 ns, स्केलर डायनॅमिक प्रोग्रामिंग 337.07 ns (4.21 पट सुधारणा)
- Unicode लांबी 64: कॅरेक्टर स्लाइस 369.12 ns, स्ट्रिंग 650.58 ns, स्केलर डायनॅमिक प्रोग्रामिंग 4393.22 ns (11.90 पट सुधारणा)
- Unicode लांबी 128: कॅरेक्टर स्लाइस 1620.96 ns, स्ट्रिंग 1163.87 ns, स्केलर डायनॅमिक प्रोग्रामिंग 18795.30 ns (11.60 पट सुधारणा)
- Unicode लांबी 255: कॅरेक्टर स्लाइस 3309.11 ns, स्ट्रिंग 4949.59 ns, स्केलर डायनॅमिक प्रोग्रामिंग 72872.69 ns (22.02 पट सुधारणा)
- सामायिक उपसर्ग 256 बाइट्स (स्थान 240 येथे मिसमॅच): व्हेक्टर मार्ग 6.69 ns, स्केलर मार्ग 95.93 ns (14.33 पट सुधारणा)

## वैशिष्ट्ये

- सामायिक उपसर्ग आणि परसर्ग प्रथम SIMD द्वारे काढले जातात; UTF-8 स्ट्रिंग्स कॅरेक्टर बॉंडरीजवर कन्व्हर्ज होतात, कोर कॉम्प्युटेशन लांबी कमी होते
- एकक-लाभसाठी Myers बिट-समांतर अल्गोरिदम वापरला जातो: छोटे इनपुट सिंगल-वर्ड मार्ग घेतात, मध्यम इनपुट स्टॅकवरील मल्टी-वर्ड ब्लॉक वापरतात, अतिसाधार्य इनपुटसाठी `alloc` सक्षम असल्यास हीप अलोकेशनकडे परतले जाते
- कोणत्याही अऋण इन्सर्शन, डिलीशन, सब्स्टिट्यूशन वेट आणि थ्रेशोल्ड ट्रंकेशनला समर्थन; वास्तविक डायगोनल ऑफसेटनुसार बँडविड्थ मर्यादित, शून्य-लाभ आणि असममित वेटची योग्य रीतीने हाताळणी
- शुद्ध सुरक्षित Rust अंमलबजावणी, शून्य `unsafe`; `alloc` निष्क्रिय असतानाही स्टॅक क्षमतेच्या मर्यादेत अलोकेशनशिवाय चालू शकते

## वापराचे उदाहरण

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // एकक-लाभ बाइट एडिट डिस्टन्स (Myers बिट-समांतर).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD सामायिक उपसर्ग आणि परसर्गाची लांबी.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 स्ट्रिंगचे Unicode एडिट डिस्टन्स.
  let d_uni = try_edit_str("चीनी_टेस्ट_उपसर्ग_अ_ब_क_परसर्ग", "चीनी_टेस्ट_उपसर्ग_अ_ड_क_ए_परसर्ग").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL सिमॅन्टिक्सशी सुसंगत वेटेड Levenshtein डिस्टन्स.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ऋण वेट नाकारले जातात.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## इंटरफेस स्पष्टीकरण

- `Cost`: अऋण ऑपरेशन वेट स्ट्रक्चर; `ins`, `del`, `sub` फील्ड व `UNIT`, `new`, `try_new`, `is_unit` यांचा समावेश आहे
- `Error`: त्रुटी एन्युम; `NegativeCost`, `InputTooLong`, `Overflow` यांचा समावेश; `Display` व `core::error::Error` लागू करते
- `edit_bytes`: एकक-लाभ बाइट स्लाइस एडिट डिस्टन्स (`alloc` फीचर सक्षम असणे आवश्यक)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: त्रुटी परत करू शकणाऱ्या एकक-लाभ एडिट डिस्टन्स; अलोकेशनशिवाय `no_std` कॉलला समर्थन
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: कोणत्याही अऋण वेटखाली अचूक वेटेड एडिट डिस्टन्स
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: थ्रेशोल्ड ट्रंकेशनसह वेटेड एडिट डिस्टन्स; `min(distance, max_d + 1)` परत करते
- `common_prefix_len`, `common_suffix_len`: व्हेक्टर इंस्ट्रक्शन्सवर आधारित सर्वात लांब सामायिक बाइट उपसर्ग व परसर्गाची लांबी
