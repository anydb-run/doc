# burr_map

Implementacija Bumped Ribbon Retrievala (BuRR) za statičko samo za čitanje preslikavanje ključ–vrijednost, s podrškom za pohranu vrijednosti proizvoljne širine (od 1 do 64 bita), prostornim troškom blizu informacijskoteorijske donje granice, prikazom bez kopiranja bez zahtjeva za poravnanje te pojasnim GF(2) vektorskim upitima skalarnog proizvoda temeljenima na `fearless_simd`.

${ ./bench.md }

## Značajke

- Čista `no_std` + `alloc` implementacija, bez `unsafe` koda
- Koristi višeslojni pojasni linearni sustav i prag prelijevanja po kante (bump threshold), pri čemu završni elementi ulaze u uređeno područje preciznog povlačenja, osiguravajući uspješnu izgradnju skupa jedinstvenih ključeva
- Vrijednosti pri upisu automatski se skraćuju maskom prema širini bita, a pri upitu za neuhvaćeni ključ vraća se proizvoljna vrijednost iste širine
- Serijski format strogo označen brojem verzije; pri dekodiranju provjeravaju se magični broj, verzija, širina bita, raspored, popunjavajući bitovi i završna redundancija, uz podršku za posuđivanje bez kopiranja proizvoljno poravnanih presjeka bajtova
- Za uobičajene širine bita poravnate na bajt (8, 16, 32 i 64 bita) pruža SIMD skalarni proizvod bez grananja i četverostruko isprepletena grupna upita, dok se u okruženju `no_std` automatski prelazi na razinu referentnih vektora kompajliranih u vrijeme kompilacije

## Primjer uporabe

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Izgradite statičko preslikavanje samo za čitanje s širinom vrijednosti od 8 bita
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Nakon serijalizacije izravno posudite prikaz bez kopiranja radi upita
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

## Opis sučelja

### BurrMap

- `from_pairs`: Izgrađuje preslikavanje iz unaprijed hashiranih parova `(hash, val)` te odbija duplikaše hashova i širine bita izvan dopuštenog raspona
- `from_key_vals`: Izgrađuje preslikavanje nakon hashiranja bajtovnih ključeva pomoću `ihash::hash64`
- `get_hash` / `get_key`: Upit za pojedinačni ključ
- `get_batch`: Grupni upit hashova, pri čemu se u ulazni i izlazni presjek zapisuje njihov zajednički prefiks
- `len` / `is_empty` / `bits`: Vraćaju broj ključeva, status praznoće i širinu bita vrijednosti
- `bytes` / `overhead_ratio`: Vraćaju ukupan broj bajtova serijalizacije i omjer dodatnog prostora u odnosu na idealnu donju granicu
- `to_bytes` / `from_bytes`: Kodiranje i dekodiranje binarnog formata uz strogu provjeru
- `as_ref`: Posuđuje prikaz bez kopiranja kao `BurrMapRef`

### BurrMapRef

- `from_bytes`: Provjerava bajtovni presjek bez dodjele na hrpi i posuđuje ga, bez zahtjeva za poravnanje
- `get_hash` / `get_key` / `get_batch`: Sučelja za upit ista kao u `BurrMap`
- `len` / `is_empty` / `bits`: Vraćaju broj ključeva, status praznoće i širinu bita vrijednosti

### Error

- `DuplicateKey`: U ulaznim podacima postoji dupli hash ključa
- `InvalidBits`: Širina bita vrijednosti nije u
- `InvalidFormat`: Neispravan magični broj, verzija, rezervirane zastavice, bitovi punjenja ili završni bajtovi
- `Truncated`: Ulazni međuspremnik prerano se završio
- `InvalidLayout`: Zaglavlje, parametri slojeva ili ograničenja rezervnog područja narušena

## Povezane ovisnosti

- [ihash](https://crates.io/crates/ihash): Deterministički brzi 64-bitni ne-kriptografski heš
- [fearless_simd](https://crates.io/crates/fearless_simd): Višeplatformska SIMD apstrakcija bez `unsafe`
