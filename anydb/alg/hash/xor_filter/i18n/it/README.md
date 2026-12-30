# xor_filter

Filtro Binary Fuse statico, usato per il livello di filtraggio delle partizioni SST dell'LSM.

In scrittura, le chiavi vengono hashate in `u64` per costruire la tabella; in lettura si risponde solo "sicuramente assente" o "possibilmente presente", senza falsi negativi. Con fingerprint da 8 bit e 1 milione di chiavi si hanno circa 9 bits/key, un tasso di falsi positivi di circa lo 0,4% e 3 accessi in memoria per query.

Non dipende da `std`, usa solo `alloc`. Il filtro non è autodescrittivo: descrittore, numero di chiavi e array di fingerprint sono tutto il contenuto; magic number, header, endianness e checksum sono a carico dello slot di pagina SST esterno. Il lato lettura può prendere in prestito direttamente i fingerprint dal blocco in cache, senza decodificare l'intero filtro.

## Prestazioni

1 milione di chiavi, 100.000 query, Apple M2 Max, build release. La tabella delle prestazioni usa il throughput, in milioni di operazioni al secondo: più è alto, meglio è; per la tabella della memoria vale ancora il contrario: più è bassa, meglio è. Il percorso pre-hash riceve un `u64` già calcolato dal livello superiore; il percorso ihash key parte dalle chiavi originali per calcolare l'hash.

<!-- BENCH:BEGIN -->

