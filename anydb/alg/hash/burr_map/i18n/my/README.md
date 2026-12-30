# burr_map

စတစ်ပြစ်ဖတ်ရှုသာသော key-value mapping အတွက် Bumped Ribbon Retrieval (BuRR) အကောင်အထည်ဖော်မှုဖြစ်ပြီး၊ မည်သည့်ဘစ်အကျယ် (1 မှ 64 ဘစ်) value သိမ်းဆည်းနိုင်ခြင်း၊ information-theoretic lower bound နှင့်နီးစပ်သော space overhead၊ alignment လိုအပ်ချက်မရှိသော zero-copy view နှင့် `fearless_simd` အခြေခံ ribbon-form GF(2) vectorized dot-product query တို့ကိုပံ့ပိုးသည်။

${ ./bench.md }

## အင်္ဂါရပ်များ

- `no_std` + `alloc` ဖြင့်သာအကောင်အထည်ဖော်ထားပြီး `unsafe` code မပါဝင်
- အလွှာများစွာပါ ribbon-form linear system နှင့် bucket overflow threshold (bump threshold) ကိုအသုံးပြုထားပြီး၊ နောက်ဆုံး item များသည်စီထားသော precise fallback area ထဲသို့ဝင်ရောက်သဖြင့် unique key set ကိုအောင်မြင်စွာတည်ဆောက်နိုင်ကြောင်းသေချာစေသည်
- ရေးသွင်းသော value ကိုဘစ်အကျယ် mask ဖြင့်အလိုအလျောက် truncate လုပ်ပြီး၊ မှတ်တမ်းမတင်ထားသော key ကိုရှာဖွေသည့်အခါမည်သည့်အတူတူဘစ်အကျယ်ရှိသော value ကိုမဆိုပြန်ပေးသည်
- ဗားရှင်းနံပါတ်ကိုတင်းကျပ်စွာပါဝင်သော serialization format ဖြစ်ပြီး၊ decode လုပ်သည့်အခါ magic number၊ ဗားရှင်း၊ ဘစ်အကျယ်၊ layout၊ padding bits နှင့် tail redundancy တို့ကိုအပြည့်အဝစစ်ဆေးသည်။ မည်သည့် byte alignment ရှိသော slice ကိုမဆို zero-copy ဖြင့်ချေးယူနိုင်သည်
- အသုံးများသော byte-aligned bit widths (8၊ 16၊ 32၊ 64 ဘစ်) အတွက် branch-free SIMD dot-product နှင့် four-way interleaved batch query များကိုပံ့ပိုးပြီး၊ `no_std` ပတ်ဝန်းကျင်တွင် compile-time baseline vector level သို့ပြန်လည်ဆုတ်ယူသည်

## အသုံးပြုပုံပြသချက်

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 8 ဘစ် value width ဖြင့်စတစ်ပြစ်ဖတ်ရှုသာသော mapping ကိုတည်ဆောက်သည်
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // serialize ပြီးနောက် zero-copy ဖြင့် view ကိုချေးယူ၍ query လုပ်သည်
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Interface ရှင်းလင်းချက်

### BurrMap

- `from_pairs`：pre-hashed `(hash, val)` pair များမှ mapping ကိုတည်ဆောက်ပြီး၊ ထပ်တူကျသော hash နှင့် boundary ကျော်သော bit width တို့ကိုငြင်းပယ်သည်
- `from_key_vals`：byte key များကို `ihash::hash64` ဖြင့် hash လုပ်ပြီး mapping ကိုတည်ဆောက်သည်
- `get_hash` / `get_key`：key တစ်ခုချင်းစီ query
- `get_batch`：batch hash query လုပ်ပြီး၊ input နှင့် output slice များ၏ common prefix ကိုရေးသွင်းသည်
- `len` / `is_empty` / `bits`：key အရေအတွက်၊ empty မဟုတ်မဟုတ်နှင့် value bit width တို့ကိုပြန်ပေးသည်
- `bytes` / `overhead_ratio`：ပြည
- `to_bytes` / `from_bytes`：encoding နှင့် decoding ကို တိကျစွာ စစ်ဆေးထားသော binary format
- `as_ref`：zero-copy view ဖြစ်သော `BurrMapRef` ကို borrow လုပ်ခြင်း

### BurrMapRef

- `from_bytes`：heap allocation မလိုဘဲ byte slice ကို စစ်ဆေးပြီး borrow လုပ်သည်၊ alignment လိုအပ်ချက်မရှိ
- `get_hash` / `get_key` / `get_batch`：`BurrMap` နှင့် ကိုက်ညီသော query interface များ
- `len` / `is_empty` / `bits`：key အရေအတွက်၊ empty ဖြစ်မဖြစ်နှင့် value bit width တို့ကို ပြန်ပေးခြင်း

### Error

- `DuplicateKey`：input တွင် ထပ်နေသော key hash ရှိခြင်း
- `InvalidBits`：value bit width သည် `1..=64` အတွင်းမဟုတ်ခြင်း
- `InvalidFormat`：magic number, version, reserved flags, padding bits သို့မဟုတ် trailing bytes မမှန်ကန်ခြင်း
- `Truncated`：input buffer သည် စောစွာ ပြီးဆုံးသွားခြင်း
- `InvalidLayout`：header, layer parameters သို့မဟုတ် fallback area ၏ constraints ပျက်ယွင်းခြင်း

## ဆက်စပ်အမှီခိုများ

- [ihash](https://crates.io/crates/ihash)：သေချာပြီး မြန်ဆန်သော 64-bit non-cryptographic hash
- [fearless_simd](https://crates.io/crates/fearless_simd)：`unsafe` လုံးဝမသုံးဘဲ cross-platform SIMD abstraction
