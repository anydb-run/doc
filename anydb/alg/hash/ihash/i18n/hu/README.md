# ihash

Többplatformos, nem kriptográfiai hash könyvtár AES kör-függvényen alapulva, kiterjesztett kimenettel és címezhető áramkóddal.

6 `x86_64` és `aarch64` fogadószerveren végzett mérések alapján a teljes hosszúságú szeletek áthalapítási teljesítménye az 16 vizsgált algoritmus első helyén végzett, a `HashMap` pedig a minőségi teszteket átmenetett algoritmusok között az első helyen állt, és a 32 / 64 / 128 / 256 bites verziók mind zéró hibával átmehettek a [smhasher3](https://crates.io/crates/smhasher3) 20 statisztikai minőségi prófáján (nem kriptográfiai célra, nem nyújt kriptográfiai ütközésálló garanciát).

Az általános, nem titkosító hash-eknél két típusú mérnöki kompromisszum merül fel:

- Hash-tábla sebességre optimalizált implementációk, amelyek nem garantálják az architektúra-kozi konzisztenciát.
- Kizárólag hardveres utasításkészletre épülő implementációk, amelyek WebAssembly vagy AES-bővítés nélküli környezetben nem fordíthatók.

A `ihash` 32 / 64 / 128 / 256 bites előtag-konzisztens kivonatot, tetszőleges hosszúságú streamelt kulcsfolyamot és 8 bájtos hash-tábla állapotot biztosít.

Kimenet az `x86_64`, `x86`, `aarch64`, a beépített skalár T-táblás háttértároló ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) és a tisztán szoftveres CPU-vektoros ([fearless_simd](https://docs.rs/fearless_simd)) között bitenként azonos; támogatja a `#![no_std]`-t és a C ABI szerinti exportálást.

${ ./bench/overview.md }

## Használat

A teljes példakód a [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) fájlban található; futtatási parancs:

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

### Fordítási beállítások

Ajánlott a projekt vagy a munkaterület gyökérkönyvtárában lévő `.cargo/config.toml` fájlban engedélyezni a hardveres AES-t és az alap SIMD-tulajdonságokat:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Mire van szükség az engedélyezéshez?

- A Rust alapértelmezetten csak a legalacsonyabb közös utasításcsomag-bázisra fordítja a kódot; `+aes` nélkül a hardveres AES futásidejű függőmutató-tábla-alapú diszpácsoláson keresztül érhető el, a kompilátor pedig nem tudja inline-olni a `HashMap` kémlelő ciklusába és a `<= 128 B` rövid kulcsú híváspontokba.
- Engedélyezés után a `0..=128 B` crate-keresztezve közvetlenül natív AES utasításokká inline-olható; a `std` engedélyezésekor az `x86_64`-on a `> 128 B` futásidejű felfedezéssel automatikusan `AVX + AES`, `AVX2 + VAES` vagy `AVX-512F + VAES` backendre frissül.
- Hardveres elterjedtség: Intel Westmere (2010), AMD Bulldozer (2011) és az azt követő `x86_64`, valamint a vezető szerverek és asztali/mobil `aarch64` processzorok mind natívan hardveres AES-szel rendelkeznek.
- Hardveres AES nélküli környezet: a `rustflags` elhagyásával automatikusan beépített skaláris T-tábla tartalékra kapcsol; a `RISC-V` és a `WebAssembly` nem igényel extra beállítást; tiszta CPU szoftveres vektoros gyorsításhoz a `cpu` featuret kell engedélyezni és az `ihash::cpu`-t hívni.

## Interfész

### Mag nélküli alapértelmezett interfész

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, a `std` engedélyezésekor a `std::io::Read` implementációja
- `IHasher`: `new()`, `finish_u128()`, implementálja a `core::hash::Hasher`-t
- `IBuildHasher`: `new()`, `default()` (`std` alatt minden szál számára egyedi véletlen mag; `no_std` alatt a mag `0`-ra esik vissza)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (a `std` engedélyezésekor `hashbrown` alapján biztosítva, támogatja a `new()` és a `with_capacity(cap)` metódust)

### Explicit seed modul

Rögzített `u64` mag átadásakor az `ihash::seed` almodulustban található megfelelő függvényt kell hívni:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (`hash256(&[], seed)`-ből levezetve)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (az utolsó kettőhöz `std` szükséges)

### Tisztán szoftveres tartalék és C interfész

- `ihash::cpu` (a `cpu` feature szükséges): a gyök-modul teljes függvénykörét, a `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (a `std` szükséges, a gyök-modul `HashMapExt` / `HashSetExt`-jével közös) és a `cpu::seed` almodult tükrözi; a szabad függvények, `Stream`, `IHasher`, `IBuildHasher` és a maggal ellátott halmazkonstrukció számára `fearless_simd::Level`-t megadva elérhető a `*_with_level`, `with_level` és `from_root_with_level` bejárás.
- `ihash::c` (a `c` funkció szükséges): C ABI szimbólumok exportálása, amelyek megegyeznek az [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) fejlécfájllal (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` és a hozzájuk tartozó `*_seed` belépési pontok); statikus könyvtár építhető a `cargo rustc -p ihash --release --features c --crate-type staticlib` paranccsal.

## Feature-kapcsolók

- `std` (alapértelmezetten engedélyezett): a `HashMap` / `HashSet` engedélyezése, futásidejű utasításkészlet-diszpácsolás, `std::io::Read` és szálanként véletlen hash-tábla-mag. Kikapcsolás után `#![no_std]` környezetben működik.
- `cpu`: Engedélyezi az `ihash::cpu` tisztán szoftveres AES + SIMD tartalékmegvalósítást.
- `c`: Exportálja az `ihash::c` stabil C ABI szimbólumait.

## Kiterjesztett kimenet és címezhető adatfolyam

### Prefixus-konzisztencia és véletlenszerű pozicionálás

A hagyományos hash csak rögzített hosszúságú egészet ad vissza; több pseudo-véletlen bájt igénybevelekkor rendszerint sós hozzáadás újraszámolást igényel. Az `ihash` tetszőleges hosszúságú bájtárammá bővíti a kimenetet:

- Prefixus bitről-bitre azonos: a `hash32`, `hash64`, `hash128`, `hash256` kimenete bitről-bitre megegyezik a `hash_xof` és a `Stream` kimenetének első 4, 8, 16, 32 bájjal, így ugyanannak a bemenetnek a több bájtszélességű kimenete egyszeri kivágással elérhető, újraszámolás nélkül.
- Konstans idejű pozicionálás: a `Stream::seek(pos)` közvetlenül a blokszám alapján számítja ki a tetszőleges bájt-eltolásnál szükséges kulcsáramot vagy helyben végzett XOR-alapú dekódolást, az előző bájtok soros generálása nélkül.

### Alkalmazási területek

- Egyetlen digestből több paramétercsoport levezetése: egyetlen `hash256` számítás vagy `hash_xof` olvasás során több Bloom-szűrő index-csoportot, súlytáblát vagy inicializáló vektort vághatunk ki.
- Szeletelt áram-keverés és párhuzamos olvasás: a több szál ugyanannak a 256 bites gyök-csomópontnak a saját eltolásaira `seek`-el párhuzamosan hajtja végre a `xor_keystream`-et.
- Determinisztikus terhelésteszteszt és korpuszgenerálás: a `Stream` révén GB-nagyságrendű, reprodukálható pseudo-véletlen payload áramló generálása, teljes memóriablokk előzetes foglalása nélkül.

A `Stream` nagysebességű, nem kriptográfiai áram-keverési forgatókönyvekre szánt; kriptográfiai bizalmasságot és támadásállósági garantiát igénylő esetben szabványos kriptográfiai csomagot kell választani.

## Alkalmazhatási összehasonlítás

A választásnál az áteresztőképességen túl a kimeneti bitszélességet, a platformok közötti konzisztenciát és a struktúra méretét is értékelni kell.

### Kimeneti bitszélesség és streamelt kiterjesztés

| Algoritmus | Kimeneti bitméret   | Kiterjesztett kimenet | Kimeneti stream véletlenszerű pozicionálása |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256 | Támogatott            | Támogatott                                  |
| gxhash     | 32 / 64 / 128       | Nem támogatott        | Nem támogatott                              |
| lanehash   | 64 / 128            | Nem támogatott        | Nem támogatott                              |
| xxh3       | 64 / 128            | Nem támogatott        | Nem támogatott                              |
| foldhash   | 64                  | Nem támogatott        | Nem támogatott                              |
| ahash      | 64                  | Nem támogatott        | Nem támogatott                              |
| fxhash     | 32 / 64             | Nem támogatott        | Nem támogatott                              |

A 32 / 64 bites kimenet memóriahash-táblákhoz és szeletelt modulo műveletekhez illik; perzisztens tartalomcímzéshez, tartalmi darabolásos duplikáció-eltávolításhoz vagy milliárd nagyságrendű objektumcache-ekhez a 128 / 256 bites kimenet javasolt.

Az `ihash` fordítási idejű konstans genericusokkal metszi ki a felső fele kör-függvényeit, így a rövid kimeneti hívásoknál nincs extra kör-függvény-költség.

### Platformfüggetlen konzisztencia és futtatókörnyezet

| Algoritmus | Platformok közti konzisztencia                 | Hardveres AES hiányában fallback | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Hardveres / szoftveres / skalár                | Támogatott                       | Támogatott   |
| gxhash     | Azonos főverziójú hardverek között konzisztens | Fordítási hiba                   | Támogatott   |
| lanehash   | Platformok közti konzisztencia                 | Támogatott                       | Támogatott   |
| xxh3       | Platformok közti konzisztencia                 | Támogatott                       | Támogatott   |
| foldhash   | Nem garantált                                  | Támogatott                       | Támogatott   |
| ahash      | Nem garantált                                  | Támogatott                       | Támogatott   |
| fxhash     | Nem garantált                                  | Támogatott                       | Támogatott   |

A `foldhash`, `ahash` és `fxhash` egyfolyamatú memóriahash-táblákra fókuszál, nem garantál architektúra-független kimenet-azonosságot; a perzisztens index-validáció és a kimeneti cache-szeletekhez platformfüggetlen, bitről-bitre azonos kimenet szükséges.

### Állapotméret és hash-tábla költsége

Az alábbiakban a különböző könyvtárak folyamatos hasholóinak és táblázat magszolgáltatásának 64 bites cél esetén struktúra mérete látható (bájtból; `ahash` szoftveres tartalék folyamatos állapot 32 bájt, `x86_64` hardveres AES-szel 48 bájt; `xxh3` egyedi magszolgáltatás/kulcs esetén a konstruktort és folyamatos állapotot 216 és 576 bájtra emeli):

| Algoritmus | Stream állapot | Táblos seed állapot |
| -------- | -------: | ---------: |
| ihash      |              8 |                   8 |
| gxhash     |             16 |                  16 |
| lanehash   |             48 |                  24 |
| xxh3       |            384 |                   0 |
| foldhash   |             48 |                   8 |
| ahash      |             32 |                  32 |
| fxhash     |              8 |                   0 |
| std        |             72 |                  16 |

Az `IBuildHasher` és az `IHasher` egyaránt mindössze 8 bájt foglal el; nagy számú kis tábla karbantartásakor a metaadatok memóriafoglalása alacsonyabb, és a kritikus útvonal közvetlenül egy 64 bites általános célú regiszterben tartható.

${ ./bench/quality.md }

## Tervezői elvek

Az `ihash` az [gxhash](https://docs.rs/gxhash) egyetlen utaságúságú AES kör-függvényes diffúzióját, a [lanehash](https://crates.io/crates/lanehash) párhuzamos többcsatornás sávja és a [foldhash](https://docs.rs/foldhash) egyetlen regiszteres állapot-hajtogatást egyesíti, biztosítva, hogy minden 16 bájt bemenet legalább egy AES állapottranszformáción menjen keresztül.

Fordítási idején egy rögzített főmagból `SplitMix64` segítségével generálódik az összes kör-állandó és a 16 csatorna kezdeti kulcsa, csomagolva egy 64 bájt igazított, csak olvasható `TBL` állandó-táblába; a mag nélküli gyors útvonal számára a `TBL` előbenyitja az `sv0 = F(fin_li[6])`-t és az elő-XOR kulcsokat `lane_sv0_li[i] = lane_li[i] ^ sv0`, így elkerülve a hívásonkénti mag-bontást.

Az alábbiakban `F(x) = MixColumns(ShiftRows(SubBytes(x)))` a teljes, kulcs nélküli AES kör-függvényt jelöl, `FL(x) = ShiftRows(SubBytes(x)))` az oszlokkeresszel ellátott végkör AES-t, a `+` két 64 bites csatorna körülményes vektoros összeadását (`u64x2::wrapping_add`), a négy oszlopos szétszórt hossz-kulcsot pedig `lk = [len32; 4]` jelöli (`> 2048 B` esetén az alsó 32 bit `(len as u32) ^ ((len >> 32) as u32)`-ra hajtogatódik).

### Fokozatos abszorpció

| Hossztartomány | Párhuzamos sávok száma | Abszorpció és keverés szerkezete                                                                                                                                                                                                                                                                                                                                 |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                      1 | `16 B` teljes blokkos betöltés, `8..=15 B` kezdő- és vég 2×8B, `4..=7 B` kezdő- és vég 2×4B, `1..=3 B` mintavételezés `[0, len >> 1, len - 1]`, `0 B` nullvektor; seed esetén először kibontás `sv = F([seed, seed] ^ c)`, majd `u = F(F(b ^ sv) ^ lk)` számítása, végül visszacsatolásos kimenet `lo = F(u) + u`                                                |
| `17..=32 B`    |                      2 | Két párhuzamos sávval az első és utolsó 16B abszorpciója, eredményezve `a = F(b0 ^ k0)` és `c = F(b1 ^ k1)`; a 0. sáv először `lk` keverésével, egy `F` kör után az 1. sávval összevonva: `u = F(F(a ^ lk) ^ c)`, visszacsatolásos kimenet `lo = F(u) + u`                                                                                                       |
| `33..=64 B`    |                      4 | Négy párhuzamos sávval az első és utolsó 32B abszorpciója sávonként (`[ptr, ptr+16, end-32, end-16]`), eredményezve `l_i = F(b_i ^ key_i)`, 4 útas aszimmetrikus lezáróba lépés                                                                                                                                                                                  |
| `65..=128 B`   |                      4 | Első körben négy sávval az első 64B `head[0..4]` abszorpciója; második körben az `i`. sáv szimmetrikus nyílás `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) bevitelével egy `F` kör abszorpciója, nulla további AES körrel ritka kulcsok és átfedő byte-különbségek eliminálása                                                                                |
| `129..=512 B`  |                      4 | `129..=192 B` 3 sávos gyorsúton; a többi 64B sávokkal váltakozó normális sorrendű és félwide nyíláscsere `i ^ 2` abszorpcióval, utolsó szakasz `end - 128` és `end - 64` feldolgozása után összevonás                                                                                                                                                            |
| `513..=2048 B` |                      8 | 128B lépésközzel, 64B váltakozó félcsoport abszorpcióval; utolsó szakasz `end - 128` helyén 32B nyíláscsere `i ^ 2`, majd `p_i = F(A_i) ^ A_{i+4}` (`A_i` a sávok abszorpció utáni állapota) szerint 4 sávra összevonás                                                                                                                                          |
| `> 2048 B`     |                     16 | 256B sávokkal váltakozó csoportközi (`lo`/`hi` félcsoportcsere) és normális sorrendű abszorpció, mindig cím-növekvő sorrendben olvasva; `x86` / `x86_64` esetén `> 32 KiB`nél 768..1152 B-el előre L1 cache prefetch; utolsó szakasz `end - 256` csoportcsere abszorpció után kétszintű hajtás (`m_i = F(A_i) ^ A_{i+8}`, majd `p_i = F(m_i) ^ m_{i+4}`) 4 sávra |

### Aszimmetrikus lezárás és felső bitek levezetése

A 4 csatornás állapot `[l0, l1, l2, l3]` aszimmetrikus lezáróba lép, az izomorf oszlopok lineáris eliminációját és a levágási diszkriminátort megszüntetve:

1. A 0. csatorna oszlokkeresszel ellátott végkört futtat, majd XOR-olja a 2. csatornával: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64`-on egy `aese` utaságással elkerülhető az `aesmc`, `x86`-on egy `aesenclast`).
2. A 1. csatorna egy `F`-kör után 64 bites vektoros összeadást végez a 3. csatornával, majd bájtonkénti szálással keveri az alsó és felső félrészt: `q1 = zip_u8(F(l1) + l3)`, ezzel felbontja az oszlop-egyesítést és a XOR-kompenzációt.
3. Két ág egyesítése és aritmetikai Davies-Meyer elővisszacsatolt kimenet az alsó 128 bitekre: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

A 256 bites felső fél `hi` fordítási idejű konstans genericus `const HI: bool` segítségével igény szerinti engedélyezéssel működik (`hash32` / `hash64` / `hash128` fordítási idején nulla többletköltséggel metszhető ki); a `lo`, a kevert állapot `mix` (4 csatornás lezárásnál `q1`, `0..=16 B`-nél `sv`, `17..=32 B`-nél az 1. csatorna `c` kimenete), a hossz-kulcs `lk` és a lezárási állandók 3 sorozatos AES-körön keresztül levezetve: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Kiterjesztett kimenet és áramkód

A `hash_xof` és a `Stream` a `hash256` kimenetének 32 bájtját használja `root` gyök-csomópontként:

- A `0..32` eltolásnál közvetlenül másol vagy XOR-olja a `root` megfelelő szegmensét, így garantáltan bitről-bitre prefixus-konzisztens a `hash32` / `hash64` / `hash128` / `hash256` kimenettel.
- A 32. bájttól kezdve 16 bájtos blokkokban fut 3 kör leegyszerűsített AES-CTR: a blokkazonosító `blk = (pos - 32) / 16` alapján konstruálódik a számláló `(blk, blk.wrapping_mul(M_CTR))`, a `root` és a stream konstansokból 3 csoport körkulcs levezetésre kerül: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; 2 kör `F` és 1 kör `FL` után a végső XOR-olással a `rk0` kimenetet kapjuk.
- A hardveres útvonal 8 utas 128 bites (`aarch64` NEON / `x86_64` AES-NI), 4 utas 128 bites (32 bites `x86`) vagy 4 utas széles vektoros (`VAES256` 8 blokk/iteráció, `VAES512` 16 blokk/iteráció) párhuzamos számítást használ, és közvetlenül támogatja tetszőleges eltolású ugrást.

### Hardveres alkalmazkodás és szoftveres tartalék

- Két szempontú AES-egyesítés: fordítási idején az `AesMode` megkülönbözteti a `PreXor`-t (`aarch64` natív `aese + aesmc` makro-egyesítés és skaláris T-tábla) a `PostXor`-tól (`x86` / `x86_64` natív `aesenc` / `aesenclast`) XOR-egyesítési sorrendben; a kritikus ciklus nem tartalmaz plusz XOR-utistáslásot.
- Statikus inline-olás és futásidejű diszpácsolás: `std` alatt igény szerint `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` vagy skaláris T-táblára diszpácsol; `x86` / `x86_64`-on fordítási idején `+aes,+sse2` engedélyezésekor a `0..=128 B` közvetlenül inline-olódik, a `> 128 B` pedig futásidejű felfedezéssel automatikusan szélesebb backendre frissül.
- Tisztán szoftveres vektoros ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` esetén 64 bájtra igazított 4×1 KiB-os skalár T-táblát használ ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` esetén 4 vagy 8 útvonalas sávos bontást alkalmaz; `> 2048 B` esetén 32 csoportos dupla sávokban 4 db 64B-os állapotvágást helyben forgatva halad előre 16 útvonalas állapottal a regiszter-túlcsörgés kiküszöbölésére; `>= 64 B` folyamatos kimenetnél 4 blokkon párhuzamos 3 fordulatú SIMD CTR-t használ; a [fearless_simd](https://docs.rs/fearless_simd) révén nulla platform-függő feltételes fordítást igénylő szétválasztás, a szélesbájtos táblakereső háttér (NEON `TBL4`, AVX-512, WASM) teljes S-box-t alkalmaz, az AVX2 / SSE4.2 pedig `GF((2^4)^2)` összetett test tornyos táblakeresést, hardveres bájtszintű keverés hiányában automatikusan visszatér a skalár T-táblához, az eredmények bitenként azonosak.

### Hash-tábla állapot és mag-szakasztás

Az `IHasher` az áramló állapotot egyetlen 8 bájt `u64`-re tömöríti: a rögzített hosszúságú egész és `0..=64 B` szegmensbe írás 64×64→128 bites hajtogatott szorzásos gyors útvonalon halad; a `> 64 B` szegmensbe írás fő AES 64 bites útvonalra esik vissza (128 bites kimenetnél a `finish_u128` az állapotról újabb hajtogatott szorzással generálja az alsó 64 bitet).

A `std` engedélyezésekor az `IBuildHasher::default()` a szálonkénti `RandomState` által inicializált magmaghelyekről zárolásmentes aranymetszés-szerű lépést hajt végre, majd összecsukással táblánkénti független magot vezet le; 8 bájtos állapotméret megtartása mellett ellenálló a kulcsok és táblák közötti hash-áradással szemben (adverszáris teszt: [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
