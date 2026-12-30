# myers_dist

`no_std` का सपोर्ट करने वाली Myers bit-parallel edit distance और Ukkonen banded weighted Levenshtein distance लाइब्रेरी, जिसमें [fearless_simd](https://crates.io/crates/fearless_simd) पर आधारित shared prefix/suffix stripping builtin है।

Unit-cost सिनारियो में Myers bit-parallel path अपनाया जाता है, non-negative custom weights और threshold truncation वाले सिनारियो में Ukkonen asymmetric banded dynamic programming इस्तेमाल होता है, semantics PostgreSQL के `levenshtein` और `levenshtein_less_equal` के अनुरूप हैं।

## Performance Evaluation

Evaluation का environment Apple M2 Max है, `bench` configuration file (full linking enable होने पर optimization के साथ) का उपयोग करके actual test किया गया, सभी paths के validation fingerprint match करते हैं।

- ASCII लंबाई 16: Myers 63.12 ns, स्केलर डायनामिक प्रोग्रामिंग 250.68 ns (3.97× स्पीडअप)
- ASCII लंबाई 64: Myers 277.41 ns, स्केलर डायनामिक प्रोग्रामिंग 3581.13 ns (12.91× स्पीडअप)
- ASCII लंबाई 128: Myers 857.79 ns, स्केलर डायनामिक प्रोग्रामिंग 18604.90 ns (21.69× स्पीडअप)
- ASCII लंबाई 255: Myers 2176.60 ns, स्केलर डायनामिक प्रोग्रामिंग 69448.55 ns (31.91× स्पीडअप)
- Unicode लंबाई 16: कैरेक्टर स्लाइस 80.02 ns, स्ट्रिंग 122.71 ns, स्केलर डायनामिक प्रोग्रामिंग 337.07 ns (4.21× स्पीडअप)
- Unicode लंबाई 64: कैरेक्टर स्लाइस 369.12 ns, स्ट्रिंग 650.58 ns, स्केलर डायनामिक प्रोग्रामिंग 4393.22 ns (11.90× स्पीडअप)
- Unicode लंबाई 128: कैरेक्टर स्लाइस 1620.96 ns, स्ट्रिंग 1163.87 ns, स्केलर डायनामिक प्रोग्रामिंग 18795.30 ns (11.60× स्पीडअप)
- Unicode लंबाई 255: कैरेक्टर स्लाइस 3309.11 ns, स्ट्रिंग 4949.59 ns, स्केलर डायनामिक प्रोग्रामिंग 72872.69 ns (22.02× स्पीडअप)
- शेयर्ड प्रीफ़िक्स 256 बाइट (पोज़िशन 240 मिसमैच): वेक्टर पाथ 6.69 ns, स्केलर पाथ 95.93 ns (14.33× स्पीडअप)

## Features

- Shared prefix और suffix पहले SIMD से strip किए जाते हैं, UTF-8 strings character boundary पर converge होती हैं, जिससे core computation length कम हो जाता है
- Unit-cost के लिए Myers bit-parallel algorithm: short inputs single-word path से जाते हैं, medium inputs stack पर multi-word blocks से, और very long inputs `alloc` enabled होने पर heap allocation पर fallback करते हैं
- किसी भी non-negative insertion/deletion/substitution weights और threshold truncation का सपोर्ट, actual diagonal offset के अनुसार bandwidth constraint, zero-cost और asymmetric weights का proper handling
- Purely safe Rust implementation, zero `unsafe`, `alloc` disabled होने पर भी stack capacity के भीतर allocation-free execution संभव है

## Usage Demo

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // यूनिट-कॉस्ट बाइट एडिट डिस्टेंस (Myers बिट-पैरेलल)।
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD shared prefix और suffix length.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 स्ट्रिंग Unicode एडिट डिस्टेंस।
  let d_uni = try_edit_str("हिन्दी_परीक्षण_प्रीफिक्स_क_ख_ग_सफिक्स", "हिन्दी_परीक्षण_प्रीफिक्स_क_घ_ग_छ_सफिक्स").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL semantics के अनुरूप weighted Levenshtein distance.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Negative weights को reject करता है।
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Interface Documentation

- `Cost`: non-negative operation weight struct, जिसमें `ins`, `del`, `sub` fields और `UNIT`, `new`, `try_new`, `is_unit` शामिल हैं
- `Error`: error enum, जिसमें `NegativeCost`, `InputTooLong`, `Overflow` शामिल हैं, और जो `Display` तथा `core::error::Error` को implement करता है
- `edit_bytes`: unit-cost byte slice edit distance (`alloc` feature enable करना आवश्यक है)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: error लौटा सकने वाले unit-cost edit distance, allocation-free `no_std` calls का सपोर्ट
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: किसी भी non-negative weight के तहत exact weighted edit distance
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: threshold truncation के साथ weighted edit distance, जो `min(distance, max_d + 1)` लौटाता है
- `common_prefix_len`, `common_suffix_len`: vector instructions के आधार पर longest shared byte prefix और suffix की length की गणना करते हैं
