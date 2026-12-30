# vacuum_filter

Vacuum Filter ដែលអាចប្រែប្រួល គាំទ្រការសរសេរ ស្វែងរក និងលុបក្នុងបន្ទុកខ្ពស់ សម្រាប់បរិបទ `no_std` និងវ៉ិចទ័រដែលអាចផ្លាស់ទីបាន។

ផ្អែកលើកតម្លើង Alternate Range និងការផ្គូផ្គង involution ស៊ីមេទ្រីរបស់ Wang & Zhou (VLDB) រក្សាភាពប្រកបដោយភាពក្លិន ខណៈដែលគាំទ្រអត្រាប្រើប្រាស់ស្លុតខ្ពស់។ នៅពេលខ្សែសង្វាក់ការបណ្តេញលើសដែនកំណត់ វានឹងបញ្ច្រាសការជំនួសទាំងអស់តាមលំដាប់បញ្ច្រាស ហើយបញ្ជូន `Error::Full` ដើម្បីធានាថាគន្លឹះដែលបានសរសេរមិនបាត់បង់។

ផ្តល់ `Vf8` និង `Vf16` ដែលមានទទឹងស្នាមមុខខុសគ្នា ទាំងពីរសុទ្ធតែមានស្នូលផ្គូផ្គងថង់វ៉ិចទ័រដោយគ្មាន `unsafe`; ក្នុងបរិបទ `no_std` វានឹងប្រើខាងក្រោយមូលដ្ឋានរបស់វេទិកាគោលដៅដោយស្វ័យប្រវត្តិ។

${ ./bench.md }

## ការប្រើប្រាស់

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // លុបគន្លឹះមួយ ខណៈដែលគន្លឹះផ្សេងទៀតដែលបានសរសេរនៅតែអាចចូលទៅដល់។
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // ការស្វែងរកជាក្រុមប្រើប្រាស់តម្លៃហាសដែលបានគណនាជាមុន ហើយប្រើការផ្គូផ្គងវ៉ិចទ័រត្រួតស៊ីគ្នា។
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // `Vf16` កាត់បន្ថយអត្រាវិជ្ជមានក្លែងក្លាយ ហើយចំណុចប្រទាក់នៅតែស៊ីមេទ្រីជាមួយ `Vf8`។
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

## ចំណុចប្រទាក់

`Vf8` និង `Vf16` បង្ហាញសំណុំមេធូដែលស៊ីមេទ្រី៖

- `with_capacity(item_n)`：ចែកចេញព្រួញថង់តាមទំហំគោលដៅ ដោយដោះស្រាយដោយស្វ័យប្រវត្តិករណីទំហំសូន្យ និងទំហំតូចបំផុត។
- `insert_hash(hash)` / `insert_key(key)`：សរសេរតម្លៃហាសដែលបានគណនាជាមុន ឬគន្លឹះដើម; ពេលលើសដែនកំណត់ការបណ្តេញ ដកថយទាំងមូល និងត្រឡប់ `Error::Full`។
- `contains_hash(hash)` / `contains_key(key)`：ផ្គូផ្គងស្លត់សញ្ញាមេរៀងនៃថង់ចម្បង និងថង់ជំនួយជាប្រព័ន្ធដោយស្របគ្នា។
- `contains_batch(hash_li, out)`：ស្វែងរកជាសំណុំតាមប្រូហ្វិករួមនៃស្លាយចូល និងស្លាយចេញ។
- `delete_hash(hash)` / `delete_key(key)`：ដកចោលកំណត់សញ្ញាមេរៀងមួយដែលផ្គូផ្�
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`៖ អានស្ថានភាពបច្ចុប្បន្ន និងការចំណាយនៃការស្តុកហ្វិនហ្វ័រ។
- `clear()`៖ លុបជម្រះស្លុតទាំងអស់ ហើយរក្សាអង្គចងចាំដែលបានចែកចាយរួច។

## ប្រភេទកំហុស

- `Error::Full`៖ កើតដល់ដែនកំណត់នៃការបណ្តេញ មិនអាចបន្តបញ្ចូលទិន្នន័យបានទៀត បានធ្វើការត្រឡប់ទីដំបូងទាំងអស់រួច។
- `Error::CapacityOverflow`៖ ការគណនាទំហំលើសពីដែនអង្គចងចាំដែលអាចចាប់អាសយដ្ឋាន។

## លក្ខណៈពិសេស និងភាពអាស្រ័យ

បើកលក្ខណៈពិសេស `std` ដោយឡៅស្តង់ដារ ដើម្បីបើកការចែកចាយបង្គាប់វ៉ិចទ័រនៅពេលដំណើរការ៖ បន្ទាប់ពីបិទលក្ខណៈពិសេសដោយឡៅស្តង់ដារ អាស្រ័យតែលើ `alloc` ប៉ុណ្ណោះ។

- [ihash](https://crates.io/crates/ihash)៖ ការគណនាហាសសោរដើម។
- [fearless_simd](https://crates.io/crates/fearless_simd)៖ ការត្រួតពិនិត្យវ៉ិចទ័រដោយសុវត្ថិភាព និងងាយស្រួលផ្ទេរ។
