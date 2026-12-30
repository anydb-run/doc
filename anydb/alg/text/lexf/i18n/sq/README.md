# lexf

Në kërkimin me tekst të plotë, përdoruesi kërkon `cut` dhe shpreson të godasë `cutting`, kërkon `数据库` dhe shpreson të godasë `數據庫`, kërkon `1000.5` dhe shpreson të godasë `1,000.50`.

`lexf` zhvillon secilën fjalë pas ndarjes në fjalë në disa forma kërkimi: fillimisht jep formën origjinale të normalizuar, pastaj trunkun dhe variacionet.

Ndërtimi i indeksit dhe pyetjet përdorin të njëjtat rregulla zhvillimi, pra të dyja anët përputhen natyrshëm — rikthim i mundur edhe për fleksion, gjuhë tradicionale/të thjeshtuar dhe formate të ndryshme shkrimi.

Të gjitha rregullat bazohen në algoritme dhe tabela të integruara, nuk ngarkohet fjalor apo model, nuk ka varësi të jashtme dhe nuk përmban `unsafe`.

Në aspektin e dizajnit, përdoret bashkërisht me rezultatet e ndarjes në fjalë të `CutMode::Search` të [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), dhe dalja mund të shkruhet drejtpërdrejt në një indeks të plotë teksti në përputhje me PostgreSQL.

## Përdorim

```rust
//! Zhvillon fjalën e kërkuar në forma të normalizuara dhe trunku

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Anët e indeksit: secila fjalë jep origjinale, trunku dhe variacionet
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("databaza", cfg), ["databaza", "databaza"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Anët e pyetjes: pyetjet me paraprakë dhe frazat e sakta nuk marrin trunku
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Bashkë me mcut: detekto gjuhën një herë për të gjitha tekstet, të gjitha fjalët përdorin të njëjtët bufera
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

Dala:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Rregullat e zhvillimit

Të gjitha fjalët në fillim iu bëhet normalizim i përgjithshëm: kalim në shkronja të vogla, shndërrim i karaktereve me gjerësi të plotë në ato me gjerësi të pjesshme, numrat decimal të çdo skripti shndërrohen në numra ASCII, therret e lëmuara, llojet e ndryshme të vijave lidhëse dhe hapirat unifikohen, dhe hiqen shenjat e kombinuara shtesë.

Më pas, përpunimi ndahet sipas skriptit që shfaqet në fjalë:

| Skripti | Normalizim | Trunku |
|---|---|---|
| Shkronja latine | Heqja e diacritikeve (`café` → `cafe`); dyshesat gjermane (`häuser` → `haeuser`); bashkimi i fjalëve me dy pjesë të ndara me vijë lidhëse (`e-mail` → `email`) | Për anglishten, Snowball Porter2 me rikthim në formën thelb (`studies` → `study`); për gjermanishten, frëngjishten, spanjishten, portugezishten, italishten, holandishten, suedishten dhe turqishten, rregulla të thjeshtuara Snowball |
| Karaktere kineze | Shndërrim nga tradicionali te i thjeshtuari (tabela OpenCC) | Asnjë |
| Kana kineze | Shndërrim i kana-s me gjerësi të pjesshme në të plotë, kana-s në hiragana | Heqja e mbarimeve të nderit dhe fleksionit (`ます`, `ました` etj.) |
| Koreane | Asnjë | Heqja e ndryshoreve dhe mbarimeve (`를`, `에서` etj.) |
| Shkronja cirilike | `ё` → `е` | Snowball rusisht |
| Shkronja arabe | Heqja e shenjave vokale, unifikimi i variantëve të alef-it, taa marbuta etj. | Heqja e parathëneseve dhe mbasfjalëve Light10 |
| Shkronja greke | Heqja e thesës, `ς` → `σ` | Mbasfjalët e zakonshëm të fleksionit |

Fjalët me numra dhe ato me shkronja-numra të përziera përprihen veçmas:

- Numrat e pastër: heqja e presjeve dhjetore (vetëm kur pas presjeje gjithçka është në grupe me tre shifra, `3,14` nuk ndikohet), heqja e zero-ve në fund të pjesës dhjetore.
- Shkronja-numra të përziera (`gpt-4o`, `v1.2.0`): vetëm normalizim, pa marrim të trunkut.

Fjalët latine me vijë lidhëse nuk marrin trunku.

## Interfaqe

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Zhvillimi i një fjale, çdo herë kur merret një formë thirret një herë `emit`.

Rendra e daljes është e fiksuar: forma origjinale e normalizuar fillon, më pas variacionet e normalizuara, dhe fund me trunkun.

Dala është hequr të dublikuarat, format bosh nuk dalin, maksimumi `cfg.max_form` forma.

Hapirat në fillim dhe fund përmbahen, fjalët me hapir nuk dalin asnjë formë.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versioni i thjeshtuar i `expand_each`, rezultati mbledhet si `Vec<String>`.

Çdo thirrje krijon një bufër të ri, për përpunim në grupe përdorni `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: tregues gjuhesor, vlera e parazgjedhur `LangHint::Auto`. Karakteret kineze, kana, koreane etj. përcaktojnë përpunimin nga vetë skripti; ky fushë ndikon kryesisht në zgjedhjen e rregullave të trunkut për gjuhën e shkronjave latine.
- `max_form`: numri maksimal i formave për fjalë, vlera e parazgjedhur `DEFAULT_MAX_FORM` (6). Kur është 0, nuk del asgjë.
- `mode`: thellësia e zhvillimit, vlera e parazgjedhur `Mode::NormAndStem`.

Kur `lang` është `Auto`, fjalët latine e përcaktojnë gjuhën sipas diacritikeve të tyre fjalë pas fjale; pa diacritike trajtohen si anglishte.

Kur `lang` është e specifikuar si kineze, japoneze ose gjuhë jo-latine, fjalët latine brenda saj trajtohen si anglishte.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: vetëm normalizim. Për pyetjet me paraprakë (p.sh. `'cutin':*`) dhe frazat e sakta, për të evituar që trunku të ndryshojë paraprakën.
- `NormAndStem`: normalizim plus trunku, për ndërtimin e indeksit dhe pyetjet e zakonshme.

### Scratch

```rust
pub struct Scratch
```

Bufër pune i ripërdorshëm.

Duke përdorur të njëjtin `Scratch` brenda një cikli, përpunimi i çdo fjale nuk alocon më memorie stack.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Tregues gjuhesor.

`LangHint::from_code` pranon kodet ISO ose emrat e konfigurimeve të kërkimit me tekst të plotë PostgreSQL, pa dallim me të madhe/më të vogël, p.sh. `"de"`, `"German"`; kur nuk njihet kthen `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detekto gjuhën kryesore të një pasazhi teksti, e përshtatshme për detektim një herë për të gjitha dokumentet, dhe më pas vendosen rezultati në `LexConfig::lang`.

Skriptet jo-latine numërohen sipas blloqeve Unicode të karaktereve, merret gjuha me numrin më të madh. Kur kana përkrah mjaftues, karakteret kineze në të njëjtin pasazh numërohen si japoneze.

Shkronjat latine vlerësohen me diacritikat specifike të gjuhëve dhe fjalët funksionale unike për secilën gjuhë në tabelën e fjalëve ndaluese të Snowball-it.

Kur nuk përmban shkronja të gjuhëve të mbështetura kthen `LangHint::Other`; kur shkronjat latine nuk mund të dallohen kthen `LangHint::En`.
