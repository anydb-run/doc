# vacuum_filter

Dynamisk Vacuum Filter som stödjer skrivningar, sökningar och raderingar under hög last, avsedd för `no_std` och portabel vektorisering.

Baserad på Alternate Range-adressering och symmetrisk involution från Wang & Zhou (VLDB), stödjer hög slotutnyttjning samtidigt som lokalitet bevaras. Vid överskridande av eviktningskedjegränsen genomförs fullständig återgång av alla ersättningar i omvänd ordning och `Error::Full` returneras, vilket säkerställer att inskrivna nycklar inte går förlorade.

Erbjuder `Vf8` och `Vf16` med olika fingeravtrycksbreddar, båda med inbyggd vektoriserad bucket-matchningskärna utan `unsafe`; i `no_std`-miljö används automatiskt målplattformens baslinjebackend.

${ ./bench.md }

## Användning

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Radera en nyckel, de övriga inskrivna nycklarna förblir åtkomliga.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Partitionsökning återanvänder förberäknade hashvärden och använder interlecerad vektoriserad matchning.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 minskar andelen falskpositiva, gränssnittet förblir symmetriskt med Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Gränssnitt

`Vf8` och `Vf16` exponerar en symmetrisk metoduppsättning:

- `with_capacity(item_n)`: Allokera bucket-array efter målkapacitet, hanterar automatiskt tom kapacitet och gränsfall för mycket liten kapacitet.
- `insert_hash(hash)` / `insert_key(key)`: Skriver in ett förberäknat hashvärde eller en rå nyckel; när eviktningsgränsen överskrids genomförs fullständig återgång och `Error::Full` returneras.
- `contains_hash(hash)` / `contains_key(key)`: Parallell matchning av fingeravtrycksslot i primär- och reservbucket.
- `contains_batch(hash_li, out)`: Batchsökning baserad på den gemensamma prefixet mellan in- och utmatningssektioner.
- `delete_hash(hash)` / `delete_key(key)`: Tar bort en matchande kopia av fingeravtrycket och returnerar om raderingen lyckades.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Läser av aktuellt tillstånd och fingeravtryckens lagringskostnad.
- `clear()`: Rensar alla slot och bevarar allokerat minne.

## Feltyper

- `Error::Full`: Eviktningsgränsen har nåtts, inskrivning kan inte fortsätta, all återgång har genomförts.
- `Error::CapacityOverflow`: Kapacitetsberäkningen överskrider det adresserbara minnesområdet.

## Funktioner och beroenden

`std`-funktionen är aktiverad som standard för att möjliggöra körtidsvektorisering av instruktdispatch; när standardfunktioner är inaktiverade beror modulen enbart på `alloc`.

- [ihash](https://crates.io/crates/ihash): Hashberäkning av råa nycklar.
- [fearless_simd](https://crates.io/crates/fearless_simd): Säker portabel vektoriserad matchning.
