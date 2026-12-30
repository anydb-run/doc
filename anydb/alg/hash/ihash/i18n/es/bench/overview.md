## Evaluación de rendimiento

A continuación se resumen los resultados de promedio geométrico interplataforma obtenidos en 6 hosts de prueba (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Para la clasificación completa de 16 grupos de algoritmos y la lista de fallos, ver [smhasher3](https://crates.io/crates/smhasher3).

Los detalles del desglose por niveles y los gráficos de cada plataforma se encuentran al final del documento en [Detalles de la evaluación de rendimiento](#detalles-de-la-evaluación-de-rendimiento).

![Comparación del rendimiento medio geométrico interplataforma](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Las bibliotecas de referencia incluyen [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versión AES `lh_aes` y versión puramente aritmética `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` y `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) y la biblioteca estándar `std`.

Throughput geométrico medio entre máquinas en escenarios de fragmentos (unidad: GiB/s; cuanto mayor sea el valor, más rápido):

| Algoritmo     | slice corta 4..=128 B | slice larga 256 B..=256 KiB | slice corta aleatoria | Media geométrica |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                       39.40 |                  4.15 |            17.66 |
| gxhash4       |                  6.26 |                       37.50 |                  4.02 |            16.42 |
| foldhash_fast |                  5.31 |                       13.77 |                  3.51 |             8.87 |
| lh_aes        |                  2.30 |                       27.62 |                  1.85 |             8.76 |
| lanehash64    |                  2.94 |                       19.97 |                  2.11 |             8.25 |
| xxh3          |                  4.04 |                       13.93 |                  2.59 |             7.86 |
| ahash         |                  4.20 |                       13.00 |                  3.30 |             7.71 |

`HashMap` multiclave: throughput geométrico medio entre máquinas (10.000 claves, incluye URLs de 32..=59 B, unidad: Mop/s; cuanto mayor sea el valor, más rápido):

| Hasheador        | Lectura/escritura u64 | Lectura/escritura de cadena corta | Lectura/escritura URL | Media geométrica total |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                 139.0 |                              33.6 |                  24.6 |                   48.6 |
| ihash            |                 128.6 |                              33.3 |                  24.9 |                   47.4 |
| foldhash_fast    |                 122.4 |                              33.0 |                  23.7 |                   45.7 |
| ahash            |                 110.7 |                              30.8 |                  23.6 |                   43.2 |
| foldhash_quality |                 111.3 |                              31.3 |                  22.4 |                   42.7 |
| gxhash4          |                 105.9 |                              29.8 |                  23.1 |                   41.8 |
| rapidhash        |                 106.9 |                              29.6 |                  21.3 |                   40.7 |
| std              |                  61.6 |                              26.3 |                  16.4 |                   29.9 |

Notas sobre calidad y escenarios:

- `gxhash4` no superó 4 suites de verificación de `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` y `foldhash_fast` omiten o simplifican la fase final de avalancha para acelerar la lectura/escritura de claves cortas, por lo que no superan la verificación de `SMHasher3`. El detalle completo de los fallos se encuentra en [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` en 32 / 64 / 128 / 256 bits superó con cero fallos las 20 suites de pruebas; ver [calidad del hash](#calidad-del-hash).
