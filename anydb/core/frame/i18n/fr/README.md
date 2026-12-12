# anydb_frame

Trames de compression adaptative, fournissant un encodage LZ4 avec vérification d'intégrité CRC32 pour les enregistrements, les pages et les fichiers de débordement.

Les charges courtes et non compressibles sont conservées telles quelles ; une trame n'est ajoutée que si la compression apporte un réel avantage. L'en-tête de trame enregistre la longueur originale et le CRC-32 IEEE. Lors du dépaquetage, le nombre magique, la version, la longueur et la somme de contrôle sont systématiquement vérifiés, permettant de détecter les troncatures et les corruptions. La limite par défaut du résultat décompressé est de 64 MiB.

## Utilisation

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Paquetage");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Dépaquetage") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Les charges compressibles génèrent une trame"),
}
```

Pour les appels fréquents, le même tampon peut être réutilisé :

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Paquetage");
```

## Interfaces

- `Frame::pack_adaptive` : les charges courtes et non compressibles sont renvoyées telles quelles ; toute charge originale commençant par le nombre magique d'une trame est systématiquement enveloppée dans une trame, garantissant la distinction entre les deux formats.
- `Frame::pack_adaptive_into` : écrit dans le tampon fourni par l'appelant et réutilise le tampon de compression via un `scratch` distinct ; lors de compressions successives de la même taille, le tampon n'est plus réinitialisé.
- `Frame::unpack` : pour une entrée sans trame, le contenu est directement emprunté ; pour une entrée avec trame, le résultat décompressé est renvoyé sous forme de ses propres octets.
