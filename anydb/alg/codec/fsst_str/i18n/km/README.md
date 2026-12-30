# fsst_str

បណ្ណាល័យធាត់ខ្សែអក្សរខ្លីដែលផ្អែកលើអាល់យូរិទ្ម FSST តារាងសញ្ញាស្តាទិក គាំទ្រការបំបែកខ្សែអក្សរខ្លីតែមួយឯករាជ្យ និងបរិយាកាសគ្មានបណ្ណាល័យស្តង់ដារ។

សមស្របសម្រាប់អត្ថបទខ្លីដែលមានកម្រិតការកើតឡើងវិញខ្ពស់ ដូចជា URL ផ្លូវឯកសារ សោភ្ញៀវ និងដែនកំណត់ឯកសារ។

ដោយជួយពី [fearless_simd](https://crates.io/crates/fearless_simd) ស្កែន byte ត្រលប់ ហើយនៅលើប្លុកទិន្នន័យគ្មានត្រលប់ ទៅតាមផ្លូវចម្លងសញ្ញាគ្មានសាខា។

${ ./bench.md }

## លក្ខណៈ

- បំបែកខ្សែអក្សរខ្លីតែមួយតាមចៃដន្យ មិនចាំបាច់បំបែកទិន្នន័យគ្រប់ផ្នែកទាំងអស់
- បណ្ដុះតារាងសញ្ញាស្តាទិកជាច្រើនវគ្គ ជ្រើសរើសខ្សែអក្សរខ្លីដែលកើតឡើញញឹកញាប់តាមផលប្រាក់ចេញ
- ការរៀបរាងតារាងសញ្ញាស្តាទិកសង្ខេបដែលកំណត់បាន និងពិនិត្យទម្រង់ដោយម៉ាត់ ទិន្នន័យខូចត្រឡប់កំហុស មិនបង្កកម្មវិធីរដួល
- ស្កែនត្រលប់ប្រើ SIMD ដែលអាចផ្ទេរបាន និងមានសុវត្ថិភាព ដោយលំនាំបើកស្វែងរកឈុតបញ្ជាពេលដំណើរការ បន្ទាប់ពីបិទលក្ខណៈដល់ទម្រ អាចប្រើក្នុងបរិយាកាសគ្មានបណ្ណាល័យស្តង់ដារ
- កូដមិនមានសុវត្ថិភាពសូន្យ ការពឹងផ្អែកបន្ថែមពេលដំណើរការសូន្យ

## ការបង្ហាញរបៀបប្រើ

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // បណ្ដុះតារាងសញ្ញាស្តាទិកពីជំរើស
  let compressor = Compressor::train(&sample_li);
  // រៀបរាងតារាងសញ្ញា និងពិនិត្យការដោះរៀបរាងដោយម៉ាត់
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // ប្រើវិញ buffer ចេញដើម្បីធ្វើការធាត់ និងបំបែក
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## ការពណ៌នាអ៊ីនတာហ្វេស

### Compressor

- `train`៖ ទទួល slice ជំរើស ដំណើរការការបណ្ដុះជាច្រើនវគ្គ និងបង្កើតឧបករណ៍ធាត់
- `compress`៖ សម្អាត buffer ចេញ បន្ទាប់មកសរសេរខ្សែ byte ដែលបានធាត់ ងាយស្រួលប្រើវិញជាវដ្ត
- `compress_vec`៖ ធាត់ និងត្រឡប់ជួរ byte ថ្មី
- `decompressor`៖ បង្កើតឧបករណ៍បំបែកឯករាជ្យដែលចែករំលែកតារាងសញ្ញាតែមួយដូចគ្នា
- `symbol_count`៖ ត្រឡាប់ចំនួនសញ្ញាដែលបានទទួលក្នុងតារាងសញ្ញាបច្ចុប្បន្ន

### Decompressor

- `to_bytes`៖ ដឹកនាំតារាងសញ្ញាជាខ្សែ byte ដែលកំណត់បាន
- `from_bytes`៖ ពិនិត្យ magic number បក្ស ប្រវែង និងប្រហៀង payload មុនពេលផ្ទុកតារាងសញ្ញា
- `decompress`៖ សម្អាត buffer ចេញ បន្ទាប់មកបំបែកខ្សែអក្សរខ្លីតែមួយឯករាជ្យ
- `decompress_vec`៖ បំបែក និងត្រឡប់ជួរ byte ថ្មី
- `symbol_count`៖ ត្រឡាប់ចំនួនសញ្ញាដែលបានទទួលក្នុងតារាងសញ្ញាបច្ចុប្បន្ន

### Error

- `InvalidFormat`៖ magic number បក្ស ឬការរៀបចំ byte ចុងក្រោយមិនសមហេតុផល
- `Truncated`៖ metadata តារាង កម្រិត payload តារាង ឬខ្សែ byte ត្រលប់ត្រូវបានកាត់
- `InvalidSymbolCode`៖ ខ្សែដែលបានធាត់បានពិចារណាកូដដែលលើសពីដែនកំណត់តារាងសញ្ញាបច្ចុប្បន្ន
- `InvalidTable`៖ តារាងសញ្ញាដែលបានរៀបរាងបានប្រកាសប្រវែងសញ្ញាមិនសមហេតុផល
