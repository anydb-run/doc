# ultra_loglog

UltraLogLog bāzes skaita aplēses bibliotēka, kas atbalsta `no_std` un `alloc`, īstenojot Otmar Ertl 2024. gada VLDB darbā ierosināto 8 bitu reģistru kodēšanu un slēgtas formas FGRA aplēses metodi.

Izmanto [fearless_simd](https://crates.io/crates/fearless_simd), lai ar vektorizāciju paātrinātu reģistru apvienošanu, [libm](https://crates.io/crates/libm), lai nodrošinātu matemātiskos aprēķinus bez standarta bibliotēkas, un [ihash](https://crates.io/crates/ihash), lai nodrošinātu noklusējuma baitu hašēšanu.

## Veiktspējas novērtējums

Zemāk apkopoti etalona testu rezultāti, kas iegūti, palaižot Apple Silicon izlaidi.

Apvienošanas caurlaides spēja (vektorizētās un skalārās etalona implementācijas salīdzinājums):

- `p=10` (1024 baitu reģistri): vektorizēts `91.5 ns` (`11.19 GB/s`), skalārs `941.9 ns`, paātrinājums `10.30x`
- `p=12` (4096 baitu reģistri): vektorizēts `370.9 ns` (`11.04 GB/s`), skalārs `4150.9 ns`, paātrinājums `11.19x`
- `p=14` (16384 baitu reģistri): vektorizēts `1488.4 ns` (`11.01 GB/s`), skalārs `26190.1 ns`, paātrinājums `17.60x`

Viena ierakstīšana un 4 ceļu izvērtētās partijas caurlaides spēja (1 miljons nejaušu 64 bitu hašu):

- `p=10`: viena `1.75 ns/op` (`570.5 M/s`), partija `1.59 ns/op` (`630.5 M/s`)
- `p=12`: viena `2.32 ns/op` (`431.2 M/s`), partija `2.16 ns/op` (`463.4 M/s`)
- `p=14`: viena `3.79 ns/op` (`263.6 M/s`), partija `3.44 ns/op` (`290.7 M/s`)

Precizitātes novērtējums (bāzes skaits `100000`, 256 neatkarīgi eksperimenti):

- `p=10` (atmiņa 1024 baiti): vidējā novirze `-0.034%`, izmērītā relatīvā standartkļūda `2.304%`, teorētiskā vērtība `2.444%`, HyperLogLog teorētiskā vērtība ar tādu pašu atmiņas apjomu `3.250%`
- `p=12` (atmiņa 4096 baiti): vidējā novirze `-0.162%`, izmērītā relatīvā standartkļūda `1.200%`, teorētiskā vērtība `1.222%`, HyperLogLog teorētiskā vērtība ar tādu pašu atmiņas apjomu `1.625%`

## Iespējas

- Precizitātes parametra diapazons ir ierobežots līdz `4..=20`; ārpus diapazona vai neatbilstošas precizitātes gadījumā tiek skaidri atgriezta kļūda
- Vienbaita reģistri tiek kodēti kā `(k << 2) | h`; `0` apzīmē tukšu slotu, augstākie 6 biti reģistrē galveno rangu, apakšējie 2 biti — sekundāro vēstures bitu
- Ierakstīšanai un apvienošanai tiek izmantoti vienādi reģistru pārvietošanas noteikumi, kas apmierina komutativitātes, asociativitātes un idempotences likumus
- Apvienošanas kodols tiek īstenots ar bez zariem vektoru komandrakstiem un ir pa baitam ekvivalents skalārajai etalona implementācijai
- Iebūvēts serializācijas formāts ar maģisko skaitli, versiju, rezervētajiem laukiem un reģistru derīguma pārbaudi; atbalsta tiešu aplēsi, izmantojot null-copy pārņemtu skatījumu
- Pilnīgi droša Rust implementācija, nulle `unsafe`

## Lietošanas piemērs

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Ierakstīt kopīgu atslēgu kopu divos neatkarīgos skicēs.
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

  // Izmantot vektorizētu reģistru apvienošanu.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializēt un pārbaudīt, izmantojot null-copy pārņemtu skatījumu.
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

## Saskarnes apraksts

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstantes, kas nosaka precizitātes robežas un serializācijas galvenes garumu
- `UltraLogLog`: maināmas bāzes skaita aplēses skice, kas nodrošina `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: null-copy tikai lasāms skatījums, kas balstīts uz serializētiem baitiem un nodrošina `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: vietas režīmā darbojošās reģistru baitu apvienošanas funkcija, kas izmanto vektoru komandrakstus
- `merge_bytes_scalar`, `merge_reg_scalar`: skalārās etalona implementācijas apvienošanas funkcijas, kas paredzētas ekvivalences pārbaudei un salīdzinošiem testiem
- `Error`: kļūdu uzskaitījums, kas tiek atgriezts, ja notiek parametru pārbaudes, apvienošanas vai deserializācijas neveiksme; īsteno `Display` un `core::error::Error`
