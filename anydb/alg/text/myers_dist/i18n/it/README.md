# myers_dist

Libreria per la distanza di editing bit-parallel di Myers e la distanza di Levenshtein pesata a striscia di Ukkonen, compatibile con `no_std`, con rimozione integrata di prefissi e suffissi condivisi basata su [fearless_simd](https://crates.io/crates/fearless_simd).

Negli scenari a costo unitario viene utilizzato il percorso bit-parallel di Myers; per pesi personalizzati non negativi e troncamento tramite soglia, viene impiegata la programmazione dinamica asimmetrica a striscia di Ukkonen. La semantica è coerente con `levenshtein` e `levenshtein_less_equal` di PostgreSQL.

## Valutazione delle prestazioni

L'ambiente di test è un Apple M2 Max, con misurazioni effettuate tramite il file di configurazione `bench` (ottimizzato quando è abilitato il linking completo). I fingerprint di verifica di tutti i percorsi risultano coerenti.

- Lunghezza ASCII 16: Myers 63.12 ns, programmazione dinamica scalare 250.68 ns (accelerazione 3.97x)
- Lunghezza ASCII 64: Myers 277.41 ns, programmazione dinamica scalare 3581.13 ns (accelerazione 12.91x)
- Lunghezza ASCII 128: Myers 857.79 ns, programmazione dinamica scalare 18604.90 ns (accelerazione 21.69x)
- Lunghezza ASCII 255: Myers 2176.60 ns, programmazione dinamica scalare 69448.55 ns (accelerazione 31.91x)
- Lunghezza Unicode 16: slice di caratteri 80.02 ns, stringa 122.71 ns, programmazione dinamica scalare 337.07 ns (accelerazione 4.21x)
- Lunghezza Unicode 64: slice di caratteri 369.12 ns, stringa 650.58 ns, programmazione dinamica scalare 4393.22 ns (accelerazione 11.90x)
- Lunghezza Unicode 128: slice di caratteri 1620.96 ns, stringa 1163.87 ns, programmazione dinamica scalare 18795.30 ns (accelerazione 11.60x)
- Lunghezza Unicode 255: slice di caratteri 3309.11 ns, stringa 4949.59 ns, programmazione dinamica scalare 72872.69 ns (accelerazione 22.02x)
- Prefisso condiviso di 256 byte (disaccordo in posizione 240): percorso vettoriale 6.69 ns, percorso scalare 95.93 ns (accelerazione 14.33x)

## Funzionalità

- Prefissi e suffissi condivisi vengono rimossi tramite SIMD; le stringhe UTF-8 vengono allineate ai confini dei caratteri, riducendo la lunghezza del calcolo principale
- Per i costi unitari viene utilizzato l'algoritmo bit-parallel di Myers: input brevi seguono il percorso a parola singola, input di medie dimensioni blocchi multipli sullo stack, input molto lunghi ricorrono all'allocazione sull'heap quando `alloc` è abilitato
- Supporta pesi arbitrari non negativi per inserimento, cancellazione e sostituzione, nonché il troncamento tramite soglia. La larghezza di banda è limitata in base all'effettivo scostamento dalla diagonale, gestendo correttamente costi nulli e pesi asimmetrici
- Implementazione Rust puramente sicura, zero `unsafe`. Anche con `alloc` disabilitato, può operare senza allocazioni entro i limiti della capacità dello stack

## Esempio d'uso

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Distanza di editing a livello di byte con costo unitario (Myers bit-parallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Lunghezza del prefisso e del suffisso condivisi tramite SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Distanza di editing Unicode per stringhe UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Distanza di Levenshtein pesata, coerente con la semantica di PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // I pesi negativi non sono ammessi.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Descrizione delle interfacce

- `Cost`: struttura per i pesi non negativi delle operazioni, contenente i campi `ins`, `del` e `sub`, oltre a `UNIT`, `new`, `try_new` e `is_unit`
- `Error`: enum per gli errori, che include `NegativeCost`, `InputTooLong` e `Overflow`. Implementa `Display` e `core::error::Error`
- `edit_bytes`: calcola la distanza di editing a livello di byte con costo unitario (richiede l'abilitazione della feature `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: calcolano la distanza di editing a costo unitario e possono restituire un errore; supportano chiamate `no_std` senza allocazioni
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: calcolano la distanza di editing pesata esatta con pesi non negativi arbitrari
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: calcolano la distanza di editing pesata con troncamento tramite soglia, restituendo `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: calcolano, tramite istruzioni vettoriali, la lunghezza del prefisso e del suffisso di byte condivisi più lunghi
