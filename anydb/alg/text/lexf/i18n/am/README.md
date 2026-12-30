# lexf

በሙሉ ጽሁፍ ፍለጋ፣ ተጠቃሚ `cut` ሲፈልግ `cutting` ይገኛል፣ `数据库` ሲፈልግ `数据庫` ይገኛል፣ `1000.5` ሲፈልግ `1,000.50` ይገኛል።

`lexf` የተከፋፈሉትን እያንዳንዱን ቃል ወደ ማጣሪያ መልኮች ያስገጥማል፦ መጀመሪያ የተተከለ መነሻ ምልክት ይሰጣል፣ ከዚያም መረዳ እና ምልክቶች ይሰጣል።

መጠሣሠግ እና ፍለጋ በአንድ ዓይነት ህግ ስር ይስጥናል፣ በሁለቱ ጫፎች በተፈጥሮ ይጣጣማሉ፣ በማይፈጽረ፣ በትርፊ/ቀላል አጥቢ፣ በጽሕፈት አቀማመጥ መካከል ሁሉ ይገኛሉ።

ሁሉም ህግዎች በአልጎሪዝም እና በውስጣዊ ኮድ ሰንጠረዝ ላይ ያተመሰላሉ ናቸው፣ መጻሕፍ ወይም ሞዴል አይጫኑም፣ ኅሮ ውሳኔ የለም፣ `unsafe` አልተካተተም።

በዲዛይን ረገድ ከ [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) የ `CutMode::Search` የቃላት ማካፈያ ውጤት ጋር ለመጠቀም የተዘጋጀ ሲሆን፣ ውጤቱ በቀጥታ ከ PostgreSQL ጋር የሚስማማ ሙሉ-ጽሑፍ ኢንዴክስ ውስጥ ሊጻፍ ይችላል።

## መጠቀም

```rust
//! የፍለጋ ቃል ወደ የተተከለ ምልክት እና መረዳ ያስገጥማል

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // መጠሣሠግ፦ እያንዳንዱ ቃል መነሻ ምልክት እና መረዳ፣ ምልክቶች ይሰጣል
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("የመረብብ ቁምፊ", cfg), ["የመረብብ ቁምፊ", "የመረብብ ቁምፊ"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // ፍለጋ፦ የጀምሯት ፍለጋ እና ትክክለኛ ርግጥ መረዳ አይወስድም
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // ከ mcut ጋር፦ ሙሉውን ጽሁፍ ለአንድ ጊዜ ቋንቋ ይለይ፣ ሁሉም ቃላት አንድ የታገብያ ወረፍ ይጠቀሙ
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

ውጤት፦

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## የማስገጥሚያ ህግዎች

ሁሉም ቃላት በመጀመሪያ አጠቃላይ ዘርፊፊ ይሰራሉ፦ ወደ ትንሽ ይቀየራሉ፣ ሙሉ-ስፋት ጽሁፎች ወደ ጥብቅ-ስፋት ይቀየራሉ፣ በእያንዳንዱ ጽሁፍ ውስጥ ያሉ አሥር ግዙፍ ቁጥሮች ወደ ASCII ቁጥሮች ይቀየራሉ፣ የተጫኑ ተጫኝዎች፣ ዓይነታዊ ሜዶች እና ባዶ ቦታ ይስተካከላሉ፣ ጥገኝ ተጫኝዎች ይታገላሉ።

ከዚያም በቃሉ ውስጥ ያለ ጽሁፍ መሠረት በተለያዩ መንገዶች ይሠራል፦

| ጽሁፍ | ዘርፊፊ | መረዳ |
|---|---|---|
| ላቲን ፊደሎች | ተጫኝዎችን ማስወገድ (`café` → `cafe`)፤ ጀርመንኛ ሁለት-ፊደል (`häuser` → `haeuser`)፤ በሁለት ሜድ የተከፋፈሉ ቃላት መጨመር (`e-mail` → `email`) | እንግሊዝኛ Snowball Porter2 ሲጨምር ቃል ምልክት መመለስ (`studies` → `study`)፤ ጀርመን፣ ፈረንሳይ፣ ስፓኒሽ፣ ፖርቱግዚስ፣ ኢታልያን፣ ሆላንዳዊ፣ ስዊድ፣ ቱርክ ቋንቋዎች ቀላል Snowball ህግዎች ይጠቀማሉ |
| ጣዕላዊ ልጥፎች | ትርፊ ወደ ቀላል መቀየር (OpenCC ኮድ ሰንጠረዝ) | የለም |
| ጃፓንኛ ካታካና | ጥብቅ-ስፋት ካታካና ወደ ሙሉ-ስፋት፣ ካታካና ወደ ሄጋኖና መቀየር | የሚያከብር እና የተጠቀመ ቃል መጨረሻ ማስወገድ (`ます`፣ `ました` ወዘተ) |
| ኮርያን | የለም | የመረጃ ማገልገሊያ እና ቃል መጨረሻ ማስወገድ (`를`፣ `에서` ወዘተ) |
| ሲሪያዊ ፊደሎች | `ё` → `е` | Snowball ራሻ |
| አራቢኛ ፊደሎች | ተነጋጅ ምልክቶችን ማስወገድ፣ alef፣ taa marbuta ወዘተ ምልክቶችን መስተካከል | Light10 ጅምር እና መጨረሻ ማስወገድ |
| ግሪክ ፊደሎች | ጥገኝን ማስወገድ፣ `ς` → `σ` | በተለመደ የማይፈጽር መጨረሻ |

ቁጥሮች እና ፊደል-ቁጥር ቅጠር ቃላት በግልጽ ይሠራሉ፦

- ንጹህ ቁጥር፦ የሺህ ሜዳን ማስወገድ (በሜዳው ከኋላ ሁሉም ቁጥሮች በሦስት ወደፈጸፈ ከሆነ ብቻ፣ `3,14` አይቀየርም)፣ ከኛው መጨረሻ ላይ ያለውን 0 ማስወገድ።
- ፊደል-ቁጥር ቅጠር (`gpt-4o`፣ `v1.2.0`)፦ ዘርፊፊ ብቻ ይሠራል፣ መረዳ አይወስድም።

በሜድ የተከፋፈሉ ላቲን ቃላት መረዳ አይወስዱም።

## ኢንተርፌስ

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

አንድን ቃል ለማስገጥሚያ፣ ማንኛውንም ምልክት ሲያገኝ `emit` ለአንድ ጊዜ ይጠላል።

የውጤት ቅደም ተከታዊ ቀላል ነው፦ የተተከለ መነሻ ምልክት በመጀመሪያ፣ ከዚያም የተተከሉ ምልክቶች፣ መጨረሻ መረዳ።

ውጤቱ ሙሉ ቅጥር ነው፣ ባዶ ምልክቶች አይወጣም፣ ከ `cfg.max_form` ያልበለጠ ይወጣል።

በጅምር እና በመጨረሻ ያሉ ባዶ ቦታዎች ይረሱ፣ ባዶ ቃላት ምንም ምልክት አይወጡም።

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

የ `expand_each` ቀላል ወገን፣ ውጤቱ በ `Vec<String>` ይከታተላል።

እያንዳንዱ ጥያቄ አዲስ የታገብያ ወረፍ ይፍጠራል፣ በብዛት ሲሠራ `expand_each` ይጠቀሙ።

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`፦ የቋንቋ ማሳያ፣ በነጻነት `LangHint::Auto`። ጣዕላዊ ልጥፎች፣ ካታካና፣ ኮርያን ወዘተ በጽሁፉ ንጽሕፈት የሚወስን ነው፤ ይህ መስክ በላቲን ቃላት ለማንኛው ቋንቋ መረዳ ህግ ይጠቀማሉ ይረዳል።
- `max_form`፦ እያንዳንዱ ቃል ከፍተኛው ውጤት ምልክት ቁጥር፣ በነጻነት `DEFAULT_MAX_FORM` (6)። 0 ሲሆን አይወጣም።
- `mode`፦ የማስገጥሚያ ደረጃ፣ በነጻነት `Mode::NormAndStem`።

