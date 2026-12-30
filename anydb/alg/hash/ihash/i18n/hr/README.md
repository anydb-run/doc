# ihash

Višeplatformna ne-kriptografska hash biblioteka temeljena na AES funkciji runde, s podrškom za prošireni izlaz i adresabilni tokovni šifrir.

U stvarnim mjerama na 6 `x86_64` i `aarch64` hostova, propusnost rezova pune duljine zauzima prvo mjesto među 16 testiranih algoritama, `HashMap` zauzima prvo mjesto među algoritmi koji su prošli provjeru kvalitete, a 32 / 64 / 128 / 256 bitni svi su prošli svih 20 statističkih testova kvalitete [smhasher3](https://crates.io/crates/smhasher3) s nultim brojem neuspjeha (ne-kriptografska upotreba, ne jamči kriptografsku otpornost na sudare).

Opće namjene ne-šifrirani hash često se suočava s dvije vrste inženjerskih kompromisa:

- Implementacije koje optimiraju isključivo brzinu hash tablica ne garantiraju konzistentnost rezultata između arhitektura.
- Implementacije usmjerene isključivo na hardverske nsetove naredbi ne mogu se kompilirati u WebAssembly okruženjima ni u okruženjima bez AES proširenja.

`ihash` pruža sažetke konzistentne po prefiksu od 32 / 64 / 128 / 256 bita, strujni tok ključeva proizvoljne duljine i stanje hash tablice od 8 bajtova.

Ispis je bitno jednak između `x86_64`, `x86`, `aarch64`, ugrađenog skalarnog T-tabličnog sigurnosnog mehanizma ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) i čistog softverskog vektorskog koda za CPU ([fearless_simd](https://docs.rs/fearless_simd)); podržani su `#![no_std]` i izvoz C ABI-ja.

${ ./bench/overview.md }

## Korištenje

Potpuni primjer koda vidite u [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); naredba za pokretanje:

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

  // Zadano sučelje bez seeda (determinističko i bitno točno na x86_64, aarch64 i čistom CPU-u).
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

  // Tražiljivi strujni šifrirni algoritam (zadani ključ bez seeda ili ključni tok s seedom).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Hasher sa stanjem i HashMap / HashSet standardnog stila.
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

  // Opcionalni SIMD fallback samo na CPU-u (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Konfiguracija kompilacije

Preporučuje se omogućiti hardverski AES i osnovne SIMD značajke u `.cargo/config.toml` u korijenu projekta ili radnog prostora:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Zašto je potrebno uključiti?

- Rust po defaultu kompajlira samo prema najnižoj zajedničkoj bazi instrukcija; kada `+aes` nije uključen, hardverski AES mora se dispečirati kroz tablicu pokazivača funkcija u vremenu izvršavanja, pa kompajler ne može inlinirati u petlju ispitivanja `HashMap`-a ni u pozivne točke kratkih ključeva `<= 128 B`.
- Nakon uključivanja, `0..=128 B` može se izravno inlinirati u izvorne AES instrukcije i između crate-ova; uz omogućeni `std`, `x86_64` za `> 128 B` i dalje automatski nadograđuje na `AVX + AES`, `AVX2 + VAES` ili `AVX-512F + VAES` putem detekcije u vremenu izvršavanja.
- Raširenost hardvera: Intel Westmere (2010), AMD Bulldozer (2011) i kasniji `x86_64`, kao i glavni serverski te desktop/mobilni `aarch64` procesori, izvorno imaju hardverski AES.
- Okruženje bez hardverskog AES-a: dovoljno je izostaviti `rustflags` i automatski se koristi ugrađena skalarne T-table rezerva; `RISC-V` i `WebAssembly` ne trebaju dodatnu konfiguraciju; za čisto softversko CPU vektorsko ubrzanje možete omogućiti feature `cpu` i pozvati `ihash::cpu`.

## Sučelje

### Zadano sučelje bez sjemena

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, pri uključenoj značajci `std` implementira `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementira `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (pod `std`-om neovisno nasumično sjeme po dretvi, pod `no_std`-om povratno sjeme `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (kada je `std` omogućen, pružaju se na temelju `hashbrown`-a, s podrškom za `new()` i `with_capacity(cap)`)

### Modul s eksplicitnim seedom

Za prosljeđivanje fiksnog `u64` sjemena pozovite odgovarajuće funkcije pod `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (izveden iz `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (posljednje dvije zahtijevaju `std`)

### Čisto softverska rezerva i C sučelje

- `ihash::cpu` (zahtijeva feature `cpu`): preslikava sve funkcije korijenskog modula, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (zahtijeva `std`, dijeli korijenske `HashMapExt` / `HashSetExt`) te podmodul `cpu::seed`, a za slobodne funkcije, `Stream`, `IHasher`, `IBuildHasher` i konstrukcije kolekcija sa sjemenom pruža ulaze `*_with_level`, `with_level` i `from_root_with_level` s navedenim `fearless_simd::Level`.
- `ihash::c` (zahtijeva značajku `c`): izvozi simbole C ABI-ja usklađene s zaglavljem [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` te odgovarajuće ulazne točke `*_seed`); statičku biblioteku može se izgraditi naredbom `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Prekidači značajki

- `std` (uključeno po defaultu): omogućuje `HashMap` / `HashSet`, dispečiranje skupa instrukcija u vremenu izvršavanja, `std::io::Read` i nasumično sjeme hash tablice po dretvi. Nakon isključivanja rad je u `#![no_std]` okruženju.
- `cpu`: omogućuje `ihash::cpu` čistu softversku AES + SIMD rezervnu implementaciju.
- `c`: izvozi `ihash::c` stabilne C ABI simbole.

## Prošireni izlaz i adresabilni stream

### Prefiksna dosljednost i nasumično pozicioniranje

Tradicionalni hash vraća samo cijeli broj fiksne duljine; kada su potrebni dodatni pseudoslučajni bajtovi, obično je potrebno preraditi sa solju. `ihash` proširuje izlaz u tok bajtova proizvoljne duljine:

- Bit-po-bit jednaki prefiksi: `hash32`, `hash64`, `hash128`, `hash256` bit-po-bit su jednaki prvih 4, 8, 16, 32 bajtova izlaza `hash_xof` i `Stream`-a; sažeci različitih širina za isti ulaz mogu se odjednom izrezati, bez ponovnog izračuna.
- Pozicioniranje u konstantnom vremenu: `Stream::seek(pos)` izravno prema broju bloka izračunava tok ključeva za bilo koji bajtovni pomak ili dešifrira XOR-om na licu mjesta, bez slijednog generiranja prethodnih bajtova.

### Prikladni scenariji

- Izvođenje više skupina parametara iz jednog sažetka: jednom izračunajte `hash256` ili pročitajte `hash_xof` i izrežite više skupina indeksa Bloom filtra, tablicu težina ili inicijalizacijske vektore.
- Tokovno izobličenje po segmentima i istovremeno čitanje: više dretvi drži isti 256-bitni korijenski čvor, `seek` do vlastitih pomaka i paralelno izvršava `xor_keystream`.
- Determinističko opterećivanje i generiranje korpusa: kroz `Stream` tokovno generirajte gigabajtske reproducibilne pseudoslučajne podatke, bez prethodne dodjele cijelog bloka memorije.

`Stream` je namijenjen brzim ne-kriptografskim scenarijima tokovnog izobličenja; kada su potrebna kriptografska jamstva povjerljivosti i otpornosti na napade, treba koristiti standardne kriptografske pakete.

## Usporedba za odabir

Osim propusnosti, pri odabiru treba procijeniti i širinu izlaza u bitovima, dosljednost između platformi te veličinu strukture.

### Širina izlaza i streaming proširenje

| Algoritam | Širina izlaza (bitovi) | Prošireni izlaz | Nasumična lokacija izlaznog toka |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256    | Podržano        | Podržano                         |
| gxhash    | 32 / 64 / 128          | Ne podržano     | Ne podržano                      |
| lanehash  | 64 / 128               | Ne podržano     | Ne podržano                      |
| xxh3      | 64 / 128               | Ne podržano     | Ne podržano                      |
| foldhash  | 64                     | Ne podržano     | Ne podržano                      |
| ahash     | 64                     | Ne podržano     | Ne podržano                      |
| fxhash    | 32 / 64                | Ne podržano     | Ne podržano                      |

32 / 64 bita prikladni su za memorijske hash tablice i uzimanje ostatka po segmentima; za trajno adresiranje sadržaja, deduplikaciju rasparčavanja sadržaja ili predmemoriju objekata milijardne razine preporučuju se 128 / 256 bita.

`ihash` kroz konstantne generičke parametre u vrijeme kompajliranja reže runde gornje polovice, pa kratki pozivi sažetka nemaju dodatnih troškova rundi.

### Međuplatformska konzistentnost i okruženje izvršavanja

| Algoritam | Dosljedno između platformi                      | Bez hardverskog AES-a (rezervno) | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardverski / softverski / skalarni              | Podržano                         | Podržano     |
| gxhash    | Dosljedno unutar istog glavnog izdanja hardvera | Neuspjela kompilacija            | Podržano     |
| lanehash  | Dosljedno između platformi                      | Podržano                         | Podržano     |
| xxh3      | Dosljedno između platformi                      | Podržano                         | Podržano     |
| foldhash  | Ne jamči se                                     | Podržano                         | Podržano     |
| ahash     | Ne jamči se                                     | Podržano                         | Podržano     |
| fxhash    | Ne jamči se                                     | Podržano                         | Podržano     |

`foldhash`, `ahash` i `fxhash` namijenjeni su memorijskim hash tablicama u jednom procesu i ne jamče jednakost sažetaka između arhitektura; provjera trajnih indeksa i rasparčavanje predmemorije između uređaja zahtijevaju bit-po-bit jednako na više platformi.

### Veličina stanja i trošak hash tablice

Slijedi veličina struktura streaming hashera i stanja seeda tablice za svaku biblioteku na 64-bitnim ciljevima (jedinica: bajtovi; `ahash` u softverskom fallbacku ima streaming stanje od 32 bajta, a uz omogućen `x86_64` hardverski AES 48 bajtova; `xxh3` s prilagođenim seedom/ključem podiže konstruktor i streaming stanje na 216 odnosno 576 bajtova):

| Algoritam | Tokovito stanje | Stanje sjemena tablice |
| -------- | -------: | ---------: |
| ihash     |               8 |                      8 |
| gxhash    |              16 |                     16 |
| lanehash  |              48 |                     24 |
| xxh3      |             384 |                      0 |
| foldhash  |              48 |                      8 |
| ahash     |              32 |                     32 |
| fxhash    |               8 |                      0 |
| std       |              72 |                     16 |

`IBuildHasher` i `IHasher` zauzimaju samo 8 bajtova, što pri održavanju ogromnog broja malih tablica smanjuje memorijski utrošak metapodataka, a topla staza može izravno ostati u jednom 64-bitnom općem registru.

${ ./bench/quality.md }

## Princip dizajna

`ihash` objedinjuje difuziju AES funkcije runde jednom instrukcijom od [gxhash](https://docs.rs/gxhash), višekanalne paralelne trake od [lanehash](https://crates.io/crates/lanehash) i jedno-registarsko savijanje stanja od [foldhash](https://docs.rs/foldhash), osiguravajući da svakih 16 bajtova ulaza prođe kroz barem jednu transformaciju AES stanja.

U vrijeme kompajliranja iz fiksnog glavnog sjemena kroz `SplitMix64` generiraju se sve konstante rundi i 16 početnih ključeva, spakovanih u read-only tablici konstanti poravnatoj na 64 bajta `TBL`; za brzu stazu bez sjemena, `TBL` unaprijed proširuje `sv0 = F(fin_li[6])` i pred-XOR ključ `lane_sv0_li[i] = lane_li[i] ^ sv0`, izbjegavajući širenje sjemena pri svakom pozivu.

U daljnjem tekstu `F(x) = MixColumns(ShiftRows(SubBytes(x)))` označava punu AES rundu bez ključa, `FL(x) = ShiftRows(SubBytes(x))` završnu AES rundu bez miješanja stupaca, `+` označava vektorsko zbrajanje s obnavljanjem dvaju 64-bitnih kanala `u64x2::wrapping_add`, a četiri stupca emitirani ključ duljine bilježi se kao `lk = [len32; 4]` (kada je `> 2048 B`, gornjih 32 bita savija se u `(len as u32) ^ ((len >> 32) as u32)`).

### Stupnjevana apsorpcija

| Raspon duljine | Broj paralelnih putanja | Struktura apsorpcije i miješanja                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                       1 | Cijeli blok od `16 B` učitava se, `8..=15 B` dvostruko 8 B na početku i kraju, `4..=7 B` dvostruko 4 B na početku i kraju, `1..=3 B` uzorkovanje `[0, len >> 1, len - 1]`, `0 B` nula-vektor; uz sjeme prvo se razvija `sv = F([seed, seed] ^ c)`, računa se `u = F(F(b ^ sv) ^ lk)`, pa se naprednim izlazom daje `lo = F(u) + u`                                                |
| `17..=32 B`    |                       2 | Dvije paralelne putanje apsorpiraju početnih i završnih 16 B te dobivaju `a = F(b0 ^ k0)` i `c = F(b1 ^ k1)`; putanja 0 prvo umiješa `lk`, nakon jednog prolaza kroz `F` spoji se s putanjom 1: `u = F(F(a ^ lk) ^ c)`, napredni izlaz `lo = F(u) + u`                                                                                                                            |
| `33..=64 B`    |                       4 | Četiri paralelne putanje apsorpiraju po 32 B s početka i kraja (`[ptr, ptr+16, end-32, end-16]`) te dobivaju `l_i = F(b_i ^ key_i)`, ulaze u 4-puta asimetrični završetak                                                                                                                                                                                                         |
| `65..=128 B`   |                       4 | U prvom krugu četiri putanje apsorpiraju prvih 64 B `head[0..4]`; u drugom krugu putanja `i` uzima simetrične utora `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) kao ulaz za jedan prolaz kroz `F`, bez dodatnih AES krugova, poništavajući razliku razrijeđenog ključa i preklapajućih bajtova                                                                                |
| `129..=512 B`  |                       4 | `129..=192 B` koristi brzi put od 3 trake; ostalo se apsorpira po trakama od 64 B naizmjenično po redoslijedu i zamjenom poluširine utora `i ^ 2`, s obradom repa na `end - 128` i `end - 64` te spajanjem                                                                                                                                                                        |
| `513..=2048 B` |                       8 | Korak 128 B, naizmjenična apsorpcija polugrupe od 64 B; rep na `end - 128` s zamjenom utora od 32 B `i ^ 2`, spajanje na 4 putanje po `p_i = F(A_i) ^ A_{i+4}` (`A_i` stanje putanje nakon apsorpcije)                                                                                                                                                                            |
| `> 2048 B`     |                      16 | Apsorpcija po trakama od 256 B naizmjenično preko grupa (zamjena polugrupe `lo`/`hi`) i po redoslijedu, s učitavanjem uvijek u rastućem slijedu adresa; `x86` / `x86_64` pri `> 32 KiB` preuzimaju 768..1152 B unaprijed u L1 keš; rep na `end - 256` s apsorpcijom zamjene grupe i dvoslojnim sabijanjem (`m_i = F(A_i) ^ A_{i+8}`, zatim `p_i = F(m_i) ^ m_{i+4}`) na 4 putanje |

### Asimetrično zaključivanje i izvođenje gornjih bitova

4-kanalno stanje `[l0, l1, l2, l3]` ulazi u asimetrični završni blok kako bi uklonilo linearnu eliminaciju izomorfnih stupaca i razlikovatelje rezanja:

1. Kanal 0 izvodi završnu rundu bez miješanja stupaca i XOR-a s kanalom 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` jednom instrukcijom `aese` izbjegava `aesmc`, `x86` jednom instrukcijom `aesenclast`).
2. Kanal 1 nakon jedne runde `F` s kanalom 3 izvodi 64-bitno vektorsko zbrajanje, a zatim po bajtu isprepliće gornju i donju polovicu: `q1 = zip_u8(F(l1) + l3)`, razbijajući poravnanje stupaca i XOR poništavanja.
3. Spaja obje grane i aritmetičkim Davies-Meyer feed-forwardom ispisuje donjih 128 bita: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256-bitnu gornju polovicu `hi` po potrebi uključuje konstantni generički parametar `const HI: bool` u vrijeme kompajliranja (`hash32` / `hash64` / `hash128` režu se bez troška u vrijeme kompajliranja); iz `lo`, stanja miješanja `mix` (4-kanalno zaključivanje uzima `q1`, `0..=16 B` uzima `sv`, `17..=32 B` uzima izlaz kanala 1 `c`), ključa duljine `lk` i konstanti zaključivanja izvodi se kroz 3 runde lančanog AES-a: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Prošireni izlaz i tokovni šifrir

`hash_xof` i `Stream` kao korijenski čvor `root` koriste 32 bajta izlaza `hash256`:

- Pomak `0..32` izravno kopira ili XOR-a odgovarajući isječak `root`-a, čime se jamči bit-po-bit prefiksna dosljednost s `hash32` / `hash64` / `hash128` / `hash256`.
- Od 32. bajta nadalje, u blokovima od 16 bajtova izvodi se 3 kruga pojednostavljenog AES-CTR-a: broj bloka `blk = (pos - 32) / 16` konstruira brojač `(blk, blk.wrapping_mul(M_CTR))`, iz `root` i strujne konstante izvedu se 3 skupa ključeva krugova `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, nakon 2 kruga `F` i 1 kruga `FL` s konačnim XOR-om s `rk0` kao izlazom.
- Hardverska putanja izračunava paralelno u 8-putnom 128-bitnom modu (`aarch64` NEON / `x86_64` AES-NI), 4-putnom 128-bitnom modu (32-bitni `x86`) ili 4-putnom širokovektorskom modu (`VAES256` – 8 blokova po iteraciji, `VAES512` – 16 blokova po iteraciji), s izravnom podrškom za skok na proizvoljni pomak.

### Hardverska prilagodba i softverska rezerva

- Dvoznačna AES fuzija: u vrijeme kompajliranja kroz `AesMode` razlikuje redoslijed XOR fuzije `PreXor` (`aarch64` izvorna makro fuzija `aese + aesmc` i skalarne T-table) i `PostXor` (`x86` / `x86_64` izvorne `aesenc` / `aesenclast`), pa topla petlja ne unosi dodatnih XOR instrukcija.
- Statičko inliniranje i dispečiranje u vremenu izvršavanja: pod `std`-om po potrebi se dispečira na `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` ili skalarnu T-table; kada `x86` / `x86_64` u vrijeme kompajliranja uključi `+aes,+sse2`, `0..=128 B` se izravno inlinira, a `> 128 B` i dalje automatski nadograđuje na širi backend putem detekcije u vremenu izvršavanja.
- Čisti softverski vektorski kod ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): za `<= 128 B` koristi 4×1 KiB skalarnih T-tablica poravnatih na 64 bajta ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); za `129..=2048 B` primjenjuje blokiranje u 4/8 staza; za `> 2048 B` u svakoj seriji od 32 parova dvostrukih staza rotira i pomakne 16 staza na 4 skupa stanja od po 64 B u istom mjestu, čime se sprječava prelijevanje registara; za strujni izlaz od `>= 64 B` primjenjuje 3 ciklusa SIMD CTR-a s 4 paralelna bloka. Na temelju [fearless_simd](https://docs.rs/fearless_simd) raspoređuje se bez uvjeta o platformi: pozadinski sustavi s pretragom tablica širokih bajtova (NEON `TBL4`, AVX-512, WASM) koriste potpune S-box tablice, AVX2 / SSE4.2 koriste hijerarhijsku pretragu u složenoj domeni `GF((2^4)^2)`, a bez hardverskog preslagivanja bajtova automatski se vraća na skalarnu T-tablicu; rezultati su bitno jednaki.

### Stanje hash tablice i izolacija sjemena

`IHasher` komprimira tokovno stanje u jedan 8-bajtni `u64`: upisivanje cjelobrojnih vrijednosti fiksne duljine i isječaka `0..=64 B` ide brzom stazom 64×64->128-bit savijajućeg množenja, a upisivanje isječaka `> 64 B` vraća se na glavnu 64-bitnu AES stazu (128-bitni izlaz `finish_u128` nad stanjem izvodi još jedno savijajuće množenje za generiranje gornjih 64 bita).

Kada je `std` omogućen, `IBuildHasher::default()` izvodi bez-blokadni korak zlatnog omjera iz utora s sjemenkom inicijaliziranog `RandomState`-om specifičnim za vlakno te presavijanjem izvodi zasebnu sjemenku za svaku tablicu; time se uz očuvanje veličine stanja od 8 bajtova sprječava poplava heširanja između ključeva i tablica (usporedni test vidite u [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
