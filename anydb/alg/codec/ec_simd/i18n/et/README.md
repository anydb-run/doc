# ec_simd

Objektorienteeritud salvestuse süsteemne Reed–Solomoni veakorrigeerimiskood. Kirjutamisel säilitatakse algandmete fragmendid ja luuakse kontrollfragmendid. Lugemispäringu korral, kui mõni ketas on võrgust väljas, saab taastada ainult vajaliku baitide vahemiku. Taustaprotsess võib korraga täiendada kõik puuduvad fragmendid.

## Kasutamine

Edastage fragmendid järjekorras, kus andmefragmendid on ees ja kontrollfragmendid taga. Näites pole andmefragment `b` ja kontrollfragment `q` saadaval.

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

  // Taandatud lugemine taastab ainult nõutud vahemiku ja jätab puuduvad kontrollfragmendid vahele.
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

  // Taustaprotsess täiendab mõlemad fragmendid.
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

## Kirjutamine ja lugemine

- `Codec::new(k, p)` määrab andmefragmentide ja kontrollfragmentide arvu; mõlemad peavad olema positiivsed ning nende summa ei tohi ületada 255. Instantsi saab taaskasutada ribade vahel.
- `encode` eeldab, et kõik fragmendid on sama pikkusega. Kui viimane riba on puudulik, peab kutsuja lisama täiendavaid baite ja salvestama algse pikkuse.
- `reconstruct_data` kasutatakse taandatud lugemiseks. Kõik saadaval olevad fragmendid ja sihtpuffer peavad hõlmama fragmendi sees sama vahemikku. Märkige lugemata või kontrollis läbikukkunud fragmendid väärtusega `false`. Puuduvate fragmentide puhul, mida ei ole vaja taastada, edastage tühi lõik; kontrollfragmendid jätke muutumatuna.
- `reconstruct` kasutatakse parandamiseks; kõigi puuduvate fragmentide jaoks tuleb esitada sama pikkusega kirjutatav puffer. Kui puuduvate fragmentide koguarv ületab `p`, tagastavad mõlemad taastamisliidesed vea `TooManyMissing`.

Veakorrigeerimiskood ei suuda tuvastada vigaseid fragmente, mis on ekslikult märgitud saadavaks. Lugemise ajal kontrollitakse esmalt fragmentide kontrollsummasid; vahemikuloemine peab hõlmama vastavaid kontrollühikuid.

## Salvestusvorming

Kasutatakse GF(2⁸)-d, algpolünoomiks on `0x11d`. Andmeveeru `j` koordinaat on `z = p + j`, kontrollrea `i` kordaja on `z / (i XOR z)`; jagamine toimub lõplikus väljas ning read ja veerud algavad nullist.

Esimene kontrollfragment on kõigi andmefragmentide XOR. See vorming ei ole ühilduv normaliseerimata vanade kontrollfragmentidega. Objekti metaandmed peaksid salvestama kodeerimisvormingu, fragmentide paigutuse ja riba suuruse. Üleandmisel tuleb kontrollfragmendid täielike andmete põhjal uuesti genereerida.

## Arvutuskoormus

Ehitamisel, kodeerimisel ja taastamisel heap-jaotusi ei tehta. Üldine taastamisrada salvestab fikseeritud suurusega virnmassiivi koordinaadid ja kaalud ning arvutab taastamiskordajad otse puuduvate fragmentide asukohtade põhjal.

Iga fragment töötleb `L` baiti; puudub `d` andmefragmenti ja väljundiks on `r` fragmenti.

- Kodeerimise kulu on O(k + p + kpL).
- Taastamise kulu on O(k + p + kd + krL). Kui puudub ainult üks andmefragment ja esimene kontrollfragment on saadaval, piisab selle fragmendi taastamiseks XOR-operaatsioonist.
- [fearless_simd](https://crates.io/crates/fearless_simd) pakub vektorarvutusi. Madalataseme liidesed `mul_slice`, `mul_add_slice` ja `xor_slice` töötavad ainult sisendi ja väljundi kattuvuse ulatuses oleva eesliitega.
