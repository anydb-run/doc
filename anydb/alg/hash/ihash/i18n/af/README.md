# ihash

'n Kruisplatform-niekriptografiese hashing-biblioteek gebaseer op die AES-rondefunksie, wat uitgesette uitvoer en adresbare stroomchiffrering ondersteun.

In praktiese toetse op 6 `x86_64`- en `aarch64`-gashere beklee die deursnee deurset van volledige lengte-snyings die eerste plek onder die 16 getoetsde algoritmes; onder die algoritmes wat die gehalte-toetse slaag, beklee `HashMap` die eerste plek, en die 32 / 64 / 128 / 256-bit-weergawes het allemaal sonder enige mislukking die 20 statistiese gehalte-toetse van [smhasher3](https://crates.io/crates/smhasher3) deurstaan (nie vir kriptografiese gebruik nie; geen waarborge oor kriptografiese botsingsweerstand word gebied nie).

Algemene nie-kriptografiese hashfunksies het dikwels met twee tipes ingenieursafwegings te make:

- Implementasies wat slegs tabel-hashing-spoed teiken, waarborg nie argitektuur-oor resultaat-konsekwentheid nie.
- Slegs hardeware-instrukteset-gerigte implementasies, wat nie in WebAssembly of omgewings sonder AES-uitbreidings gekompileer kan word nie.

`ihash` bied 32 / 64 / 128 / 256-bis voorvoegselkonsekwente samevattings, 'n stromende sleutelstroom van enige lengte en 'n 8-greep hash-tabeltoestand.

Uitvoer is bisgewys gelyk tussen `x86_64`, `x86`, `aarch64`, die ingeboude skalêre T-tabel-agterval ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) en suiwer CPU-sagtewarevektore ([fearless_simd](https://docs.rs/fearless_simd)); dit ondersteun `#![no_std]` en C ABI-uitvoer.

${ ./bench/overview.md }

## Gebruik

Volledige voorbeeldkode is te sien in [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); uitvoeropdrag:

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

  // Saadlose verstek-API (deterministies en bis-vir-bis akkuraat oor x86_64, aarch64 en suiwer CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Uitbreidbare-uitvoer-hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Eksplisiete saad-API lê onder `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Adresseerbare stroomsyfer (verstek ongesaaide sleutel of gesaaide sleutelstroom).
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

### Kompilasiekonfigurasie

Word word word word word word word word word word word word word word word word word word:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Waarom moet dit geaktiveer word?

- Rust word standaard slegs volgens die laagste gemeenskaplike opdragbasis gekompileer; sonder `+aes` moet hardeware-AES deur 'n tydstip-funksie-wysertabel ontsend word, en die kompilaar kan dit nie in `HashMap`-soeklusse en `<= 128 B`-kortsleutel-aanroepunte inline plaas nie.
- Nadat dit geaktiveer is, kan `0..=128 B` binne krate direk as inheemse AES-opdragte inline geplaas word; met `std` aktief op `x86_64` word `> 128 B` steeds via tydstip-ondersoek outomaties opgradeer na `AVX + AES`, `AVX2 + VAES` of `AVX-512F + VAES`.
- Hardeware-beskikbaarheid：Intel Westmere (2010), AMD Bulldozer (2011) en later `x86_64`, asook hoofstroom bediener- en lessenaar-/mobiele `aarch64`-verwerkers, het almal native hardeware-AES。
- Omgegewings sonder hardeware-AES: laat `rustflags` weg om outomaties die ingeboude skalêre T-tabel-reserwe te gebruik; `RISC-V` en `WebAssembly` benodig geen addisionele konfigurasie nie; vir suiwer CPU-sagtewerk-vektorbespoediging, aktiveer die eienskap `cpu` en roep `ihash::cpu` aan.

## Interfasie

### Standaardkoppelvlak sonder saad

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; implementeer `std::io::Read` wanneer `std` geaktiveer is
- `IHasher`: `new()`, `finish_u128()`, implementeer `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (per-draad willekeurige onafhanklike saad onder `std`; teruggang-saad `0` onder `no_std`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (wanneer `std` geaktiveer is, verskaf op grond van `hashbrown`, met ondersteuning vir `new()` en `with_capacity(cap)`)

### Eksplisiete saad-module

Wanneer 'n vaste `u64`-saad oorgegee word, roep die ooreenstemse funksies onder `ihash::seed` aan:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (afgelei van `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (laasgenoemde twee vereis `std`)

### Piere sagteware-fallback en C-interfasie

- `ihash::cpu` (vereis die eienskap `cpu`): weerspieël al die funksies van die wortelmodule, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (vereis `std`; deel die wortelmodule se `HashMapExt` / `HashSetExt`) en die `cpu::seed`-submodule, en verskaf `*_with_level`, `with_level` en `from_root_with_level`-ingangspunte vir vrye funksies, `Stream`, `IHasher`, `IBuildHasher` en saad-gesamentelike konstruksie met 'n opgegewe `fearless_simd::Level`.
- `ihash::c` (vereis kenmerk `c`): voer C ABI-simbole uit wat ooreenstem met die kopstuk [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` en die ooreenstemmende `*_seed`-ingange); die statiese biblioteek kan gebou word deur `cargo rustc -p ihash --release --features c --crate-type staticlib` uit te voer.

## Funksieskakels

- `std` (standaard aktief): aktiveer `HashMap` / `HashSet`, tydstip-opdragstel-ontsending, `std::io::Read` en per-draad willekeurige hashing-tabelsaad. Wanneer afgeskakel, is die omgewing `#![no_std]`.
- `cpu`: skakel `ihash::cpu` suiwer sagteware AES + SIMD teruggewin implementasie aan.
- `c`: eksporteer `ihash::c` stabiele C ABI simbole.

## Uitgebreide uitset en adresseerbare stroom

### Voorskootkongsens en willekeurige posisionering

Tradisionele hashing retour slegs vasgelengde heelgetalle; wanneer meer suiwer-willekeurige bates benodig word, moet dit gewoonlik met sout herbereken word. `ihash` brei die uitvoer uit na 'n batestroom van enige lengte:

- Voorskoot bit-vir-bit gelyk: `hash32`, `hash64`, `hash128`, `hash256` is onderskeidelik bit-vir-bit gelyk aan die eerste 4, 8, 16, 32 bates van `hash_xof`- en `Stream`-uitvoer; die meer-breedte-opsommings van dieselfde invoer kan in een slag afgesny word sonder herberekening.
- Konstante-tyd-posisionering: `Stream::seek(pos)` bereken die sleutelstroom of in-plek-XOR-ontsleuteling vir enige byte-offset direk volgens die bloknommer, sonder om voorafgaande bytes opeenvolgend te genereer.

### Toepassingsgebruike

- Eén opsomming vir veelvoudige parameters: bereken een `hash256` of lees `hash_xof` en sny dit in veelvuldige indeksgroepe, gewigstabelle of inicialiseervectore vir 'n Bloom-filter.
- Gesnyde stroom-versluiling en konkurrerende lees: veelvuldige draaies hou dieselfde 256-bit wortelknoop, `seek` na hul eie verskuiwings en voer `xor_keystream` parallel uit.
- Deterministiese stresstoetse en korpusgegennerasie: genereer via `Stream` stroom-GB-skale herhaalbare suiwer-willekeurige ladinge, sonder om hele blokke geheue vooraf te reserveer.

`Stream` is gerig op hoëspoed-niekriptografiese stroom-versluiling; waar kriptografiese geheimsinnaamheid en weerstand teen aanvalle benodig word, moet 'n standaard kriptografiese suite gekies word.

## Keusvergeleking

By die keuse moet, benewens deurset, ook uitsetbiswydte, kruisplatform-konsekwentheid en struktuurgrootte geëvalueer word.

### Uitset-bitwydte en stroomuitbreiding

| Algoritme | Uitvoer-bitswyte    | Uitbreidings-uitvoer | Willekeurige posisionering van uitvoerstroom |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Ondersteun           | Ondersteun                                   |
| gxhash    | 32 / 64 / 128       | Nie ondersteun       | Nie ondersteun                               |
| lanehash  | 64 / 128            | Nie ondersteun       | Nie ondersteun                               |
| xxh3      | 64 / 128            | Nie ondersteun       | Nie ondersteun                               |
| foldhash  | 64                  | Nie ondersteun       | Nie ondersteun                               |
| ahash     | 64                  | Nie ondersteun       | Nie ondersteun                               |
| fxhash    | 32 / 64             | Nie ondersteun       | Nie ondersteun                               |

32 / 64 bit is geskik vir geheue-hashing-tabelle en gesnyde modulêre operasie; vir gepersisteerde inhoudsadressering, inhoudsblok-ontdubbeling of miljard-skaal-objek-kassies word 128 / 256 bit aanbeveel.

`ihash` versnip die hoë-helfte-ronde via kompilaasietyd-konstante generiese tipe; kort-opsomming-aanrope dra nul addisionele ronde-oorhead.

### Kruis-platform-konsistensie en uitvoeromgewing

| Algoritme | Ooreenkomend oor platforms                               | Geen hardware-AES-resser | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / sagte-implementasie / skalar                  | Ondersteun               | Ondersteun   |
| gxhash    | Ooreenkomend tussen hardwares van dieselfde hoofweergawe | Kompilering faal         | Ondersteun   |
| lanehash  | Ooreenkomend oor platforms                               | Ondersteun               | Ondersteun   |
| xxh3      | Ooreenkomend oor platforms                               | Ondersteun               | Ondersteun   |
| foldhash  | Nie gegarantoeer                                         | Ondersteun               | Ondersteun   |
| ahash     | Nie gegarantoeer                                         | Ondersteun               | Ondersteun   |
| fxhash    | Nie gegarantoeer                                         | Ondersteun               | Ondersteun   |

`foldhash`, `ahash` en `fxhash` is gerig op enkele-proses geheue-hashing-tabelle en waarborg nie kruis-argitektuur-opsommingsgelykheid nie; gepersisteerde indekstoe-evaluerings en kruis-ender kassie-snystukke benodig kruisplatform bit-vir-bit konsistentheid.

### Toestandsvolume en hashtabel-oorkoste

Hieronder is die struct-grootte van elke biblioteek se stroom-hasher en tabel-saadtoestand op 'n 64-bis-teiken (eenheid：grepe; `ahash` se stroomtoestand is 32 grepe met sagteware-terugval en 48 grepe wanneer `x86_64` hardeware-AES geaktiveer is; `xxh3` se konstruktor en stroomtoestand styg onderskeidelik na 216 en 576 grepe met pasgemaakte saad/sleutel)：

| Algoritme | Stroom-toestand | Tabelaars-saad-toestand |
| -------- | -------: | ---------: |
| ihash     |               8 |                       8 |
| gxhash    |              16 |                      16 |
| lanehash  |              48 |                      24 |
| xxh3      |             384 |                       0 |
| foldhash  |              48 |                       8 |
| ahash     |              32 |                      32 |
| fxhash    |               8 |                       0 |
| std       |              72 |                      16 |

`IBuildHasher` en `IHasher` bespreek albei slegs 8 bates, wat laer metagegeens-geheuge-gebruik oplewer by die instandhouding van massiewe klein tabelle, en die hot-pad kan direk in 'n enkele 64-bit universele register gehou word.

${ ./bench/quality.md }

## Ontwerpbeginsels

`ihash` kombineer [gxhash](https://docs.rs/gxhash) se een-opdrag AES-rondefunksie-verspreiding, [lanehash](https://crates.io/crates/lanehash) se multi-pad parallelle streepe en [foldhash](https://docs.rs/foldhash) se een-register-toestand-versemeling om te verseker dat elke 16 bates invoer minstens een AES-toestand-transformasie ondergaan.

Tydens kompilaasietyd word al die ronde-konstantes en 16-pad-begin-sleutels uit 'n vaste hoofsaad via `SplitMix64` gegenereer en gepak in 'n 64-bate-gealigneerde slegs-lees konstantetabel `TBL`; vir die saadlose vinnige pad word `sv0 = F(fin_li[6])` en voor-XOR-sleutels `lane_sv0_li[i] = lane_li[i] ^ sv0` in `TBL` vooruit-ontvou, wat saad-ontvou per aanroep uitskakel.

Hieronder word `F(x) = MixColumns(ShiftRows(SubBytes(x)))` gebruik om 'n volledige sleutellose AES-ronde te notasieer, `FL(x) = ShiftRows(SubBytes(x))` vir die laaste ronde sonder kolomvermenging, `+` vir oorloop-wektorbyvoeging oor twee 64-bit kanale (`u64x2::wrapping_add`), en die vier-kolom-broadcast lengtesleutel word notasieer as `lk = [len32; 4]` (by `> 2048 B` word die hoë 32 bates versmald na `(len as u32) ^ ((len >> 32) as u32)`).

### Gegradeerde absorpsie

| Lengte-klas    | Gelyktydige paaie | Absorpsie- en mengstruktuur                                                                                                                                                                                                                                                                                                                                        |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                 1 | `16 B` heelblok-laai, `8..=15 B` dubbel 8B kop-en-stert, `4..=7 B` dubbel 4B kop-en-stert, `1..=3 B` steekproef `[0, len >> 1, len - 1]`, `0 B` neem nulvektor; met saad ontpol eers `sv = F([seed, seed] ^ c)`, bereken `u = F(F(b ^ sv) ^ lk)`, dan voorvoer-uitvoer `lo = F(u) + u`                                                                             |
| `17..=32 B`    |                 2 | Twee paaie parallelle absorpsie van die eerste en laaste 16B gee `a = F(b0 ^ k0)` en `c = F(b1 ^ k1)`; paat 0 meng eers `lk` in en na 'n `F`-ronde word dit met paat 1 saamgevoeg: `u = F(F(a ^ lk) ^ c)`, voorvoer-uitvoer `lo = F(u) + u`                                                                                                                        |
| `33..=64 B`    |                 4 | Vier paaie parallelle absorpsie van die eerste en laaste 32B elkeen (`[ptr, ptr+16, end-32, end-16]`) gee `l_i = F(b_i ^ key_i)`, en gaan in die 4-pad asymmetriese finaliseerder                                                                                                                                                                                  |
| `65..=128 B`   |                 4 | Eerste ronde: vier paaie absorbeer die eerste 64B `head[0..4]`; tweede ronde: paat `i` gebruik simmetriese slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) as invoer vir 'n `F`-ronde, nul ekstra AES-rondes elimineer spaarse sleutels en oormepende bit-differensie-uitkancing                                                                              |
| `129..=512 B`  |                 4 | `129..=192 B` gebruik 3-band snelpad; die res word in 64B-bande met wisselende regte volgorde en halwe wyte slotwissel `i ^ 2` geabsorbeer, eindsegment word by `end - 128` en `end - 64` verwerk en dan samergevoeg                                                                                                                                               |
| `513..=2048 B` |                 8 | Met 128B as stap en 64B wisselende halfgroepe absorbeer, eindsegment by `end - 128` doen 32B slotwissel `i ^ 2`, volgens `p_i = F(A_i) ^ A_{i+4}` (`A_i` is die na-absorpsietoestand van elke paat) word dit na 4 paaie samergevoeg                                                                                                                                |
| `> 2048 B`     |                16 | In 256B-bande met wisselende kruisgroep (`lo`/`hi` halfgrope omgeruil) en regte volgorde absorpsie, en lees altyd in oplopende adresvolgorde; `x86` / `x86_64` haal 768..1152 B vooraf uit die L1-kas by `> 32 KiB`; eindsegment `end - 256` na groepwissel-absorpsie en twee-voorlegging voue (`m_i = F(A_i) ^ A_{i+8}`, dan `p_i = F(m_i) ^ m_{i+4}`) na 4 paaie |

### Asimmetriese finalisering en hoë-bite-afleiding

Die 4-pad-toestand `[l0, l1, l2, l3]` gaan in die asimmetriese finaliseerder om lineêre eliminasie van isomorfe kolomme en afkap-onderskeiers te elimineer:

1. Kanaal 0 voer die laatste ronde sonder kolomvermenging uit en XOR dit met kanaal 2: `q0 = FL(l0 ^ lk) ^ l2` (op `aarch64` 'n enkele `aese` sonder `aesmc`, op `x86` 'n enkele `aesenclast`).
2. Kanaal 1 gaan deur een `F`-ronde, doen dan 64-bit-vektorbyvoeging met kanaal 3 en verweef die hoë en lae helftes per byte: `q1 = zip_u8(F(l1) + l3)`, wat kolomgerigtheid en XOR-opheffing verstrooi.
3. Voeg die twee takke saam en lewer die lae 128 bit deur aritmetiese Davies-Meyer-voorvoer: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Die 256-bit hoë helfte `hi` word op aanvraag deur die kompilaasietyd-konstante generiese tipe `const HI: bool` geaktiveer (`hash32` / `hash64` / `hash128` word tydens kompilasie sonder oorhead versnip), en word uit `lo`, die gemengde toestand `mix` (neem `q1` vir die 4-pad-finalisering, `sv` vir `0..=16 B`, en die pad-1-uitvoer `c` vir `17..=32 B`), die lengtesleutel `lk` en die finaliseringskonstantes oor 3 gekoppelde AES-rondtes afgelei: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Uitgesette uitvoer en stroomchiffrering

`hash_xof` en `Stream` gebruik die 32 bytes van `hash256` se uitvoer as die wortelknoop `root`:

- Vir die offset `0..32` word die ooreenstemmende snystuk van `root` direk gekopieer of daarop XOR toegepas, wat bit-vir-bit-voorskootkonsensie met `hash32` / `hash64` / `hash128` / `hash256` waarborg.
- Vanaf byte 32, word 3 rondtes van vereenvoudigde AES-CTR op 16-byte blokke uitgevoer: bloknommer `blk = (pos - 32) / 16` bou die telaar `(blk, blk.wrapping_mul(M_CTR))`, en aflei drie groepe rondsleutels uit `root` en die stroomkonstantes `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, en na 2 rondtes `F` en 1 rondte `FL`, die finale XOR met `rk0` word uitgevoer.
- Die hardewarepad bereken in parallel met 8 paaie van 128 bits (`aarch64` NEON / `x86_64` AES-NI), 4 paaie van 128 bits (32-bis `x86`) of 4 paaie van wye vektore (`VAES256` 8 blokke per keer, `VAES512` 16 blokke per keer), met direkte ondersteuning vir willekeurige verskuivingsspring.

### Hardeware-aanpassing en sagtewerk-reserwe

- Dubbelsemantiese AES-fusie: tydens kompilasie onderskei `AesMode` tussen `PreXor` (`aarch64` se inheemse `aese + aesmc`-makrofusie en skalêre T-tabel) en `PostXor` (`x86` / `x86_64` se inheemse `aesenc` / `aesenclast`) se XOR-fusieorde, sodat die warm lus geen bykomende XOR-opdragte invoer nie.
- Statiese inlining en tydstip-ontsending: onder `std` word volgens behoefte ontsend na `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` of skalêre T-tabel; wanneer `x86` / `x86_64` tydens kompilasie met `+aes,+sse2` gebou word, word `0..=128 B` direk inline geplaas, terwyl `> 128 B` steeds deur tydstip-ondersoek outomaties na 'n wyer backend opgradeer.
- Suiwer sagtewarevektore ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` gebruik 'n 64-byte-uitgelijnde 4×1 KiB skalêre T-tabel ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` gebruik 4-/8-wegstrookblokindeling; `> 2048 B` skuif 16 weë vorentoe deur elke groep van 32 dubbele stroke in 4 skywe van 64B-toestand in plek te roteer, om registeroorloop uit te skakel; stroomuitvoer van `>= 64 B` gebruik 4 blokke parallel in 3 rondes SIMD CTR; op grond van [fearless_simd](https://docs.rs/fearless_simd) word sonder platformvoorwaardelike kompilering gedispatsjeer; breë-byte-tabelagterkante (NEON `TBL4`, AVX-512, WASM) gebruik volle tabel-S-boxe, AVX2 / SSE4.2 gebruik `GF((2^4)^2)`-saamgestelde-veld-toringtabel, en by afwesigheid van hardeware-byteherordening word outomaties na die skalêre T-tabel teruggeval; resultate is bisgewys gelyk.

### Hashing-tabeltoestand en saad-isolasie

`IHasher` komprimeer die stroomtoestand tot 'n enkele 8-byte `u64`: skryf van vasgelengde heelgetalle en `0..=64 B`-snystukke volg die 64×64->128-bit-versoamelvermenigvuldiging-vinnige pad, terwyl `> 64 B`-snystukke terugval na die hoof-AES 64-bit-pad (die 128-bit-uitvoer `finish_u128` doen nog een versoamelvermenigvuldiging op die toestand om die hoë 64 bit te genereer).

Wanneer `std` geaktiveer is, voer `IBuildHasher::default()` van die saadgleuf wat deur die draadlokale `RandomState` geïnisialiseer is, 'n slotlose goue-verhouding-stap uit en vou dit om om 'n onafhanklike saad vir elke tabel af te lei; dit bied weerstand teen hash-vloede oor sleutels en tabelle heen terwyl 'n toestandgrootte van 8 byte behou word (vergelykingstoets in [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
