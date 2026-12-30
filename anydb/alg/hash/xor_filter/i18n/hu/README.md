# xor_filter

Statikus Binary Fuse szűrő az LSM SST partíciós szűrőréteghez.

Íráskor a kulcsokat `u64`-re hash-elvek a tábla készítéséhez; olvasáskor a válasz csak „biztosan nem létezik" vagy „lehet, hogy létezik", hamis negatív nincs. 8 bites ujjnyomat 1 millió kulcsnál kb. 9 bits/kulcs, a hamis pozitív arány kb. 0,4%, minden lekérdezés 3 memóriaelérést végez.

Nem függ a `std`-tól, csak az `alloc`-t használja. A szűrő nem önmagában leíró: a deskriptor, a kulcsszám és a ujjnyomat-tömb alkotja a teljes tartalmat; a varázsszám, a fejléc, a bájtreszt és az ellenőrzőösszeg a külső SST oldalslot feladata. Az olvasó oldalt közvetlenül kölcsönözheti a cache-blokkban lévő ujjnyomatokat, nem kell az egész szűrőt dekódolni.

## Teljesítmény

1 millió kulcs, 100 000 lekérdezés, Apple M2 Max, release build. A sebességi táblázat throughput-ban fejez ki, az egység: millió művelet másodpercenként, minél nagyobb, annál jobb; a memóriatáblázatnál továbbra is minél kisebb, annál jobb. Az előhash-elt pathway a felső réteg által már kiszámított `u64`-et fogad el, az ihash key pathway a nyers kulcsból indul hash-eléssel.

<!-- BENCH:BEGIN -->

