# ultra_loglog

UltraLogLog biblioteka za procjenu kardinalnosti koja podržava `no_std` i `alloc`, a implementira 8-bitno kodiranje registara i zatvoreni FGRA procjenjivač koje je Otmar Ertl predstavio na VLDB-u 2024.

Koristi [fearless_simd](https://crates.io/crates/fearless_simd) za vektorsko ubrzanje spajanja registara, [libm](https://crates.io/crates/libm) za matematičke operacije bez standardne biblioteke te [ihash](https://crates.io/crates/ihash) za zadano heširanje bajtova.

## Procjena performansi

Sljedeći su izmjereni rezultati referentnih testova pokrenutih u izdanoj izgradnji za Apple Silicon.

Propusnost spajanja (usporedba vektorske i skalarne referentne implementacije):

- `p=10` (registar od 1024 bajta): vektorska `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, ubrzanje `10.30x`
- `p=12` (registar od 4096 bajta): vektorska `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, ubrzanje `11.19x`
- `p=14` (registar od 16384 bajta): vektorska `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, ubrzanje `17.60x`

Propusnost pojedinačnog i grupnog umetanja s četiri puta proširenim nizom (1 milijun nasumičnih 64-bitnih heševa):

- `p=10`: pojedinačno `1.75 ns/op` (`570.5 M/s`), grupno `1.59 ns/op` (`630.5 M/s`)
- `p=12`: pojedinačno `2.32 ns/op` (`431.2 M/s`), grupno `2.16 ns/op` (`463.4 M/s`)
- `p=14`: pojedinačno `3.79 ns/op` (`263.6 M/s`), grupno `3.44 ns/op` (`290.7 M/s`)

Procjena točnosti (kardinalnost `100000`, 256 neovisnih pokusa):

- `p=10` (memorija 1024 bajta): prosječno odstupanje `-0.034%`, izmjerena relativna standardna pogreška `2.304%`, teorijska vrijednost `2.444%`, teorijska vrijednost HyperLogLog-a s istom količinom memorije `3.250%`
- `p=12` (memorija 4096 bajta): prosječno odstupanje `-0.162%`, izmjerena relativna standardna pogreška `1.200%`, teorijska vrijednost `1.222%`, teorijska vrijednost HyperLogLog-a s istom količinom memorije `1.625%`

## Svojstva

- Raspon parametra točnosti ograničen je na `4..=20`; izvan tog raspona ili pri neusklađenosti točnosti vraća se izričita pogreška
- Jednobajtni registri kodiraju se kao `(k << 2) | h`, pri čemu `0` označava prazan utor, gornjih 6 bita bilježi glavni rang, a donja 2 bita sekundarne povijesne bitove
- Umetanje i spajanje dijele ista pravila prijenosa registara te zadovoljavaju komutativnost, asocijativnost i idempotentnost
- Jezgra spajanja implementirana je bez grananja pomoću vektorskih instrukcija, a po bajt je ekvivalentna skalarnoj referentnoj implementaciji
- Ugrađen je format serializacije s magičnim brojem, verzijom, rezerviranim poljima i provjerom valjanosti registara, koji omogućuje procjenu izravno putem posudbenog prikaza bez kopiranja podataka
- Čista i sigurna implementacija u Rustu, bez `unsafe`

## Primjer uporabe

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Zapišite skup ključeva s presjekom u dvije neovisne skice.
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

  // Upotrijebite vektorsko spajanje registara.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializirajte te provjerite i pročitajte putem posudbenog prikaza bez kopiranja podataka.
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

## Opis sučelja

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstante za granice točnosti i duljinu zaglavlja serializacije
- `UltraLogLog`: skica za procjenu promjenjive kardinalnosti koja pruža `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: samo za čitanje prikaz bez kopiranja podataka, zasnovan na serializiranim bajtovima, koji pruža `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funkcija za spajanje bajtova registara na mjestu, zasnovana na vektorskim instrukcijama
- `merge_bytes_scalar`, `merge_reg_scalar`: skalarne referentne funkcije za spajanje, namijenjene provjeri ekvivalentnosti i usporednim testiranjima
- `Error`: enumeracija pogrešaka koja se vraća pri neuspjehu provjere parametara, spajanja ili deserializacije, a implementira `Display` i `core::error::Error`
