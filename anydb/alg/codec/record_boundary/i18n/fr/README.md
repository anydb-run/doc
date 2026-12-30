# Balayage des limites d'enregistrements inter-blocs

Localise des enregistrements complets dans un flux d'octets découpé arbitrairement. Le balayeur conserve les états de début de champ, de citation et d'échappement, sans conserver l'entrée ni allouer de mémoire. Adapté à la lecture par blocs de texte délimité ou à l'envoi ligne par ligne d'enregistrements déjà encodés.

## Utilisation

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` reçoit successivement le séparateur, le guillemet et le caractère d'échappement. Seul un guillemet en début de champ active le mode citation. Lorsque le guillemet et le caractère d'échappement sont identiques, deux guillemets consécutifs représentent un guillemet littéral. Cette détection fonctionne correctement même lorsque ces deux octets appartiennent à des blocs de données distincts. `Scanner::text` saute l'octet suivant un caractère d'échappement.

`feed` ne reçoit que la partie non encore balayée. La longueur retournée est calculée à partir du début de la tranche courante et inclut le saut de ligne final. Lorsqu'une frontière est atteinte, l'état est réinitialisé automatiquement ; le reste de la tranche peut être transmis ultérieurement. Un retour de `None` indique que le bloc courant est épuisé ; l'état est conservé pour le bloc suivant. Appelez `reset` pour abandonner l'enregistrement en cours.

`split` emprunte directement les enregistrements présents dans le tampon complet, en conservant la fin de ligne ainsi que le dernier segment sans saut de ligne. Il se contente de délimiter les frontières. La décision d'accepter ou non des guillemets incomplets en fin d'entrée, ainsi que la manière de signaler les erreurs de champ, incombe à l'analyseur de niveau supérieur.
