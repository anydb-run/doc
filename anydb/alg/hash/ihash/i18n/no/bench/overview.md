## Prestandautprøving

Følgende sammenfatter den geometriske gjennomsnittsyttelsen på tvers av plattformer for 6 testede verts (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Fullstendig rangering for 16 algoritmegrupper og feiloversikt: [smhasher3](https://crates.io/crates/smhasher3).

Detaljer om nivåinndeling for hver plattform og tilhørende diagrammer finnes i [Detaljer om ytelsestesting](#detaljer-om-ytelsestesting) ved slutten av dokumentet.

![Gjennomstrømningsjammenligning ved geometriskt gjennomsnitt på tvers av plattformer](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Referansebibliotekene inkluderer [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-versjon `lh_aes` og ren aritmetisk versjon `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` og `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) og standardbiblioteket `std`.

Geometrisk gjennomsnittlig gjennomputt mellom maskiner for slice-scenarioer (enhet: GiB/s, høyere er raskere):

| Algoritme     | Korte slices 4..=128 B | Lange slices 256 B..=256 KiB | Tilfeldige korte slices | Geometrisk gjennomsnitt |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                        39.40 |                    4.15 |                   17.66 |
| gxhash4       |                   6.26 |                        37.50 |                    4.02 |                   16.42 |
| foldhash_fast |                   5.31 |                        13.77 |                    3.51 |                    8.87 |
| lh_aes        |                   2.30 |                        27.62 |                    1.85 |                    8.76 |
| lanehash64    |                   2.94 |                        19.97 |                    2.11 |                    8.25 |
| xxh3          |                   4.04 |                        13.93 |                    2.59 |                    7.86 |
| ahash         |                   4.20 |                        13.00 |                    3.30 |                    7.71 |

`HashMap`-flernøkkeltyper: geometrisk gjennomsnittlig gjennomputt mellom maskiner (10 000 nøkler, inkl. URL-er på 32..=59 B, enhet: Mop/s, høyere er raskere):

| Hasher           | u64 les/skriv | Kort streng les/skriv | URL les/skriv | Totalt geometrisk gjennomsnitt |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |         139.0 |                  33.6 |          24.6 |                           48.6 |
| ihash            |         128.6 |                  33.3 |          24.9 |                           47.4 |
| foldhash_fast    |         122.4 |                  33.0 |          23.7 |                           45.7 |
| ahash            |         110.7 |                  30.8 |          23.6 |                           43.2 |
| foldhash_quality |         111.3 |                  31.3 |          22.4 |                           42.7 |
| gxhash4          |         105.9 |                  29.8 |          23.1 |                           41.8 |
| rapidhash        |         106.9 |                  29.6 |          21.3 |                           40.7 |
| std              |          61.6 |                  26.3 |          16.4 |                           29.9 |

Kvalitets- og scenariobeskrivelse:

- `gxhash4` klarte ikke 4 testsett i `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` og `foldhash_fast` utelot eller forenklet den avsluttende avalanche-stegen for å akselerere lesing/skriving av korte nøkler, og klarte ikke `SMHasher3`-testene. Fullstendig feiloversikt finnes i [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` i 32 / 64 / 128 / 256 biter besto alle 20 testsett med null feil. Se [Hashkvalitet](#hashkvalitet) for detaljer.
