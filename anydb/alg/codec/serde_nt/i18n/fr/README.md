# serde_nt

[NestedText](https://nestedtext.org) pour les fichiers de configuration et les textes édités manuellement.

Lors de l'intégration avec l'écosystème [serde](https://serde.rs), construire d'abord une arborescence intermédiaire puis effectuer la conversion augmente les allocations sur le tas et les surcoûts de copie.

`serde_nt` fournit une désérialisation et une sérialisation en flux continu basées sur [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

La désérialisation prend en charge l'emprunt sans copie de `&str` et `Cow<str>` ; les valeurs feuilles sont mappées depuis des chaînes vers les nombres, les booléens, les caractères et les énumérations.

## Utilisation

Le code de démonstration se trouve dans [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Commande d'exécution : `cargo run -p serde_nt --example conf`

```rust
//! Désérialise NestedText en une structure, puis la sérialise à nouveau en texte

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## Interface

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Désérialise le texte NestedText vers `T` en un seul passage et en flux, sans construire d'arborescence intermédiaire, avec emprunt direct possible de `&str` ou `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Désérialise vers `T` depuis l'arborescence de valeurs `nt_syntax::Value` déjà analysée.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Sérialise en un seul passage et en flux vers du texte NestedText, sans allouer d'arborescence intermédiaire `Value`, avec un saut de ligne à la fin de la sortie.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Sérialise `T` en un `nt_syntax::Value<'static>` possédant la propriété des données.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Réécrit l'arborescence de valeurs `nt_syntax::Value` sous forme de texte, avec les mêmes règles de mise en forme que `to_string`.

### Error et Result

`Error` contient `Syntax(nt_syntax::SyntaxError)` et `Msg(String)`, et fournit `Error::msg` pour construire une erreur sémantique.

`Result<T>` est un alias de `Result<T, Error>`.

## Mapping des types

- Les chaînes sont mappées telles quelles ; les nombres, les booléens (`true`/`yes` et `false`/`no`, sans distinction de casse), `char` et les types `FromStr` sont analysés à partir de chaînes
- `Option<T>` : une valeur vide correspond à `None`, une valeur non vide correspond à `Some`
- Les listes, tuples, mappages et structures correspondent aux listes et dictionnaires NestedText
- Les énumérations correspondent à une chaîne ou à un dictionnaire à clé unique, avec prise en charge des variantes unitaires et des variantes avec données
- Prend en charge `#[serde(untagged)]` et `#[serde(borrow)]` ; la désérialisation par emprunt est sans copie

## Règles d'écriture

- Indentation fixe de 2 espaces ; les chaînes contenant des sauts de ligne ou des espaces en début/fin sont écrites sous forme de bloc multiligne `>`
- Les clés qui ne peuvent pas être écrites sur une seule ligne (contenant `: `, des espaces en début/fin, des sauts de ligne, ou commençant par un indicateur syntaxique) sont réécrites sous forme de clé multiligne `: `
- Une liste vide s'écrit `[]`, un dictionnaire vide s'écrit `{}`, une chaîne vide s'écrit `key:`
- `\r\n` et le `\r` seul sont uniformément écrits `\n`

## Erreurs

NestedText n'a pas de contrainte de schéma ; les erreurs de syntaxe sont signalées par ligne.

Les messages sont identiques mot pour mot à ceux de l'implémentation officielle, par exemple `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Les incompatibilités de type de `from_str` et `from_value` sont classées comme `Error::Msg`, sans numéro de ligne.

## Performances

Test réel avec [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) : 200 dictionnaires imbriqués, `aarch64`, `--profile bench` ; temps par opération et nombre d'allocations sur le tas.

| Opération                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Nombre d'allocations |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validation syntaxique           | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849          |
| Analyse en arbre de valeurs     | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849        |
| Désérialisation（propriétaire） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682      |
| Désérialisation（empruntée）    | 101 µs                   | 379 µs                                       | 638 vs 17,682        |
| Sérialisation                   | 40 µs                    | 289 µs                                       | 2 vs 10,415          |

## Limitations

- Les tableaux d'octets ne sont pas pris en charge ; NestedText n'a pas de type binaire
- Les clés de dictionnaire doivent être sérialisées en chaînes ; utiliser une liste ou un dictionnaire comme clé provoque une erreur

Les tests de conformité couvrent les 148 cas de la suite de tests officielle ; après réécriture d'un document valide puis nouvelle analyse, l'arborescence de valeurs reste inchangée.

La comparaison mot pour mot des messages d'erreur et des numéros de ligne se trouve dans les tests de `nt_syntax`.
