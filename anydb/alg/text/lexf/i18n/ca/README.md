# lexf

En cerca de text complet, l'usuari busca `cut` i espera trobar `cutting`, busca `数据库` i espera trobar `數據庫`, busca `1000.5` i espera trobar `1,000.50`.

`lexf` expandeix cada paraula segmentada en diverses formes de cerca: primer la forma base normalitzada, després el tronc i les variants.

La creació d'índex i la consulta utilitzen el mateix conjunt de regles d'expansió; ambdós extrems s'alinen naturalment, permetent recuperar resultats transversalment en flexió, entre escriptura tradicional i simplificada i entre formats d'escriptura.

Totes les regles es basen en algoritmes i taules de codis integrades; no es carrega cap diccionari ni model, no hi ha dependències externes i no conté `unsafe`.

En el disseny, s'utilitza en combinació amb els resultats de segmentació de paraules de `CutMode::Search` de [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), i la sortida es pot escriure directament en un índex de text complet compatible amb PostgreSQL.

## Ús

```rust
//! Expandir els termes de cerca en formes normalitzades i troncs

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Costat de l'índex: cada paraula proporciona la forma base i el tronc, les variants
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("base de dades", cfg), ["base de dades", "base de dades"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Costat de la consulta: les cerques de prefix i les frases exactes no extreuen el tronc
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Amb mcut: detectar l'idioma una sola vegada per al text complet i reutilitzar el mateix conjunt de buffers per a totes les paraules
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

Sortida:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Regles d'expansió

Totes les paraules es normalitzen primer: pas a minúscules, caràcters d'ample complet a d'ample mitjà, dígits decimals de cada escriptura a dígits ASCII, unificació de cometes corbes, diversos tipus de guions espaiats i espais, eliminació de signes diacrítics combinats.

A continuació, el processament es divideix segons l'escriptura que apareix a la paraula:

| Escriptura | Normalització | Tronc |
|---|---|---|
| Lletres latines | Eliminar diacrítics (`café` → `cafe`); dobles lletres alemanyes (`häuser` → `haeuser`); unir paraules amb guionet de dues parts (`e-mail` → `email`) | L'anglès utilitza Snowball Porter2 amb reducció a la forma base (`studies` → `study`); l'alemany, el francès, el castellà, el portuguès, l'italià, el neerlandès, el suec i el turc utilitzen regles Snowball simplificades |
| Caràcters xinesos | Tradicional a simplificat (taules OpenCC) | Cap |
| Kana japonesa | Katacana d'ample mitjà a d'ample complet, katacana a hiragana | Eliminar finals de forma honorífica i de conjugació (`ます`, `ました`, etc.) |
| Coreà | Cap | Eliminar partícules i terminacions (`를`, `에서`, etc.) |
| Lletres ciríl·liques | `ё` → `е` | Snowball rus |
| Lletres àrabs | Eliminar signes vocàlics, unificar variants d'alef, taa marbuta, etc. | Extracció de prefixos i sufixos Light10 |
| Lletres gregues | Eliminar accents, `ς` → `σ` | Sufixos flexius comuns |

Les paraules numèriques i alfanumèriques es tracten separadament:

- Nombres purs: eliminar comes de milers (només quan tots els grups després de la coma són de tres dígits; `3,14` no s'afegeix), eliminar zeros decimals finals.
- Alfanumèric (`gpt-4o`, `v1.2.0`): només normalització, sense extracció de tronc.

Les paraules llatines amb guionet no extreuen tronc.

## Interfície

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Expandir una paraula; cada vegada que s'obté una forma, s'invoca `emit` una vegada.

L'ordre de sortida és fix: primer la forma base normalitzada, després les variants normalitzades, i finalment el tronc.

La sortida està desduplicada; les formes buides no s'emetten; com a màxim s'emetten `cfg.max_form` formes.

Els espais inicials i finals es descarten; les paraules només d'espais no emet cap forma.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versió còmode de `expand_each`, amb els resultats recollits en un `Vec<String>`.

Cada crida crea un buffer nou; per al processament en lots, utilitzar `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: indici d'idioma, per defecte `LangHint::Auto`. Els caràcters xinesos, kana, coreà, etc. determinen el mètode de processament per l'escriptura mateixa; aquest camp afecta principalment quines regles de tronc s'apliquen a les paraules llatines.
- `max_form`: nombre màxim de formes emeses per paraula, per defecte `DEFAULT_MAX_FORM` (6). Si és 0, no s'emet res.
- `mode`: profunditat d'expansió, per defecte `Mode::NormAndStem`.

Quan `lang` és `Auto`, les paraules llatines es classifiquen per idioma segons els diacrítics propis de cada paraula; sense diacrítics, es tracten com a anglès.

Quan `lang` s'especifica com a xinès, japonès o altres llengües no llatines, les paraules llatines contingudes es tracten com a anglès.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: només normalització. Per a cerques de prefix (p. ex., `'cutin':*`) i frases exactes, per evitar que el tronc alteri el prefix.
- `NormAndStem`: normalització més tronc, per a la creació d'índex i cerques normals.

### Scratch

```rust
pub struct Scratch
```

Buffer de treball reutilitzable.

Passar el mateix `Scratch` repetidament en un bucle; en processar cada paraula ja no s'assigna memòria dinàmica.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Indici d'idioma.

`LangHint::from_code` accepta codis ISO o noms de configuració de cerca de text complet de PostgreSQL, sense distinció de majúscules i minúscules, p. ex., `"de"`, `"German"`; si no es pot reconèixer, retorna `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detectar l'idioma principal d'un fragment de text; adequat per detectar-lo una vegada per document sencer i després emplenar el resultat a `LexConfig::lang`.

Les escriptures no llatines es compten pel bloc Unicode al qual pertany cada caràcter; s'adopta el més freqüent. Quan la proporció de kana és suficient, els caràcters xinesos del mateix fragment es compten com a japonès.

Les escriptures llatines puntuen combinant diacrítics propis de cada llengua i paraules funcionals úniques de cada llengua a les llistes de paraules d'atur de Snowball.

Si no conté cap lletra de les escriptures admeses, retorna `LangHint::Other`; si l'escriptura llatina no es pot distingir, retorna `LangHint::En`.
