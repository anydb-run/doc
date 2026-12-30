## Meacanaíocht Feidhmiúcháin

Sanasúil an eolas thíos ar fhoirmear mheán gheo-mhéadaigh tras-phláta ó 6 hóstóca tástáilte (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); tá liosta iomlán 16 ghrúpa algaire ar an mbord agus liosta na teipte le fáil ag [smhasher3](https://crates.io/crates/smhasher3).

Féach ar mhionsonraí grádú agus ar ghrafaí gach ardáin ag deireadh an doiciméid: [Mionsonraí Meaitseála Feidhmíochta](#mionsonrai-meitalsa-feidhmiochta).

![Comparáid srutha mheán gheo-mhéadaigh thras-phláite](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

I measc na leabharlann comparáideacha tá [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (an leagan AES `lh_aes` agus an leagan uimhriúil glan `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` agus `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) agus an leabharlann caighdeánach `std`.

Trídstróim mheán ghéomtrialach idir-mhéin do scéannna gearrtha (aonad GiB/s; is fearr ná is mó an uimhir):

| Algoritm      | Slice gearr 4..=128 B | Slice fada 256 B..=256 KiB | Slice gearr sreabhach | Meán geomaitéireach |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                      39.40 |                  4.15 |               17.66 |
| gxhash4       |                  6.26 |                      37.50 |                  4.02 |               16.42 |
| foldhash_fast |                  5.31 |                      13.77 |                  3.51 |                8.87 |
| lh_aes        |                  2.30 |                      27.62 |                  1.85 |                8.76 |
| lanehash64    |                  2.94 |                      19.97 |                  2.11 |                8.25 |
| xxh3          |                  4.04 |                      13.93 |                  2.59 |                7.86 |
| ahash         |                  4.20 |                      13.00 |                  3.30 |                7.71 |

Trídstróim mheán ghéomtrialach idir-mhéin do chineálacha iolracha eochraí `HashMap` (10,000 eochra, lena n-áirítear URL 32..=59 B, aonad Mop/s; is fearr ná is mó an uimhir):

| Hasheadóir       | léamh/scríobh u64 | léamh/scríobh sreang gearr | léamh/scríobh URL | Meán geomaitéireach iomlán |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |             139.0 |                       33.6 |              24.6 |                       48.6 |
| ihash            |             128.6 |                       33.3 |              24.9 |                       47.4 |
| foldhash_fast    |             122.4 |                       33.0 |              23.7 |                       45.7 |
| ahash            |             110.7 |                       30.8 |              23.6 |                       43.2 |
| foldhash_quality |             111.3 |                       31.3 |              22.4 |                       42.7 |
| gxhash4          |             105.9 |                       29.8 |              23.1 |                       41.8 |
| rapidhash        |             106.9 |                       29.6 |              21.3 |                       40.7 |
| std              |              61.6 |                       26.3 |              16.4 |                       29.9 |

Nótaí cáilíochta agus scéannna:

- Theip ar `gxhash4` 4 thástáil de `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- Chun luasú ar léamh/sgríobh eochair ghearra, d'fhéadfaí críochú cascad a shlánú nó a shimpliú ag `fxhash` agus `foldhash_fast`; theip orthu ar thástálacha `SMHasher3`, ar mionsonraí iomlána na dteiptheach, féach ar [smhasher3](https://crates.io/crates/smhasher3).
- Thró na bitanna 32 / 64 / 128 / 256 in `ihash` gach ceann de na 20 suíomh tástála le nialas teip; féach ar [Cáilíocht Hasaithe](#caliocht-hasaithe) le hionadais.
