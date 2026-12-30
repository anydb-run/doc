# ultra_loglog

`no_std` နှင့် `alloc` ကို ပံ့ပိုးသော UltraLogLog ခန့်မှန်းတွက်ချက်မှု library တစ်ခုဖြစ်ပြီး Otmar Ertl က VLDB 2024 တွင် အဆိုပြုခဲ့သော 8-bit register encoding နှင့် closed-form FGRA estimator တို့ကို အကောင်အထည်ဖော်ထားသည်။

[fearless_simd](https://crates.io/crates/fearless_simd) ကို အသုံးပြု၍ register merge ကို vectorization ဖြင့် အရှိန်မြှင့်ထားပြီး၊ [libm](https://crates.io/crates/libm) ဖြင့် std မပါဝင်သော math computation များကို ပံ့ပိုးပေးကာ [ihash](https://crates.io/crates/ihash) ဖြင့် default byte hash ကို ပံ့ပိုးပေးသည်။

## စွမ်းဆောင်ရည် အကဲခတ်ချ

Apple Silicon release build ပေါ်တွင် benchmark test များ ပြေးစဉ် ရရှိခဲ့သော တိုင်းတာမှုရလဒ်များမှာ အောက်ပါအတိုင်းဖြစ်သည်။

Merge throughput (vectorization နှင့် scalar reference implementation နှိုင်းယှဉ်ချက်)။

- `p=10` (ဘိုက် ၁၀၂၄ register)။ ဗက်တာ `91.5 ns` (`11.19 GB/s`)၊ scalar `941.9 ns`၊ အရှိန် `10.30x`
- `p=12` (ဘိုက် ၄၀၉၆ register)။ ဗက်တာ `370.9 ns` (`11.04 GB/s`)၊ scalar `4150.9 ns`၊ အရှိန် `11.19x`
- `p=14` (ဘိုက် ၁၆၃၈၄ register)။ ဗက်တာ `1488.4 ns` (`11.01 GB/s`)၊ scalar `26190.1 ns`၊ အရှိန် `17.60x`

Single-pass နှင့် 4-way unrolled batch insertion throughput (ကျပန်း 64-bit hash ၁၀၀၀,၀၀၀ ကြိမ်)။

- `p=10`။ Single `1.75 ns/op` (`570.5 M/s`)၊ Batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`။ Single `2.32 ns/op` (`431.2 M/s`)၊ Batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`။ Single `3.79 ns/op` (`263.6 M/s`)၊ Batch `3.44 ns/op` (`290.7 M/s`)

တိကျမှု အကဲခတ်ချ (cardinality `100000`၊ သီးခြား စမ်းသပ်မှု ၂၅၆ စု)။

- `p=10` (memory ၁၀၂၄ byte)။ ပျမ်းမျှ bias `-0.034%`၊ တိုင်းတာရရှိသော relative standard error `2.304%`၊ သီအိုရီတန်ဖိုး `2.444%`၊ memory အတူတူသုံး HyperLogLog သီအိုရီတန်ဖိုး `3.250%`
- `p=12` (memory ၄၀၉၆ byte)။ ပျမ်းမျှ bias `-0.162%`၊ တိုင်းတာရရှိသော relative standard error `1.200%`၊ သီအိုရီတန်ဖိုး `1.222%`၊ memory အတူတူသုံး HyperLogLog သီအိုရီတန်ဖိုး `1.625%`

## လုပ်ဆောင်ချက်များ

- တိကျမှု parameter အပိုင်းအနေကို `4..=20` တွင် ကန့်သတ်ထားပြီး၊ အကန့်အသတ်အပြင်ဘက်သို့ သွားခြင်း သို့မဟုတ် တိကျမှုမကိုက်ညီပါက error ကို ရှင်းရှင်းလွတ်လွတ် ပြန်ပေးသည်။
- Single-byte register များကို `(k << 2) | h` ဖြင့် encode လုပ်ထားပြီး၊ `0` သည် empty slot ကို ကိုယ်စားပြုကာ အထက်ဘစ် ၆ ခုက primary rank ကို၊ အောက်ဘစ် ၂ ခုက secondary history bits ကို မှတ်တမ်းတင်သည်။
- Insertion နှင့် merge တို့သည် တစ်ခုတည်းသော register transition rules ကို အသုံးပြုပြီး commutative law၊ associative law နှင့် idempotent law များကို ဖြည့်ဆည်းသည်။
- Merge kernel ကို branchless vector instructions ဖြင့် implement လုပ်ထားပြီး scalar reference implementation နှင့် byte-by-byte equivalence ရှိသည်။
- Magic number၊ version၊ reserved fields နှင့် register validity check ပါဝင်သော serialization format ကို အတွင်းပိုင်းတွင် ပါဝင်ထားပြီး zero-copy borrowed view ကို တိုက်ရိုက် estimate လုပ်နိုင်သည်။
- အပြည့်အဝ safe Rust implementation ဖြစ်ပြီး `unsafe` သုံးစွဲမှု လုံးဝမပါဝင်။

## အသုံးပြုပုံ ပြသချက်

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // သီးခြား sketch နှစ်ခုထဲသို့ overlapping key set များကို ရေးသွင်းခြင်း။
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Vectorized register merge ကို အသုံးပြုခြင်း။
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialize လုပ်ပြီး zero-copy borrowed view မှတစ်ဆင့် verify နှင့် read လုပ်ခြင်း။
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## API ရှင်းလင်းချက်

- `MIN_PRECISION`၊ `MAX_PRECISION`၊ `HEADER_LEN`။ တိကျမှုအကန့်အသတ်များနှင့် serialization header အလျားဆိုင်ရာ constants။
- `UltraLogLog`။ Mutable cardinality estimation sketch ဖြစ်ပြီး `new`၊ `add_hash`၊ `add_key`၊ `add_hash_batch`၊ `merge`၊ `estimate`၊ `precision`၊ `len`၊ `is_empty`၊ `clear`၊ `as_bytes`၊ `to_bytes`၊ `from_bytes`၊ `as_ref` များကို ပံ့ပိုးပေးသည်။
- `UltraLogLogRef`။ Serialized bytes အပေါ် အခြေခံသော zero-copy read-only view ဖြစ်ပြီး `from_bytes`၊ `precision`၊ `estimate`၊ `as_bytes`၊ `is_empty` များကို ပံ့ပိုးပေးသည်။
- `merge_bytes`။ Vector instructions အပေါ် အခြေခံသော in-place register byte merge function။
- `merge_bytes_scalar`၊ `merge_reg_scalar`။ Scalar reference merge functions ဖြစ်ပြီး equivalence verification နှင့် comparative benchmarking အတွက် အသုံးပြုသည်။
- `Error`။ Parameter validation၊ merge နှင့် deserialization မအောင်မြင်ပါက ပြန်ပေးသော error enum ဖြစ်ပြီး `Display` နှင့် `core::error::Error` များကို implement လုပ်ထားသည်။
