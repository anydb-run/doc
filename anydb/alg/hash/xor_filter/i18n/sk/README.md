# xor_filter

Statický filter Binary Fuse, určený pre filtračnú vrstvu SST particíí v LSM.

Pri zápise sa kľúče zhashujú na `u64` a vytvorí sa tabuľka; pri čítaní sa odpovedá len „isté, že neexistuje" alebo „možno existuje", bez falšne záporných výsledkov. Osembitový fingerprint pre 1 milión kľúčov predstavuje približne 9 bitov/kľúč, miera chybných pozitív je cca 0.4 % a každý dotaz vyžaduje 3 prístupy do pamäte.

Nezávisí na `std`, používa len `alloc`. Filter sa samo nepopisuje: deskriptor, počet kľúčov a pole fingerprintov tvoria celý obsah; magické čísla, hlavičky, poradie bajtov a kontrolné súčty zabezpečuje vonkajší SST stránkový slot. Čítajúca strana môže priamo požičať fingerprinty z cache bloku bez dešifrovania celého filtra.

## Výkon

1 milión kľúčov, 100 000 dotazov, Apple M2 Max, release build. Rýchlostná tabuľka udáva prietok v miliónoch operácií za sekundu – vyššia hodnota je lepšia; pamäťová tabuľka – nižšia je lepšia. Cesta s predhashovaním prijíma `u64`, ktoré už vypočítala vyššia vrstva; cesta ihash key hashuje od pôvodných kľúčov.

<!-- BENCH:BEGIN -->

