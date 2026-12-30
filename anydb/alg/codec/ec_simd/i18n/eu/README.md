# ec_simd

Objectu-orientatutako biltegirarako Reed–Solomon ezabatze-kode sistematikoak. Idaztean, datu-zati jatorrak gordetzen dira eta egiaztapen-zatiak sortzen dira. Diska bat lineaz kanpo dagoenean, irakurketa-eskaerek behar duten byte-tarte soilik berreskura dezakete. Atzeko planoko konponketak falta diren zati guztiak aldi bakarrean osatu ditzake.

## Erabilera

Zatiak datu-zatiak lehenik eta egiaztapen-zatiak ondoren izanik eman behar dira. Adibidean, `b` datu-zatia eta `q` egiaztapen-zatia ezin dira erabili.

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

  // Irakurketa degradatuak eskatutako tarte soilik berreskuratzen du, eta egiaztapen-zati falta direnak saltatzen ditu.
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

  // Atzeko planoko konponketak bi zati osatzen ditu.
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

## Idazketa eta irakurketa

- `Codec::new(k, p)` funtzioak datu-zatien eta egiaztapen-zatien kopurua zehazten du; biak zenbaki positiboak izan behar dira, eta haien batura 255 baino ez handiagoa. Instancia bera zinta desberdinetan berrerabil daiteke.
- `encode` funtzioak zati guztiek luzera bera izatea eskatzen du. Azken zintaren amaieran byte gutxi badaude, deitzaileak bete behar ditu eta jatorrizko luzera erregistratu.
- `reconstruct_data` funtzioa irakurketa degradatuetarako da. Erabilgarri dauden zati guztiek eta helburuko buferrek zati berraren barruko tarte bera estali behar dute. Irakurri gabeko edo egiaztapenak huts egin dioten zatiak `false` gisa markatu behar dira. Berreskuratu behar ez diren zati faltetarako, eman slice hutsa; egiaztapen-zatiak, berriz, aldatu gabe utzi.
- `reconstruct` funtzioa konponketetarako da, eta zati falta diren guztietarako luzera bera duten bufer idazgarriak eman behar dira. Zati falta direnen kopurua `p`-tik gorakoa denean, bi berreskuratze-interfazeek `TooManyMissing` itzultzen dute.

Ezabatze-kodeek ezin dute erabilgarri gisa oker markatutako zati hondatuak identifikatu. Irakurketan, lehenik zatiaren egiaztapen-batura egiaztatzen da; tarte-irakurketek dagokien egiaztapen-unitatea ere estali behar dute.

## Biltegiratze-formatua

GF(2⁸) erabiltzen da, eta polinomio primitiboa `0x11d` da. `j` datu-zutabeko koordenatua `z = p + j` da, eta `i` egiaztapen-lerroko koefizientea `z / (i XOR z)` da; zatiketa eremu finitu batean egiten da, eta lerroak zein zutabeak zero-tik hasten dira.

Lehen egiaztapen-zatia datu-zati guztien XOR da. Formatu hau ez da bateragarria lehenagoko egiaztapen-zati normalizatu gabeekin. Objektuaren metadateek kodeatze-formatua, zatien antolamendua eta zintaren tamaina erregistratu behar dituzte. Migrazioan, datu osoak berrerabiliz egiaztapen-zatiak berriro sortu behar dira.

## Kalkulu-kostuak

Egituraketan, kodeatzean eta berreskuratzean ez da pila-almaketarik egiten. Berreskuratze-bide orokorrak tamaina finkoko stack-array bat erabiltzen du koordenatuak eta pisuak gordetzeko, eta berreskuratze-koefizienteak zuzenean kalkulatzen ditu zati falta direnen kokapenaren arabera.

Zati bakoitzak `L` byte prozesatzen ditu; `d` datu-zati falta dira, eta `r` zati sortzen dira.

- Kodeatzeak O(k + p + kpL) denbora behar du.
- Berreskuratzeak O(k + p + kd + krL) denbora behar du. Datu-zati bakarra falta bada eta lehen egiaztapen-zatia erabilgarri badago, zati hori berreskuratzeko XOR bat besterik ez da behar.
- [fearless_simd](https://crates.io/crates/fearless_simd) bektore-operazioak eskaintzen ditu. Behe-mailako `mul_slice`, `mul_add_slice` eta `xor_slice` interfazeek sarrera eta irteeraren gainjartze-luzeraren barruko prefikioak soilik prozesatzen dituzte.
