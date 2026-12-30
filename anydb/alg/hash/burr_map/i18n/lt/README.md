# burr_map

Bumped Ribbon Retrieval (BuRR) statinio tik skaitymo raktų ir reikšmių žemėlapio įgyvendinimas, palaikantis bet kokio bitų pločio (nuo 1 iki 64 bitų) reikšmių saugojimą, erdvės sąnaudas, artimas informacinės teorijos apatinei ribai, nulinio kopijavimo vaizdus be išlyginimo reikalavimų bei `fearless_simd` pagrįstus juostinius GF(2) vektorizuotus skaliarinio dauginimo užklausimus.

${ ./bench.md }

## Savybės

- Visiškai `no_std` + `alloc` pagrindu įgyvendinta, be `unsafe` kodo
- Naudojama daugiasluoksnė juostinė tiesinių sistemų struktūra ir kibirų perpildymo slenkstis (bump threshold); paskutiniai elementai patenka į tvarkingą tikslios atsarginės srities, užtikrinant sėkmingą vienareikšmių raktų rinkinio sukūrimą
- Įrašomos reikšmės automatiškai apkarpyamos pagal bitų pločio kaukę, o ieškant neregistruoto rakto grąžinama bet kuri to paties bitų pločio reikšmė
- Griežtai su versijos numeriu serializuojama forma; dekoduojant visiškai tikrinamas magiškas skaičius, versija, bitų plotis, išdėstymas, papildymo bitai ir galinės dalies perteklius, taip pat palaikomas nulinio kopijavimo skolinimasis iš bet kokio išlyginimo turinčių baitų sričių
- Paprastiems baitų išlygintiems bitų pločiams (8, 16, 32 ir 64 bitų) pateikiami be šakojimo veiksnių SIMD skaliarinis dauginimas ir keturių kelių supintas partinis užklausimas, o `no_std` aplinkoje automatiškai pereinama prie kompiliacijos metu nustatyto bazinio vektorinio lygio

## Naudojimo pavyzdys

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Sukurti statinį tik skaitymo žemėlapį su 8 bitų reikšmių pločiu
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Po serializavimo tiesiogiai skolintis nulinio kopijavimo vaizdą užklausoms atlikti
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Sąsajos aprašymas

### BurrMap

- `from_pairs`: sukuria žemėlapį iš iš anksto užhasuotų `(hash, val)` porų, atmesdama pasikartojančius maišo kodus ir neleistinus bitų pločius
- `from_key_vals`: sukuria žemėlapį, baitų raktus užhasavusia per `ihash::hash64`
- `get_hash` / `get_key`: vieno rakto paieška
- `get_batch`: partinė maišos paieška, įrašanti bendrą įvesties ir išvesties sričių priešdėlį
- `len` / `is_empty` / `bits`: grąžina raktų skaičių, ar žemėlapis tuščias, ir reikšmių bitų plotį
- `bytes` / `overhead_ratio`: grąžina pilno serializuoto formato baitų skaičių ir papildomos erdvės santykį su idealia apatine riba
- `to_bytes` / `from_bytes`: kodavimas ir dekodavimas griežtai tikrinamame binariniame formate
- `as_ref`: skolinti nulinio kopijavimo vaizdą `BurrMapRef` pavidalu

### BurrMapRef

- `from_bytes`: patikrinti ir skolintis baitų sritį be krūvos atminties paskirstymo, nereikalaujant jokio išlyginimo
- `get_hash` / `get_key` / `get_batch`: paieškos sąsaja, identiška `BurrMap`
- `len` / `is_empty` / `bits`: grąžina raktų skaičių, ar žemėlapis tuščias, ir reikšmių bitų plotį

### Error

- `DuplicateKey`: įvestyje aptiktas pasikartojantis rakto maišos kodas
- `InvalidBits`: reikšmių bitų plotis nepatenka į `1..=64` intervalą
- `InvalidFormat`: magiškas skaičius, versija, rezervuoti ženklai, papildymo bitai arba galiniai baitai yra netinkami
- `Truncated`: įvesties buferis baigiasi anksčiau laiko
- `InvalidLayout`: pažeistos galvos, sluoksnių parametrų arba atsarginės srities taisyklės

## Susijusios priklausomybės

- [ihash](https://crates.io/crates/ihash): deterministinė, greita, 64 bitų nešifruojama maišos funkcija
- [fearless_simd](https://crates.io/crates/fearless_simd): platformoms nešiojama SIMD abstrakcija be `unsafe` kodo
