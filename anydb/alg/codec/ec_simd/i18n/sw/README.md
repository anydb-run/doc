# ec_simd

Msimbo wa kimfumo wa Reed–Solomon wa kufuta data kwa uhifadhi unaotegemea vitu. Wakati wa kuandika, vipande vya data asili huhifadhiwa na vipande vya uthibitisho huzalishwa. Ombi la kusoma linapokutana na diski iliyo nje ya mtandao, linaweza kurejesha tu masafa ya baiti yanayohitajika. Ukarabati wa chinichini unaweza kukamilisha vipande vyote vilivyokosekana kwa mara moja.

## Matumizi

Pitisha vipande kwa mpangilio wa kipande cha data kwanza, kisha kipande cha uthibitisho. Katika mfano, kipande cha data `b` na kipande cha uthibitisho `q` havipatikani.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Kusoma kwa hali ya kudhoofika kunarejesha tu masafa yaliyoombwa, na kuruka vipande vya uthibitisho vilivyokosekana.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Ukarabati wa chinichini hukamilisha vipande viwili.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Kuandika na Kusoma

- `Codec::new(k, p)` hubainisha idadi ya vipande vya data na idadi ya vipande vya uthibitisho; vyote viwili ni nambari chanya na jumla yao haizidi 255. Kipengele kinaweza kutumika tena katika mikanda tofauti.
- `encode` inahitaji vipande vyote viwe na urefu sawa. Ikiwa mwisho haujafikia mkanda mmoja kamili, mwitaji hujaza na kurekodi urefu halisi.
- `reconstruct_data` hutumika kwa kusoma kwa hali ya kudhoofika. Vipande vyote vinavyopatikana na bafa lengwa lazima vifunike eneo lilelile ndani ya kipande. Weka alama `false` kwa vipande visivyosomwa au vilivyoshindwa uthibitishaji. Kwa vipande vilivyokosekana visivyohitaji kurejeshwa, pitisha kipande tupu; vipande vya uthibitisho hubaki bila kubadilika.
- `reconstruct` hutumika kwa ukarabati; vipande vyote vilivyokosekana vinapaswa kupewa bafa za kuandikia zenye urefu sawa. Idadi ya vipande vilivyokosekana ikizidi `p`, violesura vyote viwili vya urejeshaji hurudisha `TooManyMissing`.

Msimbo wa kufuta data hauwezi kutambua vipande vibovu vilivyowekwa alama ya uwepo kimakosa. Wakati wa kusoma, kwanza thibitisha kiwango cha uthibitisho cha kipande; kusoma kwa masafa kunahitaji kufunika vitengo vinavyolingana vya uthibitisho.

## Muundo wa Uhifadhi

Hutumia GF(2⁸), polinomu asilia ni `0x11d`. Kuratibu kwa safu ya data `j` ni `z = p + j`, na kigawo cha safu ya uthibitisho `i` ni `z / (i XOR z)`; mgawanyo hufanyika katika uga wenye kikomo, na safu na mistari huanza kutoka sifuri.

Kipande cha kwanza cha uthibitisho ni XOR ya vipande vyote vya data. Muundo huu hauendani na vipande vya zamani vya uthibitisho visivyorekebishwa. Metadata ya kitu inapaswa kurekodi muundo wa uwekaji msimbo, mpangilio wa vipande na ukubwa wa mkanda. Wakati wa uhamaji, lazima vipande vya uthibitisho vizalishwe upya kwa kutumia data kamili.

## Gharama za Ukokotoaji

Ujenzi, uwekaji msimbo na urejeshaji havina ugawaji kwenye heap. Njia ya jumla ya urejeshaji hutumia safu ya stack ya ukubwa maalum kuhifadhi ratibu na uzani, na kukokotoa vigawo vya urejeshaji moja kwa moja kulingana na nafasi ya vipande vilivyokosekana.

Kila kipande huchakata baiti `L`; vipande vya data `d` vinakosekana, na vipande `r` vinatolewa.

- Uwekaji msimbo huchukua muda O(k + p + kpL).
- Urejeshaji huchukua muda O(k + p + kd + krL). Ikiwa kipande kimoja tu cha data kinakosekana na kipande cha kwanza cha uthibitisho kinapatikana, kurejesha kipande hicho kunahitaji XOR tu.
- [fearless_simd](https://crates.io/crates/fearless_simd) hutoa operesheni za vekta. Violesura vya kiwango cha chini `mul_slice`, `mul_add_slice` na `xor_slice` huchakata tu sehemu ya mwanzo (prefix) ndani ya urefu unaoingiliana wa ingizo na tokeo.
