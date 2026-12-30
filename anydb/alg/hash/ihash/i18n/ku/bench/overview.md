## Nirxandina performansê

Li jê performansa navîna geometrî ya 6 hostên ceribandî (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) li ser platformên cuda hatiye berhevkirin; lîsteya temam a 16 koma algorîtm û lîsteya sernehatî li [smhasher3](https://crates.io/crates/smhasher3) ye.

Jûmûra detayên rêzebeşî û diyagramên her platformê li dawîya belgeyê bibînin – [Detayên Pêşveçûna Karîgeriyê](#detayên-pêşveçûna-karîgeriyê).

![Berhevkirina leza navîna geometrî ya li ser platformên cuda](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Pirtûkxaneyên berawirdiyê ev in: [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (guhertoya AES `lh_aes` û guhertoya tenê arîtmetîk `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` û `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) û pirtûkxaneya standard `std`.

Di senaryoyên perçeyan de berhemanîna navînî ya geometrîk a navbera makîneyan (bi GiB/s; her ku nirx mezintir be, ew qas zûtir e):

| Algorîtm      | Perçê kurt 4..=128 B | Perçê dirêj 256 B..=256 KiB | Perçê kurt ê rasthatinî | Navînya geometrîk |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                 6.92 |                       39.40 |                    4.15 |             17.66 |
| gxhash4       |                 6.26 |                       37.50 |                    4.02 |             16.42 |
| foldhash_fast |                 5.31 |                       13.77 |                    3.51 |              8.87 |
| lh_aes        |                 2.30 |                       27.62 |                    1.85 |              8.76 |
| lanehash64    |                 2.94 |                       19.97 |                    2.11 |              8.25 |
| xxh3          |                 4.04 |                       13.93 |                    2.59 |              7.86 |
| ahash         |                 4.20 |                       13.00 |                    3.30 |              7.71 |

`HashMap`: berhemanîna navînî ya geometrîk a navbera makîneyan ji bo cureyên cuda yên kilîdan (10,000 kilîd, tevî URLên 32..=59 B, bi Mop/s; her ku nirx mezintir be, ew qas zûtir e):

| Hîşer            | Xwendin/nûskirina u64 | Xwendin/nûskirina zincîra kurt | Xwendin/nûskirina URL | Navînya geometrîk a giştî |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                 139.0 |                           33.6 |                  24.6 |                      48.6 |
| ihash            |                 128.6 |                           33.3 |                  24.9 |                      47.4 |
| foldhash_fast    |                 122.4 |                           33.0 |                  23.7 |                      45.7 |
| ahash            |                 110.7 |                           30.8 |                  23.6 |                      43.2 |
| foldhash_quality |                 111.3 |                           31.3 |                  22.4 |                      42.7 |
| gxhash4          |                 105.9 |                           29.8 |                  23.1 |                      41.8 |
| rapidhash        |                 106.9 |                           29.6 |                  21.3 |                      40.7 |
| std              |                  61.6 |                           26.3 |                  16.4 |                      29.9 |

Ravvekirina kalîte û senaryoyan:

- `gxhash4` di 4 komên testên `SMHasher3` de derbas nebû (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` û `foldhash_fast` ji bo bilezkirina xwendin û nivîsandina kilîdên kurt qedandina avalansê danîn an hêsan kirin, di testa `SMHasher3` de derbas nebûn; hûrgiliyên temam ên têkçûnê li [smhasher3](https://crates.io/crates/smhasher3) hene.
- `ihash` li ser pîvanên 32 / 64 / 128 / 256 bitê hemûyan bi sifir serxwestî ji 20 set testan derbas bû; hûrgilî li [Calîndiya Hasîşê](#calîndiya-hasîşê).
