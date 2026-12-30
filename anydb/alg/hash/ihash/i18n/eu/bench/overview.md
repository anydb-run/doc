## Errendimendu-evaluazioa

Hona hemen 6 ostalari probatuen (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) platformuz gaindiko batez besteko geometrikoen emaitza orokorra; algoritmoen 16 talderen ranking osoa eta porrot zerrenda [smhasher3](https://crates.io/crates/smhasher3) aukeran daude.

Plataforma bakoitzaren mailakatzearen xehetasunak eta grafikoak testuaren amaieran daude [Errendimendu-ebaluazioaren xehetasunak](#Errendimendu-ebaluazioaren xehetasunak).

![Plataformen arteko batez besteko geometrikoen soildurraren konparazioa](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Konparatzen dituen liburutegiak honako hauek dira: [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES bertsioa `lh_aes` eta kalkulu-purua bertsioa `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` eta `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) eta estandar liburutegia `std`.

Zatiketaren kasuetan plataforma arteko batez besteko geometrikoaren iragazketa-abiadura (GiB/s unitatean; zenbatzaile handiagoa = azkarrago):

| Algoritmoa    | Zatiki laburra 4..=128 B | Zatiki luze 256 B..=256 KiB | Ausazko zatiki laburra | Batez besteko geometrikoa |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                     6.92 |                       39.40 |                   4.15 |                     17.66 |
| gxhash4       |                     6.26 |                       37.50 |                   4.02 |                     16.42 |
| foldhash_fast |                     5.31 |                       13.77 |                   3.51 |                      8.87 |
| lh_aes        |                     2.30 |                       27.62 |                   1.85 |                      8.76 |
| lanehash64    |                     2.94 |                       19.97 |                   2.11 |                      8.25 |
| xxh3          |                     4.04 |                       13.93 |                   2.59 |                      7.86 |
| ahash         |                     4.20 |                       13.00 |                   3.30 |                      7.71 |

`HashMap` gako anitz motako plataforma arteko batez besteko geometrikoaren iragazketa-abiadura (10.000 gako, 32..=59 B URL barne, Mop/s unitatean; zenbatzaile handiagoa = azkarrago):

| Erramatala       | u64 irakurketa/idazketa | Kate laburren irakurketa/idazketa | URL irakurketa/idazketa | Batez besteko geometriko orokorra |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                   139.0 |                              33.6 |                    24.6 |                              48.6 |
| ihash            |                   128.6 |                              33.3 |                    24.9 |                              47.4 |
| foldhash_fast    |                   122.4 |                              33.0 |                    23.7 |                              45.7 |
| ahash            |                   110.7 |                              30.8 |                    23.6 |                              43.2 |
| foldhash_quality |                   111.3 |                              31.3 |                    22.4 |                              42.7 |
| gxhash4          |                   105.9 |                              29.8 |                    23.1 |                              41.8 |
| rapidhash        |                   106.9 |                              29.6 |                    21.3 |                              40.7 |
| std              |                    61.6 |                              26.3 |                    16.4 |                              29.9 |

Kalitatea eta esketak azalpenak:

- `gxhash4` ez du `SMHasher3`-en 4 egiaztapen-multzorik gainditu (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` eta `foldhash_fast` gako laburretako irakurketa/idatziak azkartzeko azken zelatarazketa-pasuak utzi edo sinplifika dute, eta ez dute `SMHasher3` egiaztapenik gainditu; porrota xehetasun osokoak [smhasher3](https://crates.io/crates/smhasher3) ikus ditzakezu.
- `ihash`-en 32 / 64 / 128 / 256 bit-ek porrotik gabe 20 probaketa-talde guztiak gainditu dituzte; xehetasunak [Hash kalitatea](#hash-kalitatea) atalean.
