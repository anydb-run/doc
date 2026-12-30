# mcut

zero-copy၊ memory နည်း၊ throughput မြင့်မား၊ ဘာသာစကားအမျိုးမျိုးနှောင့်ယှင်း (ရှင်းလင်းကွမ်ချင်၊ ထရက်ဒစ်ရှင်းလင်းကွမ်ချင်၊ ဂျပန်၊ သီရိကုန်း စသည်) စကားလုံးပိုင်းခြားစာအဝတ်။ စာအဝတ်တစ်ခုလုံးရှာဖွေမှု၊ မြင်သာသတ်မှတ်ခြင်းနှင့်ရင်းမြစ်ကန့်သတ်ထားသောအခြေအနေများအတွက်။

အသစ်တိုးပွားလာသောစကားလုံးများနှင့်လက်ရှိစာရိပ်စာလုံးအခေတ်များကိုလက်ဖြင့်သတ်မှတ်ထားသောနည်းလမ်းမလိုဘဲသဘာဝအတိုင်းပိုင်းခြားနိုင်သည် (ဥပမာ `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`၊ `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`၊ `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`)။ `C++`၊ `Rust语言`၊ `GPT-4o模型` စသည့် cross-script domain-specific ဝေါဟာရများအတွက် အလုပ်ရမီအသင့်ရှိ `.mdict` user dictionary မှတစ်ဆင့် whole-word lock လုပ်နိုင်သည်။

Multilingual auto-recognition interface တစ်ခုတည်းသာ ဖော်ပြပါသည် - out-of-the-box global instance `MCUT` နှင့် configurable `Cutter::builder()` နှစ်ခုလုံးသည် zero-cost static dispatch trait `Cut` ကို implement လုပ်ပါသည်။ Core logic crate `mcut` နှင့် language-specific optional model packages များသည် ပြီးပြည့်စွာ decouple လိုက်ပါသည် (default သည် large vocabulary ကို embed လုပ်ပြီး၊ small vocabulary သို့မဟုတ် fully stripped external mount ကိုလည်း ယွယ်ရွေးနိုင်သည်)။ Model များအားလုံးသည် `&'static [u8]` read-only slice မှတစ်ဆင့် on-demand page fault mapping ဖြင့် လုပ်ဆောင်ပြီး၊ cold start ၏ heap allocation သုည၊ inference သည် pure CJK stack fast path + `fearless_simd` vectorized boundary detection ကို အသုံးပြုကာ၊ steady-state `cut_each` သည် heap allocation သုည၊ library အာရုံခြုံ `#![forbid(unsafe_code)]` ဖြစ်ပါသည်။

## Performance evaluation

${ ./bench.md }

## အသုံးပြုနည်းနှင့် tokenization modes

