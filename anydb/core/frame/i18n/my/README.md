# anydb_frame

အလိုအလျောက် ညှစ်ပြောင်းသော ဖရိမ်များ၊ မှတ်တမ်း၊ စာမျက်နှာနှင့် overflow file များအတွက် CRC32 အပြည့်အစုံစစ်ဆေးမှုပါသည့် LZ4 encoding ကို ပံ့ပိုးပေးသည်။

လေးလံမှုနည်းသော payload နှင့် ညှစ်၍မရသော payload များကို မပြောင်းလဲဘဲ သိမ်းဆည်းပြီး၊ ညှစ်ခြင်းက အမှန်တကယ် အကျိုးရှိမှသာ ဖရိမ်ထည့်သွင်းသည်။ ဖရိမ်ခေါင်းတွင် မူလအလျားနှင့် IEEE CRC-32 ကို မှတ်တမ်းတင်ထားပြီး၊ ဖွင့်ရယူစဉ် magic number၊ ဗားရှင်း၊ အလျားနှင့် checksum တို့ကို တစ်သမတ်တည်း စစ်ဆေးကာ ဖြတ်တောက်ခံရခြင်းနှင့် ပျက်စီးခြင်းတို့ကို ရှာဖွေတွေ့ရှိနိုင်သည်။ ဖိဖွင့်ရလဒ်၏ အလျူကင့်အများဆုံး ကန့်သတ်ချက်မှာ 64 MiB ဖြစ်သည်။

## အသုံးပြုပုံ

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("ဖွဲ့စည်းခြင်း");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("ဖွင့်ခြင်း") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("ညှစ်နိုင်သော payload သည် ဖရိမ်ထည့်မည်"),
}
```

မကြာခဏ ခေါ်ဆိုပါက buffer တစ်ခုတည်းကို ပြန်လည်အသုံးပြုနိုင်သည်။

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("ဖွဲ့စည်းခြင်း");
```

## အင်တာဖေ့စ်

- `Frame::pack_adaptive`：လေးလံမှုနည်းသော payload နှင့် ညှစ်၍မရသော payload များကို မပြောင်းလဲဘဲ ပြန်ပေးသည်။ ဖရိမ် magic number ဖြင့် စတင်သော မူလ payload သည် မည်သို့မျှ ဖရိမ်ထည့်သွင်းခံရပြီး၊ ပုံစံနှစ်မျိုးကို ခွဲခြားနိုင်စေသည်။
- `Frame::pack_adaptive_into`：ခေါ်ဆိုသူ၏ buffer ထဲသို့ ရေးသွင်းပြီး၊ သီးခြား `scratch` ကို အသုံးပြု၍ ညှစ်ပြောင်း buffer ကို ပြန်လည်အသုံးပြုသည်။ အရွယ်အစားတူညီသော payload ကို ထပ်ခါထပ်ခါ ညှစ်သည့်အခါ buffer ကို ပြန်လည်သုညသတ်မည်မဟုတ်ပါ။
- `Frame::unpack`：ဖရိမ်မထည့်ထားသော input ကို တိုက်ရိုက် borrow လုပ်ပြီး၊ ဖရိမ်ထည့်ထားသော input ကို ဖိဖွင့်ပြီးနောက် ကိုယ်ပိုင် byte များကို ပြန်ပေးသည်။
