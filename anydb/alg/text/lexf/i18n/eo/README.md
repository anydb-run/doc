# lexf

En la plenteksta serĉo, uzanto serĉanta `cut` esperas trafi `cutting`, serĉanta `数据库` esperas trafi `數據庫`, serĉanta `1000.5` esperas trafi `1,000.50`.

`lexf` disvolvas ĉiun post-malpartigitan vorton en plurajn serĉajn formojn: unue la normalizita origina formo, poste la radikoj kaj varioj.

Indeksendigo kaj interiro uzas la saman regulo-aron por disvolvi; ambaŭ finoj nature kongruas, kaj travivante flekcion, tradician/simpligitan skribmanieron, kaj skribformaton eblas memori.

Ĉiuj regoj baziĝas sur algoritmaj kaj enmetitaj kodotabloj; vortaro aŭ modelo ne ŝargas, eksteraj dependecoj mankas, kaj `unsafe` ne enhavatas.

Laŭ la dezajno, ĝi estas uzata kune kun la vortoseparaj rezultoj de `CutMode::Search` de [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), kaj la eligo povas esti rekte skribata en plen-tekstan indekson kongruan kun PostgreSQL.

## Uzado

```rust
//! Disvolvi la serĉvorton en normalizitan formon kaj radikon

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeksa flanko: ĉiu vorto donas la origina formon kaj la radikojn, variojn
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("dumbazo", cfg), ["dumbazo", "dumbazo"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Interira flanko: prefiksa interiro kaj precizaj frazoj ne ekstruas la radikojn
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Kun mcut: la tuta tekstpeco detektas la lingvon unufoje; ĉiuj vortoj reuzas la saman buferan grupon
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

Eliro:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Disvolvregoj

Ĉiuj vortoj unue subas ĝeneralan normaligon: minuscigo, plurlargecaj signoj al duonlargecaj, dekumaj ciferoj en diversaj skriboj al ASCII-ciferoj, unuigo de kurbitaj citiloj, diversaj ligsignoj kaj spacoj, forigo de kunmetitaj diakritaj signoj.

Poste la traktado dividiĝas laŭ la skribo aperanta en la vorto:

| Skribo | Normaligo | Radiko |
|---|---|---|
| Latina skribo | Forigo de diakritaj signoj (`café` → `cafe`); germanaj duoblaj literoj (`häuser` → `haeuser`); kunigo de duobaj ligsignaj vortoj (`e-mail` → `email`) | Angluza Snowball Porter2 kun radikigo (`studies` → `study`); germana, franca, hispana, portugala, itala, nederlanda, sveda, turka uzas simpligitajn Snowball-regojn |
| Ĉinaj hieroglifoj | Tradicia al simpligita (OpenCC-kodotablo) | Neniu |
| Japanaj kana | Duonlargecaj katakana al plurlargecaj, katakana al hiragana | Forigo de honoraj kaj fleksiaj vortfinaĵoj (`ます`, `ました`, k.c.) |
| Korea skribo | Neniu | Forigo de helpovortoj kaj vortfinaĵoj (`를`, `에서`, k.c.) |
| Cirila skribo | `ё` → `е` | Snowball-rusa |
| Araba skribo | Forigo de vokalsignoj, unuigo de varioj de alef, taa marbuta, k.c. | Light10-prefiksa kaj sufiksa forigo |
| Greka skribo | Forigo de diakritaj signoj, `ς` → `σ` | Komunaj fleksiaj sufiksoj |

Numeraj kaj alfanumeraj vortoj traktatas aparte:

- Pura nombro: forigo de miloj-komoj (nur kiam post la komo ĉiuj estas po tri ciferoj; `3,14` ne tuŝata), forigo de finaj nuloj post la decimala punkto.
- Alfanumeraj (`gpt-4o`, `v1.2.0`): nur normaligo, sen radikigo.

Latinliteraj vortoj kun ligsigno ne radikigas.

## Interfaco

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Por disvolvi vorton, ĉiufoje kiam formo estas akirita, `emit` alvokatas.

La elira ordo fiksa: normalizita origina formo unue, poste normalizitaj varioj, fine la radikoj.

La eliro jam estas deduplikigita; nulkaj formoj ne eliras, maksimume `cfg.max_form` formoj eliras.

Kapo- kaj fino-blankaj signoj ignoratas; blanka vorto ne eliras iun ajn formon.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Konvenca versio de `expand_each`; rezultoj kolektas kiel `Vec<String>`.

Ĉiu alvoko kreas novan buferon; por masumaj traktadoj uzu `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: lingva indiko, difaŭlte `LangHint::Auto`. Ĉinaj hieroglifoj, kana, korea, k.c. la traktadmanieron decidas mem la skribo; tiu kampo ĉefe influas kies lingvo radik-regojn elektas por latinliteraj vortoj.
- `max_form`: maksimuma nombro da formoj por vorto, difaŭlte `DEFAULT_MAX_FORM` (6). Se 0, nenio eliras.
- `mode`: disvolvprofundo, difaŭlte `Mode::NormAndStem`.

Kiam `lang` estas `Auto`, latinliteraj vortoj lingvon juĝas vorton post vorto laŭ siaj diakritaj signoj; sen signoj, traktas kiel anglan.

Kiam `lang` estas indikita kiel ĉina, japana, aŭ alia ne-latina lingvo, la internaj latinliteraj vortoj traktas kiel anglaj.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: nur normaligas. Por prefiksaj interiroj (ekz. `'cutin':*`) kaj precizaj frazoj, por eviti ke la radiko ŝanĝu la prefikson.
- `NormAndStem`: normaligo kaj radikigo, por indeksendigo kaj ĝeneralaj interiroj.

### Scratch

```rust
pub struct Scratch
```

Reuzebla labora bufero.

En buklo, ripete eniru la saman `Scratch`; ĉe ĉiu vorto ne plu alocateblas heap-memoro.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Lingva indiko.

`LangHint::from_code` akceptas ISO-kodon aŭ PostgreSQL-plenteksta-serĉan konfiguran nomon, sen distingo de grandeco/kromeco, ekz. `"de"`, `"German"`; ne rekonante, revenus `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detektas la ĉefan lingvon de tekstpeco; taŭgas por detekti unufoje tutan dokumenton, poste enigi la rezulton en `LexConfig::lang`.

Ne-latinliteraj skriboj nombras laŭ la Unicode-bloko al kiu la signoj apartenas, prenas la plej grandan. Kiam kana okas sufiĉan proporcion, ĉinaj hieroglifoj de la sama peco aldoniĝas al japana.

Latinliteraj skriboj pontas per lingvo-specifaj diakritaj signoj kaj unikaj funkcivortoj de la Snowball-neuzovortaĵaj tabeloj de ĉiu lingvo.

Sen literoj de subtenataj skriboj, revenas `LangHint::Other`; se latinliteraj skriboj ne distingeblas, revenas `LangHint::En`.
