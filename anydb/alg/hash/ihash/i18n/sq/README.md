# ihash

Bibliotekë hash jo-kriptografike ndër-platformë e bazuar në funksionin e raundit AES, që mbështet dalje të zgjeruar dhe shifër rrjedhëse të adresueshme.

Në 6 hosta `x86_64` dhe `aarch64` të testuara në praktikë, throughput-i i prerjes me gjatësi të plotë zë vendin e parë mes 16 algoritmeve të testuara, `HashMap` zë vendin e parë midis algoritmeve që kalojnë inspektimin e cilësisë, dhe 32 / 64 / 128 / 256 bite kalojnë të gjitha 20 testet statistikore të cilësisë të [smhasher3](https://crates.io/crates/smhasher3) me zero dështime (përdorim jo-kriptografik, nuk ofrohet garanci kriptografike ndaj përplasjeve).

Hashimi i përgjithshëm jo-kriptografik shpesh përballet me dy lloje kompromisesh inxhinierike:

- Zbatime që kërkojnë vetëm shpejtësinë e tavolisë së hash-it, pa garantuar rezultate të konsistente midis arkitekturash.
- Zbatime të destinuara vetëm për sketa të udhëzimeve të hardware-it, të padepërtueshme për të u kompiluara në WebAssembly ose në mjedje pa zgjerime AES.

`ihash` ofron përmbledhje me konsistencë prefiksi 32 / 64 / 128 / 256-bit, rrjedhë çelësash në transmetim me gjatësi arbitrare dhe gjendje tabele hash prej 8 bajtësh.

Prodhimet janë të barabarta bit për bit midis `x86_64`, `x86`, `aarch64`, rezervës së brendshme skolare T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) dhe vektorëve softuerikë të pastër të CPU-së ([fearless_simd](https://docs.rs/fearless_simd)); mbështetet `#![no_std]` dhe eksporti me ABI të C-së.

${ ./bench/overview.md }

## Përdorimi

Kodi i plotë i shembullit gjendet te [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); komanda për ekzekutim:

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

  // API e paracaktuar pa farë (deterministe & bit-për-bit mbarë x86_64, aarch64 dhe CPU pastër).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // API-ja e farës eksplicite gjendet nën `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Shifër rryshe me qasje rastësore (kyç i paracaktuar pa farë ose rryshë kyçesh me farë).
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

### Konfigurimi i kompilimit

Rekomandohet aktivizimi i AES-së harduerike dhe i veçorive bazë SIMD në `.cargo/config.toml` në rrënjën e projektit ose të hapësirës së punës:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Pse duhet aktivizuar?

- Rust si parazgjedhje përpilohet vetëm sipas bazës minimale të përbashkët të instruksioneve; kur nuk aktivizohet `+aes`, AES-i harduerik duhet të dërgohet përmes tabelës së treguesve të funksioneve në kohë ekzekutimi, dhe përpiluesi nuk mund t'i fusë ato inline në ciklin e provës të `HashMap` dhe në pikat e thirrjes për çelësa të shkurtër `<= 128 B`.
- Pas aktivizimit, `0..=128 B` mund të bëhet direkt inline si instruksione native AES përtej crate-ve; kur aktivizohet `std`, `x86_64` për `> 128 B` përsëri përmirësohet automatikisht sipas zbulimit në kohë ekzekutimi në `AVX + AES`, `AVX2 + VAES` ose `AVX-512F + VAES`.
- Përhapja e harduerit: Intel Westmere (2010), AMD Bulldozer (2011) dhe `x86_64` pas tyre, si dhe procesorët kryesorë të serverëve dhe desktop/mobil `aarch64` të gjithë vijnë natyrshëm me AES hardueri.
- Mjedis pa AES harduerik: thjesht hiqni `rustflags` për të kaluar automatikisht në rezervën skalare T-table të integruar; `RISC-V` dhe `WebAssembly` nuk kërkojnë konfigurim shtesë; nëse dëshironi përshpejtim me vektorë softuerikë vetëm CPU, aktivizoni veçorinë `cpu` dhe thirrni `ihash::cpu`.

## Ndërfaqja

### Ndërfaqja e paracaktuar pa farë

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, implementon `std::io::Read` kur `std` është aktivizuar
- `IHasher`: `new()`, `finish_u128()`, implementon `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (nën `std` është farë e rastësishme e pavarur për çdo thread, nën `no_std` kthehet në farën `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (kur `std` është aktivizuar, ofrohen bazuar në `hashbrown`; mbështesin `new()` dhe `with_capacity(cap)`)

### Moduli me farë eksplicite

Kur jepet një farë fikse `u64`, thirrni funksionin përkatës nën `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (e derivuar nga `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (dy të fundit kërkojnë `std`)

### Fallback thjesht softuerik dhe ndërfaqja C

- `ihash::cpu` (kërkon veçorinë `cpu`): pasqyron të gjitha funksionet e modulit rrënjë, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (kërkon `std`, ndan `HashMapExt` / `HashSetExt` e modulit rrënjë) dhe nënmodulin `cpu::seed`, dhe ofron për funksionet e lira, `Stream`, `IHasher`, `IBuildHasher` dhe konstruktorët e koleksioneve me farë hyrjet `*_with_level`, `with_level` dhe `from_root_with_level` që specifikojnë `fearless_simd::Level`.
- `ihash::c` (kërkon veçorinë `c`): eksporton simbole ABI të C-së që përputhen me header-in [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` dhe hyrjet përkatëse `*_seed`); mund të ndërtohet një bibliotekë statike duke ekzekutuar `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Flamujt e veçorive

- `std` (aktivizuar si parazgjedhje): aktivizon `HashMap` / `HashSet`, dërgimin e bashkësive të instruksioneve në kohë ekzekutimi, `std::io::Read` dhe farën e tabelës hash të rastësishme për çdo thread. Kur çaktivizohet, gjendet në mjedisin `#![no_std]`.
- `cpu`: Aktivizon implementimin e AES me software të pastër + mbështetjeje të SIMD nga `ihash::cpu`.
- `c`: Eksporton simbolet e stabiluara C ABI nga `ihash::c`.

## Dalje e zgjeruar dhe shifër rrjedhëse e adresueshme

### Konsistenca e prefiksit dhe pozicionimi i rastësishëm

Hash-et tradicionale kthejnë vetëm numra të plotë me gjatësi fikse; kur nevojiten më shumë bajtë pseudo-rastësorë, shpesh duhet të rikalkulohet me salt. `ihash` e zgjeron daljen në një rrjedhë bajtesh me gjatësi arbitrare:

- Prefikset janë bit-për-bit të barabartë: `hash32`, `hash64`, `hash128`, `hash256` janë përkatësisht bit-për-bit të barabartë me 4, 8, 16, 32 bajtët e parë të daljes së `hash_xof` dhe `Stream`; përmbledhjet me gjerësi të ndryshme të së njëjtës hyrje mund të merren me një prerje të vetme, pa rillogaritje.
- Pozicionim në kohë konstante: `Stream::seek(pos)` llogarit drejtpërdrejt rrjedhën e çelësit ose dekriptimin XOR në vend për çdo offset bajtësh sipas numrit të bllokut, pa pasur nevojë të gjenerohen në rend bajtët paraardhës.

### Skenarë të përshtatshëm

- Derivimi i shumë grupeve parametrash nga një përmbledhje e vetme: llogaritni një herë `hash256` ose lexoni `hash_xof`, dhe ndani disa grupe indeksesh të filtrit Bloom, tabela peshash ose vektorë inicializimi.
- Konfuzion rrjedhës i copëzuar dhe lexime konkurente: shumë thread-e mbajnë të njëjtin nyje rrënjë 256-bitësh, bëjnë `seek` në offset-et përkatëse dhe ekzekutojnë paralelisht `xor_keystream`.
- Testim stresi deterministik dhe gjenerim korpusi: gjeneroni në mënyrë rrjedhëse përmes `Stream` ngarkesa pseudo-rastësore të riprodhueshme në nivel GB, duke shmangur paracaktimin e një blloku të plotë memorieje.

`Stream` është menduar për skenarë konfuzioni rrjedhës jo-kriptografik me shpejtësi të lartë; kur kërkohet konfidencialitet kriptografik dhe garanci kundër sulmeve, duhet zgjedhur suitë standarde kriptografike.

## Krahasim përzgjedhjeje

Përveç xhiros, zgjedhja kërkon vlerësimin e gjerësisë së daljes në bit, konsistencës ndërmjet platformave dhe madhësisë së strukturës.

### Gjerësia e daljes në bit dhe zgjerimi rrjedhës

| Algoritëm | Gjerësia e daljeve (bit) | Dalje e zgjeruar | Qasje e rastësishme në rrjedhjen e daljeve |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256      | Mbështet         | Mbështet                                   |
| gxhash    | 32 / 64 / 128            | S'mbështet       | S'mbështet                                 |
| lanehash  | 64 / 128                 | S'mbështet       | S'mbështet                                 |
| xxh3      | 64 / 128                 | S'mbështet       | S'mbështet                                 |
| foldhash  | 64                       | S'mbështet       | S'mbështet                                 |
| ahash     | 64                       | S'mbështet       | S'mbështet                                 |
| fxhash    | 32 / 64                  | S'mbështet       | S'mbështet                                 |

32 / 64 bitët përshtaten për tabela hash në memorie dhe modulim copëzimi; për adresim të përmbajtjes së ruajtur, deduplikim të blloqeve të përmbajtjes ose cache objektesh në nivel miliardi, rekomandohet të zgjidhni 128 / 256 bit.

`ihash` shkurton raundet e gjysmës së lartë përmes gjenerikëve konstantë në kohë përpilimi; thirrjet për përmbledhje të shkurtra nuk kanë kosto shtesë raundesh.

### Konsistenca ndër-platformë dhe mjedisi i ekzekutimit

| Algoritëm | Konsistent ndërpër platforma                              | Pa rezervë hardware AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / Zbatim software / Skalor                       | Mbështet                | Mbështet     |
| gxhash    | Konsistent ndërpër hardware të të njëjtës version kryesor | Dështon kompilimi       | Mbështet     |
| lanehash  | Konsistent ndërpër platforma                              | Mbështet                | Mbështet     |
| xxh3      | Konsistent ndërpër platforma                              | Mbështet                | Mbështet     |
| foldhash  | S'garantohet                                              | Mbështet                | Mbështet     |
| ahash     | S'garantohet                                              | Mbështet                | Mbështet     |
| fxhash    | S'garantohet                                              | Mbështet                | Mbështet     |

`foldhash`, `ahash` dhe `fxhash` janë menduar për tabela hash në memorie brenda një procesi të vetëm dhe nuk garantojnë përmbledhje të barabarta ndër arkitektura; verifikimi i indeksit të ruajtur dhe copëzimi i cache-it ndër-pajisje kërkojnë konsistencë bit-për-bit ndër-platformë.

### Madhësia e gjendjes dhe kostoja e tabelës hash

Më poshtë janë madhësitë e strukturave të hashuesve rrjedhje dhe të gjendjes së farës së tabelës për objektiva 64-bit (nësi: byte; `ahash` me fallback soft gjendja rrjedhjeje = 32 byte, me AES hardueri `x86_64` = 48 byte; `xxh3` me farë/çelës të personalizuar ndërtuesi dhe gjendja rrjedhjeje ngjitin në 216 dhe 576 byte përkatësisht):

| Algoritëm | Gjendje rrjedhëse | Gjendja e farës së tabelës |
| -------- | -------: | ---------: |
| ihash     |                 8 |                          8 |
| gxhash    |                16 |                         16 |
| lanehash  |                48 |                         24 |
| xxh3      |               384 |                          0 |
| foldhash  |                48 |                          8 |
| ahash     |                32 |                         32 |
| fxhash    |                 8 |                          0 |
| std       |                72 |                         16 |

`IBuildHasher` dhe `IHasher` zënë vetëm 8 bajtë; kur mirëmbahen shumë tabela të vogla, shpenzimi i memories për metadata është më i ulët, dhe rruga e nxehtë mund të mbahet drejtpërdrejt në një regjistër të vetëm 64-bitësh të qëllimit të përgjithshëm.

${ ./bench/quality.md }

## Parimi i dizanit

`ihash` kombinon difuzionin e funksionit të raundit AES me një instruksion të [gxhash](https://docs.rs/gxhash), shiritat paralelë të shumëfishtë të [lanehash](https://crates.io/crates/lanehash), dhe palosjen e gjendjes në një regjistër të [foldhash](https://docs.rs/foldhash), duke garantuar që çdo 16 bajtë hyrje përjeton të paktën një transformim të gjendjes AES.

Në kohë përpilimi, nga fara kryesore fikse përmes `SplitMix64` gjenerohen të gjitha konstantet e raundeve dhe 16 çelësat fillestarë, dhe paketohen në tabelën e konstantave vetëm-lexim `TBL` të rreshtuar në 64 bajtë; për rrugën e shpejtë pa farë, `TBL` para-zgjeron `sv0 = F(fin_li[6])` dhe çelësin e para-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, duke shmangur zgjerimin e farës në çdo thirrje.

Më poshtë, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` përfaqëson raundin e plotë AES pa çelës, `FL(x) = ShiftRows(SubBytes(x))` përfaqëson raundin e fundit AES pa përzierjen e kolonave, `+` përfaqëson mbledhjen vektoriale me mbështjellje të dy kanaleve 64-bitësh `u64x2::wrapping_add`, dhe çelësi i gjatësisë i transmetuar në katër kolona shënohet `lk = [len32; 4]` (kur `> 2048 B`, 32 bitët e lartë palosen në `(len as u32) ^ ((len >> 32) as u32)`).

### Përthithja e shkallëzuar

| Kategori gjatësie | Numri i shtigjeve paralele | Struktura e thithjes dhe përzierjes                                                                                                                                                                                                                                                                                                                         |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`        |                          1 | Ngarkim blloku i plotë `16 B`, `8..=15 B` dysh 8B krye-fund, `4..=7 B` dysh 4B krye-fund, `1..=3 B` mostrim `[0, len >> 1, len - 1]`, `0 B` merr vektorin zero; me farë, derzohet fillimisht `sv = F([seed, seed] ^ c)`, llogaritet `u = F(F(b ^ sv) ^ lk)`, pastaj dalje me përparim `lo = F(u) + u`                                                       |
| `17..=32 B`       |                          2 | Dy shtigje paralele thithin krye-fund 16B për të marrë `a = F(b0 ^ k0)` dhe `c = F(b1 ^ k1)`, shtigja 0 përzier fillimisht me `lk` përmes një rruaje `F` pastaj bashkohet me shtigjen 1: `u = F(F(a ^ lk) ^ c)`, dalje me përparim `lo = F(u) + u`                                                                                                          |
| `33..=64 B`       |                          4 | Katër shtigje paralele thithin nga 32B krye-fund secila (`[ptr, ptr+16, end-32, end-16]`) për të marrë `l_i = F(b_i ^ key_i)`, hyjnë në finalizues i asimetrik me 4 shtigje                                                                                                                                                                                 |
| `65..=128 B`      |                          4 | Rruga e parë katër-shtigjesh thith 64B të para `head[0..4]`, rruga e dytë shtigja `i` me slot simetrik `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) si input thith një rrugë `F`, eliminim me zero rruaj shtesë AES i diferencave të çelësve të rrallë dhe byteve të mbivendosur                                                                         |
| `129..=512 B`     |                          4 | `129..=192 B` ecën me 3 shirita rrugë të shpejtë; të tjerat thithin me shirita 64B në zëzë me rend pozitiv dhe këmbyese gjysmë-gjerë `i ^ 2`, përpunim fundi `end - 128` dhe `end - 64` pastaj bashkim                                                                                                                                                      |
| `513..=2048 B`    |                          8 | Me hap 128B, thitim gjysmë-grupesh me 64B në zëzë, fundi në `end - 128` bën këmbyese 32B `i ^ 2`, me `p_i = F(A_i) ^ A_{i+4}` (`A_i` gjendja e thithur çdo shtigje) bashkim në 4 shtigje                                                                                                                                                                    |
| `> 2048 B`        |                         16 | Me shirita 256B thitim i zëzë ndërgropor (këmbyese gjysmë-grupesh `lo`/`hi`) dhe me rend pozitiv me lexim gjithmonë në rend rritës adresash; `x86` / `x86_64` në `> 32 KiB` paraprakisht 768..1152 B për kashin L1; fundi `end - 256` këmbyese grupesh thitim pastaj dy-shkallëzim (`m_i = F(A_i) ^ A_{i+8}`, pastaj `p_i = F(m_i) ^ m_{i+4}`) në 4 shtigje |

### Finalizimi asimetrik dhe derivimi i biteve të lartë

Gjendja me 4 rrugë `[l0, l1, l2, l3]` hyn në finalizuesin asimetrik për të eliminuar eliminimin linear të kolonave izomorfe dhe diskriminuesit e cungimit:

1. Kanali 0 ekzekuton raundin e fundit pa përzierje kolonash dhe XOR-ohet me kanalin 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` një instruksion `aese` shmang `aesmc`, `x86` një instruksion `aesenclast`).
2. Kanali 1 pas një raundi `F` bën mbledhje vektoriale 64-bitëshe me kanalin 3 dhe pastaj ndërthur bajt-për-bajt gjysmët e larta dhe të ulëta: `q1 = zip_u8(F(l1) + l3)`, duke shpërndarë rreshtimin e kolonave dhe anulimin XOR.
3. Bashkon dy degët dhe përmes ushqimit përpara aritmetik Davies-Meyer nxjerr 128 bitët e ulët: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Gjysma e lartë 256-bitëshe `hi` aktivizohet sipas nevojës përmes gjenerikut konstant të kohës së përpilimit `const HI: bool` (`hash32` / `hash64` / `hash128` shkurtohen pa kosto në kohë përpilimi), dhe derivohet nga `lo`, gjendja e përzier `mix` (finalizimi me 4 rrugë merr `q1`, `0..=16 B` merr `sv`, `17..=32 B` merr daljen e rrugës 1 `c`), çelësi i gjatësisë `lk` dhe konstantja e finalizimit përmes 3 raundeve AES në seri: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Dalja e zgjeruar dhe shifra rrjedhëse

`hash_xof` dhe `Stream` përdorin 32 bajtët e daljes së `hash256` si nyjen rrënjë `root`:

- Offseti `0..32` kopjohet drejtpërdrejt ose XOR-ohet me pjesën përkatëse të `root`, duke garantuar konsistencë bit-për-bit me prefiksin e `hash32` / `hash64` / `hash128` / `hash256`.
- Nga bajti 32, ekzekutohen 3 rrufe AES-CTR të thjeshtuara në blloqe prej 16 bajtesh: numri i bllokut `blk = (pos - 32) / 16` ndërtohet si numërues `(blk, blk.wrapping_mul(M_CTR))`, nga `root` dhe konstanta e rrjedhës derivojnë 3 grupe kyçesh rrufe `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, pas 2 rrufe `F` dhe 1 rrufe `FL` XOR-i final me `rk0` prodhon daljen.
- Rruga e hardware-it llogarit paralelisht: 8 drejta 128 bite (NEON në `aarch64` / AES-NI në `x86_64`), 4 drejta 128 bite (32 bite `x86`) ose 4 drejta vektorësh të gjerë (`VAES256` 8 blloqe për cikël, `VAES512` 16 blloqe për cikël), me mbështetje të drejtpërdrejtë për çdo kalim offset.

### Përshtatja harduerike dhe rezerva softuerike

- Bashkimi AES me dy semantika: në kohë përpilimi `AesMode` dallon `PreXor` (`aarch64` makro-fuzion native `aese + aesmc` dhe T-table skalare) nga `PostXor` (`x86` / `x86_64` rendi i fuzionit XOR native `aesenc` / `aesenclast`), cikli i nxehtë nuk fut instruksione shtesë XOR.
- Inline statik dhe dërgim në kohë ekzekutimi: nën `std` dërgohet sipas nevojës te `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` ose T-table skalare; kur `x86` / `x86_64` aktivizojnë në kohë përpilimi `+aes,+sse2`, `0..=128 B` bëhet direkt inline, ndërsa `> 128 B` përsëri përmirësohet automatikisht në backend më të gjerë sipas zbulimit në kohë ekzekutimi.
- Vektorë softuerikë të pastër ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): për `<= 128 B` përdoret T-table skolare me 4×1 KiB, e rreshtuar në 64 bajte ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); për `129..=2048 B` përdoret ndarje në blloqe me shirita 4/8-rrugësh; për `> 2048 B`, çdo grup prej 32 shiritash dyfishe përparon në vend duke rrotulluar 16 rrugë gjendjeje nga 4 grupe 64B për të eliminuar mbipopullimin e regjistrave; për dalje rrjedhëse `>= 64 B` përdoren 4 blloqe paralele me 3 rrethe SIMD CTR; shpërndarja bëhet pa kushte platforme bazuar në [fearless_simd](https://docs.rs/fearless_simd): backend-i i tabelimit me bajte të gjera (NEON `TBL4`, AVX-512, WASM) përdor S-box me tabelë të plotë; AVX2 / SSE4.2 përdorin tabelim piramidal në fushën e përbërë `GF((2^4)^2)`; kur nuk ka përzgjidhje bajtesh në harduer, kthehet automatikisht te T-table skolare, me rezultate të barabarta bit për bit.

### Gjendja e tabelës hash dhe izolimi i farës

`IHasher` e kompreson gjendjen rrjedhëse në një `u64` të vetëm 8-bajtësh: shkrimet e numrave të plotë me gjatësi fikse dhe slice-eve `0..=64 B` ndjekin rrugën e shpejtë të shumëzimit të palosur 64×64->128 bitësh, ndërsa shkrimet e slice-eve `> 64 B` kthehen në rrugën kryesore AES 64-bitëshe (dalja 128-bitëshe `finish_u128` kryen edhe një shumëzim të palosur mbi gjendjen për të gjeneruar 64 bitët e lartë).

Kur `std` është aktivizuar, `IBuildHasher::default()` merr nga sloti i semencës i inicializuar me `RandomState` lokal për thread-in, ekzekuton hapin me raportin e artë pa kyçje dhe me shkurrim derivon semencë të pavarura për secilën tabelë; duke ruajtur vëllimin e gjendjes prej 8 bajtesh, kundërshton përmbytjet e hasheve ndërmjet çelësave/tabelave (testi krahasues: [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
