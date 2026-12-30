# Sakontasun-berdineko histograma

`equi_depth`-k balio numerikoak ordenatutako binetara trinkotzen ditu, puntu bakarreko dentsitatea, tarteen proportzioa eta segmentu-fusioen estatistikak estimatzeko. Bine bakoitzak goi-muga eta kopurua erregistratzen ditu; histogramak, berriz, balio txikiena bereizita gordetzen du.

## Segmentuen fusioa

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

## Interfazea aukeratzea

- `build`-k ordenatu gabeko laginak hartzen ditu, balio finituak ez direnak kendu ondoren, bere lekuan ordenatzen ditu. `from_sorted`-k, berriz, ordena gorakorrean dauden balio finituetako laginak baliatzen ditu. Goi-muga berberak duten binak bat egiten dira; beraz, binen benetako kopurua gehienezkoaren txikiagoa izan daiteke.
- `merge`-k bi markagailu erabiltzen ditu, goi-mugen arabera jarraian aurrera egiteko. Bine barruan, banaketa uniformea suposatuz, kopuru metatua estimatzen da, eta ondoren binen arteko diferentziak kalkulatzen dira. Fusioaren denbora sarrerako binen kopuruarekin linealki handitzen da, eta emaitzarako espazioa baino ez da esleitzen. Kopuru osoa aldatu gabe geratzen da; binak berrantolatzeak zehaztasuna galtzea eragin dezake, eta fusio-ordenak banaketan eragina izan dezake.
- `selectivity_eq`-k bihurketa bidez kokatzen du balioa dagoen binan. Puntu bakarreko binak puntu horrekin bakarrik bat egiten du; balioa tartetik kanpo badago, ertzeko binaren dentsitatea erabiltzen da. `selectivity_range`-k itxiko tartean sartzen den proportzioa estimatzen du; falta den muturra mugagabea dela adierazten du.
- `lower()` eta `bucket_li()` funtzioekin balio txikiena eta binak irakur daitezke. Histograma huts bat `Histogram::default()` bidez sortzen da. Histograma ez-huts bat berrezartzeko, `restore`-k egiaztatzen ditu goi-mugak gorakorrak direla, kopuruak positiboak direla eta guztira ez duela gainbegia.
