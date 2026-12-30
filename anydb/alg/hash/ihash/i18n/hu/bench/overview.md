## Teljesítménymérés

A következőkben 6 valósan tesztelt gép (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) platformfüggetlen mértani átlagos teljesítményét foglaljuk össze; a teljes 16 algoritmus rangsor és a hibák listája a [smhasher3](https://crates.io/crates/smhasher3) oldalon található.

A platformonkénti kategóriák részletei és a diagramok a dokumentum végén található [Teljesítmény-elemzési részletek](#teljesítmény-elemzési-részletek) részben olvashatók.

![Platformfüggetlen mértani átlagos áteresztőképesség összehasonlítás](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Az összehasonlító könyvtárak: [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-alapú `lh_aes` és tisztán aritmetikai `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` és `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) valamint a standard könyvtár `std`.

Vágat-jellegű szcenáριók többgép közötti geometriai átlagos sávszélessége (egység: GiB/s; nagyobb érték = gyorsabb):

| Algoritmus    | Rövid vágatok 4..=128 B | Hosszú vágatok 256 B..=256 KiB | Véletlen rövid vágatok | Geometriai átlag |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                    6.92 |                          39.40 |                   4.15 |            17.66 |
| gxhash4       |                    6.26 |                          37.50 |                   4.02 |            16.42 |
| foldhash_fast |                    5.31 |                          13.77 |                   3.51 |             8.87 |
| lh_aes        |                    2.30 |                          27.62 |                   1.85 |             8.76 |
| lanehash64    |                    2.94 |                          19.97 |                   2.11 |             8.25 |
| xxh3          |                    4.04 |                          13.93 |                   2.59 |             7.86 |
| ahash         |                    4.20 |                          13.00 |                   3.30 |             7.71 |

`HashMap` többkulcsos típus többgép közötti geometriai átlagos sávszélessége (10 000 kulcs, 32..=59 B hosszú URL-eket is tartalmaz; egység: Mop/s; nagyobb érték = gyorsabb):

| Hashelő          | u64 olvasás/írás | Rövid sztringek olvasás/írás | URL-ek olvasás/írás | Összesített geometriai átlag |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |            139.0 |                         33.6 |                24.6 |                         48.6 |
| ihash            |            128.6 |                         33.3 |                24.9 |                         47.4 |
| foldhash_fast    |            122.4 |                         33.0 |                23.7 |                         45.7 |
| ahash            |            110.7 |                         30.8 |                23.6 |                         43.2 |
| foldhash_quality |            111.3 |                         31.3 |                22.4 |                         42.7 |
| gxhash4          |            105.9 |                         29.8 |                23.1 |                         41.8 |
| rapidhash        |            106.9 |                         29.6 |                21.3 |                         40.7 |
| std              |             61.6 |                         26.3 |                16.4 |                         29.9 |

Minőség és szcenáριók leírása:

- `gxhash4` nem telt át a `SMHasher3` 4 tesztjein (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` és `foldhash_fast` a rövid kulcsok ír-olvasásának gyorsítása érdekében elhagyta vagy egyszerűsítette a lavinázási lezárást, ezért nem teltek át a `SMHasher3` teszteken; a teljes hibarészletek a [smhasher3](https://crates.io/crates/smhasher3) alatt érhetők el.
- Az `ihash` 32 / 64 / 128 / 256 bites változatai mind zéró hibával teljesítették a 20 ellenőrzési tesztet, lásd a [Hashminőség](#hashminőség) részt.
