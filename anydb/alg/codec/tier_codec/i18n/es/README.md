# tier_codec

Biblioteca de codificación y decodificación con compresión por niveles para motores de almacenamiento de un solo núcleo. Selecciona entre almacenamiento sin cambios, compresión LZ4 o Zstd según las características de entrada y la capa de almacenamiento.

## Características principales

- `LocalTierCodec` solo puede usarse en el hilo en el que se creó. La primera vez que `with_local_tier_codec` realiza un préstamo, crea en el montón un codificador y decodificador alineado; los usos posteriores en el mismo hilo lo reutilizan, y se libera al salir el hilo. Un préstamo anidado devuelve `CodecBusy`. La decodificación de fotogramas brutos no requiere inicializar el codificador y decodificador.
- Magic numbers y detección rápida de alta entropía: identifica automáticamente los magic numbers de formatos ya comprimidos como JPEG, PNG, WebP, MP4, HEIC, GZIP y ZSTD y los omite directamente; para bloques grandes de entrada, muestrea la distribución estadística mediante FearlessSIMD y permite la transmisión transparente de inherited_high_entropy para evitar nuevas detecciones.
- Beneficios y salvaguardas: si la tasa de compresión es inferior a aproximadamente el 3,125 % o la entrada es demasiado pequeña, se vuelve automáticamente a Raw; se valida estrictamente el límite de descompresión y la ventana de decodificación para prevenir bombas de descompresión.

## Ejemplo de uso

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
