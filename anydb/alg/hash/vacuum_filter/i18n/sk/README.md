# vacuum_filter

Dynamický Vacuum Filter, podporujúci zápis, dotazovanie a mazanie za vysokého zaťaženia, určený pre scenáre `no_std` a portabilnej vektorizácie.

Zakorený v adresovaní Alternate Range a symetrickom involučnom zobrazení podľa Wang & Zhou (VLDB), podporuje vysoké využitie slotov pri zachovaní lokality. Ak evictionový reťazec prekročí limit, všetky substitúcie sa odvolajú v opačnom poradí a vráti sa `Error::Full`, čím sa zaručí, že zapísané kľúče nebudú stratené.

Ponúka rôzne šírky otlačkov `Vf8` a `Vf16`, oboje s vestrebným jadrom vektorového spájania košíkov bez použitia `unsafe`; v prostredí `no_std` sa automaticky používa základný backend cieľovej platformy.

${ ./bench.md }

## Použitie

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Odstráni jeden kľúč, ostatné zapísané kľúče zostávajú dostupné.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Hromadné dotazovanie opäť využíva predhášované hodnoty a používa striedané vektorové spájanie.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 zníža mieru chybných pozitív, rozhranie zostáva symetrické s Vf8.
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

## Rozhranie

`Vf8` a `Vf16` poskytujú symetrickú množinu metód:

- `with_capacity(item_n)`: alokuje pole košíkov podľa cieľovej kapacity, automaticky spracováva hranice prázdnej a extrémne malej kapacity.
- `insert_hash(hash)` / `insert_key(key)`: zapíše predhášovanú hodnotu alebo pôvodný kľúč; pri prekročení limitu evikcie sa vykoná kompletné odvolanie a vráti sa `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: paralelne spája sloty otlačkov hlavného a záložného košíka.
- `contains_batch(hash_li, out)`: hromadné dotazovanie podľa spoločnej predpony vstupného a výstupného úseku.
- `delete_hash(hash)` / `delete_key(key)`: odstráni jednu zhodnú kópiu otlačky, vráti hodnotu, či sa mazanie podarilo.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: čítanie aktuálneho stavu a nákladov na ukladanie otlačkov.
- `clear()`: vyprázdni všetky sloty a zachuje alokovanú pamäť.

## Typy chýb

- `Error::Full`: dosiahnutý limit evikcie, ďalšie vkladanie nie je možné, kompletné odvolanie bolo dokončené.
- `Error::CapacityOverflow`: výpočet kapacity prekročil rozsah adresovateľnej pamäte.

## Vlastnosti a závislosti

Predvolane je povolená vlastnosť `std` pre dispečing vektorových inštrukcií v spúšťacom čase; po vypnutí predvolaných vlastností závisí len od `alloc`.

- [ihash](https://crates.io/crates/ihash): výpočet hászov pôvodných kľúčov.
- [fearless_simd](https://crates.io/crates/fearless_simd): bezpečné a portabilné vektorové spájanie.
