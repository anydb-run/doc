## Kipimo cha Utendaji

Muhtasari huu unajumuisha utendaji wa wastani wa kijiometri kati-mashine kutoka majukio 6 ya uhalishaji (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U), na orodha kamili ya algorehimi 16 pamoja na orodha ya ushindwaji inapatikana [smhasher3](https://crates.io/crates/smhasher3).

Maelezo ya usyoti wa viwango vya kila jukwaa na michoro yako mwishoni mwa hati hii [Maelezo ya Kina ya Tathmini ya Utendaji](#Maelezo-ya-Kina-ya-Tathmini-ya-Utendaji).

![Ulinganishi wa mtiririko wa wastani wa kijiometri kati-mashine](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Maktaba ya kulinganisha yamejumuisha [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (toleo la AES `lh_aes` na toleo la hisabati safi `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` na `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) na ktaba sanifu `std`.

Mpito wa wastani wa jometri kwa mashine tofauti katika hali ya vipande (kwa uniti za GiB/s, namba kubwa zaidi inamaanisha kasi zaidi):

| Algorithmu    | Sehemu fupi 4..=128 B | Sehemu ndefu 256 B..=256 KiB | Sehemu fupi ya nasibu | Wastani ya jiometri |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                        39.40 |                  4.15 |               17.66 |
| gxhash4       |                  6.26 |                        37.50 |                  4.02 |               16.42 |
| foldhash_fast |                  5.31 |                        13.77 |                  3.51 |                8.87 |
| lh_aes        |                  2.30 |                        27.62 |                  1.85 |                8.76 |
| lanehash64    |                  2.94 |                        19.97 |                  2.11 |                8.25 |
| xxh3          |                  4.04 |                        13.93 |                  2.59 |                7.86 |
| ahash         |                  4.20 |                        13.00 |                  3.30 |                7.71 |

Mpito wa wastani wa jometri wa `HashMap` ya aina ya ufunguo nyingi kwa mashine tofauti (ufunguo 10,000, ikiwa na URL za 32..=59 B, kwa uniti za Mop/s, namba kubwa zaidi inamaanisha kasi zaidi):

| Hashi            | u64 kusoma na kuandika | Mstari mfupi kusoma na kuandika | URL kusoma na kuandika | Wastani ya jiometri ya jumla |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                  139.0 |                            33.6 |                   24.6 |                         48.6 |
| ihash            |                  128.6 |                            33.3 |                   24.9 |                         47.4 |
| foldhash_fast    |                  122.4 |                            33.0 |                   23.7 |                         45.7 |
| ahash            |                  110.7 |                            30.8 |                   23.6 |                         43.2 |
| foldhash_quality |                  111.3 |                            31.3 |                   22.4 |                         42.7 |
| gxhash4          |                  105.9 |                            29.8 |                   23.1 |                         41.8 |
| rapidhash        |                  106.9 |                            29.6 |                   21.3 |                         40.7 |
| std              |                   61.6 |                            26.3 |                   16.4 |                         29.9 |

Maelezo ya ubora na hali:

- `gxhash4` haijapita majaribio 4 ya `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` na `foldhash_fast` zimeacha au kurahisisha mwisho wa mawilivu (avalanche) kwa ajili ya kuboresha kasi ya kusoma/kuandika vifunguo vifupi, zimekushindwa kupitia `SMHasher3`; maelezo kamili ya kushindwa yameandikwa katika [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` ya biti 32 / 64 / 128 / 256 zote zilipita seti 20 zote za majaribio bila kushindwa lolote, angalia [Ubora wa Hashi](#ubora-wa-hashi).
