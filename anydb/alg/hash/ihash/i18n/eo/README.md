# ihash

Platform-traversa ne-kriptografia haŝa biblioteko bazita sur AES-runda funkcio, kun etendita elĵeto kaj adresebla flu-ĉifro.

En 6 `x86_64` kaj `aarch64` gastomaŝinoj mezurite, la trafluojelo de plenlongaj slaboj rangis unuan inter 16 testitaj algoritmoj, `HashMap` rangis unuan inter la algoritmoj kiuj pasis la kvalitan kontrolon, kaj 32 / 64 / 128 / 256-bita tute nul-fiasko pasis [smhasher3](https://crates.io/crates/smhasher3) 20 grupoj de statistikaj kvalitaj testoj (ne kriptologia uzado, ne provadas kriptologiajn antikoliziajn garantiojn).

Ĝeneralaj neĉifraj haketaĵoj ofte alfrontas du specojn de inĝenieraj kompromisoj:

- Realigoj celantaj nur haŝtabelan rapidon ne garantias transarkitekturan kongruon de rezultoj.
- Realigoj nur por aparataraj instrukciaroj ne povas kompiliĝi en WebAssembly aŭ medio sen AES-aldonaĵoj.

`ihash` provizas 32 / 64 / 128 / 256-bitan prefikse koheran resumon, ĉiu-longan fluigan ĉifrofluon kaj 8-bajtan hakettabelan staton.

La eligoj estas bito-pozaj egalaj inter `x86_64`, `x86`, `aarch64`, la enkonstruita skalaro T-table-rezervo ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) kaj la pura CPU-softvara vektoro ([fearless_simd](https://docs.rs/fearless_simd)); subtenas `#![no_std]` kaj C ABI-eksporton.

${ ./bench/overview.md }

## Uzado

La kompleta ekzempla kodo troviĝas en [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); la rula komando estas:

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

  // Etendebla-eliga hakado (XOF).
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

### Kompilila agordo

Rekomendatas ebligi aparataran AES kaj bazajn SIMD-kapablojn en `.cargo/config.toml` en la radika dosierujo de la projekto aŭ laborspaco:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Por kio necesas ebligi?

- Rust defaŭlte kompilas nur laŭ la plej malalta komuna instrukcia bazo; se `+aes` ne estas ebligita, aparata AES devas uzi rundaĵan funkcian indikilan tabelon por dissendo, kaj la kompililo ne povas ĝin internligi en la `HashMap`-provoĉirkaŭon kaj `<= 128 B`-mallongklavajn vokopunktojn.
- Post ebligado, `0..=128 B` povas trans-kratoje rekte internligi kiel nativaj AES-instrukcioj; kiam `std` estas ebligita, `x86_64` por `> 128 B` daŭre laŭ rundaĵa detektado aŭtomate plifortas al `AVX + AES`, `AVX2 + VAES` aŭ `AVX-512F + VAES`.
- Aparata disvastiĝo: Intel Westmere (2010), AMD Bulldozer (2011) kaj posteulaj `x86_64`, same kiel ĉefaj servilaj kaj labortablaj/poŝtelefonaj `aarch64` procesoroj, ĉiuj havas indiĝenan aparatan AES-on.
- Sen aparata AES-ĉirkaŭo: forlasu `rustflags` por aŭtomate uzi la enmetitan skalan T-tablan fondaĵon; `RISC-V` kaj `WebAssembly` bezonas nulan aldonan agordon; se pura CPU-softvara vekta akcelo estas bezonata, ebligu la trajton `cpu` kaj voku `ihash::cpu`.

## Interfacoj

### Sensema defaŭta interfaco

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; kiam `std` estas ŝaltita, ĝi realigas `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, efektivigas `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (sub `std` ĉiu-ŝruba hazarda sendependa semo; sub `no_std` faldiĝas al semo `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (kiam `std` estas aktivigita, provizataj surbaze de `hashbrown`, subtenas `new()` kaj `with_capacity(cap)`)

### Eksplicita sema modulo

Kiam fiksa `u64` semo estas enmetata, voku la korespondan funkcion sub `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivita de `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (la du lastaj postulas `std`)

### Pura softvara fono kaj C-interfaco

- `ihash::cpu` (bezonas trajton `cpu`): speglas ĉiujn funkciojn de la radika modulo, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (bezonas `std`, kunuzante la radikajn `HashMapExt` / `HashSetExt`) kaj la `cpu::seed`-submodulon, kaj por liberaj funkcioj, `Stream`, `IHasher`, `IBuildHasher` kaj semaj konjunto-konstruoj, provanta `*_with_level`, `with_level` kaj `from_root_with_level` enirojn por specifa `fearless_simd::Level`.
- `ihash::c` (postulas la trajton `c`): eksportas C ABI-simbolojn kongruajn kun la kapfileto [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` kaj la kongruaj `*_seed`-enirejoj); oni povas konstrui statikan bibliotekan per `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Funkciaj ŝaltiloj

- `std` (defaŭlte ebligita): ebligas `HashMap` / `HashSet`, rundaĵan instrukcio-arkan dissendon, `std::io::Read` kaj ĉiu-ŝrubajn hazardajn haŝatabelajn semojn. Post fermado, estas en `#![no_std]`-ĉirkaŭo.
- `cpu`: ebligas la pure-programaran AES + SIMD rezervan efektivigon de `ihash::cpu`.
- `c`: eksportas stabilajn C ABI simbolojn de `ihash::c`.

## Etendita eligo kaj adresable fluoj

### Prafiks-sameco kaj arbitra lokigo

Tradiciaj haŝoj revenas nur fiks-longajn entjerojn; kiam pli da pseŭdo-hazardaj bajtoj estas bezonataj, ofte necesas salo-rekalkulo. `ihash` etendas la elĵemon en ajnan longan bajtan fluson:

- Prefiksaj bit-samecoj: `hash32`, `hash64`, `hash128`, `hash256` estas respektive bit-samaj kun la unuaj 4, 8, 16, 32 bajtoj de la `hash_xof`- kaj `Stream`-elĵetoj; sam-entaj multi-bit-largaj rezumoj povas esti unufoje tranĉitaj sen rekalkulo.
- Konstanta-tempa lokigo: `Stream::seek(pos)` rekte kalkulas la ĉifrfilon por arbitra bajta ŝanĝo laŭ bloko-nombro aŭ loka Xor-ĉifrodado, sen sekvence generi antaŭaj bajtoj.

### Aplikaj scenoj

- Unu rezumo donas plurajn parametrojn: unufoje kalkuli `hash256` aŭ legi `hash_xof`, tranĉante plurajn blokfiltro-indiksojn, pezaĵtablojn aŭ komencvektorojn.
- Sekca flua malkaŝado kaj konkura legado: pluraj ŝruboj tenas la saman 256-bitan radik-nodon, `seek`-as ĝis siaj ŝanĝoj kaj paralele ekzekutas `xor_keystream`.
- Determina ŝarĝotesto kaj korpusa generado: tra `Stream` flue generas GB-klasajn reprodukeblajn pseŭdo-hazardajn ŝarĝojn, forante tute-blokan memoran antaŭ-reservon.

`Stream` celas rapidajn ne-kriptologian fluan malkaŝadon; por kriptologia sekreteco kaj atak-rezistaj garantioj, uzu standardajn kriptologiajn kiton.

## Algoritma komparo

Krom intertrafo, ĉe elekto oni ankaŭ devas taksi la eligan bitlarĝon, la inter-platforman koherencecon kaj la volumenon de la strukturo.

### Eliga bitamplekso kaj flua etendo

| Algoritmo | Elira bitlarĝo      | Etenda eliro | Elira fluo hazarde poziciigita |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Subtenata    | Subtenata                      |
| gxhash    | 32 / 64 / 128       | Nesubtenata  | Nesubtenata                    |
| lanehash  | 64 / 128            | Nesubtenata  | Nesubtenata                    |
| xxh3      | 64 / 128            | Nesubtenata  | Nesubtenata                    |
| foldhash  | 64                  | Nesubtenata  | Nesubtenata                    |
| ahash     | 64                  | Nesubtenata  | Nesubtenata                    |
| fxhash    | 32 / 64             | Nesubtenata  | Nesubtenata                    |

32 / 64 bitoj taŭgas por memoraj haŝtabeloj kaj seka moduliĝo; por daŭrigitaj enhavaj adresoj, enhavaj seka deduplikiĝoj aŭ dek-miliardaj objektaĵaj kaĝoj, rekomendas uzi 128 / 256 bitojn.

`ihash` per kompilitempa konstanta ĝenerika tipo tranĉas la altduonajn rondojn; mallongaj rezumo-vokoj havas nul aldonan rond-koston.

### Transplatforma kongruo kaj ekzeca medio

| Algoritmo | Transplatforma konsisto                      | Sen hardware AES-fallback | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / Sofia implento / Skalaro          | Subtenata                 | Subtenata    |
| gxhash    | Konsistas inter samaj ĉefversioj de hardware | Kompilado fiaskas         | Subtenata    |
| lanehash  | Transplatforma konsisto                      | Subtenata                 | Subtenata    |
| xxh3      | Transplatforma konsisto                      | Subtenata                 | Subtenata    |
| foldhash  | Ne garantita                                 | Subtenata                 | Subtenata    |
| ahash     | Ne garantita                                 | Subtenata                 | Subtenata    |
| fxhash    | Ne garantita                                 | Subtenata                 | Subtenata    |

`foldhash`, `ahash` kaj `fxhash` celas unu-procesan memoran haŝtablon, ne garantante inter-arkitekturan rezuman samecon; daŭrigitaj indekso-verifikoj kaj inter-flankaj kaĝaj sekcioj bezonas platform-trajzan bit-samecon.

### Ŝtata volumo kaj haŝtabla kosto

Jen la strukturaj grandecoj de la fluaj haŝiloj kaj tabelaj semaj statoj de ĉiu biblioteko sub 64-bitaj celoj (unuo: bajtoj; sub `ahash`-mola rezervo, la flua stato estas 32 bajtoj, kaj kun `x86_64` aparata AES ŝaltita, 48 bajtoj; kun `xxh3` personecigitaj semoj/ŝlosiloj, la konstruilo kaj la flua stato respektive pliiĝas al 216 kaj 576 bajtoj):

| Algoritmo | Flua stato | Tabelo-semena stato |
| -------- | -------: | ---------: |
| ihash     |          8 |                   8 |
| gxhash    |         16 |                  16 |
| lanehash  |         48 |                  24 |
| xxh3      |        384 |                   0 |
| foldhash  |         48 |                   8 |
| ahash     |         32 |                  32 |
| fxhash    |          8 |                   0 |
| std       |         72 |                  16 |

`IBuildHasher` kaj `IHasher` ambaŭ okupas nur 8 bajtojn; ĉe la manado de multaj malgrandaj tabeloj la metadata memora okupo estas pli malalta, kaj la varmpado povas rekte resti en unuopa 64-bitaj ĝenerala registrilo.

${ ./bench/quality.md }

## Dezajnaj principoj

`ihash` kombinas [gxhash](https://docs.rs/gxhash) unu-instrukcian AES-rundan funkcian disvolviĝon, [lanehash](https://crates.io/crates/lanehash) multvojan paralelan stripan kaj [foldhash](https://docs.rs/foldhash) unu-registilan statan faldon, garantante ke ĉiu 16-bajta eno minimume trapasas unu AES-statan transformadon.

Kompiletempe per fiksa ĉefsemo tra `SplitMix64` generas ĉiujn rondajn konstantojn kaj 16vojan komencan ĉifron, kaj pakas ilin en 64-bajtan kunordigitan nur-legan konstantan tablon `TBL`; por la sen-sema varmpado, `TBL` antaŭ-ekfaldas `sv0 = F(fin_li[6])` kaj antaŭ-Xor ĉifron `lane_sv0_li[i] = lane_li[i] ^ sv0`, forante sem-ekfaldadon por ĉiu voko.

Sube `F(x) = MixColumns(ShiftRows(SubBytes(x)))` signifas kompletan sen-ĉifran AES-rondeton, `FL(x) = ShiftRows(SubBytes(x))` signifas la lastan AES-rondeton sen kolomiksaĵo, `+` signifas rulinan vektoran aldonon por du 64-bitaj kanaloj `u64x2::wrapping_add`, kaj la kvar-kolumna difuzita long-ŝlosilo notatas kiel `lk = [len32; 4]` (kiam `> 2048 B`, la altaj 32 bitoj faldas kiel `(len as u32) ^ ((len >> 32) as u32)`).

### Sekca absorbo

| Longaĵa nivo   | Paralela vojoj | Absorbo kaj miksa strukturo                                                                                                                                                                                                                                                                                                                                                   |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |              1 | `16 B` ĉarbaraŭa enigo, `8..=15 B` du 8B ĉe komenco kaj fino, `4..=7 B` du 4B ĉe komenco kaj fino, `1..=3 B` specimigo `[0, len >> 1, len - 1]`, `0 B` nulvektoro; se estas semo, unue disfaldi `sv = F([seed, seed] ^ c)`, kalkuli `u = F(F(b ^ sv) ^ lk)`, poste per antaŭmetita eliro `lo = F(u) + u`                                                                      |
| `17..=32 B`    |              2 | Du vojoj paralele absorbas la unuan kaj lastan 16B, donante `a = F(b0 ^ k0)` kaj `c = F(b1 ^ k1)`; la 0-a vojo unue enmiksas `lk`, post unu raundo de `F` kunfandas kun la 1-a vojo: `u = F(F(a ^ lk) ^ c)`, antaŭmetita eliro `lo = F(u) + u`                                                                                                                                |
| `33..=64 B`    |              4 | Kvar vojoj paralele absorbas 32B ĉe komenco kaj fino (`[ptr, ptr+16, end-32, end-16]`), donante `l_i = F(b_i ^ key_i)`, tuj eniras 4-vojan nesimetrian finigon                                                                                                                                                                                                                |
| `65..=128 B`   |              4 | Unua raundo: kvar vojoj absorbas la unuan 64B `head[0..4]`; dua raundo: la `i`-a vojo uzas simetrian fendaĵon `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) kiel enigon por absorbi unu raondon de `F`, nula plia AES-raundo por elimini maldansekajn ŝlosilojn kaj superkovajn bitojn diferencan nuligon                                                                   |
| `129..=512 B`  |              4 | `129..=192 B` iras per 3-banda rapidega vojo; la cetero laŭ 64B bandoj alternadas rekta ordo kaj duonlarĝa fendaĵa interŝanĝo `i ^ 2` por absorbi; la fina segmento pritraktas `end - 128` kaj `end - 64` poste kunfandas                                                                                                                                                     |
| `513..=2048 B` |              8 | Laŭ 128B paŝo, 64B alternada duongrupa absorbo; la fina segmento ĉe `end - 128` faras 32B fendaĵan interŝanĝon `i ^ 2`, kunfandas laŭ `p_i = F(A_i) ^ A_{i+4}` (`A_i` estas la post-absorba stato de ĉiu vojo) ĝis 4 vojoj                                                                                                                                                    |
| `> 2048 B`     |             16 | Laŭ 256B bandoj alternadas transgrupajn (`lo`/`hi` interŝanĝas duongrupojn) kaj rektan ordon de absorbo, ĉiam legante laŭ kreskanta adresa ordo; `x86` / `x86_64` ĉe `> 32 KiB` antaŭprenas 768..1152 B por L1 kaŝmemo; la fina segmento `end - 256` post grup-ŝanĝa absorbo faras du-nivelan faldaĵon (`m_i = F(A_i) ^ A_{i+8}`, poste `p_i = F(m_i) ^ m_{i+4}`) ĝis 4 vojoj |

### Ne-simetrika fino kaj alta-duona derivado

La 4-voja stato `[l0, l1, l2, l3]` eniras la ne-simetrikan finadon por forigi sam-struktura kolumna lineara reduktado kaj tranĉa distingilo:

1. Kanalo 0 ekzekutas sen-kolomiksaĵo lastan rondon kaj Xor kun kanalo 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` unuopa `aese` forlasas `aesmc`, `x86` unuopa `aesenclast`).
2. Kanalo 1 tra unu `F`-rondo kun kanalo 3 faras 64-bitan vektoran aldonon poste bajte intertrengas la alte-malsupre duonojn: `q1 = zip_u8(F(l1) + l3)`, disrompante kolumnan aliĝon kaj Xor-forigon.
3. Kunigante ambaŭ branĉojn kaj per aritmetika Davies-Meyer antaŭ-rondo elĵemas la malsuprajn 128 bitojn: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

La 256-bitaj alta duonzo `hi` estas ebligata laŭ bezono per kompilitempa konstanta ĝenerika tipo `const HI: bool` (`hash32` / `hash64` / `hash128` kompilotempe nul-kostaj tranĉoj), derivita el `lo`, miksa stato `mix` (4-voja fino prenas `q1`, `0..=16 B` prenas `sv`, `17..=32 B` prenas la 1-an vojan elĵemon `c`), longa ŝlosilo `lk` kaj finaj konstantoj tra 3 seriaraj AES-rondoj: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Etenda elĵeto kaj flu-ĉifro

`hash_xof` kaj `Stream` uzas la 32 bajtojn de la `hash256`-elĵeto kiel radik-nodon `root`:

- Ŝanĝoj `0..32` rekte kopias aŭ Xor la `root`-korespondan sekcian, garantante bit-samecon kun `hash32` / `hash64` / `hash128` / `hash256` prefikse.
- De la 32-a bajto laŭ 16-bajtaj blokoj oni rulumas 3 rundoj de simpligita AES-CTR: bloknombro `blk = (pos - 32) / 16` konstruas kontoron `(blk, blk.wrapping_mul(M_CTR))`, el `root` kaj la flu-konstanto oni derivas 3 grupojn da rondaj ŝlosiloj `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, kaj post 2 rundoj de `F` kaj 1 rondo de `FL`, la fina XOR de `rk0` donas la elieron.
- La varkapvojn laŭ 8-via 128-bita (`aarch64` NEON / `x86_64` AES-NI), 4-via 128-bita (32-bita `x86`), aŭ 4-via larĝvektora (`VAES256` 8 blokoj ĉiufoje, `VAES512` 16 blokoj ĉiufoje) paralele komputi, rekte subtenante saltadon al ajna ofseto.

### Aparata adaptado kaj softvara fondaĵo

- Du-semantika AES-fuzio: kompilotempe `AesMode` distingas `PreXor` (`aarch64` nativaj `aese + aesmc` makro-fuzio kaj skala T-tabla) kaj `PostXor` (`x86` / `x86_64` nativaj `aesenc` / `aesenclast`) Xor-fuziaj ordenoj, la varmpado ne aldonas Xor-instrukciojn.
- Stata internligado kaj rundaĵa dissendo: sub `std`, laŭ-bezona dissendo al `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` aŭ skala T-tabla; `x86` / `x86_64` kompilotempe ebligante `+aes,+sse2`, `0..=128 B` rekte internligas, `> 128 B` daŭre rundaĵan detektadon por aŭtomate plifortigi al pli larĝa malantaŭo.
- Pura softvara vektoro ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` iras tra 64-bajta alinigita 4×1 KiB skalaro T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` iras tra 4-/8-voja strieta blokado, `> 2048 B` per 32 grupoj da du-strioj en ĉiu batch rotaciaĝe antaŭenigas 4 grupoj da 64B-statoaj tranĉoj en 16 vojoj da stato por elimini registran superfluaĵon; `>= 64 B` flua eligo iras tra 4 paralelaj blokoj kaj 3 rondoj da SIMD CTR; surbaze de [fearless_simd](https://docs.rs/fearless_simd) nula platforma kondiĉa kompila distribuo, larĝbajta tabelserĉa finoĉeno (NEON `TBL4`, AVX-512, WASM) iras tra plena tabelo S-box, AVX2 / SSE4.2 iras tra `GF((2^4)^2)` kunmeta korpa turta tabelserĉo, kiam mankas aparata bajta miksaĵo, aŭtomate revenas al skalaro T-table, rezultoj bito-egalaj.

### Haŝa tabla stato kaj semo izolado

`IHasher` kunpremas la fluan staton en unuopa 8-bajta `u64`: fiksa-longa entjeroj kaj `0..=64 B` sekcioj skribo iras tra 64×64→128-bitaj falda-multipla varmpado, `> 64 B` sekcioj skribo faldiĝas al ĉefa AES 64-bitaj vojo (128-bita elĵeto `finish_u128` al la stato faras ankoraŭ unu falda-multiplon por generi la altajn 64 bitojn).

Kiam `std` estas aktivigita, `IBuildHasher::default()` prenas la semon el la fadene loka per `RandomState` iniciigita sema fendo, efektivigas senŝlosilan oran proporcion paŝon kaj plifaldas por derivi sendependan semon por ĉiu tabelo; tiel ĝi kontraŭas hasan inundon inter ŝlosiloj/inter tabeloj, konservante staton de 8 bajtoj (por kompara testo, vidu [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