![Porovnanie výkonu](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementácia | Stavba M kľúčov/s | Trefa M dotazov/s | Netreffer M dotazov/s |
| --- | ---: | ---: | ---: |
| xor_filter (predbežný hash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (zobrazenie vyrovnávacej pamäte) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementácia | bitov/kľúč | Miera chybných pozitív | Pamäť |
| --- | ---: | ---: | ---: |
| xor_filter (predbežný hash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Porovnanie vektorovej akcelerácie naprieč platformami

Pomocou `cargo +nightly bench -p xor_filter --bench simd` boli zistené skutočné merania na Apple M2 Max (262 144 kľúčov, 100 000 dotazov; výsledky všetkých vektorových aj skalárnych ciest boli úplne zhodné):

- `FastLocalBloom` – zásah: skalárne 197.35 M query/s, vektorovo 368.69 M query/s, dávkovo 405.07 M query/s
- `FastLocalBloom` – netrafenie: skalárne 72.76 M query/s, vektorovo 379.43 M query/s, dávkovo 429.46 M query/s
- `Ribbon` 7 bitov, zásah: skalárne 22.09 M query/s, vektorovo 93.79 M query/s, dávkovo 110.89 M query/s
- `Ribbon` 7 bitov, netrafenie: skalárne 22.57 M query/s, vektorovo 93.92 M query/s, dávkovo 112.53 M query/s
- `Ribbon` 8 bitov, zásah: skalárne 26.56 M query/s, vektorovo 175.78 M query/s, dávkovo 247.82 M query/s
- `Ribbon` 8 bitov, netrafenie: skalárne 26.70 M query/s, vektorovo 175.50 M query/s, dávkovo 253.93 M query/s
- `Bf8` – dávkové skúmanie: zásah 1046.87 M query/s, netrafenie 982.24 M query/s

„Predhashované" znamená, že vstup je už `u64` z `ihash::hash64`; filter vykoná len jednu bitovú rotáciu podľa seed a nepočíta celý hash. Pri porovnaní s `xorf` a `xorfilter-rs` sa pozera na tento riadok – všetci troch merajú len samotný filter. „ihash key" zahŕňa náklady na hashovanie každého kľúča a predstavuje celkový end-to-end čas od pôvodných bajtov kľúča cez filter.

Cesta dotazu pre každý kľúč vykoná presne 3 čítania fingerprintov, 3 operácie XOR a jedno porovnanie – bez vetvenia. Štvorcestný dátový dotaz preplieha 12 čítaní; malé particie umiestnené v L1 sú o cca 10 % rýchlejšie než po jednom.

Pri stavaní sa pole fingerprintov inicializuje nulami, neobsadené sloty zostanú na nule, čím sa ušetří jedno vyplnenie celého poľa. Pri zlyhaní stavby sa opakuje maximálne 1000-krát; pri každom pokuse sa resetuje len pole s počtami, značka obsadenia slotov a pole fingerprintov – bez opätovnej alokácie.

Pri stavaní particie: 4K kľúčov ≈ 11 bitov/kľúč, 32K ≈ 9.75 bitov/kľúč, 64K ≈ 9.5 bitov/kľúč, 1M ≈ 9.0 bitov/kľúč; prietok dotazov od 4K po 64K zostáva takmer nezmenený. Pri spojitej uložiteľnosti sa dá vybrať 64K kľúčov; pri uložení v 4 KiB slotoch sa vyberie 32K kľúčov, 3 KiB sondovacie okno prekročí maximálne 2 sloty, 64K vždy prekročí 2 sloty.

Porovnávané implementácie sú [xorf 0.13](https://crates.io/crates/xorf) a [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 a `xorfilter-rs` používajú rovnaký názov knižnice; `fusefilter` 0.1.0 sa nedá kompilovať na aktuálnej nightly verzii, oboje neboli zahrnuté do automatických benchmarkov.

`./bench.sh` spustí Criterion, prečíta `target/criterion`, vygeneruje SVG a nahradí vyššie uvedené tabuľky a obrázok. Pri zlyhaní nahratia sa ponechá lokálny súbor `i18n/zh/bench.svg`.

## Použitie

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Ten istý kľúč musí pri zápise aj pri dotaze používať rovnakú hashovaciu funkciu. Rozhranie kľúčov pevne používa `ihash::hash64`. Ak vyššia vrstva už vypočítala tento hash, použije sa rozhranie s predhashovaním na opätovné využitie, aby sa vyhlo druhému hashovaniu.

## Rozhranie

### Stavba

- `Bf8::from_keys(&keys)`: prijíma pôvodné kľúče, interné hashovanie pomocou `ihash::hash64`, zoradenie a odstraňovanie duplikátov.
- `Bf8::try_from_hashes(&hash_li)`: prijíma hashe v ľubovoľnom poradí, interné zoradenie a odstraňovanie duplikátov, vhodné pre prípad, keď vyššia vrstva už vypočítala hashe.
- `Bf8::from_sorted_hashes(&hashes)`: vyžaduje prísne rastúce poradie, eliminuje zoradenie aj kopírovanie, vhodné pre hashe, ktoré sú už zoradené v fáze stavby SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: rekonštruuje owned filter z deskriptora a fingerprintov vlastnených volateľom. Volateľ musí najprv overiť vonkajší crc32 a dĺžku.
- `Scratch::with_capacity(key_n)` rezervuje opätovne využiteľnú dočasnú pamäť. `from_keys_with`, `try_from_hashes_with` a `from_sorted_hashes_with` zdieľajú tú istú dočasnú pamäť, čím sa vyhne opätovnej alokácii peeling poľa pre každú particiu. Dočasná pamäť sa neserializuje; samotné stavebné poľa predstavuje cca 26 B/kľúč, s bufferom pre hashe cca 34 B/kľúč.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (alebo `with_key_count_and_bits`): 64-bajtový zarovnateľný blokový zostavovač Bloomovho filtra určený na jednoprechodové zostavenie v režime streamovania; volanie `push_hash` priamo nastavuje bity bez ukladania celého poľa hashov do vyrovnávacej pamäte, `finish()` pri prázdnom vstupe vráti `None`; na vopred odhadnutie počtu bajtov na alokáciu možno použiť `byte_len_for_keys`.

### Dotazy

- `contains(hash)`: dotazuje sa na už zhashovaný `u64`, nehashuje sa znovu.
- `contains_key(key)`: dotazuje sa na pôvodný kľúč, interné hashovanie pomocou `ihash::hash64`.
- `contains_keys(keys, out)`: dátový dotaz na pôvodné kľúče, každý kľúč sa zhashuje len raz, štvorcestné preplietanie.
- `contains_batch(hashes, out)`: dátový dotaz na predhashované hodnoty, výsledok sa zapisuje do `out`.
- `contains_batch_vec(hashes)`: dátový dotaz na predhashované hodnoty, vráti novopridelený `Vec<bool>`.

Dátové rozhranie spracúva len spoločnú predponu `keys` a `out`; prebytočné položky zostanú nezmenené.

### Požičanie a rekonštrukcia

- `as_ref()`: nulkopírové požičanie filtra.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: rekonštruuje pohľad z deskriptora a rezu fingerprintov v cache bloku, overuje len rozloženie a dĺžku.
- `Filter::from_parts` prijíma `Vec`, `Ref::from_parts` prijíma rez; prvý vlastní fingerprinty, druhý ich požičiava.
- `desc()` vráti `Desc`, `fingerprint_li()` vráti pôvodné pole fingerprintov.

`Bf8`, `Bf16`, `Bf32`, `Bf64` sú aliasy pre štyri šírky fingerprintov. Štandardne sa používa `Bf8`; pri potrebe nižšej miery chybných pozitív sa použije `Bf16`, cca 18 bitov/kľúč, miera chybných pozitív cca 0.0015 %.

### Slotové sondovanie

Pole fingerprintov SST môže byť uložené v nespojitých 4 KiB syrových slotoch. Vtedy sa `Ref` nekonštruuje, sondovanie sa vykonáva priamo cez `Desc`:

- `Desc::probe::<T>(hash)` vráti `Probe { fingerprint, index_li }`, tri indexy padnú do troch po sebe idúcich segmentov, okno má veľkosť `3 * seg_len`.
- Ukladací vrstva pomocou `index * size_of::<T>()` prevedie na bajtový posun, následne delením s `slot_bytes` získa číslo slotu a posun v sloti, načíta len sloty pokrývajúce okno (32K zvyčajne 1 až 2, 64K maximálne 3), overí crc slotu a prečíta tri fingerprinty a vykoná XOR.
- `Desc::fingerprint_len()` vráti celkový počet fingerprintov, slúži na overenie rozsahu pokrytia slotov.

Pri Bf8: particia 32K kľúčov má `seg_len` 1024, okno 3 KiB, prekročí maximálne 2 sloty po 4 KiB; particia 64K kľúčov má okno 6 KiB, vždy prekročí 2 sloty (Bf16 okno 12 KiB, prekročí 3 sloty).

### Meta-informácie

- `len()`: počet vložených hashov.
- `is_empty()`: či je filter prázdny.
- `bits_per_key()`: počet bitov fingerprintu na kľúč.
- `bytes()`: bajtová veľkosť poľa fingerprintov, bez vonkajšej hlavičky a kontrolného súčtu.

## Exponovaný formát

Filter nepíše hlavičku ani magické číslo. Vonkajší SST stránkový slot zabezpečuje kind, číslo particie, dĺžku a crc32, takže rovnaké fingerprinty sa dajú umiestniť do SST stránky, cache alebo mmap bez opätovného dešifrovania.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: počet vložených hashov
- Pole fingerprintov: `seg_count_len + 2 * seg_len` prvkov, šírka 8, 16, 32 alebo 64 bitov
- Poradie bajtov a integrita: určuje vonkajšia vrstva, zápis a čítanie musia byť konzistentné

Dĺžka poľa fingerprintov je jednoznačne určená deskriptorom. `seg_len` je mocnina čísla 2 väčšia alebo rovná 4, maximálne 1048576; `seg_count_len` je celočíselný násobok `seg_len`.

Prázdny filter má `n` = 0, pole fingerprintov je prázdne, dotazovanie je stále možné.

## Zlyhanie stavby a poškodenie

Stavba Binary Fuse sa pri extrémnych vstupoch môže zlyhať, vráti `Error::BuildFailed` a neponechá panic. Pri zlyhaní stavby particie sa particia rozdelí na polovice a prebuduje; ak stále zlyhá, pre danú particiu sa filter nestaví a čítací priebeh pýta sa priamo dátových stránok. Neodvoláva sa na Bloom.

Poškodenie obsahu fingerprintov nie je detegovateľné kontrolou rozloženia. Čítajúca strana musí najprv overiť vonkajší crc32, až potom volať `Ref::from_parts`; preskočenie kontroly môže viesť k omylu, že existujúci kľúč neexistuje. Nekompatibilita rozloženia vráti `Error::InvalidLayout` alebo `Error::LengthMismatch`.

Implementácia závisí od [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) a [ihash](https://crates.io/crates/ihash) – všetky sú použiteľné v prostredí `no_std`. Po zapnutí funkcionality `std` automaticky povoľujú `FastLocalBloom`, `FastBloom` a `Ribbon` vektorovú akceleráciu naprieč platformami prostredníctvom `fearless_simd`; ak táto funkcionalita nie je zapnutá, prejdú na skalárnu implementáciu.
