# vacuum_filter

Dinamikus Vacuum Filter, nagy terhelésű írás, lekérdezés és törlés támogatásával; `no_std` és hordozható vektorizált forgatókönyvekre tervezve.

Wang és Zhou (VLDB) Alternate Range címezésén és szimmetrikus involutív leképezésén alapozva; a lokalitás megőrzése mellett magas slot-hasznosítást biztosít. Az evikciólánc túllépésekor a helyettesítéseket fordított sorrendben visszavonja, és `Error::Full`-t ad vissza, így garantálva, hogy a már beírt kulcsok el ne vészenek.

Többféle ujjnyom-szélességet kínál: `Vf8` és `Vf16`, mindkettőbe beépített, null `unsafe` vektoros medence-egyeztes mag; `no_std` környezetben automatikusan a célplatform alapvető backendjét használja.

${ ./bench.md }

## Használat

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Egy kulcs törlése; a többi már beírt kulcs elérhető marad.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // A tömbbeli lekérdezés az előrehasított hash-értékeket újrahasznosítja, és szőtt vektoros egyeztést alkalmaz.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // A Vf16 a hamis pozitív arányt csökkenti, az interfész szimmetrikus marad a Vf8-hoz képest.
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

## Interfész

A `Vf8` és `Vf16` szimmetrikus módszercsomagot exponál:

- `with_capacity(item_n)`: a célkapacitás szerint kiosztja a medence-tömböt, automatikusan kezeli a nulla és a minimális kapacitás határeseteit.
- `insert_hash(hash)` / `insert_key(key)`: előrehasított hash-értéket vagy nyers kulcsot ír be; evikció-túllépés esetén teljes visszaállítást hajt végre, és `Error::Full`-t ad vissza.
- `contains_hash(hash)` / `contains_key(key)`: párhuzamosan egyezíti a fő és a tartalék medence ujjnyom-slotjait.
- `contains_batch(hash_li, out)`: a bemeneti és a kimeneti szeletek közös prefixe alapján végez tömbbeli lekérdezést.
- `delete_hash(hash)` / `delete_key(key)`: eltávolít egy egyező ujjnyom-másolatot, és azt adja vissza, hogy a törlés sikeres volt-e.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: a jelenlegi állapot és az ujjnyom-tárolás memóriaigénye lekérdezése.
- `clear()`: minden slotot ürít, a már kiosztott memóriát megtartva.

## Hibatípusok

- `Error::Full`: eléri az evikció határát, nem lehet tovább beszúrni; az összes helyettesítés visszavonásra került.
- `Error::CapacityOverflow`: a kapacitáskiszámítás túllépi a címezhető memóriaterület határait.

## Funkciók és függőségek

Alapértelmezés szerint a `std` funkció engedélyezése aktiválja a futás idejű vektorutas-utvitelt; az alapértelmezett funkciók kikapcsolása után kizárólag az `alloc`-tól függ.

- [ihash](https://crates.io/crates/ihash): nyers kulcsok hash-számítása.
- [fearless_simd](https://crates.io/crates/fearless_simd): biztonságos, hordozható vektoros egyezés.
