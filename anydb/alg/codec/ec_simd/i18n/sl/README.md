# ec_simd

Sistemski Reed–Solomonovi kode za odpravljanje izbrisov, zasnovani za shranjevanje na podlagi objektov. Med zapisovanjem se ohranijo izvirni podatkovni fragmenti in ustvarijo kontrolni fragmenti. Ko se med branjem pojavi neuspeh diska, je mogoče obnoviti le zahtevani razpon bajtov. Ozadno popravljanje lahko naenkrat dopolni vse manjkajoče fragmente.

## Uporaba

Fragmente predajte v vrstnem redu, v katerem so podatkovni fragmenti pred kontrolnimi. V primeru nista na voljo podatkovni fragment `b` in kontrolni fragment `q`.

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

  // Pri branju z zmanjšano stopnjo se obnovi le zahtevani razpon, manjkajoči kontrolni fragmenti pa se preskočijo.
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

  // Ozadno popravljanje dopolni oba fragmenta.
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

## Zapis in branje

- `Codec::new(k, p)` določa število podatkovnih in kontrolnih fragmentov. Oba sta pozitivni števili, njuna vsota pa ne sme presegati 255. Primerke je mogoče ponovno uporabiti med trakovi.
- `encode` zahteva, da so vsi fragmenti enake dolžine. Če končna sekcija ne doseže celotne dolžine traku, jo polni klicatelj in zabeleži prvotno dolžino.
- `reconstruct_data` se uporablja za branje z zmanjšano stopnjo. Vsi razpoložljivi fragmenti in ciljna medpomnilniška območja morajo zajemati isti razpon znotraj fragmenta. Fragmente, ki niso bili prebrani ali pri katerih kontrolna vsota ni bila uspešna, označite z `false`. Za manjkajoče fragmente, ki jih ni treba obnoviti, predajte prazen rez, kontrolne fragmente pa pustite nespremenjene.
- `reconstruct` se uporablja za popravljanje; za vse manjkajoče fragmente je treba zagotoviti pisalna medpomnilniška območja enake dolžine. Če skupno število manjkajočih fragmentov presega `p`, obe vmesniki za obnovitev vrneta `TooManyMissing`.

Kodela za odpravljanje izbrisov ne morejo prepoznati poškodovanih fragmentov, ki so bili napačno označeni kot razpoložljivi. Pri branju se najprej preveri kontrolna vsota fragmenta, branje razpona pa mora zajeti ustrezne kontrolne enote.

## Oblika shranjevanja

Uporablja se GF(2⁸), primitivni polinom pa je `0x11d`. Koordinata podatkovnega stolpca `j` je `z = p + j`, koeficient kontrolne vrstice `i` pa `z / (i XOR z)`. Deljenje poteka v končnem polju, vrstice in stolpci pa se štejejo od nič.

Prvi kontrolni fragment je ekskluzivna ali (XOR) vseh podatkovnih fragmentov. Ta oblika ni združljiva s starimi, nenormaliziranimi kontrolnimi fragmenti. Metapodatki objekta morajo vsebovati informacije o obliki kodiranja, razporeditvi fragmentov in velikosti traku. Med selitvijo je treba kontrolne fragmente znova ustvariti na podlagi celotnih podatkov.

## Izračunski stroški

Konstrukcija, kodiranje in obnovitev ne uporabljajo porazdelitve na kupu. Splošna pot obnovitve v poljih določene velikosti na skladu shranjuje koordinate in uteži ter neposredno izračuna obnovitvene koeficiente glede na položaje manjkajočih fragmentov.

Vsak fragment obdeluje `L` bajtov; manjka `d` podatkovnih fragmentov, izvoz pa je `r` fragmentov.

- Kodiranje traja O(k + p + kpL).
- Obnovitev traja O(k + p + kd + krL). Če manjka le en podatkovni fragment in je prvi kontrolni fragment na voljo, je za njegovo obnovitev potrebna le operacija ekskluzivne ali.
- [fearless_simd](https://crates.io/crates/fearless_simd) zagotavlja vektorske operacije. Nizkornivni vmesniki `mul_slice`, `mul_add_slice` in `xor_slice` obdelujejo samo prefikse znotraj prekrivajočih se dolžin vhodov in izhodov.
