# ec_simd

Sisteman Reed–Solomon-korekta-kodon por objekta stokado. Dum skribo la originalaj datumfragmentoj estas konservataj kaj kontrolfragmentoj estas generataj. Kiam legopeto renkontas foran diskon, eblas restarigi nur la bezonatan baitintervalon. Fona riparado povas unufoje kompletigi ĉiujn mankantajn fragmentojn.

## Uzo

La fragmentoj estas enigitaj laŭ la sinsekvo: datumfragmentoj unue, kontrolfragmentoj poste. En la ekzemplo la datumfragmento `b` kaj la kontrolfragmento `q` ne disponeblas.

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

  // Malaltigita legado restarigas nur la petitan intervalon kaj preterlasas mankantajn kontrolfragmentojn.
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

  // Fona riparado kompletigas du fragmentojn.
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

## Skribo kaj legado

- `Codec::new(k, p)` specifas la nombron de datumfragmentoj kaj kontrolfragmentoj; ambaŭ estas pozitivaj nombroj kaj ilia sumo ne superu 255. Instanco povas esti reuzata tra pluraj strioj.
- `encode` postulas, ke ĉiuj fragmentoj havu la saman longon. Se la fino ne atingas la longon de unu strio, la alvokanto plenigas ĝin kaj registras la originalan longon.
- `reconstruct_data` servas por malaltigita legado. Ĉiuj disponeblaj fragmentoj kaj la celbufero devas kovri la saman fragmentan intervalon. Marku fragmentojn, kiuj ne estis legitaj aŭ kiuj fiaskis kontrolon, per `false`. Por mankantaj fragmentoj, kiuj ne bezonas restarigon, enigu malplenan tranĉaĵon; kontrolfragmentoj restu senŝanĝitaj.
- `reconstruct` servas por riparado; por ĉiuj mankantaj fragmentoj devas esti provizitaj skribindaj buferoj de la sama longo. Se la suma nombro de mankantaj fragmentoj superas `p`, ambaŭ restarigaj interfacoj returnas `TooManyMissing`.

Korekta-kodo ne povas identigi difektajn fragmentojn, kiuj estis erare markitaj kiel disponeblaj. Dum legado unue kontrolu la kontrolsumojn de la fragmentoj; intervala legado devas kovri la respondajn kontrolunuojn.

## Stokformato

GF(2⁸) estas uzata, kun la primitiva polinomo `0x11d`. La koordinato de datumkolono `j` estas `z = p + j`, kaj la koeficiento de kontrolvico `i` estas `z / (i XOR z)`; la divido estas farata en la finia korpo, kaj vicoj kaj kolonoj komenciĝas de nulo.

La unua kontrolfragmento estas la ekskluziva AŬ de ĉiuj datumfragmentoj. Ĉi tiu formato ne kongruas kun la ne-normaligitaj malnovaj kontrolfragmentoj. Objekta metadato devus registri la kodan formaton, la aranĝon de fragmentoj kaj la grandecon de strio. Dum migrado la kontrolfragmentoj devas esti regeneritaj el la kompletaj datumoj.

## Kalkula kosto

Nek konstruado nek kodado nek restarigo faras heap-aliĝon. La ĝenerala restarigvojo uzas fiksgrandajn stakajn vektorojn por konservi koordinatojn kaj pezojn, kaj rekte kalkulas la restarigajn koeficientojn laŭ la pozicioj de la mankantaj fragmentoj.

Ĉiu fragmento estas prilaborata je `L` bajtoj; mankas `d` datumfragmentoj kaj estas eldonataj `r` fragmentoj.

- La kodado bezonas tempon O(k + p + kpL).
- La restarigo bezonas tempon O(k + p + kd + krL). Se mankas nur unu datumfragmento kaj la unua kontrolfragmento disponeblas, restarigi tiun fragmenton bezonas nur ekskluzivan AŬ.
- [fearless_simd](https://crates.io/crates/fearless_simd) provizas vektorajn operaciojn. La subaj interfacoj `mul_slice`, `mul_add_slice` kaj `xor_slice` prilaboras nur la prefiksojn laŭ la interkovrita longo de enigo kaj eligo.
