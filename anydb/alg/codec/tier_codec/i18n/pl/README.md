# tier_codec

Biblioteka warstwowego kodowania i dekodowania kompresji dla silników pamięci jednordzeniowych. W zależności od cech danych wejściowych i warstwy pamięci wybiera zapis bez zmian, kompresję LZ4 lub Zstd.

## Główne cechy

- `LocalTierCodec` może być używany wyłącznie w wątku, w którym został utworzony. `with_local_tier_codec` przy pierwszym pożyczeniu tworzy na stercie wyrównany kodek, który jest następnie ponownie wykorzystywany w tym samym wątku i zwalniany przy jego zakończeniu. Zagnieżdżone pożyczenie zwraca `CodecBusy`. Dekodowanie surowych ramek nie wymaga inicjalizacji kodeka.
- Znaki magiczne i szybki przesiew wysokiej entropii: automatyczne rozpoznawanie znaków magicznych skompresowanych formatów (JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD) z bezpośrednim omijaniem; próbkowanie dużych wejść z użyciem rozkładu statystycznego FearlessSIMD; wsparcie dla przekazywania inherited_high_entropy w celu uniknięcia ponownego wykrywania.
- Korzyści i zabezpieczenia: automatyczne cofnięcie do Raw, gdy stopień kompresji jest niższy niż ok. 3,125% lub wejście jest zbyt małe; ścisła walidacja limitu dekompresji i okna dekodowania w celu zapobiegania bombom dekompresji.

## Przykład użycia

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
