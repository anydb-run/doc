# ihash

Platformonafhankelijke niet-cryptografische hashbibliotheek op basis van AES-rondefuncties, met ondersteuning voor uitbreidbare uitvoer en adresseerbare streamcipher.

Bij praktijktests op 6 hosts met `x86_64` en `aarch64` was de doorvoer bij slices van volledige lengte de hoogste van alle 16 geteste algoritmen, stond `HashMap` op de eerste plaats van de algoritmen die de kwaliteitstests doorstonden en slaagden de 32-, 64-, 128- en 256-bitsversies allemaal zonder enige fout voor de 20 statistische kwaliteitstests van [smhasher3](https://crates.io/crates/smhasher3) (niet bedoeld voor cryptografisch gebruik; er wordt geen cryptografische botsingsbestendigheid gegarandeerd).

Generieke niet-cryptografische hashes kennen vaak twee soorten technische afwegingen:

- Implementaties die uitsluitend gericht zijn op hashtabelsnelheid waarborgen geen consistente resultaten tussen architecturen.
- Implementaties die uitsluitend op hardware-instructiesets zijn gericht kunnen niet worden gecompileerd in WebAssembly- of in omgevingen zonder AES-extensies.

`ihash` biedt 32/64/128/256-bits prefixconsistente digests, een streaming sleutelstroom van willekeurige lengte en een 8-byte hash-tabelstatus.

De output is bit-voor-bit identiek tussen `x86_64`, `x86`, `aarch64`, de ingebouwde scalaire T-table-fallback ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) en pure CPU-softwarevectoren ([fearless_simd](https://docs.rs/fearless_simd)), en ondersteunt `#![no_std]` en C ABI-export.

${ ./bench/overview.md }

## Gebruik

De volledige voorbeeldcode staat in [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs). Het uitvoeringscommando:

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

### Compileerconfiguratie

Het wordt aanbevolen om in `.cargo/config.toml` in de hoofdmap van het project of de werkruimte hardware-AES en basis-SIMD-features in te schakelen:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Waarom moet dit worden ingeschakeld?

- Rust compileert standaard alleen tegen de laagst gemeenschappelijke instructiebasis; zonder `+aes` moet hardware-AES via een runtime-functiepointertabel worden gedispatcht, waardoor de compiler het niet kan inlinen in de `HashMap`-probinglus en in call sites voor korte sleutels van `<= 128 B`.
- Na inschakeling kan `0..=128 B` cross-crate direct worden geïnlined als native AES-instructies; met `std` ingeschakeld, upgrade `x86_64` voor `> 128 B` nog steeds automatisch op basis van runtime-detectie naar `AVX + AES`, `AVX2 + VAES` of `AVX-512F + VAES`.
- Hardwareverspreiding: Intel Westmere (2010), AMD Bulldozer (2011) en latere `x86_64`, evenals mainstream server- en desktop/mobiel `aarch64`-processors, hebben allemaal native hardware-AES.
- Omgevingen zonder hardware-AES: laat `rustflags` weg om automatisch de ingebouwde scalaire T-table-fallback te gebruiken; `RISC-V` en `WebAssembly` vereisen geen extra configuratie; als u pure-CPU-softwarevectorversnelling wilt, schakel dan de feature `cpu` in en roep `ihash::cpu` aan.

## Interfaces

### Standaard-API zonder seed

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; implementeert `std::io::Read` wanneer `std` is ingeschakeld
- `IHasher`: `new()`, `finish_u128()`, implementeert `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (onder `std` een onafhankelijke willekeurige seed per thread; onder `no_std` fallback-seed `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (worden bij ingeschakelde `std` geleverd op basis van `hashbrown` en ondersteunen `new()` en `with_capacity(cap)`)

### Module met expliciete seed

Roep bij een vaste `u64`-seed de overeenkomende functies onder `ihash::seed` aan:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (afgeleid van `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (de laatste twee vereisen `std`)

### Pure-software-fallback en C-interface

- `ihash::cpu` (vereist feature `cpu`): spiegelt alle functies van de rootmodule, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (vereist `std`; deelt `HashMapExt` / `HashSetExt` van de rootmodule) en de submodule `cpu::seed`, en biedt voor vrije functies, `Stream`, `IHasher`, `IBuildHasher` en constructie van verzamelingen met seed de ingangen `*_with_level`, `with_level` en `from_root_with_level` waarmee een `fearless_simd::Level` kan worden opgegeven.
- `ihash::c` (vereist feature `c`): exporteert C ABI-symbolen die overeenkomen met de header [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` en de bijbehorende `*_seed`-entrypoints). Een statische bibliotheek kan worden gebouwd met `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Feature-flags

- `std` (standaard ingeschakeld): schakelt `HashMap` / `HashSet`, runtime-instructiesetdispatch, `std::io::Read` en een willekeurige hashtabel-seed per thread in. Na uitschakeling is de omgeving `#![no_std]`.
- `cpu`: schakelt de puur software AES + SIMD-fallbackimplementatie van `ihash::cpu` in.
- `c`: exporteert stabiele C ABI-symbolen van `ihash::c`.

## Uitbreidbare output en adresseerbare stream

### Prefixconsistentie en willekeurige positionering

Traditionele hashes retourneren alleen een integer met vaste lengte; wanneer meer pseudowillekeurige bytes nodig zijn, moet vaak opnieuw worden gehasht met een salt. `ihash` breidt de uitvoer uit tot een bytestroom van willekeurige lengte:

- Bit voor bit gelijke prefixen: `hash32`, `hash64`, `hash128` en `hash256` zijn respectievelijk bit voor bit gelijk aan de eerste 4, 8, 16 en 32 bytes van de uitvoer van `hash_xof` en `Stream`; digesten met meerdere bitbreedtes voor dezelfde invoer kunnen in één keer worden afgekapt zonder opnieuw te hashen.
- Constante-tijdpositionering: `Stream::seek(pos)` berekent rechtstreeks op basis van het bloknummer de keystream voor een willekeurige byte-offset of voert in-place XOR-ontsleuteling uit, zonder voorafgaande bytes sequentieel te genereren.

### Toepassingsscenario's

- Meerdere parametersets afleiden uit één digest: bereken één keer `hash256` of lees `hash_xof` en splits dit in meerdere indexen voor een Bloomfilter, gewichtstabellen of initialisatievectoren.
- Gefragmenteerde streaming-obfuscatie en gelijktijdig lezen: meerdere threads gebruiken dezelfde 256-bits rootnode en `seek`en naar hun eigen offset om parallel `xor_keystream` uit te voeren.
- Deterministische stresstests en corpusgeneratie: genereer via `Stream` streaming reproduceerbare pseudowillekeurige payloads van GB-schaal, zonder vooraf een volledige geheugenbuffer toe te wijzen.

`Stream` is bedoeld voor snelle niet-cryptografische stroomobfuscatie; wanneer cryptografische vertrouwelijkheid en weerbaarheid tegen aanvallen vereist zijn, moet een standaard cryptografische suite worden gebruikt.

## Selectievergelijking

Bij de selectie moet, naast doorvoer, ook de uitvoerbitbreedte, consistentie tussen platforms en de structgrootte worden beoordeeld.

### Uitvoerbitbreedte en streaming-uitbreiding

| Algoritme | Uitgangsbitbreedte  | Uitgebreide uitgang | Willekeurige positie in stroom |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Ondersteund         | Ondersteund                    |
| gxhash    | 32 / 64 / 128       | Niet ondersteund    | Niet ondersteund               |
| lanehash  | 64 / 128            | Niet ondersteund    | Niet ondersteund               |
| xxh3      | 64 / 128            | Niet ondersteund    | Niet ondersteund               |
| foldhash  | 64                  | Niet ondersteund    | Niet ondersteund               |
| ahash     | 64                  | Niet ondersteund    | Niet ondersteund               |
| fxhash    | 32 / 64             | Niet ondersteund    | Niet ondersteund               |

32 / 64 bits zijn geschikt voor in-memory hashtabellen en shard-modulo; voor persistente contentadressering, deduplicatie van contentchunks of caches met miljarden objecten wordt 128 / 256 bits aanbevolen.

`ihash` snoeit via compile-time constante generics de rondes voor de hoge helft weg, zodat aanroepen voor korte digests geen extra rondekosten hebben.

### Cross-platform consistentie en runtime-omgeving

| Algoritme | Platformonafhankelijk                           | Geen hardware-AES-fallback | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / software-implementatie / scalair     | Ondersteund                | Ondersteund  |
| gxhash    | Consistent binnen dezelfde hoofdversie hardware | Compilatiefout             | Ondersteund  |
| lanehash  | Platformonafhankelijk                           | Ondersteund                | Ondersteund  |
| xxh3      | Platformonafhankelijk                           | Ondersteund                | Ondersteund  |
| foldhash  | Niet gegarandeerd                               | Ondersteund                | Ondersteund  |
| ahash     | Niet gegarandeerd                               | Ondersteund                | Ondersteund  |
| fxhash    | Niet gegarandeerd                               | Ondersteund                | Ondersteund  |

`foldhash`, `ahash` en `fxhash` zijn gericht op in-memory hashtabellen binnen één proces en garanderen geen gelijke digests tussen architecturen; voor persistente indexverificatie en cachesharding tussen verschillende platforms is platformonafhankelijke bit-voor-bit-consistentie vereist.

### Statusgrootte en hash-tabelkosten

Hieronder de structuurgrootte van stroomhashers en tabellen-zaadstatus per bibliotheek op 64-bits doel (eenheid: bytes; `ahash` soft-fallback stroomstatus 32 bytes, `x86_64` hardware-AES 48 bytes; `xxh3` aangepaste zaad/sleutel: constructor en stroomstatus respectievelijk 216 en 576 bytes):

| Algoritme | Stroomstatus | Tabelseedstatus |
| -------- | -------: | ---------: |
| ihash     |            8 |               8 |
| gxhash    |           16 |              16 |
| lanehash  |           48 |              24 |
| xxh3      |          384 |               0 |
| foldhash  |           48 |               8 |
| ahash     |           32 |              32 |
| fxhash    |            8 |               0 |
| std       |           72 |              16 |

`IBuildHasher` en `IHasher` nemen elk slechts 8 bytes in beslag, wat bij het onderhouden van enorme aantallen kleine tabellen zorgt voor minder metadata-geheugengebruik; bovendien kan het hot path rechtstreeks in één 64-bits general-purpose register blijven.

${ ./bench/quality.md }

## Ontwerpprincipes

`ihash` combineert de diffusie van de AES-rondefunctie met één instructie van [gxhash](https://docs.rs/gxhash), de meerweg parallelle stroken van [lanehash](https://crates.io/crates/lanehash) en de statusvouwing met één register van [foldhash](https://docs.rs/foldhash), en zorgt ervoor dat elke 16 bytes invoer ten minste één AES-statustransformatie ondergaat.

Tijdens de compilatie worden uit een vaste hoofdseed via `SplitMix64` alle rondeconstanten en 16 initiële sleutels gegenereerd en verpakt in de read-only constantentabel `TBL` met 64-byte-uitlijning; voor het snelle pad zonder seed breidt `TBL` `sv0 = F(fin_li[6])` vooraf uit en wordt de sleutel vooraf ge-XOR'd als `lane_sv0_li[i] = lane_li[i] ^ sv0`, zodat de seedexpansie per aanroep vervalt.

Hieronder staat `F(x) = MixColumns(ShiftRows(SubBytes(x)))` voor een volledige AES-ronde zonder sleutel, `FL(x) = ShiftRows(SubBytes(x))` voor de laatste AES-ronde zonder column mixing, `+` voor de wrapping vectoroptelling van twee 64-bits kanalen `u64x2::wrapping_add`, en wordt de vierkoloms broadcast-lengtesleutel genoteerd als `lk = [len32; 4]` (bij `> 2048 B` worden de hoge 32 bits gevouwen tot `(len as u32) ^ ((len >> 32) as u32)`).

### Gefaseerde absorptie

| Lengteband     | Parallelle banen | Absorptie- en mengstructuur                                                                                                                                                                                                                                                                                                                                             |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                1 | `16 B` als volledig blok laden, `8..=15 B` dubbele 8B aan begin en einde, `4..=7 B` dubbele 4B aan begin en einde, `1..=3 B` steeging `[0, len >> 1, len - 1]`, `0 B` nulvector; bij een seed eerst `sv = F([seed, seed] ^ c)` uitvouwen, dan `u = F(F(b ^ sv) ^ lk)` berekenen, en via feedforward-uitvoer `lo = F(u) + u`                                             |
| `17..=32 B`    |                2 | Twee parallelle banen absorberen de eerste en laatste 16B: `a = F(b0 ^ k0)` en `c = F(b1 ^ k1)`; baan 0 mengt eerst `lk` in en na één ronde `F` wordt gecombineerd met baan 1: `u = F(F(a ^ lk) ^ c)`, feedforward-uitvoer `lo = F(u) + u`                                                                                                                              |
| `33..=64 B`    |                4 | Vier parallelle banen absorberen elk 32B aan begin en eind (`[ptr, ptr+16, end-32, end-16]`) tot `l_i = F(b_i ^ key_i)`, waarna de 4-banige asymmetrische finalizer wordt uitgevoerd                                                                                                                                                                                    |
| `65..=128 B`   |                4 | Eerste ronde: vier banen absorberen de eerste 64B `head[0..4]`; tweede ronde: baan `i` gebruikt symmetrische sloten `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) als invoer voor één absorptieronde van `F`, met nul extra AES-rondes om differentie-leminatie bij sparsle sleutels en overlappende bytes op te heffen                                               |
| `129..=512 B`  |                4 | `129..=192 B` via 3-band snelle pad; de rest in 64B-banden afwisselend in directe volgorde en halve-breedte slotwissel `i ^ 2` geabsorbeerd, eindsegmenten bij `end - 128` en `end - 64` verwerkt en samengevoegd                                                                                                                                                       |
| `513..=2048 B` |                8 | Met 128B als stapgrootte en 64B afwisselende halve-groepabsorptie, eindsegment op `end - 128` met 32B slotwissel `i ^ 2`, samengevoegd naar 4 banen via `p_i = F(A_i) ^ A_{i+4}` (waar `A_i` de post-absorptiestatus van elke baan is)                                                                                                                                  |
| `> 2048 B`     |               16 | In 256B-banden afwisselend over-groep (`lo`/`hi` halve groepen wisselen) en directe volgorde absorberen, altijd in toegenomen adresvolgorde gelezen; `x86` / `x86_64` prefetchen 768..1152 B L1-cache voor `> 32 KiB`; eindsegment `end - 256` groepwisselabsorptie gevolgd door tweetaps-fouling (`m_i = F(A_i) ^ A_{i+8}`, dan `p_i = F(m_i) ^ m_{i+4}`) naar 4 banen |

### Asymmetrische finalisatie en afleiding van de hoge bits

De 4-wegtoestand `[l0, l1, l2, l3]` gaat de asymmetrische finalizer in om lineaire eliminatie van isomorfe kolommen en truncatie-onderscheiders te elimineren:

1. Kanaal 0 voert de laatste ronde zonder column mixing uit en wordt ge-XOR'd met kanaal 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` met één `aese`-instructie, waarbij `aesmc` vervalt; `x86` met één `aesenclast`).
2. Kanaal 1 ondergaat één ronde `F`, wordt daarna met kanaal 3 via 64-bits vectoroptelling opgeteld en vervolgens per byte verweven over de hoge en lage helft: `q1 = zip_u8(F(l1) + l3)`, waardoor kolomuitlijning en XOR-annulering worden doorbroken.
3. De twee takken worden samengevoegd en via een rekenkundige Davies-Meyer-feed-forward worden de lage 128 bits uitgevoerd: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

De hoge 256-bits helft `hi` wordt naar behoefte ingeschakeld via de compile-time constante generic `const HI: bool` (bij `hash32` / `hash64` / `hash128` compile-time zonder kosten weggesnoeid) en wordt afgeleid uit `lo`, de gemengde toestand `mix` (bij de 4-wegfinalisatie wordt `q1` genomen, bij `0..=16 B` wordt `sv` genomen, bij `17..=32 B` wordt de uitvoer van weg 1 `c` genomen), de lengtesleutel `lk` en finalisatieconstanten via 3 opeenvolgende AES-rondes: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Uitbreidbare uitvoer en streamcipher

`hash_xof` en `Stream` gebruiken de 32 bytes van de `hash256`-uitvoer als rootnode `root`:

- Voor offset `0..32` wordt de overeenkomstige slice van `root` rechtstreeks gekopieerd of ge-XOR'd, waardoor bit-voor-bit prefixconsistentie met `hash32` / `hash64` / `hash128` / `hash256` gegarandeerd is.
- Vanaf byte 32 wordt vereenvoudigde AES-CTR met 3 rondes uitgevoerd in blokken van 16 bytes: het bloknummer `blk = (pos - 32) / 16` wordt gebruikt om de teller `(blk, blk.wrapping_mul(M_CTR))` te construeren; uit `root` en streamconstanten worden 3 rondesleutels afgeleid: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN` en `rk2 = root[0..16] ^ STREAM_KEY`; na 2 rondes `F` en 1 ronde `FL` wordt het resultaat via een afsluitende XOR met `rk0` uitgegeven.
- De hardwarepaden voeren de berekeningen parallel uit met 8 banen van 128 bits (`aarch64` NEON / `x86_64` AES-NI), 4 banen van 128 bits (32-bits `x86`) of 4 brede vectoren (`VAES256`: 8 blokken per keer, `VAES512`: 16 blokken per keer) en kunnen direct naar een willekeurige offset springen.

### Hardware-adaptatie en software-fallback

- Duale-semantiek-AES-fusie: tijdens de compilatie wordt via `AesMode` onderscheid gemaakt tussen `PreXor` (native `aese + aesmc`-macro-fusie op `aarch64` en scalaire T-table) en `PostXor` (native `aesenc` / `aesenclast` op `x86` / `x86_64`) wat betreft de XOR-fusieorde, zodat de hot loop geen extra XOR-instructies introduceert.
- Statische inlining en runtime-dispatch: onder `std` wordt naar behoefte gedispatcht naar `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` of de scalaire T-table; wanneer bij het compileren van `x86` / `x86_64` `+aes,+sse2` is ingeschakeld, wordt `0..=128 B` rechtstreeks geïnlined en wordt voor `> 128 B` nog steeds automatisch op basis van runtime-detectie naar een bredere backend geüpgraded.
- Pure softwarevectoren ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): voor `<= 128 B` wordt een 64-byte-uitgelijnde 4×1 KiB scalaire T-table gebruikt ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); voor `129..=2048 B` worden blokken verdeeld in 4/8-way stripes; voor `> 2048 B` worden per batch van 32 groepen dubbele stripes gebruikt om 4 groepen van 64B-status-slices ter plaatse te roteren en 16-way statussen te doorlopen, waardoor register overflow wordt voorkomen; voor gestreamde output van `>= 64 B` worden 4 blokken parallel in 3 SIMD CTR-rondes verwerkt. Op basis van [fearless_simd](https://docs.rs/fearless_simd) is er geen platformafhankelijke conditionele compilatie: back-ends voor brede-byte-tabelopslag (NEON `TBL4`, AVX-512, WASM) gebruiken volledige tabel-S-boxen, terwijl AVX2/SSE4.2 een torenachtige tabelopslag in het samengestelde veld `GF((2^4)^2)` gebruiken. Zonder hardware voor byte-shuffling wordt automatisch teruggevallen op de scalaire T-table, met bit-voor-bit identieke resultaten.

### Hashtabelstatus en seed-isolatie

`IHasher` comprimeert de streamingstatus tot één 8-byte `u64`: het schrijven van integers met vaste lengte en slices van `0..=64 B` volgt het snelle pad met 64×64->128-bits vouwvermenigvuldiging; het schrijven van slices van `> 64 B` valt terug op het hoofd-AES-pad van 64 bits (bij 128-bits uitvoer voert `finish_u128` nog één vouwvermenigvuldiging op de status uit om de hoge 64 bits te genereren).

Wanneer `std` is ingeschakeld, voert `IBuildHasher::default()` een lock-free stap met het gulden snijpunt uit vanuit de seed-sloten die zijn geïnitialiseerd met de thread-lokale `RandomState`, en vouwt deze om voor elke tabel een onafhankelijke seed af te leiden. Dit beschermt tegen hash-flooding over sleutels en tabellen heen, terwijl de statusgrootte beperkt blijft tot 8 bytes (zie [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) voor een vergelijkende test).

${ ./bench/detail.md }
