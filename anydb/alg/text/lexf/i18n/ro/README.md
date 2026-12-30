# lexf

În căutarea integrală pe text, utilizatorul caută `cut` și așteaptă să găsească `cutting`, caută `数据库` și așteaptă să găsească `數據庫`, caută `1000.5` și așteaptă să găsească `1,000.50`.

`lexf` expandează fiecare cuvânt segmentat în mai multe forme de căutare: mai întâi forma normalizată originală, apoi rădăcina și variantele.

Indexarea și interogarea folosesc același set de reguli de expansiune, aliniindu-se natural pe ambele capete, permițând recuperarea indiferent de flexiune, scriere tradițională/simplificată sau format de scriere.

Regulile sunt bazate exclusiv pe algoritmi și tabele de coduri încorporate, nu se încarcă dicționare sau modele, fără dependențe externe, nu conține `unsafe`.

Proiectat pentru a fi utilizat împreună cu rezultatele segmentării textului din `CutMode::Search` al [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), iar ieșirea poate fi scrisă direct într-un index de căutare text complet compatibil cu PostgreSQL.

## Utilizare

```rust
//! Expandează termenul de căutare în forme normalizate și rădăcini

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Parte de indexare: fiecare cuvânt oferă forma originală, rădăcina și variantele
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("bază de date", cfg), ["bază de date", "bază de date"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Parte de interogare: căutările pe prefix și frazele exacte nu extrag rădăcini
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Împreună cu mcut: detecția limbii pe tot textul, toate cuvintele reutilizează același set de tamponi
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

Ieșire:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Reguli de expansiune

Toate cuvintele parcurg mai întâi o normalizare generală: minuscule, caractere fullwidth în halfwidth, cifre zecimale în ASCII, ghilimele curbate, diverse cratime și spații unificate, eliminarea semnelor diacritice combinate.

Următoarea procesare se face în funcție de scrierea prezentă în cuvânt:

| Scriere | Normalizare | Rădăcină |
|---|---|---|
| Littere latine | Eliminarea diacriticelor (`café` → `cafe`); litere duble germane (`häuser` → `haeuser`); unirea cuvintelor cu cratime în două părți (`e-mail` → `email`) | Pentru engleză se folosește Snowball Porter2 cu reduceri de cuvinte (`studies` → `study`); pentru germană, franceză, spaniolă, portugheză, italiană, neerlandeză, suedeză și turcă se folosesc reguli Snowball simplificate |
| Caractere chineze | Tradicional în simplificat (tabele OpenCC) | Nu |
| Kana japoneze | Katakana halfwidth în fullwidth, katakana în hiragana | Eliminarea sfârșitelor de politețe și flexiune (`ます`, `ました` etc.) |
| Coreeană | Nu | Eliminarea particulelor și sfârșitelor de cuvânt (`를`, `에서` etc.) |
| Littere chirilice | `ё` → `е` | Snowball pentru rusă |
| Littere arabe | Eliminarea semnelor vocalice, unificarea variantelor alef, taa marbuta etc. | Eliminare Light10 prefixe/sufixe |
| Littere grecești | Eliminarea accentelor, `ς` → `σ` | Sufixele flexionale comune |

Cuvintele mixte numerice și alfanumerice se tratează separat:

- Numere pure: eliminarea virgulelor de mii (doar dacă după virgulă grupurile sunt de câte trei cifre, `3,14` rămâne neschimbat), eliminarea zerourilor de la coada zecimală.
- Mixt alfanumeric (`gpt-4o`, `v1.2.0`): doar normalizare, fără extragere de rădăcini.

Cuvintele latine cu cratime nu se extrag rădăcini.

## Interfață

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Se expandează un cuvânt, pentru fiecare formă obținută se apelează o dată `emit`.

Ordinea de ieșire este fixă: forma normalizată originală mai întâi, apoi variantele normalizate, la final rădăcinile.

Ieșirea este deduplicată, formele goale nu se afișează, cel mult `cfg.max_form` forme.

Spațiile de la început și sfârșit sunt ignorate, un cuvânt compus doar din spații nu produce nicio formă.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versiunea comodă a `expand_each`, rezultatele sunt colectate într-un `Vec<String>`.

Fiecare apel creează un tampon nou; pentru procesare în lot folosiți `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: indicator de limbă, implicit `LangHint::Auto`. Caracterele chineze, kana, coreene etc. determină modul de procesare prin scrierea lor, acest câmp influențează în principal ce reguli de rădăcini se aleg pentru cuvintele latine.
- `max_form`: numărul maxim de forme ieșite per cuvânt, implicit `DEFAULT_MAX_FORM` (6). La 0 nu se produce ieșire.
- `mode`: adâncimea de expansiune, implicit `Mode::NormAndStem`.

Când `lang` este `Auto`, cuvintele latine sunt identificate prin diacriticele lor, cuvânt cu cuvânt; fără diacritice se tratează ca engleză.

Când `lang` este specificat ca chineză, japoneză sau altă limbă ne-latină, cuvintele latine din ele se tratează ca engleză.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: doar normalizare. Folosit pentru interogări pe prefix (ex. `'cutin':*`) și fraze exacte, pentru a evita ca rădăcina să modifice prefixul.
- `NormAndStem`: normalizare plus rădăcini, pentru indexare și interogări obișnuite.

### Scratch

```rust
pub struct Scratch
```

Tampon de lucru reutilizabil.

Trimitând repetat același `Scratch` într-un ciclu, nu se alocă memorie pe heap la procesarea fiecărui cuvânt.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Indicator de limbă.

`LangHint::from_code` acceptă coduri ISO sau nume de configurație de căutare integrală PostgreSQL, fără distincție de majusculă/minusculă, ex. `"de"`, `"German"`; dacă nu poate fi recunoscut, returnează `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detectează limba dominantă a unui text, potrivit pentru o singură detecție pe documentul întreg, apoi rezultatul se introduce în `LexConfig::lang`.

Scrierile ne-latine sunt numărate pe blocurile Unicode corespunzătoare, se alege cel mai frecvent. Când proporția de kana este suficientă, caracterile chineze din aceeași secțiune sunt atribuite japonezei.

Scrierea latină punctează combinând diacriticele specifice limbii și cuvintele funcționale exclusive din listele de stopcuvinte Snowball.

Când nu conține litere din scrierile susținute, returnează `LangHint::Other`; când scrierea latină nu poate fi diferențiată, returnează `LangHint::En`.
