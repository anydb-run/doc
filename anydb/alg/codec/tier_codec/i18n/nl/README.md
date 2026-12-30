# tier_codec

Een gelaagde compressie- en coderingsbibliotheek voor single-core storage-engines. Op basis van de kenmerken van de invoer en de opslaglaag wordt gekozen voor ongewijzigde opslag, LZ4- of Zstd-compressie.

## Kernkenmerken

- `LocalTierCodec` kan alleen worden gebruikt op de thread waarop het is aangemaakt. Bij de eerste lening via `with_local_tier_codec` wordt een uitgelijnde codec op de heap aangemaakt; deze wordt op dezelfde thread hergebruikt en vrijgegeven wanneer de thread eindigt. Geneste leningen retourneren `CodecBusy`. Voor het decoderen van ruwe frames is geen initialisatie van een codec nodig.
- Magic numbers en snelle screening op hoge entropie: herkent automatisch reeds gecomprimeerde magic numbers zoals JPEG, PNG, WebP, MP4, HEIC, GZIP en ZSTD en bypass deze direct; voor grote invoerblokken wordt met FearlessSIMD een steekproef van de verdeling genomen, en inherited_high_entropy kan transparant worden doorgegeven om herhaalde detectie te voorkomen.
- Opbrengst en veiligheidsmarges: bij een compressiewinst van minder dan ongeveer 3,125% of bij te kleine invoer wordt automatisch teruggevallen op Raw; decompressielimieten en decoderingsvensters worden strikt gevalideerd om decompressie-bommen te voorkomen.

## Gebruiksvoorbeeld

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
