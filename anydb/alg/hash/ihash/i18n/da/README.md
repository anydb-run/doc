# ihash

Krydsplatforms-, ikke-kryptografisk hash-bibliotek baseret på AES-rundfunktioner, med understøttelse af udvidet output og adresserbar strømkrypto.

Ved praktiske målinger på 6 `x86_64`- og `aarch64`-værter toppede fuldlængde-slice-gennemstrømningen blandt de 16 testede algoritmer, og `HashMap` rangerede som nummer 1 blandt algoritmerne, der bestod kvalitetstestene. Derudover gennemførte alle bitstørrelser 32 / 64 / 128 / 256 alle uden et eneste fejlskud [smhasher3](https://crates.io/crates/smhasher3)'s 20 statistiske kvalitetstests (ikke kryptografisk anvendelse; ingen kryptografiske garantier mod kollisioner).

Almindelige ikke-kryptografiske hashfunktioner står ofte over for to slags ingeniørmæssige afvejninger:

- Implementeringer, der udelukkende forfølger hastighed i hash-tabeller, garanterer ikke arkitekturkonsistente resultater.
- Implementeringer, der udelukkende målrettes hardware-instruktionssæt, kan ikke kompileres i WebAssembly eller miljøer uden AES-udvidelser.

`ihash` tilbyder 32/64/128/256-bit præfikskonsistente digestværdier, en streaming-nøglestrøm af vilkårlig længde og en 8-byte hash-tabeltilstand.

Output er bit-for-bit identisk mellem `x86_64`, `x86`, `aarch64`, den indbyggede skalare T-table-backup ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) og ren CPU-softwarevektorisering ([fearless_simd](https://docs.rs/fearless_simd)), med understøttelse af `#![no_std]` og C ABI-eksport.

${ ./bench/overview.md }

## Brug

Den fulde eksempelkode findes i [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs). Kør med kommandoen:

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

  // Seed-løs standardinterface (deterministisk & bit-exakt tværs x86_64, aarch64 og ren CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Udvidelig-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Eksplicit seed-API ligger under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Søgbar strømkryptering (standard useedet nøgle eller seeded nøglestrøm).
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

### Kompilationskonfiguration

Det anbefales at aktivere hardware AES og basis-SIMD-funktioner i `.cargo/config.toml` i projektets eller workspace'ens rodmappe:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Hvorfor skal den aktiveres?

- Rust kompilerer som udgangspunkt kun efter laveste fælles instruktionssætsbaset. Uden `+aes` skal hardware-AES udleveres via en kørselstidspunktsfunktionspunkterskabel, som kompilatoren ikke kan udfolde i `HashMap`-sond loops og opkaldspunkter for kortnøgler på `<= 128 B`.
- Efter aktivering kan `0..=128 B` udfoldes direkte som native AES-instruktioner på tværs af krate; med `std` aktiveret opgraderes `x86_64` for `> 128 B` ved kørselstidspunktsdetektion automatisk til `AVX + AES`, `AVX2 + VAES` eller `AVX-512F + VAES`.
- Hardware-udbredelse: Intel Westmere (2010), AMD Bulldozer (2011) og senere `x86_64`, samt almindelige server- og desktop/mobil `aarch64`-processorer, har alle hardware-AES indbygget
- Mangler hardware-AES: udelad `rustflags` for automatisk at gå via den indbyggede skalar T-table-fallback; `RISC-V` og `WebAssembly` kræver ingen ekstra konfiguration; for ren CPU-softwarevectorspeed kan funktionen `cpu` aktiveres, hvorefter `ihash::cpu` kan kaldes.

## Grænseflade

### Defaultgrænseflade uden seed

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, implementerer `std::io::Read` når `std` er aktiveret
- `IHasher`: `new()`, `finish_u128()`, implementerer `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (med `std`: tilfældig uafhængig seed pr. tråd, med `no_std`: seed `0` som fallback)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (leveres via `hashbrown`, når `std` er aktiveret, og understøtter `new()` samt `with_capacity(cap)`)

### Eksplicit seed-modul

Ved indgivelse af en fast `u64`-seed kaldes de tilsvarende funktioner under `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (afledt fra `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (de sidste to kræver `std`)

### Ren software-fallback og C-grænseflade

- `ihash::cpu` (kræver funktion `cpu`): spejler alle funktioner i rodmodulen, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (kræver `std`, deler rodmodulens `HashMapExt` / `HashSetExt`) samt `cpu::seed`-undermodulen, og forer `*_with_level`, `with_level` og `from_root_with_level`-indgange for at angive `fearless_simd::Level` for frie funktioner, `Stream`, `IHasher`, `IBuildHasher` og seed-baseret samlingkonstruktion.
- `ihash::c` (kræver funktionen `c`): Eksporterer C ABI-symboler, der er konsistente med headerfilen [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` samt de tilhørende `*_seed`-indgange). Byg et statisk bibliotek med `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Funktionsflag

- `std` (aktiveret som standard): aktiverer `HashMap` / `HashSet`, kørselstidspunkts-instructionssætsudlevering, `std::io::Read` og tilfældig hash-bord-seed pr. tråd. Med `std` deaktiveret befinder miljøet sig i `#![no_std]`.
- `cpu`: Aktiverer den rene software-AES + SIMD-fallbackimplementering i `ihash::cpu`.
- `c`: Eksporterer stabile C-ABI-symboler fra `ihash::c`.

## Udvidet output og adresserbar stream

### Præfikssamsvare og tilfældig positionering

Traditionel hash returnerer kun fastlængde-integers; når flere pseudotilfældige bytes kræves, skal der typisk tilføjes salt og omregnes. `ihash` udvider output til en byte-strøm af vilkårlig længde:

- Præfiksbaseret bit-for-bit-enshed: `hash32`, `hash64`, `hash128`, `hash256` er hver især bit-for-bit identiske med de første 4, 8, 16, 32 bytes af `hash_xof` og `Stream`-output, så flertidsmæssige resuméer af samme input kan udskrives på en gang uden omregning.
- Konstant tidspositionering: `Stream::seek(pos)` beregner direkte bloknummer for vilkårlig byte-offset i nøglestrøm eller udfører in-plats XOR-afkodning uden sekventiel generering af forudgående bytes.

### Anvendelsesområder

- Afledning af flere parametergrupper fra ét resumé: én beregning af `hash256` eller læsning af `hash_xof`, hvorefter Bloom-filter-multiple indeks, vægttabeller eller initialisvektorer skæres ud.
- Segmenteret strømkonfusering og samtidige læsninger: flere tråde holder samme 256-bit rodnøgle og `seek` til deres respektive offsets for at udføre `xor_keystream` parallelt.
- Deterministisk belastningstest og korpusgenerering: `Stream` genererer strømtvis gengivelige pseudotilfældige belastninger på GB-niveau uden forudallokering af hele hukommelsesblokke.

`Stream` er designet til højhastighed, ikke-kryptografisk strømkonfusering; når kryptografisk fortrolighed og angrebsbeskyttelsesgarantier kræves, bør standard kryptografiske suites anvendes.

## Sammenligning ved valg

Ved valg af type skal man ud over gennemstrømning også vurdere output-bitbredde, konsistens på tværs af platforme og struct-størrelse.

### Output-bitbredde og streaming-udvidelse

| Algoritme | Output-bitbredde    | Udvidet output    | Tilfældig positionering i outputstrøm |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Understøttet      | Understøttet                          |
| gxhash    | 32 / 64 / 128       | Ikke understøttet | Ikke understøttet                     |
| lanehash  | 64 / 128            | Ikke understøttet | Ikke understøttet                     |
| xxh3      | 64 / 128            | Ikke understøttet | Ikke understøttet                     |
| foldhash  | 64                  | Ikke understøttet | Ikke understøttet                     |
| ahash     | 64                  | Ikke understøttet | Ikke understøttet                     |
| fxhash    | 32 / 64             | Ikke understøttet | Ikke understøttet                     |

32 / 64 bit er velegnet til hukommeshash-tabeller og modulbaseret sharding; ved varig indholdsadressing, indholdsbaseret blok-deduplikering eller cache på milliardniveau anbefales 128 / 256 bit.

`ihash` trimmer det øverste halvside-rundantal via kompileringskonstantgenerik, så korte resuméopkald har nul ekstra rondøvningsomkostning.

### Platformsoverensstemmelse og kørselsmiljø

| Algoritme | Plattformuafhængig                                           | Fallback uden hardware-AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hårdvar / softwareimplementering / skalar                    | Understøttet               | Understøttet |
| gxhash    | Konsistent på tværs af hardware inden for samme hovedversion | Kompilering fejler         | Understøttet |
| lanehash  | Plattformuafhængig                                           | Understøttet               | Understøttet |
| xxh3      | Plattformuafhængig                                           | Understøttet               | Understøttet |
| foldhash  | Ikke garanteret                                              | Understøttet               | Understøttet |
| ahash     | Ikke garanteret                                              | Understøttet               | Understøttet |
| fxhash    | Ikke garanteret                                              | Understøttet               | Understøttet |

`foldhash`, `ahash` og `fxhash` er designet til enkeltproces-hukommeshash-tabeller og garanterer ikke krydsarkitektur-ens resuméer; varige indeksverifikation og krydsplatform-cache-sharding kræver bit-for-bit krydsplatforms-enshed.

### Tilstandsstørrelse og hash-tabeloverhead

Følgende viser strukturstørrelse (enhed: byte) for bibliotekernes strombaserede hashere og tabel-seed-tilstand på 64-bit-architecture (`ahash` strom-tilstand er 32 byte ved software-fallback, 48 byte med `x86_64` hardware-AES; `xxh3` constructor og strom-tilstand stiger til henholdsvis 216 og 576 byte ved tilpasset seed/nøgle):

| Algoritme | Strømningsmæssig tilstand | Tabelseed-tilstand |
| -------- | -------: | ---------: |
| ihash     |                         8 |                  8 |
| gxhash    |                        16 |                 16 |
| lanehash  |                        48 |                 24 |
| xxh3      |                       384 |                  0 |
| foldhash  |                        48 |                  8 |
| ahash     |                        32 |                 32 |
| fxhash    |                         8 |                  0 |
| std       |                        72 |                 16 |

`IBuildHasher` og `IHasher` optager hver især kun 8 bytes, hvilket giver lavere metadata-hukommelsesforbrug ved mange små tabeller, og den varme sti kan beholdes direkte i ét 64-bit generalregister.

${ ./bench/quality.md }

## Designprincipper

`ihash` integrerer [gxhash](https://docs.rs/gxhash) ens-instruktion AES-rundfunktionsspredning, [lanehash](https://crates.io/crates/lanehash) multi-way parallel stripe og [foldhash](https://docs.rs/foldhash) ensregister-tilstandsfoldning, og sikrer at hver 16 bytes input gennemgår mindst én AES-tilstandstransformation.

Kompileringskonstantgenerik genererer alle rundkonstanter og 16-vejs initiale nøgler fra en fast hovedseed via `SplitMix64` og pakker dem i en 64-bytes alignet read-only konstanttabel `TBL`; for den seed-fri hurtigsti er `TBL` forududviklet med `sv0 = F(fin_li[6])` og forud-XORede nøgler `lane_sv0_li[i] = lane_li[i] ^ sv0`, hvilket sparer seed-udvikling ved hvert opkald.

Følgende bruger `F(x) = MixColumns(ShiftRows(SubBytes(x)))` for fuld nøglefri AES-rund, `FL(x) = ShiftRows(SubBytes(x))` for sidste AES-rund uden kolonneblanding, `+` for wrapping-vektortilføjning `u64x2::wrapping_add` på to 64-bit kanaler, og `lk = [len32; 4]` for fire-kolonne-bredt længdenøgle (ved `> 2048 B` foldes de øverste 32 bit til `(len as u32) ^ ((len >> 32) as u32)`).

### Trinvis absorption

| Længdeinterval | Parallelle veje | Absorptions- og blandingsstruktur                                                                                                                                                                                                                                                                                                                                                 |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |               1 | `16 B` helblok-læsning, `8..=15 B` dobbelt 8B ved start/slut, `4..=7 B` dobbelt 4B ved start/slut, `1..=3 B` sampling `[0, len >> 1, len - 1]`, `0 B` nulvektor; med seed udvides først `sv = F([seed, seed] ^ c)`, beregnes `u = F(F(b ^ sv) ^ lk)`, derefter feedforward-output `lo = F(u) + u`                                                                                 |
| `17..=32 B`    |               2 | To parallelle veje absorberer 16B ved start/slut og giver `a = F(b0 ^ k0)` og `c = F(b1 ^ k1)`, vej 0 blander `lk` ind gennem én runde `F` og flettes derefter med vej 1: `u = F(F(a ^ lk) ^ c)`, feedforward-output `lo = F(u) + u`                                                                                                                                              |
| `33..=64 B`    |               4 | Fire parallelle veje absorberer 32B ved start/slut hver (`[ptr, ptr+16, end-32, end-16]`) og giver `l_i = F(b_i ^ key_i)`, hvorefter de indgår i 4-vejs asymmetrisk finaliser                                                                                                                                                                                                     |
| `65..=128 B`   |               4 | Første runde: fire veje absorberer de første 64B `head[0..4]`; anden runde: vej `i` bruger symmetrisk slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) som input til én runde `F`, nulle ekstra AES-runde eliminerer differentialtilbageløb mellem sparsomme nøgler og overlappende bytes                                                                                     |
| `129..=512 B`  |               4 | `129..=192 B` bruger 3-bånd hurtigsti; øvrige absorberes i 64B-bånd med skiftende normalrækkefølge og halvbredde slot-udskiftning `i ^ 2`, halsektion behandles ved `end - 128` og `end - 64` og flettes dernæst                                                                                                                                                                  |
| `513..=2048 B` |               8 | Med 128B som skridt, 64B skiftende halvgruppe-absorption, halsektion ved `end - 128` udfører 32B slot-udskiftning `i ^ 2`, flettes til 4 veje via `p_i = F(A_i) ^ A_{i+4}` (`A_i` er tilstand efter absorption i hver vej)                                                                                                                                                        |
| `> 2048 B`     |              16 | I 256B-bånd med skiftende tværgruppe (`lo`/`hi` halvgrupper udskiftes) og normalrækkefølge-absorption, læses altid i stigende adressefølge; `x86` / `x86_64` prefetch'er 768..1152 B forud for L1-cache ved `> 32 KiB`; halsektion `end - 256` udskifter gruppe og absorberer, derefter to-trins foldning (`m_i = F(A_i) ^ A_{i+8}`, dernæst `p_i = F(m_i) ^ m_{i+4}`) til 4 veje |

### Asymmetrisk afslutning og øverste halvside-afledning

4-vejs-tilstand `[l0, l1, l2, l3]` indføres i en asymmetrisk afslutter for at eliminere isomorf kolonne-linjær eliminering og trunceringsdifferentiatorer:

1. Kanal 0 udfører sidste-rund uden kolonneblanding og XOR med kanal 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` enkelt `aese` sparer `aesmc`, `x86` enkelt `aesenclast`).
2. Kanal 1 gennemgår én `F`-rund og udfører 64-bit vektortilføjning med kanal 3, hvorefter byte-vevning af øverste/nederste halvdel: `q1 = zip_u8(F(l1) + l3)`, for at bryde kolonnealignment og XOR-elimination.
3. Kombineret to-gren via aritmetisk Davies-Meyer-feedforward producerer de lavere 128 bit: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256-bit øvre halvdel `hi` aktiveres efter behov via kompileringskonstantgenerik `const HI: bool` (`hash32` / `hash64` / `hash128` har nul kompileringsomkostning ved trimming), og udledes fra `lo`, blandet tilstand `mix` (4-vejs afslutter bruger `q1`, `0..=16 B` bruger `sv`, `17..=32 B` bruger vej 1 output `c`), længdenøgle `lk` og afslutningskonstanter via 3 serielle AES-runder: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Udvidet output og strømkrypto

`hash_xof` og `Stream` bruger `hash256` outputts 32 bytes som rodnøgle `root`:

- Offset `0..32` kopieres eller XOReres direkte fra `root`'s tilsvarende slice, hvilket sikrer bit-for-bit præfikssamsvare med `hash32` / `hash64` / `hash128` / `hash256`.
- Fra byte 32 og frem udføres 3 runder af forenklet AES-CTR i 16-bytes blokke: bloknummeret `blk = (pos - 32) / 16` konstruerer tælleren `(blk, blk.wrapping_mul(M_CTR))`, hvorfra 3 rundnøgler udledes fra `root` og strømkonstanter: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`. Efter 2 runder `F` og 1 runde `FL` afsluttes med XOR med `rk0` som output.
- Hardwarestien beregner parallelt i 8-vejs 128-bit (`aarch64` NEON / `x86_64` AES-NI), 4-vejs 128-bit (32-bit `x86`) eller 4-vejs viddevektorer (`VAES256` med 8 blokke ad gangen, `VAES512` med 16 blokke ad gangen) og understøtter direkte spring til vilkårlig offset.

### Hardware-tilpasning og software-fallback

- Dual-semantik AES-udlevering: kompileringskonstant `AesMode` skelner mellem `PreXor` (`aarch64` native `aese + aesmc` makrofusion og skalar T-table) og `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) XOR-fusionsrækkefølge; varm loop introducerer ingen ekstra XOR-instruktioner.
- Statisk udfoldning og kørselstidspunktsudlevering: med `std` udleveres efter behov til `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` eller skalar T-table; `x86` / `x86_64` med `+aes,+sse2` kompileringsaktivt, `0..=128 B` udfoldes direkte, `> 128 B` opgraderes stadig ved kørselstidspunktsdetektion automatisk til bredere backend.
- Ren softwarevektorisering ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` behandles med 64-byte-justerede 4×1 KiB skalare T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` behandles med stribet opdeling i 4/8 veje, `> 2048 B` roterer 16 tilstande in situ ved at behandle 4 grupper 64B-tilstandsskiver i batches af 32 par stribesæt for at undgå registeroverløb; `>= 64 B` strømudskrivning behandles med 4 parallelle blokke i 3 runder SIMD CTR; baseret på [fearless_simd](https://docs.rs/fearless_simd) med nul platformsbetinget kompilering og distribution, hvor backenden med brede byte-tabeller (NEON `TBL4`, AVX-512, WASM) anvender fulde S-box-tabeller, AVX2 / SSE4.2 anvender tårnformet opslag i det sammensatte felt `GF((2^4)^2)`, og hvis der ikke findes hardware til byteomrokering, falder systemet automatisk tilbage på skalare T-table, hvor resultaterne er bit-for-bit identiske.

### Hash-bord-tilstand og seed-isolation

`IHasher` komprimerer strømmende tilstand til ét 8-bytes `u64`: fastlængde-integers og `0..=64 B` slice-skrivninger bruger 64×64→128-bit foldmultiplikation hurtigsti, `> 64 B` slice-skrivninger falder tilbage til hoved-AES 64-bit sti (128-bit output `finish_u128` udfører en ekstra foldmultiplikation for de øverste 64 bit).

Når `std` er aktiveret, udfører `IBuildHasher::default()` et låsfrit skridt med det gyldne forhold fra en seed-placering initialiseret med den trådlokale `RandomState` og folder resultatet for at udlede en uafhængig seed pr. tabel. Dette modstår hash-flodbølger på tværs af nøgler og tabeller, samtidig med at tilstandsstørrelsen holdes på 8 byte (se [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) for sammenlignende tests).

${ ./bench/detail.md }
