# vacuum_filter

Dinaminis „Vacuum Filter", palaikantis didelės apkrovos įrašymą, užklausas ir šalinimą, skirtas `no_std` bei nešiojamiesiems vektorizavimo scenarijams.

Remiantis Wang & Zhou (VLDB) pasiūlytu alternatyvių intervalų adresavimu ir simetriniu atitikties žemėlapinimu, išlaikomas lokalumas kartu su dideliu lizdų panaudojimu. Peržengus šalinimo grandinės ribą visi pakeitimai atšaukiami atvirkštine tvarka ir grąžinama `Error::Full`, todėl jau įrašyti raktai neprarandami.

Siūlomos skirtingo pirštų atspaudų pločio versijos `Vf8` ir `Vf16`, abiem integruotas vektorinį kibirėlių atitikimą apšviesantis brandulys, nenaudojantis nė vieno `unsafe`; `no_std` aplinkoje automatiškai pasitelkiamas tikslinės platformos bazinis galinis komponentas.

${ ./bench.md }

## Naudojimas

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Pašalinamas vienas raktas, o visi kiti įrašyti rakčiai lieka pasiekiami.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Masinėse užklausose pernaudojami iš anksto apskaičiuoti maišos kodai ir taikomas persidengiantis vektorinis atitikimas.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 sumažina klaidingų teiginių tikimybę, o jo sąsaja išlieka simetriška Vf8 sąsajai.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Sąsaja

`Vf8` ir `Vf16` pateikia simetrišką metodų rinkinį:

- `with_capacity(item_n)`: skiria kibirėlių masyvą pagal nurodytą talpą ir automatiškai apdoroja tuščios bei minimalios talpos ribinius atvejus.
- `insert_hash(hash)` / `insert_key(key)`: įrašo iš anksto apskaičiuotą maišos kodą arba originalų raktą; peržengus šalinimo ribą visi pakeitimai atšaukiami ir grąžinama `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: lygiagrečiai tikrina pirštų atspaudų lizdus pagrindiniame ir papildomame kibire.
- `contains_batch(hash_li, out)`: atlieka masinę užklausą pagal bendrą įvesties ir išvesties skaidinių priešdėlę.
- `delete_hash(hash)` / `delete_key(key)`: pašalina vieną atitinkamą pirštų atspaudų kopiją ir grąžina informaciją apie sėkmingą pašalinimą.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: grąžina dabartinę būseną ir pirštų atspaudų saugojimo sąnaudas.
- `clear()`: išvalo visus lizdus, bet išsaugo jau priskirtą atmintį.

## Klaidų tipai

- `Error::Full`: pasiekta šalinimo riba, todėl nebegalima įrašyti daugiau duomenų; visi pakeitimai jau atšaukti.
- `Error::CapacityOverflow`: apskaičiuota talpa viršija adresuojamos atminties ribas.

## Savybės ir priklausomybės

Pagal numatytuosius nustatymus įgalinama `std` savybė, suteikianti galimybę vykdomojo metu persijungti tarp vektorinių instrukcijų; išjungus numatytąsias savybes, naudojama tik `alloc`.

- [ihash](https://crates.io/crates/ihash): originalaus rakto maišos kodų skaičiavimas.
- [fearless_simd](https://crates.io/crates/fearless_simd): saugus ir nešiojamas vektorinis atitikimas.
