## የፍጥነት ግምታዊ

ከዚህ በታች 6 የተፈተኑ አስተናጋጆች (Apple M2 Max፣ Intel Xeon Platinum 8269CY፣ AMD EPYC፣ Qualcomm Technologies, Inc SDM845፣ ARM Neoverse-N1፣ Intel Core i7-10510U) መድረክ ተሻጋሪ የጂኦሜትሪክ አማካይ አፈጻጸም ተጠቃሏል፤ ሙሉ 16 የአልጎሪዝም ቡድን ደረጃ ዝርዝሮችና የውድቀት ዝርዝር በ [smhasher3](https://crates.io/crates/smhasher3) ይመልከቱ።

የእያንዳንዱ መዳህሳሽ ክፍሎች ዝርዝር ጽንዓ ግጥም ባኩን በማጣቀሻው መጨረሻ [የፍጥነት ግምታዊ ዝርዝር](#የፍጥነት ግምታዊ ዝርዝር) ላይ ይገኛሉ።

![መድረክ ተሻጋሪ የጂኦሜትሪክ አማካይ የመተላለፍ አቅም ንፅፅር](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

የማነጻጸሪያ ላይብሬሪዎች [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`)፣ [lanehash](https://crates.io/crates/lanehash) (AES ስገር `lh_aes` እና ሙሉ የአሪትሜቲክ ስገር `lanehash64`)፣ [foldhash](https://docs.rs/foldhash) (`foldhash_fast` እና `foldhash_quality`)፣ [rapidhash](https://docs.rs/rapidhash)፣ [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`)፣ [ahash](https://docs.rs/ahash)፣ [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) እና መደበኛ ላይብሬሪ `std` ያካትታሉ።

የስላይስ ሁኔታ በማሽኖች መካከል የጂኦሜትሪክ አማካይ ክምችት (አሃዝ GiB/s፣ ቁጥር ሲጨምር ፍጥነት ይጨምራል)፦

| አልጎሪዝም        | አጭር ስሊስ 4..=128 B | ረጅም ስሊስ 256 B..=256 KiB | ራንደም አጭር ስሊስ | ጂኦሜትሪክ አማካይ |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |              6.92 |                   39.40 |         4.15 |       17.66 |
| gxhash4       |              6.26 |                   37.50 |         4.02 |       16.42 |
| foldhash_fast |              5.31 |                   13.77 |         3.51 |        8.87 |
| lh_aes        |              2.30 |                   27.62 |         1.85 |        8.76 |
| lanehash64    |              2.94 |                   19.97 |         2.11 |        8.25 |
| xxh3          |              4.04 |                   13.93 |         2.59 |        7.86 |
| ahash         |              4.20 |                   13.00 |         3.30 |        7.71 |

`HashMap` ባለ ብዙ ቁልፍ ስገር በማሽኖች መካከል የጂኦሜትሪክ አማካይ ክምችት (10,000 ቁልፎች፣ 32..=59 B URL ጨምሮ፣ አሃዝ Mop/s፣ ቁጥር ሲጨምር ፍጥነት ይጨምራል)፦

| ሃሽር              | u64 ንባብ/ጽሕፈት | አጭር ሰንሰለት ንባብ/ጽሕፈት | URL ንባብ/ጽሕፈት | ጠቅላላ ጂኦሜትሪክ አማካይ |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |        139.0 |               33.6 |         24.6 |             48.6 |
| ihash            |        128.6 |               33.3 |         24.9 |             47.4 |
| foldhash_fast    |        122.4 |               33.0 |         23.7 |             45.7 |
| ahash            |        110.7 |               30.8 |         23.6 |             43.2 |
| foldhash_quality |        111.3 |               31.3 |         22.4 |             42.7 |
| gxhash4          |        105.9 |               29.8 |         23.1 |             41.8 |
| rapidhash        |        106.9 |               29.6 |         21.3 |             40.7 |
| std              |         61.6 |               26.3 |         16.4 |             29.9 |

ጥራት እና ሁኔታ መግለጫ፦

- `gxhash4` የ `SMHasher3` 4 ምርመራዎችን (`Zeroes`፣ `SeedZeroes`፣ `SeedBlockLen`፣ `SeedBlockOffset`) አልያዘም።
- `fxhash` እና `foldhash_fast` ለአጭር ቁልፍ መንበብ/መጻጠር ፍጥነት ለማፈግገም የሽፋን መጨረሻውን አሳራታ ወይም ሰሩቱታዩት፣ የ `SMHasher3` ምርመራን አልያዘም፣ ሙሉ የሽድሽ ዝርዝር በ [smhasher3](https://crates.io/crates/smhasher3) ውስጥ ይገኛል።
- `ihash` ፈ 32 / 64 / 128 / 256 ብት ሁሉም ዜሮ ሽድሽ ሙሉ 20 ምርመራዎችን አሳፋ፣ ዝርዝር በ[የፐህ ሽ ጥራት](#የፐህ ሽ ጥራት) ውስጥ ይገኛል።
