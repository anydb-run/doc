# ultra_loglog

Biblioteca d'estimació de cardinalitat UltraLogLog compatible amb `no_std` i `alloc`, que implementa l'encodificació de registres de 8 bits i l'estimador FGRA tancat proposats per Otmar Ertl a VLDB 2024.

Utilitza [fearless_simd](https://crates.io/crates/fearless_simd) per a l'acceleració vectoritzada de la fusió de registres, [libm](https://crates.io/crates/libm) per a càlculs matemàtics sense biblioteca estàndard i [ihash](https://crates.io/crates/ihash) per a la funció de hash de bytes per defecte.

## Avaluació de rendiment

Aquests són els resultats reals de les proves de referència executades en una compilació d'alliberament per a Apple Silicon.

Amplada de banda de fusió (comparació entre la implementació vectoritzada i la de referència escalar):

- `p=10` (registre de 1024 bytes): vectoritzat `91.5 ns` (`11.19 GB/s`), escalar `941.9 ns`, acceleració `10.30x`
- `p=12` (registre de 4096 bytes): vectoritzat `370.9 ns` (`11.04 GB/s`), esc
- `p=14` (registre de 16384 bytes): vectoritzat `1488.4 ns` (`11.01 GB/s`), escalar `26190.1 ns`, acceleració `17.60x`

Amplitud de banda d'inserció en passada única i per lot amb desenrotllament de quatre vies (1 miló de hash aleatoris de 64 bits):

- `p=10`: passada única `1.75 ns/op` (`570.5 M/s`), per lot `1.59 ns/op` (`630.5 M/s`)
- `p=12`: passada única `2.32 ns/op` (`431.2 M/s`), per lot `2.16 ns/op` (`463.4 M/s`)
- `p=14`: passada única `3.79 ns/op` (`263.6 M/s`), per lot `3.44 ns/op` (`290.7 M/s`)

Avaluació de precisió (base `100000`, 256 conjunts de proves independents):

- `p=10` (memòria 1024 bytes): desviació mitjana `-0.034%`, error estàndard relatiu mesurat `2.304%`, valor teòric `2.444%`, valor teòric de HyperLogLog amb la mateixa memòria `3.250%`
- `p=12` (memòria 4096 bytes): desviació mitjana `-0.162%`, error estàndard relatiu mesurat `1.200%`, valor teòric `1.222%`, valor teòric de HyperLogLog amb la mateixa memòria `1.625%`

## Característiques

- El rang del paràmetre de precisió està limitat a `4..=20`; quan se supera el rang o hi ha una discrepància de precisió, es retorna un error explícit
- Els registres d'un byte s'codifiquen com `(k << 2) | h`, on `0` indica una esquinça buida, els 6 bits alts registren el rang principal i els 2 bits baixos registren els bits històrics secundaris
- La inserció i la fusió comparteixen el mateix conjunt de regles de transició de registres, satisfent la llei conmutativa, associativa i idempotent
- El nucli de fusió s'implementa amb instruccions vectoritzades sense branques, equivalent byte a byte a la implementació de referència escalar
- Format de serialització integrat amb màgia, versió, camps reservats i validació de legitimitat dels registres; admet una vista de prestament sense còpia per a estimacions directes
- Implementació en Rust totalment segura, sense `unsafe`

## Démonstració d'ús

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Escriu un conjunt de claus amb intersecció a dos esbossos independents.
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

  // Fusiona mitjançant registres vectoritzats.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialitza i valida i llegeix mitjançant una vista de prestament sense còpia.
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

## Descripció de la interfície

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: constants de límits de precisió i longitud de la capçalera de serialització
- `UltraLogLog`: esbossa d'estimació de cardinalitat variable, que ofereix `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: vista només lectura sense còpia basada en bytes serialitzats, que ofereix `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funció de fusió de bytes de registres in situ basada en instruccions vectoritzades
- `merge_bytes_scalar`, `merge_reg_scalar`: funcions de fusió de referència escalar, utilitzades per a la validació d'equivalència i la avaluació comparativa
- `Error`: enumeració d'errors retornada en cas de fallada en la validació de paràmetres, la fusió o la deserialització; implementa `Display` i `core::error::Error`
