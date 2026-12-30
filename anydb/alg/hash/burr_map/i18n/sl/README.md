# burr_map

Implementacija Bumped Ribbon Retrieval (BuRR) za statično samo za branje preslikave ključ–vrednost, ki podpira shranjevanje vrednosti poljubne bitne širine (od 1 do 64 bitov), prostorsko porabo blizu informacijskoteoretske spodnje meje, ogled brez kopiranja brez zahtev po poravnavi ter poizvedbe z vektorskim skalarnim produktom v GF(2) po pasovih, ki temeljijo na `fearless_simd`.

${ ./bench.md }

## Značilnosti

- Čista implementacija z `no_std` + `alloc`, brez kode `unsafe`
- Uporablja večplastni pasovni linearni sistem in prag prelivanja po sklopih (bump threshold); zadnji elementi se uvrstijo v urejeno območje natančnega vračanja, kar zagotavlja uspešno izdelavo nabora edinstvenih ključev
- Ob zapisu se vrednosti samodejno skrajšajo z masko glede na bitno širino; pri poizvedbi po nevnestem ključu se vrne poljubna vrednost iste bitne širine
- Serijski format s strogim številčnim označevanjem različice; med dekodiranjem se celovito preverjajo čarobna številka, različica, bitna širina, zasnova, polnilni biti in končna odvečnost, podpira pa tudi izposojo brez kopiranja poljubnih poravnanih rezov bajtov
- Za pogosto uporabljene bitne širine, poravnane na bajte (8, 16, 32 in 64 bitov), zagotavlja SIMD skalarni produkt brez vej in množične poizvedbe s štirimi prepletenimi potoki; v okolju `no_std` se vrača na raven kompilacijsko določenih referenčnih vektorjev

## Primer uporabe

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Izdelava statične preslikave samo za branje z bitno širino vrednosti 8
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Po serializaciji se za poizvedbe neposredno izposodi ogled brez kopiranja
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

## Opis vmesnikov

### BurrMap

- `from_pairs`: Izdelava preslikave iz vnaprej hashranih parov `(hash, val)`; zavrne podvojene hashe in bitne širine zunaj dovoljenega območja
- `from_key_vals`: Izdelava preslikave z hashranjem bajtnih ključev s `ihash::hash64`
- `get_hash` / `get_key`: Poizvedba po enem ključu
- `get_batch`: Množična poizvedba po hasheh; v vhodni in izhodni rez se zapiše skupni začetni del
- `len` / `is_empty` / `bits`: Vrne število ključev, ali je preslikava prazna in bitno širino vrednosti
- `bytes` / `overhead_ratio`: Vrne skupno število bajtov po serializaciji in razmerje dodatnega prostora glede na idealno spodnjo mejo
- `to_bytes` / `from_bytes`: Kodiranje in dekodiranje binarnega formata s strogim preverjanjem
- `as_ref`: Izposoja preslikave kot ogled brez kopiranja `BurrMapRef`

### BurrMapRef

- `from_bytes`: Preverjanje brez porabe dinamičnega pomnilnika in izposoja reza bajtov, brez zahtev po poravnavi
- `get_hash` / `get_key` / `get_batch`: Vmesniki za poizvedbe, enaki tistim v `BurrMap`
- `len` / `is_empty` / `bits`: Vrne število ključev, ali je preslikava prazna in bitno širino vrednosti

### Error

- `DuplicateKey`: V vhodnih podatkih se je pojavil podvojeni hash ključa
- `InvalidBits`: Bitna širina vrednosti ni v območju `1..=64`
- `InvalidFormat`: Čarobna številka, različica, rezervirane zastavice, polnilni biti ali končni bajti so neveljavni
- `Truncated`: Vhodni medpomnilnik se je predčasno končal
- `InvalidLayout`: Kršene so omejitve glave, parametrov plasti ali območja vračanja

## Sorodne odvisnosti

- [ihash](https://crates.io/crates/ihash): Določljiv, hiter 64-bitni nešifrirani hash
- [fearless_simd](https://crates.io/crates/fearless_simd): Večplatformna SIMD-abstrakcija brez `unsafe`
