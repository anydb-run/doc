# tier_codec

Bibliothèque de compression/décompression hiérarchisée pour moteur de stockage monocœur. Sélectionne l'enregistrement brut, la compression LZ4 ou Zstd selon les caractéristiques d'entrée et la couche de stockage.

## Fonctionnalités principales

- `LocalTierCodec` ne peut être utilisé que sur le thread qui l'a créé. Lors du premier emprunt, `with_local_tier_codec` crée sur le tas un codec aligné, réutilisé ensuite sur le même thread et libéré à la sortie du thread. Un emprunt imbriqué renvoie `CodecBusy`. Le décodage d'une trame brute ne nécessite pas d'initialiser le codec.
- Signatures et filtrage rapide de haute entropie : identification automatique et contournement direct des signatures déjà compressées (JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD, etc.) ; pour les gros blocs d'entrée, échantillonnage et analyse statistique de distribution via FearlessSIMD, avec prise en charge de la transmission transparente de inherited_high_entropy afin d'éviter les détections redondantes.
- Rendement et garde-fous : retour automatique à Raw si le taux de compression est inférieur à environ 3,125 % ou si l'entrée est trop petite ; vérification stricte des limites de décompression et de la fenêtre de décodage pour prévenir les bombes de décompression.

## Exemple d'utilisation

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
