## Prestasietesting

Hier word die krusplatform-geometriese gemiddelde werkverrigting oor 6 daadwerklik geteste hosts (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) saamgevat. Die volledige lys van 16 algoritme-sette en die mislukkinglys is te vind in [smhasher3](https://crates.io/crates/smhasher3).

Sien die kategorie-detaille en grafieke per platform onder aan die einde in [Prestasietestingbeskrywing](#Prestasietestingbeskrywing).

![Krusplatform-geometriese gemiddelde deurgangspoed-vergelyking](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Die verwysingsbibliotek sluit in [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-weergawe `lh_aes` en puur aritmetiese weergawe `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` en `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) en die standaardbibliotek `std`.

Geometriese gemiddelde deurvoer oor al die gashere vir snyvelscene (eenheid GiB/s, hoe groter die waarde, hoe vinniger):

| Algoritme     | Kort snit 4..=128 B | Lang snit 256 B..=256 KiB | Lukke kort snit | Meetkundige gemiddelde |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                6.92 |                     39.40 |            4.15 |                  17.66 |
| gxhash4       |                6.26 |                     37.50 |            4.02 |                  16.42 |
| foldhash_fast |                5.31 |                     13.77 |            3.51 |                   8.87 |
| lh_aes        |                2.30 |                     27.62 |            1.85 |                   8.76 |
| lanehash64    |                2.94 |                     19.97 |            2.11 |                   8.25 |
| xxh3          |                4.04 |                     13.93 |            2.59 |                   7.86 |
| ahash         |                4.20 |                     13.00 |            3.30 |                   7.71 |

Geometriese gemiddelde deurvoer oor al die gashere vir `HashMap` met meervoudige sleuteltipes (10 000 sleutels, insluitende 32..=59 B URL's, eenheid Mop/s, hoe groter die waarde, hoe vinniger):

| Hasjser          | u64 lees/skryf | Kort string lees/skryf | URL lees/skryf | Totale meetkundige gemiddelde |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |          139.0 |                   33.6 |           24.6 |                          48.6 |
| ihash            |          128.6 |                   33.3 |           24.9 |                          47.4 |
| foldhash_fast    |          122.4 |                   33.0 |           23.7 |                          45.7 |
| ahash            |          110.7 |                   30.8 |           23.6 |                          43.2 |
| foldhash_quality |          111.3 |                   31.3 |           22.4 |                          42.7 |
| gxhash4          |          105.9 |                   29.8 |           23.1 |                          41.8 |
| rapidhash        |          106.9 |                   29.6 |           21.3 |                          40.7 |
| std              |           61.6 |                   26.3 |           16.4 |                          29.9 |

Kwaliteit- en scenetoeliggings:

- `gxhash4` het nie die 4 toetse in `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`) geslaag nie.
- `fxhash` en `foldhash_fast` het die sneeuwa-eindverwerking vir vinniger kort sleutellees/skryf weggelaat of vereenvoudig, en het nie die `SMHasher3`-toetse geslaag nie. Die volledige mislukkingdetails is beskikbaar by [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` se 32 / 64 / 128 / 256-bit-weergawes het almal met nul tekortkominge alle 20 toetsstelle geslaag; sien [Hashkwaliteit](#hashkwaliteit).
