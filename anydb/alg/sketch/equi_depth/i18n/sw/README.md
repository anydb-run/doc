# Histogramu ya kina sawa

`equi_depth` hupunguza sampuli za thamani kuwa vikapu vilivyopangwa, hutumiwa kukadiria msongamano wa nukta moja, sehemu ya kipindi na takwimu za vipande vilivyounganishwa. Kila kikapu hurekodi kikomo cha juu na idadi; histogramu inahifadhi thamani ndogo kwa kisiwa.

## Kuunganisha vipande

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Chagua kiolesura

- `build` hupokea sampuli zisizopangwa, hutoa thamani zisizo na kikomo kisha hupanga mahali pake. `from_sorted` hutumia sampuli zenye thamani zilizo na kikomo zilizopangwa kwa mpangilio unaokua. Vikapu vyenye vikomo sawa vya juu hufanywa moja; idadi halisi ya vikapu inaweza kuwa chini ya kikomo cha juu.
- `merge` hutumia viashiria viwili kusonga mbele kulingana na vikomo vya juu. Ndani ya kikapu, idadi ya jumla inakadiriwa kwa mgawanyo sawa-sawa, kisha tofauti za mstari huhesabiwa. Muda wa kuunganisha unakua kwa mstari kulingana na idadi ya vikapu vya ingizo; inahifadhi nafasi ya matokeo tu. Jumla hubaki bila kubadilika; kupanga vikapu upya hupoteza usahihi, na mpangilio wa kuunganisha unaweza kuathiri mgawanyo.
- `selectivity_eq` hutumia mgawanyo wa mbili kugeuzia kikapu ambapo thamani iko. Kikapu cha nukta moja hulainisha nukta hiyo pekee; ikiwa iko nje ya masafa, msongamano wa kikapu cha kiuko hutumiwa. `selectivity_range` hukadiria sehemu inayofunikwa na kipindi kiliofungwa; upande usioonekana unaashiria hakuna kikomo.
- Tumia `lower()` na `bucket_li()` kusoma thamani ndogo na vikapu. Histogramu tupu huundwa kwa `Histogram::default()`. Wakati wa kurejesha histogramu isiyo tupu, `restore` huthibitisha kwamba vikomo vya juu vinazidi kuongezeka, idadi ni chanya, na jumla haizidi kikomo cha juu.
