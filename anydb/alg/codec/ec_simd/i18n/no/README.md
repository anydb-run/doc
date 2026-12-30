# ec_simd

Systematisk Reed–Solomon-erasurekode for objektlagring. Ved skriving beholdes de opprinnelige databrikkene, og det genereres kontrollbrikker. Ved leseforespørsler som møter en frakoblet disk kan bare det nødvendige byteområdet gjenopprettes. Bakgrunnsreparasjon kan fylle inn alle manglende brikker på én gang.

## Bruk

Brikkene overføres i rekkefølgen databrikker først, deretter kontrollbrikker. I eksempelet er databrikken `b` og kontrollbrikken `q` utilgjengelige.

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

  // Nedgradert lesing gjenopretter bare det forespurte området og hopper over manglende kontrollbrikker.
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

  // Bakgrunnsreparasjon fyller inn begge brikkene.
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

## Skriving og lesing

- `Codec::new(k, p)` angir antall databrikker og kontrollbrikker. Begge må være positive heltall, og summen må ikke overstige 255. En instans kan gjenbrukes på tvers av striper.
- `encode` krever at alle brikkene har samme lengde. Hvis slutten ikke fyller en hel stripe, utfyller kalleren og registrerer den opprinnelige lengden.
- `reconstruct_data` brukes til nedgradert lesing. Alle tilgjengelige brikker og målbufferen må dekke samme område innenfor brikkene. Merk brikker som ikke er lest eller som feilet kontrollen, som `false`. For manglende brikker som ikke trenger gjenoppretting overføres en tom slice; kontrollbrikkene beholdes uendret.
- `reconstruct` brukes til reparasjon. For alle manglende brikker må det oppgis en skrivbar buffer med samme lengde. Hvis det totale antallet manglende brikker overstiger `p`, returnerer begge gjenopprettingsgrensesnittene `TooManyMissing`.

Erasurekoden kan ikke gjenkjenne skadede brikker som feilaktig er merket som tilgjengelige. Ved lesing kontrolleres først kontrollsummen til brikkene, og områdelesing må dekke tilhørende kontrollenheter.

## Lagringsformat

Det brukes GF(2⁸), med det primitive polynomet `0x11d`. Koordinaten til datakolonne `j` er `z = p + j`, og koeffisienten for kontrollrad `i` er `z / (i XOR z)`. Divisjonen utføres i den endelige kroppen, og både rader og kolonner teller fra null.

Den første kontrollbrikken er XOR av alle databrikkene. Dette formatet er ikke kompatibelt med tidligere unormaliserte kontrollbrikker. Objektmetadata bør registrere kodingsformatet, brikkeoppsettet og stripestørrelsen. Ved migrering må kontrollbrikkene regenereres med fullstendige data.

## Beregningskostnad

Konstruksjon, koding og gjenoppretting krever ingen heap-allocering. Den generelle gjenopprettingsstien bruker en stabelarray med fast størrelse til å lagre koordinater og vekter, og beregner gjenopprettingskoeffisientene direkte ut fra plasseringen av de manglende brikkene.

Hver brikke prosesserer `L` byte, `d` databrikker mangler, og `r` brikker skal produseres.

- Koding tar O(k + p + kpL) tid.
- Gjenopretting tar O(k + p + kd + krL) tid. Hvis bare én databrikke mangler og den første kontrollbrikken er tilgjengelig, krever gjenopretting av den brikken bare en XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) tilbyr vektoroperasjoner. Grensesnittene på lavt nivå, `mul_slice`, `mul_add_slice` og `xor_slice`, behandler bare prefikset inntil den lengden der inndata og utdata overlapper.
