# lexf

Full-text search တွင်，user သည် `cut` ကို ရှာဖွေလျှင် `cutting` ကို တွေ့ရန်၊ `数据库` ကို ရှာဖွေလျှင် `數據庫` ကို တွေ့ရန်၊ `1000.5` ကို ရှာဖွေလျှင် `1,000.50` ကို တွေ့ရန် မျှော်လင့်ပါသည်။

`lexf` သည် tokenization ပြီးနောက်သော အစိတ်အပိုင်းတစ်ခုစီကို retrieval forms အများစုအဖြစ် ဖြန့်ဖြူးသည် - မှာ normalized lemma ကို ပေးသည်၊ ထို့နောက် root နှင့် variants များကို ပေးသည်။

Index တည်ဆောက်ခြင်းနှင့် query သည် rules တစ်စုံတစ်လိုင်းတည်းဖြင့် ဖြန့်ဖြူးပြီး၊ နှစ်ဘက်သဘောတူညီမှုရှိသည်။ inflection ကွဲပြားမှု၊ traditional/simplified Chinese conversion၊ စာရေးသားပုံစံ ကွဲပြားမှုများကို ဖြတ်ကျော်၍ recall လုပ်နိုင်သည်။

Rules များသည် algorithms နှင့် built-in code tables အပေါ်အခြာရည်ရွယ်ထားပြီး，dictionary သို့မဟုတ် model မတင်ထားခြင်းမရှိ၊ external dependencies မရှိ၊ `unsafe` မပါဝင်ပါ။

ဒီဇိုင်းပိုင်းအရ [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) ၏ `CutMode::Search` ဖြင့် ခွဲခြမ်းထားသော စာလုံးရလဒ်များနှင့် အတူတကွ အသုံးပြုရန်ဖြစ်ပြီး၊ ထုတ်လုပ်ချက်ကို PostgreSQL နှင့် ကိုက်ညီသော စာသားရှာဖွေမှု အညွှန်းတွင် တိုက်ရိုက် ရေးသွင်းနိုင်သည်။

## အသုံးပြုနည်း

```rust
//! Search term များကို normalized forms နှင့် stems အဖြစ် ဖြန့်ဖြူးသည်

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Index side: အစိတ်အပိုင်းတစ်ခုစီအတွက် lemma နှင့် root၊ variants များကို ပေးသည်
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("ဒေတာဘေ့စ်", cfg), ["ဒေတာဘေ့စ်", "ဒေတာဘေ့စ်"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Query side: prefix query နှင့် exact phrase တွင် stem မထုတ်ယူပါ
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut နှင့်အတူ: paragraph တစ်ခုလုံးကို language detection တစ်ကြိမ်၊ အစိတ်အပိုင်းအားလုံးသည် buffer တစ်စုံတစ်လိုင်းကို အသုံးပြုသည်
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

Output:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Expansion rules

အစိတ်အပိုင်းအားလုံးကို ပထမဦးစွာ universal normalization လုပ်သည် - lowercase သို့ပြောင်းလဲ၊ fullwidth characters များကို halfwidth သို့ပြောင်းလဲ၊ script အလိုက် decimal numbers များကို ASCII numbers သို့ပြောင်းလဲ၊ curly quotes၊ hyphen types၊ spaces များကို ညီညွတ်စေပြီး，combining marks များကိုဖယ်ရှားသည်။

ထို့နောက် word တွင် မည်သည့် script ကိုတွေ့ရှိသည်အပေါ်မူတည်၍ process ခွဲသည် -

| စာအက္ခရာ | တန်းစီ | စကားလုံးအခြေ |
|---|---|---|
| Latin letters | Diacritics ဖယ်ရှားခြင်း (`café` → `cafe`)；German double letters (`häuser` → `haeuser`)；two-part hyphenated words ပေါင်းစပ်ခြင်း (`e-mail` → `email`) | English သည် Snowball Porter2 conjugation reduction အသုံးပြုသည် (`studies` → `study`)；German, French, Spanish, Portuguese, Italian, Dutch, Swedish, Turkish သည် simplified Snowball rules အသုံးပြုသည် |
| Chinese characters | Traditional မှ simplified သို့ convert လုပ်ခြင်း (OpenCC code table) | မရှိ |
| Japanese kana | Halfwidth katakana ကို fullwidth သို့ convert လုပ်ခြင်း၊ katakana ကို hiragana သို့ convert လုပ်ခြင်း | Honorific နှင့် conjugation endings ဖယ်ရှားခြင်း (`ます`၊ `ました` etc.) |
| Korean | မရှိ | Particles နှင့် endings ဖယ်ရှားခြင်း (`를`၊ `에서` etc.) |
| Cyrillic စာအက္ခရာ | `ё` → `е` | Snowball Russian |
| Arabic စာအက္ခရာ | သံရောဂါအမှတ်များ ဖယ်ရှား၊ alef၊ taa marbuta စသည့် variant များကို တန်းစီ | Light10 prefix/suffix ဖယ်ရှား |
| Greek | Stress marks ဖယ်ရှားခြင်း，`ς` → `σ` | Common inflectional suffixes |

Numbers နှင့် alphanumeric mixed words များကို သီးသန့် process လုပ်သည် -

- Pure numbers: Thousands separator commas ဖယ်ရှားခြင်း (commas နောက်တွင် digits များ ၃-digit groups အဖြစ်သာ ခွဲဝေထားသည့်အခါကဲ့သို့၊ `3,14` သည် impact မခံရဘဲ)，decimal pointနောက်သော trailing zeros များကိုဖယ်ရှားသည်။
- Alphanumeric mixed (`gpt-4o`၊ `v1.2.0`): Normalization သာလုပ်သည်，stem မထုတ်ယူပါ။

Hyphenated Latin words တွင် stem မထုတ်ယူပါ။

## API

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Word တစ်ခုကို expand လုပ်ပြီး，form တစ်ခုစီရရှိသည့်အခါ `emit` ကို တစ်ကြိမ်စီ ခေါ်သည်။

Output order သည် fixed ဖြစ်သည် - normalized lemma ကိုမကြောင့်，normalized variants များ，ထို့နောက် stems များ။

Output မှာ deduplicated ဖြစ်ပြီး，empty forms များကို မထုတ်သည်，`cfg.max_form` နှင့်တူညီသော အများဆုံး forms များကိုသာ ထုတ်သည်။

Leading/trailing whitespace များကို ignore လုပ်သည်，whitespace words များအတွက် forms မည်သည့်မျှ မထုတ်ပါ။

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each` ၏ convenient version，results များကို `Vec<String>` အဖြစ် collect လုပ်သည်။

