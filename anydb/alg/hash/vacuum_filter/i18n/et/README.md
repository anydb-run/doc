# vacuum_filter

Dünamiiline Vacuum Filter, mis toetab suure koormusega kirjutamist, päringuid ja kustutamist ning on mõeldud `no_std`-keskkondadele ja kaasaskantavatele vektoriseerimise stsenaariumidele.

Põhineb Wangi ja Zhou (VLDB) alternatiivse vahemiku aadressimisel ning sümmeetrilisel involutsioonil, säilitades lokalisuse ja toetades samal ajal kõrget pesade kasutusastet. Kui väljapuhistamise ahel ületab piiri, tagasiastitatakse kõik asendamised pööratud järjekorras ja tagastatakse `Error::Full`, et tagada juba kirjutatud võtmete kadumatus.

Pakub erineva sõrmejälje laiusega `Vf8` ja `Vf16`, mille mõlemas on sisseehitatud null `unsafe`-operatsioonidega vektoritünnide sobitamise tuum; `no_std`-keskkonnas kasutatakse automaatselt sihtplatvormi baasjoone tagaosa.

${ ./bench.md }

## Kasutamine

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Kustutab ühe võtme, jättes ülejäänud kirjutatud võtmed endiselt kättesaadavaks.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Partii-päringutes kasutatakse uuesti eelnevalt arvutatud hääreid ning põimitud vektorite sobitamist.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 vähendab valepositiivsete tulemuste arvu, kuid selle liides jääb Vf8-ga sümmeetriliseks.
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

## Liides

`Vf8` ja `Vf16` pakuvad sümmeetrilist meetodite kogumit:

- `with_capacity(item_n)`: eraldab tünnide massiivi sihtmahtuvuse järgi ning käsitleb automaatselt nullmahtuvuse ja väga väikese mahtuvuse piirjuhte.
- `insert_hash(hash)` / `insert_key(key)`: kirjutab eelnevalt arvutatud hääre või algse võtme; väljapuhistamise piiri ületamisel tehakse täielik tagasivõtmine ja tagastatakse `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: sobitab paralleelselt peamise ja varutünni sõrmejäljepesi.
- `contains_batch(hash_li, out)`: teeb partii-päringu sisendi- ja väljundviilude ühise eesliite põhjal.
- `delete_hash(hash)` / `delete_key(key)`: eemaldab ühe sobiva sõrmejälje koopia ja tagastab, kas kustutamine õnnestus.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: tagastavad praeguse oleku ning sõrmejälgede salvestamise kulu.
- `clear()`: tühjendab kõik pesad, jättes juba eraldatud mälu alles.

## Veatüübid

- `Error::Full`: väljapuhistamise piir on saavutatud ja sisestamine ei ole enam võimalik; kõik muudatused on tagasi võetud.
- `Error::CapacityOverflow`: mahtuvuse arvutus ületab aadressitava mälu ulatuse.

## Omadused ja sõltuvused

Standardseks on lubatud `std`-omadus, mis võimaldab käitusajal vektorinstruktsioonide jaotust; standardomaduste keelamisel sõltub ainult `alloc`-ist.

- [ihash](https://crates.io/crates/ihash): algsete võtmete häärimine.
- [fearless_simd](https://crates.io/crates/fearless_simd): ohutu ja kaasaskantav vektorite sobitamine.
