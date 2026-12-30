# Enîna herî lezgîn a heşayên ne-kriyoyî, bi heman demê derxistina dirêjkirî (XOF) ya wekhevî bitwise li ser platforman û şîfreyên herimî yên adresbar peyda dike.

Pirtûkeke hashê ya ne-kûdrîktîkî ya nav-platformê ya ser binasekî fonksiyona dorê AES, piştgirî dide derketina firehkirî û şîfraya herikî ya xwe-gihêjbar.

Di 6 `host`ên `x86_64` û `aarch64` de bi ceribandina şîn, leza tam-slicing di nav 16 algorîtmaya ceribandî de li cihê yekem e, `HashMap` di nav algorîtmayên ku lêkolîna kalîteyê derbas kirine de li cihê yekem e, û 32 / 64 / 128 / 256 bit bi sifir şikestinan 20 ciyên lêkolîna statistikî ya kalîteyê ya [smhasher3](https://crates.io/crates/smhasher3) derbas kir (ji bo armancên ne-kryptografîk, garantîya dijî-lêdana kryptografîk nayê peyda kirin).

Hashên ne-krîptografîk ên giştî bi gelemperî bi du cûre kompromîsên endezyariyê re rûbirû dibin:

- Peyamdêrên ku tenê leza tabloya heşê dibersivînin, ji encamên wekhev li nav arşîtektonkên cuda peyda nakin.
- Peyamdêrên tenê ji bo koma fermanên hardware ve, li jûra WebAssembly an jûra bê firehkirina AES nayên kompîl.

`ihash` dîjestên pêşgir-lihevhatî yên 32 / 64 / 128 / 256 bit, herrika kilîdê ya herikbar a bi dirêjahiya keyfî û rewşa tabloya hashê ya 8 baytî pêşkêş dike.

Di navbera `x86_64`, `x86`, `aarch64`, paşxaneya T-table ya skaler a hundirîn ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) û vektorên nermalavî yên tenê CPU ([fearless_simd](https://docs.rs/fearless_simd) de, bi awayekî bit-bi-bit wekhev e; `#![no_std]` û derxistina C ABI jî piştgirî dike.

${ ./bench/overview.md }

## Bikaranîn

Ji bo nimûneya koda temam, binêre [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); fermana xebitandinê:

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

  // API ya bingehîn a bê-temen (diyarkirî û bi-rastîya-bit li ser x86_64, aarch64 û CPU temam).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Hash-a derana berfirehker (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // API-ya tohma ya rast di bin `ihash::seed` de ye.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Şîfrerêka rêkê ya bi xwe-kirinê (kilîta bingehîn a bê-temen an rêkê kilîtê bi temen).
  let mut buf_li = *b"şîfreya herikê ya bilez a ne-krîptografî";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("herik  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Hasherê bi rewş û HashMap / HashSet a bi şêwaza standard.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hashker  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "nexşe/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Paşvekêşana SIMD a vebijarkî ya CPU-ya safî (taybetmendî = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Rêkxistina kompîlasyonê

Bi pirsa li dosyaya `.cargo/config.toml` ya li ser gora bingehîn a projeyê an qereba de taybetmendiyên AES hardware û SIMD bingehîn:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Çima pêwîst e were ve-bûn?

- Bi xweya xwe Rust tena li ser xeta bingehîn a herî kêm a emirên hevpar kombîn dike; bê ve-bûna `+aes`, AES a donexwareyî pêdivî bi tabloya nîşanker-fonksiyona dema-gerandê heye, kombîner nikare wê di berdana lê-gera `HashMap` û xalên banga tomanên kurt ên `<= 128 B` de navxweyî bike.
- Piştî ve-bûnê, `0..=128 B` dikare rasterast di nav crate-an de wek emirên AES yê donexwareyî navxweyî bibe; gava `std` vebe, `x86_64` ji bo `> 128 B` hîn jî bi lê-gera dema-gerandê bi-xweber hêsil dike ber `AVX + AES`, `AVX2 + VAES` an `AVX-512F + VAES`.
- Belavbûna hardware: Intel Westmere (2010), AMD Bulldozer (2011) û piştre `x86_64`, û prosesorên sereke yên server û desktop/mobil `aarch64` hemû bi AES-ê hardware ve wextar in.
- Derdorê bê-AES-donexware: tena `rustflags` rakin da ku bi-xweber bexerê skalarê T-table-yê bûnî bi kar bîne; `RISC-V` û `WebAssembly` pêdivî bi smecirandina zêde nake; heke lezandina vektora nermalawî ya CPU-yê were xwestin, taybetmendiya `cpu` veke û `ihash::cpu` bixwîne.

## Navrûn

### Rasthatina bingehîn a bê-toh

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, dema `std` hatiye vekirin `std::io::Read` pêk tîne
- `IHasher`: `new()`, `finish_u128()`, `core::hash::Hasher` tê pêk anîn
- `IBuildHasher`: `new()`, `default()` (li `std` wek toha rasthatinî ya serxwebûn a her helûyî, li `no_std` vegera tohê `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (dema `std` were çalak kirin, li ser bingeha `hashbrown` tê peyda kirin û `new()` û `with_capacity(cap)` piştgirî dike)

### Modula tova eşkere

Dema toha `u64` a diyarkirî tê dayîn, fonksiyonên li jêr `ihash::seed` bixwîne:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (ji `hash256(&[], seed)` tê derxistin)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (du yên dawî `std` hewaz dikin)

### Paşverûya nermalava tenê û navrûna C

- `ihash::cpu` (pêdivî bi taybetmendiya `cpu`): wek modûla kokê hemû fonksiyon, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (pêdivî bi `std`, parve dike `HashMapExt` / `HashSetExt` ya modûla kokê) û modûla `cpu::seed`, û ji bo fonksiyonên azad, `Stream`, `IHasher`, `IBuildHasher` û çêkirina komên bi-toh, deriyên `*_with_level`, `with_level` û `from_root_with_level` ên `fearless_simd::Level` a diyarkirî dide.
- `ihash::c` (taybetmendiya `c` pêwîst e): nîşanên C ABI yên li gorî pelê serî [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) derdixe (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` û xalên destpêkê yên têkildar ên `*_seed`); ji bo avakirina pirtûkeke statîk, pêk bîne: `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Kilîtên taybetmendiyê

- `std` (bi xwe ve e): `HashMap` / `HashSet`, belavbûna seta emiran a dema-gerandê, `std::io::Read` û toha rasthatinî ya rexga hashê ya her helûyî vedike. Piştî girtinê di derdorê `#![no_std]` de ye.
- `cpu`: `ihash::cpu` nermalava saf AES + ceribûna paşxanê ya SIMD çalak dike.
- `c`: nîşanên C ABI yên aram ên `ihash::c` derdixe.

## Derana berfireh û herika adreskirî

### Wekeviya pêşgotî û cih-gera rasthatinî

Hashên kevneşopî tena hejmarên firehiya diyarkirî vedigerîne; dema baytên zêdeyî ne-rasthatinî hewce bike, zik êdî toh zêde bike û nû hejmar bike. `ihash` derketinê heta herikê baytan ê firehiya bi-xweyî fireh dike:

- Wekeviya pêşgotî bit-bi-bit: `hash32`, `hash64`, `hash128`, `hash256` bi rêzî bi 4, 8, 16, 32 baytên pêş ên derketina `hash_xof` û `Stream` bit-bi-bit wekhev in; mexûrên pir-firehî yên heman têketinê dikare bi gelek carekê were girtin, bê nû-hejmartin.
- Cih-gera leza domdar: `Stream::seek(pos)` rasterast bi hejmarê bloke herikê kilitê li her vegehê baytan dîsê an jî bi-xwedî-cuda-bihev (in-place XOR) dilûn dike, bê hilberîna rêz-ber-dana baytên berê.

### Cihên karbidanê

- Derxistina pir-cûpel parametre ji mexûrê yek: carekê `hash256` hejmar bike an `hash_xof` bixwîne, paşê parçeyên pir-cûpel ên nîşanderên filtra Bloom, tabloyên giraniyê an vektorên destpêkê derxe.
- Şêwirandina herikî ya parçeyî û xwendina berev: gelek helû heman kokê 256-bitî digirin, `seek` li vegehên xwe dikin û `xor_keystream` bi-ber hev pêk tînin.
- Pêşbirîna diyarkirî û çêkirina korpûsê: bi `Stream` barî ne-rasthatinî yên GB-pîvanî yên dubare-bar bixebitin, bê pêş-alokirina bîra tevahî.

`Stream` ji bo cihên şêwirandina herikî ya lezê-ne-kûdrîktîkî ye; dema serbazbûna kûdrîktîkî û garantiya dij-hucrikê hewce be, setên kûdrîktîk ên standard hilbijêre.

## Berawirdkirina hilbijartinê

Ji bilî rêjeya derbasbûnê, di hilbijartinê de divê firehiya bit a derketinê, lihevhatina navbera aliyan û mezinahiya strukturê jî were nirxandin.

### Firehiya bit a derana û belavkirina herikê

| Algorîtm | Firehîniya berdanê  | Berdana firehtir | Cihgirtina bêserûber a rêya berdanê |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Heye             | Heye                                |
| gxhash   | 32 / 64 / 128       | Nîn e            | Nîn e                               |
| lanehash | 64 / 128            | Nîn e            | Nîn e                               |
| xxh3     | 64 / 128            | Nîn e            | Nîn e                               |
| foldhash | 64                  | Nîn e            | Nîn e                               |
| ahash    | 64                  | Nîn e            | Nîn e                               |
| fxhash   | 32 / 64             | Nîn e            | Nîn e                               |

32 / 64 bit guncan in ji bo rexgên hashê yên di bîr de û modulo-ya parçeyî; ji bo nîşanderiya naverê ya mayî, ji-nû-xistina parçeyên naverê an cache-a tomanan a pîşeyî, 128 / 256 bit tê pêşniyar kirin.

`ihash` bi cûreya domdar a dema-kombînê beşa jorîn a doran dikişîne; bangên mexûrên kurt bê-behayê zêdeyî dorê ne.

### Yekitiya li ser peravên cuda û jîngeha xebatê

| Algorîtm | Lihevhatina nav-platforman                       | Piştgiriya AES a bê-hardware | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Hardware / nermalîşk / skalar                    | Heye                         | Heye         |
| gxhash   | Lihevhatina hardware-yên wekhev ên sêwana sereke | Şikestina kîmbûnê            | Heye         |
| lanehash | Lihevhatina nav-platforman                       | Heye                         | Heye         |
| xxh3     | Lihevhatina nav-platforman                       | Heye                         | Heye         |
| foldhash | Nediyar                                          | Heye                         | Heye         |
| ahash    | Nediyar                                          | Heye                         | Heye         |
| fxhash   | Nediyar                                          | Heye                         | Heye         |

`foldhash`, `ahash` û `fxhash` ji bo rexgên hashê yên di bîr ên heman pêvajoyê ne, wekeviya mexûrê nav-arkîturmayê nediqimin; lê-gera nîşanderiyê ya mayî û parçeyiya cache-a nav-pir-arkîturmayê pêdivî bi wekeviya bit-bi-bit a nav-platformê heye.

### Qebareya rewşê û lêçûna tabloya haşê

Li jêr mezinahiya strukturê ya hasher-ên herikbar û rewşa toya tabloyê ji bo armancê 64-bit (yekeyê: bayt; di `ahash`-ê bi paşvebirina nermalê rewşa herikbar 32 bayt e, dema AES-ê hardware ya `x86_64` were çalak kirin 48 bayt e; `xxh3` bi to/klîla xweyî çêker û rewşa herikbar bi rêz 216 û 576 bayt digihêjin):

| Algorîtm | Rewşa rêyî | Rewşa tohîjeyê |
| -------- | -------: | ---------: |
| ihash    |          8 |              8 |
| gxhash   |         16 |             16 |
| lanehash |         48 |             24 |
| xxh3     |        384 |              0 |
| foldhash |         48 |              8 |
| ahash    |         32 |             32 |
| fxhash   |          8 |              0 |
| std      |         72 |             16 |

`IBuildHasher` û `IHasher` her du tena 8 bayt digirin; dema rexgên biçûk ên zêde tên birêvebirin, karê bîra metadata kêmtir e, û riya germ dikare rasterast di qeydera giştî ya 64-bit de were parastin.

${ ./bench/quality.md }

## Prensîbên sênavekirinê

`ihash` belavbûna fonksiyona dorê AES ya emirê yek ên [gxhash](https://docs.rs/gxhash), rêyên paralel ên pir-reyî yên [lanehash](https://crates.io/crates/lanehash) û komkirina rewşa qeydera yek ên [foldhash](https://docs.rs/foldhash) tevlihev dike, û ew misoger dike ku her 16 baytên têketinê bi kêmî dorê yekî veguherîna rewşa AES bînin.

Dema kombînê, hemû domdarên dor û 16 kilitên destpêkê yên rêyan ji toha kok a diyarkirî bi `SplitMix64` tên çêkirin û di nav tabloya domdarê tena-xwendin ê hevsengî-64-bayt `TBL` de tên pakkirin; ji bo riya bilez a bê-toh, `TBL` `sv0 = F(fin_li[6])` û kilitên pê-cuda-bihev `lane_sv0_li[i] = lane_li[i] ^ sv0` pêş-vedike, û toh-vedan ji her bangê radike.

Li jêr `F(x) = MixColumns(ShiftRows(SubBytes(x)))` dorê tevahî ya bê-kilit a AES temsîl dike, `FL(x) = ShiftRows(SubBytes(x))` dorê dawî ya AES bê tevliheviya stûnê temsîl dike, `+` zêdekirina vektora ber-girtî ya du kanalên 64-bit `u64x2::wrapping_add` temsîl dike, û toha firehiya belavkirî ya çar-stûn wek `lk = [len32; 4]` tê nivîsandin (ji `> 2048 B` ve, 32 bitên jorîn wek `(len as u32) ^ ((len >> 32) as u32)` tên komkirin).

### Lêgirtina qat-bûyî

| Astên dirêjahiyê | Hejmara rêyên hevgirtî | Avahiya vexwendin û tevlihevkirinê                                                                                                                                                                                                                                                                                                           |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                      1 | `16 B` bar-danîna blokê tevahî, `8..=15 B` du-8B li destpêk û dawî, `4..=7 B` du-4B li destpêk û dawî, `1..=3 B` nîvebarî `[0, len >> 1, len - 1]`, `0 B` vektora sifirê bigire; heke tohî hebe, beriya hemûyan fireh bike `sv = F([seed, seed] ^ c)`, hesab bike `u = F(F(b ^ sv) ^ lk)`, paşê bi derketina pêş-berdanê `lo = F(u) + u`     |
| `17..=32 B`      |                      2 | Her du rê bi hevûdu 16B li destpêk û dawî vexwînin û digihêjin `a = F(b0 ^ k0)` û `c = F(b1 ^ k1)`; rêya 0 beriya hemûyan `lk` tê de tevlîhevke, piştî yek gava `F` bi rêya 1 re bihevrêje: `u = F(F(a ^ lk) ^ c)`, derketina pêş-berdanê `lo = F(u) + u`                                                                                    |
| `33..=64 B`      |                      4 | Çar rê bi hevûdu 32B li her destpêk û dawî vexwînin (`[ptr, ptr+16, end-32, end-16]`) û digihêjin `l_i = F(b_i ^ key_i)`, derbasî dawîkerê 4-rêyî asîmetrîk dibin                                                                                                                                                                            |
| `65..=128 B`     |                      4 | Gava yekem çar rê 64B yên pêş `head[0..4]` vexwînin; gava duyem rêya `i` bi şêwreyê hevseng `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) wek tê de vexwendina yek gava `F`, sifir gava AES ya zêde betalbûna ferqê di dikeyên birûnde û baytên dubarebûyî de jê dike                                                                      |
| `129..=512 B`    |                      4 | `129..=192 B` rêya bilez a 3 şerîdanê; yên mayî li gorî 64B şerîdan bi nîv-şêwre `i ^ 2` tê de vexwendin, beşa dawî piştî `end - 128` û `end - 64` tê de bihevrêjiyê                                                                                                                                                                         |
| `513..=2048 B`   |                      8 | Bi gava 128B, 64B bi nîv-komên cuda tê de vexwendin; beşa dawî li `end - 128` bi 32B nîv-şêwre `i ^ 2`, li gorî `p_i = F(A_i) ^ A_{i+4}` (`A_i` rewşa piştî vexwendina her rêyê ye) derbasî 4 rêyan dibe                                                                                                                                     |
| `> 2048 B`       |                     16 | Bi şerîdanên 256B, nîv-komên `lo`/`hi` bi rêzê cuda tê de vexwendin û her car bi rêza zêdebûna adresan tê de xwendin; `x86` / `x86_64` li `> 32 KiB` 768..1152 B berê L1 cache; beşa dawî `end - 256` piştî nîv-komê vexwendin bi du-asteyî tê de bihevrêjiyê (`m_i = F(A_i) ^ A_{i+8}`, paşê `p_i = F(m_i) ^ m_{i+4}`) derbasî 4 rêyan dibe |

### Dawîkirina ne-sîmetrîk û derxistina bilind-bit

4 rê rewş `[l0, l1, l2, l3]` di nav dawîkirina ne-sîmetrîk de derbas dibin da ku lînyar-elîmata stûnên wekhev û dawî-kirina jê-bûrî jê bibe:

1. Kanala 0 dorê dawî bê-tevliheviya stûnê pêk tîne û bi kanala 2 cuda-bihev dike: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` emirê yek `aese` `aesmc` radike, `x86` emirê yek `aesenclast`).
2. Kanala 1 carekê `F` paşê bi kanala 3 zêdekirina vektora 64-bit dike û bi byte-rê nîvên bilind/kêm bi hev tê: `q1 = zip_u8(F(l1) + l3)`, hevsengiya stûnê û cud-bihev-berhevdanê qelq dike.
3. Dûşaxên hev têne komkirin û bi pêş-berê arîtmetîkî Davies-Meyer nîvê 128-bit ên jêr têne derxistin: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Nîvê bilind ê 256-bit `hi` bi cûreya domdar a dema-kombînê `const HI: bool` bi-rewş ve tê (`hash32` / `hash64` / `hash128` bi sifir behayî di dema kombînê de tên kurtkirin), ji `lo`, rewşa tevlihevî `mix` (4-rê dawî `q1` digire, `0..=16 B` `sv` digire, `17..=32 B` derketina rêya 1 `c` digire), toha firehiyê `lk` û domdarê dawî bi 3 dorên AES-a zencîrî tê derxistin: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Derketina firehkirî û şîfraya herikî

`hash_xof` û `Stream` 32 baytên derketina `hash256` wek kok `root` bikar tînin:

- Vegeh `0..32` rasterast kopî an cuda-bihev dike li parçeya wekhev a `root`, wiha wekeviya pêşgotî bit-bi-bit bi `hash32` / `hash64` / `hash128` / `hash256` garantî dike.
- Ji byte 32 ve li gorî qutiyên 16-byte 3 carane AES-CTR-yê hûrgultîkirî dimeşe: hejmara blokê `blk = (pos - 32) / 16` sînerjiyê `(blk, blk.wrapping_mul(M_CTR))` çêdike, ji `root` û sabita rêyê 3 çapa kêlîkên carane derdikevin: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, piştî 2 carane `F` û 1 carane `FL` îxor-a dawî bi `rk0` derdibe.
- Rêya donerimî bi 8 rêyên 128-bit (`aarch64` NEON / `x86_64` AES-NI), 4 rêyên 128-bit (32-bit `x86`) an jî 4-rêya vektorê berfireh (`VAES256` her car 8 blok, `VAES512` her car 16 blok) di heman demê de hesibandinê dike, û rasterast piştgiriya guherîn û lêgerîna her cihê dike.

### Guncandina donexwareyî û bexera nermalawî

- Hevbeşa du-wateyî ya AES: Di dema kombînê bi `AesMode` `PreXor` (yê `aarch64` donexware `aese + aesmc` makro-hevbeş û skalar T-table) û `PostXor` (yê `x86` / `x86_64` donexware `aesenc` / `aesenclast`) rêza cud-bihev-hevbeşiyê ji hev cuda dike, berdana germ emirên cud-bihev zêde nake.
- Navxweyî-ya statîk û belavbûna dema-gerandê: Li `std` bi hewceyî ber `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` an skalar T-table tê; gava `x86` / `x86_64` dema kombînê `+aes,+sse2` vebe, `0..=128 B` rasterast navxweyî dibin, `> 128 B` hîn jî bi lê-gera dema-gerandê bi-xweber hêsil dike ber peyva-ber bi-firehtir.
- Vektorên nermalavî yên tenê ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): ji bo `<= 128 B`, T-table ya skaler a 4×1 KiB bi hevrêzkirina 64-bytean tê bikaranîn ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); ji bo `129..=2048 B`, parçekirina şerîta 4/8 rêyan tê bikaranîn; ji bo `> 2048 B`, her komeke 32 koman bi du şerîtan, 4 komekên rewşên 64B bi awayekî cihî diguherînin û 16 rêyên rewşê pêş ve dibin da ku zêdebûna registeran derbas bikin; ji bo derxistina herikînê ya `>= 64 B`, 4 blok bi awayekî paralel 3 dorên SIMD CTR pêk tînin. Li ser bingeha [fearless_simd](https://docs.rs/fearless_simd), şertên platformê bêyî şertan tên belavkirin: paşxaneyên lêgerîna tabloyê yên byte-fireh (NEON `TBL4`, AVX-512, WASM) S-box-a tabloya temam bi kar tînin; AVX2 / SSE4.2 tabloya heyrane ya qada hevedudanî ya `GF((2^4)^2)` bi kar tînin; dema ku veguhastina bytean a hardwareyî tune be, bi awayekî xweber vedigere T-table ya skaler, û encam bi awayekî bit-bi-bit yek e.

### Rewşa rexga hashê û ji-vekirina tohan

`IHasher` rewşa herikî dide nav yek `u64` a 8-baytê: lê-dana hejmarên diyarkirî û tomanên `0..=64 B` bi riya bilez a hevgirtina 64×64->128-bit diçe, lê-dana tomanên `> 64 B` dîsa vegera riya AES 64-bit ya sereke (128-bit derketin `finish_u128` rewşê carekê din hevgirtina zêdekirinê dike da ku 64 bitên bilind çêbike).

Dema `std` were çalak kirin, `IBuildHasher::default()` ji cihê tombilka tomarkirina tohumê yê ku bi `RandomState` ya herikîna têkildar hatiye destpêkirin, bêyî kilît gavên rêjeya zêrîn pêk tîne û ji bo her tabloyê tohumekî serbixwe ji wê derdixe; bi vê yekê, di heman demê de ku mezinahiya rewşê 8 bytean dimîne, li dijî herikîna zêde ya hashê di navbera mifteyan û tabloyan de diparêze (ji bo testên berawirdkirinê, binêre [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
