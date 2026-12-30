# Codage et décodage textuel des champs binaires

Lecture du texte hexadécimal et des échappements anciens des champs binaires PostgreSQL. Pour les entrées ordinaires, la tranche d'origine est directement réutilisée ; pour les entrées avec échappements, le tampon de l'appelant est réutilisé. Lors de l'envoi de valeurs via le protocole binaire, les octets d'origine peuvent être transmis directement.

## Utilisation

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` ajoute à un tampon existant un texte hexadécimal en minuscules précédé de `\x`. `encode` renvoie une nouvelle chaîne. Lorsqu'aucun préfixe n'est requis, `write_hex` ou `encode_hex` peuvent être utilisés. Pour ajouter à une chaîne existante des nombres sans préfixe, utilisez `append_hex`.

`decode` accepte les préfixes `\x` ou `\X` et exige que chaque octet corresponde à deux chiffres hexadécimaux consécutifs, sans ignorer les espaces blancs. En l'absence de préfixe, deux antislashs représentent un seul antislash ; les échappements octaux sur trois chiffres doivent se situer entre `\000` et `\377`. En cas d'erreur, le contenu temporaire est vidé tout en conservant la capacité allouée.

Utilisez `decode_owned` lorsque le résultat doit être détenu indépendamment. Pour traiter uniquement des nombres hexadécimaux sans préfixe, utilisez `decode_hex`. Les tableaux et les fichiers importés peuvent déjà avoir subi un traitement des échappements externes ; l'appelant doit d'abord déterminer la couche d'encodage du champ concerné.

Pour afficher du texte hexadécimal sans préfixe vers un fichier ou un terminal, `write_hex_to` effectue le codage par lots sur la pile, en écrivant au maximum 512 octets à chaque fois ; toute erreur d'écriture entraîne un retour immédiat. Pour l'analyse, lorsque seuls des échappements d'un ou deux chiffres hexadécimaux sont autorisés, utilisez `hex_digit` pour lire un seul caractère, en majuscules ou en minuscules.
