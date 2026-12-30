# ultra_loglog

UltraLogLog kardinalumo vertinimo eskinė biblioteka, palaikanti `no_std` ir `alloc`, įgyvendinanti Otmar Ertl VLDB 2024 pasiūlytą 8 bitų registro kodavimą ir uždarojo formato FGRA vertintoją.

Vektorizuoto registro jungimo pagreiti – [fearless_simd](https://crates.io/crates/fearless_simd), standartinės bibliotekos nepriklausmų skaičiavimui – [libm](https://crates.io/crates/libm), numatytoji baitų hash funkcija – [ihash](https://crates.io/crates/ihash).

## Produktvumo vertinimas

Apple Silicon platformos leidinyje (release) atliktų produktvumo testų faktiniai rezultatai pateikti žemiau.

Jungimo pralaidumas (vektoriavimas prieš skaliarinį atitikmenį):

- `p=10` (1024 baitų registras): vektorizuota `91.5 ns` (`11.19 GB/s`), skaliarinė `941.9 ns`, pagreitis `10.30x`
- `p=12` (4096 baitų registras): vektorizuota `370.9 ns` (`11.04 GB/s`), skaliarinė `4150.9 ns`, pagreitis `11.19x`
- `p=14` (16384 baitų registras): vektorizuota `1488.4 ns` (`11.01 GB/s`), skaliarinė `26190.1 ns`, pagreitis `17.60x`

Vienkartio ir 4 kelių išklotinio grupinio įterpimo pralaidumas (1 000 000 atsitiktinių 64 bitų hash):

- `p=10`: vienkartinis `1.75 ns/op` (`570.5 M/s`), grupinis `1.59 ns/op` (`630.5 M/s`)
- `p=12`: vienkartinis `2.32 ns/op` (`431.2 M/s`), grupinis `2.16 ns/op` (`463.4 M/s`)
- `p=14`: vienkartinis `3.79 ns/op` (`263.6 M/s`), grupinis `3.44 ns/op` (`290.7 M/s`)

Tikslumo vertinimas (kardinalumas `100000`, 256 nepriklausmų bandymų grupių):

- `p=10` (atmintis 1024 B): vidutinė paklaida `-0.034%`, matuota santykinė standartinė klaida `2.304%`, teorinė `2.444%`, to paties atminties kiekio HyperLogLog teorinė `3.250%`
- `p=12` (atmintis 4096 B): vidutinė paklaida `-0.162%`, matuota santykinė standartinė klaida `1.200%`, teorinė `1.222%`, to paties atminties kiekio HyperLogLog teorinė `1.625%`

## Savybės

- Tikslumo parametras apribotas `4..=20` diapazonu; viršijus ribą ar neatitikus tikslumui, grąžomas išskirtinis klaidos pranešimas
- Vieno baito registras koduojamas pagal `(k << 2) | h`, kur `0` reiškia tuščią langelį, aukštesnės 6 bitų fiksuoja pagrindinę rangą, žemesnės 2 bitų – antrinės istorijos bitus
- Įterpimas ir jungimas naudoja tas pačias registro perėjimo taisykles, tenkinančias komutatyvumo, asociatyvumo ir idempotentiškumo savybes
- Jungimo branduolys įgyvendintas naudojant be šakų vektorinius įsakymus, baitas po baito atitinka skaliarinį atitikmenį
- Integruotas serializacijos formatas su burtų skaičiumi, versija, rezervuotais laukais ir registro teisingumo patikra; palaiko tiesioginį vertinimą per nulinio kopijavimo skolinimo rodiklį
- Saugus Rust įgyvendinimas, be `unsafe`

## Naudojimo pavyzdys

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Įrašyti perėjantis raktų rinkinius į du nepriklausmus eskinius.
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

  // Naudoti vektorizuotą registro jungimą.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializuoti ir per nulinio kopijavimo skolinimo rodiklį tikrinti bei skaityti.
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

## Sąsajos aprašymas

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: tikslumo ribų ir serializacijos viršutinės dalies ilgio konstantos
- `UltraLogLog`: keičiamas kardinalumo vertinimo eskinis, teikiantis `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: serializuotų baitų pagrindu sukurtas nulinio kopijavimo tik skaitymui skirtas rodiklis, teikiantis `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: vietoje veikiantis registro baitų jungimo veiksmas, pagrįstas vektoriniais įsakymais
- `merge_bytes_scalar`, `merge_reg_scalar`: skaliariniai jungimo atitikmenys, skirti ekvivalentiškumo patikrai ir palyginamiesiems vertinimams
- `Error`: klaidų enum, grąžinamas nepavykus parametrų patikrai, jungimui ar deserializacijai; įgyvendina `Display` ir `core::error::Error`
