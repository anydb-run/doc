# xor_filter

Statický Binary Fuse filtr pro filtrovací vrstvu SST partií v LSM.

Při zapisování se klíče zhasují na `u64` a sestaví se tabulka; při čtení se odpovídá pouze „určitě neexistuje" nebo „může existovat", bez falešných záporných výsledků. Osmibitové otisky při 1 mil. klíčů dosahují cca 9 bitů/klíč, pravděpodobnost falešně kladného výsledku cca 0,4 %, každý dotaz vyžaduje 3 paměťové přístupy.

Nezávisí na `std`, používá pouze `alloc`. Filtr není selpopisující: deskriptor, počet klíčů a pole otisků tvoří celý obsah; magická čísla, hlavička, byte order a kontrolní součty jsou odpovědností vnějšího SST slotu stránky. Čtecí strana může přímo zapůjčit otisky z bloků v mezipaměti, bez nutnosti dekodovat celý filtr.

## Výkon

1 mil. klíčů, 100 000 dotazů, Apple M2 Max, release build. Tabulky rychlosti udávají průtok v mil. operací za sekundu – vyšší je lepší; v tabulkách paměti naopak – nižší je lepší. Přehashovaná cesta přijímá `u64` vypočtené vyšší vrstvou, cesta ihash key zahajuje hashování od původního klíče.

<!-- BENCH:BEGIN -->

