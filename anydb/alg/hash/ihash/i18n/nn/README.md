# ihash

Krossplattform-hashbibliotek utan kryptografi basert på AES-rundefunksjonar, med støtte for utvida utdata og adresserbar strømkisme.

I praktiske testar på 6 `x86_64`- og `aarch64`-maskiner låg gjennomsetjinga ved fulllengd-skjotel høgast av dei 16 testa algoritmene, `HashMap` låg høgast blant algoritmene som passa kvalitetsprøvinga, og 32 / 64 / 128 / 256 bitar alle passa med null feil gjennom [smhasher3](https://crates.io/crates/smhasher3) sine 20 statistiske kvalitetsprøvar (ikkje kryptografisk bruk, gjev ikkje kryptografisk kollisjonstryggleik).

Generell ikkje-kryptografisk hashing står ofte overfor to typar ingeniørmessige avvegingar:

- Implementeringar som berre optimaliserer hastigheten for hash-tabell, garanterer ikkje konsistente resultat mellom arkitekturar.
- Implementeringar retta mot hardware-instruksjonssett kan ikkje kompilerast i WebAssembly eller miljø utan AES-utvidingar.

`ihash` tilbyr prefikskonsistente samandrag på 32 / 64 / 128 / 256 bit, ein straumande nøkkelstraum av vilkårleg lengd og ein 8-byte hashtabelltilstand.

Utdata er bitvis identiske mellom `x86_64`, `x86`, `aarch64`, den innebygde skalar T-table-bakgrunnsløysinga ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) og rein programvarebasert CPU-vektorisering ([fearless_simd](https://docs.rs/fearless_simd)), med støtte for `#![no_std]` og eksport via C ABI.

${ ./bench/overview.md }

## Bruk

Den fullstendige eksempelkoden finst i [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs). Køyrekommando:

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

  // Standard-API utan frø (deterministisk og bit-eksakt på tvers av x86_64, aarch64 og rein CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Hash med utvidbar output (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Søkbar straumchiffer (standardnøkkel utan frø eller nøkkelstraum med frø).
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

### Kompileringsoppsett

Det anbefales å aktivere hardware AES og grunnleggende SIMD-funksjonar i `.cargo/config.toml` i rotmappen til prosjektet eller arbeidsområdet:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Kvifor må ein slå på det?

- Rust kjempler som standard berre mot den lågste felles instruksjonsbasen. Utan `+aes` krev maskinell AES funksjonspunktar-tabell-distribusjon i køyringa, og kompileren klarer ikkje å inline-e det i `HashMap`-forsøksløypane og i kallsstader for korte nøklar `<= 128 B`.
- Når det er slått på, kan `0..=128 B` inline-e direkte tvers over crate-ane som native AES-instruksjonar; med `std` aktivert oppgraderer `x86_64` for `> 128 B` automatisk via køyretidsdetektering til `AVX + AES`, `AVX2 + VAES` eller `AVX-512F + VAES`.
- Utbreiing av maskinvare: Intel Westmere (2010), AMD Bulldozer (2011) og seinare `x86_64`, samt vanlege server- og skrivebords-/mobile `aarch64`-prosessorar, har alle innebygd maskinvare-AES.
- Miljø utan maskinell AES: Utelat `rustflags` og det går automatisk via den innsynlege skalar T-tabell-nedfellaren; `RISC-V` og `WebAssembly` krev ikkje ekstra konfigurasjon. For rein CPU-softvarevhaakselerasjon kan du slå på eigenskapen `cpu` og kalle `ihash::cpu`.

## Grensesnitt

### Standardgrensesnitt utan frø

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, implementerer `std::io::Read` når `std` er slått på
- `IHasher`: `new()`, `finish_u128()`, implementerer `core::hash::Hasher`
- `IBuildHasher`：`new()`、`default()`（med `std` får kvar tråd eit tilfeldig, uavhengig frø, medan `no_std` fell tilbake på frøet `0`）
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt` og `HashSetExt` (tilgjengelege når `std` er aktivert; basert på `hashbrown` med støtte for `new()` og `with_capacity(cap)`)

### Modul med eksplisitt frø

Når du gjev ein fast `u64`-frø, kall den tilsverande funksjonen under `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (avleidd frå `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (to siste krev `std`)

### Rein programvarereserve og C-grensesnitt

- `ihash::cpu` (krev eigenskap `cpu`): speglar alle funksjonar i rotmodulen, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (krev `std`; deler rotmodulens `HashMapExt` / `HashSetExt`) og `cpu::seed`-undermodulen. Gir `*_with_level`, `with_level` og `from_root_with_level`-inngangar som spesifiserer `fearless_simd::Level` for frie funksjonar, `Stream`, `IHasher`, `IBuildHasher` og frøsett samansetjing.
- `ihash::c` (krev funksjonen `c`): Eksporterer C ABI-symbol som samsvarar med hodefila [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` og dei tilhøyrande `*_seed`-inngangspunkta). Ein kan byggje eit statisk bibliotek med `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Funksjonsbrytarar

- `std` (standard slått på): aktiverer `HashMap` / `HashSet`, køyrastidens instruksjonssett-distribusjon, `std::io::Read` og tilfeldig hashtabellfrø per tråd. Med slått av finn du deg i eit `#![no_std]`-miljø.
- `cpu`: Slår på rein programvare AES + SIMD fallbak-implementasjon i `ihash::cpu`.
- `c`: Eksporterer stabile C ABI-symbol frå `ihash::c`.

## Utvida utdata og adresserbar straum

### Prefiksidentitet og vilkårleg posisjonering

Konvensjonell hasj gjev berre attende fastlengd heiltal; når du treng fleire pseudotilfeldige byte må du ofte salte og rekne på ny. `ihash` utvidar utdata til ein byte-strøm av vilkårleg lengd:

- Prefiks bit-for-bit identisk: `hash32`, `hash64`, `hash128`, `hash256` er bit-for-bit identiske med dei første 4, 8, 16, 32 byttena i `hash_xof`- og `Stream`-utdata. Flere breiddar av hasj av same inngang kan klippast ut på ein gong utan nyberekning.
- Konstant tid for posisjonering: `Stream::seek(pos)` reknar direkte ut nøkkelstrømen for vilkårleg byteavstand eller utfører innsituasjon XOR-avkoding basert på blokknummer, utan å måtte generere føregåande byte i sekvens.

### Bruksområde

- Éin hasj gjev fleire parametrar: Rekn ut `hash256` eller les `hash_xof` ein gong og kutte ut fleire indeksgrupper, vekttabellar eller initieringsvektorar for Bloom-filter.
- Delingsvis strømforsikring og samstundes lesing: Fleire trådar med same 256-bitars rot-nødde `seek` til kvar si avstand og utfører `xor_keystream` samstundes.
- Deterministisk belastning og korpusgenerering: Generer GB-større reproducererbare pseudotilfeldige last via `Stream` i strømformat, utan å behøve å forutlagra heile minneblokkar.

`Stream` er tiltenkt høg hastig, ikkje-kryptografisk strømforsikring; ved behov for kryptografisk hemlegheit og angrip-motstand burde du velje standard kryptografiske pakk.

## Samanlikning ved val

Ved val av løysing må ein, i tillegg til gjennomstrøyming, òg vurdere utgangsbitbreidd, konsistens på tvers av plattformer og storleiken på strukturen.

### Utdata-bitbreidd og straumutviding

| Algoritme | Utgangsbreidde      | Utvida utgang | Tilfeldig posisjonering av utgangsstraum |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Støtta        | Støtta                                   |
| gxhash    | 32 / 64 / 128       | Ikkje støtta  | Ikkje støtta                             |
| lanehash  | 64 / 128            | Ikkje støtta  | Ikkje støtta                             |
| xxh3      | 64 / 128            | Ikkje støtta  | Ikkje støtta                             |
| foldhash  | 64                  | Ikkje støtta  | Ikkje støtta                             |
| ahash     | 64                  | Ikkje støtta  | Ikkje støtta                             |
| fxhash    | 32 / 64             | Ikkje støtta  | Ikkje støtta                             |

32 / 64 bitar egna seg til minnehashtabellar og deling modulo. Ved permanent innehaldsadressering, innehaldsblokk-deduplisering eller milliardskala objektpakning bør ein velje 128 / 256 bitar.

`ihash` brukar kompilteringsfasens konstante generiske til å kutte ut høgste halvparti-rundar; kortare hasjkall har null ekstra rundekostnad.

### Plattformuavhengig konsistens og køyremiljø

| Algoritme | Plattformuavhengig                               | Utan hardvare AES-reserve | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardvare / mjukvare / skalar                     | Støtta                    | Støtta       |
| gxhash    | Konsistent mellom hardvarer av same hovudversjon | Kompilering mislykkast    | Støtta       |
| lanehash  | Plattformuavhengig                               | Støtta                    | Støtta       |
| xxh3      | Plattformuavhengig                               | Støtta                    | Støtta       |
| foldhash  | Ikkje garantert                                  | Støtta                    | Støtta       |
| ahash     | Ikkje garantert                                  | Støtta                    | Støtta       |
| fxhash    | Ikkje garantert                                  | Støtta                    | Støtta       |

`foldhash`, `ahash` og `fxhash` er retta mot einprosess minnehashtabellar og garanterer ikkje at hasjar er like på tvers av arkitekturar. Permanent indeksverifisering og krossplattform-pakning krev bit-for-bit konsistens.

### Tilstandsvolum og hash-tabellkostnad

Nedanfor er storleiken på strukturane til straumhasharane og tabellfrøtilstandane i kvart bibliotek på 64-bit mål (i byte; straumtilstanden til `ahash` er 32 byte ved programvare-fallback og 48 byte med `x86_64` maskinvare-AES aktivert; med eigen frø/nøkkel stig konstruktøren og straumtilstanden til `xxh3` til respektive 216 og 576 byte):

| Algoritme | Straumstatus | Tabellfrøstatus |
| -------- | -------: | ---------: |
| ihash     |            8 |               8 |
| gxhash    |           16 |              16 |
| lanehash  |           48 |              24 |
| xxh3      |          384 |               0 |
| foldhash  |           48 |               8 |
| ahash     |           32 |              32 |
| fxhash    |            8 |               0 |
| std       |           72 |              16 |

Både `IBuildHasher` og `IHasher` tek berre 8 byte, noko som gir lågare metadataminnebruk ved vedlikehald av store mengder små tabellar, og varmpassene kan halde seg i eitt enkelt 64-bitars generell formår.

${ ./bench/quality.md }

## Designprinsipp

`ihash` kombinerer [gxhash](https://docs.rs/gxhash) sin enkeltinstruksjon AES-rundefunksjonsspredning, [lanehash](https://crates.io/crates/lanehash) sin fleirlei parallelle stripe og [foldhash](https://docs.rs/foldhash) sin enkeltformår-tilstandsfald, og sikrar at kvar 16-byte inngang får i det minste ein AES-tilstandsomforming.

Ved kompilteringsfasen genererer ein fast hovudfrø via `SplitMix64` alle rundkonstanter og 16 veg initialnøklar, pakka i ein 64-byte justert berreles konstanttabell `TBL`; for den frøfrie hurtigpass er `TBL` forututvikla med `sv0 = F(fin_li[6])` og for-XOR-nøklar `lane_sv0_li[i] = lane_li[i] ^ sv0`, som sparer frøutvikling ved kvart kall.

I det følgjande notasjonen er `F(x) = MixColumns(ShiftRows(SubBytes(x)))` ein full stamnøkløs AES-runde, `FL(x) = ShiftRows(SubBytes(x))` er den avsluttande AES-runda utan kolonnemixing, `+` betyr rullande vektoraddisjon for to 64-bitars kanalane `u64x2::wrapping_add`, og firekolonne-bredde-lengdenøkkelen skrivast `lk = [len32; 4]` (for `> 2048 B` faldar dei øvste 32 bitene til `(len as u32) ^ ((len >> 32) as u32)`).

### Stegvis absorpsjon

| Lengdeklasse   | Samtidige vegar | Absorpsjons- og blandingsstruktur                                                                                                                                                                                                                                                                                                                                            |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |               1 | `16 B` heil blokkladning, `8..=15 B` fyrste og siste 8B-par, `4..=7 B` fyrste og siste 4B-par, `1..=3 B` utval `[0, len >> 1, len - 1]`, `0 B` nullvektor; med frø først utbreidd `sv = F([seed, seed] ^ c)`, rekn `u = F(F(b ^ sv) ^ lk)`, deretter frammatningsutgang `lo = F(u) + u`                                                                                      |
| `17..=32 B`    |               2 | To samtidige vegar absorberer fyrste og siste 16B og gjev `a = F(b0 ^ k0)` og `c = F(b1 ^ k1)`, veg 0 blandar inn `lk` først og etter eitt `F`-runde slår saman med veg 1: `u = F(F(a ^ lk) ^ c)`, frammatningsutgang `lo = F(u) + u`                                                                                                                                        |
| `33..=64 B`    |               4 | Fire samtidige vegar absorberer fyrste og siste 32B kvar (`[ptr, ptr+16, end-32, end-16]`) og gjev `l_i = F(b_i ^ key_i)`, går inn i 4-veg asymmetrisk avsluttar                                                                                                                                                                                                             |
| `65..=128 B`   |               4 | Første runde fire vegar absorberer fyrste 64B `head[0..4]`, neste runde veg `i` tek symmetrisk slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) som inngang og absorberer eitt `F`-runde, ingen ekstra AES-runde eliminerer sparsame nøklar og overlappingsbyte-differenskansellering                                                                                    |
| `129..=512 B`  |               4 | `129..=192 B` går 3-strikt rask veg; resten absorberer 64B-striktar i vekselsvis normal rekkjefølgje og halvbreidd slotbytte `i ^ 2`, sluttdel handterer `end - 128` og `end - 64` før samanslåing                                                                                                                                                                           |
| `513..=2048 B` |               8 | Med 128B som steg, 64B vekselsvis halvgruppe absorpsjon, sluttdel gjer 32B slotbytte `i ^ 2` ved `end - 128`, samanslåing til 4 vegar etter `p_i = F(A_i) ^ A_{i+4}` (`A_i` er statusen kvar veg etter absorpsjon)                                                                                                                                                           |
| `> 2048 B`     |              16 | Med 256B-striktar vekselsvis kryssgruppe (utveksle `lo`/`hi` halvgrupper) og normal rekkjefølgje absorpsjon, alltid lesa i aukande adresseordre; `x86` / `x86_64` ved `> 32 KiB` forhandslastar 768..1152 B L1-kasjeførelasting; sluttdel `end - 256` gruppebytte absorpsjon før to-trinns falding (`m_i = F(A_i) ^ A_{i+8}`, deretter `p_i = F(m_i) ^ m_{i+4}`) til 4 vegar |

### Asymmetrisk avslutt og høgste halvparti-derivasjon

4 vegar tilstand `[l0, l1, l2, l3]` går inn i asymmetrisk avsluttar for å fjerne isotrop kolonne lineær eliminering og avkuttadifferanse:

1. Kanal 0 utførstamnøkløslaus avsluttande runde og XOR med kanal 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` einskild `aese` sparer `aesmc`; `x86` einskild `aesenclast`).
2. Kanal 1 gjennom ei `F`-runde deretter 64-bitars vektoraddisjon med kanal 3 og deretter bytevekling av høgste og lågste halvparti: `q1 = zip_u8(F(l1) + l3)`, bryt kolonnisamansvar og XOR-kanseller.
3. Samanslåing av to vegar gjennom aritmetisk Davies-Meyer føretid ut dei lågaste 128 bitene: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Den øvre halvdelen `hi` i 256 bitar blir aktivert ved behov gjennom den generiske konstanten `const HI: bool` på kompileringstidspunktet (`hash32` / `hash64` / `hash128` blir kutta bort utan køystnad på kompileringstidspunktet), og utleidd gjennom tre serielle AES-rundar frå `lo`, blandetilstanden `mix` (ved firevegsavslutning blir `q1` teken, for `0..=16 B` blir `sv` teken, og for `17..=32 B` blir den første utgangen `c` teken), lengdenøkkelen `lk` og avslutningskonstantane: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Utvida utdata og strømkisme

`hash_xof` og `Stream` bruker dei 32 byttena i `hash256` utdata som rot-nødde `root`:

- Avstand `0..32` kopier direkte eller XOR `root` sin tilhøyrande skive, noko som sikrar prefiksidentitet med `hash32` / `hash64` / `hash128` / `hash256`.
- Frå byte 32 og vidare køyrer ein 3 runder forenkla AES-CTR i 16-byte-blokkar: blokknummeret `blk = (pos - 32) / 16` konstruerer teljaren `(blk, blk.wrapping_mul(M_CTR))`, frå `root` og straumkonstantane utleiast 3 grupper rundnøkklar `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; etter 2 runder `F` og 1 runde `FL` avsluttast med endeleg XOR av `rk0` som utdata.
- Hardvarevegen reknar paralellt med 8 vegar 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 vegar 128 bit (32-bitars `x86`) eller 4 vegar breie vektorar (`VAES256` med 8 blokkar per gang, `VAES512` med 16 blokkar per gang), og støttar direkte hopp til vilkårleg forskyving.

### Maskinell tilpassing og programvarenedfellar

- To-semantikk AES-samanbinding: Ved kompiltering skil `AesMode` mellom `PreXor` (`aarch64` native `aese + aesmc` makrosamanslåing og skalar T-tabell) og `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) XOR-samanbindingsrekkjefølgd; varmløypene får ikkje ekstra XOR-instruksjonar.
- Statisk inlin og køyretidsdistribusjon: Med `std` distribuerast etter behov til `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` eller skalar T-tabell; `x86` / `x86_64` med `+aes,+sse2` slått på ved kompiltering, `0..=128 B` inline-e direkte, `> 128 B` oppgraderast automatisk via køyretidsdetektering til breiare bakende.
- Rein programvarebasert vektorisering ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): For `<= 128 B` nyttast ein 64-byte-justert skalar T-table på 4×1 KiB ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); for `129..=2048 B` nyttast stripe-blokkdeling i 4/8 veg; for `> 2048 B` roterer ein 16-veg tilstand på staden ved å behandle 32 grupper i tostripeformat per batch, kvar batch over 4 tilstandssnitt på 64 B, for å eliminere registeroverflyt; for strømande utskrifter på `>= 64 B` nyttast 4 parallelle blokker over 3 SIMD-CTR-rundar. Plattformuavhengig distribusjon med null vilkårlig kompileringsbetinging via [fearless_simd](https://docs.rs/fearless_simd): tabellsøks-tilbakeendar for breie byte (NEON `TBL4`, AVX-512, WASM) nyttar heile S-box-tabellen; AVX2/SSE4.2 nyttar tårnforma tabellsøk i det sammansette kroppen `GF((2^4)^2)`; utan maskinvarebasert byteomstilling går ein automatisk tilbake til skalar T-table, og resultatet er bitvis identisk.

### Hashtabelltilstand og frøisolering

`IHasher` komprimerer strømtilstand til éin 8-byte `u64`: fastlengd heiltal og `0..=64 B` skiveinnskriving går via 64×64→128-bitars fald-multiplikasjon hurtigpass; `> 64 B` skiveinnskriving fell attende til hovud AES 64-bitars veg (128-bitars utdata `finish_u128` faldar tilstanden ein gong til for å generere høgste 64 bitar).

Når `std` er aktivert, hentar `IBuildHasher::default()` frå ein trådlokalt `RandomState`-initiert seed-pute, utfører låsfritt steg med det gylne snittet og kombinert dette for å avleie ein uavhengig seed per tabell, slik at ein verner mot hashflom på tvers av nøklar og tabellar, samstundes som tilstandsstorleiken heldt på 8 byte (sjå kontrolltest i [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
