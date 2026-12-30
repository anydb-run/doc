# ec_simd

Cod cywiro Reed–Solomon systemaidd ar gyfer storio gwrthrychau. Ar ysgrifennu, cadw'r rhannau data gwreiddiol a chynhyrchu rhannau dilysu. Pan fydd cais darllen yn cyrchu disglawn all-lein, gellir dim ond adfer yr ystod ffwythiant sydd ei hangen. Gall atgyweiriad cefndirol lenwi'r holl rhannau coll mewn un cam.

## Defnydd

Pasio'r rhannau mewn drefn rhannau data yn gyntaf, rhannau dilysu ar ôl. Yn yr enghraifft, nid yw'r rhannau data `b` a'r rhannau dilysu `q` ar gael.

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

  // Mae darllen digwyddo dim ond adfer yr ystod a geisiwyd, gan anghofio'r rhannau dilysu coll.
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

  // Mae atgyweiriad cefndrol yn llenwi dau rhan.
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

## Ysgrifennu a Darllen

- Mae `Codec::new(k, p)` yn penderfynu nifer y rhannau data a nifer y rhannau dilysu, y ddau gyfer cyfan ac sydd eu swm ddim yn gwneud mwy na 255. Gellir ailddefnyddio enghraifft ar draws streffiau.
- Mae `encode` yn gofyn bod pob rhannau o'r un hyd. Pan nad oes digon o ran terfynol i wneud streffyn, mae'r galwfaidd yn llenwi a gofnodi'r hyd gwreiddiol.
- Defnyddir `reconstruct_data` ar gyfer darllen digwyddo. Rhaid i bob rhannau ar gael a'r buffwr targed gorchuddio'r un ystod y tu mewn i'r rhannau. Nodwch rhannau heb eu darllen neu sydd wedi methu dilysu fel `false`. Pasio slice wag ar gyfer rhannau coll heb eu hangen i'w hadfer, rhannau dilysu yn aros fel y maen nhw.
- Defnyddir `reconstruct` ar gyfer atgyweirio; rhaid darparu buffurau gwrithadwy o'r un hyd ar gyfer pob rhannau coll. Pan fydd cyfanswm y rhannau coll yn mynd heibio `p`, mae'r ddau rwystr adfer yn dychwelyd `TooManyMissing`.

Nid yw codau cywiro yn gallu adnabu rhannau gwallus a benodir yn feth i fod ar gael. Ar ddarllen, dilyswch swm gwirio'r rhannau yn gyntaf; rhaid i darllen ystod gorchuddio uned dilysu cynhwysol.

## Fformat storio

Defnyddir GF(2⁸), gyda pholynomial prin `0x11d`. Cyfesuryn colofn data `j` yw `z = p + j`; cyferyn rhes dilysu `i` yw `z / (i XOR z)`. Gwneir rhanbarhad o fewn maes terfynol; rhesi a cholofnau yn dechrau o sero.

Y rhannau dilysu cyntaf yw XOR holl rhannau data. Nid yw'r fformat hwn yn gydnaws â rhannau dilysu hen heb eu hanifurfio. Dylai metaddata'r gwrthrych gofnodi format y codeio, trefniant y rhannau ac maint y streffiau. Ar ddefnyddio, rhaid adweithio'r rhannau dilysu gan ddefnyddio data cyflawn.

## Debyd cyfrifo

Nid oes ymddeoliad stŵc y gwaith, codio na hadfer. Defnyddiwch lwybr adfer cyffredinol ar gyfer araeau stŵc o faint sefydlog i storio cyfesurynnau a phwysau, gan gyfrifo cyferiadau adfer yn uniongyrchol yn ôl safle rhannau coll.

Prosesu `L` byted ymhob rhannau, `d` o rhannau data coll, `r` o rhannau allbwn.

- Amser codio O(k + p + kpL).
- Amser adfer O(k + p + kd + krL). Pan fo dim ond un rhannau data yn coll ac y rhannau dilysu cyntaf ar gael, mae adfer y rhannau hwnnw yn dim ond XOR.
- Mae [fearless_simd](https://crates.io/crates/fearless_simd) yn darparu gweithrediadau fector. Mae'r rhyngwynebau sylfaenol `mul_slice`, `mul_add_slice` a `xor_slice` yn prosesu'r rhagosodiad ar hyd ymglymiad mewnblwydd allbwn yn unig.
