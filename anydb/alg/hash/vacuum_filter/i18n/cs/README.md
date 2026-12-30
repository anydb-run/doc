# vacuum_filter

Dynamický Vacuum Filter podporující zápisy, dotazy a mazání při vysokém zatížení, určený pro scénáře `no_std` a přenosné vektorizace.

Založeno na adresování Alternate Range a symetrickém involutivním mapování od Wang & Zhou (VLDB), které při zachování lokality umožňuje vysoké využití slotů. Při překročení limitu vyhazovacího řetězce se všechny nahrazení vrátí v opačném pořadí a vrátí se `Error::Full`, čímž je zaručeno, že žádný již zapsaný klíč se neztratí.

Nabízí různé šířky fingerprintů `Vf8` a `Vf16`, obě obsahují vektorové jádro pro porovnávání bucketů s nulovým použitím `unsafe`; v prostředí `no_std` se automaticky použije základní backend cílové platformy.

${ ./bench.md }

## Použití

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Smazání jednoho klíče, ostatní již zapsané klíče zůstávají dostupné.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Dávkové dotazy znovu využívají předem vypočtené hash hodnoty a používají prokládané vektorové porovnávání.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 snižuje míru falešně pozitivních výsledků, rozhraní zůstává symetrické s Vf8.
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

## Rozhraní

`Vf8` a `Vf16` vystavují symetrickou sadu metod:

- `with_capacity(item_n)`: alokuje pole bucketů podle cílové kapacity, automaticky ošetřuje nulovou a velmi malou kapacitu.
- `insert_hash(hash)` / `insert_key(key)`: zapíše předem vypočtenou hash hodnotu nebo původní klíč; při překročení limitu vyhazování provede úplný rollback a vrátí `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: paralelně prohledá fingerprintové sloty hlavního a záložního bucketu.
- `contains_batch(hash_li, out)`: dávkový dotaz podle společného prefixu vstupního a výstupního řezu.
- `delete_hash(hash)` / `delete_key(key)`: odstraní jednu odpovídající kopii fingerprentu a vrátí, zda bylo smazání úspěšné.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: přečte aktuální stav a režii úložiště fingerprintů.
- `clear()`: vyprázdní všechny sloty a zachová alokovanou paměť.

## Typy chyb

- `Error::Full`: dosažen limit vyhazování, vložení nelze provést; byl dokončen úplný rollback.
- `Error::CapacityOverflow`: výpočet kapacity přesahuje rozsah adresovatelné paměti.

## Vlastnosti a závislosti

Ve výchozím nastavení je zapnutá vlastnost `std`, která povoluje runtime dispatch vektorových instrukcí; po vypnutí výchozích vlastností závisí pouze na `alloc`.

- [ihash](https://crates.io/crates/ihash): výpočet hash hodnoty původního klíče.
- [fearless_simd](https://crates.io/crates/fearless_simd): bezpečné a přenosné vektorové porovnávání.
