# ဘိုင်ဒရီ ဖီးလ်များအတွက် စာလုံးပေါင်း encode/decode

PostgreSQL ဘိုင်ဒရီ ဖီးလ်များ၏ hex စာလုံးပေါင်းနှင့် legacy escape စာလုံးပေါင်းများကို ဖတ်ရှာသည်။ ပုံမှန် input သည် မူရင်း slice ကို တိုက်ရိုက် ယူစားပြီး၊ escape input သည် caller ၏ buffer ကို ပြန်အသုံးပြုသည်။ ဘိုင်ဒရီ protocol value များ ပို့ပီးသည့်အခါ မူရင်း bytes များကို တိုက်ရိုက် ပေးပို့နိုင်သည်။

## အသုံးပြုနည်း

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` သည် အရှိတော့ buffer သို့ `\x` prefix ပါသော lowercase hex စာလုံးပေါင်းကို ထပ်မံထည့်သည်။ `encode` သည် string အသစ်ကို ပြန်အမ်းသည်။ prefix မလိုဘူးဆိုရင် `write_hex` သို့မဟုတ် `encode_hex` ကို အသုံးပြုနိုင်သည်။ string မူရင်းထပ်မံ ထည့်သွင်းရန် prefix မပါသော ကိန်းဂဏန်းများအတွက် `append_hex` ကို အသုံးပြုပါ။

`decode` သည် `\x` သို့မဟုတ် `\X` prefix ကို ဖြေရှင်းပေးပြီး၊ byte တစ်ခုစီသည် ဆက်စပ်နေသော hex digit ၂ လုံးနှင့် ကိုက်ညီရန် လိုအပ်သည်၊ whitespace မစေ့။ Prefix မပါက backslash နှစ်လုံးသည် backslash တစ်လုံးကို ဖော်ပြပြီး၊ digit ၃ လုံးပါ octal escape သည် `\000` မှ `\377` ကြားတွင်သာ ဖြစ်နိုင်သည်။ Error သွေ့လာသည့်အခါ buffer contents များကို ပြန်ရှင်းလင်းပြီး capacity ကို ချန်ထားသည်။

ရလဒ်ကို သီးသန့် ချယ်ထားလိုလျှင် `decode_owned` ကို အသုံးပြုပါ။ Prefix မပါသော hex ကိန်းဂဏန်းများကို သီးသန့် သီရန် `decode_hex` ကို အသုံးပြုပါ။ Array များနှင့် import file များသည် outer-level escape ကို နောက်မှ process ပြီးသော ဖြစ်နိုင်ခြေရှိပြီး၊ caller သည် ဖီးလ်၏ encoding layer မည်သည့် stage တွင် ရှိသနည်း ကို နောက်မှ သေချာအောင် စစ်ဆေးသင့်သည်။

File သို့မဟုတ် terminal သို့ prefix မပါသော hex စာလုံးပေါင်းများကို ထုတ်ပီးသည့်အခါ၊ `write_hex_to` သည် stack ပေါ်တွင် batch-wise encode လုပ်ပြီး၊ ကြိမ်တစ်ကြိမ်အတွက် bytes ၅၁၂ ကြောင်းအထိ သာ write လုပ်သည်၊ write error ဖြစ်ပါက နောက်မှ return လုပ်သည်။ Hex digit ၁ လုံး သို့မဟုတ် ၂ လုံးသာ ခွင့်ပြုသော escape များကို parse လုပ်သည့်အခါ၊ `hex_digit` ကို character တစ်လုံးဖတ်ရန် အသုံးပြုပါ၊ uppercase/lowercase နှစ်မျိုးလုံး ခွင့်ပြုသည်။
