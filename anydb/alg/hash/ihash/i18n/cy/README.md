# ihash

Llyfrgell hash anghryptograffig draws-blatfform yn seiliedig ar swyddogaethau rownd AES, yn cefnogi allbwn estynedig a seiffr ffrwd gyfeiriadwy.

Yn y profion ar gywir ar 6 hoest `x86_64` a `aarch64`, roedd triniaeth toriad llawn yn gyntaf rhwng 16 algorithm a brawfodd, roedd `HashMap` yn gyntaf rhwng yr algoritmau a aeth trwy brofion ansawdd, ac roedd 32 / 64 / 128 / 256 bit wedi gorffwys [smhasher3](https://crates.io/crates/smhasher3) 20 set prawf ansawdd ystadegol â dim methiant (dim defnydd cryfrograffegol, dim gwarranty gwrth-dar-erbyn cryfrograffegol).

Mae hashiau cyffredinol an-gryptograffig yn aml yn wynebu dau fath o gyfaddawdau peirianneg:

- Gweithredu sy'n dychmygu cyflymiad tabl hash yn unig, heb ofyn am unffurfdeb canlyniadau rhwng-architectwr.
- Gweithredu a nodir ar gyfer setiau gorchymyn gweadwaith yn unig, sydd amhos cyflwyno mewn WebAssembly neu amgylchedd heb ehangiad AES.

Mae `ihash` yn darparu crynoadau blaenddodiad-cyson 32 / 64 / 128 / 256-bit, ffrwd allwedd ffrydiol o unrhyw hyd, a chyflwr tabl hash 8 beit.

Mae'r allbwn yn gyfartal bit am bit rhwng `x86_64`, `x86`, `aarch64`, y T-table sgalar mewnol fel cefn ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) a'r vector meddalwedd CPU pur ([fearless_simd](https://docs.rs/fearless_simd)), gan gefnogi `#![no_std]` ac allforio ABI C.

${ ./bench/overview.md }

## Defnydd

Gweler y cod enghraifft cyflawn yn [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), gorchymyn rhedeg:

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

### Ffurfweddiad cystudio

Argymhellir galluogi nodweddion AES caledwedd a SIMD sylfaenol yn `.cargo/config.toml` yn wraidd y prosiect neu'r gweithle:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Pam mae angen ei alluogi?

- Mae Rust yn cyfuno'n ddiofyn at y llinell sylfaen gyfarwyddiadau gyffredin isaf yn unig; heb `+aes` wedi'i alluogi, rhaid dosbarthu AES caledwedd trwy dabl pwyntydd swyddogaethau ar amser rhedeg, ac ni all y cyfuniad ei fewnosod yn null chwilio `HashMap` na phwyntiau galw allweddi byr `<= 128 B`.
- Ar ôl ei alluogi, gellir mewnosod `0..=128 B` yn uniongyrchol fel cyfarwyddiadau AES brodorol ar draws crate; gyda `std` wedi'i alluogi, mae `x86_64` ar gyfer `> 128 B` yn dal i uwchraddio'n awtomatig trwy ganfod ar amser rhedeg i `AVX + AES`, `AVX2 + VAES` neu `AVX-512F + VAES`.
- Nifer y caledwedd: Mae Intel Westmere (2010), AMD Bulldozer (2011) a `x86_64` wedyn, ynghyd â phroseswyr `aarch64` prif ffrwd ar gyfer gweinyddwyr a chyfrifiaduron bwrdd gwaith/cludiant, i gyd yn cynnwys AES caledwedd yn frodorol。
- Amgylchedd heb AES caledwedd: hepgorwch `rustflags` i ddefnyddio'n awtomatig y gefnogaeth wrth gefn T-table sgalar mewnol; nid oes angen ffurfweddu ychwanegol ar gyfer `RISC-V` a `WebAssembly`; os oes angen cyflymu fectorau meddalwedd CPU pur, gallwch alluogi'r nodwedd `cpu` a galw `ihash::cpu`.

## Rhyngwyneb

### Rhyngwyneb diofyn heb had

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, pan fo `std` wedi'i chychwyn mae'n rhoi `std::io::Read` ar gael
- `IHasher`: `new()`, `finish_u128()`, yn gweithredu `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (o dan `std`, had annibynnol ar hap fesul edefyn; o dan `no_std`, yn disgyn yn ôl i had `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (pan fo `std` wedi'i alluogi, darperir yn seiliedig ar `hashbrown`, gan gefnogi `new()` a `with_capacity(cap)`)

### Modiwl had penodol

Wrth basio had `u64` sefydlog, galwch y swyddogaeth gyfatebol o dan `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (aillddal o `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (mae'r dau ol yn angen `std`)

### Cefnogaeth meddalwedd pur a rhyngwyneb C

- `ihash::cpu` (mae angen nodwedd `cpu`): mae'n adlewyrchu holl swyddogaethau'r modiwl gwraidd, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (mae angen `std`; yn rhannu `HashMapExt` / `HashSetExt` y modiwl gwraidd) ac is-fodiwl `cpu::seed`, ac yn darparu mynedfeydd `*_with_level`, `with_level` a `from_root_with_level` ar gyfer swyddogaethau rhydd, `Stream`, `IHasher`, `IBuildHasher` a chynhyrchu casgliadau gyda had, gan bennu `fearless_simd::Level`.
- `ihash::c` (mae angen nodwedd `c`): yn allforio symbolau ABI C sy'n gyson â'r ffeil benpen [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` a'r mynedfeydd `*_seed` cyfatebol); gellir adeiladu llyfr statig trwy `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Toglo nodweddion

- `std` (wedi'i alluogi'n ddiofyn): yn galluogi `HashMap` / `HashSet`, dosbarthu set gyfarwyddiadau ar amser rhedeg, `std::io::Read`, a had tabl hash ar hap fesul edefyn. Ar ôl ei ddiffodd, byddwch yn amgylchedd `#![no_std]`.
- `cpu`: galluogi gweithrediad gefn AES + SIMD meddalwedd pur `ihash::cpu`.
- `c`: allfori symbolau ABI C sefydlog `ihash::c`.

## Allbwn estynedig a ffrydiau cyfeiriadwy

### Cysondeb rhagddodiad a lleoli ar hap

Mae hash traddodiadol yn dychwelyd cyfanrif o hyd sefydlog yn unig, ac yn aml mae angen ychwanegu halen ac ailgyfrifo pan fo angen mwy o feitiau ffug-hap. Mae `ihash` yn estyn yr allbwn yn ffrwd beitiau o unrhyw hyd:

- Mae'r rhagddodiad yn gyfartal fesul did: mae `hash32`, `hash64`, `hash128`, `hash256` yn gyfartal fesul did, yn y drefn honno, â'r 4, 8, 16, 32 beit cyntaf allbwn `hash_xof` a `Stream`; gellir torri crynodebau o ledoedd gwahanol ar gyfer yr un mewnbwn mewn un tro, heb ailgyfrifo.
- Lleoliad amser cyson: mae `Stream::seek(pos)` yn cyfrifo'r ffrwd allwedd ar gyfer unrhyw wrthbwyso beit, neu'n dadgryptio XOR yn y fan, yn uniongyrchol yn ôl rhif bloc, heb gynhyrchu'r beitiau blaenorol yn ddilyniannol.

### Senarios cymwys

- Deillio sawl set o baramedrau o un crynodeb: cyfrifwch `hash256` unwaith neu darllenwch `hash_xof`, ac yna torri allan sawl set o fynegai hidlydd Bloom, tabl pwysau neu fector cychwyn.
- Cymysgu ffrwd ar gyfer darnau a darllen cyfochrog: mae sawl edefyn yn dal yr un nod gwraidd 256-bit, yn `seek` i'w gwrthbwyso eu hunain, ac yn gweithredu `xor_keystream` yn gyfochrog.
- Prawf straen deterministaidd a chynhyrchu corpus: cynhyrchwch lwyth ffug-hap atgynhyrchadwy ar raddfa GB yn ffrwd trwy `Stream`, gan osgoi rhag-ddyrannu'r holl gof ar unwaith.

Mae `Stream` ar gyfer senarios cymysgu ffrwd anghryptograffig cyflym; pan fo angen cyfrinachedd cryptograffig a sicrwydd gwrth-ymosodiad, dylid defnyddio pecyn cryptograffig safonol.

## Cymhariaeth dewis

Wrth ddewis, yn ogystal â thrwgludedd, mae angen asesu lled didau allbwn, cysondeb traws-lwyfan a maint y strwythur.

### Lled did allbwn ac estyniad ffrydio

| Algorïthm | Lled bit allwn      | Allwn estynedig | Lleoliad ar hap o strif allwn |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Cefnogir        | Cefnogir                      |
| gxhash    | 32 / 64 / 128       | Dim cefnoga     | Dim cefnoga                   |
| lanehash  | 64 / 128            | Dim cefnoga     | Dim cefnoga                   |
| xxh3      | 64 / 128            | Dim cefnoga     | Dim cefnoga                   |
| foldhash  | 64                  | Dim cefnoga     | Dim cefnoga                   |
| ahash     | 64                  | Dim cefnoga     | Dim cefnoga                   |
| fxhash    | 32 / 64             | Dim cefnoga     | Dim cefnoga                   |

Mae 32 / 64 bit yn addas ar gyfer tablau hash mewn cof a modylu darnau; ar gyfer cyfeirio cynnwys parhaus, dad-ddyblygu blociau cynnwys, neu gache o filiynau o wrthrychau, argymhellir 128 / 256 bit.

Mae `ihash` yn torri rowndiau'r hanner uchaf allan trwy generig cyson amser cyfuno, felly nid oes cost rownd ychwanegol mewn galwadau crynodeb byr.

### Cysondeb traws-lwyfan a'r amgylchedd rhedeg

| Algorïthm | Cysonfurf ar draws platformau                | Dim ddigwyddiant AES cynefar | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Cynefar / Gweithgolyniad meddalwedd / Sgalâr | Cefnogir                     | Cefnogir     |
| gxhash    | Cysonfurf rhwng cynefar yr un fersiwn brif   | Methiant cyfansoddi          | Cefnogir     |
| lanehash  | Cysonfurf ar draws platformau                | Cefnogir                     | Cefnogir     |
| xxh3      | Cysonfurf ar draws platformau                | Cefnogir                     | Cefnogir     |
| foldhash  | Dim warant                                   | Cefnogir                     | Cefnogir     |
| ahash     | Dim warant                                   | Cefnogir                     | Cefnogir     |
| fxhash    | Dim warant                                   | Cefnogir                     | Cefnogir     |

Mae `foldhash`, `ahash` a `fxhash` ar gyfer tablau hash mewn cof un broses, ac nid ydynt yn gwarantu bod crynodebau yn gyfartal ar draws penseiri; mae dilysu mynegai parhaus a darnau cache traws-ddiwedd angen cysondeb fesul did ar draws platfformau.

### Maint cyflwr a chost tabl hash

Dyma faint strwythur hashiwr ffrydiol a chyflwr had tabl pob llyfrgell o dan darged 64 bit (uned: beit; o dan gefnlen feddal `ahash`, y cyflwr ffrydiol yw 32 beit, a phan fydd AES caledwedd `x86_64` wedi'i alluogi, 48 beit; gyda had/allwedd wedi'i addasu ar gyfer `xxh3`, mae'r adeiladydd a'r cyflwr ffrydiol yn codi i 216 a 576 beit yn eu tro)：

| Algorïthm | Cyflwr llinellu | Cyflwr hodd tabl |
| -------- | -------: | ---------: |
| ihash     |               8 |                8 |
| gxhash    |              16 |               16 |
| lanehash  |              48 |               24 |
| xxh3      |             384 |                0 |
| foldhash  |              48 |                8 |
| ahash     |              32 |               32 |
| fxhash    |               8 |                0 |
| std       |              72 |               16 |

Mae `IBuildHasher` a `IHasher` ill dau yn defnyddio 8 beit yn unig, sy'n golygu llai o ddefnydd cof metadata wrth gynnal nifer enfawr o dablau bach, a gellir cadw'r llwybr poeth yn uniongyrchol mewn un cofrestr gyffredinol 64-bit.

${ ./bench/quality.md }

## Egwyddorion dylunio

Mae `ihash` yn cyfuno trylediad swyddogaeth rownd AES un cyfarwyddyd [gxhash](https://docs.rs/gxhash), stribedi cyfochrog aml-lwybr [lanehash](https://crates.io/crates/lanehash), a phlygu cyflwr un gofrestr [foldhash](https://docs.rs/foldhash), gan sicrhau bod pob 16 beit o fewnbwn yn mynd trwy o leiaf un rownd o drawsnewidiad cyflwr AES.

Ar amser cyfuno, mae'r holl gysonion rownd a 16 allwedd gychwynnol yn cael eu cynhyrchu o brif had sefydlog trwy `SplitMix64` ac yn cael eu pecynnu mewn tabl cysonion darllen-yn-unig `TBL` wedi'i alinio i 64 beit; ar gyfer y llwybr cyflym heb had, mae `TBL` yn rhag-ehangu `sv0 = F(fin_li[6])` a'r allweddi rhag-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, gan osgoi ehangu had ar bob galwad.

Isod, mae `F(x) = MixColumns(ShiftRows(SubBytes(x)))` yn dynodi rownd AES gyflawn heb allwedd, mae `FL(x) = ShiftRows(SubBytes(x))` yn dynodi rownd olaf AES heb gymysgu colofnau, ac mae `+` yn dynodi adio fector dolen 64-bit dwy sianel `u64x2::wrapping_add`; dynodir allwedd hyd wedi'i darlledu i bedair colofn fel `lk = [len32; 4]` (pan fo `> 2048 B`, plygir y 32 bit uchaf yn `(len as u32) ^ ((len >> 32) as u32)`).

### Amsugno gradedig

| Graddfa hyd    | Nifer lôniau cyfoeth | Strwythur ymcymryd a chymysgu                                                                                                                                                                                                                                                                                                                                                         |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                    1 | `16 B` llwytho llach, `8..=15 B` ddwy 8B pen a chyffyrdd, `4..=7 B` ddwy 4B pen a chyffyrdd, `1..=3 B` samplu `[0, len >> 1, len - 1]`, `0 B` cymryd fector sero; gyda chhod, estyn yntaf `sv = F([seed, seed] ^ c)`, cyfrifo `u = F(F(b ^ sv) ^ lk)`, yna trwy allwn amlawn `lo = F(u) + u`                                                                                          |
| `17..=32 B`    |                    2 | Dau lôn cyfoeth yn ymcymryd pen a chyffyrdd 16B i gael `a = F(b0 ^ k0)` a `c = F(b1 ^ k1)`, mae lôn 0 yn cymysgu `lk` yntaf, ar ôl un cylch o `F` yn cyfuno â lôn 1: `u = F(F(a ^ lk) ^ c)`, allwn amlawn `lo = F(u) + u`                                                                                                                                                             |
| `33..=64 B`    |                    4 | Pedwar lôn cyfoeth yn ymcymryd pen a chyffyrdd 32B bob un (`[ptr, ptr+16, end-32, end-16]`) i gael `l_i = F(b_i ^ key_i)`, mynediad i ddiweddwr anghymesur 4 lôn                                                                                                                                                                                                                      |
| `65..=128 B`   |                    4 | Cyfnod cyntaf, pedwar lôn yn ymcymryd y 64B cyntaf `head[0..4]`, cyfnod nesaf mae lôn `i` yn defnyddio slot cymesur `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) fel mewnbwn i ymcymryd un cylch o `F`, dim cylchoedd AES ychwanegol i ganslo gwahaniaeth bythynau sgarth a gwrthrychau                                                                                            |
| `129..=512 B`  |                    4 | `129..=192 B` yn defnyddio llwybr cyflym 3 streif; y gweddill yn ymcymryd mewn streif 64B yn amgysuro dilyniant normal a newid slot hanner-lled `i ^ 2`, y terfyn yn prosesu `end - 128` a `end - 64` yna cyfuno                                                                                                                                                                      |
| `513..=2048 B` |                    8 | Ymcymryd mewn hanner-grŵiau 64B amgysuro gyda chynhad 128B, y terfyn ar `end - 128` yn gwneud newid slot 32B `i ^ 2`, cyfuno i 4 lôn drwy `p_i = F(A_i) ^ A_{i+4}` (`A_i` yw cyflwr ar ôl ymcymryd pob lôn)                                                                                                                                                                           |
| `> 2048 B`     |                   16 | Ymcymryd mewn streif 256B yn amgysuro croes-grŵ (hanner-grŵiau `lo`/`hi` yn gwneud newid) a dilyniant normal, bob amser yn darllen yn drefn gynyddol cyfeiriad; `x86` / `x86_64` yn llwytho'n blaenorol bwrff L1 768..1152 B o flaen ar `> 32 KiB`; y terfyn `end - 256` ar ôl ymcymryd croes-grŵ, plethru dwy lefel (`m_i = F(A_i) ^ A_{i+8}`, yna `p_i = F(m_i) ^ m_{i+4}`) i 4 lôn |

### Terfyniad anghymesur a deillio'r bitiau uchaf

Mae'r cyflwr 4 llwybr `[l0, l1, l2, l3]` yn mynd i derfynydd anghymesur i ddileu dileu llinol colofnau isomorffig a gwahaniaethyddion cwtogiad:

1. Mae sianel 0 yn cyflawni rownd olaf heb gymysgu colofnau ac yn XOR â sianel 2: `q0 = FL(l0 ^ lk) ^ l2` (ar `aarch64`, un cyfarwyddyd `aese` sy'n hepgor `aesmc`; ar `x86`, un `aesenclast`).
2. Ar ôl un rownd `F`, mae sianel 1 yn gwneud adio fector 64-bit â sianel 3 ac yna'n rhyngosod yr hanner uchaf a'r hanner isaf fesul beit: `q1 = zip_u8(F(l1) + l3)`, gan chwalu aliniad colofnau a chanslo XOR.
3. Uno'r ddwy gangen a bwydo ymlaen trwy Davies-Meyer rhifyddeg i allbynnu'r 128 bit isaf: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Mae hanner uchaf 256-bit `hi` yn cael ei alluogi yn ôl yr angen gan y generig cyson amser cyfuno `const HI: bool` (mae `hash32` / `hash64` / `hash128` yn cael eu torri allan heb gost ar amser cyfuno), ac yn cael ei ddeillio o `lo`, y cyflwr cymysg `mix` (ar gyfer terfyniad 4 llwybr cymerir `q1`; ar gyfer `0..=16 B` cymerir `sv`; ar gyfer `17..=32 B` cymerir allbwn llwybr 1 `c`), yr allwedd hyd `lk`, a'r cysonyn terfynu trwy 3 rownd AES mewn cyfres: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Allbwn estynedig a seiffr ffr

Mae `hash_xof` a `Stream` yn defnyddio'r 32 beit o allbwn `hash256` fel y nod gwraidd `root`:

- Ar gyfer y gwrthbwyso `0..32`, mae'r sleisen gyfatebol o `root` yn cael ei chopïo neu ei XOR yn uniongyrchol, gan sicrhau cysondeb rhagddodiad fesul did â `hash32` / `hash64` / `hash128` / `hash256`.
- O'r 32ail byte ymlaen, rhedir 3 cylch o AES-CTR syml mewn blociau 16 byte: rhif bloc `blk = (pos - 32) / 16` yn adeiladu'r cyfrifnydd `(blk, blk.wrapping_mul(M_CTR))`, gan ddeillio 3 set allwedd cylch o `root` a chysonion llif: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, ac ar ôl 2 gilch o `F` a 1 gilch o `FL`, gwrthdaro terfynol â `rk0` i allbwynddo.
- Mae'r llwybr gweithredyn yn cyfrifo'n gyfochraidd yn ôl 8 llwybr 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 llwybr 128 bit (`x86` 32 bit) neu 4 llwybr gwektor lled (`VAES256` 8 bloc yr un gwaith, `VAES512` 16 bloc yr un gwaith), gan gefnodi gipio i unrhyw leoliad uniongyrchol.

### Addasiad caledwedd a chefnogaeth wrth gefn meddalwedd

- Cyfuno AES deu-semantig: ar amser cyfuno, mae `AesMode` yn gwahaniaethu rhwng `PreXor` (macro-gyfuno brodorol `aese + aesmc` ar `aarch64` a T-table sgalar) a `PostXor` (trefn cyfuno XOR brodorol `aesenc` / `aesenclast` ar `x86` / `x86_64`), ac nid yw'r ddolen boeth yn cyflwyno cyfarwyddiadau XOR ychwanegol.
- Mewnosod statig a dosbarthu ar amser rhedeg: o dan `std`, mae'n dosbarthu yn ôl yr angen i `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` neu T-table sgalar; pan fydd `x86` / `x86_64` yn alluogi `+aes,+sse2` ar amser cyfuno, mae `0..=128 B` yn cael ei fewnosod yn uniongyrchol, ac mae `> 128 B` yn dal i uwchraddio'n awtomatig i gefn mwy llydan trwy ganfod ar amser rhedeg.
- Vector meddalwedd pur ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): ar gyfer `<= 128 B`, defnyddir T-table sgalar 4×1 KiB wedi'i alinio i 64 bait ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); ar gyfer `129..=2048 B`, blociau stribed 4/8 llwybr; ar gyfer `> 2048 B`, mae pob batch o 32 grŵp dwbl-stribed yn cylchdroi ac yn symud y 4 grŵp o ddarniannau staeth 64B yn lle, gan fuddsoddi 16 llwybr o staethau i ddileu gorlif cofrestri; ar gyfer allbwn llif `>= 64 B`, 4 bloc yn gyfochrog gyda 3 rownd o SIMD CTR; dosbarthu cyd-destunol heb amodau platfform yn seiliedig ar [fearless_simd](https://docs.rs/fearless_simd); ar gyfer cefnau chwilio tabl baitiau llydan (NEON `TBL4`, AVX-512, WASM), defnyddir S-box tabl llawn; ar gyfer AVX2 / SSE4.2, defnyddir chwilio tabl tŵr maes cyfansawdd `GF((2^4)^2)`; pan nad oes chwistrellu baitiau caledwedd, mae'n dychwelyd yn awtomatig i T-table sgalar, gyda chanlyniadau cyfartal bit am bit.

### Cyflwr tabl hash ac ynysu hadau

Mae `IHasher` yn cywasgu'r cyflwr ffrwd yn un `u64` 8 beit: mae ysgrifennu cyfanrifau hyd sefydlog a sleisiau `0..=64 B` yn defnyddio'r llwybr cyflym lluosi plygu 64×64->128 bit, mae ysgrifennu sleisiau `> 64 B` yn disgyn yn ôl i brif lwybr AES 64-bit (ar gyfer allbwn 128-bit, mae `finish_u128` yn gwneud un lluosi plygu arall ar y cyflwr i gynhyrchu'r 64 bit uchaf).

Pan fo `std` wedi'i alluogi, mae `IBuildHasher::default()` yn gweithredu cam ychwanegol cyfran aur heb glo o slotiau had a ysgogwyd gan `RandomState` lleol i ddannedd, gan wasgu a deillio hadau annibynnol ar gyfer pob tabl, gan gadw maint staeth o 8 bait ac yn yr un pryd yn gwrthsefyll llifogydd hadio trwy allweddi a thablau (gweler [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) ar gyfer profion gwrthryfel).

${ ./bench/detail.md }
