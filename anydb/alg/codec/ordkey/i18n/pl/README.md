# ordkey

Biblioteka bijektywnego kodowania krotek kluczy zachowującego porządek, przeznaczona dla silników przechowywania, warstwy indeksów i metadanych obiektów; obsługuje `no_std` oraz czysto bezpieczny Rust, wykorzystując [fearless_simd](https://crates.io/crates/fearless_simd) do przyspieszenia skanowania zerowych bajtów i negacji bitowej.

Spełnia iniektywność, swobodność prefiksową oraz ścisły izomorfizm zachowujący porządek; dowolne połączenie krotek można jednoznacznie i odwracalnie zdekodować, bez heurystycznych separatorów ani domniemywania obcięcia.

## Właściwości

- Mapowanie liczb o stałej szerokości do pełnego porządku: obejmuje liczby całkowite bez znaku, liczby całkowite ze znakiem z odwróconym bitem znaku, liczby zmiennoprzecinkowe IEEE-754 w pełnym porządku oraz wartości logiczne; obsługuje również warianty w ścisłym porządku malejącym z negacją bitową
- Kodowanie zmiennobajtowe z transformacją zera: w porządku rosnącym bajt `0x00` jest transformowany na `0x00 0xFF` i zakończony sekwencją `0x00 0x00`; dla danych nie zawierających zerowych bajtów narzut wynosi zaledwie 2 bajty, a w porządku malejącym stosuje się dokładny dopełnienie bitowy
- Dokładna górna granica prefiksu: `prefix_end` i `bytes_prefix_bounds` obliczają minimalną wzajemnie wykluczającą się górną granicę; dla danych składających się wyłącznie z `0xFF` zwracane jest jawne `None`, aby uniknąć cichego przepełnienia
- Ściśle znormalizowane dekodowanie: `KeyCursor` oraz dekoder bajtowy odrzucają obcięcia, nieprawidłowe transformacje, nieprawidłowe wartości logiczne i resztkowe bajty na końcu
- Implementacja bez `unsafe`, działająca w środowisku `no_std` z `alloc`

## Przykład użycia

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodowanie złożonej krotki wersji obiektu: (etykieta domeny, numer wiadra, klucz obiektu, znacznik czasu w porządku malejącym).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Obliczanie dokładnego półotwartego przedziału prefiksu, wspierające skanowanie pomijające separatory.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Opis interfejsu

- `KeyEncoder`: łańcuchowy koder krotek; obsługuje warianty podstawowych typów w porządku rosnącym i malejącym, a także zapisywanie bajtów kończących i prefiksów bez bajtu kończącego
- `KeySink`: abstrakcja wyjścia kodera; domyślna implementacja to `Vec<u8>`
- `KeyCursor`: dekoderek sekwencyjny bez kopiowania; metoda `finish` ściśle weryfikuje brak resztkowych bajtów na końcu
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: niezależne funkcje kodowania i dekodowania pól bajtowych
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkcje do obliczania dokładnej górnej granicy prefiksu półotwartego, inkrementacji w miejscu, bezpośredniego następnika oraz przedziałów
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkcje kodowania i dekodowania tablic o stałej długości bez alokacji
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: pomocnicze funkcje wektorowego skanowania bajtów i negacji bitowej
- `Error`: wyliczenie błędów kodowania i dekodowania; implementuje `Display` oraz `core::error::Error`
