# anydb_frame

ညွှိမ်တင်နိုင်သော ညှစ်ထုတ် ဖရိမ်များ၊ မှတ်တမ်းများ၊ စာမျက်နှာများနှင့် spill ဖိုင်များအတွက် LZ4 encoding နှင့် CRC32 integrity check ပါဝင်ပါသည်။

အလျားတိုသော payload များနှင့် ညှစ်ထုတ်၍မရသော payload များကို မူလအတိုင်းသိမ်းဆည်းထားသည်။ ညှစ်ထုတ်ခြင်းမှ အမှန်တကယ်အကျိုးရှိမှသာ ဖရိမ်တစ်ခု ထည့်သွင်းသည်။ ဖရိမ်ခေါင်းစဉ်တွင် မူလအလျားနှင့် IEEE CRC-32 ကို မှတ်တမ်းတင်ထားသည်။ ဖွင့်ဖော်သည့်အခါ magic number၊ ဗားရှင်း၊ အလျားနှင့် checksum တို့အားလုံးကို စစ်ဆေးကာ ဖြတ်တောက်မှုနှင့် ပျက်စီးမှုများကို ရှာဖွေတတ်သည်။ ဖွင့်ဖော်ပြီးနောက် ထွက်ပေါ်လာသော ဒေတာအတွက် default အများဆုံးမှာ 64 MiB ဖြစ်သည်။

## အသုံးပြုပုံ

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

မြန်နှုန်းမြင့် ခေါ်ဆိုမှုများအတွက် buffer တစ်ခုတည်းကို ပြန်လည်အသုံးပြုပါ-

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## အင်တာဖေ့စ်

- `Frame::pack_adaptive`: အလျားတိုသော payload များနှင့် ညှစ်ထုတ်၍မရသော payload များကို မူလအတိုင်း ပြန်လည်ပေးအပ်သည်။ ဖရိမ် magic number ဖြင့် စတင်သော raw payload များကို ဖရိမ်ပုံစံဖြင့် အမြဲထည့်သွင်းထားသဖြင့် ပုံစံနှစ်မျိုးကို ခွဲခြားနိုင်သည်။
- `Frame::pack_adaptive_into`: ခေါ်ဆိုသူ၏ buffer ထဲသို့ ရေးသွင်းပြီး သီးခြား `scratch` ကို အသုံးပြု၍ ညှစ်ထုတ် buffer ကို ပြန်လည်အသုံးပြုသည်။ အရွယ်အစားတူညီသည်ကို အကြိမ်ကြိမ် ညှစ်ထုတ်သည့်အခါ buffer ကို ပြန်လည်သုညပြုတော့မည်မဟုတ်ပါ။
- `Frame::unpack`: ဖရိမ်မပါသော input ကို မူလအတိုင်း borrow လုပ်သည်။ ဖရိမ်ပါသော input ကို ဖွင့်ဖော်ပြီး owned bytes အဖြစ် ပြန်လည်ပေးအပ်သည်။
