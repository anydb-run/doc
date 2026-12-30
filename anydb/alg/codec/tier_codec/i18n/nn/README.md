# tier_codec

Lagdelt komprimerings- og dekodingsbibliotek for ein-kjerne lagringsmotorar. Vel uendra lagring, LZ4 eller Zstd-komprimering basert på inndataeigenskapar og lagringsnivået.

## Hovudfunksjonar

- `LocalTierCodec` kan berre brukast på tråden som oppretta det. `with_local_tier_codec` opprettar ein justert kodek på haugen ved første lån; same tråd brukar han på nytt seinare, og han blir frigjord når tråden avsluttar. Nøsta lån returnerer `CodecBusy`. Dekoding av råe rammer krev ikkje initialisering av kodeken.
- Magiske tal og rask høg-entropi-filtering: Identifiserer automatisk magiske tal for komprimerte format som JPEG, PNG, WebP, MP4, HEIC, GZIP og ZSTD og bypassar dei direkte. For store inndata samplar han statistisk fordeling med FearlessSIMD, og stuttar gjennomsending av inherited_high_entropy for å unngå gjentakande undersøking.
- Gevinst og tryggleiksgrenser: Dersom komprimeringsgraden er under om lag 3,125 %, eller inndataa er for små, går han automatisk tilbake til Raw. Dekodingsgrenser og dekodingsvindauge blir strengt kontrollerte for å hindre dekomprimeringsbomber.

## Brukardemonstrasjon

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
