# tier_codec

Vrstvená kompresná a dekompresná knižnica určená pre jednojadrové úložné enginy. Podľa vstupných charakteristík a úrovne úložiska volí medzi uložením bez zmeny, kompresiou LZ4 alebo Zstd.

## Hlavné vlastnosti

- `LocalTierCodec` možno používať iba vo vlákne, v ktorom bol vytvorený. `with_local_tier_codec` pri prvom požičaní vytvorí na halde zarovnaný kodek, ktorý sa v tom istom vlákne následne opätovne používa a pri ukončení vlákna sa uvoľní. Vnorené požičanie vráti `CodecBusy`. Dekódovanie pôvodných snímok nevyžaduje inicializáciu kodeku.
- Magické čísla a rýchle detekovanie vysokej entropie: automaticky rozpozná už komprimované magické čísla JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD atď. a priamo ich obchádza; pre veľké vstupy vykonáva odber vzoriek pomocou štatistického rozloženia FearlessSIMD, podporuje priamy prenos inherited_high_entropy, aby sa vyhol opakovanému skenovaniu.
- Úžitok a bezpečnostné zábrany: ak úspora po kompresii dosiahne menej ako približne 3,125 % alebo je vstup príliš malý, automaticky sa prechádza na Raw; prísne overuje hornú hranicu dekompresie a dekódovacie okno s cieľom zabrániť bombám pri dekompresii.

## Ukážka použitia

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
