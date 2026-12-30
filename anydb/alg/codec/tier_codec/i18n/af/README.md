# tier_codec

'n Gelaagde kompressie- en dekompressiebiblioteek vir enkelkern-bergingenjins. Op grond van die insetkenmerke en die bergingslaag word gekies tussen onveranderde bewaring, LZ4- of Zstd-kompressie.

## Kernkenmerke

- `LocalTierCodec` kan slegs op die draad gebruik word waarop dit geskep is. `with_local_tier_codec` skep by die eerste lening 'n uitgelijnde kodeerder/dekodeerder op die hoop; dit word daarna op dieselfde draad hergebruik en vrygestel wanneer die draad beëindig. Geneste lenings gee `CodecBusy` terug. Die dekodering van rou rame vereis geen initialisering van die kodeerder/dekodeerder nie.
- Magic-nummers en hoë-entropie-snelkeuring: Herken outomaties reeds gekompresseerde magic-nummers soos JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD ens. en omseil hulle direk; steekproef groot invoervolumes met FearlessSIMD-standaardverdeling en ondersteun die deurgawe van inherited_high_entropy om herhaalde ondersoeke te vermy.
- Voordeel- en veiligheidsbeperkings: Val outomaties terug op Raw wanneer die kompresieverhouding minder as ongeveer 3.125% is of die invoer te klein is; valideer streng die maksimum dekompressiegrootte en dekodeervenster om dekompressiebomme te voorkom.

## Gebruiksdemonstrasie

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
