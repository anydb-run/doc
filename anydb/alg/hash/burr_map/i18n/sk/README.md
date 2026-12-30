# burr_map

Implementácia Bumped Ribbon Retrieval (BuRR) pre statické mapovanie kľúč–hodnota iba na čítanie, s podporou ukladania hodnôt ľubovoľnej bitovej šírky (1 až 64 bitov), priestorovou náročnosťou blízkou informačno-teoretickej dolnej hranici, zobrazeniami s nulovou kópiou bez požiadaviek na zarovnanie a pásovými vektorovými dotazmi na skalárny súčin nad GF(2) založenými na `fearless_simd`.

${ ./bench.md }

## Funkcie

- Čistá implementácia s `no_std` + `alloc`, bez kódu `unsafe`
- Používa viacvrstvový pásový lineárny systém s prahom preplnenia košov (bump threshold); posledné položky sa umiestňujú do usporiadanej presnej oblasti núdeného návratu, čím sa zabezpečí úspešné vytvorenie množiny jedinečných kľúčov
- Zápísané hodnoty sa automaticky orežú maskou podľa bitovej šírky; dotaz na neobsiahnutý kľúč vráti ľubovoľnú hodnotu s rovnakou bitovou šírkou
- Seriálna schéma s prísne verifikovaným číslom verzie; pri dekódovaní sa úplne overia magické číslo, verzia, bitová šírka, rozloženie, výplňové bity a koncová redundancia; podporuje požičiavanie bajtových rezačov bez kopírovania pri ľubovoľnom zarovnaní
- Pre bežné na bajty zarovnané bitové šírky (8, 16, 32 a 64 bitov) poskytuje bezvetvové SIMD skalárne súčiny a štvorcestne prepletené hromadné dotazy; v prostredí `no_std` prechádza na referenčnú vektorovú úroveň stanovenú v čase kompilácie

## Ukážka použitia

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Vytvorí statické mapovanie iba na čítanie s 8-bitovou šírkou hodnôt
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Po sérializácii sa zobrazenie priamo požičia bez kopírovania a použije sa na dotazy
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

## Popis rozhrania

### BurrMap

- `from_pairs`: Vytvorí mapovanie z predhasovaných párov `(hash, val)`; odmietne duplicitné hashe aj bitové šírky mimo rozsahu
- `from_key_vals`: Vytvorí mapovanie po ohashovaní bajtových kľúčov pomocou `ihash::hash64`
- `get_hash` / `get_key`: Dotaz na jednotlivý kľúč
- `get_batch`: Hromadný hashovací dotaz; do vstupného aj výstupného rezača sa zapíše spoločná predpona
- `len` / `is_empty` / `bits`: Vráti počet kľúčov, či je mapovanie prázdne, a bitovú šírku hodnôt
- `bytes` / `overhead_ratio`: Vráti celkový počet sérializovaných bajtov a pomer dodatočného priestoru vzhľadom na ideálnu dolnú hranicu
- `to_bytes` / `from_bytes`: Kódovanie a dekódovanie binárneho formátu s prísnu validáciou
- `as_ref`: Požičia mapovanie ako zobrazenie bez kopírovania typu `BurrMapRef`

### BurrMapRef

- `from_bytes`: Overí a požičia bajtový rez bez alokácie na kope; nevyžaduje žiadne zarovnanie
- `get_hash` / `get_key` / `get_batch`: Rozhranie pre dotazy zhodné s `BurrMap`
- `len` / `is_empty` / `bits`: Vráti počet kľúčov, či je mapovanie prázdne, a bitovú šírku hodnôt

### Error

- `DuplicateKey`: Vstup obsahuje duplicitný hash kľúča
- `InvalidBits`: Bitová šírka hodnoty nie je v rozsahu `1..=64`
- `InvalidFormat`: Magické číslo, verzia, rezervované príznaky, výplňové bity alebo koncové bajty sú neplatné
- `Truncated`: Vstupný buffer sa skončil predčasne
- `InvalidLayout`: Narušili sa obmedzenia hlavičky, parametrov vrstiev alebo oblasti núdeného návratu

## Súvisiace závislosti

- [ihash](https://crates.io/crates/ihash): deterministický vysokorýchlostný 64-bitový nešifrovací hash
- [fearless_simd](https://crates.io/crates/fearless_simd): multiplatformová SIMD abstrakcia bez použitia `unsafe`
