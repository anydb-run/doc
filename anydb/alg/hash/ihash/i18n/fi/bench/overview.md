## Suorituskyvyn benchmarkaus

Alla on kooste 6 testatun isännän (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) poikkialtaisten geometristen keskiarvojen suorituskyvystä. Täydellinen lista 16 algoritmiryhmästä ja epäonnistumisluettelo löytyvät osoitteesta [smhasher3](https://crates.io/crates/smhasher3).

Alustakohtaisten tasoluokitusten yksityiskohdat ja kaaviot löytyvät artikkelin lopusta kohdasta [Suorituskykyarvioinnin yksityiskohdat](#suorituskykyarvioinnin-ysityiskohdat).

![Poikkialtaisten geometristen keskiarvojen läpäisytehon vertailu](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Vertailukirjastot sisältävät [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-versio `lh_aes` ja puhtaan aritmetiikan versio `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` ja `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) sekä standardikirjaston `std`.

Viilutilanteiden alustarajapintaisten geometrinen keskiarvo läpäisy (yksikkö GiB/s, mitä suurempi, sitä nopeampi):

| Algoritmi     | Lyhyt leikkaus 4..=128 B | Pitkä leikkaus 256 B..=256 KiB | Satunnainen lyhyt leikkaus | Geometrinen keskiarvo |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                     6.92 |                          39.40 |                       4.15 |                 17.66 |
| gxhash4       |                     6.26 |                          37.50 |                       4.02 |                 16.42 |
| foldhash_fast |                     5.31 |                          13.77 |                       3.51 |                  8.87 |
| lh_aes        |                     2.30 |                          27.62 |                       1.85 |                  8.76 |
| lanehash64    |                     2.94 |                          19.97 |                       2.11 |                  8.25 |
| xxh3          |                     4.04 |                          13.93 |                       2.59 |                  7.86 |
| ahash         |                     4.20 |                          13.00 |                       3.30 |                  7.71 |

`HashMap` -monityyppiset avainviilut, alustarajapintaisten geometrinen keskiarvo läpäisy (10 000 avainta, sisältäen 32..=59 B URL:t, yksikkö Mop/s, mitä suurempi, sitä nopeampi):

| Hashi            | u64:n luku/kirjoitus | Lyhyen merkkijonon luku/kirjoitus | URL:n luku/kirjoitus | Yhteinen geometrinen keskiarvo |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                139.0 |                              33.6 |                 24.6 |                           48.6 |
| ihash            |                128.6 |                              33.3 |                 24.9 |                           47.4 |
| foldhash_fast    |                122.4 |                              33.0 |                 23.7 |                           45.7 |
| ahash            |                110.7 |                              30.8 |                 23.6 |                           43.2 |
| foldhash_quality |                111.3 |                              31.3 |                 22.4 |                           42.7 |
| gxhash4          |                105.9 |                              29.8 |                 23.1 |                           41.8 |
| rapidhash        |                106.9 |                              29.6 |                 21.3 |                           40.7 |
| std              |                 61.6 |                              26.3 |                 16.4 |                           29.9 |

Laatu ja tilanteiden selitys:

- `gxhash4` ei läpäissyt `SMHasher3`:n 4 testiä (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` ja `foldhash_fast` ovat karsineet tai yksinkertaistaneet lavina-asteen loppuvaiheen lyhyiden avainten luku- ja kirjoitusnopeuden parantamiseksi, eikä ne läpäisseet `SMHasher3`:n testiä. Täydellinen epäonnistumisten erittely löytyy osoitteesta [smhasher3](https://crates.io/crates/smhasher3).
- `ihash`:n 32, 64, 128 ja 256 bittiset versiot läpäisivät kaikki 20 testisarjaa ilman yhtään epäonnistumista. Lisätietoja kohdassa [Hashin laatu](#hashin-laatu).
