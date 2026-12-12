# anydb_frame

Adaptacyjne ramki kompresyjne zapewniające kodowanie LZ4 z weryfikacją integralności CRC32 dla rekordów, stron oraz plików przepełnienia.

Krótkie i niekompresowalne obciążenia są zachowywane bez zmian; ramka jest dodawana tylko wtedy, gdy kompresja faktycznie przynosi korzyść. Nagłówek ramki zapisuje oryginalną długość oraz sumę kontrolną IEEE CRC-32; podczas rozpakowywania jednolicie weryfikowane są sygnatura, wersja, długość i suma kontrolna, co pozwala wykryć obcięcie lub uszkodzenie. Domyślny górny limit rozmiaru wyniku dekompresji wynosi 64 MiB.

## Użycie

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Spakowanie");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Rozpakowanie") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Kompresowalne obciążenia powodują dodanie ramki"),
}
```

Przy częstych wywołaniach można ponownie wykorzystać ten sam bufor:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Spakowanie");
```

## Interfejs

- `Frame::pack_adaptive`: krótkie i niekompresowalne obciążenia są zwracane bez zmian; oryginalne obciążenia zaczynające się od sygnatury ramki zawsze są pakowane do ramki, co gwarantuje rozróżnienie obu form.
- `Frame::pack_adaptive_into`: zapisuje do bufora wywołującego i wykorzystuje osobny bufor `scratch` do ponownego użycia; przy kolejnej kompresji danych o tym samym rozmiarze bufor nie jest ponownie zerowany.
- `Frame::unpack`: dane bez ramki są zwracane jako pożyczony fragment; dane z ramką są dekompresowane i zwracane jako własny bufor bajtów.