အောက်ပါဥပမာသည် [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) ၏ လုပ်ဆောင်ပုံနှင့် ကိုက်ညီသည်:

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. Out-of-the-box global instance MCUT - precise၊ full segmentation နှင့် search modes ကို demo
  let text = "နန်ကျင်းမြို့ ယန်စဲမြစ်တံတားကြီး";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Mixed languages၊ traditional Chinese နှင့် English/numbers/version identifiers များကို auto-recognize
  let mixed = "Qdrant ၏ ကုဒ်ဖြင့် ယူနစ်စမ်းသပ်မှု၊ Rust 1.85 သည် UTF-8 နှင့် GPT-4o ကို ပံ့ပိုးသည်";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "ရိုးရာတရုတ်စာ နှင့် ဂျပန်ဘာသာ စမ်းသပ်မှု နှင့် Rust 1.85 ရောစပ်ရှာဖွေရေးအင်ဂျင်";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Zero-heap-allocation streaming output၊ whitespace နှင့် punctuation byte offsets များကို ထိန်းသိမ်း
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, ကမ္ဘာ 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Pre-built .mdict zero-copy user dictionary override (Rust language / GPT-4o model စသည့် cross-script domain words များကို support)
  let owned = OwnedUserDict::from_word_li(["Rust ဘာသာစကား", "GPT-4o မော်ဒယ်"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("ကျွန်ုပ်သည် Rust ဘာသာစကားကို အသုံးပြု၍ GPT-4o မော်ဒယ်ကို ခေါ်ရသည်ကို နှစ်သက်သည်", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. LangCut ဖြင့် new languages များကို connect လုပ်ပြီး built-in multilingual mixed routing ကို ထိန်းသိမ်း
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ နန်ကျင်းမြို့!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Zero-copy empty model statistics ကို ကြည့်ရှု
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokenization modes

- `CutMode::Precise` - Point-wise boundary score များပေါ်မူတည်၍ single-pass optimal segmentation လုပ်ပြီး Thai TCC syllable cluster protection နှင့် user dictionary hard boundaries များကို ညှိနှိုင်းပါသည်။
- `CutMode::Search` - Precise words အပေါ်တွင် အရှည် ၂ လုံးထက် အကျယ်သော words အတွက် dictionary-hit ၂/၃-character subwords များကို ဖြည့်တင်းပါသည်။ Dictionary subword မသွင်းသော long unlisted words များကို negative threshold မှတစ်ဆင့် weak boundary ဖြင့် ချေထွက်ပြီး original word ကို output လုပ်ကာ search engine inverted index recall ကို မြှင့်တင်ပါသည်။
- `CutMode::Full` - Dictionary prefix matches များအားလုံးကို enumerate လုပ်ပြီး (cross-script user dictionary များလည်း ပါဝင်)၊ dictionary hit analysis အတွက် ချိန်ညီပါသည်။ Dictionary hit မရှိသော CJK characters သည် single character သို့၊ Japanese သည် fine script segments သို့၊ Thai သည် TCC clusters သို့ fallback လုပ်ပါသည်။

Non-space-separated scripts (Korean၊ English၊ Russian၊ Arabic၊ Greek၊ Hebrew၊ Devanagari စသည်) သည် precise နှင့် search modes တို့တွင် word-အတွင်း apostrophe၊ hyphen၊ underscore နှင့် thousands/decimal point connector များကို auto preserve လုပ်ပါသည် (ဥပမာ `UTF-8`၊ `GPT-4o`၊ `v1.20.3`၊ `1,000,000`၊ `3.5`၊ `don't`၊ `по-русски`၊ `foo_bar` စသည်)။ Numbers များကို `TokenKind::Number` ဟု တစ်တူတည်း mark လုပ်ပါသည်။

### Vocabulary tiered splitting နှင့် feature trimming

Model weights များကို "language × scale" ဖြင့် ၆ zero-dependency `#![no_std]` data crates သို့ split လုပ်ထားပြီး `dep:` မှတစ်ဆင့် strictly gated on-demand pull လုပ်သည်။ အနာဂတ်တွင် algorithm crate သာ upgrade လုပ်သောအခါ dictionary data ကို ပြန် download လုပ်ရန် မလိုပါ။ Same language ၏ large/small features များအားလုံး enable ဖြစ်သောအခါ (ဥပမာ `--all-features` သို့မဟုတ် multi-party dependency mixing)၊ additively large vocabulary ကို ဦးစွာ ရွေးပြီး linker dead code elimination ဖင့် small vocabulary ကို ဖြတ်သည် -

| ဂုဏ်သတ္တိ / ဝေါဟာရ်ပုဒ် | ဝေါဟာရ် / နေရာတန်ဖိုးပမာဏ | မူရင်းရွယ်အား | လိပ်ပွတ်ဒေါင်းလုဒ် (`gz`) | အကဲခတ်ထိန်းသိမ်း `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`၊ default） | 158,000 စကားလုံး / 328,032 slot | 4.15 MiB | 2.12 MiB | ရှင်းလင်း `0.9804`（boundary `0.9930`）· ထရက်ဒစ်ရှင်း `0.9591` |
| `mcut_ja`（`ja`၊ default） | 60,000 စကားလုံး / 161,960 slot | 2.09 MiB | 1.03 MiB | ဂျပန် `0.9843`（boundary `0.9943`） |
| `mcut_th`（`th`၊ default） | 35,000 စကားလုံး / 158,360 slot | 1.99 MiB | 1.00 MiB | သီရိကုန်း `0.9214`（boundary `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48,000 စကားလုံး / 101,360 slot | 1.35 MiB | 0.68 MiB | ရှင်းလင်း `0.9162`（boundary `0.9695`）· ထရက်ဒစ်ရှင်း `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25,000 စကားလုံး / 60,328 slot | 0.82 MiB | 0.39 MiB | ဂျပန် `0.9816`（boundary `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24,000 စကားလုံး / 108,576 slot | 1.37 MiB | 0.68 MiB | သီရိကုန်း `0.9015`（boundary `0.9629`） |

- default features: `default = ["global", "lg"]`（global `MCUT` နှင့် `zh`/`ja`/`th` large word tables ကို activate သည်၊ ဘာသာစကားသုံးမျိုးစုပေါင်း `8.23 MiB` original / `4.15 MiB` `gz` download）။
- lightweight edge build: `default-features = false, features = ["global", "sm"]`（ဘာသာစကားသုံးမျိုး small word tables စုပေါင်း `3.54 MiB` original / `1.76 MiB` `gz` download）။
- Language-specific trimming နှင့် mixing - `zh` တစ်ခုတည်း enable လို့ရပြီး `["global", "zh", "ja-sm"]` ကဲ့သို့ mix လည်း ပြုလုပ်နိုင်သည်။
- External zero-embed - `default-features = false` ဖင့် model နှင့် `MCUT` ကို လုံးဝ embed မလုပ်၊ `Model::from_slice` / `UserDict::from_slice` ဖင့် runtime `mmap` slices ကို zero-copy map လုပ်နိုင်သည်။ `Cutter::builder().with_model(model)` ဖင့် language တစ်ခုကို override လုပ်သောအခါ corresponding built-in `.rodata` page သည် လုံးဝ access မပြုလုပ်ပါ။

## Chinese သာဓါတ် sentence များအတွက် tokenization outcomes

အောက်ပါသည် `mcut_bench -- --sample` မှတစ်ဆင့် `MCUT` ကို Chinese ambiguous sentences၊ traditional sentences နှင့် multilingual mixed sentences များပေါ်တွင် တိုင်းတာရရှိသော output များဖြစ်သည် -

| မူရင်းစာ | တိကျမော်ဒ် | ရှာဖွေမော်ဒ် |
|---|---|---|
နန်ကျင်းမြို့ ယန်စီမြစ်တံတား | နန်ကျင်းမြို့ / ယန်စီမြစ်တံတား | နန်ကျင်း / နန်ကျင်းမြို့ / ယန်စီမြစ် / တံတား / ယန်စီမြစ်တံတား |
| အိမ်ထောင်ရှိသူများနှင့် အိမ်ထောင်မပြုရသေးသူများ | အိမ်ထောင်ပြုခြင်း / သော / နှင့် / မပြုရသေး / အိမ်ထောင်ပြုခြင်း / သော | အိမ်ထောင်ပြုခြင်း / သော / နှင့် / မပြုရသေး / အိမ်ထောင်ပြုခြင်း / သော |
အသက်၏မူလအစကို လေ့လာခြင်း | လေ့လာခြင်း / အသက် / ၏ / မူလအစ | လေ့လာခြင်း / အသက် / ၏ / မူလအစ |
ပင်းပေါင်းဘောလုံးများကို လောင်းဈေးရောင်းပြီးသွားပြီ | ပင်းပေါင်းဘောလုံး / လောင်းဈေးရောင်းခြင်း / ပြီးသွားပြီ | ပင်းပေါင်း / ပင်းပေါင်းဘောလုံး / လောင်းဈေးရောင်းခြင်း / ပြီးသွားပြီ |
မိုးရွာသောနေ့တွင် ဧည့်သည်ကို ခေါင်းစည်းထားသော်လည်း ကောင်းကင်က ခေါင်းစည်းသော်လည်း လူကိုမခေါင်းစည်း | မိုးရွာသောနေ့ / ခေါင်းစည်းခြင်း / ဧည့်သည် / ကောင်းကင် / လူကိုခေါင်းစည်းခြင်း / မခေါင်းစည်းခြင်း | မိုးရွာခြင်း / မိုးနေ့ / မိုးရွာသောနေ့ / ခေါင်းစည်းခြင်း / ဧည့်သည် / ကောင်းကင် / လူကိုခေါင်းစည်းခြင်း / မခေါင်းစည်းခြင်း |
စက်မှုနှင့် သတင်းအချက်အလက်ဝန်ကြီးဌာနမှ အမျိုးသမီးဝန်ထမ်းသည် လစဉ် လက်အောက်ခံဌာနများသို့ သွားရောက်စဉ် 24-ပေါက် စွပ်ပြေးစက်များကဲ့သို့သော နည်းပညာပိုင်းဆိုင်ရာ ပစ္စည်းများ၏ တပ်ဆင်ရေးအလုပ်များကို ကိုယ်တိုင်ညွှန်ကြားရသည် | စက်မှု / သတင်းအချက်အလက် / အမျိုးသမီး / ဝန်ထမ်း / လစဉ် / သွားရောက်ခြင်း / လက်အောက်ခံ / ဌာန / အားလုံး / လိုအပ်ခြင်း / ကိုယ်တိုင် / ညွှန်ကြားခြင်း / 24 / ပေါက် / စွပ်ပြေးစက် / စသည်တို့ / နည်းပညာပိုင်းဆိုင်ရာ / ပစ္စည်းများ / ၏ / တပ်ဆင်ရေး / အလုပ် | စက်မှု / သတင်းအချက်အလက် / အမျိုးသမီး / ဝန်ထမ်း / လစဉ် / သွားရောက်ခြင်း / လက်အောက်ခံ / ဌာန / အားလုံး / လိုအပ်ခြင်း / ကိုယ်တိုင် / ညွှန်ကြားခြင်း / 24 / ပေါက် / စွပ်ပြေး / စွပ်ပြေးစက် / စသည်တို့ / နည်းပညာ / နည်းပညာပိုင်းဆိုင်ရာ / ပစ္စည်းများ / ၏ / တပ်ဆင်ရေး / အလုပ် |
| တရုတ်ပြည်သူ့ဘဏ်သည် အပ်ငွေအရန်ရန်ပုံငွေနှုန်းကို လျှော့ချမည်ဟု ကြေညာသည် | တရုတ်ပြည်သူ့ဘဏ် / ကြေညာ / လျှော့ချ / အပ်ငွေ / အရန်ရန်ပုံငွေ / နှုန်း | တရုတ် / နိုင်ငံသား / ပြည်သူ / ဘဏ် / တရုတ်လူမျိုး / တရုတ်ပြည်သူ့ဘဏ် / ကြေညာ / လျှော့ချ / အပ်ငွေ / ပြင်ဆင် / အရန်ရန်ပုံငွေ / နှုန်း |
| Rust 1.85 သည် UTF-8၊ GPT-4o နှင့် v1.20.3 ကို ပံ့ပိုးပြီး စွမ်းဆောင်ရည်မြင့် စာသားအပြည့်အစုံ ရှာဖွေမှုကို ပေးစွမ်းသည် | Rust / 1.85 / ပံ့ပိုး / UTF-8 / GPT-4o / နှင့် / v1.20.3 / စွမ်းဆောင်ရည်မြင့် / စာသားအပြည့်အစုံ / ရှာဖွေခြင်း | Rust / 1.85 / ပံ့ပိုး / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / နှင့် / v1.20.3 / v1 / 20 / 3 / စွမ်းဆောင်ရည် / စွမ်းဆောင်ရည်မြင့် / စာသားအပြည့်အစုံ / ရှာဖွေခြင်း |
ငါသည် C++ နှင့် Rust ဘာသာစကားများဖြင့် ရှာဖွေရေးအင်ဂျင်တစ်ခုကို ဖွံ့ဖြိုးတိုးတက်စေသည် | ငါ / အသုံးပြုခြင်း / C / နှင့် / Rust / ဘာသာစကား / ဖွံ့ဖြိုးတိုးတက်စေခြင်း / ရှာဖွေရေးအင်ဂျင် | ငါ / အသုံးပြုခြင်း / C / နှင့် / Rust / ဘာသာစကား / ဖွံ့ဖြိုးတိုးတက်စေခြင်း / ရှာဖွေခြင်း / အညွှန်း / အင်ဂျင် / ရှာဖွေရေးအင်ဂျင် |
ဒီနေ့ နန်ကျင်းမြို့ ယန်စီမြစ်တံတားကို သွားမယ်။ မနက်ဖြန်တော့ တိုကျိုမှာ စမ်းသပ်မယ်။ | ဒီနေ့ / သွားခြင်း / နန်ကျင်းမြို့ / ယန်စီမြစ်တံတား / မနက်ဖြန် / は / တိုကျို / で / စမ်းသပ်ခြင်း / し / ます | ဒီနေ့ / သွားခြင်း / နန်ကျင်း / နန်ကျင်းမြို့ / ယန်စီမြစ် / တံတား / ယန်စီမြစ်တံတား / မနက်ဖြန် / は / တိုကျို / で / စမ်း / စမ်းသပ်ခြင်း / စမ်းသပ်ခြင်း / し / ます |
ရိုးရာတရုတ်စာ ရှာဖွေရေးအင်ဂျင်နှင့် လူတည်ဆောက်ဉာဏ် ဒေတာဘေ့စ်စနစ် | ရိုးရာ / တရုတ်စာ / ရှာဖွေခြင်း / အင်ဂျင် / နှင့် / လူတည်ဆောက်ဉာဏ် / ဒေတာဘေ့စ် / စနစ် | ရိုးရာ / တရုတ်စာ / ရှာဖွေခြင်း / အင်ဂျင် / နှင့် / လူတည်ဆောက် / ဉာဏ် / လူတည်ဆောက်ဉာဏ် / ဒေတာ / ဒေတာဘေ့စ် / စနစ် |
ထိုင်ပေမြို့အစိုးရသည် အလျင်မြင့်ရထားလမ်းနှင့် သဘာဝဘာသာစကား ကိုင်တွယ်မှုနည်းပညာတို့ကို မြှင့်တင်နေသည် | ထိုင်ပေမြို့ / အစိုးရ / မြှင့်တင်ခြင်း / အလျင်မြင့်ရထားလမ်း / နှင့် / သဘာဝဘာသာစကား / ကိုင်တွယ်ခြင်း / နည်းပညာ | ထိုင်ပေ / ထိုင်ပေမြို့ / အစိုးရ / မြှင့်တင်ခြင်း / အလျင်မြင့် / ရထားလမ်း / အလျင်မြင့်ရထားလမ်း / နှင့် / သဘာဝ / ဘာသာစကား / သဘာဝဘာသာစကား / ကိုင်တွယ်ခြင်း / နည်းပညာ |
| ရိုးရာတရုတ်စာ၊ ဂျပန်ဘာသာ စမ်းသပ်မှုနှင့် Rust 1.85 ကို ပေါင်းစပ်ထားသော ရှာဖွေရေးအင်ဂျင် | ရိုးရာ / တရုတ်စာ / နှင့် / ဂျပန် / ဘာသာ / စမ်းသပ်မှု / နှင့် / Rust / 1.85 / ပေါင်းစပ် / ရှာဖွေ / အင်ဂျင် | ရိုးရာ / တရုတ်စာ / နှင့် / ဂျပန် / ဘာသာ / စမ်း / သပ် / စမ်းသပ်မှု / နှင့် / Rust / 1.85 / ပေါင်းစပ် / ရှာဖွေ / အင်ဂျင် |

အသစ်တိုးပွားလာသောစကားလုံးများနှင့်လက်ရှိစာရိပ်စာလုံးအခေတ်များကိုလည်းလက်ဖြင့်သတ်မှတ်ထားသောနည်းလမ်းမလိုဘဲသဘာဝအတိုင်းပိုင်းခြားနိုင်သည် (ဥပမာ `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`)။ `C++`၊ `Rust语言`၊ `GPT-4o模型` စသည့် cross-script domain-specific ဝေါဟာရများအတွက် အလုပ်ရမီအသင့်ရှိ `.mdict` user dictionary မှတစ်ဆင့် whole-word lock လုပ်နိုင်သည် (အပိုင်းဆင့်၂၄ အဆင့်မြင်ရမည်)။

## Algorithm နှင့် design

- Block-vectorized pointwise linear classification (PLC) - [Vaporetto](https://arxiv.org/abs/2406.17185) ကို ကိုးကား၍ tokenization ကို character gap တစ်ခုစီ၏ linear scoring အဖြစ် modeling လုပ်ကာ Viterbi lattice နှင့် heap dynamic array များကို လုံးဝ ဖျက်ရှင်းလိုက်သည်။ သာမန် path သည် fixed 128-slot contiguous stack buffer နှင့် [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefix-trimmed batch boundary determination ကို အသုံးပြုသည်။ Pure BMP Chinese character short sentences များသည် ultra-minimal stack fast path သို့ ဆက်ဝင်ပြီး 3-byte stride ဖြင့် decode လုပ်ကာ `HAN4` type bias ကို pre-fold လုပ်ထားသည်။ `i16` overflow မရှိကြောင်း mathematically proven ဖြစ်ပါက single-instruction `wrapping_add` ဖြင့် accumulate လုပ်ပြီး additional working memory ကို constant $O(1)$ အဖြစ် ထားရှိသည်။ `Search` mode သည် scoring phase တွင် `u64`/`u128` bitmask တွင် မှတ်သားထားသော 2/3-character dictionary hit results ကို reuse လုပ်ပြီး long word အတွက် secondary table lookup ကို မလိုအပ်အောင် လုပ်သည်။
- 8-slot SWAR SwissTable fused prefix tree (`FusedTrie`) - single-character weights, 2/3-gram weights နှင့် two-level dictionary prefix matching များကို static zero-copy structure တစ်ခုတည်းတွင် fuse လုပ်ထားပြီး load-time တွင် fixed slot group slicing ဖြင့် validate လုပ်ကာ hot path segmentation နှင့် division overhead ကို ရှောင်ရှားထားသည်။ Hot zone BMP Chinese characters များသည် direct-index array မှတစ်ဆင့် 14-bit compact character ID သို့ တစ်ချက်ချင်း mapping ခြင်းဖြစ်ပြီး 4-byte single-character weight table သည် L1 cache တွင် resident ဖြစ်သည်။ Depth ≥ 2 ဖြစ်သော transition slots များသည် per-group-of-8 `u64` carry-free SWAR 7-bit label parallel comparison ကို အသုံးပြုပြီး miss ဖြစ်သော queries များ၏ ~95% သည် single-character control byte ကို load ပြီးပါက main slot table မထိရောက်ဘဲ terminate ခြင်းဖြစ်သည်။ Internal nodes များတွင် 20-bit child Bloom filter နှင့် 2-bit vocabulary strong/weak level bits များကို ထပ်ဆောင်း ထည့်ထားပြီး 4-word-ahead software prefetching ဖြင့် memory access latency ကို mask လုပ်ထားသည်။
- SIMD ဝါကျနယ်နိမိတ် စကင်ဖတ်ခြင်းနှင့် script-cross routing - Kana မပါသော စာရွက်စာတမ်းများကို `fearless_simd` `u8x16` ဖြင့် အပိုင်းအလိုက် လျင်မြန်စွာ ဆုံးဖြတ်၍ ဝါကျအလိုက် ခွဲခြင်းကို တိုက်ရိုက်ကျော်သွားသည်။ CJK သတ်ပုတ်များနှင့် full-width သင်္ကေတများသည် interval fast path ဖြင့် Unicode slow table lookup ကို ရှောင်ကွင်းသည်။ Kana ပါသော စာရွက်စာတမ်းများတွင် kana နှင့် 515 mutually exclusive CJK-Japanese characters (`O(1)` compile-time `[u64; 328]` bitmap lookup) ကို ပေါင်းစပ်၍ တရုတ်၊ ဂျပန် သို့မဟုတ် ဝါကျအတွင်း ရောစပ်ခွဲခြားမှု routing ကို အလိုအလျောက် ဆုံးဖြတ်သည်။
- Unified zero-cost trait abstraction - `Cut` သည် `MCUT`၊ `Cutter`၊ `PlcSegmenter` entry points များကို unify လုပ်သည်။ `LangCut` နှင့် `LangPack` များသည် compile-time generic chain `LangChain<L, E>` (သို့မဟုတ် slice/`Vec`) မှတစ်ဆင့် new languages များကို extend လုပ်ပြီး၊ zero-size placeholder `NoLang::IS_EMPTY` သည် compile-time တွင် redundant branches များကို eliminate လုပ်သည်။
- `.mcut` နှင့် `.mdict` binary formats - `.mcut` (80-byte file header - 30-byte two-level dictionary weights + type table + `FusedTrie` ပါဝင်) နှင့် `.mdict` (32-byte file header + mixed-script marker + Daciuk minimal acyclic FST) များသည် magic numbers၊ load-time bounds checking နှင့် `ihash::hash32` checksum များကို carry လုပ်ထားပြီး၊ verification ပြီးနောက် zero-copy reference ပြုလုပ်နိုင်သည်။

## Offline training နှင့် pre-built dictionary

အလိုအလျောက်အတည်ပြုထားသော ဝေါဟာရ်စာရင်းသည် အဆင့်ဆင့်ဆက်လက်အသွင်ပြောင်းလျက်ရှိပြီး စာပေမူရင်းသည် ပုံမှန်သက်ရပ်ဝေါဟာရ်ကုဒ်ဘုတ်ထက် ပိုမိုမီမီပြင်ဆင်နိုင်သည် — `Ultra-FineWeb-zh`၊ `FineWeb-2` နှင့် Universal Dependencies အခြေခံစာပေမူရင်းများအပြင် [Bluesky](https://bsky.network/) အစစ်အမှန်မိတ်ဆွေပရိုဂရမ်တွင် အွန်လိုင်းအသုံးများဝေါဟာရ်များကို တပြေးတည်းချိတ်ဆက်ထားခြင်းဖြင့် `嘉豪`၊ `情绪价值`၊ `硬控`၊ `草台班子`၊ `打工人`၊ `大模型`၊ `小红书`၊ `脆友`၊ `松弛感`၊ `智能体`၊ `豆包`၊ `青鳥` စသည့် ခေတ်မီအသစ်ဝေါဟာရ်များကို မူလအခြေအနေတင် တိကျစွာခွဲစိတ်နိုင်စေသည်။

complete corpus၊ crawler နှင့် training tools များကို [mcut_train](https://atomgit.com/i18n-site/mcut_train) တွင် independent hosting ထားသည်：

- PageRank အခြေခံ social corpus collection（`mcut_train crawl`）：live streaming နှင့် topic seed များကို combine ပြီး multi-script follow relationship graph တည်ဆောက်သည်၊ topic-sensitive Personalized PageRank ဖြင့် active accounts ကို select သည်（default `min_follower = 10`、ရှင်းလင်း/ထရက်ဒစ်ရှင်းကွမ်ချင် unlimited-အများစားရှိသမျှမိရယူသည်），low posting နှင့် follow farming accounts ကို filter ပြီး `data/{zh,zh-TW,ja,th}` language-specific directories တွင်တစ်ဦးတစ်ဦး [NestedText](https://nestedtext.org/) (`.nt`) file ဖြင့် store သည်；write မိတ်ဆက်မီ single author အတွင်း original post နှင့် SimHash dedup လုပ်ပြီး `last_rkey` အရ checkpoint incremental update ပံ့ပိုးသည်။
- semantic hash dedup（`mcut_train dedup`）：64-bit Charikar SimHash နှင့် 5-segment LSH (Hamming distance 4 မျော်တမ်း similar ပုံမှတ်) ကို post-cross dedup နှင့် independent sentence splitting အတွက်အသုံးပြုသည်，author-identified corpus stream ကို output ပြီး cross-author distribution ကို measure သည်။
- dual-stream unsupervised new word mining（`mcut_train mine`）：multi-shard web corpus နှင့် social multi-author corpus stream များကို combine ပြီး，Min-Split mutual information (PMI)、left-right branch entropy ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/))、adjacency type count ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) နှင့် C-value substring absorption correction ပေါင်းစပ်သုံး၍ new words မှာဖွေသည်၊ `filter/*.txt` နှင့် manual word list audit ဖြင့် fragments နှင့် noise ကို filter သည်။
- AutoPhrase POS boundary + word-level MDL EM self-distillation（`mcut_train em-segment`）：[AutoPhrase](https://arxiv.org/abs/1702.04457) နှင့် Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) ကို reference ပြီး，POS boundary နှင့် word-level MDL compression gain test ကို pass သော high cohesion new words များကိုသာ word list တွင် merge သည်，3-round EM Viterbi re-segmentation လုပ်ပြီး OpenCC (`s2twp`/`s2hk`) နှင့် actual traditional Chinese social new words ကို combine ၍ dual-level core/extended word tables ထုတ်သည်။
- L1-L2 linear SVM နှင့် impact pruning（`mcut_train train`）：coordinate descent ဖြင့် L1-regularized L2-loss linear SVM ကို solve သည်，frequency-weighted impact $\sum |w| \cdot \sqrt{f}$ ဖြင့် high-benefit n-grams ကို select ပြီး `.mcut` တွင် quantize package သည်။

latest social corpus ကို periodically fetch ပြီး dictionary retrain update လုပ်လိုပါက၊အောက်ပါ steps ဖြင့်လုပ်ဆောင်ပါ：

```bash
# 1. independent corpus နှင့် training repository ကို clone သည်
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank အခြေခံ incremental fetch - latest Bluesky corpus ကို data/{zh,zh-TW,ja,th} တွင်မိရယူသည်
./script/crawl.sh

# 3. semantic hash dedup၊ dual-stream new word mining၊ EM re-segmentation၊ 6-tier models ကို mcut_dict တွင် retrain သည်
./script/train_all.sh

# 4. new OOV word list audit နှင့် old/new model segmentation comparison (noise words ကို filter/zh.txt တွင် append ပြီး re-run လုပ်ပါ)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. text dictionary ကို zero-copy .mdict binary dictionary ဖြင့် compile သည်၊ သို့မဟုတ် model/dictionary statistics ကို view သည်
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## စွမ်းဆောင်ရည်အကဲခတ်အသေးစိတ်

${ ./bench/detail.md }
