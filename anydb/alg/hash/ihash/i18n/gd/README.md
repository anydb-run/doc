# ihash

Leabharlann hash neo-chrioptografach thar-àrd-ùrlair stèidhichte air foincsean cuairt AES, a' toirt taic do thoradh leudaichte agus do shreath-chrioptair a ghabhas seòladh.

Ann an deuchainnean practaigeach air 6 hostaichean `x86_64` agus `aarch64`, tha tro-chur sliseagan làn-fhaid a’ tighinn sa chiad àite am measg 16 algairim a chaidh a dheuchainn, agus tha `HashMap` sa chiad àite am measg nan algairim a chaidh tro sgrùdadh càileachd, agus thàinig 32 / 64 / 128 / 256-bit uile tro 20 seata de dheuchainnean càileachd staitistigeach [smhasher3](https://crates.io/crates/smhasher3) le neoni fàiligeadh (airson cleachdadh neo-chrioptach, chan eil e a’ toirt barantas seasaimh an aghaidh bualaidh crioptaich).

Bidh hasadh coitcheann neo-chrioptach gu tric a' cur aghaidh air dà sheòrsa de cho-rèiteachaidhean innleadaireachd：

- Togail a bhios a' lorg luaths clàr-hash a-mhàin, gun dearbhadh gu bheil toraidhean co-ionann eadar cruth-structaran.
- Togail airson seata-instructeag cruaidh a-mhàin, nach eil comasach air dearbh ann an WebAssembly no àrainneachd gun leudachadh AES.

Tha `ihash` a' tabhann geàrr-chunntasan co-chòrdail le ro-leasachan 32 / 64 / 128 / 256 bit, sruth iuchair sruthach de dh'fhaid sam bith, agus staid clàr-hasaidh 8 byte。

Tha an toradh co-ionann bhìot gu bhìot eadar `x86_64`, `x86`, `aarch64`, an taic-chùl T-table scalar a th' air a bhruadh a-steach ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) agus am vectar bathar-bog CPU glan ([fearless_simd](https://docs.rs/fearless_simd)); tha e a' toirt taic do `#![no_std]` agus do às-mhalairt C ABI.

${ ./bench/overview.md }

## Cleachdadh

Faicear an còd-eisimpleir slàn ann an [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); 's e an t-òrdugh ruith:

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

  // API bunaiteach gun sìol (cinnteach & bit-cheart thar x86_64, aarch64, agus CPU fìor-ghlan).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Tha API euchar soilleir fo `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Cipher srutha so-aimsichte (iuchair bhunaiteach gun sìol no sruth-iuchrach le sìol).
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

### Stèidheachadh coimpiusa

Tha e air a mholadh feartan AES teicneòilach is SIMD bunaiteach a chur air sa `.cargo/config.toml` anns an t-seòrsa freumh a' phròiseact no an oibrios:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Carson a dh'fheumas seo a bhith air a chomasachadh?

- Rionnag mar bhun-ghnàth dìreach a’ co-dhèanamh a rèir na h-ìre as ìsle de stiùiridhean coitcheann; nuair nach eil `+aes` air a chur air, feumar AES cridheachaidh a chur seachad tro chlàr poitearan gnìomh aig àm ruith, agus chan urrainn don cho-dhèanamadair a chur a-steach gu cearcall rannsachaidh `HashMap` no do na puingean gairm airson iuchraichean goirid `<= 128 B`.
- Nuair a thèid a chomasachadh, faodar `0..=128 B` a chur a-steach gu dìreach thar gach crate mar stiùiridhean AES tùsail; nuair a tha `std` air a chomasachadh, nì `x86_64` airson `> 128 B` àrdachadh fèin-ghluasadach aig àm ruith gu `AVX + AES`, `AVX2 + VAES` no `AVX-512F + VAES`.
- Farsamachd teicnigeach: Tha AES teicnigeach tùsail aig `x86_64` bho Intel Westmere (2010), AMD Bulldozer (2011) is an dèidh sin, is aig pròiseasairean `aarch64` prìomh-shruth seirbheiseadairean, deasg is mobil.
- Àrainneachd gun AES cruaidh: ma thèid `rustflags` a dhìon, nì e an cùl-taic T-table scalar a-staigh gu fèin-ghluasadach; chan fheum `RISC-V` no `WebAssembly` suimheadh a bharr; ma tha luathachadh vector bog CPU fìor-ghlan a dhìth, faodaidh tu an feart `cpu` a chomasachadh agus `ihash::cpu` a ghairim.

## Eadar-aghaidh

### Eadar-aghaidh às-mhàth gun shìol

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, a' cur an gnìomh `std::io::Read` nuair a tha `std` air a chur an gnìomh
- `IHasher`: `new()`, `finish_u128()`, a' cur an gnìomh `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (fo `std` tha sìol nasg aon-ghinneach airson gach snàithlean; fo `no_std` tha sìol cùl `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (nuair a tha `std` air a chur an comas, tha iad stèidhichte air `hashbrown` agus a' toirt taic do `new()` agus `with_capacity(cap)`)