![Teljesítmény-összehasonlítás](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementáció | Build M kulcs/s | Találat M lekérdezés/s | Nemtalálat M lekérdezés/s |
| --- | ---: | ---: | ---: |
| xor_filter (előzetes hash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (gyorsítótár-nézet) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementáció | bits/kulcs | Hamis pozitív arány | Memória |
| --- | ---: | ---: | ---: |
| xor_filter (előzetes hash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Platformokon átívelő vektoros gyorsítási összehasonlítás

A `cargo +nightly bench -p xor_filter --bench simd` paranccsal végzett tényleges mérés Apple M2 Max gépen (262144 kulcs, 100 000 lekérdezés; az összes vektoros és skaláris útvonal eredménye teljesen megegyezik):

- `FastLocalBloom` találat: skaláris 197.35 M lekérdezés/s, vektoros 368.69 M lekérdezés/s, kötegelt 405.07 M lekérdezés/s
- `FastLocalBloom` találatlan: skaláris 72.76 M lekérdezés/s, vektoros 379.43 M lekérdezés/s, kötegelt 429.46 M lekérdezés/s
- `Ribbon` 7 bit, találat: skaláris 22.09 M lekérdezés/s, vektoros 93.79 M lekérdezés/s, kötegelt 110.89 M lekérdezés/s
- `Ribbon` 7 bit, találatlan: skaláris 22.57 M lekérdezés/s, vektoros 93.92 M lekérdezés/s, kötegelt 112.53 M lekérdezés/s
- `Ribbon` 8 bit, találat: skaláris 26.56 M lekérdezés/s, vektoros 175.78 M lekérdezés/s, kötegelt 247.82 M lekérdezés/s
- `Ribbon` 8 bit, találatlan: skaláris 26.70 M lekérdezés/s, vektoros 175.50 M lekérdezés/s, kötegelt 253.93 M lekérdezés/s
- `Bf8` kötegelt vizsgálat: találat 1046.87 M lekérdezés/s, találatlan 982.24 M lekérdezés/s

Az „előhash-elt" jelenti, hogy a bemenet már `ihash::hash64` `u64` értéke, a szűrő egyetlen seed-alapú bitrotációt hajt végre, nem számol teljes hash-t. A `xorf`, `xorfilter-rs` összehasonlításnál ezt a sort nézd, mindháromnál csak a szűrő maga mérendő. Az „ihash key" minden kulcs hash-költségét is tartalmazza, a nyers kulcsbájtoktól a szűrőig tartó végponttól végpontig mért időt jelöli.

A lekérdezési pathway minden kulcson fix 3 ujjnyomat-olvasást, 3 XOR-t és egy összehasonlítást végez, elágazás nélkül. A 4 útvonalas batch lekérdezés a 12 olvasást szétzárolt elrendezésben hajtja végre; ha a kis partíció az L1-ben van, kb. 10%-kal gyorsabb, mint a soros lekérdezés.

Build-kor az ujjnyomat-tömb nullára inicializálódik, a felsőslotok 0-at tartanak, elkerülve egy teljes tömbbetöltést. Build-hiba esetén legfeljebb 1000 újrapróbálkozás, mindegyik alkalommal csak a számlálótömböt, a slot-occupancy jelet és az ujjnyomat-tömböt reseteli, nem foglal újra memóriát.

Partíció build-nél: 4K kulcs kb. 11 bits/kulcs, 32K kulcs kb. 9,75 bits/kulcs, 64K kulcs kb. 9,5 bits/kulcs, 1M kulcs kb. 9,0 bits/kulcs; a 4K–64K közötti lekérdezési throughput alapvetően nem változik. Folytonos elhelyezéssel 64K kulcs vehető; 4 KiB slotos elhelyezéssel 32K kulcs, a 3 KiB-s keresőablak legfeljebb 2 slotot fed, 64K-nál mindig 2 slotot.

Az összehasonlítás tárgya a [xorf 0.13](https://crates.io/crates/xorf) és a [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). A `Xorfilter` 0.2.2 és a `xorfilter-rs` ugyanazt a könyvtárnévvel rendelkezik, a `fusefilter` 0.1.0 nem fordítható le az aktuális nightly-en, így mindkettőt kihagyták az automatikus benchmarkból.

A `./bench.sh` futtat Criterion-t, olvas a `target/criterion` mappából, generál SVG-t és lecseréli a fenti táblázatot és képet. Sikertelen feltöltésnél az `i18n/zh/bench.svg` helyi fájlt megtartja.

## Használat

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Ugyanaz a kulcs íráskor és lekérdezéskor ugyanazzal a hash-függvénnyel kell használni. A kulcs interfésze fixen az `ihash::hash64`-et használja. Ha a felső réteg már kiszámolta ezt a hash-t, akkor az előhash interfészen keresztül újrahasznosítható, elkerülve a második hash-elést.

## Interfész

### Build

- `Bf8::from_keys(&keys)`: nyers kulcsokat fogad el, belülről `ihash::hash64`-val hash-el, rendez és eltávolítja a duplikátumokat.
- `Bf8::try_from_hashes(&hash_li)`: tetszőleges sorrendű hash-eket fogad el, belülről rendez és eltávolítja a duplikátumokat, ideális, ha a felső réteg már kiszámolta a hash-eket.
- `Bf8::from_sorted_hashes(&hashes)`: szigorúan növekvő sorrendet igényel, elhagyja a rendezést és másolást, alkalmas az SST build fázisban már rendezett hash。
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: a hívó által birtokolt deskriptorból és ujjnyomatokból újrakonstruál owned szűrőt. A hívónak előbb ellenőriznie kell a külső crc32-t és a hosszt.
- `Scratch::with_capacity(key_n)`: előfoglal újrahasználható ideiglenes tárolót. A `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` ugyanazt az ideiglenes tárolót használja, elkerülve a peeling tömb ismételt foglalását partíciónként. Az ideiglenes tároló nem része a serializációnak; a tisztán build tömb kb. 26 B/kulcs, hash puffarral kb. 34 B/kulcs.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (vagy `with_key_count_and_bits`): egyszeri átfutású, streamelt létrehozáshoz készült, 64 bájtra igazított blokkos Bloom-szűrő-építő; a `push_hash` közvetlenül beállítja a biteket, anélkül, hogy a teljes hash-táblázatot gyorsítótárazná, a `finish()` üres bemenet esetén `None` értéket ad vissza, a `byte_len_for_keys` pedig előre megbecsli a lefoglalandó bájtszámot.

### Lekérdezés

- `contains(hash)`: már hash-elt `u64`-et kérdez, nem hash-el újra.
- `contains_key(key)`: nyers kulcsot kérdez, belülről `ihash::hash64`-val hash-el.
- `contains_keys(keys, out)`: batch lekérdezés nyers kulcsokkal, minden kulcsot egyszer hash-el, 4 útvonalas szétzarolás.
- `contains_batch(hashes, out)`: batch lekérdezés előhash-elt értékekre, az eredményt az `out`-ba írja.
- `contains_batch_vec(hashes)`: batch lekérdezés előhash-elt értékekre, új `Vec<bool>`-t ad vissza.

A batch interfész csak a `keys` és `out` közös előtagját dolgozza fel, a többlet elemek az eredeti értéküket megőrzik.

### Kölcsönzés és újrakonstrukció

- `as_ref()`: zéró másolatos kölcsönzés a szűrőre.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: cache-blokkban lévő deskriptorból és ujjnyomat-szeletből újrakonstruál nézetet, csak a layout-ot és a hosszt ellenőrzi.
- `Filter::from_parts` `Vec`-et fogad, `Ref::from_parts` szeletet; az előbbi birtokolja a ujjnyomatokat, az utóbbi kölcsönzi őket.
- `desc()` `Desc`-t ad vissza, `fingerprint_li()` a nyers ujjnyomat-tömböt.

`Bf8`, `Bf16`, `Bf32`, `Bf64`: négy ujjnyomat-szélesség álnév. Alapértelmezetten `Bf8`; alacsonyabb hamis pozitív arányhoz `Bf16`, kb. 18 bits/kulcs, hamis pozitív arány kb. 0,0015%.

### Slot-alapú keresés

Az SST ujjnyomat-tömbje nem folytonos 4 KiB nyers slotokban is tartható. Ekkor nem konstruál `Ref`-et, közvetlenül a `Desc`-sel keres:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }`-t ad vissza, a három index három egymást követő szegmensbe esik, az ablak `3 * seg_len`.
- A tárolóréteg az `index * size_of::<T>()`-t használja a bájeletolás kiszámítására, majd `slot_bytes`-sel oszthatja a slot-szám és a sloton belüli eltolás meghatározásához; csak az ablakot lefedő slotokat tölti be (32K-nál általában 1–2, 64K-nál legfeljebb 3), a slot crc ellenőrzése után kivonatolja a három ujjnyomatot és XOR-olja.
- `Desc::fingerprint_len()` az ujjnyomatok összes számát adja vissza, a slot fedettség ellenőrzésére.

Bf8 alapján: 32K kulcsos partíció `seg_len`-je 1024, ablak 3 KiB, legfeljebb 2 darab 4 KiB slotot fed; 64K kulcsos partíció ablaka 6 KiB, mindig 2 slotot fed (Bf16 ablak 12 KiB, 3 slotot fed).

### Metaadat

- `len()`: a beillesztett hash-ek száma.
- `is_empty()`: üres-e a szűrő.
- `bits_per_key()`: kulcsonként elfoglalt ujjnyomat-bit száma.
- `bytes()`: az ujjnyomat-tömb bájszáma, külső fejléc és ellenőrzőösszeg nélkül.

## Kitett formátum

A szűrő nem ír fejlécet, és nem ír varázsszámot sem. A külső SST oldalslot felel a kind-ért, a partíciószámért, a hosszért és a crc32-ért, így ugyanazt az ujjnyomatot SST oldalra, cache-be vagy mmap-be lehet tenni, újradekódolás nélkül.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: a beillesztett hash-ek száma
- Ujjnyomat-tömb: `seg_count_len + 2 * seg_len` elem, 8, 16, 32 vagy 64 bites szélességgel
- Bájtreszt és integritás: a külső réteg határozza meg, írás és olvasás között következetesnek kell lennie

Az ujjnyomat-tömb hosszát a deskriptor egyértelműen meghatározza. A `seg_len` 4-nél nem kisebb 2-hatvány, maximum 1 048 576; a `seg_count_len` a `seg_len` egész szerese.

Üres szűrőnél `n` = 0, az ujjnyomat-tömb üres, de lekérdezhető.

## Build-hiba és sérülés

A Binary Fuse build szélsőséges bemeneten elbukhat, `Error::BuildFailed`-t ad vissza, nem panikol. Partíció build-hiba esetén a partíciót felezik és újjáépítik; ha továbbra is elbukik, akkor a partícióra nem készül szűrő, az olvasási pathway közvetlenül a data-oldalakban keres. Nem esik vissza Bloom szűrőre.

Az ujjnyomat tartalmának sérülését a layout ellenőrzéssel nem lehet kimutatni. Az olvasó rétegnek először a külső crc32-t kell ellenőriznie, majd a `Ref::from_parts`-ot hívni; az ellenőrzés kihagyása miatt létező kulcs hamislag nemlétezőnek minősülhet. Layout-inkonzisztencia esetén `Error::InvalidLayout` vagy `Error::LengthMismatch` következik.

A megvalósítás a [fearless_simd](https://crates.io/crates/fearless_simd), a [libm](https://crates.io/crates/libm), a [thiserror](https://crates.io/crates/thiserror) és az [ihash](https://crates.io/crates/ihash) könyvtárakra támaszkodik; ezek mindegyike `no_std` környezetben is használható. A `std` funkció bekapcsolásakor a `FastLocalBloom`, a `FastBloom` és a `Ribbon` a `fearless_simd` segítségével automatikusan aktiválja a platformokon átívelő vektoros gyorsítást; annak hiányában skaláris megvalósításra vált.
