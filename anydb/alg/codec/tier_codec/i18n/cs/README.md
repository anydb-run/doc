# tier_codec

Knihovna vrstveného kompresního a dekompresního kodeku pro jednojádrové úložné enginy. Podle charakteristik vstupu a úrovně úložiště volí mezi uložením beze změny, kompresí LZ4 nebo kompresí Zstd.

## Klíčové vlastnosti

- `LocalTierCodec` lze používat pouze ve vlákně, ve kterém byl vytvořen. `with_local_tier_codec` při prvním zapůjčení vytvoří na haldě zarovnaný kodek, ve stejném vlákně se pak znovu využívá a po ukončení vlákna se uvolní. Vnořené zapůjčení vrací `CodecBusy`. Dekomprese původních snímků nevyžaduje inicializaci kodeku.
- Magic number a rychlý odhad vysoké entropie: automaticky rozpoznává již komprimované magic number (JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD apod.) a přímo je obchází; u velkých vstupů provádí vzorkování statistického rozdělení pomocí FearlessSIMD a podporuje přímé přenesení inherited_high_entropy, aby se předešlo opakovanému průzkumu.
- Úspory a bezpečnostní zábrany: při kompresním poměru nižším než přibližně 3,125 % nebo příliš malém vstupu se automaticky přechází na Raw; přísně ověřuje horní mez dekomprese a dekódovací okno, aby zabránilo dekompresečním bombám.

## Ukázka použití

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
