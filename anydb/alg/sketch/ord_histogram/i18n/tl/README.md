# Histograma ng mga Nakaayos na Key

`ord_histogram` ang gumagawa sa mga maaaring ayusin na key. Sa isang pag-aayos, kinukuha nito ang frequency, orihinal na posisyon, at correlation coefficient ng pagkakasunod-sunod ng bawat key, at sinusuportahan din nito ang pagbuo ng histograma gamit ang iba't ibang bilang ng bucket. Angkop ito para sa mga byte string, integer, at composite key.

## Paggamit

Laging nasa iisang bucket ang magkakaparehong key. Kahit lumampas ang hot spot sa target na posisyon ng paghahati ng bucket, buo pa rin napanatili ang frequency nito.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Mga Paraan ng Pagtatantya

- `Ranked::new` ang nag-aayos ayon sa key, at para sa magkakaparehong key, kinukuha nito ang average na ranggo. Sa iisang buffer, pinipiga nito ang mga frequency at iniipon ang covariance ayon sa grupo. Para sa walang laman na sample at constant, ang correlation coefficient ay itinakda sa isa ayon sa kasunduan.
- `histogram` ang nag-a-adjust ng target batay sa natitirang bilang ng row at bilang ng bucket, kung saan ang bawat bucket ay dapat maglaman ng kahit isang natatanging key. Itinatala ng bawat bucket ang mga key at frequency sa magkabilang dulo, ang naipong bilang ng row, at ang bilang ng mga natatanging value sa loob ng bucket.
- `selectivity_eq` ang gumagamit ng binary search para matukoy ang bucket. Tumpak ang frequency sa mga dulo ng bucket, habang zero naman ang ibinabalik para sa mga puwang sa pagitan ng mga bucket. Para sa ibang key sa loob ng bucket, ginagamit nito ang average na frequency matapos alisin ang dalawang dulo, kaya maaaring overestimate ang mga key na hindi naman umiiral.
- `selectivity_range` ang gumagamit ng `Bound` para pag-ibahin ang bukas at saradong interval, at malulutas ito sa dalawang beses na binary search. Para sa buong bucket at sa mga kilalang dulo, kinakalkula ito batay sa aktwal na bilang ng row. Kapag pagkakasunod-sunod lang ang mayroon sa mga key, hindi matutukoy ang distansya sa loob ng bucket. Kung iisa lamang ang hindi kilalang boundary, kinukuha nito ang gitnang ranggo sa loob; kung magkaiba ang dalawang boundary pero nasa iisang bucket, tinatantya ito batay sa inaasahang saklaw sa pantay na posisyon. Para sa mga skewed o makitid na interval, dapat dagdagan ang bilang ng mga bucket o panatilihin ang tumpak na pagbilang.

## Memorya at Kompleksidad

Ang pag-aayos ng sample ay kumakain ng O(n log n) na oras, at pagkatapos ng pag-aayos, ang paghahati sa mga bucket ay linear batay sa bilang ng mga natatanging key. Ang histograma ay kinokopya lamang ang mga boundary key, kaya ang oras ng query ay O(log b), kung saan ang b ay ang bilang ng mga bucket. Inililipat ng `into_counts` ang sorting buffer. Pinipili muna ng `retain_frequent` bago mag-ayos, at pinapanatili nito ang prefix ayon sa pababang frequency at pataas na pagkakasunod-sunod para sa mga key na may parehong frequency. Parehong pinapanatili ng dalawa ang orihinal na kapasidad; kung matagal na itatago ang maliliit na resulta, maaaring paliitin ang kapasidad ayon sa pangangailangan.

## Mga Na-aggregate na Frequency

Kapag mayroon nang frequency ng mga positibong integer na mahigpit na pataas ayon sa key, gamitin ang `Histogram::from_counts` para direktang buuin ang histograma. Ang oras nito ay lumalaki nang linear ayon sa bilang ng mga natatanging key at hindi ito nag-e-expand batay sa bigat. Kung hindi nakaayos, may mga paulit-ulit na key, may zero na bigat, o lumampas sa kapasidad ang kabuuang bilang, magbabalik ito ng `None`.

`compact_counts` ang nagsasama-sama ng bigat ng magkakatabing key sa pinakamalaking key sa loob ng grupo nang in-place, na angkop para sa pag-iimbak ng estadistika na may limitadong saklaw. Kapag higit sa isa ang kapasidad, pinapanatili nito ang pinakamaliit at pinakamalaking key habang hindi nagbabago ang kabuuang bigat. Ang ibinabalik nito ay ang pinakamalaking error sa naipong bilang ng row na dulot ng yugtong ito ng pagsasama-sama. Kung maraming beses na pag-compress, kailangang iipon ang itaas na hangganan ng error. Ang bigat pagkatapos ng pag-compress ay hindi maaaring gamitin bilang tumpak na frequency para sa isang solong key.
