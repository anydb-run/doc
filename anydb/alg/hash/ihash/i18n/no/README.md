# ihash

Et plattformuavhengig ikke-kryptografisk hash-bibliotek basert på AES-rundefunksjonen, med støtte for utvidbar utdata og adresserbar strømchiffer.

I testing på 6 `x86_64`- og `aarch64`-maskiner hadde full-lengde-slicing-gjennomstrømning førsteplass blant de 16 testede algoritmene, og `HashMap` hadde førsteplass blant algoritmene som passet kvalitetskontrollen, mens 32 / 64 / 128 / 256 bit alle med null feil passerte 20 statistiske kvalitetskontrollsett fra [smhasher3](https://crates.io/crates/smhasher3) (ikke kryptografisk bruk, garanterer ikke kryptografisk kollisjonstrygghet).

Vanlige ikke-kryptografiske hasher står ofte overfor to typer ingeniørmessige avveininger:

- Implementasjoner som kun forfølger hastighet for hash-tabeller garanterer ikke konsistente resultater på tvers av arkitekturer.
- Implementasjoner rettet mot spesifikke hardware-instrukssett kan ikke kompileres i WebAssembly eller miljøer uten AES-utvidelser.

`ihash` tilbyr prefiks-konsistente sammendrag på 32 / 64 / 128 / 256 biter, en strømmende nøkkelstrøm med vilkårlig lengde og en 8-byte hashtabelltilstand.

Utdata er bit-for-bit identiske mellom `x86_64`, `x86`, `aarch64`, den innebygde skalar-T-tabell-backuppen ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) og ren CPU-programvarevektorisering ([fearless_simd](https://docs.rs/fearless_simd)). Støtter `#![no_std]` og C ABI-eksport.

${ ./bench/overview.md }

## Bruk

Komplett eksempelkode finnes i [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs). Kjøringskommando:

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

  // Tilstandsbasert hasher og standard-stil HashMap / HashSet.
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

  // Valgfri ren CPU SIMD-fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Kompileringsskonfigurasjon

Det anbefales å aktivere maskinvare-AES og grunnleggende SIMD-funksjoner i `.cargo/config.toml` i rotmappen til prosjektet eller arbeidsområdet:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Hvorfor bør det aktiveres?

- Rust kompileres som standard bare mot laveste felles instruksjonsbaseline; uten `+aes` må maskinvare-AES dispatches via en kjøretidstabell med funksjonspekere, og kompilatoren kan ikke inline det inn i `HashMap`-søkeløkken og kallsteder for korte nøkler `<= 128 B`.
- Når det er aktivert, kan `0..=128 B` inlines direkte på tvers av crates som native AES-instruksjoner; med `std` aktiveres fortsatt `x86_64` automatisk for `> 128 B` via kjøretidsdeteksjon til `AVX + AES`, `AVX2 + VAES` eller `AVX-512F + VAES`.
- Hardware-plassering: Intel Westmere (2010), AMD Bulldozer (2011) og senere `x86_64`, samt dominerende server- og desktop/mobil-`aarch64`-prosessorer, har alle native hardware-AES.
- Miljø uten maskinvare-AES: utelat `rustflags`, så brukes automatisk den innebygde skalare T-tabell-fallbacken; `RISC-V` og `WebAssembly` trenger ingen ekstra konfigurasjon. Hvis du vil ha ren CPU-programvarevektorakselerasjon, kan du aktivere featuren `cpu` og kalle `ihash::cpu`.

## Grensesnitt

### Standardgrensesnitt uten frø

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, implementerer `std::io::Read` når `std` er aktivert
- `IHasher`: `new()`, `finish_u128()`, implementerer `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (under `std` et tilfeldig, uavhengig frø per tråd; under `no_std` fallback-frø `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (leveres basert på `hashbrown` når `std` er aktivert, med støtte for `new()` og `with_capacity(cap)`)

### Eksplisitt frø-modul

Når et fast `u64`-frø sendes inn, kall den tilsvarende funksjonen under `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (avledet fra `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (de to siste krever `std`)

### Ren software-reserve og C-grensesnitt

- `ihash::cpu` (krever featuren `cpu`): speiler alle funksjoner i rotmodulen, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (krever `std`, deler rotmodulens `HashMapExt` / `HashSetExt`) og undermodulen `cpu::seed`, og tilbyr for frie funksjoner, `Stream`, `IHasher`, `IBuildHasher` og konstruksjon av samlinger med frø inngangspunktene `*_with_level`, `with_level` og `from_root_with_level` som angir en bestemt `fearless_simd::Level`.
- `ihash::c` (krever funksjonen `c`): Eksporterer C ABI-symboler som samsvarer med hodefilen [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` og tilhørende `*_seed`-inngangspunkter). Bygging av statisk bibliotek: `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Funksjonssvitsjer

- `std` (aktivert som standard): aktiverer `HashMap` / `HashSet`, kjøretidsinstruksjonsdispatche, `std::io::Read` og tilfeldig hashtabellfrø per tråd. Når det slås av, er man i et `#![no_std]`-miljø.
- `cpu`: Aktiverer `ihash::cpu` ren programvare AES + SIMD-fallback-implementasjon.
- `c`: Eksporterer stable C ABI-symboler fra `ihash::c`.

## Utvidet utdata og adresserbar strøm

### Prefikssamsvar og tilfeldig posisjonering

Tradisjonell hashing returnerer bare heltall med fast lengde; når man trenger flere pseudorandom bytes, må man ofte tilføye salt og regne på nytt. `ihash` utvider utdataene til en byte-strøm av vilkårlig lengde:

- Prefiksene er bit-for-bit like: `hash32`, `hash64`, `hash128` og `hash256` er bit-for-bit like med de første henholdsvis 4, 8, 16 og 32 bytene av `hash_xof` og `Stream`-utdataene; flere digestbredder for samme input kan dermed kuttes ut på én gang uten omberegning.
- Konstanttids-posisjonering: `Stream::seek(pos)` beregner direkte nøkkelstrømmen for en vilkårlig byteoffset etter blokknummer, eller dekrypterer med in-place XOR, uten å generere foregående bytes sekvensielt.

### Bruksscenarier

- Utlede flere parametergrupper fra én digest: beregn `hash256` eller les `hash_xof` én gang, og del ut flere indekser for Bloom-filter, vekttabeller eller initialiseringsvektorer.
- Strømobfuskering i skiver og samtidige lesinger: flere tråder holder samme 256-biters rotnode og `seek`er til hver sin offset og kjører `xor_keystream` parallelt.
- Deterministisk lasttesting og korpusgenerering: generer GB-skala reproduserbare pseudorandom payloads strømmende via `Stream`, uten forhåndstildeling av hele minneblokker.

`Stream` er beregnet på høyhastighets, ikke-kryptografisk strømobfuskering; når man trenger kryptografisk konfidensialitet og angrepsmotstandsgarantier, bør standard kryptografiske verktøysett brukes.

## Sammenligning av valg

Ved typevalg må man, i tillegg til gjennomstrømning, også vurdere utdatabitbredde, konsistens på tvers av plattformer og strukturstørrelse.

### Utdata-bitbredde og strømmende utvidelse

| Algoritme | Utdata-bredde       | Utvidet utdata | Tilfeldig tilgang i utdatastrøm |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Støttet        | Støttet                         |
| gxhash    | 32 / 64 / 128       | Ikke støttet   | Ikke støttet                    |
| lanehash  | 64 / 128            | Ikke støttet   | Ikke støttet                    |
| xxh3      | 64 / 128            | Ikke støttet   | Ikke støttet                    |
| foldhash  | 64                  | Ikke støttet   | Ikke støttet                    |
| ahash     | 64                  | Ikke støttet   | Ikke støttet                    |
| fxhash    | 32 / 64             | Ikke støttet   | Ikke støttet                    |

32 / 64 biter passer for minnehashtabeller og shard-modulo; for vedvarende innholdsadressering, innholdsbasert deduplisering av blokker eller caching av milliarder av objekter anbefales 128 / 256 biter.

`ihash` trimmer rundene i den høye halvdelen med kompileringstidskonstante generiske parametere; kall med korte digester har null ekstra rundeoverhead.

### Tverrplattform-konsistens og kjøreomgivelser

| Algoritme | Konsistent tvers over plattformer                    | Uten maskinvare-AES-nedgradering | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Maskinvare / programvare / skalar                    | Støttet                          | Støttet      |
| gxhash    | Konsistent mellom maskinvarer med samme hovedversjon | Kompilering feiler               | Støttet      |
| lanehash  | Konsistent tvers over plattformer                    | Støttet                          | Støttet      |
| xxh3      | Konsistent tvers over plattformer                    | Støttet                          | Støttet      |
| foldhash  | Ikke garantert                                       | Støttet                          | Støttet      |
| ahash     | Ikke garantert                                       | Støttet                          | Støttet      |
| fxhash    | Ikke garantert                                       | Støttet                          | Støttet      |

`foldhash`, `ahash` og `fxhash` er beregnet på hashtabeller i én prosess og garanterer ikke like digester på tvers av arkitekturer; vedvarende indeksverifisering og cache-sharding på tvers av enheter krever bit-for-bit likhet på tvers av plattformer.

### Tilstandsstørrelse og hasjtabell-overhoder

Følgende er strukturstorrelsen for strømmingshasjere og tabell-frø-tilstand i 64-bit mål for hvert bibliotek (i bytes; `ahash` har 32 bytes for strømmetilstand ved programvare-fallback, 48 bytes ved aktivert `x86_64` AES-NI; `xxh3` stiger til 216 og 576 bytes for konstruktør og strømmetilstand ved tilpasset frø/nøkler):

| Algoritme | Strømtilstand | Tabellfrø-tilstand |
| -------- | -------: | ---------: |
| ihash     |             8 |                  8 |
| gxhash    |            16 |                 16 |
| lanehash  |            48 |                 24 |
| xxh3      |           384 |                  0 |
| foldhash  |            48 |                  8 |
| ahash     |            32 |                 32 |
| fxhash    |             8 |                  0 |
| std       |            72 |                 16 |

`IBuildHasher` og `IHasher` bruker bare 8 byte; når man vedlikeholder mange små tabeller, blir minnebruken til metadata lavere, og den hete banen kan holdes direkte i et enkelt 64-biters generelt register.

${ ./bench/quality.md }

## Designprinsipper

`ihash` kombinerer [gxhash](https://docs.rs/gxhash) sin enkeltinstruksjons-AES-rundefunksjonsdiffusjon, [lanehash](https://crates.io/crates/lanehash) sine flerveis parallelle striper og [foldhash](https://docs.rs/foldhash) sin enkeltregisters tilstandsfolding, og sikrer at hver 16-byte input gjennomgår minst én AES-tilstandstransformasjon.

Ved kompilering genereres alle rundekonstanter og 16 sett med initialnøkler fra et fast hovedfrø via `SplitMix64` og pakkes i den 64-byte-justerte skrivebeskyttede konstanttabellen `TBL`; for den frøløse hurtigbanen forhåndsutvider `TBL` `sv0 = F(fin_li[6])` og forhånds-XOR-er nøkkelen `lane_sv0_li[i] = lane_li[i] ^ sv0`, slik at frøutvidelsen ved hvert kall spares.

Nedenfor betegner `F(x) = MixColumns(ShiftRows(SubBytes(x)))` en full nøkkelløs AES-runde, `FL(x) = ShiftRows(SubBytes(x))` den siste AES-runden uten kolonnemiksing, `+` betegner wrap-around-vektoraddisjon av to 64-bits kanaler `u64x2::wrapping_add`, og den firekolonners broadcast-lengdenøkkelen skrives `lk = [len32; 4]` (når `> 2048 B`, foldes de høye 32 bitene til `(len as u32) ^ ((len >> 32) as u32)`).

### Gradert absorpsjon

| Lengeldegang   | Parallele baner | Absorpsjons- og blandingssstruktur                                                                                                                                                                                                                                                                                                                                                                     |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |               1 | `16 B` helblokklast, `8..=15 B` dobbel 8B ved start og slutt, `4..=7 B` dobbel 4B ved start og slutt, `1..=3 B` sampling `[0, len >> 1, len - 1]`, `0 B` nullvektor; med frø utvikles først `sv = F([seed, seed] ^ c)`, deretter `u = F(F(b ^ sv) ^ lk)`, og forfeed-utdata `lo = F(u) + u`                                                                                                            |
| `17..=32 B`    |               2 | To parallelle baner absorberer de første og siste 16B hver, gir `a = F(b0 ^ k0)` og `c = F(b1 ^ k1)`, bane 0 blandes først med `lk` gjennom én runde `F` før den slås sammen med bane 1: `u = F(F(a ^ lk) ^ c)`, forfeed-utdata `lo = F(u) + u`                                                                                                                                                        |
| `33..=64 B`    |               4 | Fire parallelle baner absorberer de første og siste 32B hver (`[ptr, ptr+16, end-32, end-16]`), gir `l_i = F(b_i ^ key_i)`, går inn i 4-banes asymmetrisk terminator                                                                                                                                                                                                                                   |
| `65..=128 B`   |               4 | Første runde fire parallelle baner absorberer de første 64B `head[0..4]`, neste runde bane `i` bruker symmetrisk slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) som inndata til én runde `F`, ingen ekstra AES-runder eliminerer sparsom nøkkel og overlappende byte-differensutnulling                                                                                                          |
| `129..=512 B`  |               4 | `129..=192 B` går 3-stripe raske sti; resten absorberes i 64B-striper med skiftende rett sekvens og halvbreddeslot `i ^ 2`, segment på slutten behandler `end - 128` og `end - 64` før fusjon                                                                                                                                                                                                          |
| `513..=2048 B` |               8 | Med 128B som steg, 64B skiftende halvgrupper absorpsjon, segment på slutten gjør 32B slotbytte `i ^ 2` ved `end - 128`, samles til 4 baner etter `p_i = F(A_i) ^ A_{i+4}` (`A_i` er tilstanden etter absorpsjon i hver bane)                                                                                                                                                                           |
| `> 2048 B`     |              16 | I 256B-striper med skiftende tverrgjennomgående grupper (`lo`/`hi` bytter halvgrupper) og rett sekvensabsorpsjon, leser alltid i økende adresserekkefølge; `x86` / `x86_64` prefetcher L1-cache 768..1152 B i forveien ved `> 32 KiB`; segment på slutten `end - 256` bytter gruppe og absorberer før to-trinns foldning (`m_i = F(A_i) ^ A_{i+8}`, deretter `p_i = F(m_i) ^ m_{i+4}`) ned til 4 baner |

### Asymmetrisk finalisering og utledning av høye biter

Den 4-veis tilstanden `[l0, l1, l2, l3]` går inn i en asymmetrisk finalizer som eliminerer lineær eliminering i isomorfe kolonner og trunkeringsdistinguishers:

1. Kanal 0 utfører den siste runden uten kolonnemiksing og XOR-es med kanal 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` bruker én `aese` og sparer `aesmc`, `x86` bruker én `aesenclast`).
2. Kanal 1 går gjennom én runde `F` og utfører deretter 64-bits vektoraddisjon med kanal 3 før høy- og lavhalvdelen bytes-interleaves: `q1 = zip_u8(F(l1) + l3)`, noe som bryter opp kolonnejustering og XOR-oppheving.
3. De to grenene slås sammen og gir de lave 128 bitene via aritmetisk Davies-Meyer feed-forward: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Den 256-bits høye halvdelen `hi` aktiveres ved behov med den kompileringstidskonstante generiske parameteren `const HI: bool` (`hash32` / `hash64` / `hash128` trimmes uten overhead ved kompilering), og utledes fra `lo`, den blandede tilstanden `mix` (4-veis finalisering bruker `q1`, `0..=16 B` bruker `sv`, `17..=32 B` bruker bane 1-utdataene `c`), lengdenøkkelen `lk` og finaliseringskonstanter gjennom 3 serielle AES-runder: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Utvidbar utdata og strømchiffer

`hash_xof` og `Stream` bruker de 32 bytene fra `hash256`-utdataene som rotnoden `root`:

- Offset `0..32` kopierer eller XOR-er direkte den tilsvarende slicen av `root`, og sikrer dermed bit-for-bit prefikssamsvar med `hash32` / `hash64` / `hash128` / `hash256`.
- Fra byte 32 og utover kjøres 3 runder forenklet AES-CTR i 16-bytes blokker: blokknummer `blk = (pos - 32) / 16` konstruerer telleren `(blk, blk.wrapping_mul(M_CTR))`, der 3 sett med rundenøkler utledes fra `root` og strømkonstanter: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, og etter 2 runder `F` og 1 runde `FL` avsluttes med ende-XOR av `rk0` som utdata.
- Hardware-stien beregnes parallelt med 8-veis 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4-veis 128 bit (32-biters `x86`) eller 4-veis bred vektor (`VAES256` 8 blokker per gang, `VAES512` 16 blokker per gang), og støtter direkte vilkårlig forskyvingssprang.

### Maskinvaretilpasning og programvarefallback

- To-semantisk AES-fusjon: ved kompilering skiller `AesMode` mellom XOR-fusjonsrekkefølgen `PreXor` (`aarch64` native `aese + aesmc` makrofusjon og skalar T-tabell) og `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`); den hete løkken introduserer ingen ekstra XOR-instruksjoner.
- Statisk inlining og kjøretidsdispatche: under `std` dispatches det etter behov til `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` eller skalar T-tabell; når `x86` / `x86_64` kompileres med `+aes,+sse2`, inlines `0..=128 B` direkte, mens `> 128 B` fortsatt automatisk oppgraderes til en bredere backend via kjøretidsdeteksjon.
- Ren programvarevektorisering ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` bruker 64-byte-justert 4×1 KiB skalar-T-tabell ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` bruker 4/8-veits båndinndeling, `> 2048 B` roterer 16-veistater in situ ved å behandle 4 grupper 64B-statusflater i partier à 32 grupper med dobbelt bånd for å eliminere registeroverløp; `>= 64 B` strømutskrift bruker 4 parallelle blokker med 3 runder SIMD CTR; basert på [fearless_simd](https://docs.rs/fearless_simd) med null plattformavhengig kondensalkompilering/dispatch, bred-byte tabellsøk-backend (NEON `TBL4`, AVX-512, WASM) bruker full S-box-tabell, AVX2 / SSE4.2 bruker `GF((2^4)^2)` sammensatt kropp tårnformet tabellsøk, ved fravær av maskinvare byte-shuffle tilbakestilles automatisk til skalar-T-tabell, resultater er bit-for-bit identiske.

### Hashtabelltilstand og frøisolering

`IHasher` komprimerer strømtilstanden til én enkelt 8-byte `u64`: skriving av heltall med fast lengde og slicer `0..=64 B` går via hurtigbanen med 64×64->128-bits folding multiplikasjon, mens skriving av slicer `> 64 B` faller tilbake til hoved-AES-64-bitsbanen (128-bits utdata `finish_u128` gjør nok en folding multiplikasjon på tilstanden for å generere de høye 64 bitene).

Når `std` er aktivert, utfører `IBuildHasher::default()` låsfri gyllen-forhold-stepping fra seed-slott initialisert fra trådlagret `RandomState` og folder avledet uavhengig seed per tabell, motstår samtidig hash-flom på tvers av nøkler/tabeller ved å opprettholde 8-bytes statusvolum (sammenligningstester: [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
