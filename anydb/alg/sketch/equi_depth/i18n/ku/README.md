# Histograma kûrahiyên wekhev

`equi_depth` nimûneyên hejmarî dike nav baldanên rêzkirî, ji bo texmînkirina tîrbûna xalekî, rêjeya navberan û statîstîkên yekkirina parçeyan. Her baldan sînorê jorîn û hejmarê xwe tomar dike, û histograma bi xwe nirxa herî kêm bi taybetî diparêze.

## Yekkirina parçeyan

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

## Navgînên hilbijartinê

- `build` nimûneyên ne-rêzkirî werdigire, nirxên ne-sînordar jê dikeve û paşê li cihê xwe wan rêz dike. `from_sorted` nimûneyên sînordar ên berê bi awayê zêdeyî hatine rêzkirin bi kar tîne. Baldanên bi heman sînorê jorîn tên yekkirin, ji ber vê yekê hejmara rastîn a baldanan dikare ji sînorê jorîn kêmtir be.
- `merge` bi du nîşanderan li gorî sînorên jorîn gav bi gav pêş ve diçe. Di hundirê baldanan de, hejmara komkirî li gorî belavbûna yekreng tê texmînkirin, paşê cudahiya di navbera baldanên cîran de tê hesabkirin. Dema yekkirinê bi hejmara baldanên têketinê re bi awayê xêzikî zêde dibe û tenê ji bo encamê cih tê veqetandin. Hejmara giştî bêguher dimîne; ji nû ve baldankirin hûrbînî kêm dike, û rêza yekkirinê dikare bandorê li belavbûnê bike.
- `selectivity_eq` bi lêgerîna du-parçeyî baldana ku nirx tê de ye destnîşan dike. Baldana xalekî tenê bi wê xalê re lihev tê; heke nirx ji navberê derkeve, tîrbûna baldana peravê tê bikaranîn. `selectivity_range` rêjeya navbereke girtî ya ku tê pêk anîn texmîn dike; aliyê ku tune ye nîşana bêsînorî ye.
- Bi `lower()` û `bucket_li()` nirxa herî kêm û baldan tên xwendin. Ji bo afirandina histogramayeke vala `Histogram::default()` tê bikaranîn. Dema ku histogramayeke nevala tê vegerandin, `restore` piştrast dike ku sînorên jorîn zêdeyî dibin, hejmar erênî ne û hejmara giştî ji kapasîteyê derbas nabe.
