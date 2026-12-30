# တူညီသောအနက် ဟစ်တိုဂရမ်

`equi_depth` သည် ဂဏန်းသဏ္ဍာန်နမူနာများကို အစဉ်လိုက်စီထားသော အုပ်စုများအဖြစ် သိပ်သည်းစေပြီး တစ်မှတ်တည်းရှိသော သိပ်သည်းဆ၊ အပိုင်းအခြားအချိုးအစားနှင့် ပ

## ခွဲခွင်များ ပေါင်းစပ်ခြင်း

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## အင်တာဖေ့စ် ရွေးချယ်ခြင်း

- `build` သည် မစီထားသော sample များကို လက်ခံပြီး finite မဟုတ်သော တန်ဖိုးများကို ဖယ်ရှားကာ နေရာတည်တွင် စီတင်သည်။ `from_sorted` သည် အဆင့်ကန်လိုက်စီထားပြီးသော finite sample များကို မူတည်ရယူသည်။ တူညီသော upper bound များကို ပေါင်းစပ်သဖြင့် actual bucket အရေအတွက်သည် အတိုင်းအတာထက် နည်းနိုင်သည်။
- `merge` သည် cursor နှစ်ခုဖြင့် upper bound အလိုက် ချဉ်းကပ်သည်။ bucket အတွင်းတွင် uniform distribution အရ cumulative count ကို မျှန်းသိပြီး adject ခွဲများ၏ ကွဲဟခြင်းကို တွက်ချက်သည်။ ပေါင်းစပ်ရန် ကာလသည် input bucket အရေအတွက်နှင့် linear အားဖြင့် တိုးတက်ပြီး output space သာ reserve သည်။ စုစုပေါင်း မပြောင်းလဲသော်လည်း bucket အပြန်အလှန်ပြုလျှင် precision ဆုံးရှုံးပြီး ပေါင်းစပ်စီစဉ်မှုသည် distribution ကို မှာမိနိုင်သည်။
- `selectivity_eq` သည် binary search ဖြင့် တန်ဖိုးပါသော bucket ကို သတ်မှတ်သည်။ single-point bucket သည် ထို point ပါသာ match လုပ်ပြီး range ပြင်ပဖြစ်လျှင် edge bucket density ကို အသုံးပြုသည်။ `selectivity_range` သည် closed interval coverage ratio ကို မျှန်းသိပြီး ပျောက်သွားသော အစွန်းသည် unbounded ကို ဖော်ပြသည်။
- `lower()` နှင့် `bucket_li()` ဖြင့် အနိမ့်ဆုံးတန်ဖိုးနှင့် bucket ကို ဖတ်နိုင်သည်။ ဖုန်း histogram သည် `Histogram::default()` ဖြင့် ဖန်တီးသည်။ ဖုန်းမဟုတ်သော histogram ကို ပြန်လည်ရယူရာတွင် `restore` သည် upper bound များ တိုးတက်မှု၊ count များ နှုန်းကိန်းဖြစ်မှုနှင့် စုစုပေါင်း မပျက်ကွဲမှုကို မှန်ကန်ကြွေရှာသည်။
