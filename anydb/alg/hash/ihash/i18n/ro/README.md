# ihash

Bibliotecă de hachuire necriptografică cross-platform bazată pe funcția de rundă AES, cu suport pentru ieșiri extensibile și criptoflă adresabilă.

În testele pe 6 gazde `x86_64` și `aarch64`, throughput-ul pentru slice-uri de lungime complet a ocupat primul loc printre cele 16 algoritme testate, `HashMap` a ocupat primul loc printre algoritmele care au trecut verificările de calitate, iar pe 32 / 64 / 128 / 256 de biți toate au trecut fără nicio eșecă cele 20 de verificări statistice de calitate din [smhasher3](https://crates.io/crates/smhasher3) (nu este destinat utilizării criptografice, nu oferă garanții de rezistență la coliziuni criptografice).

Hashingul necriptografic general se confruntă adesea cu două tipuri de compromisuri de inginerie:

- Implementări orientate exclusiv spre viteză în tabelele de hash, fără garanția unor rezultate identice între arhitecturi.
- Implementări destinate exclusiv seturilor de instrucțiuni hardware, care nu pot fi compilate în medii WebAssembly sau fără extensii AES.

`ihash` oferă digesturi cu prefix consistent pe 32 / 64 / 128 / 256 de biți, un flux de chei continuu de lungime arbitrară și o stare de tabel hash de 8 octeți.

Outputul este bit cu bit egal între `x86_64`, `x86`, `aarch64`, mecanismul de rezervă T-table scalar integrat ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) și vectorii software puri pentru CPU ([fearless_simd](https://docs.rs/fearless_simd)); suportă `#![no_std]` și exportul ABI C.

${ ./bench/overview.md }

## Utilizare

Codul exemplu complet se află în [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); comanda de rulare:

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

  // Hash cu output extensibil (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // API-ul de sâmbină explicită se află sub `ihash::seed`.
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

### Configurare de compilare

Se recomandă activarea caracteristicilor hardware AES și SIMD de bază în `.cargo/config.toml` din rădăcina proiectului sau a workspace-ului:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

De ce este necesară activarea?

- Rust compilează implicit doar la baza cea mai joasă comună de instrucțiuni; fără `+aes`, AES-ul hardware trebuie să treacă printr-o tabelă de pointeri de funcții la runtime, iar compilatorul nu poate face inline în bucla de probe din `HashMap` și în punctele de apel pentru chei scurte `<= 128 B`.
- După activare, `0..=128 B` poate fi inline-uit direct între crate-uri ca instrucțiuni AES native; cu `std` activat, pe `x86_64` pentru `> 128 B` se face automat upgrade prin detectare la runtime la `AVX + AES`, `AVX2 + VAES` sau `AVX-512F + VAES`.
- Răspândire hardware: Procesoarele `x86_64` de la Intel Westmere (2010), AMD Bulldozer (2011) și ulterior, precum și procesoarele `aarch64` de server/pc desktop/portabil, vin dotate nativ cu AES de hardware.
- În medii fără AES hardware: omiterea `rustflags` comută automat la fallback-ul scalar T-table încorporat; `RISC-V` și `WebAssembly` nu necesită configurație suplimentară; pentru accelerare prin vectorizare software pe CPU pur, se poate activa trăsătura `cpu` și a se apelă `ihash::cpu`.

## Interfață

### Interfață implicită fără sămânță

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; cu `std` activat implementează `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementează `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (în `std`, sămânță aleatoare independentă per fir de execuție; în `no_std`, fallback la sămânța `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (disponibile atunci când este activat `std`, bazate pe `hashbrown`, cu suport pentru `new()` și `with_capacity(cap)`)

### Modul cu sămânță explicită

Când se transmite o sămânță `u64` fixă, se apelează funcțiile corespunzătoare din `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivat din `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (ultimele două necesită `std`)

### Fallback pur software și interfață C

- `ihash::cpu` (necesită trăsătura `cpu`): oglindește toate funcțiile modulului rădăcină, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (necesită `std`, partajează `HashMapExt` / `HashSetExt` din modulul rădăcină) și submodulul `cpu::seed`, oferind intrări `*_with_level`, `with_level` și `from_root_with_level` care specifică `fearless_simd::Level` pentru funcțiile libere, `Stream`, `IHasher`, `IBuildHasher` și construcția cu sămânță a colecțiilor.
- `ihash::c` (necesită caracteristica `c`): exportă simboluri ABI C compatibile cu fișierul de antet [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` și punctele de intrare corespunzătoare `*_seed`); se poate construi o bibliotecă statică executând `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Comutatoare de funcționalități

- `std` (activat implicit): activează `HashMap` / `HashSet`, dispatch-ul de seturi de instrucțiuni la runtime, `std::io::Read` și semințele aleatoare per fir de execuție pentru tabelele de hash. Când este dezactivat, se operează într-un mediu `#![no_std]`.
- `cpu`: activează implementarea de rezervă AES + SIMD, pur software, din `ihash::cpu`.
- `c`: exportă simbolurile C ABI stabile din `ihash::c`.

## Ieșire extinsă și flux adresabil

### Coerență pe prefix și localizare aleatoare

Hachirea clasică returnează doar întregi de lungime fixă; pentru a obține mai multe byte pseudo-aleatorii, de obicei este necesară recalcularea cu sare. `ihash` extinde ieșirea într-un flux de byte de orice lungime:

- Coerență pe prefix la nivel de bi: `hash32`, `hash64`, `hash128`, `hash256` sunt identice bi-cu-bi cu primii 4, 8, 16, 32 de byte ai ieșirii `hash_xof` și `Stream`; rezumatele de multiple lățimi pentru aceeași intrare pot fi extrase într-o singură operație, fără recalculare.
- Localizare în timp constant: `Stream::seek(pos)` calculează direct pe baza numărului de bloc fluxul de chei pentru orice offset de byte sau decriptarea in-place prin XOR, fără generare secvențială a byte-urilor anterioare.

### Scenarii de utilizare

- Derivarea a mai multe seturi de parametri dintr-un singur rezumat: o singură apelare `hash256` sau o citire a `hash_xof`, cu extragerea mai multor grupe de indexuri pentru filtre Bloom, tabele de ponderi sau vectori de inițializare.
- Confuzie streaming pe segmente și citire concurentă: fire de execuție multiple țin același nod rădăcină de 256 de bi, efectuează `seek` la deplasările lor respective și rulează paralel `xor_keystream`.
- Teste de încărcare deterministice și generare de corpus: generare streaming de sarcini pseudo-aleatoare reproductibile de ordinul GB-ilor prin `Stream`, fără prealocare a memoriei în blocuri complete.

`Stream` este destinat scenarilor de confuzie a fluxului necriptografice la viteză mare; pentru garanții criptografice de confidențialitate și rezistență la atacuri, se recomandă un pachet criptografic standard.

## Comparație de selecție

În selecție, pe lângă debit, trebuie evaluate și lățimea de biți a ieșirii, consistența între platforme și dimensiunea structurii.

### Lățimea ieșirii și extinderea în flux

| Algoritm | Lățime ieșire       | Ieșire extinsă | Poziționare aleatorie flux de ieșire |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Suportat       | Suportat                             |
| gxhash   | 32 / 64 / 128       | Nesuportat     | Nesuportat                           |
| lanehash | 64 / 128            | Nesuportat     | Nesuportat                           |
| xxh3     | 64 / 128            | Nesuportat     | Nesuportat                           |
| foldhash | 64                  | Nesuportat     | Nesuportat                           |
| ahash    | 64                  | Nesuportat     | Nesuportat                           |
| fxhash   | 32 / 64             | Nesuportat     | Nesuportat                           |

32 / 64 de bi sunt potrivite pentru tabele de hash în memorie și modulări pe segmente; pentru adresare persistentă pe conținut, deduplicare pe blocuri de conținut sau cache-uri de obiecte la scară de miliarde, se recomandă 128 / 256 de bi.

`ihash` taie rundele de pe semiquadrantul superior prin genericuri de constante la compilare; apelurile pentru rezumate scurte au zero cost suplimentar de runde.

### Consistență cross-platform și mediu de execuție

| Algoritm | Coerență multiplată                        | Fără rezerve hardware AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Hardware / Implementare software / Scalar  | Suportat                  | Suportat     |
| gxhash   | Coerent între hardware-uri aceluiași major | Eșec compilan             | Suportat     |
| lanehash | Coerență multiplată                        | Suportat                  | Suportat     |
| xxh3     | Coerență multiplată                        | Suportat                  | Suportat     |
| foldhash | Neasigurat                                 | Suportat                  | Suportat     |
| ahash    | Neasigurat                                 | Suportat                  | Suportat     |
| fxhash   | Neasigurat                                 | Suportat                  | Suportat     |

`foldhash`, `ahash` și `fxhash` sunt destinate tabelelor de hash în memorie într-un singur proces și nu garantează egalitatea rezumatelor între arhitecturi; validarea indexurilor persistente și fragmentarea cache-urilor între platforme necesită coerență bi-cu-bi cross-platform.

### Dimensiunea stării și costul tabelului de hashing

Următoarele sunt dimensiunile structurilor pentru hasheurile de streaming și stările de semințe ale tabelelor pentru fiecare bibliotecă pe obiective de 64 de biți (unitate: byte; starea de streaming pentru `ahash` cu fallback software este de 32 byte, cu AES de hardware `x86_64` activat este de 48 byte; `xxh3` cu semințe/chei personalizate crește constructorul și starea de streaming la 216 și 576 byte, respectiv):

| Algoritm | Stare în flux | Stare a seminței de tabel |
| -------- | -------: | ---------: |
| ihash    |             8 |                         8 |
| gxhash   |            16 |                        16 |
| lanehash |            48 |                        24 |
| xxh3     |           384 |                         0 |
| foldhash |            48 |                         8 |
| ahash    |            32 |                        32 |
| fxhash   |             8 |                         0 |
| std      |            72 |                        16 |

`IBuildHasher` și `IHasher` ocupă fiecare doar 8 byte, reducând memoria alocată metadatelor la mentinerea unui număr mare de tabele mici, iar calea fierbinte poate fi ținută direct într-un singur registru general de 64 de bi.

${ ./bench/quality.md }

## Principii de design

`ihash` combină difuzia funcției de rundă AES pe o singură instrucțiune din [gxhash](https://docs.rs/gxhash), benzile paralele multi-lan din [lanehash](https://crates.io/crates/lanehash) și plierea stării pe un singur registru din [foldhash](https://docs.rs/foldhash), asigurând că fiecare 16 byte de intrare parcurg cel puțin o rundă de transformare a stării AES.

La compilare, o sămânță principală fixă generează prin `SplitMix64` toate constantele de rundă și cele 16 chei inițiale multi-lan, împachetate într-o tabelă constantă read-only `TBL` aliniată la 64 de byte; pentru calea rapidă fără sămânță, `TBL` pre-dezvoltă `sv0 = F(fin_li[6])` și cheile pre-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, eliminând dezvoltarea seminței la fiecare apel.

În ce urmează, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` denumește o rundă AES completă fără cheie, `FL(x) = ShiftRows(SubBytes(x))` denumește ultima rundă AES fără amestec pe coloane, `+` denumește adăunarea vectorială cu depășire pe două canale de 64 de bi `u64x2::wrapping_add`, iar cheia de lungime difuzată pe patru coloane este notată `lk = [len32; 4]` (la `> 2048 B`, cei 32 de bi superioari se pliază în `(len as u32) ^ ((len >> 32) as u32)`).

### Absorbție pe niveluri

| Intervale de lungime | Căi paralele | Structură de absorbție și amestec                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`           |            1 | Încărcare bloc întreg de `16 B`, dublu 8B la început și sfârșit pentru `8..=15 B`, dublu 4B la început și sfârșit pentru `4..=7 B`, eșantionare `[0, len >> 1, len - 1]` pentru `1..=3 B`, vector zero pentru `0 B`; cu semință, se expandează mai întâi `sv = F([seed, seed] ^ c)`, se calculează `u = F(F(b ^ sv) ^ lk)`, apoi ieșire feed-forward `lo = F(u) + u`                                                       |
| `17..=32 B`          |            2 | Două căi paralele absorb la început și sfârșit 16B obținând `a = F(b0 ^ k0)` și `c = F(b1 ^ k1)`; calea 0 amestecă mai întâi `lk` printr-o rundă `F`, apoi se unifică cu calea 1: `u = F(F(a ^ lk) ^ c)`, ieșire feed-forward `lo = F(u) + u`                                                                                                                                                                              |
| `33..=64 B`          |            4 | Patru căi paralele absorb la început și sfârșit câte 32B (`[ptr, ptr+16, end-32, end-16]`) obținând `l_i = F(b_i ^ key_i)`, intrând în un finalizator asimetric pe 4 căi                                                                                                                                                                                                                                                   |
| `65..=128 B`         |            4 | Prima rundă: patru căi absorb primii 64B `head[0..4]`; a doua rundă: calea `i` folosește slotul simetric `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) ca intrare și absoarbe o rundă `F`; zero runde AES suplimentare, elimină diferențierea chei spărse și a octeților suprapuși                                                                                                                                       |
| `129..=512 B`        |            4 | `129..=192 B` urmează calea rapidă pe 3 benzi; restul se absorb în benzi de 64B cu alternanță ordine normală și schimbare slot semi-lățime `i ^ 2`; segmentul final procesează `end - 128` și `end - 64`, apoi unificare                                                                                                                                                                                                   |
| `513..=2048 B`       |            8 | Cu pas de 128B, absorbție semi-grupă alternată de 64B; segmentul final la `end - 128` schimbare slot 32B `i ^ 2`, unificare pe 4 căi prin `p_i = F(A_i) ^ A_{i+4}` (`A_i` = starea post-absorbție a fiecărei căi)                                                                                                                                                                                                          |
| `> 2048 B`           |           16 | În benzi de 256B, absorbție cu alternanță inter-grupă (`lo`/`hi` schimbă semi-grupa) și ordine normală, citire întotdeauna în ordine de adrese crescătoare; pe `x86` / `x86_64`, la `> 32 KiB`, preluare anticipată a cache-ului L1 cu 768..1152 B înainte; segmentul final `end - 256` schimbare grupă și absorbție, apoi pliere pe două niveluri (`m_i = F(A_i) ^ A_{i+8}`, apoi `p_i = F(m_i) ^ m_{i+4}`) până la 4 căi |

### Finalizare asimetrică și derivare pe semiquadrant superior

Starea pe 4 lane `[l0, l1, l2, l3]` intră în finalizatorul asimetric, eliminând eliminarea liniară a coloanelor izomorfe și distingarea prin trunchiere:

1. Canalul 0 execută ultima rundă fără amestec pe coloane și se XOR-ează cu canalul 2: `q0 = FL(l0 ^ lk) ^ l2` (pe `aarch64`, o singură instrucțiune `aese` elimină `aesmc`; pe `x86`, o singură instrucțiune `aesenclast`).
2. Canalul 1, după o rundă `F`, face adăunare vectorială de 64 de bi cu canalul 3, apoi interschimbă pe byte semiquadrantele superioare și inferioare: `q1 = zip_u8(F(l1) + l3)`, dispersând alinierea pe coloane și anularea prin XOR.
3. Ramurile se îmbină și se emite pe cele 128 de bi inferioare prin feed-forward aritmetic Davies-Meyer: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Semiquadrantul superior de 256 de bi `hi` se activează pe bază de necesitate prin genericul de constantă la compilare `const HI: bool` (`hash32` / `hash64` / `hash128` sunt tăiate la compilare cu zero cost suplimentar), derivat din `lo`, starea mixtă `mix` (la finalizarea pe 4 lane se ia `q1`; la `0..=16 B` se ia `sv`; la `17..=32 B` se ia ieșirea `c` a primului lan), cheia de lungime `lk` și constantele de finalizare, prin 3 runde AES în serie: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2`.

### Ieșire extinsă și criptoflă

`hash_xof` și `Stream` folosesc cei 32 de byte ai ieșirii `hash256` ca nod rădăcină `root`:

- Deplasarea `0..32` copiază sau XOR-ează direct fragmentul corespunzător din `root`, asigurând coerența prefix bi-cu-bi cu `hash32` / `hash64` / `hash128` / `hash256`.
- De la octetul 32 se rulează 3 runde de AES-CTR simplificat pe blocuri de 16 octeți: numărul de bloc `blk = (pos - 32) / 16` construiește contorul `(blk, blk.wrapping_mul(M_CTR))`, iar din `root` și constanta de flux se derivă 3 seturi de chei de rundă `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; după 2 runde `F` și 1 rundă `FL`, ieșirea se încheie prin XOR final cu `rk0`.
- Calea hardware calculează în paralel pe 8 căi de 128 biți (`aarch64` NEON / `x86_64` AES-NI), 4 căi de 128 biți (`x86` pe 32 de biți) sau 4 căi de vectori largi (`VAES256` cu 8 blocuri deodată, `VAES512` cu 16 blocuri deodată), suportând direct sărituri la orice deplasare.

### Adaptare hardware și fallback software

- Fuziune AES dual-sens: la compilare, `AesMode` distinge ordinea de fuziune prin XOR: `PreXor` (fuziune macro nativă `aese + aesmc` pe `aarch64` și T-table scalar) și `PostXor` (nativ `aesenc` / `aesenclast` pe `x86` / `x86_64`); bucla fierbinte nu introduce instrucțiuni XOR suplimentare.
- Inline static și dispatch la runtime: cu `std`, se face dispatch la nevoie la `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` sau T-table scalar; pe `x86` / `x86_64` cu `+aes,+sse2` activate la compilare, `0..=128 B` se inline-ui direct, iar `> 128 B` se upgrade-uze automat la runtime la un backend mai larg.
- Vectori software puri ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): pentru `<= 128 B` se utilizează T-table-uri scalare de 4×1 KiB, aliniate la 64 de octeți ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); pentru `129..=2048 B` se utilizează divizarea în blocuri în benzi de 4/8 căi; pentru `> 2048 B`, fiecare lot de 32 de grupuri cu benzi duble rotește pe loc 16 stări, avansând prin 4 seturi de felii de stare de 64B pentru a elimina depășirea registrelor; pentru ieșirea în flux de `>= 64 B` se utilizează 4 blocuri paralele cu 3 runde SIMD CTR. Pe baza [fearless_simd](https://docs.rs/fearless_simd), distribuire condițională fără constrângeri de platformă: backend-urile de căutare în tabel pe octeți lărgi (NEON `TBL4`, AVX-512, WASM) utilizează S-box-uri complete; AVX2 / SSE4.2 utilizează căutări în tabel ierarhice pe corpuri compuse `GF((2^4)^2)`; în absența permuții hardware de octeți, se revine automat la T-table-uri scalare, iar rezultatele sunt identice bit cu bit.

### Stare tabel de hash și izolare a semințelor

`IHasher` comprimă starea streaming într-un singur `u64` de 8 byte: scrierea întregurilor de lungime fixă și a fragmentelor `0..=64 B` folosește calea rapidă de înmulțire cu pliere 64×64→128 bi; scrierea fragmentelor `> 64 B` revine la calea principală AES pe 64 de bi (ieșirea de 128 de bi `finish_u128` aplică încă o înmulțire cu pliere stării pentru a genera cei 64 de bi superioari).

Când este activat `std`, `IBuildHasher::default()` execută un pas fără blocare pe baza proporției de aur din slotul de sămânță inițializat cu `RandomState` per-thread și derivă prin împăturire o sămânță independentă pentru fiecare tabel, menținând o dimensiune a stării de 8 octeți și contracarând inundațiile de hash-uri între chei și tabele (testul de control: [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
