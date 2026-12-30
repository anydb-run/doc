## Deuchainn Coileantachd

Tha an t-àichead a leanas a' cuirmheasachadh coileanaidh mheadhan gheomadaireachd thar-platafoim air 6 còragh-deuchaidh (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); faic [smhasher3](https://crates.io/crates/smhasher3) airson liosta reat shlaighte nan 16 seata algorithm is liosta nan fhalbh.

Tha mion-fhiosrachadh mu na h-ìrean gach platfòrm agus na grafagan aig deireadh an tèist: [Mion-sgrùdadh Feartachaidh](#Mion-sgrùdadh-feartachaidh).

![Coimeas tro-thuaradh mheadhan gheomadaireachd thar-platafoim](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Tha na leabharlannan-tagr a' gabhail a-steach [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (dreach AES `lh_aes` is dreach àireamhaireachd fhaire `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` is `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) is an leabharlann-riaghaltas `std`.

Sruth-adhartachaidh cuibhneas geoimeatrach eadar-òst ann an sginn-riochdan sleamhnach (aonadan GiB/s, 's e an luach as motha as luaithe):

| Algas         | sliseag ghoirid 4..=128 B | sliseag fhada 256 B..=256 KiB | sliseag ghoirid air thuaiream | cuibheas geoimeatrach |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                      6.92 |                         39.40 |                          4.15 |                 17.66 |
| gxhash4       |                      6.26 |                         37.50 |                          4.02 |                 16.42 |
| foldhash_fast |                      5.31 |                         13.77 |                          3.51 |                  8.87 |
| lh_aes        |                      2.30 |                         27.62 |                          1.85 |                  8.76 |
| lanehash64    |                      2.94 |                         19.97 |                          2.11 |                  8.25 |
| xxh3          |                      4.04 |                         13.93 |                          2.59 |                  7.86 |
| ahash         |                      4.20 |                         13.00 |                          3.30 |                  7.71 |

Sruth-adhartachaidh cuibhneas geoimeatrach eadar-òst `HashMap` iom-dh' euceall (10,000 euceall, 's e 32..=59 B URL an sàs, aonadan Mop/s, 's e an luach as motha as luaithe):

| Hasair           | u64 leughadh/sgrìobhadh | leughadh/sgrìobhadh sreang goirid | leughadh/sgrìobhadh URL | cuibheas geoimeatrach iomlan |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                   139.0 |                              33.6 |                    24.6 |                         48.6 |
| ihash            |                   128.6 |                              33.3 |                    24.9 |                         47.4 |
| foldhash_fast    |                   122.4 |                              33.0 |                    23.7 |                         45.7 |
| ahash            |                   110.7 |                              30.8 |                    23.6 |                         43.2 |
| foldhash_quality |                   111.3 |                              31.3 |                    22.4 |                         42.7 |
| gxhash4          |                   105.9 |                              29.8 |                    23.1 |                         41.8 |
| rapidhash        |                   106.9 |                              29.6 |                    21.3 |                         40.7 |
| std              |                    61.6 |                              26.3 |                    16.4 |                         29.9 |

Mion-fhiosrachadh càileachd is sginn-riochdan:

- Cha do dh' fhàg `gxhash4` na 4 dheuchainn `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- Airson leugh/sgrìobh euceall ghoirid a luathachadh, dh' fhàg `fxhash` is `foldhash_fast` an t-eadar-ghnìomh sneachda no dh' fhuaslaich iad, agus cha do dh' fhàg iad deuchainn `SMHasher3`; thoir sùil air [smhasher3](https://crates.io/crates/smhasher3) airson mion-fhiosrachadh slàn air an teàrnaidh.
- Chaidh na 32 / 64 / 128 / 256 bitichean de `ihash` tron uile 20 seata de dheuchainnean gun fheadhainn sam bith; faic [Càileachd Hash](#Càileachd-hash) airson mion-fhiosrachaidh.
