# Encodage et décodage binaire des nombres décimaux

Convertit entre le format numérique binaire de PostgreSQL et les coefficients décimaux. Seul le contenu du champ est lu et écrit ; le préfixe de longueur est géré par l'appelant. Les coefficients entiers courants sont regroupés directement sur la pile, le décodage emprunte l'entrée, et une chaîne décimale n'est construite que lorsque la valeur dépasse la plage des entiers.

Ce paquet traite `NUMERIC`. Les dates, heures et intervalles sont traités par [pg_temporal_wire](../../../pg_temporal_wire) dans le même espace de travail. La conversion des types de base de données et le mappage des erreurs de protocole restent dans `db/pg/proto`.

## Utilisation

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Le coefficient multiplié par dix élevé à la puissance négative de l'échelle donne la valeur réelle. `write_i128` accepte une échelle non négative, `write_coefficient` accepte une chaîne d'entiers décimaux avec signe optionnel et prend aussi en charge les échelles négatives. `Special::write` écrit une valeur non numérique ou les infinis positif et négatif. L'écriture s'ajoute au tampon existant ; en cas de paramètres invalides, le contenu d'origine est conservé.

`Numeric::decode` valide l'intégralité des données et renvoie le coefficient entier et l'échelle, le texte décimal exact ou une valeur spéciale. L'échelle d'affichage est au maximum de 16383, le poids est un entier court signé, le nombre de groupes est un entier court non signé. Les octets superflus, les groupes illégaux et les chiffres non nuls dépassant la précision d'affichage génèrent tous une erreur.
