# ihash

Icke-kryptografiskt kryssplattformshashbibliotek baserat på AES-rundfunktioner, med stöd för utökad utdata och adresserbar strömkryptering.

I verkliga tester på 6 värddatorer med `x86_64` och `aarch64` låg genomströmningen för fullängdsskivor först bland de 16 testade algoritmerna, `HashMap` låg först bland de algoritmer som klarade kvalitetstestet, och 32 / 64 / 128 / 256 bitar klarade alla 20 uppsättningar statistiska kvalitetstester i [smhasher3](https://crates.io/crates/smhasher3) utan ett enda fel (för icke-kryptografiskt bruk, ger ingen kryptografisk kollisionsresistensgaranti).

Generella icke-kryptografiska hashfunktioner möter ofta två typer av tekniska avvägningar:

- Implementationer som enbart fokuserar på hashtabellhastighet garanterar inte arkitekturkonsistens i resultaten.
- Implementationer som enbart riktar sig mot hårdvaruinstruktioner kan inte kompileras i WebAssembly eller i miljöer utan AES-utvidgning.

`ihash` tillhandahåller 32 / 64 / 128 / 256-bitars prefixkonsistenta sammandrag, strömmande nyckelströmmar av valfri längd samt 8-byte hashtabellstillstånd.

Outputen är bitvis identisk mellan `x86_64`, `x86`, `aarch64`, den inbyggda skalära T-tabellreserven ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) och ren CPU-programvarubaserad vektorisering ([fearless_simd](https://docs.rs/fearless_simd)), och stöder `#![no_std]` samt C ABI-export.

${ ./bench/overview.md }

## Användning

Se den fullständiga exempelkoden i [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs). Körningskommando:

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

  // Fröfritt standard-API (deterministiskt & bit-exakt över x86_64, aarch64 och ren CPU).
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

  // Sökbart strömförkryptering (standardfrökrypterad nyckel eller fröseedad nyckelström).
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

### Kompileringskonfiguration

Rekommendera att aktivera hårdvaru-AES och grundläggande SIMD-funktioner i `.cargo/config.toml` i projektets eller arbetsytans rotkatalog:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Varför ska det aktiveras?

- Rust kompilar som standard endast mot den lägsta gemensamma instruktionsbaslinjen. Utan `+aes` kräver hårdvaru-AES dispatch via en körtidsfunktionspekartabell och kompilatorn kan inte inlinja det i `HashMap`-sökningsloopar eller anropspunkter för korta nycklar `<= 128 B`.
- När aktiverat kan `0..=128 B` inlinas direkt som inativa AES-instruktioner mellan crate-gränser; med `std` aktiverat uppgraderas `x86_64` automatiskt för `> 128 B` via körtidsdetektering till `AVX + AES`, `AVX2 + VAES` eller `AVX-512F + VAES`.
- Hårdvaruutbredning: Intel Westmere (2010), AMD Bulldozer (2011) och senare `x86_64`, samt vanliga server- och desktop-/mobil-`aarch64`-processorer har alla inbyggd hårdvaru-AES.
- I miljöer utan hårdvaru-AES: utelämna `rustflags` så faller systemet automatiskt tillbaka på den inbyggda skalära T-tabellen; `RISC-V` och `WebAssembly` kräver ingen extra konfiguration. För ren CPU-mjukvaruvectorisering, aktivera funktionen `cpu` och anropa `ihash::cpu`.

## Gränssnitt

### Standardgränssnitt utan seed

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, implementerar `std::io::Read` när `std` är aktiverat
- `IHasher`: `new()`, `finish_u128()`, implementerar `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (per tråd slumpmässig oberoende seed under `std`, fallback-seed `0` under `no_std`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (tillhandahålls via `hashbrown` när `std` är aktiverat, med stöd för `new()` och `with_capacity(cap)`)

### Modul för explicit seed

När en fast `u64`-seed anges, anropa motsvarande funktioner under `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (deriveras från `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (senare två kräver `std`)

### Ren programvarufallback och C-gränssnitt

- `ihash::cpu` (kräver funktionen `cpu`): speglar samtliga rotmodulens funktioner, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (kräver `std`, delar rotmodulens `HashMapExt` / `HashSetExt`) samt `cpu::seed`-delmodulen; tillhandahåller `*_with_level`, `with_level` och `from_root_with_level`-ingångar med angiven `fearless_simd::Level` för fri funktioner, `Stream`, `IHasher`, `IBuildHasher` och seedade kollektionskonstruktorer.
- `ihash::c` (kräver funktionen `c`): exporterar C ABI-symboler som stämmer överens med huvudfilen [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` samt motsvarande `*_seed`-ingångspunkter). Kör `cargo rustc -p ihash --release --features c --crate-type staticlib` för att bygga ett statiskt bibliotek.

## Funktionsflaggor

- `std` (aktiverad som standard): aktiverar `HashMap` / `HashSet`, körtids instruction-set-dispatch, `std::io::Read` och per-tråds slumpmässiga hashtabelseedar. När avaktiverat fungerar koden i en `#![no_std]`-miljö.
- `cpu`: Aktiverar `ihash::cpu` ren mjukvaru-AES + SIMD-fallback-implementering.
- `c`: Exporterar stabila C ABI-symboler från `ihash::c`.

## Utökad utdata och adresserbar ström

### Prefixkonsistens och slumpvis positionering

Traditionella hashfunktioner returnerar endast fastlängda heltal; för att få fler pseudoslumpmässiga byte krävs ofta omberäkning med salt. `ihash` utökar utdata till en byteström av godtycklig längd:

- Prefix bitvis identiska: `hash32`, `hash64`, `hash128`, `hash256` är bitvis identiska med de första 4, 8, 16 respektive 32 byten av `hash_xof`- och `Stream`-utdata; flerbreds-summaries av samma indata kan utvinnas i ett sammanhängande moment utan omberäkning.
- Positionering på konstant tid: `Stream::seek(pos)` beräknar direkt nyckelströmmen vid valfri byte-offset via blocknummer eller utför in-place-XOR-avkryptering utan att sekventiellt generera föregående byte.

### Tillämpningsområden

- Derivera flera parametersätt från en enskild summary: beräkna `hash256` en gång eller läs `hash_xof`, och segmentera ut flera indexgrupper, vikttabeller eller initialisningsvektorer för en Bloomfilter.
- Strimvis strömobskurering och parallell läsning: flertrådar håller samma 256-bitars rotnod, `seek`ar till respektive avstånd och utför `xor_keystream` parallellt.
- Deterministisk belastningstest och korpusgenerering: använd `Stream` för att strömvis generera gigabyte-stora reproducerbara pseudoslumpmässiga laster, utan förreservering av hela minnesblocket.

`Stream` riktar sig till högprestanda icke-kryptografiska strömobskureringscenarier; för kryptografisk sekretess och angrippingsskydd bör en standardkryptografisk suite användas.

## Algoritmjämförelse

Vid val av typ behöver man, utöver genomströmning, även bedöma utdatabredd, konsekvens mellan plattformar och structstorlek.

### Utdatabredd och strömmande expansion

| Algoritm | Utbitsträngd        | Utökad utdata | Slumpvis tillgång till utdataström |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Stöds         | Stöds                              |
| gxhash   | 32 / 64 / 128       | Stöds ej      | Stöds ej                           |
| lanehash | 64 / 128            | Stöds ej      | Stöds ej                           |
| xxh3     | 64 / 128            | Stöds ej      | Stöds ej                           |
| foldhash | 64                  | Stöds ej      | Stöds ej                           |
| ahash    | 64                  | Stöds ej      | Stöds ej                           |
| fxhash   | 32 / 64             | Stöds ej      | Stöds ej                           |

32 / 64 bitar passar minneshashtabeller och strimvis modulo; för persisterad innehållsadressering, innehållsblock-deduplicering eller miljarderobjekts cache rekommenderas 128 / 256 bitar.

`ihash` använder kompiltidsskonstanta generika för att beskära den övre halvan av rundor; korta summaryanrop har noll extra rondkostnad.

### Plattformsoberoende överensstämmelse och körmiljö

| Algoritm | Konsistent mellan plattformar                  | Ingen hårdvarubaserad AES-fallback | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Hårdvara / mjukvara / skalär                   | Stöds                              | Stöds        |
| gxhash   | Konsistent inom hårdvara av samma huvudversion | Kompilationsfel                    | Stöds        |
| lanehash | Konsistent mellan plattformar                  | Stöds                              | Stöds        |
| xxh3     | Konsistent mellan plattformar                  | Stöds                              | Stöds        |
| foldhash | Garanteras ej                                  | Stöds                              | Stöds        |
| ahash    | Garanteras ej                                  | Stöds                              | Stöds        |
| fxhash   | Garanteras ej                                  | Stöds                              | Stöds        |

`foldhash`, `ahash` och `fxhash` riktar sig mot enstake processens minneshashtabeller och garanterar inte kryssarkitektursammanfallande summaries; persisterade indexverifiering och cross-end cache-strimkrav kryssplattform bitvis identitet.

### Tillståndsstorlek och kostnad för hashtabell

Följande visar strukturstorlekar för strömhashers och tabelseed-tillstånd i 64-bitarsmål (enhet: byte; `ahash` mjukreserv strömtillstånd 32 byte, 48 byte med `x86_64` hårdvaru-AES; `xxh3` med anpassad seed/nyckel: konstruktur 216 byte, strömtillstånd 576 byte):

| Algoritm | Strömstillstånd | Tabellseedstillstånd |
| -------- | -------: | ---------: |
| ihash    |               8 |                    8 |
| gxhash   |              16 |                   16 |
| lanehash |              48 |                   24 |
| xxh3     |             384 |                    0 |
| foldhash |              48 |                    8 |
| ahash    |              32 |                   32 |
| fxhash   |               8 |                    0 |
| std      |              72 |                   16 |

Både `IBuildHasher` och `IHasher` upptar endast 8 byte, vilket minskar metadata-mettningskostnaden vid underhåll av stora mängder småtabeller, och den heta sökvägen kan hållas i en enskild 64-bitars allmänregister.

${ ./bench/quality.md }

## Designprincip

`ihash` kombinerar [gxhash](https://docs.rs/gxhash) enskilda instruktionens AES-rundfunktionsdiffusion, [lanehash](https://crates.io/crates/lanehash) flervägs parallella strimmor och [foldhash](https://docs.rs/foldhash) enstaka registers statusfolding, och säkerställer att varje 16 bytes indata genomgår minst en fullständig AES-statustransformation.

På kompiltid genereras samtliga roudkonstanter och 16 kanalers startnycklar från en fast huvudseed via `SplitMix64` och packas i en 64-byte-alignad skrivskyddad konstanttabell `TBL`; för seedlös snabbsökväg förutvecklar `TBL` `sv0 = F(fin_li[6])` och den förutxorade nyckeln `lane_sv0_li[i] = lane_li[i] ^ sv0`, vilket eliminerar seedexpandering vid varje anrop.

Fortan betecknas en komplett nyckellös AES-rund som `F(x) = MixColumns(ShiftRows(SubBytes(x)))`, en slutrund utan MixColumns som `FL(x) = ShiftRows(SubBytes(x)))`, `+` betecknar vrapperande vektoraddition av två 64-bitars kanaler via `u64x2::wrapping_add`, och den fyrkolonnade broadcast-längdnyckeln noteras som `lk = [len32; 4]` (för `> 2048 B` fäldes de övre 32 bitarna till `(len as u32) ^ ((len >> 32) as u32)`).

### Trappstegsabsorption

| Längdklass     | Antal parallella banor | Absorptions- och blandningsstruktur                                                                                                                                                                                                                                                                                                                             |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                      1 | `16 B` helt block läses in, `8..=15 B` dubbla 8 B i början/slut, `4..=7 B` dubbla 4 B i början/slut, `1..=3 B` urval `[0, len >> 1, len - 1]`, `0 B` nollvektor; vid seed utvecklas först `sv = F([seed, seed] ^ c)`, beräknas `u = F(F(b ^ sv) ^ lk)`, sedan feed-forward-utdata `lo = F(u) + u`                                                               |
| `17..=32 B`    |                      2 | Två parallella banor absorberar 16 B i början/slut och ger `a = F(b0 ^ k0)` samt `c = F(b1 ^ k1)`, ban 0 blandar först in `lk`, efter en `F`-rund fusioneras med ban 1: `u = F(F(a ^ lk) ^ c)`, feed-forward-utdata `lo = F(u) + u`                                                                                                                             |
| `33..=64 B`    |                      4 | Fyra parallella banor absorberar 32 B vardera i början och slutet (`[ptr, ptr+16, end-32, end-16]`) och ger `l_i = F(b_i ^ key_i)`, går sedan in i 4-banors asymmetrisk finalisator                                                                                                                                                                             |
| `65..=128 B`   |                      4 | Första rundan: fyra banor absorberar de första 64 B `head[0..4]`; andra rundan: ban `i` använder symmetrisk slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) som indata, absorberar en `F`-rund, noll extra AES-runders eliminering av sparsam nyckel och överlappande bytes differensannihilering                                                          |
| `129..=512 B`  |                      4 | `129..=192 B` använder 3-strips snabbspår; övrigt absorberas med 64 B-stripar i alternerande normalordning och halvbredds slotbyte `i ^ 2`, ändsekvensen behandlar `end - 128` och `end - 64` och fusioneras sedan                                                                                                                                              |
| `513..=2048 B` |                      8 | Med 128 B som steg, 64 B alternerande halvgropsabsorption, ändsekvens vid `end - 128` med 32 B slotbyte `i ^ 2`, fusioneras till 4 banor via `p_i = F(A_i) ^ A_{i+4}` (`A_i` är post-absorptionsstillståndet per ban)                                                                                                                                           |
| `> 2048 B`     |                     16 | Med 256 B-stripar i alternerande tvärgrop (`lo`/`hi` byter halvgrop) och normalordning, läser alltid i stigande adressordning; `x86` / `x86_64` vid `> 32 KiB` förhämtar 768..1152 B i förväg för L1-cache; ändsekvens vid `end - 256` med gruppsbyte absorption sedan tvånivåsfaldning (`m_i = F(A_i) ^ A_{i+8}`, sedan `p_i = F(m_i) ^ m_{i+4}`) till 4 banor |

### Asymmetrisk finalisering och övre halvens derives

De fyra kanalerstatus `[l0, l1, l2, l3]` går in i den asymmetriska finalisatorn för att eliminera isomorfa kolumners linjära eliminering och troncementsdiskriminatorer:

1. Kanal 0 utför en nyckellös slutrund utan MixColumns och XOR:ar med kanal 2: `q0 = FL(l0 ^ lk) ^ l2` (enskilda `aese` på `aarch64` slår ut `aesmc`; enskilda `aesenclast` på `x86`).
2. Kanal 1 passerar en `F`-rund, utför sedan 64-bitars vektoraddition med kanal 3 och väver bytevis ihop höga och lägre halvdelar: `q1 = zip_u8(F(l1) + l3)`, vilket bryter kolumnjämka och XOR-cancellering.
3. Slå ihop de två grenarna och produ

Den 256-bitars övre halvan `hi` aktiveras vid behov via kompileringstidskonstanten `const HI: bool` (beskärs med nollkostnad vid kompilering för `hash32` / `hash64` / `hash128`); den deriveras från `lo`, blandningsstatus `mix` (vid 4-kanalsfinalisering `q1`, vid `0..=16 B` `sv`, vid `17..=32 B` kanal 1:s utdata `c`), längdnyckel `lk` och finaliseringskonstanter genom tre i serie kopplade AES-runder: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Utökad utdata och strömkryptering

`hash_xof` och `Stream` använder de 32 byte som `hash256` producerar som rotnod `root`:

- Vid offset `0..32` kopieras eller XOR:as motsvarande del av `root` direkt, vilket garanterar bitvis identiska prefix med `hash32` / `hash64` / `hash128` / `hash256`.
- Med början från byte 32 körs 3 rundor av förenklad AES-CTR i 16-byteblock: blocknumret `blk = (pos - 32) / 16` bygger räknaren `(blk, blk.wrapping_mul(M_CTR))`; från `root` och strömkonstanterna härleds 3 uppsättningar rundnycklar `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, och efter 2 rundor `F` och 1 runda `FL` avslutas det med en slutlig XOR mot `rk0` före utdata.
- Maskinvaruvägen beräknar parallellt i 8 128-bitarsbanor (`aarch64` NEON / `x86_64` AES-NI), 4 128-bitarsbanor (32-bitars `x86`) eller 4 breda vektorspår (`VAES256` 8 block åt gången, `VAES512` 16 block åt gången) och stöder direkt hopp till godtycklig offset.

### Hårdvaruanpassning och mjukvarufallback

- Tvåsemantisk AES-fusion: vid kompilering skiljer `AesMode` mellan `PreXor` (`aarch64`-inbyggd `aese + aesmc` makrofusion och skalär T-tabell) och `PostXor` (`x86` / `x86_64`-inbyggda `aesenc` / `aesenclast`) XOR-fusionsordning, utan extra XOR-instruktioner i den heta loopen.
- Statisk inlining och körtidsdispatch: med `std` dispatchas vid behov till `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` eller skalär T-tabell; när `x86` / `x86_64` kompileras med `+aes,+sse2` inlinas `0..=128 B` direkt, och `> 128 B` uppgraderas fortfarande automatiskt via körtidsdetektering till bredare backends.
- Ren programvarubaserad vektorisering ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` hanteras med 64-bytesjusterade 4×1 KiB skalära T-tabeller ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` hanteras med 4- eller 8-vägs bandinddelning; `> 2048 B` roterar 16 tillstånd in plats genom att per parti av 32 grupper med dubbla band rotera 4 uppsättningar av 64-byte-avsnitt för att eliminera registeröverspill; strömutmatning på `>= 64 B` körs som 4 parallella block i 3 SIMD CTR-varv; baserad på [fearless_simd](https://docs.rs/fearless_simd) med noll plattformsvillkorad kompilering för dispatch – backendar med tabellsökning för breda bytes (NEON `TBL4`, AVX-512, WASM) använder fullständiga S-box-tabeller, medan AVX2 / SSE4.2 använder tornliknande tabellsökning i den sammansatta domänen `GF((2^4)^2)`; vid avsaknad av hårdvaruunderstödd byteomkastning faller systemet automatiskt tillbaka på skalära T-tabeller, med bitvisa identiska resultat.

### Hashtabellstatus och seedisolering

`IHasher` komprimerar strömstatus till en enskild 8-byte `u64`: skrivning av fastlängdstal och `0..=64 B`-skivor tar snabbsökvägen med 64×64->128-bitars fällningsmultiplikation, medan `> 64 B`-skrivningar återgår till den huvudsakliga 64-bitars AES-sökvägen (128-bitars utdata `finish_u128` utför en ytterligare fällningsmultiplikation på statusen för att generera de övre 64 bitarna).

När `std` är aktiverat hämtar `IBuildHasher::default()` från en trådlokal seed-plats initierad med `RandomState`, utför en låsfri stegning med det gyllene snittet och veckar ut oberoende seeds per tabell, vilket motstår hash-flodattacker över nycklar och tabeller samtidigt som tillståndets storlek bibehålls på 8 bytes (jämförande tester finns i [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
