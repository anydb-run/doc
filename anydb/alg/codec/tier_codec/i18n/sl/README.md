# tier_codec

Knjižnica za hierarhijsko stiskanje in dekodiranje za enojedrne shrambne mehanizme. Glede na značilnosti vhoda in raven shrambe izbere ohranitev brez sprememb, stiskanje LZ4 ali Zstd.

## Glavne značilnosti

- `LocalTierCodec` je mogoče uporabljati samo v vlaknu, v katerem je bil ustvarjen. `with_local_tier_codec` ob prvi izposoji na kupu ustvari poravnani kodek, ki ga isto vlakno pozneje ponovno uporabi, ob izstopu vlaka pa ga sprosti. Gnezdana izposoja vrne `CodecBusy`. Dekodiranje izvirnih okvirov ne zahteva inicializacije kodeka.
- Magic numbers in hitri pregled visoke entropije: samodejno prepozna že stisnjene identifikatorje JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD itd. in jih neposredno preskoči; za velike vhodne bloke uporablja FearlessSIMD za statistično analizo porazdelitve na podlagi vzorčenja ter omogoča prenos inherited_high_entropy za izogibanje ponovnemu pregledu.
- Učinki in varnostne omejitve: če je stopnja stiskanja manjša od približno 3,125 % ali je vhod premajhen, se samodejno povrne na surov način; strogo preverja zgornje meje razširjanja in dekodiralska okna, da prepreči dekompresijske bombe.

## Demo uporabe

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
