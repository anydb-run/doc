# myers_dist

ស្រុះស្រាវដែលគាំទ្រ `no_std` សម្រាប់ចម្ងាយកែសម្រួល Myers ប៉ារ៉ាឡែលកម្រិតប៊ីត និង Ukkonen ខ្សែបន្ទាត់មានទម្ងន់ Levenshtein ដែលមានវិធីដកចំណងជើងរួម និងចំណងជើងរួមខាងក្រោយស្រាប់ ដោយផ្អែកលើ [fearless_simd](https://crates.io/crates/fearless_simd)។

ករណីតម្លៃប្រតិបត្តិករស្មើគ្នា ប្រើផ្លូវប៉ារ៉ាឡែលកម្រិតប៊ីតរបស់ Myers ចំណែកករណីទម្ងន់ផ្ទាល់ខ្លួនមិនអវិជ្ជមាន និងការកាត់តាមកម្រិតកំណត់ ប្រើក្បួនឌីណាមិកខ្សែបន្ទាត់អស៊ីមេទ្រីរបស់ Ukkonen ដែលមានអត្ថន័យស្របគ្នានឹង `levenshtein` និង `levenshtein_less_equal` របស់ PostgreSQL។

## ការវាយតម្លៃប្រសិទ្ធភាព

បរិយាកាសវាយតម្លៃគឺ Apple M2 Max ដោយប្រើកំណត់រចនាសម្ព័ន្ធ `bench` (បង្កើនប្រសិទ្ធភាពនៅពេលភ្ជាប់គ្រប់ផ្នែក) ដើម្បីវាស់វែងជាក់ស្តែង ហើយមេរៀនផ្ទៀងផ្ទាត់នៃផ្លូវទាំងអស់ស្របគ្នា។

- ប្រវែង ASCII 16៖ Myers 63.12 ns, ក្បួនឌីណាមិកស្កាលែរ 250.68 ns (លឿន 3.97 ដង)
- ប្រវែង ASCII 64៖ Myers 277.41 ns, ក្បួនឌីណាមិកស្កាលែរ 3581.13 ns (លឿន 12.91 ដង)
- ប្រវែង ASCII 128៖ Myers 857.79 ns, ក្បួនឌីណាមិកស្កាលែរ 18604.90 ns (លឿន 21.69 ដង)
- ប្រវែង ASCII 255៖ Myers 2176.60 ns, ក្បួនឌីណាមិកស្កាលែរ 69448.55 ns (លឿន 31.91 ដង)
- ប្រវែង Unicode 16៖ ការកាត់តួអក្សរ 80.02 ns, ខ្សែអក្សរ 122.71 ns, ក្បួនឌីណាមិកស្កាលែរ 337.07 ns (លឿន 4.21 ដង)
- ប្រវែង Unicode 64៖ ការកាត់តួអក្សរ 369.12 ns, ខ្សែអក្សរ 650.58 ns, ក្បួនឌីណាមិកស្កាលែរ 4393.22 ns (លឿន 11.90 ដង)
- ប្រវែង Unicode 128៖ ការកាត់តួអក្សរ 1620.96 ns, ខ្សែអក្សរ 1163.87 ns, ក្បួនឌីណាមិកស្កាលែរ 18795.30 ns (លឿន 11.60 ដង)
- ប្រវែង Unicode 255៖ ការកាត់តួអក្សរ 3309.11 ns, ខ្សែអក្សរ 4949.59 ns, ក្បួនឌីណាមិកស្កាលែរ 72872.69 ns (លឿន 22.02 ដង)
- ចំណងជើងរួម 256 បាយត (មិនស្របនៅទីតាំង 240)៖ ផ្លូវវ៉ិចទ័រ 6.69 ns, ផ្លូវស្កាលែរ 95.93 ns (លឿន 14.33 ដង)

## លក្ខណៈពិសេស

- ចំណងជើងរួម និងចំណងជើងរួមខាងក្រោយត្រូវបានដកជាមុនដោយ SIMD ហើយខ្សែអក្សរ UTF-8 ត្រូវបានប្រមូលផ្តុំតាមព្រំដែនតួអក្សរ ដើម្បីកាត់បន្ថយប្រវែងគណនាស្នូល
- តម្លៃប្រតិបត្តិករស្មើគ្នាប្រើក្បួនដោះស្រាយប៉ារ៉ាឡែលកម្រិតប៊ីតរបស់ Myers៖ ទិន្នន័យខ្លីប្រើផ្លូវពាក្យតែមួយ ទិន្នន័យមធ្យមប្រើប្លុកពាក្យច្រើនលើស្តេក ហើយទិន្នន័យវែងខ្លាំងនឹងត្រឡប់ទៅប្រើការចែកចាយលើហ៊ីបនៅពេលបើក `alloc`
- គាំទ្រទម្ងន់បញ្ចូល លុប និងជំនួសណាមួយដែលមិនអវិជ្ជមាន ព្រមទាំងការកាត់តាមកម្រិតកំណត់ ដោយកំណត់ទទឹងខ្សែតាមការរំកិលបន្ទាត់អង្កត់ក្នុងជម្រាលជាក់ស្តែង ហើយដោះស្រាយបានត្រឹមត្រូវនូវតម្លៃសូន្យ និងទម្ងន់អស៊ីមេទ្រី
- ការអនុវត្ត Rust សុវត្ថិភាពសុទ្ធ គ្មាន `unsafe` ទាំងស្រុង ហើយនៅពេលបិទ `alloc` វានៅតែអាចដំណើរការដោយគ្មានការចែកចាយក្នុងដែនសមត្ថភាពស្តេក

## ឧទាហរណ៍ប្រើប្រាស់

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // ចម្ងាយកែសម្រួលបាយតដែលមានតម្លៃប្រតិបត្តិករស្មើគ្នា (Myers ប៉ារ៉ាឡែលកម្រិតប៊ីត)។
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // ប្រវែងចំណងជើងរួម និងចំណងជើងរួមខាងក្រោយដោយ SIMD។
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // ចម្ងាយកែសម្រួល Unicode សម្រាប់ខ្សែអក្សរ UTF-8។
  let d_uni = try_edit_str("ខ្មែរតេស្តចំណងជើង_កខក_ចុងក្រោយ", "ខ្មែរតេស្តចំណងជើង_កឿកឮ_ចុងក្រោយ").expect("ត្រឹមត្រូវ");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // ចម្ងាយ Levenshtein មានទម្ងន់ដែលស្របតាមអត្ថន័យរបស់ PostgreSQL។
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // មិនអនុញ្ញាតទម្ងន់អវិជ្ជមាន។
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ការពិពណ៌នាអំពីចំណុចប្រទាក់

- `Cost`៖ រចនាសម្ព័ន្ធទម្ងន់ប្រតិបត្តិករមិនអវិជ្ជមាន ដែលមានវាល `ins`、`del`、`sub` ព្រមទាំង `UNIT`、`new`、`try_new`、`is_unit`
- `Error`៖ ប្រភេទកំហុស ដែលរួមមាន `NegativeCost`、`InputTooLong`、`Overflow` ហើយអនុវត្ត `Display` និង `core::error::Error`
- `edit_bytes`៖ ចម្ងាយកែសម្រួលបាយតស្លាយដែលមានតម្លៃប្រតិបត្តិករស្មើគ្នា (ត្រូវបើកលក្ខណៈ `alloc`)
- `try_edit_bytes`、`try_edit_chars`、`try_edit_str`៖ ចម្ងាយកែសម្រួលដែលមានតម្លៃប្រតិបត្តិករស្មើគ្នា ដែលអាចបង្ហាញកំហុស គាំទ្រការហៅប្រើ `no_std` ដោយគ្មានការចែកចាយ
- `try_distance_bytes`、`try_distance_chars`、`try_distance_str`៖ ចម្ងាយកែសម្រួលមានទម្ងន់ដែលត្រឹមត្រូវក្រោមទម្ងន់ណាមួយដែលមិនអវិជ្ជមាន
- `try_distance_bytes_less_equal`、`try_distance_chars_less_equal`、`try_distance_str_less_equal`៖ ចម្ងាយកែសម្រួលមានទម្ងន់ដែលមានការកាត់តាមកម្រិតកំណត់ ដោយបង្ហាញ `min(distance, max_d + 1)`
- `common_prefix_len`、`common_suffix_len`៖ គណនាប្រវែងចំណងជើងរួម និងចំណងជើងរួមខាងក្រោយវែងបំផុតដោយផ្អែកលើការបញ្ជាវ៉ិចទ័រ
