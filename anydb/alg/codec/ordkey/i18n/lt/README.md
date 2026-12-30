# ordkey

Tvarką išsaugantis, abipusis sažinio raktų kodavimo biblioteka saugojimo varikliams, indeksų sluoksniui ir objektų metaduomenims; palaiko `no_std` ir visiškai saugų Rust, o pasitelkusi [fearless_simd](https://crates.io/crates/fearless_simd) spartina nulinio baito skenavimą bei bitinį neigimą.

Užtikrina injektyvumą, priešdėlių nebuvimą ir griežtą tvarkos izomorfizmą; bet kurio sažinio sujungimas gali būti vienareikšmiškai ir atvirkščiai iššifruotas, nenaudojant heuristinių atskirtukų ar apkarpymo spėjimų.

## Savybės

- Fiksuoto pločio skaitinių reikšmių visos tvarkos atvaizdavimas: apima neneigiamus sveikuosius skaičius, su apverstu ženklo bitu žymiuosius sveikuosius skaičius, IEEE-754 visos tvarkos slankiojančiojo kablelio skaičius ir logines reikšmes, taip pat palaiko griežtą mažėjančią variantę su bitiniu neigimu
- Kintamo ilgio baitų kodavimas be nulinio baito pakeitimų: didėjančia tvarka `0x00` pakeičiamas į `0x00 0xFF` ir baigiamas `0x00 0x00`; įvestis be nulinio baito paprastai padidėja tik 2 baitais, o mažėjančia tvarka gaunamas tikslus bitinis papildinys
- Tikslus priešdėlio viršutinis rėžis: `prefix_end` ir `bytes_prefix_bounds` apskaičiuoja mažiausią tarpusavyje nesuderinamą viršutinį rėžį; įvestis, sudaryta vien iš `0xFF`, aiškiai grąžina `None`, kad būtų išvengta nepastebimo perėjimo per ribą
- Griežtas standartizuotas iššifravimas: `KeyCursor` ir baitų iššifruotuvas atmeta apkarpymą, netinkamus pakeitimus, netinkamas logines reikšmes ir galinius nevalomus baitus
- Įgyvendinimas be nė vieno `unsafe`, galintis veikti `no_std` aplinkoje su `alloc`

## Naudojimo pavyzdys

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Koduojamas sudėtinio objekto versijos sažinis: (domenos žyma, kibiro numeris, objekto raktas, mažėjančios tvarkos laiko žyma).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Apskaičiuojamas tikslus pusiau atviras priešdėlio intervalas, leidžiantis atskirtukus sujungti ir peršokti.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Sąsajų aprašymas

- `KeyEncoder`: grandininis sažinių koduotuvas, palaikantis bazinių tipų didėjančios ir mažėjančios tvarkos variantes, galąstantį baitų srautą bei negaląstą priešdėlį
- `KeySink`: koduotojo išvesties abstrakcija; numatytasis įgyvendinimas – `Vec<u8>`
- `KeyCursor`: nulinio kopijavimo nuoseklusis iššifruotuvas; `finish` griežtai patikrina, ar galinėje dalyje neliko baitų
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: atskiros baitų laukų kodavimo ir iššifravimo funkcijos
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkcijos tiksliam pusiau atviram priešdėlio viršutiniam rėžiui, padidinimui vietoje, tiesioginiam sekėjų paieškai ir intervalams apskaičiuoti
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkcijos fiksuoto ilgio krūvinio masyvams koduoti ir iššifruoti be papildomos atminties skyrimo
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: pagalbinės funkcijos vektor
- `Error`：kodavimo ir dekodavimo klaidų enumas, įgyvendinantis `Display` ir `core::error::Error`
