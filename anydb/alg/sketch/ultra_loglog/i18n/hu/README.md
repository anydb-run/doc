# ultra_loglog

Az `no_std` és az `alloc` rendszereket támogató UltraLogLog kardinalitásbecslő könyvtár, amely megvalósítja Otmar Ertl 2024-es VLDB-ben javasolt 8 bites regiszterkódolását és zárt alakú FGRA-becslőjét.

A regiszterek egyesítésének vektorizált gyorsításához a [fearless_simd](https://crates.io/crates/fearless_simd) könyvtárat, a standard könyvtártól független matematikai műveletekhez a [libm](https://crates.io/crates/libm) könyvtárat, alapértelmezett bájthasításhoz pedig az [ihash](https://crates.io/crates/ihash) könyvtárat használja.

## Teljesítményértékelés

Az Apple Silicon platformon közzétett build alatt futtatott benchmark tesztek tényleges eredményei a következők.

Egyesítési áteresztőképesség (vektorizált és skalár referenciamegvalósítás összehasonlítása):

- `p=10` (1024 bájtos regiszter): vektorizált `91.5 ns` (`11.19 GB/s`), skalár `941.9 ns`, gyorsulás `10.30x`
- `p=12` (4
- `p=14` (16384 byte-os regiszter): vektorizált `1488.4 ns` (`11.01 GB/s`), skaláris `26190.1 ns`, sebességnövekedés `17.60x`

Egyedi és négyúton kibontott tömeges beszúrási teljesítmény (1 millió véletlen 64 bites hash):

- `p=10`: egyedi `1.75 ns/op` (`570.5 M/s`), tömeges `1.59 ns/op` (`630.5 M/s`)
- `p=12`: egyedi `2.32 ns/op` (`431.2 M/s`), tömeges `2.16 ns/op` (`463.4 M/s`)
- `p=14`: egyedi `3.79 ns/op` (`263.6 M/s`), tömeges `3.44 ns/op` (`290.7 M/s`)

Pontosságértékelés (kardinalitás `100000`, 256 független próbacsoport):

- `p=10` (1024 byte memóriával): átlagos eltérés `-0.034%`, mért relatív szabványos hiba `2.304%`, elméleti érték `2.444%`, ugyanakkora memóriájú HyperLogLog elméleti értéke `3.250%`
- `p=12` (4096 byte memóriával): átlagos eltérés `-0.162%`, mért relatív szabványos hiba `1.200%`, elméleti érték `1.222%`, ugyanakkora memóriájú HyperLogLog elméleti értéke `1.625%`

## Jellemzők

- A pontosságparaméter értéke `4..=20` között korlátozott; a tartományt meghaladó érték vagy pontossági nemegyezés esetén explicit hibát ad vissza
- Az egybájtos regiszterek `(k << 2) | h` kódolása szerint tárolódnak: a `0` üres helyet jelöl, a felső 6 bit a elsődleges rangot, az alsó 2 bit a másodlagos historikus biteket rögzíti
- A beszúrás és az egyesítés azonos regiszterátalakítási szabályokat alkalmaz, amelyek kommutativitás, asszociativitás és idempotencia tulajdonságokat teljesítenek
- Az egyesítési mag ágazatmentes vektoros utasításokkal van megvalósítva, és bájlonként egyenértékű a skaláris referenciamegvalósítással
- Beépített sorosítási formátum varázsszámmal, verzióval, fenntartott mezőkkel és regiszterérvényesség-ellenőrzéssel; nulla másolatos, kölcsönzött nézeteken keresztül közvetlen becslést tesz lehetővé
- Tisztán biztonságos Rust megvalósítás, nulla `unsafe`

## Használati demó

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Metsződős kulcshalmazok írása két független sketchbe.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Vektorizált regiszter-egyesítés használata.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Sorosítás, majd nulla másolatos kölcsönzött nézeten keresztül ellenőrzés és olvasás.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Interface leírás

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: pontosság-határok és a sorosítási fejléc hosszának konstansai
- `UltraLogLog`: változó kardinalitásbecslő sketch, amely `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref` metódusokat biztosít
- `UltraLogLogRef`: sorosított bájlokra épülő nulla másolatos, csakolvasható nézet, amely `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty` metódusokat biztosít
- `merge_bytes`: vektoros utasításokon alapuló, helyben futó regiszterbájt-egyesítő függvény
- `merge_bytes_scalar`, `merge_reg_scalar`: skaláris referencia-egyesítő függvények egyenértékeség-ellenőrzéshez és összehasonlító értékeléshez
- `Error`: paraméterellenőrzés, egyesítési és deszerializációs hiba esetén visszatérő hibatípus, amely `Display` és `core::error::Error` trait-eket implementál