တစ်ကြိမ်စီ call လုပ်သည့်တိုင်း buffer အသစ်ကို build လုပ်သည်，batch processing တွင် `expand_each` ကို အသုံးပြုပါ။

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`：ဘာသာစကား hint၊ default `LangHint::Auto`။ ခရီးနီ၊ kana၊ ခရီး စသည့် စာအက္ခရာများသည် စာအက္ခရာအပြင်အပေါ် မူတည်၍ ကိုင်တွင်းနည်းကို ဆုံးဖြတ်သည်၊ ဤ field သည် လက်တင်စာလုံးများအတွက် မည်သည့်ဘာသာစကား၏ stem rules ကို အသုံးပြုမည်ကို အဓိက သက်ရောက်မှုရှိသည်။
- `max_form`：Word တစ်ခုအတွက် output forms အများဆုံး，default သည် `DEFAULT_MAX_FORM` (6)။ 0 ဖြစ်သည့်အခါ မထုတ်ပါ။
- `mode`：Expansion depth，default သည် `Mode::NormAndStem`။

`lang` သည် `Auto` ဖြစ်သည့်အခါ，Latin words များသည် သက်ဆိုင်ရာ diacritics များအလိုက် word-by-word language ကို သတ်မှတ်သည်，diacritics မရှိလျှင် English အဖြစ် process လုပ်သည်။

`lang` ကို ခရီးနီ၊ ဂျပန် စသည့် non-Latin ဘာသာစကားများအဖြစ် သတ်မှတ်ထားသည့်အခါ၊ ယင်းအတွင်းရှိ လက်တင်စာလုံးများကို English ဖြင့် ကိုင်တွင်းသည်။

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`：Normalization သာလုပ်သည်。Prefix queries (ဥပမာ `'cutin':*`) နှင့် exact phrases အတွက် အသုံးပြုသည်，stem မှ prefix ကို ပြောင်းလဲခြင်းကို prevent လုပ်သည်။
- `NormAndStem`：Normalization + stem，index building နှင့် normal queries အတွက် အသုံးပြုသည်။

### Scratch

```rust
pub struct Scratch
```

ပြန်လည်အသုံးပြုနိုင်သော work buffer။

Loop တွင် တစ်ခုတည်းသော `Scratch` ကို ပြန်လည် input လုပ်သည်，word တစ်ခုစီ process လုပ်သည့်အခါ heap memory မတိုင်းတာပါ။

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Language hint။

`LangHint::from_code` သည် ISO code သို့မဟုတ် PostgreSQL full-text search config name ကို accept လုပ်သည်，case-sensitive မဟုတ်ပါ，ဥပမာ `"de"`၊`"German"`；unrecognized ဖြစ်သည့်အခါ `None` ကို return လုပ်သည်။

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Text paragraph တစ်ခု၏ primary language ကို detect လုပ်သည်，document တစ်ခုလုံးကို တစ်ကြိမ်စစ်ဆေး၍，result ကို `LexConfig::lang` သို့ input လုပ်ရန် သင့်လျော်သည်။

Non-Latin scripts များကို character ၏ Unicode block အလိုက် count လုပ်ပြီး，အများဆုံးကို ရွေးချယ်သည်။Kana ratio သည် နှစ်သက်သောအခါ，same paragraph မှ Chinese characters များကို Japanese အဖြစ် count လုပ်သည်။

Latin scripts များသည် language-specific diacritics နှင့် Snowball stopword lists တွင် language တစ်ခုချင်းစီ၏ unique function words များဖြင့် score လုပ်သည်။

Supported scripts ၏ letters မပါဝင်သည့်အခါ `LangHint::Other` ကို return လုပ်သည်；Latin scripts ကို distinguish မရသည့်အခါ `LangHint::En` ကို return လုပ်သည်။
