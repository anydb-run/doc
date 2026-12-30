# lexf

នៅក្នុងការស្វែងរកពេញអត្ថបទ អ្នកប្រើប្រាស់ស្វែងរក `cut` រំពឹងប្រទះ `cutting` ស្វែងរក `数据库` រំពឹងប្រទះ `數據庫` ស្វែងរក `1000.5` រំពឹងប្រទះ `1,000.50`។

`lexf` ពង្រីកពាក្យនីមួយៗក្រោយពេលបំបែកពាក្យទៅជាទម្រង់ស្វែងរកជាច្រើន៖ ដំបូងផ្តល់ទម្រង់ canonical រួចផ្តល់ឫសពាក្យ និង variant។

ការបង្កើត index និងការស្វែងរកប្រើច្បាប់ពង្រីកត្រជាក់ដូចគ្នា ចុងទាំងពីរត្រូវគ្នាធម្មជាតិ អាចរកឃើញឆ្លងកាត់ inflection ឆ្លងកាត់ traditional/simplified និងឆ្លងកាត់ទម្រង់សរសេរផ្សេងៗ។

ច្បាប់ទាំងអស់ផ្អែកលើ algorithm និង code table ដែលរក្សាខាងក្នុង មិនទាញយក dictionary ឬ model ទេ គ្មាន dependency ខាងក្រៅ ហើយមិនមាន `unsafe` ទេ។

តាមការរចនា វាត្រូវបានប្រើរួមជាមួយលទ្ធផលបំបែកពាក្យរបស់ `CutMode::Search` ក្នុង [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) ហើយលទ្ធផលដែលបានផ្តល់អាចសរសេរដោយផ្ទាល់ទៅក្នុងសន្ទស្សន៍អត្ថបទពេញលេញដែលស៊ីសង្វាក់នឹង PostgreSQL។

## ការប្រើប្រាស់

```rust
//! ពង្រីកពាក្យស្វែងរកទៅជាទម្រង់ canonical និងឫសពាក្យ

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // ចុង index៖ ពាក្យនីមួយៗផ្តល់ទម្រង់ដើម ឫសពាក្យ និង variant
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("មូលដ្ឋានទិន្នន័យ", cfg), ["មូលដ្ឋានទិន្នន័យ", "មូលដ្ឋានទិន្នន័យ"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // ចុងស្វែងរក៖ ការស្វែងរក prefix និង exact phrase មិនទាញយកឫសពាក្យ
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // ប្រើគ្រប់ mcut៖ វាស់វែងភាសាម្តងសម្រាប់អត្ថបទទាំងមូល ពាក្យទាំងអស់ប្រើ buffer ក្រុមត្រជាក់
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

លទ្ធផល៖

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## ច្បាប់ពង្រីក

ពាក្យទាំងអស់ធ្វើ normalization ទូទៅមុនសិន៖ ប្តូរ lowercase កែរក្សរ fullwidth ទៅ halfwidth លេខក្នុងអក្សរផ្សេងៗប្តូរទៅ ASCII digit កំណែសង គ្រប់ hyphen និង whitespace ឱ្យឯកតា លុប combining mark។

រួចបែងចែកតាមអក្សរដែលលេចកើតក្នុងពាក្យ៖

| អក្សរ | Normalization | ឫសពាក្យ |
|---|---|---|
| អក្សរ Latin | លុប diacritic (`café` → `cafe`)៖ កែ double letter របស់ភាសាអាល្លឺម៉ង់ (`häuser` → `haeuser`)៖ ភ្ជាប់ពាក្យ hyphen ពីរជិតគ្នា (`e-mail` → `email`) | ភាសាអង់គ្លេសប្រើ Snowball Porter2 បន្ថែម lemma (`studies` → `study`)៖ ភាសាអាល្លឺម៉ង់ បារាំង អេស្ប៉ាញ ប៉ូរុយកាល់ អីតាលី ហឺរ៉ង់ ស៊ុវែដ តួក្សូ ប្រើច្បាប់ Snowball សម្រួល |
| អក្សរចិន | ប្តូរ traditional ទៅ simplified (OpenCC code table) | គ្មាន |
| អក្សរហ្ស៊ីនីជប៉ុន | បម្លែងអក្សរកាតាកាណាពាក់កណ្តាលទៅជាទំហំពេញ ហើយបម្លែងអក្សរកាតាកាណាទៅជាហិរ៉ាកាណា | ដកទម្រង់គោរព និងចុងពាក្យដែលប្រែប្រួលទៅតាមកាលទំនើប (ដូចជា `ます`、`ました` ជាដើម) ចេញ |
| ភាសាកូរ៉េ | គ្មាន | ដកចេញនូវបុព្វបទ និងទ้ายពាក្យ（`를`、`에서` ជាដើម） |
| អក្សរ Cyrillic | `ё` → `е` | Snowball ភាសារុស្សី |
| អក្សរអារ៉ប្យ | លុប vowel mark ធ្វើឱ្យឯកតា alef  taa marbuta និង variant ផ្សេងៗ | Light10 បំបែក prefix/suffix |
| អក្សរហ្គ្រិក | លុប stress  `ς` → `σ` | suffix inflection ធម្មតា |

ពាក្យលេខ និងពាក្យលេខ-អក្សររួមគ្នា ប្រើការគ្រប់គ្រងដាច់ដោយឡែក៖

- លេខសុទ្ធ៖ លុប comma thousands separator (គ្រាន់តែនៅពេលខ្ទង់ក្រោយ comma ជា group 3 ជាមួយគ្នា `3,14` មិនទទួលផល) លុប 0 trailing នៃពាក់កណ្តាល។
- លេខ-អក្សររួមគ្នា (`gpt-4o`  `v1.2.0`)៖ ធ្វើ normalization គត់ មិនទាញយកឫសពាក្យ។

ពាក្យ Latin ដែលមាន hyphen មិនទាញយកឫសពាក្យ។

## រចនាសម្ព័ន្ធ API

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

ពង្រីកពាក្យមួយ រាល់ពេលទទួលបានទម្រង់មួយ ហៅ `emit` ម្តង។

លំដាប់ទទួលបានជាថេរ៖ canonical ដើមនៅមុន បន្ទាប់ canonical variant ទាំងអស់ ទីបំផុតឫសពាក្យ។

ទទួលបានបានលុប duplicate រួចហើយ ទម្រង់ទទេមិនទទួលបាន ច្រើនបំផុត `cfg.max_form`។

ចន្លោះទំនេរនៅផ្នែកដើម និងចុងនឹងត្រូវបានគេមិនអើពើ ហើយពាក្យដែលមានតែចន្លោះទំនេរនឹងមិនត្រូវបានបង្ហាញក្នុងទម្រង់ណាមួយឡើយ។

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

កំហុះ `expand_each` ខ្លីជាង លទ្ធផលចម្លើងជា `Vec<String>`។

រាល់ពេលហៅ បង្កើត buffer ថ្មីមួយ ពេលដំណើរការ batch ប្រើ `expand_each`។

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`：ការបញ្ជាក់អំពីភាសា ដែលតាមស្តង់ដារគឺ `LangHint::Auto`។ អក្សរចិន កាណាជី កូរ៉េ និងអក្សរផ្សេងទៀតត្រូវបានកំណត់របៀបដំណើរការដោយខ្លួនវាផ្ទាល់ ហើយវាលនេះជាចម្បងប៉ះពាល់ដល់ការជ្រើសរើសច្បាប់ឫសពាក្យសម្រាប់ពាក្យដែលប្រើអក្សរឡាទីនពីភាសាណាមួយ។
- `max_form`៖ ចំនួនទម្រង់ច្រើនបំផុតសម្រាប់ពាក្យមួយ លំនាំដើម `DEFAULT_MAX_FORM` (6)។ 0 គឺមិនទទួលបាន។
- `mode`៖ កម្រិតពង្រីក លំនាំដើម `Mode::NormAndStem`។

