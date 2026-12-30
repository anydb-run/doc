# ec_simd

Kod Reed–Solomon për fshirje, i tipit sistemor, për ruajtjen e orientuar nga objektet. Gjatë shkrimit ruhen fragmentet origjinale të të dhënave dhe gjenerohen fragmente kontrolli. Kur gjatë një kërkese leximi ndeshet një disk jashtë funksionit, mund të rivendosen vetëm intervalet e kërkuara të baitëve. Rindërtimi në sfond mund të plotësojë njëkohësisht të gjitha fragmentet që mungojnë.

## Përdorimi

Transmetoni fragmentet me radhë, fillimisht fragmentet e të dhënave dhe më pas fragmentet e kontrollit. Në shembull, fragmenti i të dhënave `b` dhe fragmenti i kontrollit `q` nuk janë të disponueshëm.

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

  // Leximi i nivelit të ulët rivendos vetëm intervalin e kërkuar dhe i anashkalon fragmentet e kontrollit që mungojnë.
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

  // Rindërtimi në sfond plotëson dy fragmentet.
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

## Shkrimi dhe leximi

- `Codec::new(k, p)` përcakton numrin e fragmenteve të të dhënave dhe atë të fragmenteve të kontrollit; të dyja duhet të jenë numra pozitivë dhe shuma e tyre të mos tejkalojë 255. Instancat mund të ripërdoren ndërmjet shiritave.
- `encode` kërkon që të gjitha fragmentet të kenë të njëjtën gjatësi. Kur pjesa e fundit nuk përbën një shirit të plotë, thirrësi e plotëson atë dhe regjistron gjatësinë origjinale.
- `reconstruct_data` përdoret për leximin e nivelit të ulët. Të gjitha fragmentet e disponueshme dhe tamponi i synuar duhet të mbulojnë të njëjtin interval brenda fragmenteve. Fragmentet që nuk janë lexuar ose që dështuan në kontroll duhet të shënohen me `false`. Për fragmentet që mungojnë dhe që nuk kanë nevojë të rivendosen, transmetohet një prerje bosh, ndërsa fragmentet e kontrollit mbeten të pandryshuara.
- `reconstruct` përdoret për rindërtimin; për çdo fragment që mungon duhet të sigurohet një tampon i shkruajtshëm me të njëjtën gjatësi. Kur numri i përgjithshëm i fragmenteve që mungojnë e tejkalon `p`, të dyja ndërfaqet e rivendosjes kthejnë `TooManyMissing`.

Kodi për fshirje nuk mund t’i dallojë fragmentet e dëmtuara që janë shënuar gabimisht si të disponueshme. Gjatë leximit kontrollohet fillimisht shuma kontrolluese e fragmentit; leximi sipas intervalit duhet të mbulojë njësirat përkatëse të kontrollit.

## Formati i ruajtjes

Përdoret GF(2⁸), me polinomin fillestar `0x11d`. Koordinata e kolonës `j` të të dhënave është `z = p + j`, ndërsa koeficienti i rreshtit `i` të kontrollit është `z / (i XOR z)`; pjesëtimi kryhet në fushën e fundit. Rreshtat dhe kolonat fillojnë nga zero.

Fragmenti i parë i kontrollit është rezultati i operacionit XOR mbi të gjitha fragmentet e të dhënave. Ky format nuk është i përputhshëm me fragmentet e vjetra të kontrollit të pahnormalizuara. Metadatat e objektit duhet të regjistrojnë formatin e kodimit, renditjen e fragmenteve dhe madhësinë e shiritit. Gjatë migrimit, fragmentet e kontrollit duhet të rigjenerohen duke përdorur të dhënat e plota.

## Kostoja e llogaritjes

Ndërtimi, kodimi dhe rivendosja nuk kryejnë asnjë alokim në grumbull. Rruga e përgjithshme e rivendosjes përdor një varg staku me madhësi fikse për të ruajtur koordinatat dhe peshat, ndërsa koeficientët e rivendosjes llogariten drejtpërdrejt sipas pozicionit të fragmenteve që mungojnë.

Përpunohen `L` baitë për çdo fragment; mungojnë `d` fragmente të dhënash dhe prodhohen `r` fragmente.

- Koha e kodimit është O(k + p + kpL).
- Koha e rivendosjes është O(k + p + kd + krL). Kur mungon vetëm një fragment i të dhënave dhe fragmenti i parë i kontrollit është i disponueshëm, rivendosja e tij kërkon vetëm një operacion XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) ofron operacione vektoriale. Ndërfaqet bazë `mul_slice`, `mul_add_slice` dhe `xor_slice` përpunojnë vetëm prefikset brenda gjatësisë së mbivendosjes midis hyrjeve dhe daljeve.
