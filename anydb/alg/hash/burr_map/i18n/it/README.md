# burr_map

Implementazione di Bumped Ribbon Retrieval (BuRR) per mappature chiave-valore statiche di sola lettura, con archiviazione di valori di ampiezza arbitraria (da 1 a 64 bit), spazio vicino al limite inferiore dell'informazione, viste zero-copy senza requisiti di allineamento e query di prodotto punto vettoriale GF(2) a strisce basate su `fearless_simd`.

${ ./bench.md }

## Caratteristiche

- Implementazione in `no_std` + `alloc` puro, senza codice `unsafe`
- Sistema lineare a strisce multistrato con soglia di overflow per bucket (bump threshold); gli elementi di coda finiscono in un'area di fallback ordinata ed esatta, garantendo il corretto insediamento dell'insieme di chiavi uniche
- I valori in scrittura vengono automaticamente troncati tramite maschera di ampiezza bit; la ricerca di chiavi assenti restituisce un valore arbitrario della stessa ampiezza
- Formato di serializzazione rigorosamente versionato; la decodifica verifica integralmente il magic number, la versione, l'ampiezza bit, il layout, i bit di padding e la ridondanza finale, supportando il prestito zero-copy di slice di byte con allineamento arbitrario
- Per le ampiezze bit comunemente allineate (8, 16, 32, 64 bit) offre prodotto punto SIMD senza branch e query batch a quattro vie intercalate; in ambiente `no_std` si degrada a un livello vettoriale di riferimento a tempo di compilazione

## Demo d'uso

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Costruisce una mappatura statica di sola lettura con ampiezza valore di 8 bit
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Dopo la serializzazione, esegue query direttamente tramite vista zero-copy
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Descrizione delle interfacce

### BurrMap

- `from_pairs`: costruisce la mappatura da coppie pre-ihashate `(hash, val)`, rifiutando hash duplicati e ampiezze bit fuori intervallo
- `from_key_vals`: costruisce la mappatura applicando `ihash::hash64` alle chiavi di byte
- `get_hash` / `get_key`: query su una singola chiave
- `get_batch`: query batch su hash; scrive il prefisso comune tra gli slice di input e output
- `len` / `is_empty` / `bits`: restituiscono il numero di chiavi, se è vuota e l'ampiezza bit dei valori
- `bytes` / `overhead_ratio`: restituiscono il numero totale di byte serializzati e la quota di spazio extra rispetto al limite ideale
- `to_bytes` / `from_bytes`: codifica e decodifica in formato binario con verifica rigorosa
- `as_ref`: restituisce una vista zero-copy `BurrMapRef` tramite prestito

### BurrMapRef

- `from_bytes`: convalida e presta uno slice di byte senza allocazioni heap; non richiede allineamento
- `get_hash` / `get_key` / `get_batch`: interfacce di query coerenti con `BurrMap`
- `len` / `is_empty` / `bits`: restituiscono il numero di chiavi, se è vuota e l'ampiezza bit dei valori

### Error

- `DuplicateKey`: l'input contiene hash di chiavi duplicati
- `InvalidBits`: l'ampiezza bit del valore non rientra nell'intervallo `1..=64`
- `InvalidFormat`: magic number, versione, flag riservati, bit di padding o byte finali non validi
- `Truncated`: il buffer di input termina prematuramente
- `InvalidLayout`: i vincoli di intestazione, parametri di livello o area di fallback sono violati

## Dipendenze correlate

- [ihash](https://crates.io/crates/ihash): hash non crittografico deterministico ad alta velocità a 64 bit
- [fearless_simd](https://crates.io/crates/fearless_simd): astrazione SIMD cross-platform senza `unsafe`
