# burr_map

Implementace Bumped Ribbon Retrieval (BuRR) pro statické klíč-hodnotové mapování pouze pro čtení, s podporou ukládání hodnot libovolné bitové šířky (1 až 64 bitů), prostorovou náročností blízkou informačně teoretickému dolnímu měřítku, zobrazením s nulovou kopií bez požadavku na zarovnání a páskovanými vektorovanými skalárními součiny nad GF(2) založenými na `fearless_simd`.

${ ./bench.md }

## Vlastnosti

- Čistá implementace s `no_std` + `alloc`, bez kódu `unsafe`
- Vícevrstvový páskový lineární systém s prahem přetečení koše (bump threshold); poslední položky se umísťují do uspořádané oblasti přesného zálopního vyhledávání, což zajišťuje úspěšné sestavení množiny jedinečných klíčů
- Přípsané hodnoty se automaticky ořezují maskou dané bitové šířky; dotaz na neobsažený klíč vrátí libovolnou hodnotu se stejnou bitovou šířkou
- Přísně verzovaný sériový formát; při dekódování se kompletně ověřuje magické číslo, verze, bitová šířka, rozvržení, výplňové bity i koncová redundance a podporuje se půjčování s nulovou kopií z řezů bajtů libovolného zarovnání
- Pro běžné bitové šířky zarovnané na bajty (8, 16, 32 a 64 bitů) nabízí bezvětvené SIMD skalární součiny a čtyřcestně prokládané hromadné dotazy; v prostředí `no_std` přechází na úroveň kompilačně pevně daných vektorů

## Ukázka použití

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Sestavte statické mapování pouze pro čtení s 8bitovou šířkou hodnot
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Po serializaci si přímo půjčte zobrazení s nulovou kopií a provádějte dotazy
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

## Popis rozhraní

### BurrMap

- `from_pairs`: Sestaví mapování z předem hasovaných dvojic `(hash, val)`; odmítne duplicitní hasy i bitové šířky mimo povolený rozsah
- `from_key_vals`: Sestaví mapování po zhashování bajtových klíčů pomocí `ihash::hash64`
- `get_hash` / `get_key`: Dotaz na jednotlivý klíč
- `get_batch`: Hromadný hashový dotaz; do vstupního i výstupního řezu se zapíše jejich společná předpona
- `len` / `is_empty` / `bits`: Vrací počet klíčů, zda je mapování prázdné a bitovou šířku hodnot
- `bytes` / `overhead_ratio`: Vrací počet bajtů kompletní serializace a poměr dodatečného prostoru oproti ideálnímu dolnímu měřítku
- `to_bytes` / `from_bytes`: Kódování a dekódování binárního formátu s přísným ověřováním
- `as_ref`: Půjčí data jako zobrazení s nulovou kopií typu `BurrMapRef`

### BurrMapRef

- `from_bytes`: Ověří data bez alokace na kótu a půjčí řez bajtů, bez požadavku na zarovnání
- `get_hash` / `get_key` / `get_batch`: Rozhraní pro dotazy shodné s `BurrMap`
- `len` / `is_empty` / `bits`: Vrací počet klíčů, zda je mapování prázdné a bitovou šířku hodnot

### Error

- `DuplicateKey`: Vstup obsahuje duplicitní hash klíče
- `InvalidBits`: Bitová šířka hodnoty není v rozsahu `1..=64`
- `InvalidFormat`: Magické číslo, verze, rezervované značky, výplňové bity nebo koncové bajty jsou neplatné
- `Truncated`: Vstupní buffer se předčasně ukončil
- `InvalidLayout`: Bylo porušení omezení hlavičky, parametrů vrstev nebo zálopní oblasti

## Související závislosti

- [ihash](https://crates.io/crates/ihash): Deterministický rychlý 64bitový nešifrovací hash
- [fearless_simd](https://crates.io/crates/fearless_simd): Platformově nezávislá SIMD abstrakce bez `unsafe`
