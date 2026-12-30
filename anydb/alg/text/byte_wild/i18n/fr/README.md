# Correspondance avec des jokers octets

Correspond directement à n'importe quelle chaîne d'octets, y compris les chaînes de zéro octet et les séquences UTF-8 invalides, sans nécessiter de décodage de caractères. Adapté au filtrage de clés, aux règles d'hôte et aux conditions `LIKE` en SQL. La correspondance couvre l'intégralité de l'entrée, sans aucune allocation mémoire durant le processus.

## Jokers octets

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` est sensible à la casse. `*` correspond à n'importe quelle longueur, `?` correspond à un seul octet. `[a-z]` et `[z-a]` représentent le même intervalle ; le `^` en début de liste inverse l'ensemble. L'antislash échappe l'octet suivant ; un crochet ouvrant non fermé est interprété littéralement.

## LIKE en SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % correspond à n'importe quel nombre de caractères, tandis que _ correspond à un caractère, et non à un octet.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Seule la casse des lettres latines est normalisée.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' transforme le signe pourcentage qui le suit en caractère littéral.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Le motif ne peut pas se terminer par un caractère d'échappement.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match` : sensible à la casse, utilise l'antislash comme caractère d'échappement par défaut.
- `like_match_ci` : insensible à la casse pour les lettres latines, utilise l'antislash comme caractère d'échappement par défaut.
- `like_match_with` : permet de définir un caractère d'échappement personnalisé ; passer `None` désactive l'échappement, et `Fold::Ascii` normalise la casse des lettres latines.

`_` compte par points de code Unicode : un caractère chinois ou un emoji occupe un seul `_`. L'échappement est traité avant les jokers, de sorte que `ESCAPE '%'` peut correspondre à un signe pourcentage littéral. Pour une normalisation complète de la casse Unicode, convertissez d'abord les deux extrémités en minuscules, puis utilisez `like_match`.

## Compromis

`LIKE` ne conserve que la position de repli du dernier `%`, et le repli ne progresse que vers l'arrière. Lorsque le motif est fixe, le temps d'exécution croît linéairement avec la longueur du texte, sans dépasser dans le pire des cas le produit de la longueur du texte par celle du motif. Les séquences littérales en début de motif sont comparées une seule fois par slice ; après un `%`, les séquences littérales consécutives sensibles à la casse sont localisées par une recherche de caractères unique.

Les jokers octets enregistrent également uniquement la position du dernier joker de longueur variable, mais le repli peut entraîner des comparaisons répétées du suffixe du motif, ce qui augmente le temps d'exécution pour les motifs longs ou les entrées répétitives.

Les deux méthodes sont conçues pour des motifs et des textes courts. Lorsqu'un même motif doit être appliqué à plusieurs reprises sur un texte très long, il convient plutôt d'utiliser un index inversé ou des expressions régulières précompilées.
