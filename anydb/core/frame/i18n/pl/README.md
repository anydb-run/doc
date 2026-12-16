# anydb_frame

Adaptacyjne ramki kompresyjne, zapewniające kodowanie LZ4 z kontrolami integralności CRC32 dla rekordów, stron i plików przepełnienia.

Krótkie ładunki oraz ładunki niekompresowalne są przechowywane bez zmian; ramka jest dodawana tylko wtedy, gdy kompresja faktycznie przynosi korzyść. Nagłówek ramki zapisuje oryginalną długość oraz sumę kontrolną IEEE CRC-32. Podczas rozpakowywania weryfikowane są numer magiczny, wersja, długość oraz suma kontrolna, co pozwala wykryć obcięcie i uszkodzenie danych. Domyślny maksymalny rozmiar danych po dekompresji wynosi 64 MiB.

## Użycie

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

W przypadku wywołań o wysokiej częstotliwości należy ponownie wykorzystać ten sam bufor:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfejs

- `Frame::pack_adaptive`: Krótkie ładunki oraz ładunki niekompresowalne są zwracane bez zmian; surowe ładunki rozpoczynające się od numeru magicznego ramki są zawsze pakowane w ramkę, co zapewnia rozróżnienie obu form.
- `Frame::pack_adaptive_into`: Zapisuje dane do bufora wywołującego i ponownie wykorzystuje bufor kompresji za pomocą osobnego bufora `scratch`; przy wielokrotnej kompresji danych o tym samym rozmiarze bufor nie jest ponownie zerowany.
- `Frame::unpack`: Dane bez ramek są zwracane bezpośrednio jako dane pożyczone; dane w ramce są dekompresowane i zwracane jako własne bajty.
