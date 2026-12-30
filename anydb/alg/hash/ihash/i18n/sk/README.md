# ihash

Medziplatformová nekryptografická hašovacia knižnica založená na rundovej funkcii AES, ktorá podporuje rozšíriteľný výstup a adresovateľnú prúdovú šifru.

Pri skutočných meraniach na 6 hostoch s architektúrou `x86_64` a `aarch64` dosiahol plný prietok rezov všetkých dĺžok prvé miesto medzi 16 testovanými algoritmami, `HashMap` obsadil prvé miesto medzi algoritmami, ktoré prešli kontrolou kvality, a 32 / 64 / 128 / 256-bitové verzie všetky bez jediného zlyhania prešli 20 štatistickými testami kvality [smhasher3](https://crates.io/crates/smhasher3) (nie je určený na kryptografické účely, nezaistuje kryptografickú odolnosť voči kolíziám).

Univerzálne nekryptografické hašovacie funkcie často čelia dvom typom inžinierskych kompromisov:

- Implementácie zamerané výlučne na rýchlosť hašovej tabuľky nezaistiujú konzistentné výsledky naprieč architekturami.
- Implementácie prispôsobené výlučne hardvérovým sady inštrukcií nie je možné kompilovať v prostredí WebAssembly ani bez rozšírenia AES.

`ihash` poskytuje 32 / 64 / 128 / 256-bitové prefixovo konzistentné digesty, prúdový kľúčový tok ľubovoľnej dĺžky a 8-bajtový stav hašovacej tabuľky.

Výstup je po bitoch identický medzi `x86_64`, `x86`, `aarch64`, vstavanou skalárnou zálohou T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) a čistým softvérovým vektorovým riešením pre CPU ([fearless_simd](https://docs.rs/fearless_simd)); podporuje `#![no_std]` a export cez C ABI.

${ ./bench/overview.md }

## Použitie

Úplný ukážkový kód nájdete v [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); príkaz na spustenie:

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

  // Predvolené API bez semienka (deterministické a bitovo presné naprieč x86_64, aarch64 a čistým CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Hash s rozšíriteľným výstupom (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Streamová šifra s náhodnou lokalitou (predvolený kľúč bez semienka alebo kľúčový tok s semienkom).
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

### Konfigurácia kompilácie

V korenskem imeniku projekta ali delovnega prostora v `.cargo/config.toml` priporočamo omogočanje strojnega AES in osnovnih funkcij SIMD:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Prečo je potrebné to zapnúť?

- Rust predvolene kompiluje iba podľa najnižšej spoločnej základnej úrovne inštrukcií; ak nie je zapnuté `+aes`, hardvérové AES sa musí za behu dispatchovať cez tabuľku funkčných ukazovateľov a kompilátor ho nemôže inlinovať do vyhľadávacej slučky `HashMap` ani do volacích miest pre krátke kľúče `<= 128 B`.
- Po zapnutí sa `0..=128 B` môže medzi cratemi priamo inlineovať na natívne AES inštrukcie; pri zapnutom `std` sa `x86_64` pre `> 128 B` stále automaticky povýši podľa detekcie za behu na `AVX + AES`, `AVX2 + VAES` alebo `AVX-512F + VAES`.
- Rozšírenosť hardvéru: Intel Westmere (2010), AMD Bulldozer (2011) a neskoršie `x86_64` procesory, ako aj bežné serverové a desktopové/mobilné `aarch64` procesory, majú natívnu hardvérovú AES.
- Prostredie bez hardvérového AES: vynechaním `rustflags` sa automaticky použije vstavaná skalárna T-table záloha; `RISC-V` a `WebAssembly` nevyžadujú dodatočnú konfiguráciu; ak potrebujete zrýchlenie čisto CPU softvérovými vektormi, zapnite feature `cpu` a volajte `ihash::cpu`.

## Rozhranie

### Predvolené rozhranie bez semena

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, pri zapnutom `std` implementuje `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementuje `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (v `std` náhodné nezávislé semeno pre každé vlákno, v `no_std` záložné semeno `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (pri zapnutom `std` poskytované na báze `hashbrown`, podporujú `new()` a `with_capacity(cap)`)

### Modul s explicitným seedom

Pri odovzdaní pevného semena `u64` volajte príslušnú funkciu v `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (odvodené z `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (posledné dve vyžadujú `std`)

### Čisto softvérová záloha a C rozhranie

- `ihash::cpu` (vyžaduje feature `cpu`): zrkadlí všetky funkcie koreňového modulu, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (vyžaduje `std`, zdieľa koreňové `HashMapExt` / `HashSetExt`) a podmodul `cpu::seed` a pre voľné funkcie, `Stream`, `IHasher`, `IBuildHasher` a konštrukciu kolekcií so semenom poskytuje vstupy `*_with_level`, `with_level` a `from_root_with_level` s určeným `fearless_simd::Level`.
- `ihash::c` (vyžaduje feature `c`): exportuje symboly C ABI zhodné s hlavičkovým súborom [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` a zodpovedajúce vstupné body `*_seed`); statickú knižnicu možno zostaviť príkazom `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Prepínače funkcií

- `std` (predvolene zapnuté): zapína `HashMap` / `HashSet`, dispatch inštrukčných sád za behu, `std::io::Read` a náhodné semeno hašovacej tabuľky pre každé vlákno. Po vypnutí sa nachádzate v prostredí `#![no_std]`.
- `cpu`: Povoľuje čisto softvérovú implementáciu AES v `ihash::cpu` s zálohovým SIMD riešením.
- `c`: Exportuje stabilné C ABI symboly v `ihash::c`.

## Rozšírený výstup a adresovateľný prúd

### Zhoda prefixu a náhodné pozicionovanie

Tradičné haše vracajú iba celé číslo pevnej dĺžky; keď potrebujete viac pseudonáhodných bajtov, často musíte pridať soľ a prepočítať. `ihash` rozširuje výstup na bajtový prúd ľubovoľnej dĺžky:

- Bitová zhoda prefixu: `hash32`, `hash64`, `hash128`, `hash256` sú bitovo zhodné s prvými 4, 8, 16, 32 bajtmi výstupu `hash_xof` a `Stream`; digesty viacerých bitových šírok pre ten istý vstup možno získať jedným rezom bez prepočítavania.
- Pozicionovanie v konštantnom čase: `Stream::seek(pos)` priamo podľa čísla bloku vypočíta kľúčový prúd pre ľubovoľný bajtový posun alebo vykoná in-place XOR dešifrovanie bez potreby sekvenčného generovania predchádzajúcich bajtov.

### Scenáre použitia

- Odvodenie viacerých sád parametrov z jedného digestu: jedným výpočtom `hash256` alebo čítaním `hash_xof` rozdeľte viacero indexov Bloomovho filtra, váhových tabuliek alebo inicializačných vektorov.
- Prúdová obfuskácia po častiach a súbežné čítanie: viacero vlákien drží ten istý 256-bitový koreňový uzol, `seek` na vlastné offsety a paralelne vykonáva `xor_keystream`.
- Deterministické záťažové testovanie a generovanie korpusov: cez `Stream` prúdovo generujte reprodukovateľnú pseudonáhodnú záťaž rádovo v GB bez predalokácie celej pamäte.

`Stream` je určený pre vysokorýchlostné nekryptografické prúdové obfuskácie; ak potrebujete kryptografickú dôvernosť a záruky odolnosti proti útokom, použite štandardný kryptografický balík.

## Porovnanie výberu

Pri výbere je okrem priepustnosti potrebné zhodnotiť aj šírku výstupu, konzistenciu medzi platformami a veľkosť štruktúry.

### Šírka výstupu a prúdové rozšírenie

| Algoritmus | Výstupná bitovosť   | Rozšírený výstup | Náhodné pozicovanie výstupného prúdu |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256 | Podporovaný      | Podporovaný                          |
| gxhash     | 32 / 64 / 128       | Nepodporovaný    | Nepodporovaný                        |
| lanehash   | 64 / 128            | Nepodporovaný    | Nepodporovaný                        |
| xxh3       | 64 / 128            | Nepodporovaný    | Nepodporovaný                        |
| foldhash   | 64                  | Nepodporovaný    | Nepodporovaný                        |
| ahash      | 64                  | Nepodporovaný    | Nepodporovaný                        |
| fxhash     | 32 / 64             | Nepodporovaný    | Nepodporovaný                        |

32 / 64 bitov je vhodných pre pamäťové hašovacie tabuľky a modulo pri shardovaní; pre perzistentné adresovanie obsahu, deduplikáciu po blokoch obsahu alebo cache s miliardami objektov sa odporúča zvoliť 128 / 256 bitov.

`ihash` pomocou kompilačných konštantných generík orezáva rundy hor

### Konzistencia naprieč platformami a runtime prostredie

| Algoritmus | Platformovo konzistentný                              | Záloha bez hardvérovej AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Hardvér / softvér / skalárne                          | Podporovaný                | Podporovaný  |
| gxhash     | Konzistentný medzi hardvérmi tej istej hlavnej verzie | Chyba kompilácie           | Podporovaný  |
| lanehash   | Platformovo konzistentný                              | Podporovaný                | Podporovaný  |
| xxh3       | Platformovo konzistentný                              | Podporovaný                | Podporovaný  |
| foldhash   | Nie je zaručený                                       | Podporovaný                | Podporovaný  |
| ahash      | Nie je zaručený                                       | Podporovaný                | Podporovaný  |
| fxhash     | Nie je zaručený                                       | Podporovaný                | Podporovaný  |

`foldhash`, `ahash` a `fxhash` sú určené pre pamäťové hašovacie tabuľky v rámci jedného procesu a nezaručujú zhodu digestov medzi architekturami; overovanie perzistentných indexov a shardovanie medz pamäte naprieč koncovými bodmi vyžadujú medziplatformovú bitovú zhodu.

### Veľkosť stavu a réžia hashovacej tabuľky

Nasleduje veľkosť štruktúr prúdových hasherov a stavu seedu tabuľky jednotlivých knižníc na 64-bitovom cieli (jednotka: bajty; `ahash` má pri softvérovom fallbacku prúdový stav 32 bajtov a pri zapnutej hardvérovej AES na `x86_64` 48 bajtov; `xxh3` pri vlastnom seede/kľúči zvyšuje konštruktor a prúdový stav na 216 a 576 bajtov):

| Algoritmus | Stav prúdu | Stav tabuľky semien |
| -------- | -------: | ---------: |
| ihash      |          8 |                   8 |
| gxhash     |         16 |                  16 |
| lanehash   |         48 |                  24 |
| xxh3       |        384 |                   0 |
| foldhash   |         48 |                   8 |
| ahash      |         32 |                  32 |
| fxhash     |          8 |                   0 |
| std        |         72 |                  16 |

`IBuildHasher` aj `IHasher` zabierajú len 8 bajtov; pri udržiovaní veľkého množstva malých tabuliek je spotreba metadata v pamäti nižšia a horúca cesta sa môže priamo držať v jednom 64-bitovom všeobecnom registri.

${ ./bench/quality.md }

## Princíp dizajnu

`ihash` kombinuje šírenie funkcie kolu AES v jedinej inštrukcii z [gxhash](https://docs.rs/gxhash), viacstopové paralelné pásy z [lanehash](https://crates.io/crates/lanehash) a skládanie stavu jedného registra z [foldhash](https://docs.rs/foldhash), čím zaručuje, že každý vstup 16 bajtov prejde aspoň jedným kolom transformácie stavu AES.

V čase kompilácie sa z pevného hlavného semena cez `SplitMix64` generujú všetky rundové konštanty a 16 počiatočných kľúčov, ktoré sa balia do 64-bajtovo zarovnanej read-only konštantnej tabuľky `TBL`; pre rýchlu cestu bez semena `TBL` vopred rozvinie `sv0 = F(fin_li[6])` a pred-XOR kľúče `lane_sv0_li[i] = lane_li[i] ^ sv0`, čím sa ušetrí rozvíjanie semena pri každom volaní.

V nasledujúcom texte `F(x) = MixColumns(ShiftRows(SubBytes(x)))` označuje úplnú rundu AES bez kľúča, `FL(x) = ShiftRows(SubBytes(x))` označuje záverečnú rundu AES bez miešania stĺpcov, `+` označuje wrapping vektorové sčítanie dvoch 64-bitových kanálov `u64x2::wrapping_add` a štvorstĺpcová broadcast dĺžková kľúč sa označuje `lk = [len32; 4]` (pri `> 2048 B` sa horných 32 bitov zloží na `(len as u32) ^ ((len >> 32) as u32)`).

### Stupňovaná absorpcia

| Rozsah dĺžky   | Počet paralelných kanálov | Štruktúra absorpcie a zmiešania                                                                                                                                                                                                                                                                                                                                        |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                         1 | Načítanie celého bloku `16 B`, `8..=15 B` dve 8B na začiatku a konci, `4..=7 B` dve 4B na začiatku a konci, `1..=3 B` vzorkovanie `[0, len >> 1, len - 1]`, `0 B` nulový vektor; ak je prítomné semeno, najprv rozvinúť `sv = F([seed, seed] ^ c)`, vypočítať `u = F(F(b ^ sv) ^ lk)`, potom predovzbušený výstup `lo = F(u) + u`                                      |
| `17..=32 B`    |                         2 | Dve paralelné kanály absorbujú 16B na začiatku a konci: `a = F(b0 ^ k0)` a `c = F(b1 ^ k1)`; kanál 0 najprv zmieša `lk` cez jedno koleso `F`, potom sa slúči s kanálom 1: `u = F(F(a ^ lk) ^ c)`, predovzbušený výstup `lo = F(u) + u`                                                                                                                                 |
| `33..=64 B`    |                         4 | Štyri paralelné kanály absorbujú 32B na začiatku a 32B na konci (`[ptr, ptr+16, end-32, end-16]`): `l_i = F(b_i ^ key_i)`, vstup do 4-kanálového asymetrického finalizéra                                                                                                                                                                                              |
| `65..=128 B`   |                         4 | Prvé koleso: štyri kanály absorbujú prvých 64B `head[0..4]`; druhé koleso: kanál `i` ako vstup berie symetrické sloty `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) a absorbuje jedno koleso `F`; nulové dodatočné AES kolesá eliminujú zriedené kľúče a diferenčné zrušenie prekrývajúcich sa bájty                                                                 |
| `129..=512 B`  |                         4 | `129..=192 B` prechádza rýchlu cestou 3 pruhov; zvyšok sa absorbuje po 64B pruhoch striedavo v priamom poradí so zámenou polovičných slotov `i ^ 2`; záverečná časť po spracovaní `end - 128` a `end - 64` sa slučuje                                                                                                                                                  |
| `513..=2048 B` |                         8 | Krokovanie 128B, 64B striedané polozskupinové absorpcie; záverečná časť na `end - 128` vykonáva 32B zámenu slotov `i ^ 2`; slučenie do 4 kanálov podľa `p_i = F(A_i) ^ A_{i+4}` (`A_i` je stav po absorpcii v danom kanáli)                                                                                                                                            |
| `> 2048 B`     |                        16 | Absorpcia po 256B pruhoch striedavo prekrížene (výmena polozskupín `lo`/`hi`) a v priamom poradí, vždy v rastúcom poradí adries; na `x86` / `x86_64` pri `> 32 KiB` predkladanie L1 kóty 768..1152 B vopred; záverečná časť `end - 256` po výmene skupiny absorpcie a zložení v dvoch úroviach (`m_i = F(A_i) ^ A_{i+8}`, potom `p_i = F(m_i) ^ m_{i+4}`) do 4 kanálov |

### Asymetrické finalizovanie a odvodenie horných bitov

4-cestný stav `[l0, l1, l2, l3]` vstupuje do asymetrického finalizéra, aby eliminoval izomorfnú stĺpcovú lineárnu elimináciu a trun­kačné diskriminátory:

1. Kanál 0 vykoná záverečnú rundu bez miešania stĺpcov a XOR-uje s kanálom 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` jedinou inštrukciou `aese` vynecháva `aesmc`, `x86` jedinou inštrukciou `aesenclast`).
2. Kanál 1 po jednej runde `F` vykoná 64-bitové vektorové sčítanie s kanálom 3 a potom bajtovo prepletie hornú a dolnú polovicu: `q1 = zip_u8(F(l1) + l3)`, čím rozptýli zarovnanie stĺpcov a XOR vzájomné vyrušenie.
3. Obe vetvy sa zlúčia a cez aritmetický Davies-Meyer feed-forward vydávajú dolných 128 bitov: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256-bitová horná polovica `hi` sa zapína podľa potreby kompilačnou konštantnou generikou `const HI: bool` (pri `hash32` / `hash64` / `hash128` sa oreže s nulovou režiou v čase kompilácie) a odvádza sa z `lo`, miešaného stavu `mix` (pri 4-cestnom finalizovaní sa berie `q1`, pri `0..=16 B` sa berie `sv`, pri `17..=32 B` sa berie výstup cesty 1 `c`), dĺžkového kľúča `lk` a finalizujúcich konštánt cez 3 zreťazené rundy AES: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Rozšírený výstup a prúdová šifra

`hash_xof` a `Stream` používajú 32 bajtov výstupu `hash256` ako koreňový uzol `root`:

- Na offsete `0..32` sa priamo kopíruje alebo XOR-uje zodpovedajúci rez `root`, čím sa zaručuje bitová zhoda prefixu s `hash32` / `hash64` / `hash128` / `hash256`.
- Od 32. bajtu sa vykonávajú 3 koly zjednodušeného AES-CTR v 16-bajtových blokoch: číslo bloku `blk = (pos - 32) / 16` konštruuje počítadlo `(blk, blk.wrapping_mul(M_CTR))`, z `root` a prúdových konštánt sa odvodia 3 sady kolových kľúčov `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, po 2 kolách `F` a 1 kole `FL` sa výstup ukončí konečným XOR s `rk0`.
- Hardvérová cesta pracuje s 8 cestami po 128 bitoch (`aarch64` NEON / `x86_64` AES-NI), 4 cestami po 128 bitoch (32-bitový `x86`) alebo 4 cestami s širokými vektormi (`VAES256` po 8 blokov, `VAES512` po 16 blokov) v paralelnom réžime a priamo podporuje preskok na ľubovoľný ofsad.

### Hardvérová adaptácia a softvérová záloha

- Fúzia AES s dvojitou sémantikou: v čase kompilácie `AesMode` rozlišuje poradie XOR fúzie `PreXor` (`aarch64` natívna makro-fúzia `aese + aesmc` a skalárna T-table) a `PostXor` (`x86` / `x86_64` natívne `aesenc` / `aesenclast`); horúca slučka nepridáva žiadne dodatočné XOR inštrukcie.
- Statické inlineovanie a dispatch za behu: v `std` sa podľa potreby dispatchuje na `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` alebo skalárnu T-table; pri `x86` / `x86_64` so zapnutým `+aes,+sse2` v čase kompilácie sa `0..=128 B` priamo inlineuje a `> 128 B` sa stále automaticky povýši podľa detekcie za behu na širší backend.
- Čisté softvérové vektorové riešenie ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): pri `<= 128 B` používa 4 × 1 KiB skalárnu T-table so zarovnaním na 64 bajtov ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); pri `129..=2048 B` využíva 4- alebo 8-cestné pásové blokovanie; pri `> 2048 B` v každej dávke 32 dvojíc pásov lokálne rotuje 4 skupiny 64B stavových reznov a postupuje cez 16 ciest stavu, čím sa eliminuje pretečenie registrov; pri streamovacom výstupe `>= 64 B` využíva 4 paralelné bloky a 3 kolá SIMD CTR; na základe [fearless_simd](https://docs.rs/fearless_simd) bez podmieneného kompilovania podľa platformy – backendy s tabuľkovým vyhľadávaním širokých bajtov (NEON `TBL4`, AVX-512, WASM) používajú úplnú S-box tabuľku, AVX2 / SSE4.2 používajú vežové tabuľkové vyhľadávanie v kompozitnom poli `GF((2^4)^2)`; pri absencii hardvérového premiešavania bajtov sa automaticky prechádza na skalárnu T-table, výsledky sú po bitoch identické.

### Stav hašovacej tabuľky a izolácia semena

`IHasher` komprimuje prúdový stav na jediný 8-bajtový `u64`: zápisy celých čísel pevnej dĺžky a rezov `0..=64 B` prechádzajú rýchlou cestou zloženého násobenia 64×64->128 bitov; zápisy rezov `> 64 B` sa vracajú k hlavnej 64-bitovej AES ceste (128-bitový výstup `finish_u128` vykoná na stave ďalšie zložené násobenie na generovanie horných 64 bitov).

Pri zapnutom `std` vykoná `IBuildHasher::default()` bezblokový krok zlatého rezu zo slotu so seedom inicializovaného pomocou vlákno-lokálneho `RandomState` a zložením odvodené nezávislé seedy pre jednotlivé tabuľky; tým pri zachovaní objemu stavu 8 bajtov odoláva hashovému záplavu naprieč kľúčmi aj tabuľkami (porovnávacie testy pozri v [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