### Modal le sìol follaiseach

Nuair a thèid sìol `u64` seasmhach a phasadh, gairm an fhuincsean co-fhreagarrach fo `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (air a tharraing bho `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (feumar `std` airson an dà dheireannach)

### Cùl-taic bathar-bog fìor agus eadar-aghaidh C

- `ihash::cpu` (feart `cpu` a dhìth): a' dearbhadh gach fuincsean sa mheadhan freumh, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (feart `std` a dhìth, a' roinn `HashMapExt` / `HashSetExt` sa mheadhan freumh) agus fo-mheadhan `cpu::seed`, agus a' toirt a-steach `*_with_level`, `with_level` agus `from_root_with_level` airson `fearless_simd::Level` sònraichte do fhuincseanan saor, `Stream`, `IHasher`, `IBuildHasher` agus togail chruinneachaidh le sìol.
- `ihash::c` (feumar an feart `c`): tha e a' toirt a-mach shoidhnichean C ABI a tha co-ionann ris na shoidhnichean san fhaidhle-cinn [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` agus na h-ionadan-àire `*_seed` co-fhreagarrach); faodar leabhar statigeach a thogail le `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Bratagan feart

- `std` (air a chomasachadh gu bhith air): a' cur an gnìomh `HashMap` / `HashSet`, sgaoileadh seata-dhùileag aig àm ruith, `std::io::Read` agus sìol hash-taibhle nasg airson gach snàithlean. Nuair a tha e dheth, tha e ann an àrainneachd `#![no_std]`.
- `cpu`: a' cur an comas impléideadh leth-thaic AES + SIMD bathar-bhog glan `ihash::cpu`.
- `c`: a' toirt a-mach na samhlaidhean ABI C seasmhach `ihash::c`.

## Toradh leudaichte agus sruth so-aimsichte

### Co-ionann ro-mhàirg agus suidheachadh nasg

Chan eil hash traidiseanta a' toirt air ais ach slàn-àireamhan de fhaid seasmhach; nuair a bharraidh bhiotaig nasg nas motha, tha e gu tric a' gabhail salt a-rithist. Tha `ihash` a' leudachadh an toraidh gu sruth bhiotaig de fhaid sam bith:

- Co-ionann ro-mhàirg bitwise: tha `hash32`, `hash64`, `hash128`, `hash256` co-ionann bitwise ri na 4, 8, 16, 32 bhiotaig toiseach a tha `hash_xof` agus `Stream` a' toirt a-mach fa leth; faodar suimean ioma-fhad don aon chur-a-steach a ghearradh aon uair gun a bhith a' cur an àireamh a-rithist.
- Suidheachadh tìde seasmhach: nì `Stream::seek(pos)` àireamhachadh sreath-uchd sam bith aig eadar-dhealachd bhiotaig sam bith no crioptachadh xor àite-fhreagarrach tro àireamh bloic, gun eileamaidean roimhe a ghineadh gu siostamach.

### Cùisean-fiosrachaidh

