# crc32c_simd

ဝဲယီ အရှိန်မြှင့်ထားသော Castagnoli checksum ကိုယ်လုံး၊ allocation-free streaming incremental computation နှင့် no-standard-library environment တွင် ဘေးကင်းသော table-driven fallback ကို ပံ့ပိုးပေးသည်။

## အဓိက လက္ခဏာများ

- ဝဲယီ ညွှန်ကြားချက် fast path: aarch64 တွင် three-way parallel CRC instruction များနှင့် compile-time displacement table folding ကို အသုံးပြုပြီး၊ x86_64 တွင် three-way SSE4.2 instruction များနှင့် runtime feature detection ကို အသုံးပြု၍ automatic dispatch ပြုလုပ်သည်။
- Compile-time safe fallback: hardware acceleration မပံ့ပိုးသော သို့မဟုတ် std feature ကို disable လုပ်ထားသော target များတွင် compile-time မှ generate လုပ်ထားသော eight-way slice lookup implementation သို့ အလိုအလျောက် fallback ပြုလုပ်သည်။
- Allocation-free streaming interface: single-pass verification crc32c၊ incremental continuation crc32c_append နှင့် reusable state machine Crc32cHasher တို့ကို ပံ့ပိုးပေးသည်။

## အသုံးပြုမှု နမူနာ

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // စံ test vector များကို သုံး၍ single-pass computation
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Chunked continuation computation result သည် streaming hasher result နှင့် တူညီသည်
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
