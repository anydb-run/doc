# ec_simd

Códas diúltach córasach stórála eangair ar bhun Reed–Solomon. Ag scríobh, coinneáiltear na slodaí sonra bunaidh agus gineann sé slodaí seiceála. Nuair a bhuaileann iarratas léite díseamh as líne, is féidir an raon mbíteanna riachtanach amháin a athchur. Is féidir le deisiú cúlaigh gach slód in easnáid a shlánú ag an am céanna.

## Úsáid

Cuir isteach na slodaí in ord: slodaí sonra ar an gcéad dul istigh, slodaí seiceála ina dhiairidh. Sa sampla, níl an slód sonra `b` ná an slód seiceála `q` ar fáil.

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

  // Ní dhéanann léamh laghdaithe ach an raon atá iarrtha a athchur, ag trasnú na slodaí seiceála in easnáid.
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

  // Síníonn an deisiú cúlaigh dhá shlád.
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

## Scríobh agus léamh

- `Codec::new(k, p)` a shonraíonn líon na sciar sonraí agus na sciar paireachta; tá an dá cheann dearfach agus ní sháraíonn a suim 255. Is féidir an sampla a athúsáid thar stiallacha.
- Éilíonn `encode` go mbeadh na sciar go léir ar comhfhad. Nuair a bhíonn an t-eireaball níos lú ná stiall amháin, líonann an glaothóir é agus taifeadann sé an fad bunaidh.
- Úsáidtear `reconstruct_data` le haghaidh léamh díghrádaithe. Caithfidh na sciar atá ar fáil go léir agus an mhaolán sprioc clúdach an raon céanna laistigh den sciar. Marcáil sciar nár léadh nó a theip ar an seiceáil mar `false`. I gcás sciar atá ar iarraidh nach gá a aisghabháil, cuir slisne folamh isteach; fanann an sciar paireachta mar atá.
- Úsáidtear `reconstruct` le haghaidh deisiúcháin; caithfear maoláin in-scríofa ar comhfhad a sholáthar do gach sciar atá ar iarraidh. Nuair a sháraíonn líon iomlán na sciar atá ar iarraidh `p`, filleann an dá chomhéadan aisghabhála `TooManyMissing`.

Ní féidir le códú scriosta píosaí lochtacha atá míchláráilte mar a bheadh siad ar fáil a aithint. Ar léamh, fíoraigh suim sheiceála na bpíosaí ar dtús; caithfidh léamh raoin na haonaid seiceála comhfhreagracha a chlúdach.

## Formáid stórála

Úsáidtear GF(2⁸), agus is é `0x11d` an polaimín primitíveach. Is é `z = p + j` comhordanáid an cholúin sonraí `j`, agus is é `z / (i XOR z)` comhéifeacht an ró seiceála `i`; déantar an roinnt i réimse críochta, agus tosaíonn na colúin agus na rónta ag nialas.

Is é an chéad phíosa seiceála XOR na bpíosaí sonraí go léir. Níl an fhormáid seo comhoiriúnach le seanchíosaí seiceála nach bhfuil normalaithe. Ba cheart do mheiteashonraí oibiachta formáid an chódaithe, leagan amach na bpíosaí agus méid na stríoce a thaifeadadh. Le linn aistrithe, caithfear na píosaí seiceála a athghiniúint ó na sonraí iomlána.

## Forchostas ríomha

Níl aon leithdháileadh carn le linn tógála, ionchódaithe ná aisghabhála. Úsáideann an cosán aisghabhála ginearálta eagar cruachta de mhéid seasta chun comhordanáidí agus meáchain a stóráil, agus ríomhtar na comhéifeachtaí aisghabhála go díreach de réir shuíomh na gcodán atá in easnamh.

Próiseáiltear `L` beart in aghaidh gach codáin, tá `d` codán sonraí ar iarraidh, agus aschuirtear `r` codán.

- Am ionchódaithe O(k + p + kpL).
- Am aisghabhála O(k + p + kd + krL). Nuair nach bhfuil ach codán sonraí amháin ar iarraidh agus an chéad chodán seiceála ar fáil, ní theastaíonn ach XOR chun an codán sin a aisghabháil.
- Soláthraíonn [fearless_simd](https://crates.io/crates/fearless_simd) oibríochtaí veicteora. Ní phróiseálann na comhéadain ísealleibhéil `mul_slice`, `mul_add_slice` agus `xor_slice` ach an réimír laistigh d'fhad forluí an ionchuir agus an aschuir.
