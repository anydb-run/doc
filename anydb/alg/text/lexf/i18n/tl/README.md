# lexf

Sa full-text search, kapag naghahanap ng user ng `cut`, inaasahan na matugma sa `cutting`; kapag naghahanap ng `数据库`, inaasahan na matugma sa `數據庫`; kapag naghahanap ng `1000.5`, inaasahan na matugma sa `1,000.50`.

Ang `lexf` ay nagpapalawak ng bawat salita pagkatapos ng tokenization sa ilang search form: ang normalized base form muna, pagkatapos ang stem at variants.

Ang pagbuo ng index at ang query ay gamit ang iisang set ng expansion rules, kaya natural na nagkakasama ang dalawang dulo, at ma-recall kahit sa iba't ibang inflection, traditional at simplified, at iba't ibang writing format.

Lahat ng rules ay base sa algorithm at built-in code table, walang naka-load na dictionary o model, walang external dependency, at walang `unsafe`.

Sa disenyo, ginagamit ito kasama ng mga resulta ng paghahati ng salita mula sa `CutMode::Search` ng [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), at ang output ay maaaring direktang isulat sa isang full-text index na tugma sa PostgreSQL.

## Paggamitan

```rust
//! Ipinapalawak ang search term sa mga normalized form at stem

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Index side: ibinibigay ang base form, stem, at variants ng bawat salita
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("database", cfg), ["database", "database"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Query side: hindi nag-e-extract ng stem ang prefix query at exact phrase
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Kasama ang mcut: i-detect ang wika ng buong teksto nang isang beses, at lahat ng salita ay magbabahagi ng iisang set ng buffer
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

## Mga Patakaran ng Pagpapalawak

Lahat ng salita ay unang i-normalize: pili sa lowercase, full-width characters sa half-width, decimal digits ng bawat sistema ng sulat sa ASCII digits, curly quotes, iba't ibang uri ng hyphen at space ay pinagsama, at tinatanggal ang combining diacritical marks.

Pagkatapos, hinahati ang pagproseso base sa sulat na nasa loob ng salita:

| Sulat | Normalisasyon | Stem |
|---|---|---|
| Lathin | Tanggalin ang diacritical marks (`café` → `cafe`); German double-letter (`häuser` → `haeuser`); pag-ambag ng dalawang-hyphenated word (`e-mail` → `email`) | Ingles: Snowball Porter2 na may lemmatization (`studies` → `study`); Aleman, Pranses, Kastila, Portuguese, Italyano, Olandes, Suwediko, Turkiko: simpleng Snowball rules |
| Tsino | Traditional sa Simplified (OpenCC code table) | Wala |
| Kana | Half-width katakana sa full-width, katakana sa hiragana | Tanggalin ang polite form at conjugation endings (`ます`, `ました`, atbp.) |
| Korean | Wala | Tanggalin ang particles at word endings (`를`, `에서`, atbp.) |
| Cyrillic | `ё` → `е` | Snowball Russian |
| Arabic | Tanggalin ang vowel marks, i-unify ang mga variants ng alef, taa marbuta, atbp. | Light10 prefix/suffix stripping |
| Greek | Tanggalin ang stress marks, `ς` → `σ` | Karaniwang inflectional suffixes |

Ang mga salitang numero at alphanumeric ay hiwalay na pagproseso:

- Number lang: tanggalin ang comma sa libe (lalo na kung ang mga digit sa likod ng bawat comma ay tatlo, `3,14` ay hindi aapektuhan), tanggalin ang zero sa dulo ng decimal.
- Alphanumeric (`gpt-4o`, `v1.2.0`): normalisasyon lang, walang stem extraction.

Ang mga salitang Lathin na may hyphen ay walang stem extraction.

## Interface

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Sa pagpapalawak ng isang salita, bawat form ay tinatawag ang `emit` sa isang beses.

Ang utos ng output ay nakaka-fix: ang normalized base form muna, pagkatapos ang normalized variants, at huli ang stem.

Ang output ay deduped, ang empty form ay hindi output, at sa pinakamataas ay `cfg.max_form` na lang.

Ang leading at trailing whitespace ay pinapaabangan, ang blanko salita ay walang form na output.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Convenience version ng `expand_each`, ang mga resulta ay kinolekta sa `Vec<String>`.

Bawat pagtaawag ay nagtataguyod ng bagong buffer; para sa batch processing, gumamit ng `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: language hint, default ay `LangHint::Auto`. Ang Tsino, Kana, Korean, atbp. ay tinutuntunin ng sulat mismo ang paraan ng pagproseso; ang field na ito ay pangunahing nakaka-apekto sa kung anong wika ng stem rule ang gagamitin sa mga salitang Lathin.
- `max_form`: pinakamataas na bilang ng forms na output per salita, default ay `DEFAULT_MAX_FORM` (6). Kapag 0, walang output.
- `mode`: antas ng expansion, default ay `Mode::NormAndStem`.

Kapag `Auto` ang `lang`, ang mga salitang Lathin ay tinutukoy ang wika base sa mga diacritical marks nito bawat salita; kung walang diacritical marks, pinoproseso bilang Ingles.

Kapag tinukoy ang `lang` bilang Tsino, Japanese, atbp. (non-Latin languages), ang mga salitang Lathin sa loob nito ay pinoproseso bilang Ingles.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: normalisasyon lang. Ginagamit sa prefix query (hal. `'cutin':*`) at exact phrase, upang maiwasan na palawigin ng stem ang prefix.
- `NormAndStem`: normalisasyon kasama ang stem, ginagamit sa pagbuo ng index at karaniwang query.

### Scratch

```rust
pub struct Scratch
```

Reusable na working buffer.

Sa loop, i-repass ang parehong `Scratch`, at bawat pagproseso ng salita ay hindi na nag-a-allocate ng heap memory.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Language hint.

Ang `LangHint::from_code` ay tumatanggap ng ISO code o PostgreSQL full-text search config name, hindi case-sensitive, hal. `"de"`, `"German"`; kung hindi matukoy, bumabalik ng `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Tinutukoy ang pangunahing wika ng isang teksto, angkop na i-detect nang isang beses ang buong dokumento, at ilagay ang resulta sa `LexConfig::lang`.

Ang non-Latin scripts ay binibilang base sa Unicode block ng character, pinili ang pinakamarami. Kung sapat na ang percent ng kana, ang mga Tsino sa parehong section ay isinasama sa Japanese.

Ang Latin script ay sinusukat gamit ang diacritical marks na natatag sa bawat wika at ang mga functional words na exclusive sa bawat wika sa Snowball stopword list.

Kung walang letters mula sa supported scripts, bumabalik ng `LangHint::Other`; kung hindi matukoy ang Latin, bumabalik ng `LangHint::En`.
