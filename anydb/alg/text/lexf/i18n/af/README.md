# lexf

In volleksoek wil die gebruiker hê dat `cut` `cutting` moet vind, `数据库` `數據庫` moet vind, en `1000.5` `1,000.50` moet vind.

`lexf` brei elke woord na tokenisering uit na verskeie soekvorms: eers die genormaliseerde basisvorm, dan die woordstam en variante.

Indeksering en soektogte word met dieselfde reëlstel uitgebrei, sodat albei kante natuurlik in lyn is; dit kan oor fleksie, oor tradisionele en vereenvoudigde karakters en oor skryfvorme heen terugvind.

Die reëls is alles op algoritmes en ingeboude kodetabelle gebaseer; geen woordeboek of model word gelaai nie, daar is geen eksterne afhanklikhede nie, en dit bevat nie `unsafe` nie.

Ontwerpsgewys bedoel om saam met die `CutMode::Search`-woordsegmenteringsresultate van [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) gebruik te word; die uitvoer kan direk in ’n PostgreSQL-kompatibele volteksindeks geskryf word.

## Gebruik

```rust
//! Brei soekterme uit na genormaliseerde vorms en stamme

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indekskant: elke woord lewer basisvorm plus woordstam en variante
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("databasis", cfg), ["databasis", "databasis"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Soekkant: voorvoegselsoektogte en presiese frases onttrek nie die woordstam nie
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Saam met mcut: bespeur die taal een keer vir die hele teks; alle woorde hergebruik dieselfde stel buffers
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

Uitvoer:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Uitbreidingsreëls

Alle woorde word eers algemeen genormaliseer: omgeskakel na kleinletters, vollewydte-karakters na halfwydte, die desimale syfers van elke skryfstelsel na ASCII-syfers, krul aanhalingstekens, verskillende soorte koppeltekens en spasies verenig, en kombinerende diakritiese tekens verwyder.

Daarna word dit volgens die skryfstelsels wat in die woord voorkom, afsonderlik verwerk:

| Skryfstelsel | Normalisering | Stam |
|---|---|---|
| Latynse letters | Verwyder diakritiese tekens (`café` → `cafe`); Duitse dubbele letters (`häuser` → `haeuser`); tweedelige koppeltekenswoorde word saamgevoeg (`e-mail` → `email`) | Engels gebruik Snowball Porter2 plus lemmatisering (`studies` → `study`); Duits, Frans, Spaans, Portugees, Italiaans, Nederlands, Sweeds en Turks gebruik vereenvoudigde Snowball-reëls |
| Chinese karakters | Tradisioneel na vereenvoudig (OpenCC-kodetabel) | Geen |
| Japannese kana | Halfwydte-katakana na vollewydte, katakana na hiragana | Verwyder beleefdheids- en vervoegingsuitgange (`ます`, `ました`, ens.) |
| Koreaans | Geen | Verwyder partikels en woorduitgange (`를`, `에서`, ens.) |
| Cyrillies | `ё` → `е` | Snowball-Russies |
| Arabiese letters | Verwyder vokaaltekens, verenig variante soos alef, taa marbuta | Light10-stroping van voor- en agtervoegsels |
| Griekse letters | Verwyder aksente, `ς` → `σ` | Algemene fleksie-agtervoegsels |

Syfers en alfanumeriese gemengde woorde word afsonderlik verwerk:

- Suiwer syfers: verwyder duisendtalskeikommas (slegs wanneer alles ná die komma in groepe van drie is; `3,14` word nie geraak nie), en verwyder oorbodige nulle aan die einde van desimale.
- Alfanumeriese mengsels (`gpt-4o`, `v1.2.0`): slegs normalisering, geen woordstamonttrekking nie.

Latynse woorde met koppeltekens word nie gestam nie.

## Koppelvlak

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Om 'n woord uit te brei: elke keer as 'n vorm verkry word, word `emit` een keer aangeroep.

Die uitvoervolgorde is vas: die genormaliseerde basisvorm eerste, dan die genormaliseerde variante, en laastens die woordstam.

Die uitvoer is reeds gededupliceer; leë vorms word nie uitgevoer nie, en daar word hoogstens `cfg.max_form` vorms uitgevoer.

Voor- en agterste witruimte word geïgnoreer; 'n leë woord lewer geen vorms nie.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Gerieflike weergawe van `expand_each`, met resultate versamel as `Vec<String>`.

Elke aanroep skep nuwe buffers; gebruik `expand_each` vir bondelverwerking.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: taalaanwysing, verstek `LangHint::Auto`. Chinese karakters, kana, Koreaans ens. se verwerkingswyse word deur die skryfstelsel self bepaal; hierdie veld beïnvloed hoofsaaklik watter taal se stamreëls vir Latynse woorde gekies word.
- `max_form`: maksimum aantal vorms wat per woord uitgevoer word, verstek `DEFAULT_MAX_FORM` (6). As dit 0 is, word niks uitgevoer nie.
- `mode`: uitbreidingsdiepte, verstek `Mode::NormAndStem`.

Wanneer `lang` `Auto` is, word die taal van Latynse woorde woord vir woord aan die hand van hul eie diakritiese tekens bepaal; sonder diakritiese tekens word dit as Engels hanteer.

Wanneer `lang` as 'n nie-Latynse taal soos Chinees of Japannees gespesifiseer word, word Latynse woorde daarin as Engels hanteer.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: slegs normalisering. Word gebruik vir voorvoegselsoektogte (soos `'cutin':*`) en presiese frases, om te voorkom dat die woordstam die voorvoegsel verander.
- `NormAndStem`: normalisering plus woordstam, vir indeksering en gewone soektogte.

### Scratch

```rust
pub struct Scratch
```

Herbruikbare werkbuffers.

Gee dieselfde `Scratch` herhaaldelik in 'n lus deur; wanneer elke woord verwerk word, word daar nie meer hoopgeheue toegewys nie.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Taalaanwysing.

`LangHint::from_code` aanvaar ISO-kodes of PostgreSQL-voltekssoekkonfigurasiename, sonder onderskeid tussen hoof- en kleinletters, soos `"de"`, `"German"`; as dit nie herken word nie, word `None` teruggegee.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Bespeur die hoofdtaal van 'n stuk teks; geskik om een keer vir die hele dokument te doen en dan die resultaat in `LexConfig::lang` te plaas.

Nie-Latynse skryfstelsels word getel volgens die Unicode-blok waaraan die karakters behoort, en die een met die hoogste telling word gekies. Wanneer die aandeel kana hoog genoeg is, word Chinese karakters in dieselfde stuk as Japannees gereken.

Latynse skryfstelsels word gegradeer deur taalspesifieke diakritiese tekens en die funksiewoorde te kombineer wat uniek aan elke taal in die Snowball-stopwoordelys is.

Wanneer dit geen letters van ondersteunde skryfstelsels bevat nie, word `LangHint::Other` teruggegee; wanneer Latynse skryfstelsels nie onderskei kan word nie, word `LangHint::En` teruggegee.