`lang` ሲሆን `Auto`፣ ላቲን ቃላት በራሳቸው ተጫኝ ምልክቶች ቃል በቃል ቋንቋ ይለያሉ፣ ተጫኝ ምልክቶች ስላሉ እንግሊዝኛ ይሠራል።

`lang` ወደ ቹኛ፣ ጃፓንኛ ወዘተ ያልሆነ ላቲን ቋንቋ ሲመረጥ፣ ውስጣቸው ያሉ ላቲን ቃላት እንግሊዝኛ ይሠራሉ።

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`፦ ዘርፊፊ ብቻ ይሠራል። ለጀምሯት ፍለጋ (ለምሳሌ `'cutin':*`) እና ለትክክለኛ ርግጥ ይጠቀማሉ፣ ለመረዳ ከጀምሯት መቀየር ለመከላከል።
- `NormAndStem`፦ ዘርፊፊ በመረዳ ሲጨምር፣ ለመጠሣሠግ እና ለተለመደ ፍለጋ ይጠቀማሉ።

### Scratch

```rust
pub struct Scratch
```

ለመጠቀም ዝግጁ የሚሆን የስራ ታገብያ።

በሉፕ ውስጥ ተጣᣫ፣ አንዱን `Scratch` እንደገና ሲያስገባ፣ እያንዳንዱን ቃል ሲሠራ ቀሳ ማኖር አይመደብም።

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

የቋንቋ ማሳያ።

`LangHint::from_code` ISO ኮድ ወይም PostgreSQL ሙሉ ጽሁፍ ፍለጋ አቀማመጥ ስም ይቀበላል፣ ትንሽ/ትልቅ አይለይም፣ ለምሳሌ `"de"`፣ `"German"`፤ ሲመለከት ከቻለ `None` ይመልሳል።

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

የአንድ ጽሁፍ ዋና ቋንቋ ለመለየት፣ ሙሉውን ሰነድ ለአንድ ጊዜ ለመለየት ከፍተኛ ነው፣ ውጤቱን ወደ `LexConfig::lang` ይገባል።

ያልሆነ ላቲን ጽሁፎች በሐሪፍ የሚመሰከትበት Unicode አካባቢ ይቆጠራሉ፣ ከፍተኛው ይመረጣል። ካታካና ዝፍያ በቂ ከሆነ፣ በተጨምሮ ላትፍስ ልጥፎች ወደ ጃፓንኛ ይቆጠራሉ።

ላቲን ጽሁፎች በቋንቋ ወገን ተጫኝ ምልክቶች እና በSnowball የታቀዱ ቃላት ሰንጠረዝ ውስጥ ለእያንዳንዱ ቋንቋ ያሉ የተገደዱ ቃላት ይገመታሉ።

የሚደግፉ ጽሁፎች ፊደሎች ሲሉኝ `LangHint::Other` ይመልሳል፤ ላቲን ጽሁፍ ሲለይ ቆታህ `LangHint::En` ይመልሳል።
