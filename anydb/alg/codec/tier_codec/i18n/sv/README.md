# tier_codec

Ett lagerbaserat komprimerings- och avkodningsbibliotek för enkelkärniga lagringsmotorer. Beroende på indatans egenskaper och lagringslagret väljs oförändrad lagring, LZ4- eller Zstd-komprimering.

## Huvudfunktioner

- `LocalTierCodec` kan endast användas i den tråd där den skapades. Vid första lånet i `with_local_tier_codec` skapas en justerad kodare/avkodare på heapen, som sedan återanvänds av samma tråd; den frigörs när tråden avslutas. Nästlade lån returnerar `CodecBusy`. Avkodning av råa ramar kräver ingen initiering av kodaren/avkodaren.
- Magiska nummer och snabb screening av hög entropi: Identifierar automatiskt redan komprimerade magiska nummer som JPEG, PNG, WebP, MP4, HEIC, GZIP och ZSTD och kör en bypass direkt. För stora inmatningsblock tas stickprov med FearlessSIMD för att analysera statistisk fördelning, och inherited_high_entropy kan vidarebefordras för att undvika upprepad detektering.
- Avkastning och säkerhetsskydd: Om komprimeringsvinsten understiger cirka 3,125 % eller om inmatningen är för liten, faller systemet automatiskt tillbaka till Raw. Dekompressionsgränser och avkodningsfönster valideras strikt för att förhindra dekompressionsbomber.

## Användningsexempel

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
