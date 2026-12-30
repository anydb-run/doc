# tier_codec

Et bibliotek til lagdelt komprimering og kodning til enkeltkernede lagerenheder. Ud fra inputkarakteristika og lagerniveau vælges enten ukomprimeret lagring, LZ4- eller Zstd-komprimering.

## Hovedfunktioner

- `LocalTierCodec` kan kun bruges på den tråd, der oprettede den. Ved første lån med `with_local_tier_codec` oprettes en justeret codec på heapen; den genbruges efterfølgende på samme tråd og frigives, når tråden afsluttes. Indlejrede lån returnerer `CodecBusy`. Afkodning af rå frames kræver ikke initialisering af en codec.
- Magic-numre og hurtig screening af høj entropi: Identificerer automatisk komprimerede magic-numre som JPEG, PNG, WebP, MP4, HEIC, GZIP og ZSTD og bypasser dem direkte. For store inputs bruges FearlessSIMD til statistisk prøvetagning af fordeling, med understøttelse af videreformidling af inherited_high_entropy for at undgå gentagen detektion.
- Gevinster og sikkerhedsrelæer: Hvis komprimeringsraten er under ca. 3,125 % eller inputtet er for lille, falder den automatisk tilbage til Raw. Dekompressionsgrænser og afkodningsvinduer valideres strengt for at forhindre decompression-bombs.

## Brugsdemonstration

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
