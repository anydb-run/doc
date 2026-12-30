## Errendimendu-ebaluazioaren xehetasunak

Beherakoan, neurtutako 6 ostalariz banan-banan, fluxu-lerro-diagramak, zati laburren eta luzeen arteko konparaketa, `HashMap` fluxua, zabalera bit anitzeko batez bestekoak eta plataforma arteko koherentzia zerrendatzen dira.

16 algoritmo-talderen osoko sailkapena, 13 maila guztien xehetasunak eta algoritmo bakoitzeko ez-lortutako proben zerrenda [smhasher3](https://crates.io/crates/smhasher3) barruan jasota daude.

### Apple M2 Max

macOS, `aarch64`, 12 nukleo, konpilaketan `+neon,+aes,+sha2` gaituta, `ARMv8 AES + NEON` euskarria egiaztatuta.

![Apple M2 Max bolumen-konparaketa](https://x-0.kdns.fr/r8DExyjxq772c7UbLvJI2Pf7unptK97ukxGXW4yQGQI)

Zati laburren iragankortasuna (4..=128 B, unitatea GiB/s):

| algoritmo     |  4 B |  8 B |  16 B |  32 B |  64 B | 128 B | laburren batez besteko mozketa bidezka | giltza laburren batez bestekoa |
| ------------- | ---: | ---: | ----: | ----: | ----: | ----: | ---------: | -------: |
| ihash         | 3.33 | 7.27 | 15.72 | 24.31 | 35.36 | 47.72 |                                  13.77 |                          15.81 |
| gxhash4       | 3.45 | 7.15 | 15.32 | 20.28 | 32.42 | 42.27 |                                   8.88 |                          14.80 |
| lh_aes        | 1.08 | 2.26 |  4.37 |  8.31 |  9.65 | 23.62 |                                   4.55 |                           5.22 |
| lanehash64    | 1.70 | 3.46 |  6.85 | 11.95 | 16.08 | 14.24 |                                   5.30 |                           6.92 |
| foldhash_fast | 4.03 | 9.49 | 19.36 | 13.51 | 21.61 | 36.61 |                                   8.85 |                          14.12 |
| xxh3          | 2.32 | 5.01 |  9.27 | 12.08 | 14.91 | 17.52 |                                   5.73 |                           8.36 |
| ahash         | 2.75 | 5.77 | 12.77 | 16.35 | 18.96 | 20.25 |                                   7.93 |                          10.41 |

Zati luzeren iragankortasuna (256 B..=256 KiB, unitatea GiB/s):

| algoritmo     | 256 B | 512 B | 1 KiB |  4 KiB | 16 KiB | 64 KiB | 256 KiB | giltza luzeen batez bestekoa | baldintza guztietako batez bestekoa |
| ------------- | ----: | ----: | ----: | -----: | -----: | -----: | ------: | -------: | -------: |
| ihash         | 57.27 | 77.77 | 88.93 | 109.30 | 117.57 | 121.52 |   80.00 |                        90.44 |                               40.44 |
| gxhash4       | 64.35 | 77.75 | 92.33 | 109.67 | 118.27 | 118.99 |   80.16 |                        92.32 |                               39.66 |
| lh_aes        | 37.47 | 40.48 | 56.42 |  70.82 |  82.89 |  85.08 |   80.40 |                        61.78 |                               19.74 |
| lanehash64    | 18.33 | 20.81 | 25.50 |  41.15 |  48.36 |  50.76 |   51.25 |                        33.80 |                               16.26 |
| foldhash_fast | 36.75 | 36.50 | 40.30 |  41.09 |  41.01 |  41.25 |   39.98 |                        39.51 |                               24.57 |
| xxh3          | 25.09 | 31.08 | 34.48 |  35.42 |  33.67 |  33.28 |   33.00 |                        32.11 |                               17.25 |
| ahash         | 20.87 | 20.92 | 18.60 |  16.73 |  16.24 |  16.08 |   15.90 |                        17.79 |                               13.89 |

`HashMap` gako mota anitzeko irakurketa eta idazketako iragankortasuna (unitatea Mop/s):

| hasher           | u64 idazki | u64 kontsulta | elenko labur idazki | elenko labur kontsulta | URL idazki | URL kontsulta | bazeko batez besteko geometrikoa |
| ---------------- | -----: | -----: | -----: | -----: | -----: | -----: | -------: |
| ihash            |      263.2 |         521.8 |                53.4 |                  163.3 |       47.4 |         129.8 |                            139.5 |
| gxhash4          |      242.2 |         481.9 |                42.1 |                  157.4 |       35.0 |         126.7 |                            122.8 |
| foldhash_fast    |      264.3 |         517.3 |                54.6 |                  171.1 |       44.5 |         124.4 |                            138.5 |
| foldhash_quality |      257.0 |         444.4 |                52.4 |                  154.6 |       42.8 |         111.6 |                            128.1 |
| rapidhash        |      256.4 |         443.6 |                48.1 |                  156.8 |       41.2 |         108.2 |                            125.1 |
| ahash            |      250.0 |         432.4 |                47.4 |                  145.3 |       41.7 |         103.0 |                            121.4 |
| fxhash           |      260.3 |         572.8 |                55.1 |                  159.9 |       49.6 |         116.5 |                            140.2 |
| std              |      123.1 |         148.3 |                55.7 |                   83.8 |       33.8 |          49.0 |                             72.2 |

Bit-zabalera anitzeko, irteera hedatuko eta software puruaren erreserbako batez besteko geometrikoa (unitatea GiB/s):

| hash32 | hash64 | hash128 | hash256 | hash_xof | Stream | cpu erreserba | lanehash64 |
| -----: | -----: | ------: | ------: | -------: | -----: | -------: | ---------: |
|  69.81 |  69.47 |   69.71 |   68.70 |    22.10 |  24.67 |     2.85 |      15.60 |

### Intel Xeon Platinum 8269CY

Linux, `x86_64`, 4 nukleo, konpilaketan `+sse2,+aes` gaituta, `AVX-512F + AVX2 + AES-NI` euskarria egiaztatuta.

![Intel Xeon Platinum 8269CY bolumen-konparaketa](https://x-0.kdns.fr/TRkLquc0B2ecKDxFQO--6qQ4dKBlkTkG_B4xg5nR1V8)

Zati laburren iragankortasuna (4..=128 B, unitatea GiB/s):

| algoritmo     |  4 B |  8 B | 16 B | 32 B |  64 B | 128 B | laburren batez besteko mozketa bidezka | giltza laburren batez bestekoa |
| ------------- | ---: | ---: | ---: | ---: | ----: | ----: | ---------: | -------: |
| ihash         | 1.42 | 2.89 | 6.17 | 9.88 | 12.13 | 16.90 |                                   3.40 |                           6.09 |
| gxhash4       | 1.19 | 2.42 | 6.24 | 9.47 |  7.12 | 13.54 |                                   3.49 |                           5.04 |
| lh_aes        | 0.48 | 0.94 | 1.88 | 3.64 |  2.30 |  8.96 |                                   1.78 |                           2.00 |
| lanehash64    | 0.64 | 1.27 | 2.56 | 5.19 |  3.38 |  5.98 |                                   1.82 |                           2.45 |
| foldhash_fast | 1.63 | 3.79 | 7.62 | 4.86 |  6.56 | 11.76 |                                   3.19 |                           5.10 |
| xxh3          | 0.97 | 1.91 | 4.09 | 5.51 |  6.91 |  9.48 |                                   2.58 |                           3.73 |
| ahash         | 1.10 | 2.15 | 4.25 | 7.42 |  9.91 | 10.79 |                                   3.32 |                           4.47 |

Zati luzeren iragankortasuna (256 B..=256 KiB, unitatea GiB/s):

| algoritmo     | 256 B | 512 B | 1 KiB | 4 KiB | 16 KiB | 64 KiB | 256 KiB | giltza luzeen batez bestekoa | baldintza guztietako batez bestekoa |
| ------------- | ----: | ----: | ----: | ----: | -----: | -----: | ------: | -------: | -------: |
| ihash         | 21.62 | 28.45 | 31.88 | 34.16 |  37.56 |  39.10 |   39.26 |                        32.54 |                               15.02 |
| gxhash4       | 22.42 | 28.36 | 29.80 | 29.88 |  36.99 |  38.14 |   38.71 |                        31.52 |                               13.53 |
| lh_aes        | 15.14 | 16.29 | 24.11 | 27.92 |  35.76 |  35.81 |   37.85 |                        26.01 |                                7.96 |
| lanehash64    |  8.72 | 16.82 | 28.80 | 51.46 |  63.94 |  57.43 |   59.00 |                        33.47 |                               10.02 |
| foldhash_fast | 13.73 | 14.67 | 17.21 | 18.02 |  18.92 |  17.29 |   16.83 |                        16.58 |                                9.62 |
| xxh3          |  8.21 | 10.77 | 12.99 | 13.59 |  13.97 |  13.94 |   13.14 |                        12.19 |                                7.06 |
| ahash         | 11.99 | 15.18 | 17.40 | 18.98 |  19.36 |  19.59 |   19.42 |                        17.19 |                                9.23 |

`HashMap` gako mota anitzeko irakurketa eta idazketako iragankortasuna (unitatea Mop/s):

| hasher           | u64 idazki | u64 kontsulta | elenko labur idazki | elenko labur kontsulta | URL idazki | URL kontsulta | bazeko batez besteko geometrikoa |
| ---------------- | -----: | -----: | -----: | -----: | -----: | -----: | -------: |
| ihash            |      107.6 |         164.9 |                22.8 |                   61.9 |       18.0 |          40.7 |                             51.3 |
| gxhash4          |       79.3 |         126.5 |                18.3 |                   56.1 |       14.8 |          39.4 |                             42.6 |
| foldhash_fast    |      108.3 |         174.9 |                21.6 |                   65.4 |       17.9 |          39.6 |                             51.6 |
| foldhash_quality |       96.2 |         149.0 |                21.4 |                   62.6 |       18.1 |          35.7 |                             48.1 |
| rapidhash        |       96.8 |         148.7 |                20.0 |                   55.4 |       16.4 |          36.0 |                             46.0 |
| ahash            |       94.4 |         148.9 |                20.5 |                   58.6 |       16.3 |          39.4 |                             47.0 |
| fxhash           |      117.2 |         180.7 |                22.0 |                   67.7 |       17.9 |          43.3 |                             53.9 |
| std              |       50.3 |          59.5 |                18.6 |                   34.0 |       12.7 |          17.4 |                             27.3 |

Bit-zabalera anitzeko, irteera hedatuko eta software puruaren erreserbako batez besteko geometrikoa (unitatea GiB/s):

| hash32 | hash64 | hash128 | hash256 | hash_xof | Stream | cpu erreserba | lanehash64 |
| -----: | -----: | ------: | ------: | -------: | -----: | -------: | ---------: |
|  24.91 |  25.61 |   25.42 |   23.33 |     8.05 |  10.97 |     1.42 |      11.02 |

### AMD EPYC

Linux, `x86_64`, 8 nukleo, konpilaketan `+sse2,+aes` gaituta, `AVX2 + AES-NI` euskarria egiaztatuta.

![AMD EPYC bolumen-konparaketa](https://x-0.kdns.fr/XaSWe_Ef9mK_-pCpuBQkJdOvmhE4U2vI_Vmdppnm3Xo)

Zati laburren iragankortasuna (4..=128 B, unitatea GiB/s):

| algoritmo     |  4 B |  8 B | 16 B | 32 B |  64 B | 128 B | laburren batez besteko mozketa bidezka | giltza laburren batez bestekoa |
| ------------- | ---: | ---: | ---: | ---: | ----: | ----: | ---------: | -------: |
| ihash         | 1.47 | 2.90 | 5.91 | 9.12 | 11.99 | 15.80 |                                   3.68 |                           5.93 |
| gxhash4       | 1.19 | 2.33 | 5.63 | 7.54 | 10.49 | 14.73 |                                   3.99 |                           5.12 |
| lh_aes        | 0.46 | 0.91 | 1.91 | 2.87 |  3.74 |  8.36 |                                   1.51 |                           2.04 |
| lanehash64    | 0.69 | 1.45 | 2.54 | 4.54 |  3.57 |  5.45 |                                   2.03 |                           2.46 |
| foldhash_fast | 1.90 | 3.99 | 9.07 | 5.32 |  5.85 | 10.98 |                                   3.68 |                           5.36 |
| xxh3          | 0.91 | 1.82 | 3.51 | 6.68 |  8.28 |  9.69 |                                   2.54 |                           3.82 |
| ahash         | 1.22 | 2.40 | 2.10 | 7.25 |  4.53 | 13.46 |                                   3.51 |                           3.73 |

Zati luzeren iragankortasuna (256 B..=256 KiB, unitatea GiB/s):

| algoritmo     | 256 B | 512 B | 1 KiB | 4 KiB | 16 KiB | 64 KiB | 256 KiB | giltza luzeen batez bestekoa | baldintza guztietako batez bestekoa |
| ------------- | ----: | ----: | ----: | ----: | -----: | -----: | ------: | -------: | -------: |
| ihash         | 24.26 | 33.30 | 24.43 | 55.54 |  63.02 |  54.40 |   60.98 |                        41.96 |                               17.00 |
| gxhash4       | 21.96 | 31.31 | 20.54 | 40.61 |  40.41 |  41.01 |   31.70 |                        31.40 |                               13.60 |
| lh_aes        | 13.57 | 18.79 | 19.83 | 28.35 |  38.62 |  37.27 |   33.37 |                        25.43 |                                7.94 |
| lanehash64    |  7.96 |  8.60 | 16.03 | 32.85 |  38.32 |  45.22 |   44.59 |                        22.35 |                                8.08 |
| foldhash_fast | 11.46 |  7.87 | 16.25 | 16.14 |  17.99 |  16.93 |   18.82 |                        14.51 |                                9.16 |
| xxh3          |  6.25 | 10.75 | 12.89 | 14.04 |  13.34 |  14.20 |   12.32 |                        11.61 |                                6.95 |
| ahash         | 13.00 | 15.40 | 25.35 | 23.63 |  33.57 |  27.11 |   25.77 |                        22.38 |                                9.79 |

`HashMap` gako mota anitzeko irakurketa eta idazketako iragankortasuna (unitatea Mop/s):

| hasher           | u64 idazki | u64 kontsulta | elenko labur idazki | elenko labur kontsulta | URL idazki | URL kontsulta | bazeko batez besteko geometrikoa |
| ---------------- | -----: | -----: | -----: | -----: | -----: | -----: | -------: |
| ihash            |      109.8 |         155.9 |                24.1 |                   47.4 |       24.3 |          39.2 |                             51.5 |
| gxhash4          |       85.8 |         128.2 |                20.3 |                   41.2 |       17.5 |          37.1 |                             42.6 |
| foldhash_fast    |      114.0 |         143.8 |                25.3 |                   43.4 |       22.9 |          38.8 |                             50.2 |
| foldhash_quality |      110.6 |         153.0 |                24.3 |                   48.0 |       20.1 |          30.6 |                             48.0 |
| rapidhash        |       88.8 |         129.6 |                20.0 |                   40.7 |       16.3 |          30.0 |                             40.8 |
| ahash            |       92.8 |         122.0 |                19.6 |                   43.1 |       18.6 |          58.9 |                             46.8 |
| fxhash           |      117.7 |         165.1 |                22.1 |                   46.4 |       21.4 |          36.7 |                             50.0 |
| std              |       51.0 |          55.2 |                22.8 |                   36.2 |       16.5 |          19.6 |                             30.2 |

Bit-zabalera anitzeko, irteera hedatuko eta software puruaren erreserbako batez besteko geometrikoa (unitatea GiB/s):

| hash32 | hash64 | hash128 | hash256 | hash_xof | Stream | cpu erreserba | lanehash64 |
| -----: | -----: | ------: | ------: | -------: | -----: | -------: | ---------: |
|  26.75 |  29.57 |   27.40 |   19.86 |     7.95 |   6.71 |     1.36 |       7.38 |

### Qualcomm Technologies, Inc SDM845

Linux, `aarch64`, 1 nukleoa, konpilatzean `+neon,+aes` gaituta; neurketan `ARMv8 AES + NEON` onartzen dela erakutsi du.

![Qualcomm Technologies, Inc SDM845 bolumen-konparaketa](https://x-0.kdns.fr/pbzTAjUZFzbjwPDlfY0mzUkxn6UrOP_k98UyvJHe9uM)

Zati laburren iragankortasuna (4..=128 B, unitatea GiB/s):

| algoritmo     |  4 B |  8 B | 16 B | 32 B | 64 B | 128 B | laburren batez besteko mozketa bidezka | giltza laburren batez bestekoa |
| ------------- | ---: | ---: | ---: | ---: | ---: | ----: | ---------: | -------: |
| ihash         | 0.95 | 2.07 | 2.98 | 6.96 | 9.03 | 11.36 |                                   2.22 |                           4.02 |
| gxhash4       | 0.80 | 1.61 | 3.63 | 6.59 | 8.79 | 10.78 |                                   2.38 |                           3.78 |
| lh_aes        | 0.26 | 0.52 | 1.04 | 1.82 | 2.28 |  6.45 |                                   1.10 |                           1.25 |
| lanehash64    | 0.44 | 0.89 | 1.79 | 3.00 | 3.99 |  2.54 |                                   1.21 |                           1.67 |
| foldhash_fast | 0.74 | 1.56 | 3.09 | 2.21 | 3.07 |  4.86 |                                   1.70 |                           2.21 |
| xxh3          | 0.67 | 1.35 | 2.29 | 3.13 | 3.80 |  4.20 |                                   1.47 |                           2.17 |
| ahash         | 0.56 | 1.13 | 2.24 | 3.09 | 3.94 |  4.75 |                                   1.49 |                           2.09 |

Zati luzeren iragankortasuna (256 B..=256 KiB, unitatea GiB/s):

| algoritmo     | 256 B | 512 B | 1 KiB | 4 KiB | 16 KiB | 64 KiB | 256 KiB | giltza luzeen batez bestekoa | baldintza guztietako batez bestekoa |
| ------------- | ----: | ----: | ----: | ----: | -----: | -----: | ------: | -------: | -------: |
| ihash         | 15.99 | 20.30 | 21.52 | 24.52 |  26.85 |  26.35 |   15.41 |                        21.11 |                                9.81 |
| gxhash4       | 18.51 | 22.61 | 23.42 | 25.48 |  27.09 |  26.65 |   15.52 |                        22.36 |                                9.84 |
| lh_aes        |  9.95 |  9.76 | 13.32 | 17.40 |  19.78 |  19.98 |   16.08 |                        14.62 |                                4.70 |
| lanehash64    |  3.57 |  4.27 |  5.57 |  9.57 |  11.81 |  12.28 |   10.11 |                         7.38 |                                3.71 |
| foldhash_fast |  5.23 |  5.32 |  5.77 |  5.90 |   5.93 |   5.93 |    5.94 |                         5.71 |                                3.68 |
| xxh3          |  5.49 |  7.09 |  8.27 |  8.93 |   9.10 |   9.06 |    9.02 |                         8.02 |                                4.38 |
| ahash         |  5.10 |  5.38 |  5.40 |  5.60 |   5.65 |   5.64 |    5.66 |                         5.49 |                                3.51 |

`HashMap` gako mota anitzeko irakurketa eta idazketako iragankortasuna (unitatea Mop/s):

| hasher           | u64 idazki | u64 kontsulta | elenko labur idazki | elenko labur kontsulta | URL idazki | URL kontsulta | bazeko batez besteko geometrikoa |
| ---------------- | -----: | -----: | -----: | -----: | -----: | -----: | -------: |
| ihash            |       39.8 |          38.6 |                13.0 |                   18.3 |        9.4 |           9.9 |                             18.0 |
| gxhash4          |       36.3 |          35.2 |                12.4 |                   16.8 |        9.9 |          10.1 |                             17.3 |
| foldhash_fast    |       39.3 |          39.2 |                12.9 |                   17.7 |        9.4 |           9.8 |                             17.9 |
| foldhash_quality |       34.8 |          34.3 |                12.3 |                   16.4 |        8.9 |           9.4 |                             16.5 |
| rapidhash        |       34.6 |          34.0 |                11.9 |                   15.8 |        8.8 |           9.2 |                             16.2 |
| ahash            |       34.7 |          34.4 |                12.9 |                   18.0 |        9.6 |          10.2 |                             17.3 |
| fxhash           |       41.9 |          41.5 |                13.4 |                   18.1 |        9.9 |          10.4 |                             18.7 |
| std              |       28.0 |          43.4 |                12.1 |                   17.7 |        8.4 |           8.0 |                             16.1 |

Bit-zabalera anitzeko, irteera hedatuko eta software puruaren erreserbako batez besteko geometrikoa (unitatea GiB/s):

| hash32 | hash64 | hash128 | hash256 | hash_xof | Stream | cpu erreserba | lanehash64 |
| -----: | -----: | ------: | ------: | -------: | -----: | -------: | ---------: |
|  17.15 |  17.09 |   17.19 |   16.32 |     5.83 |   6.30 |     0.78 |       3.60 |

### ARM Neoverse-N1

Linux, `aarch64`, 6 nukleo, konpilaketan `+neon,+aes` gaituta, `ARMv8 AES + NEON` euskarria egiaztatuta.

![ARM Neoverse-N1 bolumen-konparaketa](https://x-0.kdns.fr/cFN5mF9YhfpzNYZAO1wpKJz0KYuceF3EeZO-RP7lpJA)

Zati laburren iragankortasuna (4..=128 B, unitatea GiB/s):

| algoritmo     |  4 B |  8 B | 16 B |  32 B |  64 B | 128 B | laburren batez besteko mozketa bidezka | giltza laburren batez bestekoa |
| ------------- | ---: | ---: | ---: | ----: | ----: | ----: | ---------: | -------: |
| ihash         | 1.36 | 3.00 | 6.97 | 10.92 | 13.86 | 16.61 |                                   3.29 |                           6.44 |
| gxhash4       | 1.55 | 3.15 | 6.58 | 10.11 | 12.02 | 14.37 |                                   3.47 |                           6.19 |
| lh_aes        | 0.37 | 0.78 | 1.55 |  2.57 |  3.26 |  8.79 |                                   1.45 |                           1.79 |
| lanehash64    | 0.64 | 1.35 | 2.71 |  4.20 |  4.98 |  4.66 |                                   1.72 |                           2.47 |
| foldhash_fast | 1.57 | 3.16 | 6.30 |  3.15 |  4.19 |  6.28 |                                   2.79 |                           3.70 |
| xxh3          | 0.98 | 1.99 | 3.43 |  4.31 |  5.15 |  5.68 |                                   2.02 |                           3.08 |
| ahash         | 0.65 | 1.30 | 2.59 |  3.67 |  4.63 |  5.35 |                                   2.31 |                           2.41 |

Zati luzeren iragankortasuna (256 B..=256 KiB, unitatea GiB/s):

| algoritmo     | 256 B | 512 B | 1 KiB | 4 KiB | 16 KiB | 64 KiB | 256 KiB | giltza luzeen batez bestekoa | baldintza guztietako batez bestekoa |
| ------------- | ----: | ----: | ----: | ----: | -----: | -----: | ------: | -------: | -------: |
| ihash         | 24.97 | 31.57 | 32.08 | 39.68 |  34.13 |  41.27 |   39.48 |                        34.29 |                               15.85 |
| gxhash4       | 23.68 | 29.92 | 32.70 | 37.96 |  32.12 |  42.89 |   36.78 |                        33.21 |                               15.29 |
| lh_aes        | 13.52 | 14.97 | 21.40 | 26.93 |  28.27 |  31.33 |   28.93 |                        22.57 |                                7.01 |
| lanehash64    |  5.83 |  6.75 |  8.63 | 15.31 |  17.32 |  19.92 |   16.45 |                        11.67 |                                5.70 |
| foldhash_fast |  6.27 |  5.89 |  5.94 |  6.28 |   6.13 |   6.21 |    5.50 |                         6.03 |                                4.81 |
| xxh3          |  9.24 | 11.52 | 13.34 | 14.27 |  14.46 |  14.50 |   12.41 |                        12.68 |                                6.60 |
| ahash         |  5.77 |  6.03 |  6.04 |  6.22 |   6.20 |   6.17 |    5.48 |                         5.98 |                                3.93 |

`HashMap` gako mota anitzeko irakurketa eta idazketako iragankortasuna (unitatea Mop/s):

| hasher           | u64 idazki | u64 kontsulta | elenko labur idazki | elenko labur kontsulta | URL idazki | URL kontsulta | bazeko batez besteko geometrikoa |
| ---------------- | -----: | -----: | -----: | -----: | -----: | -----: | -------: |
| ihash            |       72.6 |         174.8 |                22.6 |                   33.0 |       17.3 |          21.0 |                             38.9 |
| gxhash4          |       59.0 |         145.9 |                20.4 |                   33.2 |       17.9 |          23.1 |                             36.6 |
| foldhash_fast    |       72.3 |         168.0 |                20.7 |                   32.4 |       15.5 |          16.9 |                             35.9 |
| foldhash_quality |       67.5 |         141.0 |                18.4 |                   26.2 |       15.4 |          17.8 |                             32.8 |
| rapidhash        |       62.0 |         140.4 |                18.8 |                   29.2 |       14.8 |          16.7 |                             32.5 |
| ahash            |       58.6 |         141.7 |                20.9 |                   30.5 |       15.9 |          15.9 |                             33.2 |
| fxhash           |       80.2 |         196.2 |                23.2 |                   35.5 |       16.6 |          19.5 |                             40.2 |
| std              |       49.9 |          74.1 |                20.4 |                   22.4 |       14.6 |          13.8 |                             26.4 |

Bit-zabalera anitzeko, irteera hedatuko eta software puruaren erreserbako batez besteko geometrikoa (unitatea GiB/s):

| hash32 | hash64 | hash128 | hash256 | hash_xof | Stream | cpu erreserba | lanehash64 |
| -----: | -----: | ------: | ------: | -------: | -----: | -------: | ---------: |
|  26.88 |  27.05 |   27.09 |   25.84 |     6.99 |   7.82 |     1.34 |       5.62 |

### Intel Core i7-10510U

Windows, `x86_64`, 8 nukleo, konpilaketan `+sse2,+aes` gaituta, `AVX2 + AES-NI` euskarria egiaztatuta.

![Intel Core i7-10510U bolumen-konparaketa](https://x-0.kdns.fr/kpEqfASmmOLtqhDpFVDv2EGLl8JVJ5AFaEPaVm8b4Zs)

Zati laburren iragankortasuna (4..=128 B, unitatea GiB/s):

| algoritmo     |  4 B |  8 B |  16 B |  32 B |  64 B | 128 B | laburren batez besteko mozketa bidezka | giltza laburren batez bestekoa |
| ------------- | ---: | ---: | ----: | ----: | ----: | ----: | ---------: | -------: |
| ihash         | 0.88 | 3.99 |  7.99 | 13.08 | 17.16 | 26.96 |                                   4.04 |                           7.44 |
| gxhash4       | 0.98 | 2.90 |  9.13 |  9.89 | 16.43 | 22.46 |                                   4.16 |                           6.75 |
| lh_aes        | 0.56 | 1.45 |  2.90 |  4.74 |  5.36 | 14.42 |                                   2.06 |                           3.08 |
| lanehash64    | 0.82 | 2.13 |  4.26 |  7.04 |  7.02 |  7.78 |                                   2.15 |                           3.76 |
| foldhash_fast | 1.89 | 5.81 | 11.62 |  6.12 | 10.04 | 16.82 |                                   3.80 |                           7.13 |
| xxh3          | 1.18 | 2.82 |  5.39 |  8.05 | 11.87 | 15.21 |                                   2.72 |                           5.44 |
| ahash         | 1.47 | 3.52 |  5.02 | 10.27 | 14.07 | 15.94 |                                   4.06 |                           6.25 |

Zati luzeren iragankortasuna (256 B..=256 KiB, unitatea GiB/s):

| algoritmo     | 256 B | 512 B | 1 KiB | 4 KiB | 16 KiB | 64 KiB | 256 KiB | giltza luzeen batez bestekoa | baldintza guztietako batez bestekoa |
| ------------- | ----: | ----: | ----: | ----: | -----: | -----: | ------: | -------: | -------: |
| ihash         | 35.84 | 35.47 | 38.76 | 42.09 |  46.90 |  48.19 |   48.11 |                        41.87 |                               18.87 |
| gxhash4       | 34.44 | 36.43 | 35.92 | 41.22 |  45.75 |  48.24 |   47.25 |                        40.97 |                               17.82 |
| lh_aes        | 21.84 | 21.43 | 23.91 | 38.01 |  44.36 |  47.61 |   46.35 |                        32.89 |                               11.03 |
| lanehash64    | 12.18 | 13.92 | 22.18 | 42.78 |  37.81 |  54.12 |   53.62 |                        29.09 |                               11.32 |
| foldhash_fast | 19.91 | 17.91 | 21.50 | 21.52 |  22.11 |  21.69 |   21.39 |                        20.81 |                               12.70 |
| xxh3          | 12.04 | 13.33 | 13.14 | 17.90 |  18.62 |  18.60 |   18.63 |                        15.78 |                                9.65 |
| ahash         | 18.05 | 19.03 | 21.38 | 22.23 |  24.28 |  24.29 |   22.29 |                        21.53 |                               12.17 |

`HashMap` gako mota anitzeko irakurketa eta idazketako iragankortasuna (unitatea Mop/s):

| hasher           | u64 idazki | u64 kontsulta | elenko labur idazki | elenko labur kontsulta | URL idazki | URL kontsulta | bazeko batez besteko geometrikoa |
| ---------------- | -----: | -----: | -----: | -----: | -----: | -----: | -------: |
| ihash            |      126.4 |         199.2 |                11.9 |                   61.8 |       10.4 |          38.4 |                             44.1 |
| gxhash4          |       90.6 |         155.5 |                11.0 |                   56.4 |        8.8 |          37.2 |                             37.7 |
| foldhash_fast    |       70.4 |         201.6 |                11.9 |                   62.6 |       10.2 |          36.2 |                             39.7 |
| foldhash_quality |       66.5 |         173.3 |                11.9 |                   59.8 |       10.1 |          35.4 |                             37.9 |
| rapidhash        |       66.9 |         173.0 |                11.5 |                   55.6 |       10.2 |          33.8 |                             37.0 |
| ahash            |      113.5 |         175.7 |                11.7 |                   60.2 |        9.9 |          40.8 |                             42.2 |
| fxhash           |      140.4 |         220.3 |                12.7 |                   61.4 |       11.1 |          38.4 |                             46.6 |
| std              |       61.6 |          70.3 |                12.7 |                   36.5 |       10.6 |          22.6 |                             28.0 |

Bit-zabalera anitzeko, irteera hedatuko eta software puruaren erreserbako batez besteko geometrikoa (unitatea GiB/s):

| hash32 | hash64 | hash128 | hash256 | hash_xof | Stream | cpu erreserba | lanehash64 |
| -----: | -----: | ------: | ------: | -------: | -----: | -------: | ---------: |
|  30.90 |  31.53 |   31.60 |   29.35 |     9.95 |  12.93 |     1.73 |      10.88 |

### Plataforma arteko koherentzia

Ostalari bakoitzak, denbaramendua hasi aurretik, `0..=1100 B` bytez byteko luzeera bakoitza eta `4 KiB`, `16 KiB`, `64 KiB` (guztira 1.104 luzeera-taila × 3 hazia-taldea = 3.312 sarrera-taldea) auto-egiaztapena exekutatzen du.

Ostalaria hauko hardware-azelerazio bidea `ihash::cpu` software-soilik bidearekin bitz bit egiaztatuta dago, eta 6 arkitektura desberdineko ostalariek `hash32`, `hash64`, `hash128`, `hash256`, `hash_xof` eta `Stream` irteera guztietan guztiz bat datoz.
