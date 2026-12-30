# Hípeardhiamagram dhomhain chomhionanna

`equi_depth` comhbhrúnn samplaí uimhriúla ina mbacainní ordaithe, chun dlús pointe aonair, cion eatraimh agus staisticí comhcheangail snipéad a mheas. Cláraíonn gach bacán a uasteorainn agus a chuntas, agus sábhálaíonn an hípeardhiamagram an luach is lú ar leith.

## Comhcheangal snipéad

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

## Roghnú comhéadain

- Glacann `build` le samplaí neamhordaithe; bainitear luachanna neamhtheoranta agus ordóitear iad in áit. Áiríonn `from_sorted` samplaí teoranta atá cheana féin ordaithe ar dhrom. Comhcheanglaítear uasteorainneacha comhionanna; d'fhéadfadh líon na mbacainní i ndáiríre a bheith níos lú ná an teorainn uasta.
- Úsáideann `merge` dhá chomhartha chun dul ar aghaidh de réir uasteorainneacha. Laistigh de gach bacán, meastar cuntais charnacha faoi réir dháiltreachta chothroma, ansin ríomhtar difríochtaí idir bacainní comharsanacha. Méadaíonn am an chomhcheangail go líneach de réir líon na mbacainní ionchúra; ní dháiltear ach spás an toraidh. Fanann an t-iomlán gan athrú; cailltear cruinneas agus á n-athdháiltear na bacainní; d'fhéadfadh ord an chomhcheangail tionchar a imirt ar an dáileadh.
- Aimsíonn `selectivity_eq` an bacán ina bhfuil an luach trí dháileadh dhépháirteach. Ní mheaitheann bacán pointe aonair ach an pointe sin féin; má tá an luach thar an raon, úsáidtear dlús an bhacáin imeallach. Measann `selectivity_range` an cóimheas atá clúdaithe ag eatramh dúnta; ciallaíonn deireadh atá in easnamh nach bhfuil teorainn ann.
- Úsáidtear `lower()` agus `bucket_li()` chun an luach is lú agus na bacainní a léamh. Cruthaítear hípeardhiamagram folamh le `Histogram::default()`. Agus hípeardhiamagram neamhfholamh á athbhunú, seiceálann `restore` go bhfuil na huasteorainneacha ag ardú, go bhfuil na cuntais deimhneacha agus nach sáraíonn an t-iomlán an teorainn.
