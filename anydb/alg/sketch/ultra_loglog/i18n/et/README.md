# ultra_loglog

UltraLogLog kardinaalsuse hindamise teek, mis toetab `no_std` ja `alloc` keskkonda ning rakendab Otmar Ertl'i VLDB 2024 ettepanekus kirjeldatud 8-bitist registrikodeeringut ja suletud kujul FGRA-hindajat.

Kasutab [fearless_simd](https://crates.io/crates/fearless_simd) registrite ühendamise vektoriseeritud kiirendamiseks, [libm](https://crates.io/crates/libm) standardteegita matemaatiliste arvutuste pakkumiseks ning [ihash](https://crates.io/crates/ihash) vaikimisi baidihashingu tagamiseks.

## Tõhususe hindamine

Järgmised on tegeliked tulemused, mida saadi Apple Siliconi vabaversionil joostes võrdlustesteid.

Ühendamise läbilaskevõime (vektoriseeritud ja skalaarse võrdlusrakenduse võrdlus):

- `p=10` (1024 baiti registreid): vektoriseeritud `91.5 ns` (`11.19 GB/s`), skalaarne `941.9 ns`, kiirendus `10.30x`
- `p=12` (4096 baiti registreid): vektoriseeritud `370.9 ns` (`11.04 GB/s`), skalaarne `4150.9 ns`, kiirendus `11.19x`
- `p=14` (16384 baiti registreid): vektoriseeritud `1488.4 ns` (`11.01 GB/s`), skalaarne `26190.1 ns`, kiirendus `17.60x`

Ühe- ja neljateelise lahtipakkimisega partii sisestamise läbilaskevõime (1 miljon juhuslikku 64-bitist hahhi):

- `p=10`: ühekordne `1.75 ns/op` (`570.5 M/s`), partii `1.59 ns/op` (`630.5 M/s`)
- `p=12`: ühekordne `2.32 ns/op` (`431.2 M/s`), partii `2.16 ns/op` (`463.4 M/s`)
- `p=14`: ühekordne `3.79 ns/op` (`263.6 M/s`), partii `3.44 ns/op` (`290.7 M/s`)

Täpsuse hindamine (kardinaalsus `100000`, 256 sõltumatut katset):

- `p=10` (1024 baiti mälu): keskmine hälve `-0.034%`, mõõdetud suhteline standardviga `2.304%`, teoreetiline väärtus `2.444%`, samas mahuks HyperLogLogi teoreetiline väärtus `3.250%`
- `p=12` (4096 baiti mälu): keskmine hälve `-0.162%`, mõõdetud suhteline standardviga `1.200%`, teoreetiline väärtus `1.222%`, samas mahuks HyperLogLogi teoreetiline väärtus `1.625%`

## Omadused

- Täpsuse parameetri vahemik on piiratud väärtustega `4..=20`; väljaspool seda vahemikku või mittesobiva täpsuse korral tagastatakse selgesõnaliselt viga
- Ühebaidised registrid kodeeritakse kujul `(k << 2) | h`, kus `0` tähistab tühja kohta, ülemised 6 bitti salvestavad põhirangu ja alumised 2 bitti teisese ajaloo biite
- Sisestamisel ja ühendamisel kasutatakse samu registrite ülekandereegleid, mis rahuldavad kommutatiivsuuse, assotsiatiivsuse ja idempotentsuse seadust
- Ühendamise tuum on rakendatud haruvabade vektorinstruktsioonidega ning on baidi haaval ekvivalentne skalaarse võrdlusrakendusega
- Sisaldab sisseehitatud järjestusvormingut, mis hõlmab magic numberit, versiooni, reservvälju ja registrite kehtivuse kontrolli, ning toetab nullkoopiaga laenatud vaate kaudu otsest hindamist
- Puhtalt turvaline Rusti rakendus, ilma ühegi `unsafe` kasutamiseta

## Kasutusnäide

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Kirjutame kahte sõltumatuid sketše, mille võtmekogumitel on ühisosa.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Kasutame registrite vektoriseeritud ühendamist.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Järjestame ja kontrollime ning loeme andmed nullkoopiaga laenatud vaate kaudu.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Liidesed

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: täpsuse piiride ja järjestatud pealkirja pikkuse konstandid
- `UltraLogLog`: muutuva kardinaalsusega hindamissketš, mis pakub meetodeid `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` ja `as_ref`
- `UltraLogLogRef`: järjestatud baitide põhine nullkoopiaga ainult-lugemisvaade, mis pakub meetodeid `from_bytes`, `precision`, `estimate`, `as_bytes` ja `is_empty`
- `merge_bytes`: vektorinstruktsioonidel põhinev registrite baitide kohapealne ühendamise funktsioon
- `merge_bytes_scalar`, `merge_reg_scalar`: skalaarsed võrdlusühendamise funktsioonid, mida kasutatakse vastavuse kontrollimiseks ja võrdlevateks testideks
- `Error`: parameetrite kontrolli, ühendamise või deseerialiseerimise ebaõnnestumisel tagastatav veaenumatsioon, mis rakendab `Display` ja `core::error::Error`
