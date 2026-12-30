## စွမ်းဆောင်မှု သုံးသပ်ချက်

အောက်ပါတွင် တိုင်းတာစမ်းသပ်ထားသော ဟိုစ်တာ ၆ လုံး (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) ၏ ပလက်ဖောင်းကြား ဂျီသြမေတြီ ပျမ်းမျှ လုပ်ဆောင်ချက်ကို အနှစ်ချုပ်ဖော်ပြထားပြီး၊ အယ်လ်ဂရီသမ် ၁၆ မျိုး၏ ပြည့်စုံသော အဆင့်စာရင်းနှင့် မအောင်မြင်ခြင်း စာရင်းကို [smhasher3](https://crates.io/crates/smhasher3) တွင် ကြည့်ရှုပါ။

ပလက်ဖောင်းတိုင်းအလိုက် အဆင့်အသေးစိတ်နှင့် ခြင်းစာများကို ဆောင်းကြောင်းအဆုံး [စွမ်းဆောင်မှု သုံးသပ်ချက် အသေးစိတ်](#စွမ်းဆောင်မှု_သုံးသပ်ချက်_အသေးစိတ်) တွင် မြင်ရပါမည်။

![ပလက်ဖောင်းကြား ဂျီသြမေတြီ ပျမ်းမျှ တင်ပို့နှုန်း နှိုင်းယှဉ်ချက်](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

နှိုင်းယှဉ်ရန် ကိုယ်ဟန်များတွင် [gxhash](https://docs.rs/gxhash) (v4၊ `gxhash4`)၊ [lanehash](https://crates.io/crates/lanehash) (AES edition `lh_aes` နှင့် pure arithmetic edition `lanehash64`)၊ [foldhash](https://docs.rs/foldhash) (`foldhash_fast` နှင့် `foldhash_quality`)၊ [rapidhash](https://docs.rs/rapidhash)၊ [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`)၊ [ahash](https://docs.rs/ahash)၊ [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) နှင့် standard library `std` ပါဝင်သည်။

Slice မှတ်ချက် cross-machine geometric mean throughput (unit: GiB/s၊ ကြီးလေ ပြန်လေ):

| အယ်လဂရစ်သမ်   | အတို slice 4..=128 B | ရှည် slice 256 B..=256 KiB | ကျပန်း အတို slice | ဂျီဗြေသီ ပျမ်းမျှ |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                 6.92 |                      39.40 |              4.15 |             17.66 |
| gxhash4       |                 6.26 |                      37.50 |              4.02 |             16.42 |
| foldhash_fast |                 5.31 |                      13.77 |              3.51 |              8.87 |
| lh_aes        |                 2.30 |                      27.62 |              1.85 |              8.76 |
| lanehash64    |                 2.94 |                      19.97 |              2.11 |              8.25 |
| xxh3          |                 4.04 |                      13.93 |              2.59 |              7.86 |
| ahash         |                 4.20 |                      13.00 |              3.30 |              7.71 |

`HashMap` multi-key type cross-machine geometric mean throughput (10,000 keys၊ 32..=59 B URL ပါဝင်၊ unit: Mop/s၊ ကြီးလေ ပြန်လေ):

| Hasher           | u64 ဖတ်/ရေး | အတို string ဖတ်/ရေး | URL ဖတ်/ရေး | စုစုပေါင်း ဂျီဗြေသီ ပျမ်းမျှ |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |       139.0 |                33.6 |        24.6 |                         48.6 |
| ihash            |       128.6 |                33.3 |        24.9 |                         47.4 |
| foldhash_fast    |       122.4 |                33.0 |        23.7 |                         45.7 |
| ahash            |       110.7 |                30.8 |        23.6 |                         43.2 |
| foldhash_quality |       111.3 |                31.3 |        22.4 |                         42.7 |
| gxhash4          |       105.9 |                29.8 |        23.1 |                         41.8 |
| rapidhash        |       106.9 |                29.6 |        21.3 |                         40.7 |
| std              |        61.6 |                26.3 |        16.4 |                         29.9 |

ပညတ်နှင့် မှတ်ချက် ရှင်းလင်းချက်:

- `gxhash4` သည် `SMHasher3` ၏ အစစ်အမှန် ၄ မျိုး (`Zeroes`၊ `SeedZeroes`၊ `SeedBlockLen`၊ `SeedBlockOffset`) မှ မတဆိတ်ပါ။
- `fxhash` နှင့် `foldhash_fast` သည် ကျဉ်း key များ၏ read/write များအတွက် ပြန်လှန်ရန် avalanche finalization များကို ရှားချ သို့မဟုတ် ရိုးရှင်းစွာ ပြုလုပ်ထားသဖြင့် `SMHasher3` ၏ အစစ်အမှန်များ မတဆိတ်ပါ။ အပြည့်အဝ မတဆိတ်သော အသေးစိတ်ကို [smhasher3](https://crates.io/crates/smhasher3) တွင် မြင်ရပါမည်။
- `ihash` ၏ 32 / 64 / 128 / 256-bit အားလုံးသည် zero failure ဖြင့် အစစ်အမှန် ၂၀ များအားလုံးကို တဆိတ်ပြီးပါပြီ။ အသေးစိတ်ကို [hash quality](#hash_quality) တွင် မြင်ရပါမည်။
