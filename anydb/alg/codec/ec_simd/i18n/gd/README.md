# ec_simd

Còd ciorraim Reed–Solomon siostamach airson stòradh stèidhichte air oibseactan. Nuair a sgrìobhas, thèid na slighean dàta tùsail a chumail agus slighean dhearbhidh a ghineadh. Ma tha cruaidh-dhiosg oiflineach aig àm iarraidh leughaidh, ghabhas an t-earrann bhiotan a dh'fheumar a-mhàin a dh'ath-ghineadh. Gabhaidh an ceartachadh cùil gach slighe a dh'fhaillig a lìonadh aig aon àm.

## Cleachdadh

Cuir a-steach na slighean ann an òrdugh nan slighean dàta an toiseach, nan slighean dhearbhidh an dèidh sin. Anns an eisimpleir, chan eil an slighe dàta `b` no an slighe dhearbhidh `q` ri fhaighinn.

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

  // Chan ath-ghin an leughadh sgìleach ach an t-earrann a chaidh iarradh, a' leum thar nan slighean dhearbhidh a dh'fhaillig.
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

  // Lìonaidh an ceartachadh cùil dà shlighe.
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

## Sgrìobhadh is leughadh

- Sònìcheas `Codec::new(k, p)` àireamh nan slighean dàta is àireamh nan slighean dhearbhidh, gach aon dearbh agus an t-suim gun a bhith os cionn 255. Gabhaidh eisimpleir ath-chleachdadh thar staidhrean.
- Feumaidh `encode` gun robh gach slighe dhan aon fhaid. Nuair nach eil staidhear slàn aig an deireadh, nì an t-iarraichear a lìonadh agus clàraicheas e an fhad tùsail.
- Cleachdar `reconstruct_data` airson leughadh sgìleach. Feumaidh gach slighe a tha rim faighinn agus a' bhufair targaid an aon earrann taobh a-staigh na slighe a ghobhlachadh. Comharraich slighean nach deach an leughadh no far an do theip an dearbhadh mar `false`. Airson slighean a dh'fhaillig nach eil feum air an ath-ghineadh, cuir slighe fhalamh, agus fan leig na slighean dhearbhidh mar a bha iad.
- Cleachdar `reconstruct` airson ceartachadh; feumaidh bufair sgrìobhaidh dhan aon fhaid a bhith rim faighinn do gach slighe a dh'fhaillig. Ma tha an àireamh iomlan de shlighean a dh'fhaillig os cionn `p`, nochdaidh an dà earrainn ath-ghineaidh `TooManyMissing`.

Chan urrainn do chòd ciorraim slighe leocach a chomharrachadh nuair a tha i air a cur gu mì-aire gu bheil i rim faighinn. Aig àm leughaidh, dearbhaich suim dhearbhadh na slighe an toiseach; feumaidh leughadh earrainn an aon aonad dhearbhadh a ghobhlachadh.

## Fòrmat stòraidh

Cleachdar GF(2⁸), 's e `0x11d` a th' air a' pholagana tùsail. 'S e `z = p + j` co-àirde colbha dàta `j`, agus 's e `z / (i XOR z)` co-èifeachd sreatha dhearbhidh `i`, leis a' bhiog sa raon cuingealaichte, agus tha sreathan is colbhan a' tòiseachadh air niallas.

'S e iosa-XOR de gach slighe dàta a th' air an toiseach slighe dhearbhidh. Chan eil an fòrmat seo co-chòrdail ris na h-oidhche slighean dhearbhidh nach deach an càineachd a dhèanamh orra. Bu chòir don mheata-dhàta oibseact am fòrmat còdaich, càraid nan slighean, agus meud nan staidhrean a chlàradh. Aig àm gluasad, feumaidh na slighean dhearbhidh a bhith air an dèanamh a-rithist leis an dàta slàn.

## Cosgais obrachaidh

Chan eil sgaoileadh stòc aig cruthachadh, còd is ath-ghineadh. Cleachdaidh an slighe choitcheann ath-ghineaidh arra stàc de mheud stèidhichte air co-àirdichean is cuideachdan, agus obraichidh e na co-èifeachdan ath-ghineaidh gu dìreach a rèir suidheachadh nan slighean a dh'fhaillig.

Dèanail `L` bhiotain do gach slighe, `d` slighean dàta a dh'fhaillig, agus `r` slighean a-mach.

- Ùine còdaich O(k + p + kpL).
- Ùine ath-ghineaidh O(k + p + kd + krL). Ma tha slighe dàta aon a dh'fhaillig a-mhàin agus an toiseach slighe dhearbhidh rim faighinn, chan fheum ath-ghineadh na slighe ach iosa-XOR.
- Bheir [fearless_simd](https://crates.io/crates/fearless_simd) obrachadh veactar. Chan obraich earrainnean ìosal `mul_slice`, `mul_add_slice` agus `xor_slice` ach an t-toiseach-fhaid taobh a-staigh faid eadar-ghnàthachadh in-àisbh is sgrìobhadh.
