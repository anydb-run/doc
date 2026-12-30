# burr_map

Statisku tikai lasāmu atslēgu–vērtību kartošanu paredzēta Bumped Ribbon Retrieval (BuRR) implementācija, kas atbalsta jebkura bītu platuma vērtību glabāšanu (no 1 līdz 64 bītiem), telpas izmaksu, kas tuvojas informācijas teorijas apakšējai robežai, nulles kopijas skatus bez izlīdzināšanas prasām un uz `fearless_simd` balstītus joslu GF(2) vektorizētus skalāro reizinājumu vaicājumus.

${ ./bench.md }

## Īpašības

- Tīra `no_std` + `alloc` implementācija bez `unsafe` koda
- Izmanto daudzslāņu joslu lineāro sistēmu un burka pārtekšanas slieksni (bump threshold); galīgās pozīcijas nonāk sakārtotā precīzā rezerves zonā, nodrošinot unikālas atslēgu kopas veiksmīgu veidošanu
- Ierakstītās vērtības automātiski tiek apgrieztas ar platumu masku; vaicājot par neiekļautu atslēgu, tiek atgriezta jebkura tāda paša platuma vērtība
- Stingri versijas marķēts serializācijas formāts; dekodējot pilnībā pārbauda burvīgos skaitļus, versiju, platumu, izvietošanu, aizpildes bītus un galu rezervi, atbalstot nulles kopijas aizpumpēšanu no jebkuras izlīdzināšanas bajtu sekcijas
- Ierasto bajtu izlīdzināšanas platumiem (8, 16, 32, 64 bīti) piedāvā bez zarojuma SIMD skalāro reizinājumu un četrkanālu saplēstas partijas vaicājumus, un `no_std` vidē atgriežas uz kompilācijas laika bāzes vektora līmeni

## Lietošanas demonstrācija

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Statiska tikai lasāma karte ar 8 bītu vērtību platumu
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Pēc serializēšanas tieši nulles kopijas skatu vaicājumi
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

## Interfeisa apraksts

### BurrMap

- `from_pairs`: kartes veidošana no iepriekš hašētām `(hash, val)` pāriem, noraidot dublētu hašu un ārpus robežas platumu
- `from_key_vals`: kartes veidošana, izmantojot `ihash::hash64`, lai hašētu bajtu atslēgas
- `get_hash` / `get_key`: vienas atslēgas vaicājums
- `get_batch`: partijas haša vaicājums, ierakstot kopīgo prefiksu ievades un izejas sekcijās
- `len` / `is_empty` / `bits`: atgriež atslēgu skaitu, tukšuma statusu un vērtību platumu
- `bytes` / `overhead_ratio`: atgriež pilno serializēto bajtu skaitu un papildu telpas attiecību pret ideālo apakšējo robežu
- `to_bytes` / `from_bytes`: stingri pārbaudīts binārais formāts kodēšanai un dekodēšanai
- `as_ref`: aizpumpē nulles kopijas skatu `BurrMapRef`

### BurrMapRef

- `from_bytes`: nulles kaudzes piešķiršanas pārbaudīšana un bajtu sekcijas aizpumpēšana, bez izlīdzināšanas prasām
- `get_hash` / `get_key` / `get_batch`: ar `BurrMap` saskanošs vaicājumu interfeiss
- `len` / `is_empty` / `bits`: atgriež atslēgu skaitu, tukšuma statusu un vērtību platumu

### Error

- `DuplicateKey`: ievadē ir dublētu atslēgu haše
- `InvalidBits`: vērtību platumu nav diapazonā `1..=64`
- `InvalidFormat`: burvīgie skaitļi, versija, rezervētie karoguli, aizpildes bīti vai galas bajti ir nederīgi
- `Truncated`: ievades buferis beidzas pāragri
- `InvalidLayout`: galvenes, slāņu parametri vai rezerves zonas ierobežojumi ir pārkāpti

## Saistītās atkarības

- [ihash](https://crates.io/crates/ihash): deterministisks, ātrs 64 bītu nešifrēts hašēšanas algoritms
- [fearless_simd](https://crates.io/crates/fearless_simd): nulles `unsafe` šķērsplatformas SIMD abstrakcija
