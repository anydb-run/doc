# lexf

En recherche plein texte, l’utilisateur qui recherche `cut` veut obtenir `cutting`, qui recherche `数据库` veut obtenir `數據庫`, qui recherche `1000.5` veut obtenir `1,000.50`.

`lexf` développe chaque mot issu de la segmentation en plusieurs formes de recherche : d’abord la forme originale normalisée, puis la racine et les variantes.

L’indexation et l’interrogation utilisent le même ensemble de règles d’expansion ; les deux côtés s’alignent naturellement et le rappel fonctionne à travers les flexions, les variantes traditionnelles/simplifiées et les formats d’écriture.

Toutes les règles reposent sur des algorithmes et des tables de correspondance intégrées ; aucun dictionnaire ni modèle n’est chargé, sans dépendance externe et sans `unsafe`.

Conçu pour être utilisé avec les résultats de segmentation de [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) en `CutMode::Search`, le résultat peut être directement écrit dans un index de recherche plein texte compatible avec PostgreSQL.

## Utilisation

```rust
//! Développe les termes de recherche en formes normalisées et en racines

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Côté indexation : pour chaque mot, fournir la forme originale, la racine et les variantes
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("base de données", cfg), ["base de données", "base de données"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Côté requête : les requêtes par préfixe et les phrases exactes ne subissent pas d’extraction de racine
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Avec mcut : détecter la langue une fois pour tout le texte, tous les mots réutilisent le même ensemble de tampons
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

Sortie :

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Règles d’expansion

Tous les mots subissent d’abord une normalisation générale : passage en minuscules, conversion des caractères pleine largeur en demi-largeur, conversion des chiffres décimaux de chaque écriture en chiffres ASCII, unification des guillemets courbes, des divers types de traits d’union et des espaces, suppression des diacritiques combinatoires.

Ils sont ensuite traités selon les écritures présentes dans le mot :

| Écriture | Normalisation | Racine |
|---|---|---|
| Lettres latines | Suppression des diacritiques (`café` → `cafe`) ; transcription des umlauts en deux lettres (`häuser` → `haeuser`) ; fusion des mots à trait d’union en deux segments (`e-mail` → `email`) | Anglais : Snowball Porter2 avec lemmatisation (`studies` → `study`) ; allemand, français, espagnol, portugais, italien, néerlandais, suédois et turc : règles Snowball simplifiées |
| Sinogrammes | Traditionnel vers simplifié (table OpenCC) | Aucune |
| Kana japonais | Katakana demi-largeur vers pleine largeur, katakana vers hiragana | Suppression des terminaisons polies et flexionnelles (`ます`, `ました`, etc.) |
| Coréen | Aucune | Suppression des particules et terminaisons (`를`, `에서`, etc.) |
| Cyrillique | `ё` → `е` | Russe Snowball |
| Arabe | Suppression des signes vocaliques, unification des variantes telles que alef, taa marbuta | Dépouillement des préfixes et suffixes Light10 |
| Grec | Suppression des accents, `ς` → `σ` | Suffixes flexionnels courants |

Les mots numériques et alphanumériques sont traités séparément :

- Nombres purs : suppression de la virgule de séparation des milliers (uniquement lorsque les groupes après les virgules sont tous de trois chiffres ; `3,14` n’est pas affecté), suppression des zéros finaux de la partie décimale.
- Alphanumériques (`gpt-4o`, `v1.2.0`) : normalisation uniquement, pas d’extraction de racine.

Les mots latins contenant un trait d’union ne subissent pas d’extraction de racine.

## Interface

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Développe un mot et appelle `emit` à chaque forme obtenue.

L’ordre de sortie est fixe : la forme originale normalisée d’abord, puis les variantes normalisées, enfin la racine.

La sortie est dédupliquée, les formes vides ne sont pas émises et le nombre maximal de formes est `cfg.max_form`.

Les espaces en début et en fin sont ignorés ; un mot vide n’émet aucune forme.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Version pratique de `expand_each`, dont les résultats sont collectés dans un `Vec<String>`.

Chaque appel crée un nouveau tampon ; pour le traitement par lots, utilisez `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang` : indication de langue, par défaut `LangHint::Auto`. Pour les sinogrammes, les kana, le coréen, etc., le mode de traitement est déterminé par l’écriture elle-même ; ce champ influence principalement le choix des règles de racine linguistiques pour les mots en lettres latines.
- `max_form` : nombre maximal de formes émises par mot, par défaut `DEFAULT_MAX_FORM` (6). Si la valeur est 0, aucune forme n’est émise.
- `mode` : profondeur d’expansion, par défaut `Mode::NormAndStem`.

Lorsque `lang` vaut `Auto`, la langue des mots en lettres latines est déterminée mot par mot d’après leurs propres diacritiques ; en l’absence de diacritiques, ils sont traités comme de l’anglais.

Lorsque `lang` est défini sur une langue non latine telle que le chinois ou le japonais, les mots en lettres latines qu’elle contient sont traités comme de l’anglais.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm` : normalisation uniquement. À utiliser pour les requêtes par préfixe (par exemple `'cutin':*`) et les phrases exactes, afin d’éviter que l’extraction de racine ne modifie le préfixe.
- `NormAndStem` : normalisation et extraction de racine, pour l’indexation et les requêtes ordinaires.

### Scratch

```rust
pub struct Scratch
```

Tampon de travail réutilisable.

En réutilisant le même `Scratch` dans une boucle, le traitement de chaque mot n’alloue plus de mémoire sur le tas.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Indication de langue.

`LangHint::from_code` accepte un code ISO ou un nom de configuration de recherche plein texte PostgreSQL, sans distinction de casse, par exemple `"de"` ou `"German"` ; renvoie `None` si la valeur n’est pas reconnue.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Détecte la langue principale d’un texte ; il est recommandé de le faire une seule fois pour l’ensemble du document, puis de reporter le résultat dans `LexConfig::lang`.

Pour les écritures non latines, les caractères sont comptés par bloc Unicode d’appartenance et le plus représenté est retenu. Lorsque la proportion de kana est suffisante, les sinogrammes du même passage sont comptés comme du japonais.

Pour les écritures latines, le score combine les diacritiques propres à chaque langue et les mots fonctionnels distinctifs de chaque langue figurant dans les listes de mots vides Snowball.

Renvoie `LangHint::Other` lorsque le texte ne contient aucune lettre d’une écriture prise en charge ; renvoie `LangHint::En` lorsque l’écriture latine ne permet pas de distinguer la langue.
