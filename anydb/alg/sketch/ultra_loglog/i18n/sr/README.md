# ultra_loglog

Biblioteka za procenu kardinalnosti UltraLogLog sa podrškom za `no_std` i `alloc`, implementira 8-bitno kodiranje registara i FGRA procenitelj u zatvorenom obliku predložen od strane Otmar Ertla na VLDB 2024.

Koristi [fearless_simd](https://crates.io/crates/fearless_simd) za vektorsko ubrzanje spajanja registara, [libm](https://crates.io/crates/libm) za matematičke operacije bez standardne biblioteke i [ihash](https://crates.io/crates/ihash) za zadani hash bajtova.

## Procena performansi

Rezultati merenja benchmark testova izvršenih u release izdanju na Apple Silicon su sledeći.

Propusnost spajanja (vektorska i skalarska referentna implementacija):

- `p=10` (1024 bajtni registri): vektorska `91.5 ns` (`11.19 GB/s`), skalarska `941.9 ns`, ubrzanje `10.30x`
- `p=12` (4096 bajtnih registara): vektorska `370.9 ns` (`11.04 GB/s`), skalarska `4150.9 ns`, ubrzanje `11.19x`
- `p=14` (16384 bajtnih registara): vektorska `1488.4 ns` (`11.01 GB/s`), skalarska `26190.1 ns`, ubrzanje `17.60x`

Propusnost pojedinačnog i batch ubacivanja razvijenog u 4 puta (1 000 000 nasumičnih 64-bitnih hash vrednosti):

- `p=10`: pojedinačno `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: pojedinačno `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: pojedinačno `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Procena preciznosti (kardinalnost `100000`, 256 nezavisnih eksperimenata):

- `p=10` (memorija 1024 B): prosečno odstupanje `-0.034%`, izmerena relativna standardna greška `2.304%`, teorijska vrednost `2.444%`, teorijska vrednost HyperLogLog sa istom memorijom `3.250%`
- `p=12` (memorija 4096 B): prosečno odstupanje `-0.162%`, izmerena relativna standardna greška `1.200%`, teorijska vrednost `1.222%`, teorijska vrednost HyperLogLog sa istom memorijom `1.625%`

## Karakteristike

- Opseg parametra preciznosti ograničen je na `4..=20`; pri prekoračenju opsega ili nepodudarnosti preciznosti eksplicitno se vraća greška
- Jednobajt registri kodiraju se kao `(k << 2) | h`; `0` označava prazan slot; gornjih 6 bitova beleži osnovni rang, a donja 2 bita sekundarne istorijske bitove
- Ubacivanje i spajanje dele isti skup pravila prelaza registara, zadovoljavajući komutativnost, asocijativnost i idempotentnost
- Jezgro spajanja implementirano je vektorskim nalogima bez grananja, bajt-po-bajt ekvivalentno sa skalarom referentnom implementacijom
- Ugrađen serijski format sa magijskim brojem, verzijom, rezervisanim poljima i proverom ispravnosti registara, sa podrškom za zero-copy pozajmljeni prikaz za direktnu procenu
- Potpuno sigurna Rust implementacija, nula `unsafe`

## Primer korišćenja

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Upisivanje skupova ključeva sa presekom u dva nezavisna skica.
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

  // Korišćenje vektorskog spajanja registara.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serijalizacija i provera i čitanje putem zero-copy pozajmljenog prikaza.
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

## Opis interfejsa

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstante za granice preciznosti i dužinu zaglavlja serijalizacije
- `UltraLogLog`: mutabilna skica za procenu kardinalnosti, pruža `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: zero-copy samo-za-čitanje prikaz zasnovan na serijalizovanim bajtovima, pruža `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: in-place funkcija za spajanje bajtova registara na osnovu vektorskih naloga
- `merge_bytes_scalar`, `merge_reg_scalar`: skalarne referentne funkcije spajanja za proveru ekvivalentnosti i uporedno testiranje
- `Error`: enum grešaka vraćen pri neuspehu provere parametara, spajanja i deserijalizacije; implementira `Display` i `core::error::Error`
