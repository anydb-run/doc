# tier_codec

Biblioteca de codificación/decodificación con compresión por capas para motores de almacenamento dun só núcleo. Segundo as características da entrada e a capa de almacenamento, escolle entre gardar tal cal, compresión LZ4 ou Zstd.

## Características principais

- `LocalTierCodec` só se pode usar no fío no que se creou. `with_local_tier_codec` crea no montón un codificador/decodificador aliñado no primeiro préstamo, reutilízase nos usos posteriores do mesmo fío e libérase ao saír o fío. Os préstamos aniñados devolven `CodecBusy`. A decodificación de fotogramas orixinais non precisa inicializar o codificador/decodificador.
- Identificadores de formato e selección rápida de alta entropía: identifica automaticamente e omite directamente os identificadores de formatos xa comprimidos como JPEG, PNG, WebP, MP4, HEIC, GZIP e ZSTD; para entradas grandes, realiza un muestreo mediante FearlessSIMD para analizar a distribución estatística, e permite transmitir inherited_high_entropy para evitar novas deteccións.
- Beneficios e salvagardas: se a mellora da compresión é inferior a arredor do 3,125 % ou a entrada é demasiado pequena, volve automaticamente a Raw; comproba rigorosamente os límites de descompresión e a xanela de decodificación para evitar bombas de descompresión.

## Exemplo de uso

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
