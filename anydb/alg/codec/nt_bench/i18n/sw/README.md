# nt_bench

Wakati wa kutathmini vichanganuzi na maktaba za ufululizaji, kupima muda tu hakuwezi kuakisi shinikizo la kumbukumbu linalotokana na ugawaji wa heap.

`nt_bench` ni kipimo kirefu cha kulinganisha kwa [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) na [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Kwa kutumia [`nested-text`](https://docs.rs/nested-text) kama msingi, hupima kwa wakati mmoja muda wa wastani na idadi ya ugawaji wa heap kwa kila operesheni.

Kabla ya kipimo kumalizika, huthibitisha kwa njia ya msalaba matokeo ya uondoaji wa ufululizaji na mzunguko wa ufululizaji, ili kuhakikisha semantiki za pande zote mbili zinazolinganishwa zinalingana.

## Matumizi

```bash
cargo run --profile bench -p nt_bench
```

Sampuli hutengenezwa kwenye kumbukumbu: kamusi 200 zilizopangwa ndani, kila kipengele kina mifuatano miwili ya herufi, orodha ya vipengele vitatu na kamusi ndogo ya funguo mbili (ambapo `desc` ni thamani ya mistari mitatu).

Kila operesheni hupashwa joto mara 10 kwanza, kisha hupimwa kwa raundi 200, na kuchapisha muda wa wastani na idadi ya ugawaji kwa operesheni moja.

## Ulinganisho wa Utendaji

Vipimo halisi vya `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operesheni                       | Utekelezaji huu                | [`nested-text`](https://docs.rs/nested-text) | Idadi ya ugawaji |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Uhakiki wa sintakisia            | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849      |
| Kuchambua kuwa mti wa thamani    | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849    |
| Kufuta mfululizo (wenye umiliki) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682  |
| Kufuta mfululizo (wenye mkopo)   | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682    |
| Mfululizisho                     | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415      |

Muda kamili hutofautiana kulingana na maunzi na vigezo vya ujenzi; ulinganisho wa uwiano kati ya pande una thamani kubwa zaidi ya marejeleo.

## Maelezo

- Msingi unatumia `loads`, `from_str` na `to_string` za `nested-text`, ukiwa katika usanidi sawa wa ujenzi ulioboreshwa na hazina hii.
- Idadi ya ugawaji huhesabiwa kupitia kifuniko cha `GlobalAlloc`; `alloc` na `realloc` kila moja huhesabiwa mara moja.
- Sampuli hutengenezwa kwenye kumbukumbu, hazisomwi wala kuandikwa kwenye diski, ili kuondoa usumbufu wa kusoma na kuandika faili.
- Kabla ya kumaliza, huthibitisha kuwa matokeo ya uondoaji wa ufululizaji ya utekelezaji hizo mbili yanalingana, toleo la kukopa na la kumiliki linafanana kwa kila uwanja, na matokeo ya ufululizaji yanaweza kuchanganuliwa kwa mzunguko.
