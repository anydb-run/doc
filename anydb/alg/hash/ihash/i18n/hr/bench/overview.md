## Procjena performansi

Sljedeći pregled sažima rezultate geometrijskog prosjka na platformama za 6 testiranih domaćina (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Puni popis 16 skupova algoritama i popis neuspjeha vidjeti u [smhasher3](https://crates.io/crates/smhasher3).

Detalji podjela po razinama za svaku platformu i grafikoni navedeni su na kraju teksta u odjeljku [Detalji procjene performansi](#detalji-procjene-performansi).

![Usporedba geometrijskog prosjka propusnosti između platformi](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Referentne biblioteke uključuju [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES inačicu `lh_aes` i isključivo aritmetičku inačicu `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` i `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) i standardnu biblioteku `std`.

Geometrijski prosjek propusnosti za scenarije s isječcima na svim računalima (u GiB/s; veća vrijednost znači veću brzinu):

| Algoritam     | Kratki sijek 4..=128 B | Dugi sijek 256 B..=256 KiB | Nasumični kratki sijek | Geometrijska sredina |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                      39.40 |                   4.15 |                17.66 |
| gxhash4       |                   6.26 |                      37.50 |                   4.02 |                16.42 |
| foldhash_fast |                   5.31 |                      13.77 |                   3.51 |                 8.87 |
| lh_aes        |                   2.30 |                      27.62 |                   1.85 |                 8.76 |
| lanehash64    |                   2.94 |                      19.97 |                   2.11 |                 8.25 |
| xxh3          |                   4.04 |                      13.93 |                   2.59 |                 7.86 |
| ahash         |                   4.20 |                      13.00 |                   3.30 |                 7.71 |

Geometrijski prosjek propusnosti za `HashMap` s različitim vrstama ključeva na svim računalima (10 000 ključeva, uključujući URL-ove duljine 32..=59 B; u Mop/s, veća vrijednost znači veću brzinu):

| Hasher           | u64 čitanje/pisanje | Kratki nizovi čitanje/pisanje | URL čitanje/pisanje | Ukupna geometrijska sredina |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |               139.0 |                          33.6 |                24.6 |                        48.6 |
| ihash            |               128.6 |                          33.3 |                24.9 |                        47.4 |
| foldhash_fast    |               122.4 |                          33.0 |                23.7 |                        45.7 |
| ahash            |               110.7 |                          30.8 |                23.6 |                        43.2 |
| foldhash_quality |               111.3 |                          31.3 |                22.4 |                        42.7 |
| gxhash4          |               105.9 |                          29.8 |                23.1 |                        41.8 |
| rapidhash        |               106.9 |                          29.6 |                21.3 |                        40.7 |
| std              |                61.6 |                          26.3 |                16.4 |                        29.9 |

Napomene o kvaliteti i scenarijima:

- `gxhash4` nije prošao 4 skupa provjera `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` i `foldhash_fast` kako bi ubrzali čitanje i pisanje kratkih ključeva izostavljaju ili pojednostavljuju završni korak lavinastog učinka, pa nisu prošli provjere `SMHasher3`; potpune pojedinosti o neuspješnim testovima potražite na stranici [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` u varijantama od 32 / 64 / 128 / 256 bitova prošao je sve 20 testnih serija bez ijednog neuspjeha; detalji u odjeljku [Kvaliteta haširanja](#kvaliteta-haširanja).
