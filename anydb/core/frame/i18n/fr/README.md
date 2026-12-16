# anydb_frame

Trames de compression adaptative, offrant un encodage LZ4 avec des contrôles d'intégrité CRC32 pour les enregistrements, les pages et les fichiers de débordement.

Les charges utiles courtes et non compressibles sont stockées telles quelles ; une trame n'est ajoutée que lorsque la compression apporte réellement un avantage. L'en-tête de la trame enregistre la longueur originale et le CRC-32 IEEE. Lors du dépaquetage, le nombre magique, la version, la longueur et la somme de contrôle sont tous vérifiés, permettant de détecter les troncatures et les corruptions. La valeur maximale par défaut pour la sortie décompressée est de 64 MiB.

## Utilisation

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Pour les appels à haute fréquence, réutilisez le même tampon :

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interface

- `Frame::pack_adaptive` : Les charges utiles courtes et non compressibles sont renvoyées telles quelles ; les charges utiles brutes commençant par le nombre magique de la trame sont toujours encapsulées dans une trame, garantissant que les deux formes peuvent être distinguées.
- `Frame::pack_adaptive_into` : Écrit dans le tampon de l'appelant et réutilise le tampon de compression via un tampon `scratch` distinct ; lors de la compression répétée de données de même taille, le tampon n'est plus remis à zéro.
- `Frame::unpack` : Les données non encapsulées dans une trame sont directement empruntées ; les données encapsulées dans une trame sont décompressées et renvoyées sous forme d'octets propriétaires.