![Srovnání výkonu](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementace | Sestavení M klíčů/s | Trefa M dotazů/s | Netrefa M dotazů/s |
| --- | ---: | ---: | ---: |
| xor_filter（předhashování） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（pohled na mezipaměť） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementace | bitů/klíč | Falešně kladná | Paměť |
| --- | ---: | ---: | ---: |
| xor_filter（předhashování） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Srovnání vektorové akcelerace napříč platformami

Pomocí `cargo +nightly bench -p xor_filter --bench simd` bylo provedeno měření na Apple M2 Max (262144 klíčů, 100 000 dotazů; všechny vektorové i skalární cesty daly zcela shodné výsledky):

- `FastLocalBloom` – zásah: skalárně 197.35 M dotazů/s, vektorově 368.69 M dotazů/s, dávkově 405.07 M dotazů/s
- `FastLocalBloom` – zásah mimo: skalárně 72.76 M dotazů/s, vektorově 379.43 M dotazů/s, dávkově 429.46 M dotazů/s
- `Ribbon` – 7 bitů, zásah: skalárně 22.09 M dotazů/s, vektorově 93.79 M dotazů/s, dávkově 110.89 M dotazů/s
- `Ribbon` – 7 bitů, zásah mimo: skalárně 22.57 M dotazů/s, vektorově 93.92 M dotazů/s, dávkově 112.53 M dotazů/s
- `Ribbon` – 8 bitů, zásah: skalárně 26.56 M dotazů/s, vektorově 175.78 M dotazů/s, dávkově 247.82 M dotazů/s
- `Ribbon` – 8 bitů, zásah mimo: skalárně 26.70 M dotazů/s, vektorově 175.50 M dotazů/s, dávkově 253.93 M dotazů/s
- `Bf8` – dávkové vyhledávání: zásah 1046.87 M dotazů/s, zásah mimo 982.24 M dotazů/s

„Přehashováno" znamená, že vstup je již `u64` z `ihash::hash64`, filtr provede pouze rotaci bitů podle seed a nepočítá plný hash. Při srovnání s `xorf` a `xorfilter-rs` sledujte tento řádek – všechny tři měří pouze samotný filtr. „ihash key" zahrnuje náklady na hashování každého klíče a představuje celkovou dobu od původních bajtů klíče do filtru (end-to-end).

Cesta dotazu provádí pro každý klíč pevně 3 čtení otisků, 3 XOR operace a 1 srovnání, bez větvení. Hromadný dotaz se 4 cestami řadí 12 čtení prokládaně; u malých partií v L1 je cca 10 % rychlejší než postupné dotazování.

Při sestavování se pole otisků inicializuje nulou, nepřiřazené sloty zůstávají 0, což šetří jedno plné zaplnění pole. Při selhání sestavení se opakuje až 1000×; každý pokus resetuje pouze pole počítadel, značky obsazenosti slotů a pole otisků, bez nového alokování.

Při sestavování partií: 4K klíčů cca 11 bitů/klíč, 32K cca 9,75 bitů/klíč, 64K cca 9,5 bitů/klíč, 1M cca 9,0 bitů/klíč; průtok dotazů od 4K do 64K je prakticky konstantní. Při spojitém ukládání lze použít 64K klíčů; při ukládání do 4 KiB slotů se berou 32K klíčů, 3 KiB okno prohledávání přesáhne max. 2 sloty, 64K vždy přesáhne 2 sloty.

Srovnání je s [xorf 0.13](https://crates.io/crates/xorf) a [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 a `xorfilter-rs` používají stejný název knihovny; `fusefilter` 0.1.0 se nedá zkompilovat na aktuální nightly, oba proto nejsou zahrnuti v automatických benchmarkách.

`./bench.sh` spustí Criterion, přečte `target/criterion`, vygeneruje SVG a nahradí výše uvedené tabulky a obrázky. Při selhání nahrání se zachová lokální soubor `i18n/zh/bench.svg`.

## Použití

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

Stejný klíč musí být při zapisování i při dotazování hashován stejnou funkcí. Rozhraní klíčů pevně používá `ihash::hash64`. Pokud vyšší vrstva tento hash již vypočítala, použijte přehashované rozhraní a vyhňte se druhému hashování.

## Rozhraní

### Sestavení

- `Bf8::from_keys(&keys)`: přijímá původní klíče, interně je hasuje pomocí `ihash::hash64`, řadí a odstranuje duplikáty.
- `Bf8::try_from_hashes(&hash_li)`: přijímá hase v libovolném pořadí, interně řadí a odstranuje duplikáty; vhodné, když vyšší vrstva hase již vypočetla.
- `Bf8::from_sorted_hashes(&hashes)`: vyžaduje striktně rostoucí pořadí, eliminuje řazení i kopírování; vhodné pro hase již seřazené v fázi sestavování SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: obnoví owned filtr z deskriptoru a otisků vlastněných volajícím. Volající musí nejdřív ověřit vnější crc32 a délku.
- `Scratch::with_capacity(key_n)` rezervuje znovu použitelnou dočasnou paměť. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` re-useují stejnou dočasnou paměť a tím eliminují opakované alokace peelingových polí pro každou partii. Dočasná paměť se neserializuje; čistá sestavovací pole cca 26 B/klíč, včetně hashového bufferu cca 34 B/klíč.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (nebo `with_key_count_and_bits`): sestavovač blokového Bloomova filtru s 64bajtovým zarovnáním, určený pro streamové jednocestné sestavení; volání `push_hash` přímo nastavuje bity bez ukládání celého pole hashů do mezipaměti, `finish()` při prázdném vstupu vrátí `None`, požadovaný počet alokovaných bajtů lze předem odhadnout pomocí `byte_len_for_keys`.

### Dotazování

- `contains(hash)`: dotazuje již zhasované `u64`, nehashuje znovu.
- `contains_key(key)`: dotazuje původní klíč, interně hasuje pomocí `ihash::hash64`.
- `contains_keys(keys, out)`: hromadný dotaz původních klíčů, každý klíč se hashuje pouze jednou, 4cestné prokládání.
- `contains_batch(hashes, out)`: hromadný dotaz přehashovaných hodnot, výsledek se zapisuje do `out`.
- `contains_batch_vec(hashes)`: hromadný dotaz přehashovaných hodnot, vrací nově alokovaný `Vec<bool>`.

Hromadná rozhraní zpracovávají pouze společný předponový úsek `keys` a `out`; položky mimo tento úsek zůstávají beze změny.

### Zapůjčení a obnovení

- `as_ref()`: zapůjčí filtr bez kopírování (zero-copy).
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: obnoví zobrazení z deskriptoru a slice otisků v bloku mezipaměti, ověří pouze rozložení a délku.
- `Filter::from_parts` přijímá `Vec`, `Ref::from_parts` přijímá slice; první vlastní otisky, druhý je pouze zapůjčuje.
- `desc()` vrací `Desc`, `fingerprint_li()` vrací původní pole otisků.

`Bf8`, `Bf16`, `Bf32`, `Bf64` jsou aliasy pro čtyři šířky otisků. Výchozí je `Bf8`; při nutnosti nižší pravděpodobnosti falešně kladného výsledku použijte `Bf16`, cca 18 bitů/klíč, pravděpodobnost cca 0,0015 %.

### Slotové prohledávání

Pole otisků SST může být uloženo v nespojitých syrových 4 KiB slotech. V takovém případě se `Ref` nekonstruuje, prohledávání se provádí přímo přes `Desc`:

- `Desc::probe::<T>(hash)` vrací `Probe { fingerprint, index_li }`, tři indexy spadají do tří po sobě následujících segmentů, okno je `3 * seg_len`.
- Vrstva úložiště převede `index * size_of::<T>()` na byte offset, vydelí `slot_bytes` pro získání čísla slotu a offsetu v rámci slotu, načte pouze sloty pokrývající okno (32K obvykle 1–2, 64K max. 3), ověří crc slotů a načte tři otisky a provede XOR.
- `Desc::fingerprint_len()` vrací celkový počet otisků, slouží k ověření rozsahu pokrývání slotů.

Podle Bf8: partia 32K klíčů má `seg_len` 1024, okno 3 KiB, max. 2 sloty po 4 KiB; partia 64K klíčů má okno 6 KiB, vždy 2 sloty (Bf16: okno 12 KiB, 3 sloty).

### Metainformace

- `len()`: počet vložených hasů.
- `is_empty()`: zda je filtr prázdný.
- `bits_per_key()`: počet bitů otisku na klíč.
- `bytes()`: počet bajtů pole otisků, bez vnější hlavičky a kontrolního součtu.

## Exponovaný formát

Filtr nepíše hlavičku ani magická čísla. Vnější SST slot stránky nese kind, číslo partie, délku a crc32, takže stejné otisky lze umístit do SST stránky, mezipaměti nebo mmap bez nutnosti opětovného dekodování.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: počet vložených hasů
- Pole otisků: `seg_count_len + 2 * seg_len` prvků, šířka 8, 16, 32 nebo 64 bitů
- Byte order a integrita: určuje vnější vrstva, při zapisování i čtení musí být shodné

Délku pole otisků jednoznačně určuje deskriptor. `seg_len` je mocnina dvojky, minimálně 4, maximum 1048576; `seg_count_len` je celočíselný násobek `seg_len`.

Prázdný filtr má `n` 0, pole otisků je prázdné, dotazování je stále možné.

## Selhání sestavení a poškození

Sestavení Binary Fuse může u extrémního vstupu selhat, vrací `Error::BuildFailed`, nepanic. Při selhání sestavení partie se partia rozloží na poloviny a sestaví znovu; pokud i to selže, pro danou partii se filtr nevytvoří a čtení jde přímo na datové stránky. Nezpětné přepnutí na Bloom.

Poškození obsahu otisků nelze odhalit kontrolou rozložení. Čtecí strana musí nejdřív ověřit vnější crc32, poté zavolat `Ref::from_parts`; přeskočení ověření může vést k omylnému určení existujícího klíče za neexistující. Neshoda rozložení vrací `Error::InvalidLayout` nebo `Error::LengthMismatch`.

Implementace závisí na [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) a [ihash](https://crates.io/crates/ihash), které lze všechny použít v režimu `no_std`. Po aktivaci funkcionality `std` automaticky zapnou vektorovou akceleraci napříč platformami prostřednictvím `fearless_simd` pro `FastLocalBloom`, `FastBloom` a `Ribbon`; pokud není aktivní, přejdou na skalární implementaci.
