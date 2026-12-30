# nt_syntax

Lors de l'analyse de [NestedText](https://nestedtext.org), le découpage lexical, la validation de l'indentation et la construction de l'arborescence de valeurs, décomposés en plusieurs passes, entraînent de multiples allocations sur le tas et des copies.

`nt_syntax` effectue la validation syntaxique, l'analyse zéro copie de l'arborescence de valeurs, l'analyse en flux par ligne et l'extraction du sous-ensemble de localisation en une seule passe.

Les clés et valeurs sur une seule ligne empruntent directement les tranches d'entrée.

Les couches supérieures [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) et [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) sont toutes basées sur cette couche syntaxique.

## Utilisation

Le code de démonstration est disponible dans [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Commande d'exécution : `cargo run -p nt_syntax --example parse`

```rust
//! Valide et analyse NestedText, extrait l'arborescence du sous-ensemble i18n avec numéros de ligne

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("document non vide");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## Interface

### check

`pub fn check(src: &str) -> Result<()>`

Valide la syntaxe en une seule passe et rejette en outre les CR nus dans les lignes pour éviter tout décalage lors de l'écriture en retour.

Les erreurs syntaxiques ont priorité sur les erreurs de restriction de sous-ensemble ; une entrée non conforme ne déclenchera pas faussement une restriction de CR nu.

### validate

`pub fn validate(src: &str) -> Result<()>`

Valide uniquement la syntaxe du document, sans construire de conteneur ni assembler de chaînes multi-lignes.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analyse le document en `Value` ; un document vide ou une entrée ne contenant que des commentaires et des lignes vides renvoie `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analyse l'arborescence du sous-ensemble de localisation et renvoie une liste de `Entry` avec des numéros de ligne commençant à 1.

Prend en charge les dictionnaires racine, les dictionnaires imbriqués, les chaînes simples ou multi-lignes ainsi que les listes de chaînes pures.

Les écritures hors sous-ensemble (dictionnaire non racine, ensembles en ligne, clés multi-lignes, listes imbriquées, CR nus dans les lignes) déclenchent d'abord la validation syntaxique complète.

Ensuite, `SyntaxError::Unsupported` est signalé.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Exécute d'abord `check`, puis analyse les segments de valeurs traduisibles, renvoyant les intervalles d'octets, l'indentation, la structure de ligne et le texte ; les valeurs vides ne produisent pas d'entrées.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analyse en zéro copie les ensembles en ligne `[...]` ou `{...}` d'une seule ligne en `Value`.

### line_iter et Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Produit en flux des `Line` non vides ni commentaires :

- `line_no` : numéro de ligne
- `start` / `end` / `after` : décalages de début et de fin de la ligne courante et décalage d'octet de début de la ligne suivante
- `depth` / `rest` : nombre d'espaces d'indentation et contenu avec indentation retirée

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Fournit les méthodes `empty_str`, `as_str`, `as_list`, `as_dict` et `into_owned`.

### Entry et Node

`Entry<'a>` enregistre la clé du dictionnaire `key`, le numéro de ligne `line_no` et le nœud de valeur `node`.

`Node<'a>` distingue `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` et `Dict(Vec<Entry<'a>>)`.

### Item et Kind

`Item<'a>` conserve l'intervalle d'octets `span`, le nombre d'espaces d'indentation `indent`, la structure de ligne `kind` et le texte `text`.

`Kind<'a>` distingue `Block` (bloc multi-lignes `>`), `List` (éléments de liste `-`) et `Dict(&'a str)` (étiquettes de dictionnaire avec deux-points).

### render_inline, render_block et push_indent

Primitives d'écriture en retour :

- `render_inline(out, indent, tag, text)` : écrit une étiquette et une valeur sur une seule ligne ; si `text` contient des sauts de ligne ou des éléments de liste de la forme `key: val`, conversion en bloc `>`
- `render_block(out, indent, text)` : écrit sous forme de bloc multi-lignes `>`, unifie `\r\n` et `\r` en `\n`
- `push_indent(out, indent)` : écrit en lot les espaces d'indentation précédentes

### SyntaxError et Result

`SyntaxError` se divise en erreur syntaxique `Line { line_no, msg }` et restriction de sous-ensemble `Unsupported { line_no, msg }`.

Fournit les méthodes `line`, `unsupported`, `is_unsupported` et `dup_key`.

`Result<T>` est un alias de `Result<T, SyntaxError>`.

## Sémantique

- La machine à états effectue la classification des lignes, la validation de l'indentation, la détection de clés en double et la construction de l'arbre en une seule passe ; `validate` suit la même machine à états sans allouer de conteneurs
- Les clés et valeurs sur une seule ligne empruntent les tranches d'entrée ; l'allocation de chaînes n'intervient que lors de l'assemblage de blocs multi-lignes `>`
- Les 148 cas du jeu de tests officiel NestedText passent tous ; les 66 cas UTF-8 sont comparés un à un pour le texte et les numéros de ligne, et les 2 cas non UTF-8 sont rejetés au niveau de la décodage
- Profondeur d'imbrication maximale 256 ; au-delà, une erreur est retournée sans déborder la pile du thread appelant
- Après suppression des lignes vides et des commentaires, les lignes `>` adjacentes à indentation identique sont fusionnées en une seule valeur ; le `span` de `scan` couvre l'ensemble du bloc multi-lignes
- Extension supportant les mappages en ligne `- <key>: <value>` dans les listes (clés limitées aux lettres ASCII, chiffres et `_`/`-`/`.`) ; `parse_tree` et `scan` rejettent cette écriture
