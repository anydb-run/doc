# ihash

Multiplatformní nekryptografická hashovací knihovna založená na rundovní funkci AES, podporující rozšířitelný výstup a adresovatelnou proudovou šifru.

V měřeních na 6 hostitelích `x86_64` a `aarch64` se propustnost řezů plné délky umístila na prvním místě mezi 16 testovanými algoritmy, `HashMap` se umístil na prvním místě mezi algoritmy, které prošly kontrolou kvality, a 32 / 64 / 128 / 256 bitů prošlo bez jediného selhání všemi 20 sadami statistických kontrol kvality [smhasher3](https://crates.io/crates/smhasher3) (pro nekryptografické účely, neposkytuje kryptografickou záruku odolnosti proti kolizím).

Univerzální nekryptografické hashovací funkce často čelí dvěma typům inženýrských kompromisů:

- Implementace zaměřené výhradně na rychlost hašové tabulky nezajišťují konzistentní výsledky napříč architekturami.
- Implementace cílené výhradně na hardwarové instrukční sady nelze zkompilovat v prostředí WebAssembly ani v prostředí bez rozšíření AES.

`ihash` poskytuje 32 / 64 / 128 / 256bitové digesty s konzistentními prefixy, streamovaný klíčový proud libovolné délky a 8bajtový stav hashovací tabulky.

Výstup je bitově shodný mezi `x86_64`, `x86`, `aarch64`, vestavěnou skalární zálohou T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) a čistě softwarovým vektorovým zpracováním CPU ([fearless_simd](https://docs.rs/fearless_simd)); podporuje `#![no_std]` i export C ABI.

${ ./bench/overview.md }

## Použití

Úplný příklad kódu najdete v [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), příkaz pro spuštění:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Konfigurace kompilace

Doporučuje se povolit hardwarové AES a základní SIMD funkce v `.cargo/config.toml` ve kořenovém adresáři projektu nebo pracovního prostoru:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Proč je potřeba to zapnout?

- Rust standardně kompiluje pouze pro nejnižší společnou instrukční baseline; bez zapnutého `+aes` se hardwarový AES musí dispatchovat přes tabulku funkčních ukazatelů za běhu a kompilátor jej nemůže inlineovat do vyhledávací smyčky `HashMap` ani do volajících míst krátkých klíčů `<= 128 B`.
- Po zapnutí lze `0..=128 B` napříč crates přímo inlineovat na nativní AES instrukce; při zapnutém `std` se `x86_64` pro `> 128 B` stále automaticky povyšuje podle runtime detekce na `AVX + AES`, `AVX2 + VAES` nebo `AVX-512F + VAES`.
- Rozšíření hardwaru: Intel Westmere (2010), AMD Bulldozer (2011) a novější `x86_64`, stejně jako mainstreamové serverové a desktopové/mobilní `aarch64` procesory, mají původně zabudovaný hardwarový AES.
- Prostředí bez hardwarového AES: vynecháním `rustflags` se automaticky použije vestavěná skalární záložní T-table; `RISC-V` a `WebAssembly` nevyžadují žádnou další konfiguraci; pokud chcete zrychlení čistě softwarovými CPU vektory, zapněte feature `cpu` a volejte `ihash::cpu`.

## Rozhraní

### Výchozí rozhraní bez seedu

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, při zapnutém `std` implementuje `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementuje `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (pod `std` náhodný nezávislý seed pro každé vlákno, pod `no_std` záložní seed `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (po aktivaci `std` jsou poskytovány na základě `hashbrown` a podporují `new()` i `with_capacity(cap)`)

### Modul s explicitním seedem

Při předání pevného seedu `u64` volejte odpovídající funkce v `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivace z `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (poslední dvě vyžadují `std`)

### Čistě softwarový fallback a C rozhraní

- `ihash::cpu` (vyžaduje feature `cpu`): zrcadlí všechny funkce kořenového modulu, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (vyžaduje `std`, sdílí kořenové `HashMapExt` / `HashSetExt`) a podmodul `cpu::seed` a pro volné funkce, `Stream`, `IHasher`, `IBuildHasher` a konstrukci kolekcí se seedem poskytuje vstupní body `*_with_level`, `with_level` a `from_root_with_level` se zadanou `fearless_simd::Level`.
- `ihash::c` (vyžaduje feature `c`): exportuje symboly C ABI odpovídající záhlaví [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` a odpovídající vstupní body `*_seed`). Statickou knihovnu lze sestavit příkazem `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Přepínače funkcí

- `std` (ve výchozím stavu zapnuto): zapíná `HashMap` / `HashSet`, runtime dispatch instrukčních sad, `std::io::Read` a náhodný seed hashovací tabulky pro každé vlákno. Po vypnutí jste v prostředí `#![no_std]`.
- `cpu`: povolí čistě softwarovou implementaci AES s SIMD zálohou v `ihash::cpu`.
- `c`: exportuje stabilní symboly C ABI z `ihash::c`.

## Rozšířený výstup a adresovatelný proud

### Konzistence prefixu a náhodný přístup

Tradiční hash vrací pouze celé číslo pevné délky; potřebujete-li více pseudonáhodných bajtů, často musíte přepočítat se solí. `ihash` rozšiřuje výstup na bajtový proud libovolné délky:

- Bitová shoda prefixu: `hash32`, `hash64`, `hash128`, `hash256` jsou bitově shodné s prvními 4, 8, 16, 32 bajty výstupu `hash_xof` a `Stream`; digesty různých bitových šířek pro stejný vstup lze získat jediným odebráním bez přepočítávání.
- Adresování v konstantním čase: `Stream::seek(pos)` přímo podle čísla bloku vypočítá keystream pro libovolný bajtový offset nebo provede dešifrování XOR na místě, bez sekvenčního generování předchozích bajtů.

### Vhodné scénáře

- Odvození více sad parametrů z jednoho digestu: jedním výpočtem `hash256` nebo čtením `hash_xof` oddělíte více sad indexů Bloomova filtru, váhových tabulek nebo inicializačních vektorů.
- Streamované maskování po segmentech a souběžné čtení: více vláken drží stejný 256bitový kořenový uzel, pomocí `seek` se přesune na vlastní offsety a paralelně provádí `xor_keystream`.
- Deterministické zátěžové testy a generování korpusu: pomocí `Stream` streamovaně generujte reprodukovatelná pseudonáhodná data o velikosti GB, bez předalokování celého bloku paměti.

`Stream` je určen pro vysokorychlostní nekryptografické streamované maskování; pokud potřebujete kryptografickou důvěrnost a záruku odolnosti proti útokům, použijte standardní kryptografické sady.

## Srovnání voleb

Při výběru je kromě propustnosti nutné zvážit také výstupní bitovou šířku, konzistenci mezi platformami a velikost struktury.

### Výstupní šířka a streamovací rozšíření

| Algoritmus | Šířka výstupu (bit) | Rozšířený výstup | Náhodný přístup k výstupnímu proudu |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256 | Podporováno      | Podporováno                         |
| gxhash     | 32 / 64 / 128       | Nepodporováno    | Nepodporováno                       |
| lanehash   | 64 / 128            | Nepodporováno    | Nepodporováno                       |
| xxh3       | 64 / 128            | Nepodporováno    | Nepodporováno                       |
| foldhash   | 64                  | Nepodporováno    | Nepodporováno                       |
| ahash      | 64                  | Nepodporováno    | Nepodporováno                       |
| fxhash     | 32 / 64             | Nepodporováno    | Nepodporováno                       |

32 / 64 bitů je vhodných pro in-memory hashovací tabulky a modulární indexování po segmentech; pro perzistentní adresování obsahu, deduplikaci bloků obsahu nebo cache miliard objektů se doporučuje zvolit 128 / 256 bitů.

`ihash` pomocí compile-time const generics ořezává rundy horní poloviny; volání krátkých digestů nemají žádné dodatečné náklady na rundy.

### Konzistence napříč platformami a runtime prostředí

| Algoritmus | Soulad napříč platformami                                       | Záložní řešení bez hardwarového AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Hardwarová / softwarová / skalární                              | Podporováno                         | Podporováno  |
| gxhash     | Soulad mezi hardwarovými implementacemi stejného hlavního verze | Chyba kompilace                     | Podporováno  |
| lanehash   | Soulad napříč platformami                                       | Podporováno                         | Podporováno  |
| xxh3       | Soulad napříč platformami                                       | Podporováno                         | Podporováno  |
| foldhash   | Nezaručeno                                                      | Podporováno                         | Podporováno  |
| ahash      | Nezaručeno                                                      | Podporováno                         | Podporováno  |
| fxhash     | Nezaručeno                                                      | Podporováno                         | Podporováno  |

`foldhash`, `ahash` a `fxhash` jsou určeny pro jednoprocesové in-memory hashovací tabulky a nezaručují rovnost digestů napříč architekturami; perzistentní ověřování indexů a segmentace cache mezi zařízeními vyžadují multiplatformní bitovou shodu.

### Velikost stavu a režie hashovací tabulky

Následující tabulka uvádí velikosti struktur streamovacích hashovačů a stavu semene tabulky jednotlivých knihoven pro 64bitové cíle (jednotka: bajty; u `ahash` má streamovací stav při softwarové záloze 32 bajtů, při zapnutém hardwarovém AES pro `x86_64` 48 bajtů; u `xxh3` s vlastním semenem/klíčem roste konstruktor na 216 a streamovací stav na 576 bajtů):

| Algoritmus | Stavy v proudovém režimu | Stavy semene tabulky |
| -------- | -------: | ---------: |
| ihash      |                        8 |                    8 |
| gxhash     |                       16 |                   16 |
| lanehash   |                       48 |                   24 |
| xxh3       |                      384 |                    0 |
| foldhash   |                       48 |                    8 |
| ahash      |                       32 |                   32 |
| fxhash     |                        8 |                    0 |
| std        |                       72 |                   16 |

`IBuildHasher` i `IHasher` zabírají jen 8 bajtů, takže při správě obrovského množství malých tabulek je paměťová náročnost metadat nižší a horká cesta může být přímo udržována v jediném 64bitovém univerzálním registru.

${ ./bench/quality.md }

## Principy návrhu

`ihash` kombinuje difuzi rundovní funkce AES s jedinou instrukcí z [gxhash](https://docs.rs/gxhash), vícecestné paralelní pruhy z [lanehash](https://crates.io/crates/lanehash) a skládání stavu v jediném registru z [foldhash](https://docs.rs/foldhash), čímž zajišťuje, že každých 16 bajtů vstupu projde alespoň jednou transformací stavu AES.

V době kompilace se z pevného hlavního seedu pomocí `SplitMix64` vygenerují všechny rundovní konstanty a 16 počátečních klíčů a zabalí se do 64bajtově zarovnané read-only tabulky konstant `TBL`; pro rychlou cestu bez seedu `TBL` předem rozvine `sv0 = F(fin_li[6])` a předem XORované klíče `lane_sv0_li[i] = lane_li[i] ^ sv0`, čímž se ušetří rozvinutí seedu při každém volání.

Níže `F(x) = MixColumns(ShiftRows(SubBytes(x)))` označuje úplnou AES rundu bez klíče, `FL(x) = ShiftRows(SubBytes(x))` označuje závěrečnou AES rundu bez MixColumns, `+` označuje wrapping vektorové sčítání dvou 64bitových kanálů `u64x2::wrapping_add` a čtyřsloupcový broadcast klíče délky je označen jako `lk = [len32; 4]` (při `> 2048 B` se horních 32 bitů složí na `(len as u32) ^ ((len >> 32) as u32)`).

### Stupňovitá absorpce

| Interval délky | Počet paralelních cest | Struktura absorpce a promíchávání                                                                                                                                                                                                                                                                                                                                                               |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                      1 | Celý 16B blok se načte naráz; pro `8..=15 B` se odebírají první a poslední 8 B; pro `4..=7 B` se odebírají první a poslední 4 B; pro `1..=3 B` se použije vzorování `[0, len >> 1, len - 1]`; pro `0 B` se vezme nulový vektor; při přítomnosti semene se nejprve rozvine `sv = F([seed, seed] ^ c)`, pak se vypočítá `u = F(F(b ^ sv) ^ lk)` a výstup se provede feedforwardem `lo = F(u) + u` |
| `17..=32 B`    |                      2 | Dvě paralelní cesty absorbuje první a poslední 16 B a získá `a = F(b0 ^ k0)` a `c = F(b1 ^ k1)`; cesta 0 se nejprve smíchá s `lk` a po jednom kole `F` se spojí s cestou 1: `u = F(F(a ^ lk) ^ c)`; feedforward výstup `lo = F(u) + u`                                                                                                                                                          |
| `33..=64 B`    |                      4 | Čtyři paralelní cesty absorbuje po 32 B ze začátku a ze konce (`[ptr, ptr+16, end-32, end-16]`) a získá `l_i = F(b_i ^ key_i)`, následně vstupuje do 4cestého asymetrického finalizátoru                                                                                                                                                                                                        |
| `65..=128 B`   |                      4 | V prvním kole čtyři cesty absorbuje první 64 B `head[0..4]`; ve druhém kole cesta `i` jako vstup používá symetrické sloty `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) a absorbuje jedno kolo `F`; nulové dodatečné AES koly eliminují diferenční rušení ředěných klíčů a překrývajících se bajtů                                                                                            |
| `129..=512 B`  |                      4 | `129..=192 B` používá rychlou cestu 3 pásů; zbytek absorbuje 64B pásmi s alternací přímého pořadí a permutace poloviční šířky `i ^ 2`; závěrečná sekce zpracuje `end - 128` a `end - 64` a poté se slučuje                                                                                                                                                                                      |
| `513..=2048 B` |                      8 | Krok 128 B s 64B alternativní absorpcí polo-skupin; závěrečná sekce na `end - 128` provádí 32B permutaci slotů `i ^ 2`; slučuje se do 4 cest podle `p_i = F(A_i) ^ A_{i+4}` (`A_i` je stav po absorpci na každé cestě)                                                                                                                                                                          |
| `> 2048 B`     |                     16 | 256B pásmi s alternací mezi mezi-skupinovou výměnou (poloviny `lo`/`hi` prohozeny) a přímou absorpcí, vždy ve vzestupném pořadí adres; `x86` / `x86_64` pro `> 32 KiB` provedou predikci L1 mezipaměti o 768..1152 B dopředu; závěrečná sekce na `end - 256` po absorpci s výměnou skupin provede dvouúrovňové skládání (`m_i = F(A_i) ^ A_{i+8}`, poté `p_i = F(m_i) ^ m_{i+4}`) do 4 cest     |

### Asymetrická finalizace a odvození horních bitů

4cestný stav `[l0, l1, l2, l3]` vstupuje do asymetrického finalizéru, který eliminuje lineární eliminaci izomorfních sloupců a zkrácený rozlišovač:

1. Kanál 0 provede závěrečnou rundu bez MixColumns a XORuje s kanálem 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` jediná `aese` vynechá `aesmc`, `x86` jediná `aesenclast`).
2. Kanál 1 po jedné rundě `F` provede s kanálem 3 64bitové vektorové sčítání a poté bajtově prokládá horní a dolní polovinu: `q1 = zip_u8(F(l1) + l3)`, čímž rozbije sloupcové zarovnání a XOR vyrušení.
3. Sloučí obě větve a přes aritmetický Davies-Meyer feed-forward vydá dolních 128 bitů: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256bitová horní polovina `hi` se zapíná podle potřeby compile-time const genericem `const HI: bool` (`hash32` / `hash64` / `hash128` ji compile-time bez nákladů ořežou) a odvozuje se z `lo`, smíšeného stavu `mix` (při 4cestné finalizaci se bere `q1`, při `0..=16 B` se bere `sv`, při `17..=32 B` se bere výstup cesty 1 `c`), klíče délky `lk` a finalizačních konstant pomocí 3 kaskádovaných AES rund: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Rozšířitelný výstup a proudová šifra

`hash_xof` a `Stream` používají 32bajtový výstup `hash256` jako kořenový uzel `root`:

- Offset `0..32` přímo kopíruje nebo XORuje odpovídající slice `root`, čímž je zaručena bitová shoda prefixu s `hash32` / `hash64` / `hash128` / `hash256`.
- Od 32. bajtu se po 16bajtových blocích provádějí 3 rundy zjednodušeného AES-CTR: číslo bloku `blk = (pos - 32) / 16` vytváří čítač `(blk, blk.wrapping_mul(M_CTR))`, z `root` a konstanty proudu se odvozují 3 sady rundních klíčů `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; po 2 rundách `F` a 1 rundě `FL` se provede závěrečné XOR s `rk0` a výstup.
- Hardwarová cesta počítá paralelně v 8 128bitových cestách (`aarch64` NEON / `x86_64` AES-NI), ve 4 128bitových cestách (32bitové `x86`) nebo ve 4 cestách širokých vektorů (`VAES256` najednou 8 bloků, `VAES512` najednou 16 bloků) a přímo podporuje skok na libovolný offset.

### Hardwarová adaptace a softwarová záloha

- Fúze AES s dvojí sémantikou: v době kompilace se pomocí `AesMode` rozlišuje pořadí fúze XOR pro `PreXor` (nativní makrofúze `aese + aesmc` a skalární T-table na `aarch64`) a `PostXor` (nativní `aesenc` / `aesenclast` na `x86` / `x86_64`); horká smyčka nezavádí žádné dodatečné XOR instrukce.
- Statický inline a runtime dispatch: pod `std` se podle potřeby dispatchuje na `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` nebo skalární T-table; když jsou na `x86` / `x86_64` v době kompilace zapnuty `+aes,+sse2`, `0..=128 B` se přímo inlineuje a `> 128 B` se stále podle runtime detekce automaticky povyšuje na širší backend.
- Čistě softwarové vektorové zpracování ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): pro `<= 128 B` používá 64bajtově zarovnanou 4×1 KiB skalární T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); pro `129..=2048 B` provádí páskové rozdělení na 4/8 cest; pro `> 2048 B` u každé dávky 32 dvojitého pásu lokálně rotuje 4 sady 64bajtových stavových úseků a posouvá 16cestný stav, čímž se eliminuje přetečení registrů; pro streamový výstup `>= 64 B` používá 4 paralelní bloky a 3 kola SIMD CTR. Na základě [fearless_simd](https://docs.rs/fearless_simd) provádí rozdílení bez platformového podmíněného kompilování; backend tabulkového vyhledávání pro široké bajty (NEON `TBL4`, AVX-512, WASM) používá kompletní S-box; AVX2 / SSE4.2 používají věžovité tabulkové vyhledávání v kompozitním tělese `GF((2^4)^2)`; při absenci hardwarového přetáčení bajtů se automaticky přechází na skalární T-table, přičemž výsledky jsou bitově shodné.

### Stav hashovací tabulky a izolace seedu

`IHasher` komprimuje streamovací stav do jediného 8bajtového `u64`: zápis celých čísel pevné délky a slices `0..=64 B` jde rychlou cestou 64×64->128bitového skládacího násobení, zápis slices `> 64 B` se vrací k hlavní 64bitové AES cestě (128bitový výstup `finish_u128` nad stavem provede ještě jedno skládací násobení a vygeneruje horních 64 bitů).

Po aktivaci `std` provádí `IBuildHasher::default()` bezblokový krok zlatého řezu ze slotu se semínkem inicializovaného pomocí vláknově lokálního `RandomState` a odvozuje nezávislé semínko pro každou tabulku. Tím při zachování stavu o velikosti 8 bajtů odolává hashovací záplavě napříč klíči i tabulkami (srovnávací test najdete v [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