- Suim aonainn a' toirt gu buil chòmhlan de pharamaidean: aon àireamhachadh `hash256` no leughadh `hash_xof`, a' gearradh a-mach còmhlan dheuchainnean Bloom, clàran cuideam no vectaran tòiseachaidh.
- Bloigeadh sreathach is leughadh co-chudromach: tha ioma-snàithlean a' cumail an aon nòd freumh 256 bit a' `seek` gu eadar-dhealachd gach fear agus a' cur `xor_keystream` an gnìomh gu co-chudromach.
- Deuchainn brùthaidh dheimhinneach agus ginealach corpora: a' gineadh càrtdaig phseuda-nasg de mheud GB tro `Stream` gu sreathach, gan sgàireadh fo ghnìomh còmhlan-cuimhne.

Tha `Stream` airson cùisean fìor-ghhluasadach neo-chrioptografach; nuair a dh'fheumar fiùghaireachd crioptografach agus dìon an aghaidh ionnsaigh, bu chòir seata crioptografach stannardach a thaghadh.

## Coimeas taghaidh

A bharrachd air tréchur, feumar measadh a dhèanamh air leud bit an toraidh, co-chòrdalachd eadar-àrd-ùrlair, agus meud an structair。

### Leud bit an toraidh agus leudachadh sruthach

| Algairm  | Leud bit a-mhach    | A-mhach leudach | Suicheamaidhean air thuaiream sa shruth a-mhach |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Le taic         | Le taic                                         |
| gxhash   | 32 / 64 / 128       | Gun taic        | Gun taic                                        |
| lanehash | 64 / 128            | Gun taic        | Gun taic                                        |
| xxh3     | 64 / 128            | Gun taic        | Gun taic                                        |
| foldhash | 64                  | Gun taic        | Gun taic                                        |
| ahash    | 64                  | Gun taic        | Gun taic                                        |
| fxhash   | 32 / 64             | Gun taic        | Gun taic                                        |

Tha 32 / 64 bit freagarrach airson hash-taibhleanan cuimhne agus modular le bloigeadh; airson seòladh susbaint a tha a' cumail, toirt a-mach dhà-ùine susbaint no còmhlan-ghiùlan ìre-mhillionan, tha e nas fheàrr 128 / 256 bit a thaghadh.

Tha `ihash` a' gearradh cuairtean àrd-leth tro ghinealach cunbhalach aig àm co-chur; tha gairmean suimean goirid gun chosgais cuairt a bharrachd.

### Co-chòrdalachd thar-àrd-ùrlair agus àrainneachd ruith

| Algairm  | Co-chòrdte thar phlatafoirmean                        | Gun beachd AES cainnlich | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Cainnlich / Bog / Sgalar                              | Le taic                  | Le taic      |
| gxhash   | Co-chòrdte eadar cairtalan aig an aon phrìomh-thursan | Theil a' chom-pìl        | Le taic      |
| lanehash | Co-chòrdte thar phlatafoirmean                        | Le taic                  | Le taic      |
| xxh3     | Co-chòrdte thar phlatafoirmean                        | Le taic                  | Le taic      |
| foldhash | Nach eil air a dhearbhadh                             | Le taic                  | Le taic      |
| ahash    | Nach eil air a dhearbhadh                             | Le taic                  | Le taic      |
| fxhash   | Nach eil air a dhearbhadh                             | Le taic                  | Le taic      |

Tha `foldhash`, `ahash` agus `fxhash` airson hash-taibhleanan cuimhne aon-phròiseis, chan eil iad a' gealltainn co-ionannachd suim thar-structar; feumaidh sealladh clàran-puimseach agus bloigeadh còmhlan-ghiùlan eadar-inntridhe co-ionannachd bitwise thar-àrd-ùrlar.

### Meud na staid agus cosgais a' chlàir hash

