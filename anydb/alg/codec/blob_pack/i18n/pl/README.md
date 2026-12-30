# blob_pack

Niezmodyfikowalna biblioteka pakowanych woluminów do obiektowego magazynu masowych małych plików i dzienników klucz–wartość; czysto bezpieczna implementacja w Rust z obsługą `no_std`. W połączeniu z [ptr_mph](https://crates.io/crates/ptr_mph) i [eliasfano](https://crates.io/crates/eliasfano) buduje kompaktowe indeksy ogonowe, zapewniając integralność i zero fałszywych trafień przy pojedynczym odczycie zakresowym dzięki podwójnemu CRC32C.

Łączy tysiące małych plików na granicach wyrównania w woluminy pakowane tylko do odczytu, eliminując ogromny koszt inode w podległym systemie plików i zapewniając czysto bezstanowy planer wyboru woluminów do odzyskiwania amplifikowanej przestrzeni.

## Funkcje

- Wyrównywane dołączanie: `PackBuilder` obsługuje wyrównanie do potęg liczby 2 w zakresie od 64 B do 64 KiB, inkapsulując numer sekwencji, długość i nagłówek kontrolny CRC32C dla każdego wpisu
- Kompaktowy indeks ogonowy: ponowne użycie minimalnej funkcji haszującej z [ptr_mph](https://crates.io/crates/ptr_mph) i kodowania monotonicznych przesunięć z [eliasfano](https://crates.io/crates/eliasfano), w połączeniu z 48-bajtowym `PackTrailer` i podwójnym CRC32C w wariancie slicing-by-8
- Zero fałszywych trafień przy pojedynczym odczycie zakresowym: `PackIndexRef::locate` oraz wektorowy interfejs `locate_batch` zwracają kandydujący zakres odczytu w czasie stałym; `decode_needle_record` ściśle weryfikuje numer sekwencji, długość i CRC32C – nieistniejące klucze nie generują fałszywych trafień
- Widok woluminu bez kopiowania: `PackView` zapewnia odczyt po numerze sekwencji oraz iterator sekwencyjnej weryfikacji
- Deterministyczne planowanie odzyskiwania: `CompactionPicker` wybiera woluminy w budżecie IO według rosnącego współczynnika przeżycia, malejącej liczby odzyskiwalnych bajtów i rosnącego numeru woluminu
- Implementacja bez żadnego `unsafe`; obsługuje `no_std` z `alloc`

## Przykłady użycia

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakowanie małych obiektów z wyrównaniem do 64 B.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Zapytania do widoku woluminu bez kopiowania w pamięci.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Symulacja pojedynczego odczytu zakresowego zdalnego na podstawie bloku ogonowego i indeksu.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministyczny wybór pakowanych woluminów do odzyskiwania i kompaktacji.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Opis interfejsu

- `PackBuilder`: dołącza małe obiekty i generuje niezmodyfikowalny ciąg bajtów zawierający treść, indeks ogonowy i blok ogonowy
- `PackTrailer`: koder i dekoder 48-bajtowego stałego bloku ogonowego; weryfikuje liczbę magiczną, wersję, bity zarezerwowane, wyrównanie i CRC32C
- `PackIndexRef`: widok bez kopiowania pożyczający wyłącznie blok ogonowy i indeks ogonowy; zapewnia `locate` oraz `span_at_phys`
- `PackView` i `PackIter`: widok bez kopiowania całego pakowanego woluminu oraz iterator sekwencyjnej weryfikacji
- `decode_needle_record`: weryfikacja numeru sekwencji, długości i CRC32C zwróconego przy pojedynczym odczycie zakresowym zdalnym
- `CompactionPicker`, `CompactionPolicy` i `PackStat`: bezstanowy planer wyboru woluminów do odzyskiwania
- `Error`: enumeracja błędów budowania, parsowania i weryfikacji; implementuje `Display` oraz `core::error::Error`
