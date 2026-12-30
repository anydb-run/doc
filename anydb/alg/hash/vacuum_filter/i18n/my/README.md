# vacuum_filter

ဒိုင်းနမစ် Vacuum Filter။ မြင့်မားသော လုပ်ဆောင်ချက်အောက် ရေးသားခြင်း၊ ရှာဖွေခြင်း၊ ဖျက်သိမ်းခြင်းကို ပံ့ပိုးပြီး `no_std` နှင့် သယ်ဆောင်ရလွယ်ကူသော vectorization အသုံးပြုမှုများအတွက် ရည်ရွယ်ထားသည်။

Wang & Zhou (VLDB) ၏ Alternate Range addressing နှင့် symmetric involution mapping ကို အခြေခံပြီး locality ကို ထိန်းသိမ်းကာ slot utilization မြင့်မားစွာကို ပံ့ပိုးသည်။ eviction chain limit ကို ကျော်လွန်ပါက inverse order ဖြင့် အစားထိုးမှုအားလုံးကို rollback ပြုလုပ်ကာ `Error::Full` ကို ပြန်ပေးပြီး ရေးသားပြီးသော key များ ပျောက်ဆုံးမှု မရှိစေဘဲ အာမခံသည်။

`Vf8` နှင့် `Vf16` တို့သည် fingerprint width မတူညီသော ဗားရှင်းများဖြစ်ပြီး နှစ်ခုစလုံးတွင် `unsafe` မပါဝင်သော vector bucket matching kernel ကို အတွင်းသွင်းထားသည်။ `no_std` ပတ်ဝန်းကျင်တွင် target platform ၏ baseline backend ကို အလိုအလျောက် အသုံးပြုသည်။

${ ./bench.md }

## အသုံးပြုနည်း

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // key တစ်ခုကို ဖျက်သိမ်းပြီး ကျန်ရှိသော ရေးသားထားသည့် key များ ဆက်လက်လည်ပတ်နိုင်သည်။
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // batch query တွင် pre-hashed value များကို ပြန်လည်အသုံးပြုပြီး interleaved vector matching ကို အသုံးပြုသည်။
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 သည် false positive rate ကို လျှော့ချပေးပြီး interface သည် Vf8 နှင့် symmetric ဖြစ်နေသည်။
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

## Interface

`Vf8` နှင့် `Vf16` တို့သည် symmetric method set များကို ပေါ်လွင်စေသည်-

- `with_capacity(item_n)`: target capacity အလိုက် bucket array ကို allocate ပြုလုပ်ပြီး zero capacity နှင့် အနည်းဆုံး capacity boundary များကို အလိုအလျောက် ကိုင်တွယ်သည်။
- `insert_hash(hash)` / `insert_key(key)`: pre-hashed value သို့မဟုတ် raw key ကို ရေးသားသည်။ eviction limit ကို ကျော်လွန်ပါက complete rollback ပြုလုပ်ကာ `Error::Full` ကို ပြန်ပေးသည်။
- `contains_hash(hash)` / `contains_key(key)`: primary bucket နှင့် backup bucket တို့ရှိ fingerprint slot များကို parallel ဖြင့် match ပြုလုပ်သည်။
- `contains_batch(hash_li, out)`: input နှင့် output slice များ၏ common prefix အလိုက် batch query ပြုလုပ်သည်။
- `delete_hash(hash)` / `delete_key(key)`: ကိုက်ညီသော fingerprint copy တစ်ခုကို ဖယ်ရှားပြီး ဖျက်သိမ်းမှု အောင်မြင်/မအောင်မြင်ကို ပြန်ပေးသည်။
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: လက်ရှိ state နှင့် fingerprint storage overhead ကို ဖတ်ရှုနိုင်သည်။
- `clear()`: slot အားလုံးကို သန့်စင်ပြီး allocate ပြုလုပ်ထားသော memory ကို ထိန်းသိမ်းသည်။

## Error Types

- `Error::Full`: eviction limit ကို ရောက်ရှိပြီး ဆက်လက် insert မပြုလုပ်နိုင်တော့ဘဲ rollback အားလုံး ပြီးမြောက်နေသည်။
- `Error::CapacityOverflow`: capacity တွက်ချက်မှုသည် addressable memory range ကို ကျော်လွန်သည်။

## Features နှင့် Dependencies

`std` feature ကို default ဖြင့် enable ပြုလုပ်ထားသဖြင့် runtime vector instruction dispatch ကို ဖွင့်နိုင်သည်။ default features ကို disable ပြုလုပ်ပါက `alloc` ကိုသာ အားကိုးရသည်။

- [ihash](https://crates.io/crates/ihash): raw key hash တွက်ချက်မှု။
- [fearless_simd](https://crates.io/crates/fearless_simd): ဘေးကင်းပြီး သယ်ဆောင်ရလွယ်ကူသော vector matching။
