# myers_dist

`no_std` समर्थन भएको Myers बिट-समाङ्कृत सम्पादन दूरी र Ukkonen पट्टीदार भारित Levenshtein दूरी पुस्तकालय, [fearless_simd](https://crates.io/crates/fearless_simd) आधारित साझा पूर्वपद–पश्चपद हटाइमाई आन्तरिक रूपमा समावेश छ।

एकरूप लागत अवस्थामा Myers बिट-समाङ्कृत पथ अपनाइन्छ, ऋणात्मक नभएका कस्टम भार र सीमा कटाइ अवस्थामा Ukkonen असममित पट्टीदार गतिशील नियोजन अपनाइन्छ, अर्थ PostgreSQL को `levenshtein` र `levenshtein_less_equal` सँग मेल खान्छ।

## प्रदर्शन मापन

मापन वातावरण Apple M2 Max हो, `bench` प्रोफाइल (पूर्ण लिंकिङ सक्रिय गर्दा अनुकूलन) प्रयोग गरी वास्तविक परीक्षण गरिएको छ, सबै पथ प्रमाणीकरण अङ्गुलीचिह्न एकरूप छन्।

- ASCII लम्बाइ 16: Myers 63.12 ns, स्केलर गतिशील नियोजन 250.68 ns (त्वरण 3.97 गुणा)
- ASCII लम्बाइ 64: Myers 277.41 ns, स्केलर गतिशील नियोजन 3581.13 ns (त्वरण 12.91 गुणा)
- ASCII लम्बाइ 128: Myers 857.79 ns, स्केलर गतिशील नियोजन 18604.90 ns (त्वरण 21.69 गुणा)
- ASCII लम्बाइ 255: Myers 2176.60 ns, स्केलर गतिशील नियोजन 69448.55 ns (त्वरण 31.91 गुणा)
- Unicode लम्बाइ 16: अक्षर स्लाइस 80.02 ns, अङ्कीय माला 122.71 ns, स्केलर गतिशील नियोजन 337.07 ns (त्वरण 4.21 गुणा)
- Unicode लम्बाइ 64: अक्षर स्लाइस 369.12 ns, अङ्कीय माला 650.58 ns, स्केलर गतिशील नियोजन 4393.22 ns (त्वरण 11.90 गुणा)
- Unicode लम्बाइ 128: अक्षर स्लाइस 1620.96 ns, अङ्कीय माला 1163.87 ns, स्केलर गतिशील नियोजन 18795.30 ns (त्वरण 11.60 गुणा)
- Unicode लम्बाइ 255: अक्षर स्लाइस 3309.11 ns, अङ्कीय माला 4949.59 ns, स्केलर गतिशील नियोजन 72872.69 ns (त्वरण 22.02 गुणा)
- साझा पूर्वपद 256 बाइट (स्थान 240 मा भिन्नता): दिशाङ्क पथ 6.69 ns, स्केलर पथ 95.93 ns (त्वरण 14.33 गुणा)

## विशेषताहरू

- साझा पूर्वपद र साझा पश्चपद पहिले SIMD हटाइमाई हुन्छन्, UTF-8 अङ्कीय मालाहरू अक्षर सीमासँग मिल्दो गरिन्छन्, मूल गणनाको लम्बाइ घट्छ
- एकरूप लागतमा Myers बिट-समाङ्कृत अल्गोरिदम प्रयोग गरिन्छ: छोटो इनपुट एकल वर्ड पथ अपनाउँछ, मध्यम इनपुट स्ट्याकमा बहुवर्ड ब्लक अपनाउँछ, अत्यधिक लामो इनपुट `alloc` सक्रिय गर्दा हेप आसुनौलीमा फिर्ता जान्छ
- कुनै पनि गैर-ऋणात्मक संवर्धन-मोचन-प्रतिस्थापन भार र सीमा कटन समर्थन, वास्तविक कर्ण विचलनद्वारा बैंडविथ प्रतिबन्ध, शून्य लागत र असममित भारको सही प्रक्रिया
- शुद्ध सुरक्षित Rust कार्यान्वयन, शून्य `unsafe`, `alloc` निरस हुँदा पनि स्ट्याक क्षमता भित्र अविभाजनसहित सञ्चालन हुन्छ

## प्रयोगको दृष्टान्त

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // एकाइ लागत बाइट एडिट डिस्टन्स (Myers बिट-समांतरता)।
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD साझा प्रत्यारोह्य र साझा अधीरोह्य लम्बाइ।
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 स्ट्रिङ Unicode एडिट डिस्टन्स।
  let d_uni = try_edit_str("नेपाली_परीक्षण_प्रत्यारोह्य_कखग_अधिरोह्य", "नेपाली_परीक्षण_प्रत्यारोह्य_कचगघ_अधिरोह्य").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL सैम्यन्टिक्ससँग मिल्ने भारित Levenshtein दूरी।
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ऋणात्मक भार अस्वीकार।
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## इन्टरफेस वर्णन

- `Cost`ः गैर-ऋणात्मक सञ्चालन भार संरचना, `ins`, `del`, `sub` क्षेत्र र `UNIT`, `new`, `try_new`, `is_unit` समावेश
- `Error`ः त्रुटि एनम्, `NegativeCost`, `InputTooLong`, `Overflow` समेट्ने, `Display` र `core::error::Error` कार्यान्वयन
- `edit_bytes`ः एकाइ लागत बाइट स्लाइस एडिट डिस्टन्स (`alloc` विशेषता सशक्त हुनुपर्छ)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`ः त्रुटि फिर्ता गर्न सक्ने एकाइ लागत एडिट डिस्टन्स, अविभाजन `no_std` आह्वान समर्थन
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`ः कुनै पनि गैर-ऋणात्मक भारमा सटीक भारित एडिट डिस्टन्स
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`ः सीमा कटनसहितको भारित एडिट डिस्टन्स, `min(distance, max_d + 1)` फिर्ता
- `common_prefix_len`, `common_suffix_len`ः भेक्टर निर्देशिकामा आधारित लामो साझा बाइट प्रत्यारोह्य र अधीरोह्य लम्बाइ गणना
