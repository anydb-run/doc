# ultra_loglog

Librera di stima della cardinalità UltraLogLog con supporto a `no_std` e `alloc`, che implementa la codifica a registri a 8 bit e l'astimatore FGRA in forma chiusa proposti da Otmar Ertl a VLDB 2024.

Utilizza [fearless_simd](https://crates.io/crates/fearless_simd) per l'accelerazione vettorizzata della fusione dei registri, [libm](https://crates.io/crates/libm) per i calcoli matematici senza libreria standard e [ihash](https://crates.io/crates/ihash) per l'hashing dei byte predefinito.

## Benchmark delle prestazioni

Di seguito i risultati misurati dell'esecuzione dei benchmark su una build di rilascio per Apple Silicon.

Throughput di fusione (confronto tra implementazione vettorizzata e implementazione di riferimento scalare):

- `p=10` (registri da 1024 byte): vettorizzato `91.5 ns` (`11.19 GB/s`), scalare `941.9 ns`, accelerazione `10.30x`
- `p=12` (registri da 4096 byte): vettorizzato `370.9 ns` (`11.04 GB/s`), scalare `4150.9 ns`, accelerazione `11.19x`
- `p=14` (registri da 16384 byte): vettorizzato `1488.4 ns` (`11.01 GB/s`), scalare `26190.1 ns`, accelerazione `17.60x`

Throughput di inserimento singolo e batch a quattro vie (1.000.000 hash casuali a 64 bit):

- `p=10`: singolo `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: singolo `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: singolo `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Valutazione della precisione (cardinalità `100000`, 256 esperimenti indipendenti):

- `p=10` (memoria 1024 byte): scarto medio `-0.034%`, errore relativo standard misurato `2.304%`, valore teorico `2.444%`, valore teorico HyperLogLog a parità di memoria `3.250%`
- `p=12` (memoria 4096 byte): scarto medio `-0.162%`, errore relativo standard misurato `1.200%`, valore teorico `1.222%`, valore teorico HyperLogLog a parità di memoria `1.625%`

## Funzionalità

- Il parametro di precisione è vincolato all'intervallo `4..=20`; in caso di valore fuori intervallo o di precisione non corrispondente, viene restituito un errore esplicito
- Il registro a byte singolo è codificato come `(k << 2) | h`, dove `0` indica uno slot vuoto, i 6 bit più significativi memorizzano il rango principale e i 2 bit meno significativi memorizzano i bit di storico secondario
- Inserimento e fusione condividono le stesse regole di transizione dei registri, che soddisfano le proprietà commutativa, associativa e idempotente
- Il nucleo di fusione è implementato con istruzioni vettoriali senza ramificazione e risulta byte-equivalente all'implementazione di riferimento scalare
- Formato di serializzazione integrato con magico, versione, campi riservati e validazione della legalità dei registri; supporta la stima diretta tramite viste in prestito senza copia
- Implementazione in Rust completamente sicura, senza `unsafe`

## Demo d'uso

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Scrive insiemi di chiavi con intersezione in due schizzi indipendenti.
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

  // Utilizza la fusione vettorizzata dei registri.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializza e verifica/legge tramite una vista in prestito senza copia.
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

## Descrizione dell'interfaccia

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: costanti per i limiti di precisione e la lunghezza dell'intestazione di serializzazione
- `UltraLogLog`: schizzo di stima della cardinalità mutabile, che offre `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: vista in sola lettura senza copia basata sui byte serializzati, che offre `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funzione di fusione in-place dei byte dei registri basata su istruzioni vettoriali
- `merge_bytes_scalar`, `merge_reg_scalar`: funzioni di fusione scalari di riferimento, utilizzate per la verifica di equivalenza e per i benchmark comparativi
- `Error`: enum di errore restituita in caso di fallimento di validazione dei parametri, fusione o deserializzazione; implementa `Display` e `core::error::Error`
