# ec_simd

Stelselmatige Reed–Solomon-erfecorrectiecode voor objectopslag. Bij het schrijven worden de oorspronkelijke gegevensfragmenten behouden en pariteitsfragmenten gegenereerd. Wanneer een leesaanvraag een offline schijf tegenkomt, kan alleen het benodigde byte-bereik hersteld worden. Achtergrondherstel kan alle ontbrekende fragmenten in één keer aanvullen.

## Gebruik

Fragmenten worden overgegeven in de volgorde: eerst gegevensfragmenten, daarna pariteitsfragmenten. In het voorbeeld zijn gegevensfragment `b` en pariteitsfragment `q` niet beschikbaar.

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

  // Een gedegradeerde lees herstelt alleen het aangevraagde bereik en slaat ontbrekende pariteitsfragmenten over.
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

  // Achtergrondherstel vult twee fragmenten aan.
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

## Schrijven en lezen

- `Codec::new(k, p)` specificeert het aantal gegevensfragmenten en het aantal pariteitsfragmenten; beide zijn positieve getallen en hun totaal is niet groter dan 255. Een instantie kan over stripen worden hergebruikt.
- `encode` vereist dat alle fragmenten even lang zijn. Als het einde onvoldoende voor een volledige stripe bevat, vult de aanroeper op en registreert de oorspronkelijke lengte.
- `reconstruct_data` is bedoeld voor gedegradeerde lees. Alle beschikbare fragmenten en de doelbufferen moeten hetzelfde bereik binnen het fragment dekken. Markeer fragmenten die niet gelezen zijn of waarvan de validatie is mislukt als `false`. Voor ontbrekende fragmenten die niet hersteld hoeven te worden, wordt een lege slice doorgegeven; pariteitsfragmenten blijven ongewijzigd.
- `reconstruct` is bedoeld voor herstel; voor alle ontbrekende fragmenten moet een even lange schrijfbare buffer worden verstrekt. Als het totale aantal ontbrekende fragmenten groter is dan `p`, retourneren beide herstelinterfaces `TooManyMissing`.

Erefcorrectiecodes kunnen een defect fragment dat per ongeluk als beschikbaar is gemarkeerd niet herkennen. Bij het lezen worden eerst de fragmentchecksums geverifieerd; een bereik-lees moet de desbetreffende validatie-eenheden dekken.

## Opslagformaat

Er wordt GF(2⁸) gebruikt, met het primitieve polynoom `0x11d`. De coördinaat van de gegevenskolom `j` is `z = p + j`; de coëfficiënt van de pariteitsrij `i` is `z / (i XOR z)`. De deling vindt plaats in het eindige veld; rijen en kolommen zijn genummerd vanaf nul.

Het eerste pariteitsfragment is de XOR van alle gegevensfragmenten. Dit formaat is niet compatibel met niet-genormaliseerde oude pariteitsfragmenten. De objectmetadata moet het coderingsformaat, de fragmentindeling en de stripegrootte registreren. Bij een migratie moeten de pariteitsfragmenten met de volledige gegevens opnieuw worden gegenereerd.

## Berekeningslast

Constructie, codering en herstel bevatten geen heap-allocaties. Het generieke herstelpad gebruikt starrays met vaste grootte om coördinaten en gewichten op te slaan en berekent de herstelcoëfficiënten rechtstreeks op basis van de positie van de ontbrekende fragmenten.

Per fragment worden `L` bytes verwerkt; er ontbreken `d` gegevensfragmenten en er worden `r` fragmenten gegenereerd.

- Coderingstijd O(k + p + kpL).
- Hersteltijd O(k + p + kd + krL). Als er slechts één gegevensfragment ontbreekt en het eerste pariteitsfragment beschikbaar is, vere
- [fearless_simd](https://crates.io/crates/fearless_simd) biedt vectorbewerkingen. De onderliggende interfaces `mul_slice`, `mul_add_slice` en `xor_slice` verwerken alleen het prefix binnen de overlappende lengte van invoer en uitvoer.