![Confronto delle prestazioni](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementazione | Build M keys/s | Hit M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (pre-hashing) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (vista nella cache) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementazione | bits/key | Tasso di falsi positivi | Memoria |
| --- | ---: | ---: | ---: |
| xor_filter (pre-hashing) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Confronto dell'accelerazione vettoriale multipiattaforma

Benchmark eseguiti su Apple M2 Max con `cargo +nightly bench -p xor_filter --bench simd` (262144 chiavi, 100.000 query; tutti i percorsi vettoriali e scalari producono risultati identici):

- `FastLocalBloom` hit: scalare 197.35 M query/s, vettoriale 368.69 M query/s, batch 405.07 M query/s
- `FastLocalBloom` miss: scalare 72.76 M query/s, vettoriale 379.43 M query/s, batch 429.46 M query/s
- `Ribbon` 7 bit, hit: scalare 22.09 M query/s, vettoriale 93.79 M query/s, batch 110.89 M query/s
- `Ribbon` 7 bit, miss: scalare 22.57 M query/s, vettoriale 93.92 M query/s, batch 112.53 M query/s
- `Ribbon` 8 bit, hit: scalare 26.56 M query/s, vettoriale 175.78 M query/s, batch 247.82 M query/s
- `Ribbon` 8 bit, miss: scalare 26.70 M query/s, vettoriale 175.50 M query/s, batch 253.93 M query/s
- `Bf8` probing in batch: hit 1046.87 M query/s, miss 982.24 M query/s

“Pre-hash” indica che l'input è già un `u64` di `ihash::hash64`; il filtro esegue solo una rotazione di bit in base al seed e non calcola più l'hash completo. Nel confronto con `xorf` e `xorfilter-rs`, guarda questa riga: tutti e tre misurano solo il filtro stesso. “ihash key” include il costo di hashing per ogni chiave e rappresenta il tempo end-to-end dall'ingresso dei byte della chiave originale nel filtro.

Il percorso di query esegue per ogni chiave esattamente 3 letture di fingerprint, 3 XOR e un confronto, senza diramazioni. La query batch a 4 vie interlaccia le 12 letture; quando le partizioni piccole sono in L1 è circa il 10% più veloce della query una per una.

In fase di costruzione l'array di fingerprint viene inizializzato a zero; gli slot non assegnati restano 0, evitando un riempimento dell'intero array. In caso di fallimento della costruzione si ritenta al massimo 1000 volte; ogni volta vengono reimpostati solo l'array dei conteggi, i marcatori di occupazione degli slot e l'array di fingerprint, senza riallocare.

Durante la costruzione delle partizioni, con 4K chiavi si hanno circa 11 bits/key, con 32K chiavi circa 9,75 bits/key, con 64K chiavi circa 9,5 bits/key e con 1M chiavi circa 9,0 bits/key; il throughput delle query da 4K a 64K resta sostanzialmente invariato. Con archiviazione contigua si possono usare 64K chiavi; con archiviazione a slot da 4 KiB si usano 32K chiavi, una finestra di probing di 3 KiB copre al massimo 2 slot, mentre 64K ne copre sempre 2.

I termini di confronto sono [xorf 0.13](https://crates.io/crates/xorf) e [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 e `xorfilter-rs` usano lo stesso nome di libreria; `fusefilter` 0.1.0 non è compilabile con l'attuale nightly; entrambi non sono stati inclusi nei benchmark automatici.

`./bench.sh` esegue Criterion, legge `target/criterion`, genera gli SVG e sostituisce la tabella e le immagini sopra. In caso di upload fallito conserva il file locale `i18n/zh/bench.svg`.

## Uso

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

La stessa chiave deve usare la stessa funzione di hash in scrittura e in query. L'interfaccia delle chiavi usa sempre `ihash::hash64`. Se il livello superiore ha già calcolato questo hash, si usa l'interfaccia pre-hash per riutilizzarlo, evitando un secondo hashing.

## Interfaccia

### Costruzione

- `Bf8::from_keys(&keys)`: accetta chiavi originali, esegue internamente l'hash con `ihash::hash64`, ordina e rimuove i duplicati.
- `Bf8::try_from_hashes(&hash_li)`: accetta hash in qualsiasi ordine, li ordina e rimuove i duplicati; adatto quando il livello superiore ha già calcolato gli hash.
- `Bf8::from_sorted_hashes(&hashes)`: richiede un ordine strettamente crescente, evitando ordinamento e copia; adatto a hash già ordinati nella fase di costruzione SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: ricostruisce un filtro owned dal descrittore e dai fingerprint di proprietà del chiamante. Il chiamante deve prima verificare il crc32 esterno e la lunghezza.
- `Scratch::with_capacity(key_n)` prealloca uno scratch riutilizzabile. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` riutilizzano lo stesso scratch, evitando di riallocare l'array di peeling per ogni partizione. Lo scratch non viene serializzato; i soli array di costruzione occupano circa 26 B/key, circa 34 B/key includendo il buffer degli hash.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (oppure `with_key_count_and_bits`): costruttore di filtri di Bloom a blocchi allineati a 64 byte, pensato per la costruzione streaming in un unico passaggio; `push_hash` imposta direttamente i bit senza memorizzare in cache l'intero array di hash, `finish()` restituisce `None` a input vuoto, e `byte_len_for_keys` permette di stimare in anticipo il numero di byte da allocare.

### Query

- `contains(hash)`: esegue la ricerca su un `u64` già sottoposto a hash, senza ricalcolare l'hash.
- `contains_key(key)`: interroga la chiave originale, eseguendo internamente l'hash con `ihash::hash64`.
- `contains_keys(keys, out)`: query batch su chiavi originali; ogni chiave viene hashata una sola volta, con interleaving a 4 vie.
- `contains_batch(hashes, out)`: query batch su valori pre-hash; i risultati vengono scritti in `out`.
- `contains_batch_vec(hashes)`: query batch su valori pre-hash, restituisce un `Vec<bool>` appena allocato.

Le interfacce batch elaborano solo il prefisso comune di `keys` e `out`; le voci oltre il prefisso comune mantengono il valore originale.

### Prestito e ricostruzione

- `as_ref()`: prestito zero-copy del filtro.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: ricostruisce una vista dal descrittore e dalla slice di fingerprint nel blocco in cache, verificando solo layout e lunghezza.
- `Filter::from_parts` riceve un `Vec`, `Ref::from_parts` riceve una slice; il primo possiede i fingerprint, il secondo li prende in prestito.
- `desc()` restituisce `Desc`, `fingerprint_li()` restituisce l'array di fingerprint originale.

`Bf8`, `Bf16`, `Bf32` e `Bf64` sono alias per quattro ampiezze di fingerprint. Il valore predefinito è `Bf8`; quando serve un tasso di falsi positivi più basso si usa `Bf16`, con circa 18 bits/key e un tasso di falsi positivi di circa 0,0015%.

### Sondaggio a slot

L'array di fingerprint dell'SST può risiedere in slot grezzi da 4 KiB non contigui. In questo caso non si costruisce un `Ref`; si esegue il probe direttamente con `Desc`:

- `Desc::probe::<T>(hash)` restituisce `Probe { fingerprint, index_li }`; i tre indici cadono in tre segmenti contigui, con finestra `3 * seg_len`.
- Lo strato di archiviazione usa `index * size_of::<T>()` per calcolare l'offset in byte, poi divide per `slot_bytes` per ottenere il numero di slot e l'offset nello slot; carica solo gli slot che coprono la finestra (32K di solito da 1 a 2, 64K al massimo 3), verifica il crc dello slot e legge i tre fingerprint eseguendone lo XOR.
- `Desc::fingerprint_len()` restituisce il numero totale di fingerprint, usato per verificare l'intervallo coperto dagli slot.

Con Bf8, una partizione da 32K chiavi ha `seg_len` pari a 1024, finestra di 3 KiB e attraversa al massimo 2 slot da 4 KiB; una partizione da 64K chiavi ha una finestra di 6 KiB e attraversa sempre 2 slot (con Bf16 la finestra è di 12 KiB e attraversa 3 slot).

### Metainformazioni

- `len()`: numero di hash inseriti.
- `is_empty()`: indica se il filtro è vuoto.
- `bits_per_key()`: numero di bit di fingerprint per chiave.
- `bytes()`: numero di byte dell'array di fingerprint, esclusi header esterno e checksum.

## Formato esposto

Il filtro non scrive header né magic number. Lo slot di pagina SST esterno si occupa di kind, numero di partizione, lunghezza e crc32, quindi lo stesso set di fingerprint può essere inserito in una pagina SST, nella cache o in mmap, senza una seconda decodifica.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: numero di hash inseriti
- Array di fingerprint: `seg_count_len + 2 * seg_len` elementi, con ampiezza di 8, 16, 32 o 64 bit
- Endianness e integrità: stabilite dallo strato esterno; scrittura e lettura devono essere coerenti

La lunghezza dell'array di fingerprint è determinata univocamente dal descrittore. `seg_len` è una potenza di 2 non inferiore a 4, fino a un massimo di 1048576; `seg_count_len` è un multiplo intero di `seg_len`.

Un filtro vuoto ha `n` pari a 0 e un array di fingerprint vuoto; può comunque essere interrogato.

## Fallimenti di costruzione e corruzione

La costruzione di Binary Fuse può fallire con input estremi, restituendo `Error::BuildFailed`, senza panic. Se la costruzione di una partizione fallisce, si divide la partizione a metà e la si ricostruisce; se fallisce ancora, per quella partizione non viene creato alcun filtro e il percorso di lettura interroga direttamente la pagina dati. Non si ripiega su Bloom.

La corruzione del contenuto dei fingerprint non può essere rilevata tramite la validazione del layout. Il lato lettura deve prima verificare il crc32 esterno, poi chiamare `Ref::from_parts`; saltare la verifica può far sì che una chiave esistente venga considerata assente. Un layout incoerente restituisce `Error::InvalidLayout` o `Error::LengthMismatch`.

L'implementazione dipende da [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) e [ihash](https://crates.io/crates/ihash), tutti compatibili con `no_std`. Abilitando la feature `std`, `FastLocalBloom`, `FastBloom` e `Ribbon` attivano automaticamente l'accelerazione vettoriale multipiattaforma tramite `fearless_simd`; in caso contrario, si ricade su un'implementazione scalare.
