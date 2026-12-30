# ihash

Prekloplatna nekriptografska knjižnica za razlaganje, temelječa na AES krogovnih funkcijah, s podporo razširenega izhoda in naslovljivim tokovnim šifrom.

Train pri meritvah na 6 gostiteljih `x86_64` in `aarch64` je prepustnost za rezine polne dolžine zasedla prvo mesto med 16 testiranimi algoritmi, `HashMap` pa prvo mesto med algoritmi, ki so prestali preverjanje kakovosti, pri čemer so 32 / 64 / 128 / 256-bitne vse brez napak prestale 20 naborov statističnih preverjanj kakovosti [smhasher3](https://crates.io/crates/smhasher3) (za nekriptografske namene, brez kriptografske garancije odpornosti proti trkom).

Splošne nekriptografske zgoščevalne funkcije se pogosto soočajo z dvema vrstama inženirskih kompromisov:

- Implementacije, ki izključno sledijo hitrosti hash tabel, ne zagotavljajo skladnosti rezultatov med arhitekturami.
- Implementacije, namenjene izključno strojnemu naboru ukazov, ki se ne da prevajati v WebAssembly ali v okoljih brez razširitev AES.

`ihash` ponuja 32 / 64 / 128 / 256-bitne povzetke, skladne s predpono, pretočni tok ključev poljubne dolžine in 8-bajtno stanje zgoščevalne tabele.

Izhod je med `x86_64`, `x86`, `aarch64`, vgrajenim skalarnim T-table nadomestnim mehanizmom ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) in čistim CPU programskim vektorskim izvedbom ([fearless_simd](https://docs.rs/fearless_simd)) bitno enak. Podpira `#![no_std]` in izvoz C ABI.

${ ./bench/overview.md }

## Uporaba

Popolno kodo primera si oglejte v [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), ukaz za zagon:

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

  // Javni semenski API je pod `ihash::seed`.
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

### Compiletska nastavitev

Priporočamo, da v `.cargo/config.toml` v korenskem imeniku projekta ali delovnega prostora omogočite strojni AES in osnovne funkcije SIMD:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Zakaj je treba vklopiti?

- Rust privzeto prevaja samo po najnižjem skupnem navodilnem bazenu; če `+aes` ni vključen, strojno AES potrebuje usmerjanje prek klicnih kazalcev v času izvajanja, prevajal pa ga ne more vgraditi v zanko raziskovanja `HashMap` niti v točke klicev za kratke ključe `<= 128 B`.
- Po vklopu je `0..=128 B` mogoče neposredno vgraditi kot izvorna AES navodila prek knjižnic; ob vklopu `std` se na `x86_64` za `> 128 B` še vedno samodejno nadgradi na `AVX + AES`, `AVX2 + VAES` ali `AVX-512F + VAES` prek usmerjanja v času izvajanja.
- Razširjenost strojne opreme: `x86_64` procesorji Intel Westmere (2010), AMD Bulldozer (2011) in kasnejši ter glavni serverji in namizni/prijenosni `aarch64` procesorji so vseh opremljeni s strojnimi AES.
- Okolje brez strojnega AES: izpuščanje `rustflags` samodejno aktivira vgrajeno skalarno T-tabela nadbod; `RISC-V` in `WebAssembly` ne potrebujejo dodatne nastavitve; za pospešitev s čistim CPU programskim vektorjem je mogoče vklopiti lastnost `cpu` in poklicati `ihash::cpu`.

## Vmesnik

### Privzeti vmesnik brez semena

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, pri omogočeni `std` implementira `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementira `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (pod `std` naključno neodvisno seme za vsak navoj, pod `no_std` privzeto seme `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (ob vklopljenem `std` na podlagi `hashbrown`, podpira `new()` in `with_capacity(cap)`)

### Modul z eksplicitnim semenom

Ob prenosu fiksnega `u64` semena pokličite ustrezne funkcije v `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (izpeljano iz `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (zadnji dve zahtevata `std`)

### Čisto programska rezerva in vmesnik C

- `ihash::cpu` (zahteva lastnost `cpu`): zrcali vse funkcije korenne modula, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (zahteva `std`, deli z korenno modulom `HashMapExt` / `HashSetExt`) in podmodul `cpu::seed`, ter za proste funkcije, `Stream`, `IHasher`, `IBuildHasher` in konstruktore množic z semenom zagotavlja vhode `*_with_level`, `with_level` in `from_root_with_level` za določanje `fearless_simd::Level`.
- `ihash::c` (zahteva lastnost `c`): izvozi simbole C ABI, skladne z glavo [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` in ustrezne `*_seed` vstopne točke); za gradnjo statične knjižnice izvedite `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Preklopi funkcij

- `std` (privzeto vklopljeno): omogoči `HashMap` / `HashSet`, usmerjanje nsklopov v času izvajanja, `std::io::Read` in naključna semena razlagalnih tablic za vsak navoj. Po izklopu je v okolju `#![no_std]`.
- `cpu`: omogoči čisto programsko implementacijo AES + rezervno SIMD implementacijo v `ihash::cpu`.
- `c`: izvozi stabilne C ABI simbole v `ihash::c`.

## Razširjeni izhod in naslovljivi tok

### Predponna skladnost in poljubno lociranje

Tradicionalna razlaganja vrnejo samo fiksne širine celih števil; za dodatna psevdonaključna bajta je pogosto treba dodati sol in znova izračunati. `ihash` razširi izhod v poljubno dolgo bajtovni tok:

- Postopena predponna skladnost: `hash32`, `hash64`, `hash128`, `hash256` so biti-za-bitom enaki prvim 4, 8, 16, 32 bajtom izhoda `hash_xof` oziroma `Stream`; večširinski povzetki za isti vhod se izrežejo z enim samim izračunom, brez ponovnega računanja.
- Konstantni čas lociranja: `Stream::seek(pos)` neposredno izračuna ključni tok za poljuben bajtovni odmik ali izvede lokalno XOR dešifriranje, brez zaporednega generiranja predhodnih bajtov.

### Uporabna področja

- Izpeljava več parametrov iz enega povzetka: en izračun `hash256` ali branje `hash_xof`, izrezovanje več sklopov kazalnikov Bloom filtra, utežnih tabel ali inicialnih vektorjev.
- Fragmentirano pretakanje z zavajanjem in sočasno branje: več nitk z istim 256-bitnim korenskim vozliščem `seek` prehaja na svoje premike ter vzporedno izvaja `xor_keystream`.
- Deterministično obremenjevanje in generiranje korpusa: prek `Stream` tokovno generiranje GB-velikih ponovljivih psevdonaključnih obremenitev, brez predhodnega dodeljevanja celotnega bloka pomnilnika.

`Stream` je namenjen visoko hitremu nekriptografskemu tokovnemu mešaniku; za kriptografsko zaupnost in odpornost proti napadom je treba uporabiti standardni kriptografski nsklop.

## Primerjava izbire

Pri izbiri je treba poleg prepustnosti oceniti še izhodno bitno širino, medplatformsko skladnost in velikost strukture.

### Izhodna širina v bitih in tokovna razširitev

| Algoritem | Širina izhoda (biti) | Razširjen izhod | Naključno pozicioniranje izhodnega toka |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256  | Podprto         | Podprto                                 |
| gxhash    | 32 / 64 / 128        | Ni podprto      | Ni podprto                              |
| lanehash  | 64 / 128             | Ni podprto      | Ni podprto                              |
| xxh3      | 64 / 128             | Ni podprto      | Ni podprto                              |
| foldhash  | 64                   | Ni podprto      | Ni podprto                              |
| ahash     | 64                   | Ni podprto      | Ni podprto                              |
| fxhash    | 32 / 64              | Ni podprto      | Ni podprto                              |

32 / 64 bitov je ustrezno za pomnilniške razlagalne tablice in kosčenje po modulu; za trajno vsebinsko naslovljanje, vsebinsko kosčenje za odstranjevanje podvojenosti ali predpomnjenje milijardnih objektov priporočamo 128 / 256 bitov.

`ihash` prek splošnih konstant ob prevajanju odseka zgorajšnja polovica krogov; klici kratkih povzetkov nimajo dodatnih krogovnih stroškov.

### Medplatformna skladnost in okolje izvajanja

| Algoritem | Medplatformna skladnost                             | Brez strojnega AES zasega | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Strojno / programska implementacija / skalarno      | Podprto                   | Podprto      |
| gxhash    | Skladno med strojnimi enotami iste glavne različice | Napaka pri prevajanju     | Podprto      |
| lanehash  | Medplatformno skladno                               | Podprto                   | Podprto      |
| xxh3      | Medplatformno skladno                               | Podprto                   | Podprto      |
| foldhash  | Ni zagotovljeno                                     | Podprto                   | Podprto      |
| ahash     | Ni zagotovljeno                                     | Podprto                   | Podprto      |
| fxhash    | Ni zagotovljeno                                     | Podprto                   | Podprto      |

`foldhash`, `ahash` in `fxhash` so namenjeni enoprogemnim pomnilniškim razlagalnim tablicam in ne zagotavljajo izravnosti povzetkov med arhitekturami; za trajno indeksno preverjanje in prekloplatno kosčenje predpomnjenja je potrebna biti-za-bitom enostavna prekloplatna skladnost.

### Velikost stanja in stroški zgoščevalne tabele

Spodaj so velike strukture tokovnih hešalnih in tabličnih stanj semena za 64-bitno ciljno okolje (enota: bajti; `ahash` programska rezerva tokovno stanje 32 bajta, ob vklopu `x86_64` strojnega AES 48 bajtov; `xxh3` z lastnim semenom/ključem konstruktor in tokovno stanje naraščata na 216 oziroma 576 bajtov):

| Algoritem | Stanje toka | Stanje semena tabele |
| -------- | -------: | ---------: |
| ihash     |           8 |                    8 |
| gxhash    |          16 |                   16 |
| lanehash  |          48 |                   24 |
| xxh3      |         384 |                    0 |
| foldhash  |          48 |                    8 |
| ahash     |          32 |                   32 |
| fxhash    |           8 |                    0 |
| std       |          72 |                   16 |

`IBuildHasher` in `IHasher` oba zasedeta samo 8 bajtov; pri vzdrževanju številnih majhnih tablic je pomnilniška poraba meta podatkov nižja, vroča pot pa se lahko neposredno ohrani v enem 64-bitnem splošnem registru.

${ ./bench/quality.md }

## Zasnovno načelo

`ihash` združuje pospeševanje enonaredovni AES krogovni funkcije iz [gxhash](https://docs.rs/gxhash), večnaredno vzporedno trako iz [lanehash](https://crates.io/crates/lanehash) in enoregistrsko zlaganje stanja iz [foldhash](https://docs.rs/foldhash), da zagotovi, da vsakih 16 bajtov vhoda vsaj enkrat preživi transformacijo AES stanja.

Ob prevajanju iz fiksnega glavnega semena prek `SplitMix64` se generira vseh krogovnih konstant in 16 začetnih ključev in se spakira v 64-bajtno poravnano bralno konstantno tabelo `TBL`; za hitro pot brez semena `TBL` predhodno razširi `sv0 = F(fin_li[6])` in predhodno XOR ključ `lane_sv0_li[i] = lane_li[i] ^ sv0`, s čimer se izpusti razširjanje semena pri vsakem klicu.

Spodaj je `F(x) = MixColumns(ShiftRows(SubBytes(x)))` popolna brezključna AES krogovna funkcija, `FL(x) = ShiftRows(SubBytes(x))` končna AES krogovna funkcija brez mešanja stolpcev, `+` označuje zavrtljivo vektorsko seštevanje dveh 64-bitnih kanalov `u64x2::wrapping_add`, štiristolpčno razširjeno dolžinsko ključ pa se označi z `lk = [len32; 4]` (pri `> 2048 B` se zgorajšnjih 32 bitov zloži v `(len as u32) ^ ((len >> 32) as u32)`).

### Stopnjska absorpcija

| Razred dolžine | Število vzporednih poti | Struktura absorpcije in mešanja                                                                                                                                                                                                                                                                                                                                                                      |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                       1 | Nalaganje celotnega bloka `16 B`; `8..=15 B` podvojen 8B glava in rep; `4..=7 B` podvojen 4B glava in rep; `1..=3 B` vzorčenje `[0, len >> 1, len - 1]`; `0 B` nullni vektor; pri semenu najprej razširi `sv = F([seed, seed] ^ c)`, izračuna `u = F(F(b ^ sv) ^ lk)`, nato napredni izhod `lo = F(u) + u`                                                                                           |
| `17..=32 B`    |                       2 | Dve vzporedni poti absorbirata glavo in rep 16B, da dobimo `a = F(b0 ^ k0)` in `c = F(b1 ^ k1)`; pot 0 najprej meša v `lk`, en krog `F`, nato se združi s potjo 1: `u = F(F(a ^ lk) ^ c)`, napredni izhod `lo = F(u) + u`                                                                                                                                                                            |
| `33..=64 B`    |                       4 | Štirije vzporedne poti absorbirajo po 32B glave in repa (`[ptr, ptr+16, end-32, end-16]`), da dobimo `l_i = F(b_i ^ key_i)`, nato vstop v 4-potni nesimetrični končevalnik                                                                                                                                                                                                                           |
| `65..=128 B`   |                       4 | V prvem krogu štiri poti absorbirajo prvih 64B `head[0..4]`; v drugem krogu pot `i` kot vhod uporabi simetrični vtič `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) in absorbira en krog `F`; nič dodanih AES krogov – odprava redkih ključev in prekrivajočih se diferencialnih parov bytov                                                                                                        |
| `129..=512 B`  |                       4 | `129..=192 B` uporablja hitro pot s 3 pasovi; ostalo po 64B pasovih izmenično v naravnem vrstnem redu in polovično široki menjavi `i ^ 2`, obdelava končnega odseka pri `end - 128` in `end - 64`, nato združitev                                                                                                                                                                                    |
| `513..=2048 B` |                       8 | Korak 128B, izmenična absorpcija polovičnih skupin 64B; končni odsek pri `end - 128` z 32B menjavo `i ^ 2`, združitev na 4 poti po `p_i = F(A_i) ^ A_{i+4}` (`A_i` je stanje po absorpciji vsake poti)                                                                                                                                                                                               |
| `> 2048 B`     |                      16 | Po 256B pasovih izmenično čez skupine (menjava polovičnih skupin `lo`/`hi`) in v naravnem vrstnem redu, vedno v naraščajočem vrstnem redu naslovov; `x86` / `x86_64` pri `> 32 KiB` predhodno pridobivanje v L1 predpomnilnik 768..1152 B naprej; končni odsek `end - 256` z menjavo skupin in absorpcijo, nato dvojnja zložitev (`m_i = F(A_i) ^ A_{i+8}`, nato `p_i = F(m_i) ^ m_{i+4}`) na 4 poti |

### Asimetrični zaključek in odvoda zgorajšnje polovice

Stanje 4 poti `[l0, l1, l2, l3]` vstopi v asimetrični zaključevalec za odstranjevanje izomorfne linearne eliminacije stolpcev in razločevalca odrezanja:

1. Kanal 0 izvede končno krogovno funkcijo brez mešanja stolpcev in XOR z kanalom 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` eno samo `aese`, brez `aesmc`; `x86` eno samo `aesenclast`).
2. Kanal 1 prek enega kroga `F` se z kanalom 3 sešteje v 64-bitnem vektorskem načinu in po bajtih prepleta zgorajšjo in spodnjo polovico: `q1 = zip_u8(F(l1) + l3)`, s čimer se razbije poravnava stolpcev in XOR zapiranje.
3. Združevanje dveh vej in aritmetični Davies-Meyer sprednji prenos iz spodnjih 128 bitov: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Zgorajšnja 256-bitna polovica `hi` se po potrebi vklopi prek splošne prevodne konstante `const HI: bool` (`hash32` / `hash64` / `hash128` ob prevajanju brez dodatnih stroškov odseka), izpeljana iz `lo`, mešanega stanja `mix` (4-kanalni zaključek vzame `q1`, `0..=16 B` vzame `sv`, `17..=32 B` vzame izhod 1. poti `c`), dolžinskega ključa `lk` in zaključevalnih konstant prek 3 zaporednih AES krogov: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Razširjen izhod in tokovni šifrov

`hash_xof` in `Stream` uporabita 32 bajtov izhoda `hash256` kot korensko vozlišče `root`:

- Odmik `0..32` neposredno kopira ali XOR ustrezen odsek `root`, s čimer se zagotovi biti-za-bitom enostavna predponna skladnost z `hash32` / `hash64` / `hash128` / `hash256`.
- Od 32. bajta naprej se v 16-bajtnih blokih izvaja 3-krožni poenostavljeni AES-CTR: številka bloka `blk = (pos - 32) / 16` sestavi števec `(blk, blk.wrapping_mul(M_CTR))`, iz `root` in tokovne konstante se izpeljejo 3 sklopi krogovnih ključev `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, po 2 krogih `F` in 1 krogu `FL` pa se zaključi s končnim XOR-om z `rk0` in izpiše rezultat.
- Strojna pot se vzporedno izračunava v 8 poteh po 128 bitov (`aarch64` NEON / `x86_64` AES-NI), v 4 poteh po 128 bitov (32-bitni `x86`) ali v 4 poteh s širokimi vektorji (`VAES256` po 8 blokov naenkrat, `VAES512` po 16 blokov naenkrat) in neposredno podpira skoke na poljuben odmik.

### Strojna prilagoditev in programska nadbod

- Dvoznačna AES zlitje: ob prevajanju prek `AesMode` loči `PreXor` (`aarch64` izvorno `aese + aesmc` makro zlitje in skalarno T-tabela) od `PostXor` (`x86` / `x86_64` izvorno `aesenc` / `aesenclast`) vrstni red XOR zlitja, vroča zanka ne uvede dodatnih XOR navodil.
- Statično vgrajanje in usmerjanje v času izvajanja: pod `std` po potrebi usmeri na `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` ali skalarno T-tabela; `x86` / `x86_64` ob prevajanju s `+aes,+sse2`, `0..=128 B` se neposredno vgradi, `> 128 B` pa se še vedno samodejno nadgradi na širšo zadnjo prek usmerjanja v času izvajanja.
- Čista programska vektorska izvedba ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` potuje po 64-bajtno poravnani 4×1 KiB skalarni T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` potuje po 4 / 8-kanalnem prugočnem blokiranju, `> 2048 B` ob vsakih 32 skupinah v dvojni prugi obdeluje 4 skupine 64B stanj in klicnih rezkov z lokalno rotacijo za napredovanje 16-kanalnega stanja, s čimer se odpravi preliv registerjev; `>= 64 B` pretočni izhod potuje po 4-bločnem vzporednem 3-krogovnem SIMD CTR; temelji na [fearless_simd](https://docs.rs/fearless_simd) s pogojnim usmerjanjem brez platformnih pogojev, širokobajtni iskalni mehanizmi (NEON `TBL4`, AVX-512, WASM) uporabljajo celotno S-box tabelo, AVX2 / SSE4.2 uporablja `GF((2^4)^2)` kompozitno področje stolpčno iskanje, pri odsotnosti strojnega zamenjavanja bajtov se samodejno umakne v skalarno T-table, rezultati so bitno enaki.

### Stanje razlagalne tablice in izolacija semena

`IHasher` stisne tokovno stanje v en sam 8-bajt `u64`: fiksne dolžine celi in odseki `0..=64 B` gredo po hitri 64×64→128-bitni zlagalni množitveni poti, odseki `> 64 B` se vrnejo na glavno AES 64-bitno pot (128-bitni izhod `finish_u128` za stanje še enkrat zloži množenje za zgornjih 64 bitov).

Ob vklopljenem `std` `IBuildHasher::default()` iz semenskega mesta, inicializiranega iz nitno lokalnega `RandomState`, izvaja brezključni korak zlatomernika in zvijanje za odvajanje neodvisne semena za vsako tabelo, hkrati ohranja stanje velike 8 bajtov in se upira preplavi zatajnih vrednosti prek ključev ali prek tabel (primerjalni testi v [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