នៅពេល `lang` ជា `Auto` ពាក្យ Latin កំណត់ភាសាតាម diacritic របស់ខ្លួននីមួយៗ បើគ្មាន diacritic ក៏ប្រើភាសាអង់គ្លេស។

`lang` កាលកំណត់ជាភាសាចិន ជប៉ុន ឬភាសាដែលមិនមែនលាទីនផ្សេងទៀត ពាក្យអក្សរលាទីននៅក្នុងនោះត្រូវបានដោះស្រាយតាមភាសាអង់គ្លេស។

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`៖ ធ្វើ normalization គត់។ ប្រើសម្រាប់ prefix query (ដូចជា `'cutin':*`) និង exact phrase ដើម្បីការពារឫសពាក្យមិនផ្លាស់ប្តូរ prefix។
- `NormAndStem`៖ normalization បន្ថែមឫសពាក្យ ប្រើសម្រាប់ការបង្កើត index និងការស្វែងរកធម្មតា។

### Scratch

```rust
pub struct Scratch
```

ការងារ buffer ដែលអាចប្រើវិញបាន។

នៅក្នុង loop បញ្ចូល `Scratch` ត្រជាក់មួយដដែល ពេលដំណើរការពាក្យនីមួយៗ មិន allocate ទំនោរ memory ទៀត។

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

ព័ត៌មានភាសា។

`LangHint::from_code` ទទួល ISO code ឬ PostgreSQL ពេញអត្ថបទស្វែងរកការកំណត់ មិនបាត់ខ្ចី uppercase/lowercase ដូចជា `"de"`  `"German"`៖ បើមិនអាចរកឃើញ ត្រឡប់មក `None`។

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

វាស់វែងភាសាចម្បងរបស់អត្ថបទមួយ អស្ចារ្យសម្រាប់វាស់វែងម្តងសម្រាប់ឯកសារទាំងមូល រួចបំពេញលទ្ធផលចូល `LexConfig::lang`។

អក្សរ non-Latin គិតតាម Unicode block ដែលអក្សរនៅក្នុង យកដែលច្រើនជាង។ បើ kana ភាគរយគ្រប់គ្រាន់ អក្សរចិនក្នុងកំណត់ដដែលគិតជាភាសាជប៉ុន។

អក្សរ Latin ប្រើ diacritic ពិសេសភាសា និង functional word ដាច់ដោយឡែកក្នុង Snowball stopword table នៃភាសានីមួយៗ ដើម្បី scoring។

បើមិនមានអក្សរដែលគាំទ្រក្នុងអត្ថបទ ត្រឡប់មក `LangHint::Other`៖ បើអក្សរ Latin មិនអាចបែងចែក ត្រឡប់មក `LangHint::En`។
