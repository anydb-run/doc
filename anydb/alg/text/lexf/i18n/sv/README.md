# lexf

I fulltextsökning förväntar sig användaren som söker `cut` att träffa `cutting`, som söker `数据库` att träffa `數據庫` och som söker `1000.5` att träffa `1,000.50`.

`lexf` expanderar varje ord efter delning till ett antal sökformer: först den normaliserade grundformen, sedan stam och varianter.

Indexering och sökning använder samma

Alla regler baseras på algoritm och inbyggda kodtabeller – inga ordförråd eller modeller laddas, inga externa beroenden, inget `unsafe`.

Designad för att samarbeta med [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md)-s `CutMode::Search`-tokeniseringsresultat, med utdata som kan skrivas direkt till ett PostgreSQL-kompatibelt fulltextindex.

## Användning

```rust
//! Expanderar sökord till normaliserade former och stam

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indexsida: varje ord ger grundform samt stam och varianter
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("databas", cfg), ["databas", "databas"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Söksida: prefixesökning och exakta fraser extraherar inte stam
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Med mcut: detektera språket för hela textstycket en gång, alla ord återanvänder samma buffertgrupp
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

Utdata:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Expansionsregler

Alla ord normaliseras först generellt: versaler till gemener, breda tecken till smala, decimala siffror i olika skriftsystem till ASCII-siffror, svängda citationstecken, olika bindesteckenssorter och blanksteg standardiseras, kombinerande diakritiska tecken tas bort.

Därefter sköts ord baserat på vilket skriftsystem som förekommer:

| Skrift | Normalisering | Stam |
|---|---|---|
| Latinska bokstäver | Diakritiska tecken tas bort (`café` → `cafe`); tyska dubbla bokstäver (`häuser` → `haeuser`); bindesteckensord med två delar slås ihop (`e-mail` → `email`) | Engelska: Snowball Porter2 med lemmatisering (`studies` → `study`); tyska, franska, spanska, portugisiska, italienska, nederländska, svenska och turkiska: förenklade Snowball-regler |
| Kinesiska tecken | Traditionella till förenklade (OpenCC-kodtabell) | Inga |
| Japanska kana | Smalt katagana till brett, katagana till hiragana | Hövliga och konjugationsändelser tas bort (`ます`, `ました` m.fl.) |
| Koreanska | Inga | Partiklar och ordsändelser tas bort (`를`, `에서` m.fl.) |
| Kyrilliska bokstäver | `ё` → `е` | Snowball ryska |
| Arabiska bokstäver | Vokaltecken tas bort, varianter som alef och taa marbuta standardiseras | Light10: prefix och suffix tas bort |
| Grekiska bokstäver | Akcenttecken tas bort, `ς` → `σ` | Vanliga böjningsändelser |

Siffror och alfanumeriska ord sköts separat:

- Rensiffror: tusentalskomma tas bort (bara när siffrorna efter kommat kommer i grupper på exakt tre, `3,14` påverkas inte), nollor i ändläge av decimaldelen tas bort.
- Alfanumeriska (`gpt-4o`, `v1.2.0`): endast normalisering, ingen stamextraktion.

Latinska ord med bindestreck extraherar inte stam.

## Gränssnitt

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Expanderar ett ord; varje form anropar `emit` en gång.

Utdataordningen är fast: normaliserad grundform först, sedan normaliserade varianter, slutligen stam.

Utdata är avdubblerade, tomma former outputas inte, högst `cfg.max_form` stycken outputas.

Ledande och avslutande blanksteg ignoreras; ett rent blankstegsord ger inga former.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Komfortversion av `expand_each`, resultat samlas i `Vec<String>`.

Varje anrop skapar en ny buffert – använd `expand_each` för batchbehandling.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: språkindikering, standard `LangHint::Auto`. Kinesiska tecken, kana, koreanska m. avgör behandlingen utifrån skriftsystemet självt; fältet påverkar i huvudsak vilka stamregler som tillämpas på latinska ord.
- `max_form`: maximalt antal former per ord, standard `DEFAULT_MAX_FORM` (6). Vid 0 outputas inget.
- `mode`: expanderingsdjup, standard `Mode::NormAndStem`.

När `lang` är `Auto` bestäms språket för latinska ord ord för ord utifrån egna diakritiska tecken; utan diakritiska tecken behandlas de som engelska.

När `lang` anger ett icke-latinskt språk som kinesiska, japanska m.fl., behandlas latinska ord i texten som engelska.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: endast normalisering. Används för prefixesökning (t.ex. `'cutin':*`) och exakta fraser, för att undvika att stam ändrar prefixet.
- `NormAndStem`: normalisering plus stam, används för indexering och vanliga sökningar.

### Scratch

```rust
pub struct Scratch
```

Återanvändbar arbetsbuffert.

Överför samma `Scratch` upprepade gånger i en loop – ingen heap-allocering per ord.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Språkindikering.

`LangHint::from_code` accepterar ISO-koder eller PostgreSQL fulltextsökningars konfiguration, skiljer inte mellan stor- och gemener, t.ex. `"de"`, `"German"`; returnerar `None` om okänd.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detekterar huvudspråket i ett textstycke – lämpat för att detektera en gång per dokument och sedan fylla i resultatet i `LexConfig::lang`.

Icke-latinska skriftsystem räknas per Unicode-block; det med flest tecken vinner. Om andelen kana är tillräcklig räknas kinesiska tecken i samma stycke som japanska.

Latinska skriftsystem poängsätts med språkspecifika diakritiska tecken och funktionella ord unika för respektive språk i Snowballs stopordlistor.

Returnerar `LangHint::Other` om inga tecken från stödda skriftsystem förekommer; `LangHint::En` om latinska skriftsystem inte kan skiljas åt.
