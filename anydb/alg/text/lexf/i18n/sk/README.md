# lexf

V plnotextovom vyhľadávaní chce používateľ pri hľadaní `cut` najsť `cutting`, pri hľadaní `数据库` najsť `數據庫` a pri hľadaní `1000.5` najsť `1,000.50`.

`lexf` rozpúšťa každé tokenizované slovo na niekoľko vyhľadávacích tvarov: najprv normalizovaný lemmatický tvar, potom kmeň a varianty.

Indexovanie aj dotazovanie používajú rovnaké pravidlá rozbaľovania, takže obe strany sa prirodzene zarovnajú a dá sa získať odpoveď napriek flexii, tradičnej/zjednodušenej forme aj formám zápisu.

Všetky pravidlá sú založené výhradne na algoritmoch a zabudovaných kóдовых tabuľkách, neposkytujú sa žiadne slovníky ani modely, nie sú žiadne externé závislosti a neobsahuje `unsafe`.

V rámci návrhu sa používa spolu s výsledkami segmentácie z [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) v režime `CutMode::Search` a výstup možno priamo zapísať do plnotextového indexu kompatibilného s PostgreSQL.

## Použitie

```rust
//! Rozbalí vyhľadávací term na normalizované tvary a kmeň

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Strana indexu: každé slovo poskytne lemmu ako aj kmeň a varianty
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("databáza", cfg), ["databáza", "databáza"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Strana dotazu: predponové dotazy a presné frázy neextrahujú kmeň
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // V spolupráci s mcut: jazyk sa zistí raz pre celý text, všetky slová používajú tú istú sadu bufrov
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

Výstup:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Pravidlá rozbaľovania

Všetky slová sa najprv podrobujú všeobecnej normalizácii: prepis na malé písmená, plnošírkové znaky na polširoké, desaterinné číslice rôznych písom na ASCII číslice, úvodzovky s hákom, rôzne pomlčky a medzery sa unifikujú, odstránia sa kombinujúce diakritické znaky.

Následne sa spracovanie rozdeľuje podľa písma, ktoré sa v slove vyskytuje:

| Písmo | Normalizácia | Kmeň |
|---|---|---|
| Latinka | Odobranie diakritiky (`café` → `cafe`); nemecké dvojité písmená (`häuser` → `haeuser`); zlúčenie dvoch častí s pomlčkou (`e-mail` → `email`) | Angličtina: Snowball Porter2 s lemmatizáciou (`studies` → `study`); nemčina, francúzština, španielčina, portugalčina, taliančina, holandčina, švédčina, turečtina: zjednodušené Snowball pravidlá |
| Čínske znaky | Tradicionálne na zjednodušené (tabuľka OpenCC) | Žiadny |
| Japonské abecedy | Polširoké katakana na plnoširoké, katakana na hiragana | Odobranie ozdobných a tvárnych koncoviek (`ます`, `ました` atď.) |
| Kórejské písmo | Žiadne | Odobranie spájok a koncoviek (`를`, `에서` atď.) |
| Cirilica | `ё` → `е` | Snowball pre ruštinu |
| Arabské písmo | Odobranie vokálových znakov, unifikácia variantov alefu, tá marbuta a pod. | Light10 – odstrihnutie prefixes a suffixes |
| Grécke písmo | Odobranie akcentov, `ς` → `σ` | Bežné flexiónové sufixy |

Číselné a alfanumerické slová sa spracúvajú samostatne:

- Čisté čísla: odstránenie tisíckových čiariok (len keď po čiarike sú vždy troje číslice, `3,14` nie je ovplyvnené), odstránenie koncových nultých za desatinnou čiarkou.
- Alfanumerické (`gpt-4o`, `v1.2.0`): iba normalizácia, bez extrakcie kmeňa.

Latinské slová s pomlčkou nemajú extrahovaný kmeň.

## Rozhranie

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Rozbalenie jedného slova; pri každom získanom tvare sa volá `emit`.

Poradie výstupu je pevné: normalizovaný lemmatický tvar, potom normalizované varianty, nakoniec kmeň.

Výstup je deduplikovaný, prázdne tvary sa nevydavajú, maximálne `cfg.max_form` kusov.

Počiatočné a koncové medzery sa ignorujú; slovo tvorené len bielymi znakmi nevydáva žiadny tvar.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Užitočná verzia `expand_each`, výsledok sa zbiera do `Vec<String>`.

Každý volací vytvorí nový buffer; pre dávkové spracovanie použite `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: jazyková indícia, predvolená `LangHint::Auto`. Čínske znaky, japonské abecedy, kórejské písmo a pod. určujú spôsob spracovania podľa samotného písma; toto pole najviac ovplyvňuje, ktoré jazykové kmeňové pravidlá sa použijú pre latinské slová.
- `max_form`: maximálny počet vydaných tvarov na slovo, predvolené `DEFAULT_MAX_FORM` (6). Pri hodnote 0 sa nič nevydáva.
- `mode`: hĺbka rozbaľovania, predvolené `Mode::NormAndStem`.

Keď je `lang` nastavené na `Auto`, jazyk latinských slov sa určuje podľa ich vlastnej diakritiky slovo po slove; pri absencii diakritiky sa spracujú ako angličtina.

Keď je `lang` zadané ako čínština, japončina alebo iný nelatinský jazyk, latinské slová v ňom sa spracujú ako angličtina.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: iba normalizácia. Slúži na predponové dotazy (napr. `'cutin':*`) a presné frázy, aby kmeň nezmenil predponu.
- `NormAndStem`: normalizácia plus kmeň, určená na tvorbu indexu a bežné dotazy.

### Scratch

```rust
pub struct Scratch
```

Opäť použiteľný pracovný buffer.

V slučke sa opakovaně preda ten istý `Scratch`; pri spracovaní každého slova sa už nealokuje pamäť v zásobníku.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Jazyková indícia.

`LangHint::from_code` akceptuje ISO kód alebo názov konfigurácie plnotextového vyhľadávania PostgreSQL, bez rozlišovania veľkých a malých písmen, napr. `"de"`, `"German"`; ak sa nedá rozpoznať, vráti `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Zistenie hlavného jazyka úseku textu; vhodné zistiť raz za celý dokument a výsledok vložiť do `LexConfig::lang`.

Nelatinské písmená sa počítajú podľa Unicode blokov, v ktorých dané znaky patria; zberie sa ten s najvyšším počtom. Ak je podiel japonských abeced dostatočne vysoký, čínske znaky v rovnakom úseku sa započítavajú ako japončina.

Latinské písmo: skóre sa počíta na základe jazykovo špecifickej diakritiky a funkcií slov unikátnych pre jednotlivé jazyky v snowbalovej tabuľke stop slov.

Ak neobsahuje žiadne písmeno podporovaných písom, vráti `LangHint::Other`; ak sa latinské písmo nedá rozlíšiť, vráti `LangHint::En`.
