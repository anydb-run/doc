# tier_codec

Bibliotecă de codare/decodare cu compresie stratificată pentru motoare de stocare pe un singur nucleu. În funcție de caracteristicile datelor de intrare și de stratul de stocare, alege stocarea nemodificată, compresia LZ4 sau Zstd.

## Caracteristici principale

- `LocalTierCodec` poate fi utilizat doar pe firul de execuție pe care a fost creat. La prima împrumutare, `with_local_tier_codec` creează pe heap un codificator/decodificator aliniat, care este reutilizat ulterior pe același fir de execuție și eliberat la ieșirea din acesta. Împrumuturile imbricate returnează `CodecBusy`. Decodarea cadrelor brute nu necesită inițializarea codificatorului/decodificatorului.
- Magic numbers și filtrare rapidă a entropiei ridicate: identifică automat magic numbers ale datelor deja comprimate (JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD etc.) și le ocolește direct; pentru blocuri mari de intrare, eșantionează distribuția statistică folosind FearlessSIMD; suportă transmiterea transparentă a inherited_high_entropy pentru a evita redetectarea.
- Randament și mecanisme de siguranță: dacă rata de compresie este sub aproximativ 3,125% sau intrarea este prea mică, revine automat la Raw; validează strict limitele de decompresie și fereastra de decodare pentru a preveni bombele de decompresie.

## Exemplu de utilizare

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
