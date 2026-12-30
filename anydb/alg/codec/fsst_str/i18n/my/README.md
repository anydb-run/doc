# fsst_str

FSST static symbol table algorithm ကို အခြေခံထားသော short string compression library ဖြစ်ပြီး တစ်ခုချင်းစီ independent decompress လုပ်နိုင်ခြင်းနှင့် no_std ပတ်ဝန်းကျင်ကို ပံ့ပိုးပေးသည်။

URL၊ file path၊ tenant key နှင့် log field စသည့် ထပ်ကျော့မှုမြင့်သော short text များအတွက် သင့်လျော်သည်။

[fearless_simd](https://crates.io/crates/fearless_simd) ကို အသုံးပြု၍ escape byte များကို scan လုပ်ပြီး escape မပါသော data block များတွင် branchless symbol copy path ကို အသုံးပြုသည်။

${ ./bench.md }

## အင်္ဂါရပ်များ

- တစ်ခုတည်းသော short string ကို random decompress လုပ်နိုင်ပြီး data block တစ်ခုလုံးကို decompress လုပ်ရန် မလိုအပ်ပါ။
- static symbol table ကို အကြိမ်ကြိမ် iterate လုပ်၍ train လုပ်ပြီး benefit အလိုက် high-frequency short string များကို ရွေးချယ်သည်။
- deterministic ဖြစ်ပြီး compact သော symbol table serialization နှင့် တင်းကြပ်သော format validation ပါရှိပြီး ပျက်စီးသော input များအတွက် error ပြန်ပေးကာ crash မဖြစ်စေပါ။
- escape scanning တွင် portable safe SIMD ကို အသုံးပြုပြီး default အနေဖြင့် runtime instruction set detection ကို enable ထားကာ default feature များကို ပိတ်ပြီးနောက် no_std ပတ်ဝန်းကျင်တွင် အသုံးပြုနိုင်သည်။
- unsafe code လုံးဝမရှိဘဲ ထပ်ဆောင်း runtime dependency လုံးဝမရှိပါ။

## အသုံးပြုပုံ သရုပ်ပြ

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

  // sample များမှ static symbol table ကို train လုပ်ခြင်း
  let compressor = Compressor::train(&sample_li);
  // symbol table ကို serialize လုပ်ပြီး deserialize လုပ်ရာတွင် တင်းကြပ်စွာ validate လုပ်ခြင်း
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // output buffer ကို ပြန်လည်အသုံးပြု၍ compress နှင့် decompress လုပ်ခြင်း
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

## interface ရှင်းလင်းချက်

### Compressor

- `train`：နမူနာ slice များကို လက်ခံ၍ အကြိမ်များစွာ ထပ်ခါတလဲလဲ လေ့ကျင့်သင်ကြားပြီး compressor ကို တည်ဆောက်သည်
- `compress`：output buffer ကို ရှင်းလင်းပြီးနောက် compressed byte stream ကို ရေးသွင်းသည်၊ loop တွင် ပြန်လည်အသုံးပြုရန် လွယ်ကူစေသည်
- `compress_vec`：compress လုပ်ပြီး အသစ်ခွဲဝေပေးထားသော byte array ကို ပြန်ပေးသည်
- `decompressor`：တူညီသော symbol table ကို မျှဝေသည့် သီးခြား decompressor ကို ဖန်တီးပေးသည်
- `symbol_count`：လက်ရှိ symbol table တွင် ပါဝင်သော symbol အရေအတွက်ကို ပြန်ပေးသည်

### Decompressor

- `to_bytes`：symbol table ကို deterministic byte sequence အဖြစ် export လုပ်သည်
- `from_bytes`：magic number၊ version၊ length နှင့် payload boundary များကို စစ်ဆေးပြီးနောက် symbol table ကို load လုပ်သည်
- `decompress`：output buffer ကို ရှင်းလင်းပြီးနောက် တစ်ခုတည်းသော သီးခြား decompress လုပ်ဆောင်ချက်ကို လုပ်ဆောင်သည်
- `decompress_vec`：decompress လုပ်ပြီး အသစ်ခွဲဝေပေးထားသော byte array ကို ပြန်ပေးသည်
- `symbol_count`：လက်ရှိ symbol table တွင် ပါဝင်သော symbol အရေအတွက်ကို ပြန်ပေးသည်

### Error

- `InvalidFormat`：magic number၊ version သို့မဟုတ် trailing byte layout သည် မမှန်ကန်ပါ
- `Truncated`：table metadata၊ table payload သို့မဟုတ် escaped byte stream သည် ဖြတ်တောက်ခံထားရသည်
- `InvalidSymbolCode`：compressed stream သည် လက်ရှိ symbol table ၏ အပိုင်းအခြားကို ကျော်လွန်နေသော code ကို ရည်ညွှန်းထားသည်
- `InvalidTable`：serialized symbol table သည် တရားမဝင်သော symbol length ကို ကြေညာထားသည်
