# ultra_loglog

O bibliotecă de estimare a cardinalității UltraLogLog, compatibilă cu `no_std` și `alloc`, care implementează codificarea registrelor cu 8 biți și estimatorul FGRA în formă închisă, propuse de Otmar Ertl la VLDB 2024.

Utilizează [fearless_simd](https://crates.io/crates/fearless_simd) pentru accelerația vectorizată a fuziunii registrelor, [libm](https://crates.io/crates/libm) pentru calcule matematice fără bibliotecă standard și [ihash](https://crates.io/crates/ihash) pentru hash implicit pe octeți.

## Evaluare performanță

Rezultatele măsurate ale testelor de referință, rulate pe un build de eliberare pentru Apple Silicon, sunt prezentate mai jos.

Throughput la fuziune (comparație între implementarea vectorizată și cea scalară de referință):

- `p=10` (registre de 1024 octeți): vectorizat `91.5 ns` (`11.19 GB/s`), scalar `941.9 ns`, accelerare `10.30x`
- `p=12` (registre de 4096 octeți): vectorizat `370.9 ns` (`11.04 GB/s`), scalar `4150.9 ns`, accelerare `11.19x`
- `p=14` (registru de 16384 octeți): vectorizat `1488.4 ns` (`11.01 GB/s`), scalar `26190.1 ns`, accelerare `17.60x`

Debit pentru inserare unică și în batch cu desfășurare pe patru căi (1 000 000 de hash-uri aleatorii de 64 de biți):

- `p=10`: unică `1.75 ns/op` (`570.5 M/s`), în batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: unică `2.32 ns/op` (`431.2 M/s`), în batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: unică `3.79 ns/op` (`263.6 M/s`), în batch `3.44 ns/op` (`290.7 M/s`)

Evaluarea preciziei (cardinalitate `100000`, 256 de seturi de teste independente):

- `p=10` (memorie 1024 octeți): deviație medie `-0.034%`, eroare standard relativă măsurată `2.304%`, valoare teoretică `2.444%`, valoare teoretică HyperLogLog cu aceeași memorie `3.250%`
- `p=12` (memorie 4096 octeți): deviație medie `-0.162%`, eroare standard relativă măsurată `1.200%`, valoare teoretică `1.222%`, valoare teoretică HyperLogLog cu aceeași memorie `1.625%`

## Funcționalități

- Parametrul de precizie este restricționat la intervalul `4..=20`; la depășirea intervalului sau la neconcordanță de precizie se returnează explicit o eroare
- Registru de octet unic codificat ca `(k << 2) | h`, unde `0` indică un slot gol, cei 6 biți superioari înregistrează rangul principal, iar cei 2 biți inferiori înregistrează biții istorici secundari
- Inserarea și fuziunea împart aceeași serie de reguli de tranziție ale registrului, satisfăcând comutativitatea, asociativitatea și idempotența
- Nucleul de fuziune este implementat cu instrucțiuni vectoriale fără ramificații, echivalent la scară de octet cu implementarea scalară de referință
- Format de serializare integrat cu magic number, versiune, câmpuri rezervate și validitate a registrului, cu suport pentru vizualizare prin referință fără copiere pentru estimare directă
- Implementare Rust complet sigură, zero `unsafe`

## Demonstrație de utilizare

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Scrierea unui set de chei cu intersecție în două schițe independente.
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

  // Fuziune de registre vectorizate.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializare și validare/lectare printr-o vizualizare prin referință fără copiere.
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

## Descrierea interfeței

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: constante pentru limitele de precizie și lungimea antetului de serializare
- `UltraLogLog`: schiță de estimare a cardinalității variabile, oferind `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: vizualizare doar-lectură pe octeți serializați, fără copiere, oferind `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funcție de fuziune in-place a octeților de registru bazată pe instrucțiuni vectoriale
- `merge_bytes_scalar`, `merge_reg_scalar`: funcții scalare de fuziune de referință, utilizate pentru validarea echivalenței și evaluarea comparativă
- `Error`: enum de erori returnat la eșecul validării parametrilor, fuziunii sau deserializării, implementând `Display` și `core::error::Error`
