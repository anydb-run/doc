Skripti i vlerësimit gjendet në [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench), duke përdorur parametrat e kompilimit `profile.bench` (`opt-level = 3, lto = "fat", codegen-units = 1`), me versionin krahasues `bitcode 0.6.9`:

- Apple M2 Max: `darwin · aarch64 · NEON`
- AMD EPYC: `linux · x86_64 · AVX2` (EPYC me IBPB)

### Apple M2 Max (`darwin · aarch64 · NEON`)

Tabella më poshtë regjistron kohën e ekzekutimit me një varg (vlerat në kllapa tregojnë ndryshimin e kohës krahasuar me `bitcode 0.6.9`; vlerat negative nënkuptojnë shpejtësi më të madhe):

| Bashkësi të dhënash | Librari | Serializim | Deserializim | Dekodim me referencë | Kompresim zstd |
| --- | --- | ---: | ---: | ---: | ---: |
| `log` | `bitcode 0.6.9` | 77.2 µs | 768.2 µs | 39.8 µs | 1.51 ms |
| `log` | `icode` | 91.8 µs (+18.9%) | 571.3 µs (-25.6%) | 33.3 µs (-16.4%) | 981.2 µs (-35.1%) |
| `mesh` | `bitcode 0.6.9` | 983.6 µs | 480.4 µs | - | 9.11 ms |
| `mesh` | `icode` | 614.7 µs (-37.5%) | 267.9 µs (-44.2%) | - | 6.67 ms (-26.8%) |
| `minecraft_savedata` | `bitcode 0.6.9` | 68.4 µs | 642.4 µs | 101.6 µs | 433.6 µs |
| `minecraft_savedata` | `icode` | 76.8 µs (+12.3%) | 495.1 µs (-22.9%) | 93.8 µs (-7.7%) | 69.4 µs (-84.0%) |
| `mk48` | `bitcode 0.6.9` | 513.3 µs | 1.17 ms | - | 1.68 ms |
| `mk48` | `icode` | 373.3 µs (-27.3%) | 1.12 ms (-4.4%) | - | 1.10 ms (-34.7%) |

### AMD EPYC (`linux · x86_64 · AVX2`)

Tabella më poshtë regjistron kohën e ekzekutimit me një varg (vlerat në kllapa tregojnë ndryshimin e kohës krahasuar me `bitcode 0.6.9`; vlerat negative nënkuptojnë shpejtësi më të madhe):

| Bashkësi të dhënash | Librari | Serializim | Deserializim | Dekodim me referencë | Kompresim zstd |
| --- | --- | ---: | ---: | ---: | ---: |
| `log` | `bitcode 0.6.9` | 226.6 µs | 4.02 ms | 109.3 µs | 4.64 ms |
| `log` | `icode` | 359.9 µs (+58.9%) | 2.09 ms (-48.1%) | 107.8 µs (-1.3%) | 2.66 ms (-42.7%) |
| `mesh` | `bitcode 0.6.9` | 3.56 ms | 1.91 ms | - | 34.63 ms |
| `mesh` | `icode` | 3.40 ms (-4.5%) | 1.69 ms (-11.7%) | - | 23.91 ms (-31.0%) |
| `minecraft_savedata` | `bitcode 0.6.9` | 236.2 µs | 2.13 ms | 327.1 µs | 1.23 ms |
| `minecraft_savedata` | `icode` | 318.2 µs (+34.7%) | 1.99 ms (-6.5%) | 321.5 µs (-1.7%) | 195.4 µs (-84.2%) |
| `mk48` | `bitcode 0.6.9` | 1.58 ms | 3.96 ms | - | 5.92 ms |
| `mk48` | `icode` | 1.33 ms (-16.2%) | 5.01 ms (+26.5%) | - | 4.14 ms (-30.1%) |

### Madhësia e kodimit dhe e kompresimit

Fluxi i daljes përdor formatin determinist me renditje little-endian; numri i byte-ve është plotësisht i njëjtë në të dyja platformat (njësia: byte):

| Bashkësi të dhënash | Librari | Madhësia origjinale | zlib | zstd |
| --- | --- | ---: | ---: | ---: |
| `log` | `bitcode 0.6.9` | 703710 | 288826 | 227322 |
| `log` | `icode` | 359683 (-48.9%) | 226464 (-21.6%) | 192806 (-15.2%) |
| `mesh` | `bitcode 0.6.9` | 6000006 | 5182295 | 4921841 |
| `mesh` | `icode` | 5250144 (-12.5%) | 5040868 (-2.7%) | 4799381 (-2.5%) |
| `minecraft_savedata` | `bitcode 0.6.9` | 332191 | 204706 | 186567 |
| `minecraft_savedata` | `icode` | 156862 (-52.8%) | 156273 (-23.7%) | 156874 (-15.9%) |
| `mk48` | `bitcode 0.6.9` | 971318 | 878034 | 850340 |
| `mk48` | `icode` | 913257 (-6.0%) | 849306 (-3.3%) | 832939 (-2.0%) |

### Verifikimi i konsistencës ndërmjet arkitekturave

Duke ekzekutuar `cargo bench -p icode_bench --bench bench -- --parity` në të dyja platformat `aarch64` dhe `x86_64`, gjatësia e byte-ve të daljes së kodimit dhe përmbledhja FNV-64 janë plotësisht të njëjta:

| Bashkësi të dhënash | Numri i byte-ve | Përmbledhja FNV-64 |
| --- | ---: | --- |
| `log` | 359683 | `ae40c2cd791b66c6` |
| `mesh` | 5250144 | `6ab72c4a89c7fda2` |
| `minecraft_savedata` | 156862 | `ada2d1815cc1d466` |
| `mk48` | 913257 | `7545264a7b42761f` |
