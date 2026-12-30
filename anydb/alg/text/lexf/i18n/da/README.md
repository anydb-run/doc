# lexf

I fulltext-søgning forventer en bruger, der søger efter `cut`, at ramme `cutting`, en der søger efter `数据库`, at ramme `數據庫`, og en der søger efter `1000.5`, at ramme `1,000.50`.

`lexf` udvider hvert tokeniserede ord til flere søgeformer: først den normaliserede lemmat, derefter stamme og varianter.

Indeksning og forespørgsler bruger samme sæt regler til udvidelse, så begge ender er naturligt aligned, og resultater kan hentes tværs igennem bøjning, traditionelle/enkle kinesiske tegn og skrivelige formater.

Alle regler er baseret på algoritmer og indbyggede kodetabeller; der indlæses ingen ordbøger eller modeller, ingen eksterne afhængigheder, ingen `unsafe`.

Designmæssigt er det beregnet til at bruges sammen med tokeniseringsresultaterne fra [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md)'s `CutMode::Search`, og outputtet kan skrives direkte til et fuldtekstindeks, der er kompatibelt med PostgreSQL.

## Brug

```rust
//! Udvid et søgeord til normaliserede former og stammer

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeks-siden: hvert ord får lemmat samt stammer og varianter
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("databasen", cfg), ["databasen", "databasen"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Forespørgselssiden: prefix-forespørgsler og eksakte fraser udtrækker ikke stammer
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Sammen med mcut: detekter sproget én gang for hele teksten, alle ord genbruger samme buffergruppe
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

## Udvidelseregler

Alle ord gennemgår først en generel normalisering: konvertering til små bogstaver, fuldbrede tegn til halvbrede, decimaltal i forskellige skriftsystemer til ASCII-tal, samlet håndtering af kringlede citationstegn, diverse bindestreger og mellemrum, samt fjernelse af kombinerende diacritiske tegn.

Herefter fordeler behandlingen sig efter skriftsystemet, der optræder i ordet:

| Skrift | Normalisering | Stamme |
|---|---|---|
| Latinske bogstaver | Fjern diacritiske tegn (`café` → `cafe`); tyske dobbeltbogstaver (`häuser` → `haeuser`); fusion af to-dels bindestreg-ord (`e-mail` → `email`) | Engelsk bruger Snowball Porter2 med lemmatisering (`studies` → `study`); tysk, fransk, spansk, portugisisk, italiensk, hollandsk, svensk og tyrkisk bruger forenklede Snowball-regler |
| Kinesiske tegn | Traditionel til forenklet (OpenCC-kodetabel) | Ingen |
| Japanske kana | Halvbred katakana til fuldbred, katakana til hiragana | Fjern høflige og bøjningsendelser (`masu`, `mashita` osv.) |
| Koreansk | Ingen | Fjern partikler og endelser (`를`, `에서` osv.) |
| Kirillisk alfabet | `ё` → `е` | Snowball russisk |
| Arabisk alfabet | Fjern vokalemærker, samlet håndtering af alef, taa marbuta-variationer | Light10 fjernelse af prefix og suffix |
| Græsk alfabet | Fjern accenter, `ς` → `σ` | Almindelige bøjningssuffix |

Renes tal og alfabetisk-tallige blandede ord behandles separat:

- Renes tal: Fjern tusindtalskommaer (kun når alle grupper efter komma er tre cifre, `3,14` påvirkes ikke), fjern endende nulle i decimaller.
- Alfabetisk-tallige blandede (`gpt-4o`, `v1.2.0`): kun normalisering, udtrækker ingen stammer.

Hyphenerede latinske ord udtrækker ingen stammer.

## Grænseflade

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Udvid et ord; opkald `emit` én gang for hver form, der opnås.

Output-rækkefølgen er fast: normaliseret lemmat først, derefter normaliserede varianter, til sidst stammer.

Output er dedupliceret, tomme former outputtes ikke, maksimalt `cfg.max_form` former outputtes.

Ledende og trailende hvidrum ignoreres; hvidrum-kun-ord outputter ingen former.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Bekvem version af `expand_each`, resultaterne samles som `Vec<String>`.

Hvert opkald opretter en ny buffer; brug `expand_each` til batch-behandling.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: sprog-antydning, standard `LangHint::Auto`. Kinesiske tegn, kana, koreansk osv. bestemmes af skriftsystemet selv; feltet påvirker primært, hvilken sprogstammeregel der anvendes for latinske ord.
- `max_form`: maksimale antal former outputtet pr. ord, standard `DEFAULT_MAX_FORM` (6). Ingen output ved 0.
- `mode`: udvidelsesdybde, standard `Mode::NormAndStem`.

Når `lang` er `Auto`, bestemmes sproget for latinske ord ord for ord baseret på deres diacritiske tegn; uden diacritiske tegn behandles de som engelsk.

Når `lang` er angivet som kinesisk, japansk eller andre ikke-latinske sprog, behandles latinske ord deri som engelsk.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: kun normalisering. Bruges til prefix-forespørgsler (f.eks. `'cutin':*`) og eksakte fraser, for at undgå at stammer ændrer prefix.
- `NormAndStem`: normalisering plus stamning, bruges til indeksning og almindelige forespørgsler.

### Scratch

```rust
pub struct Scratch
```

Genanvendelig arbejdsbuffer.

Indgiv den samme `Scratch` gentagne gange i en loop; ingen heap-allokering ved behandling af hvert ord.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Sprog-antydning.

`LangHint::from_code` accepterer ISO-koder eller PostgreSQL fulltext-søgekonfigurationsnavne, uanset bogstavsstørrelse, f.eks. `"de"`, `"German"`; returnerer `None` ved ubekendte.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detekter det dominerende sprog i en tekst; egnet til at detektere én gang pr. hele dokument, hvorefter resultatet udfyldes i `LexConfig::lang`.

Ikke-latinske skriftsystemer tælles baseret på den Unicode-blok, tegnet tilhører; den hyppigste vinder. Når andelen af kana er tilstrækkelig, tæller kinesiske tegn i samme passage som japansk.

Latinske skriftsystemer scores ved hjælp af sprog-specifikke diacritiske tegn og funktionord, der er unikke for hvert sprog i Snowballs stoplistes.

Returnerer `LangHint::Other`, når ingen bogstaver fra understøttede skriftsystemer er til stede; returnerer `LangHint::En`, når latinsk ikke kan differentieres.
