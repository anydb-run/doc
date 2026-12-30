# ec_simd

’n Sistemiese Reed–Solomon-uitveegkode vir objekgebaseerde berging. Tydens skryf word die oorspronklike datasegmente behou en pariteitsegmente gegenereer. Wanneer ’n leesversoek ’n vanlyn skyf tref, kan slegs die benodigde bytebereik herstel word. Agtergrondherstel kan al ontbrekende segmente in een keer aanvul.

## Gebruik

Oordra die segmente in die volgorde datasegmente eerste en pariteitsegmente daarna. In die voorbeeld is die datasegment `b` en die pariteitsegment `q` nie beskikbaar nie.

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

  // ’n Gedegradeerde lees herstel slegs die versoekte bereik en slaan ontbrekende pariteitsegmente oor.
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

  // Agtergrondherstel vul albei segmente aan.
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

## Skryf en lees

- `Codec::new(k, p)` spesifiseer die aantal datasegmente en pariteitsegmente; albei moet positiewe getalle wees en hul som mag nie 255 oorskry nie. Instansies kan oor strokies heen hergebruik word.
- `encode` vereis dat alle segmente dieselfde lengte het. Indien die einde nie ’n volle strokie vul nie, vul die aanroeper dit aan en teken die oorspronklike lengte aan.
- `reconstruct_data` word vir gedegradeerde lees gebruik. Alle beskikbare segmente en die teikenbuffer moet dieselfde segmentbinnebereik oorkap. Merk segmente wat nie gelees is nie of waarvan die pariteit misluk het, as `false`. Vir ontbrekende segmente wat nie herstel hoef te word nie, oordra ’n leë sny; pariteitsegmente bly onveranderd.
- `reconstruct` word vir herstel gebruik; vir elke ontbrekende segment moet ’n skryfbare buffer van dieselfde lengte verskaf word. Indien die totale aantal ontbrekende segmente `p` oorskry, gee albei herstelkoppelvlakke `TooManyMissing` terug.

Uitveegkodes kan nie beskadigde segmente wat verkeerdelik as beskikbaar gemerk is, herken nie. Tydens lees word die segmentpariteit eers geverifieer; ’n bereiklees moet die ooreenstemmende pariteitseenhede oorkap.

## Bergingsformaat

GF(2⁸) word gebruik, met die oorspronklike polinoom `0x11d`. Die koördinaat van datakolom `j` is `z = p + j`, en die koëffisiënt van pariteitsry `i` is `z / (i XOR z)`; die deling vind in die eindige veld plaas, met rye en kolomme wat vanaf nul begin.

Die eerste pariteitsegment is die XOR van alle datasegmente. Hierdie formaat is nie versoenbaar met ongenormaliseerde ou pariteitsegmente nie. Objekmeta-data moet die kodeervormaat, segmentindeling en strokiegrootte aanteken. Tydens migrasie moet die pariteitsegmente met die volledige data hergegenereer word.

## Berekeningskoste

Konstruksie, kodeer en herstel maak geen heuptoewysings nie. Die algemene herstelroete gebruik gestapelde lyste van vaste grootte om koördinate en gewigte te bewaar, en bereken die herstelkoëffisiënte direk volgens die posisies van die ontbrekende segmente.

Elke segment verwerk `L` grepe; `d` datasegmente ontbreek, en `r` segmente word uitgevoer.

- Kodeerduur is O(k + p + kpL).
- Herstelduur is O(k + p + kd + krL). Indien slegs een datasegment ontbreek en die eerste pariteitsegment beskikbaar is, is die herstel van daardie segment bloot ’n XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) bied vektorbewerkings. Die onderliggende koppelvlakke `mul_slice`, `mul_add_slice` en `xor_slice` verwerk slegs die voorvoegsels binne die oorvleuelende lengte van die invoer en uitvoer.
