# tier_codec

Et hierarkisk komprimerings- og kodekbibliotek for enkjernes lagringsmotorer. Velger mellom å lagre uendret, LZ4- eller Zstd-komprimering basert på inndataegenskapene og lagringslaget.

## Hovedfunksjoner

- `LocalTierCodec` kan bare brukes på tråden som opprettet den. Ved første lån via `with_local_tier_codec` opprettes en justert kodek på heapen, som gjenbrukes senere i samme tråd og frigjøres når tråden avsluttes. Nestet lån returnerer `CodecBusy`. Dekoding av rårammer krever ikke initialisering av kodeken.
- Filtypemerkinger og hurtigscreening for høy entropi: Gjenkjenner automatisk komprimerte filtyper som JPEG, PNG, WebP, MP4, HEIC, GZIP og ZSTD og bypasser dem direkte. For store inndata prøveveies fordelingen med FearlessSIMD, og inherited_high_entropy kan sendes videre for å unngå gjentatt screening.
- Gevinst og sikkerhetsbegrensninger: Ved en komprimeringsgevinst på under omtrent 3,125 % eller ved for små inndata tilbakestilles det automatisk til Raw. Dekompresjonsgrenser og dekodingsvinduer valideres strengt for å forhindre dekompresjonsbomber.

## Brukereksempel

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
