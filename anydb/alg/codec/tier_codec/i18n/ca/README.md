# tier_codec

Biblioteca de codificació/descodificació amb compressió per capes per a motors d'emmagatzematge d'un sol nucli. Segons les característiques d'entrada i la capa d'emmagatzematge, selecciona la conservació sense canvis, la compressió LZ4 o la compressió Zstd.

## Característiques principals

- `LocalTierCodec` només es pot utilitzar al fil que l'ha creat. En el primer préstec, `with_local_tier_codec` crea a la pila un codificador/descodificador alineat, que es reutilitza en els préstecs posteriors del mateix fil i s'allibera quan el fil finalitza. Els préstecs niats retornen `CodecBusy`. La descodificació de fotogrames bruts no requereix inicialitzar el codificador/descodificador.
- Bypass de signatures i filtre ràpid d'alta entropia: identifica automàticament les signatures de continguts ja comprimits com JPEG, PNG, WebP, MP4, HEIC, GZIP i ZSTD i els salta directament; per a blocs d'entrada grans, mostra una mostra i n'analitza la distribució estadística amb FearlessSIMD; admet la transmissió transparent de inherited_high_entropy per evitar reexploracions.
- Reducció i mesures de seguretat: si el guany de compressió és inferior al 3,125 % o l'entrada és massa petita, es reverteix automàticament a Raw; es valida estrictament el límit de descompressió i la finestra de descodificació per prevenir bombes de descompressió.

## Exemple d'ús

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
