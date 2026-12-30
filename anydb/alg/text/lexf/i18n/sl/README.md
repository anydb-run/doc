# lexf

V poln tekstovnem iskanju uporabnik išče `cut` in pričakuje zadetek `cutting`, išče `数据库` in pričakuje zadetek `數據庫`, išče `1000.5` in pričakuje zadetek `1,000.50`.

`lexf` vsako po ločenju besed nastalo besedo razširi v več iskalnih oblik: najprej normalizirano osnovno obliko, nato koren in variante.

Gradnja indeksa in poizvedba uporabljata isti nabor pravil za razširitve, s čimer se obe strani naravno uskladita – zadetki so mogoči prek fleksij, tradicionalne in poenostavljene kitajske pisave ter prek različnih zapisovalnih formatov.

Vsa pravila temeljijo na algoritmih in vgrajenih tabelah kod, brez nalaganja slovarjev ali modelov, brez zunanjih odvisnosti in brez `unsafe`.

V zasnovo je treba vključiti rezultate razdelitve na besede iz [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) z načinom `CutMode::Search`, izhod pa je mogoče neposredno zapisati v polnbesedno indeksno strukturo, združljivo s PostgreSQLom.

## Uporaba

```rust
//! Razširi iskalni niz v normalizirane oblike in koren

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Stran indeksa: za vsako besedo se navede osnovna oblika ter koren in variante
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("zalognik podatkov", cfg), ["zalognik podatkov", "zalognik podatkov"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Stran poizvedbe: predponne poizvedbe in natančni izrazi ne izločajo korenov
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Skupaj z mcut: jezik se zazna enkrat za celoten odlosek, vse besede ponovno uporabijo isti sklop vmesnih pomnilnikov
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

Izhod:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Pravila razširitve

Vse besede najprej preidejo splošno normalizacijo: pretvorba v male črke, znaki polne širine v znake polovične širine, decimalne številke vseh pisav v ASCII števke, unifikacija ukrivljenih narekovajev, različnih pike in presledkov, odstranitev kombiniranih diakritičnih znakov.

Nato se besede razdelijo glede na pisave, ki se pojavijo:

| Pisava | Normalizacija | Koren |
|---|---|---|
| Latinična pismena | Odstranitev diakritike (`café` → `cafe`); nemško dvojna črka (`häuser` → `haeuser`); združitev dvodelnih besed s piko (`e-mail` → `email`) | Angleščina uporablja Snowball Porter2 z izpeljavo osnovne oblike (`studies` → `study`); nemščina, francoščina, španščina, portugalščina, italijanščina, nizlandščina, švedščina in tureščina uporabljajo poenostavljena Snowball pravila |
| Kitajski znaki | Tradicionalni v poenostavljen (OpenCC tabele) | Ni |
| Japonski kana | Polovični katakana v polne katakana, katakana v hiragana | Odstranitev vljudnostnih in konjugacijskih končnic (`ます`, `ました` itd.) |
| Korejska pismena | Ni | Odstranitev prilog in končnic (`를`, `에서` itd.) |
| Kirilična pismena | `ё` → `е` | Snowball ruščina |
| Arabska pismena | Odstranitev vokalnih znakov, unifikacija variant alef, tā' marbūta itd. | Light10 odstranjevanje predpon in pripon |
| Grška pismena | Odstranitev poudarkov, `ς` → `σ` | Pogoste fleksijske priponke |

Besede iz števil in alfanumerične besede se obdelujejo posebej:

- Čiste številke: odstranitev tisočjih vej (samo če za vejico sledijo skupine po trije, `3,14` ni prizadeto), odstranitev končnih ničel decimalke.
- Alfanumerične (`gpt-4o`, `v1.2.0`): le normalizacija, brez izločanja korenov.

Latinične besede s piko ne izločajo korenov.

## Vmesnik

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Razširi eno besedo; za vsako dobljeno obliko se klice `emit` enkrat.

Red izhoda je fiksni: normalizirana osnovna oblika, nato normalizirane variante, na koncu koren.

Izhod je odvojen podvojenih oblik, prazne oblike se ne izvedejo, največ izvedenih oblik je `cfg.max_form`.

Presledki na začetku in koncu se ignorirajo, beseda iz presledkov ne izvede nobene oblike.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Priročna različica `expand_each`, rezultat zbran kot `Vec<String>`.

Vsak klic ustvari nov vmesni pomnilnik; za množično obdelavo uporabite `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: predlog jezika, privzeto `LangHint::Auto`. Kitajski znaki, kana, korejski znaki itd. določijo način obdelave po sami pisavi; to polje vpliva predvsem na izbiro korenih pravil za latinične besede.
- `max_form`: največje število oblik na besedo, privzeto `DEFAULT_MAX_FORM` (6). Ob vrednosti 0 se nič ne izvede.
- `mode`: globina razširitve, privzeto `Mode::NormAndStem`.

Kadar je `lang` nastavljen na `Auto`, se za latinične besede jezik določa po njihovi diakritiki besedo za besedo; brez diakritike se obdelujejo kot angleščina.

Kadar je `lang` določen na kitajščino, japonsko ali drug ne-latinični jezik, se znotraj njega latinične besede obdelujejo kot angleščina.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: le normalizacija. Uporablja se za predponne poizvedbe (npr. `'cutin':*`) in natančne izraze, da se prepreči, da bi koren spremenil predpono.
- `NormAndStem`: normalizacija in koren, za gradnjo indeksa in običajne poizvedbe.

### Scratch

```rust
pub struct Scratch
```

Ponovno uporabljiv delovni vmesni pomnilnik.

V zanko se ponovno preda isti `Scratch`, pri obdelavi vsake besede se ne izvaja nove alokacije pomnilnika na naloži (heap).

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Predlog jezika.

`LangHint::from_code` sprejme ISO kode ali ime nastavitve poln tekstovnega iskanja PostgreSQL, brez ločevanja velikih in malih črk, npr. `"de"`, `"German"`; če se ne prepozna, vrne `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Zazna prevladujoči jezik odseka besedila; primerno za enkratno zaznavo po celotnem dokumentu, nato se rezultat vnese v `LexConfig::lang`.

Ne-latinične pisave se štejajo po Unicode blokih, v katere spadajo znaki; prevzame se tisti s največjim deležem. Če je delež kana zadosten, se kitajski znaki v istem odseku upoštevajo kot japonski.

Latinične pisave se ocenjujejo z kombinacijo jezikovno značilnih diakritičnih znakov in značilnih funkcionalnih besed iz Snowball seznama prestavljenih besed.

Če ne vsebuje znakov podprtih pisav, vrne `LangHint::Other`; če latinične pisave ni mogoče ločiti, vrne `LangHint::En`.