Seo meudan structaidean de haoisichean srùth is staid shìol clàir nan leabharlannan airson 64-bit (aonad: beata; staid srùth `ahash` fo fàileas bog: 32 beata, le AES teicnigeach `x86_64` air: 48 beata; le sgiol/iuchair fèin-ghnàthaichte airson `xxh3`, bidh an togalaiche is staid srùth a' dol suas gu 216 is 576 beata):

| Algairm  | Staid shruthach | Staid shìol a' chlàir |
| -------- | -------: | ---------: |
| ihash    |               8 |                     8 |
| gxhash   |              16 |                    16 |
| lanehash |              48 |                    24 |
| xxh3     |             384 |                     0 |
| foldhash |              48 |                     8 |
| ahash    |              32 |                    32 |
| fxhash   |               8 |                     0 |
| std      |              72 |                    16 |

Chan eil `IBuildHasher` is `IHasher` ach 8 bhiotaig gach fear; nuair a thathar a' cumail mòran taibhlean beaga, tha cuimhne meata-dàta nas ìsle, agus faodaidh slighe-teas staid a chumail ann an aon chlàr-àireamh 64-bit uile-choitcheann.

${ ./bench/quality.md }

## Prionnsapalan dealbhadh

Tha `ihash` a' còmhdach leudaireachd foincsean cuairt AES aon-stiùiridh bho [gxhash](https://docs.rs/gxhash), bandaichean co-chudromach ioma-slighe bho [lanehash](https://crates.io/crates/lanehash) agus lùbadh staid aon-chlàr-àireim bho [foldhash](https://docs.rs/foldhash), gus dèanamh cinneadh gu bheil gach 16 bhiotaig a-steach a' dol tro chrith staid AES aon uair co-dhiù.

Aig àm co-chur, a' toirt a-mach gach cunbhalach cuairt is 16 iuchr tùsail bho shìol phrìomh seasmhach tro `SplitMix64` agus a' pacaich ann an clàr cunbhalach a-mhàin-luadh 64-bhiotaig-cothromach `TBL`; airson slighe luath gun shìol, tha `TBL` a' sgaoileadh `sv0 = F(fin_li[6])` agus iuchr xor roimhe `lane_sv0_li[i] = lane_li[i] ^ sv0` roimhe, a' seachnadh sgaoileadh sìol aig gach gairm.

Ann an leabhar a leanas, tha `F(x) = MixColumns(ShiftRows(SubBytes(x)))` a' ciallachadh cuairt AES gu lèir gun iuchr, `FL(x) = ShiftRows(SubBytes(x))` a' ciallachadh cuairt dheireannach AES gun mheasgachadh colbh, tha `+` a' ciallachadh cur-rèimh vector fàilligeadh airson dà shlighe 64-bit `u64x2::wrapping_add`, agus tha iuchr fhad colbh-broadachaidh a' ciallachadh `lk = [len32; 4]` (aig `> 2048 B` thèid 32 bit àrd a lùbadh gu `(len as u32) ^ ((len >> 32) as u32)`)。

### Lùbadh leud

| Gearradh fad   | Àireamh slighean co-roinneil | Structar ionnsachaidh is measachaidh                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                            1 | `16 B` luchdadh bloc slàn, `8..=15 B` 8B dà-fhillte tùs is deireadh, `4..=7 B` 4B dà-fhillte tùs is deireadh, `1..=3 B` sampal `[0, len >> 1, len - 1]`, `0 B` ghabhail vectar niallach; le sìol, sgaoil an toiseach `sv = F([seed, seed] ^ c)`, obraich `u = F(F(b ^ sv) ^ lk)`, an uair sin a-mhach tro fhoirigh `lo = F(u) + u`                                                                                          |
| `17..=32 B`    |                            2 | Ionnsachadh dà-shlighe co-roinneil 16B tùs is deireadh, faigh `a = F(b0 ^ k0)` is `c = F(b1 ^ k1)`, slighe 0 a' measgach `lk` an toiseach tro aon chuibh `F` an uair sin co-chur le slighe 1: `u = F(F(a ^ lk) ^ c)`, a-mhach tro fhoirigh `lo = F(u) + u`                                                                                                                                                                  |
| `33..=64 B`    |                            4 | Ionnsachadh ceithir-slìthe co-roinneil 32B gach aon tùs is deireadh (`[ptr, ptr+16, end-32, end-16]`), faigh `l_i = F(b_i ^ key_i)`, a' dol a-steach do chrìochar 4-slìthe neo-cho-fhreagarrach                                                                                                                                                                                                                             |
| `65..=128 B`   |                            4 | Cuibh 1 a' gabhail 4 slighe de 64B an toiseach `head[0..4]`, cuibh 2 a' gabhail slighe `i` tro slot co-fhreagarrach `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) mar shreabhadh, aon chuibh `F`, gun chuibh AES a bharrachd gùirich euchar tana is cur às an aghaidh eadar-dhealachaidh bhiotachd dùblach                                                                                                                |
| `129..=512 B`  |                            4 | `129..=192 B` a' gabhail slighe luath 3 bannan; a' chuid eile le 64B bannan eadar-ama òrdugh cheart is slat leathann `i ^ 2`, deireadh a' làimhseachadh `end - 128` is `end - 64` an uair sin co-chur                                                                                                                                                                                                                       |
| `513..=2048 B` |                            8 | Le ceum 128B, ionnsachadh leath-bhuide 64B eadar-ama, deireadh aig `end - 128` a' dèanamh slat 32B `i ^ 2`, co-chur gu 4 slighe le `p_i = F(A_i) ^ A_{i+4}` (`A_i` mar staid gach slighe an dèidh ionnsachaidh)                                                                                                                                                                                                             |
| `> 2048 B`     |                           16 | Le 256B bannan eadar-ama thar bhuidhne (iomlaid leath-bhuide `lo`/`hi`) is ionnsachadh òrdugh cheart, a' leughadh a' chuid uile ann an òrdugh seòlaidhean a' fàs; `x86` / `x86_64` airson `> 32 KiB` a' ro-thaghadh 768..1152 B an toiseach airson cache L1; deireadh `end - 256` ionnsachadh atharrachadh buidhne an uair sin lùbadh dà-ùrlar (`m_i = F(A_i) ^ A_{i+8}`, an uair sin `p_i = F(m_i) ^ m_{i+4}`) gu 4 slighe |

### Crìochnachadh neo-shiméadrach is toirt gu buil àrd-leth

Bidh staid 4 slighe `[l0, l1, l2, l3]` a' dol a-steach do chrìochnachadh neo-shiméadrach gus loidhneachd colbh co-thaobhach is sgaradair gearraidh a chur an null:

1. Slighe 0 a' cur an gnìomh cuairt dheireannach gun mheasgachadh colbh agus a' xor le slighe 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` aon `aese` a' seachnadh `aesmc`, `x86` aon `aesenclast`).
2. Slighe 1 a' dol tro aon `F` an uairsin cur-rèimh vector 64-bit le slighe 3 agus eadar-mheasgachadh bhiotaig àrd-is ìosal-leth: `q1 = zip_u8(F(l1) + l3)`, a' sgapadh co-thaobhadh colbh agus cuairteachadh xor。
3. A' cur an aghaidh dà shlighe agus a' toirt a-mach 128 bit ìosal tro air-aghaidh aritmetigeach Davies-Meyer: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Àrd-leth 256 bit `hi` air a chomasachadh rèiteach tro ghinealach cunbhalach `const HI: bool` (aig `hash32` / `hash64` / `hash128` gearradh aig àm co-chur le neoni cosgais), air a thoirt gu buil bho `lo`, staid mheasgach `mix` (4-slighe crìochnach a' gabhail `q1`, `0..=16 B` a' gabhail `sv`, `17..=32 B` a' gabhail toradh slighe 1 `c`), iuchr fhad `lk` agus cunbhalachan crìochnach tro 3 cuairtean AES sreathach: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Toradh leudach is sreath-chrioptair

Tha `hash_xof` agus `Stream` a' gabhail 32 bhiotaig toraidh `hash256` mar nòd freumh `root`:

- Eadar-dhealachd `0..32` a' cur a-mach no a' xor le sliseag `root` co-fhreagarrach, gus dèanamh cinneadh gu bheil co-ionannachd ro-mhàirg bitwise ri `hash32` / `hash64` / `hash128` / `hash256`.
- A’ tòiseachadh aig byte 32, bidh e a’ ruith 3 cuairtean de AES-CTR simplichte ann am blocaichean 16-byte: tha an àireamh bloca `blk = (pos - 32) / 16` a’ togail cuntair `(blk, blk.wrapping_mul(M_CTR))`, agus bho `root` agus seasmhach an t-srutha thèid 3 seata de dh’iuchraichean-cuair a thoirt a-mach `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; às dèidh 2 chuairt de `F` agus 1 chuairt de `FL`, thèid an toradh a chuir a-mach às dèidh XOR deireannach le `rk0`.
- Bidh an t-slighe bathar-cruaidh a’ dèanamh coimpiutaireachd gu co-shìnte ann an 8-shlighe 128-bit (`aarch64` NEON / `x86_64` AES-NI), 4-shlighe 128-bit (`x86` 32-bit) no 4-shlighe de vectaran farsaing (`VAES256` 8 bloca gach turas, `VAES512` 16 bloca gach turas), agus a’ toirt taic dhìreach do leum le offset sam bith.

### Cur a-mach cruaidh is cùl-taic bog

- AES dà-shèmantach: aig àm co-chur, a' roinn `AesMode` eadar `PreXor` (fùiseachd mheacra tùsail `aese + aesmc` `aarch64` agus T-table scalar) agus `PostXor` (fùiseachd mheacra tùsail `aesenc` / `aesenclast` `x86` / `x86_64`) eadar-dhealachd fùiseachd xor, gun stiùiridhean xor a bharrachd ann an lùb-theas.
- Cur-a-steach stèidheach is sgaoileadh aig àm ruith: fo `std`, a' sgaoileadh rèiteach gu `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` no T-table scalar; aig `x86` / `x86_64` nuair a tha `+aes,+sse2` air a chomasachadh aig àm co-chur, `0..=128 B` a' cur a-steach gu dìreach, `> 128 B` a' leantainn a' dleastanas fèin-ghluasadach gu cùl-taic nas leudaiche aig àm ruith.
- Vectar bathar-bog glan ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): airson `<= 128 B`, cleachdar T-table scalar 4×1 KiB le co-thaobhadh 64-bhìot ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); airson `129..=2048 B`, cleachdar bloighean stiallach 4 / 8-rathad; airson `> 2048 B`, thèid 4 bhuidheann de 64B de staid a chur ann an cuairt gu h-ionadail le 32 grùpa de dhà stiall gach turas, gus 16-rathad staid a bhrùghadh a-rèir gach turas gus sàrachadh clàr-a-steach a sheachnadh; airson toradh sruthach `>= 64 B`, cleachdar 4 bhloighean co-shìnte ann an 3 chuairt SIMD CTR; stèidhichte air [fearless_simd](https://docs.rs/fearless_simd), tha sgaoileadh co-dhùnaidh gun chumha àrd-ùrlair: bidh cùl-taice clàraich-bhìot farsaing (NEON `TBL4`, AVX-512, WASM) a' cleachdadh S-box làn-chlàir, AVX2 / SSE4.2 a' cleachdadh clàr-taice teirbhichte sa roinn cho-cheangailte `GF((2^4)^2)`, agus nuair nach eil atharrachadh bhìot cruaig-eagaireach ann, thèid tilleadh gu T-table scalar gu fèin-obrachail, le toraidhean co-ionann bhìot gu bhìot.

### Staid hash-taibhle is eagrachadh sìol

Tha `IHasher` a' còmhdach staid sreathach gu aon `u64` 8 bhiotaig: sgrìobhadh slàn-àireamh fhad seasmhach is slice `0..=64 B` a' gabhail slighe luath iomaireadh lùbadh 64×64->128 bit; sgrìobhadh slice `> 64 B` a' tilleadh gu prìomh shligh AES 64-bit (toradh 128-bit `finish_u128` a' dèanamh iomaireadh lùbadh a-rithist air a' mhodh a thoirt a-mach 64 bit àrd).

Nuair a tha `std` air a chur an comas, bidh `IBuildHasher::default()` a' ruith ceum reul-chumhachd gun ghlas bho shlocan-sèididh air an toiseachadh le `RandomState` ionadail do-ghleus, agus a' cruthachadh sèididhean neo-eisimeileach airson gach clàr; fhad 's a chumas e meud staid 8 bhìot, bidh e a' cur an aghaidh tuiltean hasa thar ioma-chnatan agus ioma-chlàran (faicear deuchainn-chomparaidh ann an [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
