# lexf

V plnočlánkovém vyhledávání uživatel hledá `cut` a očekává zásah `cutting`, hledá `数据库` a očekává zásah `數據庫`, hledá `1000.5` a očekává zásah `1,000.50`.

`lexf` rozkládá každé slovo po tokenizaci na několik vyhledávacích tvarů: nejdřív normalizovaný základní tvar, pak kořen a varianty.

Indexování i dotazy používají stejná pravidla rozkladu, obě strany se tak přirozeně shodují – zajištěno je vyhledávání napříč flexí, tradičními a zjednodušenými znaky i různými formami zápisu.

Všechna pravidla jsou založena výhradně na algoritmech a vestavěných kódových tabulkách – nenačítají se žádná slovníková soubory ani modely, nejsou žádné externí závislosti a neobsahují `unsafe`.

V rámci návrhu je určeno k použití s výsledky segmentace z [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) v režimu `CutMode::Search`; výstup lze přímo zapsat do plnotextového indexu kompatibilního s PostgreSQL.

## Použití

```rust
//! Rozklad vyhledávacích výrazů do normalizovaných tvarů a kořenů

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Strana indexu: každé slovo dostane základní tvar, kořen a varianty
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("databáze", cfg), ["databáze", "databáze"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Strana dotazu: prefixové dotazy a přesné fráze neextrahují kořen
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Spolupráce s mcut: jazyk se detekuje jednou pro celý úsek textu, všechna slova sdílejí tutéž sadu buffrových oblastí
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

V

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Pravidla rozkladu

Všechna slova nejdřív projdou obecnou normalizací: převod na malá písmena, zplnopolné znaky na polopolné, desetin číslice ve všech písmenách na ASCII číslice, sjednocení oblých úvodníků, všech typů pomlček a mezerníků, odstranění kombinačních diakritických značek.

Poté se zpracování rozvětví podle písmene vyskytujícího se ve slově:

| Písmo | Normalizace | Kořen |
|---|---|---|
| Latinka | Odstranění diakritiky (`café` → `cafe`); německé dvojzvučnosti (`häuser` → `haeuser`); sloučení dvoudílných pomlčkových slov (`e-mail` → `email`) | Angličtina: Snowball Porter2 s lematizací (`studies` → `study`); němčina, francouzština, španělština, portugalština, italština, holanština, švédština, turečtina: zjednodušená Snowball pravidla |
| Čínské znaky | Tradiční na zjednodušené (OpenCC kódová tabulka) | Ne |
| Japonské kana | Polopolné katakana na zplnopolné, katakana na hiragana | Odstranění zdvořilých a flexivních koncových skupin (`ます`, `ました` atd.) |
| Korejština | Ne | Odstranění spájek a flexivních koncových skupin (`를`, `에서` atd.) |
| Kyrilice | `ё` → `е` | Snowball ruština |
| Arabské písmo | Odstranění vokálových značek, sjednocení variant alef, taa marbuta atd. | Light10 ořezávání předpon a přípon |
| Řecké písmo | Odstranění akcentů, `ς` → `σ` | Běžné flexivní přípony |

Slova složená z číslic a alfanumerická se zpracovávají samostatně:

- Číslo: odstranění tisíckových čárek (jen když za čárkou jsou vždy trojčíslé skupiny, `3,14` není ovlivněno), odstranění koncových nul za desetinnou čárkou.
- Alfanumerika (`gpt-4o`, `v1.2.0`): pouze normalizace, bez extrakce kořene.

Latinská slova s pomlčkou neextrahují kořen.

## Rozhraní

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Rozklad jednoho slova; pro každý získaný tvar se zavolá `emit`.

Pořadí výstupu je pevné: nejdřív normalizovaný základní tvar, pak normalizované varianty, nakonec kořen.

Výstup je deduplikovaný; prázdné tvary se nevydávají, maximálně `cfg.max_form` kusů.

Provození mezer na začátku a konci se ignoruje; slovo složené jen z mezer nevydává žádné tvary.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Zkrácená verze `expand_each`, výsledek se sbírá do `Vec<String>`.

Každý volací příkaz vytváří novou buffrovou oblast; pro dávkové zpracování používejte `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: jazykový náznak, výchozí `LangHint::Auto`. Způsob zpracování čínských znaků, kana, korejských atd. určuje samo písmo; toto pole ovlivňuje především, jaká jazyková kořenná pravidla se použijí pro latinská slova.
- `max_form`: maximální počet tvarů na slovo, výchozí `DEFAULT_MAX_FORM` (6). Hodnota 0 znamená žádný výstup.
- `mode`: hloubka rozkladu, výchozí `Mode::NormAndStem`.

Když `lang` je `Auto`, latinská slova se jazykově určují podle vlastních diakritických znaků slova; bez diakritiky se zpracovávají jako angličtina.

Když `lang` je zadán jako čejština, japonština nebo jiný nelatinský jazyk, latinská slova v něm se zpracovávají jako angličtina.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: pouze normalizace. Používá se pro prefixové dotazy (např. `'cutin':*`) a přesné fráze, aby kořen nezměnil prefix.
- `NormAndStem`: normalizace + kořen, pro indexování a běžné dotazy.

### Scratch

```rust
pub struct Scratch
```

Opětelný pracovní buffrový prostor.

V cyklu předávejte tutéž instanci `Scratch`; při zpracování každého slova se pak nealokuje paměť na heapu.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Jazykový náznak.

`LangHint::from_code` přijímá ISO kód nebo název konfigurace plnočlánkového vyhledávání PostgreSQL, bez rozlišování velikosti, např. `"de"`, `"German"`; při neúspěšné identifikaci vrací `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detekce hlavního jazyku textového úseku – vhodné detekovat jednou pro celý dokument a výsledek vstoupit do `LexConfig::lang`.

Nelatiná písmena se počítají podle Unicode bloku, do kterého znak spadá; bere se nejpočetnější. Když je podíl kana dostatečně vysoký, čínské znaky ve stejném úseku se započítávají do japonštiny.

Latinská písmena se skórují podle jazykově specifických diakritických znaků a obsahových slov unikátních pro každý jazyk ve Snowball stopword tabulce.

Vrací `LangHint::Other`, když neobsahuje žádné písmeno z podporovaných; `LangHint::En`, když latinský jazyk nelze určit.
