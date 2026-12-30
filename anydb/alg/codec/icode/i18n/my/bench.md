[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) မှ ဒေတာအစုလေးစု (`log`၊ `mesh`၊ `minecraft_savedata`၊ `mk48`) ကို အခြေခံ၍ (စမ်းသပ်ကုဒ်ကို [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench) တွင် ကြည့်ပါ) Apple M2 Max နှင့် AMD EPYC ပလက်ဖောင်းနှစ်မျိုးတွင် `bitcode 0.6.9` နှင့် နှိုင်းယှဉ်ထားသော ဂျီဩမေတြီ ပျမ်းမျှရလဒ်များမှာ မူရင်းကုဒ်ပုံစံအရွယ်အစား 33.2% လျော့ကျခဲ့ပြီး (`zlib` က 13.4% လျော့ကျ၊ `zstd` က 9.2% လျော့ကျ) ဒီဆီရီးယားလိုက်ခြင်း ပြန်လုပ်မှုမှာ 1.25x လျင်မြန်လာကာ `zstd` ဖြင့် ဒုတိယအကြိမ် ဖိသိပ်ခြင်းမှာ 2.15x လျင်မြန်လာသည်။ အခြေအနေအလိုက် အပြည့်အစုံသော အသေးစိတ်အချက်အလက်များကို စာအဆုံးရှိ “စွမ်းဆောင်ရည်စမ်းသပ်မှု အသေးစိတ်အချက်အလက်” တွင် ကြည့်ပါ။

![ပလက်ဖောင်းစုံ serialization၊ deserialization နှင့် zstd compress အရှိန်နှိုင်းယှဉ်ချက်](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![ကုဒ်ပုံစံ အရွယ်အစားနှင့် ဒုတိယအကြိမ် ဖိသိပ်ပြီးနောက် အရွယ်အစား နှိုင်းယှဉ်ချက်](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

ပလက်ဖောင်းနှစ်ခု၏ ဂျီအိုမက်ထရစ် ပျမ်းမျှ မြန်ဆန်မှုအချိုး (`bitcode / icode`၊ `1.00x` ထက် ကြီးလျှင် `icode` ပိုမြန်သည်ဟု ဆိုလိုသည်) —

| ပလက်ဖောင်း | စီးရီးယက်ပြုခြင်း | ဒီဆီရီယလ်လိုက်ခြင်း | ချေးယူဖတ်ရှုဖြင့် ဖြေရှင်းခြင်း | zstd ဖိသိပ်ခြင်း |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1.13x | 1.35x | 1.14x | 2.12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0.87x | 1.17x | 1.02x | 2.19x |
