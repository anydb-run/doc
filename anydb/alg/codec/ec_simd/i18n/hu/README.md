# ec_simd

Objektorientált tároláshoz készült rendszeres Reed–Solomon törléskód. Íráskor az eredeti adatszeletek megmaradnak, és ellenőrző szeletek is létrejönnek. Olvasási kérés esetén, ha egy lemez offline, csak a szükséges bájttartomány állítható helyre. A háttérben futó javítás egyszerre pótolhatja az összes hiányzó szeletet.

## Használat

A szeleteket az adatszeletek, majd az ellenőrző szeletek sorrendjében kell átadni. A példában a `b` adatszelet és a `q` ellenőrző szelet nem érhető el.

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

  // A csökkentett működésű olvasás csak a kért tartományt állítja helyre, és átugorja a hiányzó ellenőrző szeleteket.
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

  // A háttérben futó javítás pótolja a két szeletet.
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

## Írás és olvasás

- A `Codec::new(k, p)` megadja az adatszeletek és az ellenőrző szeletek számát; mindkettő pozitív egész szám, összegük pedig legfeljebb 255 lehet. A példány sávokon átívelően újra felhasználható.
- Az `encode` minden szelet azonos hosszúságát követeli meg. Ha a végén egy sáv nem teljes, a hívó fél tölti ki, és rögzíti az eredeti hosszúságot.
- A `reconstruct_data` csökkentett működésű olvasásra szolgál. Az összes elérhető szeletnek és a célbuférnek ugyanazt a szeletbeli tartományt kell lefednie. A kiolvasatlan vagy ellenőrzési hiba miatt érvénytelen szeleteket `false` értékként kell megjelölni. A visszaállítást nem igénylő hiányzó szeletekhez üres szeletet kell átadni, az ellenőrző szeleteket pedig változatlanul kell hagyni.
- A `reconstruct` javításra szolgál; minden hiányzó szelethez azonos hosszúságú, írható bufért kell biztosítani. Ha a hiányzó szeletek összesszáma meghaladja a `p` értékét, mindkét visszaállítási interfész `TooManyMissing` hibát ad vissza.

A törléskód nem tudja felismerni a tévesen elérhetőnek jelölt sérült szeleteket. Olvasáskor először ellenőrizni kell a szeletek ellenőrzőösszegét; a tartományalapú olvasásnak a megfelelő ellenőrző egységeket is le kell fednie.

## Tárolási formátum

GF(2⁸) testet használ, amelynek primitív polinoma `0x11d`. A `j` adatsor koordinátája `z = p + j`, az `i` ellenőrző sor együtthatója pedig `z / (i XOR z)`; az osztást a véges testben végezzük, a sorok és oszlopok pedig nulláról kezdődnek.

Az első ellenőrző szelet az összes adatszelet XOR-ja. Ez a formátum nem kompatibilis a nem normalizált régi ellenőrző szeletekkel. Az objektum metaadatainak rögzítenie kell a kódolási formátumot, a szeletek elrendezését és a sávméretet. Migráláskor az ellenőrző szeleteket a teljes adattartalom alapján újra kell generálni.

## Számítási terhelés

A konstrukció, a kódolás és a visszaállítás során sem történik halmozós memóriaallokáció. Az általános visszaállítási útvonal rögzített méretű verem-tömbben tárolja a koordinátákat és a súlyokat, majd a hiányzó szeletek pozíciói alapján közvetlenül kiszámítja a visszaállítási együtthatókat.

Minden szelet `L` bájtot kezel; `d` adatszelet hiányzik, és `r` darab szelet kerül kimenetre.

- A kódolás ideje O(k + p + kpL).
- A visszaállítás ideje O(k + p + kd + krL). Ha csak egyetlen adatszelet hiányzik, és az első ellenőrző szelet elérhető, annak visszaállításához elegendő egy XOR-művelet.
- A [fearless_simd](https://crates.io/crates/fearless_simd) vektoros műveleteket biztosít. Az alacsony szintű `mul_slice`, `mul_add_slice` és `xor_slice` interfészek csak a bemenet és a kimenet átfedési hosszúságán belül dolgozzák fel az előtagokat.
