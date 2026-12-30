# Histogram ng Pantay na Lalim

`equi_depth` komprer ang mga numerical na sample sa mga nakaayos na bucket, ginagamit upang matantya ang density ng isang punto, porsyento ng saklaw, at estadistika ng pagsasanib ng mga shard. Itinatala ng bawat bucket ang itaas na hangganan at bilang, habang hiwalay na iniimbak ng histogram ang pinakamababang halaga.

## Pagsasanib ng mga Shard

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

## Pagpili ng Interface

- `build` tumatanggap ng mga hindi nakaayos na sample, inaalis ang mga non-finite na halaga, at pagkatapos ay inaayos nang in-place. `from_sorted` naman ay gumagamit ng mga finite na sample na nakaayos na pataas. Pinagsasama ang mga bucket na may pantay na itaas na hangganan, kaya maaaring mas kaunti ang aktwal na bilang ng bucket kaysa sa itinakdang limitasyon.
- `merge` gumagamit ng dalawang cursor na sunod-sunod na sumusulong ayon sa itaas na hangganan. Tinatantya ang cumulative na bilang sa loob ng bawat bucket batay sa uniform distribution, at pagkatapos ay kinakalkula ang pagkakaiba ng magkatabing bucket. Ang oras ng pagsasanib ay tumataas nang linear ayon sa bilang ng input na bucket, at espasyo lamang para sa resulta ang inilalaan. Hindi nagbabago ang kabuuang bilang; ang muling pagbuo ng mga bucket ay maaaring magdulot ng pagkawala ng katumpakan, at maaaring maapektuhan ng pagkakasunod-sunod ng pagsasanib ang distribusyon.
- `selectivity_eq` gumagamit ng binary search upang matukoy ang bucket na kung saan nasa loob ang numerical na halaga. Ang single-point bucket ay tumutugma lamang sa partikular na puntong iyon; kapag lampas na sa saklaw, ginagamit ang density ng pinakadulong bucket. Tinatantya naman ng `selectivity_range` ang porsyento ng saklaw ng isang closed interval; ang nawawalang dulo ay nangangahulugang walang hangganan.
- Gamitin ang `lower()` at `bucket_li()` upang basahin ang pinakamababang halaga at mga bucket. Ang isang walang laman na histogram ay nililikha gamit ang `Histogram::default()`. Kapag ibinabalik ang isang hindi walang laman na histogram, sinusuri ng `restore` kung pataas ang pagkakasunod-sunod ng mga itaas na hangganan, positibo ang mga bilang, at hindi lumalagpas sa limitasyon ang kabuuang halaga.
