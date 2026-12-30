# ec_simd

Isang sistematikong Reed–Solomon erasure code para sa object-oriented storage. Kapag nagsusulat, pinapanatili ang mga orihinal na data fragment at bumubuo ng mga parity fragment. Kapag may read request na nakasangkot sa offline na disk, maaaring i-recover lamang ang kinakailangang saklaw ng mga byte. Ang background repair naman ay kayang punan ang lahat ng kulang na fragment nang sabay-sabay.

## Paggamit

Ipasa ang mga fragment ayon sa pagkakasunod: data fragment muna, pagkatapos ay parity fragment. Sa halimbawa, hindi magagamit ang data fragment na `b` at ang parity fragment na `q`.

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

  // Sa degraded read, i-recover lamang ang hinihiling na saklaw at laktawan ang mga nawawalang parity fragment.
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

  // Pupunan ng background repair ang dalawang fragment.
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

## Pagsulat at Pagbasa

- Itinatakda ng `Codec::new(k, p)` ang bilang ng data fragment at parity fragment. Parehong dapat positibo ang mga ito, at ang kabuuan ay hindi dapat lumampas sa 255. Maaaring gamitin muli ang isang instance sa iba't ibang stripe.
- Hinihingi ng `encode` na magkapareho ang haba ng lahat ng fragment. Kapag kulang ang huling bahagi para makabuo ng isang buong stripe, responsibilidad ng tumatawag na punan ito at itala ang orihinal na haba.
- Ginagamit ang `reconstruct_data` para sa degraded read. Dapat saklawin ng lahat ng magagamit na fragment at ng target buffer ang parehong saklaw sa loob ng fragment. Markahan bilang `false` ang mga fragment na hindi nabasa o nabigo sa validation. Para sa mga kulang na fragment na hindi kailangang i-recover, magpasa ng walang laman na slice; huwag baguhin ang mga parity fragment.
- Ginagamit ang `reconstruct` para sa repair; kailangang magbigay ng magkakaparehong haba at maaaring sulatan na buffer para sa bawat kulang na fragment. Kapag lumampas sa `p` ang kabuuang bilang ng kulang na fragment, ibabalik ng parehong recovery interface ang `TooManyMissing`.

Hindi kayang matukoy ng erasure code ang mga sira na fragment na maling na-marka bilang magagamit. Sa pagbasa, i-verify muna ang checksum ng fragment; kailangang saklawin ng range read ang kaukulang parity unit.

## Format ng Storage

Ginagamit ang GF(2⁸), at ang primitive polynomial ay `0x11d`. Ang coordinate ng data column `j` ay `z = p + j`, habang ang coefficient ng parity row `i` ay `z / (i XOR z)`. Isinasagawa ang division sa finite field, at nagsisimula sa zero ang mga row at column.

Ang unang parity fragment ay ang XOR ng lahat ng data fragment. Hindi ito compatible sa mga lumang parity fragment na hindi na-normalize. Dapat itala sa object metadata ang format ng encoding, layout ng fragment, at laki ng stripe. Kapag nagmi-migrate, kailangang muling buuin ang mga parity fragment gamit ang kumpletong data.

## Overhead sa Pagkalkula

Walang heap allocation sa pagbuo, pag-encode, o pag-recover. Gumagamit ang pangkalahatang recovery path ng fixed-size na stack array para itago ang mga coordinate at weight, at direktang kinakalkula ang recovery coefficient batay sa posisyon ng kulang na fragment.

Bawat fragment ay nagpoproseso ng `L` bytes; may `d` na kulang na data fragment, at naglalabas ng `r` na fragment.

- Ang oras ng encoding ay O(k + p + kpL).
- Ang oras ng recovery ay O(k + p + kd + krL). Kapag isang data fragment lang ang kulang at magagamit ang unang parity fragment, kailangan lang ng isang XOR para i-recover ang fragment na iyon.
- Nagbibigay ang [fearless_simd](https://crates.io/crates/fearless_simd) ng mga vector operation. Ang mga low-level interface na `mul_slice`, `mul_add_slice`, at `xor_slice` ay pinoproseso lamang ang prefix sa loob ng magkapatong na haba ng input at output.
