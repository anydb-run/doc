# ihash

Libreria di hash non crittografica multipiattaforma basata sulle funzioni di round AES, con supporto per output esteso e cifrari di flusso indirizzabili.

Nei test condotti su 6 host `x86_64` e `aarch64`, il throughput delle slice a lunghezza intera si colloca al primo posto tra i 16 algoritmi sottoposti a benchmark, `HashMap` si posiziona al primo posto tra gli algoritmi che hanno superato i controlli di qualità, e i bit a 32 / 64 / 128 / 256 hanno tutti superato le 20 suite di test statistici di qualità di [smhasher3](https://crates.io/crates/smhasher3) con zero fallimenti (uso non crittografico; non vengono fornite garanzie di resistenza alle collisioni di tipo crittografico).

Gli hash generici non crittografici pongono spesso due tipi di compromessi ingegneristici:

- Le implementazioni che perseguono solo la velocità nelle tabelle hash non garantiscono risultati coerenti tra architetture.
- Le implementazioni orientate esclusivamente ai set di istruzioni hardware non possono essere compilate in WebAssembly o in ambienti privi dell'estensione AES.

`ihash` fornisce digest a prefisso coerente a 32 / 64 / 128 / 256 bit, flussi di chiavi di lunghezza arbitraria e uno stato di tabella hash a 8 byte.

L'output è identico bit per bit tra `x86_64`, `x86`, `aarch64`, il fallback T-table scalare integrato ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) e i vettori software puri CPU ([fearless_simd](https://docs.rs/fearless_simd)); supporta `#![no_std]` ed esportazioni C ABI.

${ ./bench/overview.md }

## Utilizzo

Per il codice di esempio completo, vedere [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); comando di esecuzione:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Ciao Mondo";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Hash con output estendibile (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Configurazione di compilazione

Si consiglia di abilitare le funzionalità AES hardware e SIMD di base nel file `.cargo/config.toml` nella directory radice del progetto o dell'area di lavoro:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Perché è necessario abilitarlo?

- Rust di default compila solo in base alla baseline di istruzioni comune minima; senza `+aes`, l'AES hardware deve essere dispatchato tramite una tabella di puntatori a funzione a runtime, e il compilatore non può inlinarlo nel loop di probing di `HashMap` né nei punti di chiamata con chiavi brevi `<= 128 B`.
- Dopo l'abilitazione, `0..=128 B` può essere inlinato direttamente come istruzioni AES native tra i crate; con `std` abilitato, su `x86_64` per `> 128 B` viene comunque effettuato un rilevamento a runtime con upgrade automatico a `AVX + AES`, `AVX2 + VAES` o `AVX-512F + VAES`.
- Diffusione hardware: `x86_64` da Intel Westmere (2010) e AMD Bulldozer (2011) in poi, nonché i principali processori `aarch64` per server e desktop/mobile, dispongono nativamente di AES hardware.
- Ambienti senza AES hardware: omettendo `rustflags` si usa automaticamente il fallback scalare T-table integrato; per `RISC-V` e `WebAssembly` non serve alcuna configurazione aggiuntiva; per l'accelerazione con vettori software puri su CPU è possibile abilitare la feature `cpu` e chiamare `ihash::cpu`.

## Interfaccia

### Interfaccia predefinita senza seed

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; con `std` abilitato implementa `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementa `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (con `std` seed casuale indipendente per thread, con `no_std` ripiegamento sul seed `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (forniti su `hashbrown` quando `std` è abilitato, con supporto per `new()` e `with_capacity(cap)`)

### Modulo con seed esplicito

Per passare un seed `u64` fisso, chiamare le funzioni corrispondenti in `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivato da `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (le ultime due richiedono `std`)

### Fallback puramente software e interfaccia C

- `ihash::cpu` (richiede la feature `cpu`): replica tutte le funzioni del modulo radice, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (richiede `std`, condivide `HashMapExt` / `HashSetExt` del modulo radice) e il sottomodulo `cpu::seed`, e fornisce per le funzioni libere, `Stream`, `IHasher`, `IBuildHasher` e per la costruzione di collezioni con seed gli entry point `*_with_level`, `with_level` e `from_root_with_level` che specificano un `fearless_simd::Level`.
- `ihash::c` (richiede la feature `c`): esporta simboli C ABI coerenti con l'intestazione [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` e le rispettive entry point `*_seed`); è possibile costruire una libreria statica con `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Feature flag

- `std` (abilitato di default): attiva `HashMap` / `HashSet`, il dispatch del set di istruzioni a runtime, `std::io::Read` e seed casuali per thread per le tabelle hash. Disabilitandolo si opera in ambiente `#![no_std]`.
- `cpu`：abilita l'implementazione di riserva puramente software AES + SIMD di `ihash::cpu`.
- `c`：esporta i simboli C ABI stabili di `ihash::c`.

## Output esteso e stream indirizzabili

### Coerenza del prefisso e posizionamento casuale

Gli hash tradizionali restituiscono solo interi di lunghezza fissa; quando servono più byte pseudocasuali spesso è necessario ricalcolare con salt. `ihash` estende l'output in un flusso di byte di lunghezza arbitraria:

- Prefisso identico bit per bit: `hash32`, `hash64`, `hash128` e `hash256` coincidono rispettivamente bit per bit con i primi 4, 8, 16 e 32 byte dell'output di `hash_xof` e di `Stream`; i digest a diverse larghezze dello stesso input possono essere ricavati con un singolo calcolo, senza ricalcoli.
- Posizionamento a tempo costante: `Stream::seek(pos)` calcola direttamente, in base al numero di blocco, il keystream in qualsiasi offset di byte o decifra con XOR in place, senza generare in sequenza i byte precedenti.

### Casi d'uso

- Derivazione di più insiemi di parametri da un unico digest: calcolare una volta `hash256` o leggere `hash_xof` e suddividerlo in più insiemi di indici per filtri di Bloom, tabelle di pesi o vettori di inizializzazione.
- Offuscamento a flusso con sharding e letture concorrenti: più thread, condividendo lo stesso nodo radice a 256 bit, eseguono `seek` verso i rispettivi offset ed elaborano `xor_keystream` in parallelo.
- Test di carico deterministici e generazione di corpora: generare in streaming tramite `Stream` payload pseudocasuali riproducibili dell'ordine dei GB, senza preallocazione di memoria in blocco.

`Stream` è destinato a scenari di offuscamento a flusso non crittografico ad alta velocità; quando servono garanzie di riservatezza crittografica e resistenza agli attacchi è opportuno ricorrere a suite crittografiche standard.

## Confronto per la scelta

Nella scelta, oltre alla velocità effettiva, occorre valutare la larghezza in bit dell'output, la coerenza tra piattaforme diverse e le dimensioni della struttura.

### Larghezza di output ed estensione in streaming

| Algoritmo | Larghezza bit di uscita | Output esteso  | Accesso casuale stream output |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256     | Supportato     | Supportato                    |
| gxhash    | 32 / 64 / 128           | Non supportato | Non supportato                |
| lanehash  | 64 / 128                | Non supportato | Non supportato                |
| xxh3      | 64 / 128                | Non supportato | Non supportato                |
| foldhash  | 64                      | Non supportato | Non supportato                |
| ahash     | 64                      | Non supportato | Non supportato                |
| fxhash    | 32 / 64                 | Non supportato | Non supportato                |

Le larghezze a 32 / 64 bit sono adatte a tabelle hash in memoria e a sharding con modulo; per indirizzamento di contenuti persistente, deduplica a blocchi di contenuto o cache di oggetti su scala di miliardi si raccomanda 128 / 256 bit.

`ihash` rimuove a compile time, tramite costanti generiche, i round della metà alta; le chiamate a digest brevi non hanno alcun sovraccarico di round aggiuntivi.

### Coerenza cross-platform e ambiente di esecuzione

| Algoritmo | Coerenza cross-piattaforma                    | Fallback AES senza hardware | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / Implementazione software / Scalare | Supportato                  | Supportato   |
| gxhash    | Coerente tra versioni principali hardware     | Errore di compilazione      | Supportato   |
| lanehash  | Coerenza cross-piattaforma                    | Supportato                  | Supportato   |
| xxh3      | Coerenza cross-piattaforma                    | Supportato                  | Supportato   |
| foldhash  | Non garantita                                 | Supportato                  | Supportato   |
| ahash     | Non garantita                                 | Supportato                  | Supportato   |
| fxhash    | Non garantita                                 | Supportato                  | Supportato   |

`foldhash`, `ahash` e `fxhash` sono pensati per tabelle hash in memoria in un singolo processo e non garantiscono l'uguaglianza dei digest tra architetture; la verifica di indici persistenti e lo sharding di cache tra dispositivi richiedono coerenza bit per bit tra piattaforme.

### Dimensione dello stato e overhead della tabella hash

Di seguito le dimensioni delle struct per gli hasher stream e lo stato del seed di tabella di ciascuna libreria su target a 64 bit (unità: byte; `ahash` con soft fallback ha stato stream di 32 byte, con AES hardware `x86_64` 48 byte; `xxh3` con seed/chiave personalizzati porta costruttore e stato stream rispettivamente a 216 e 576 byte):

| Algoritmo | Stato streaming | Stato seed tabella |
| -------- | -------: | ---------: |
| ihash     |               8 |                  8 |
| gxhash    |              16 |                 16 |
| lanehash  |              48 |                 24 |
| xxh3      |             384 |                  0 |
| foldhash  |              48 |                  8 |
| ahash     |              32 |                 32 |
| fxhash    |               8 |                  0 |
| std       |              72 |                 16 |

`IBuildHasher` e `IHasher` occupano entrambi solo 8 byte: nella gestione di un numero enorme di tabelle piccole l'occupazione di memoria dei metadati è minore e il percorso caldo può restare direttamente in un singolo registro generale a 64 bit.

${ ./bench/quality.md }

## Principi di progettazione

`ihash` combina la diffusione tramite funzione di round AES a singola istruzione di [gxhash](https://docs.rs/gxhash), gli strip paralleli multivia di [lanehash](https://crates.io/crates/lanehash) e il folding di stato a registro singolo di [foldhash](https://docs.rs/foldhash), garantendo che ogni blocco di 16 byte di input attraversi almeno un round di trasformazione dello stato AES.

A compile time, un master seed fisso genera tramite `SplitMix64` tutte le costanti di round e le 16 chiavi iniziali, impacchettate nella tabella di costanti di sola lettura allineata a 64 byte `TBL`; per il percorso veloce senza seed, `TBL` pre-espande `sv0 = F(fin_li[6])` e le chiavi pre-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, eliminando l'espansione del seed a ogni chiamata.

Di seguito, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` denota il round AES completo senza chiave, `FL(x) = ShiftRows(SubBytes(x))` denota l'ultimo round AES senza la miscelazione delle colonne, `+` denota l'addizione vettoriale con wrapping su due corsie a 64 bit `u64x2::wrapping_add`, e la chiave di lunghezza broadcast su quattro colonne è indicata come `lk = [len32; 4]` (per `> 2048 B` i 32 bit alti vengono ripiegati in `(len as u32) ^ ((len >> 32) as u32)`).

### Assorbimento a fasce

| Fascia di lunghezza | Vie parallele | Struttura di assorbimento e mescolamento                                                                                                                                                                                                                                                                                                                                             |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`          |             1 | `16 B` caricamento blocco intero, `8..=15 B` doppia 8B inizio/fine, `4..=7 B` doppia 4B inizio/fine, `1..=3 B` campionamento `[0, len >> 1, len - 1]`, `0 B` vettore nullo; con seed: prima espansione `sv = F([seed, seed] ^ c)`, calcola `u = F(F(b ^ sv) ^ lk)`, poi output feedforward `lo = F(u) + u`                                                                           |
| `17..=32 B`         |             2 | Due vie parallele assorbono 16B inizio/fine ottenendo `a = F(b0 ^ k0)` e `c = F(b1 ^ k1)`, la via 0 incorpora prima `lk` attraverso una round di `F` poi si fonde con la via 1: `u = F(F(a ^ lk) ^ c)`, output feedforward `lo = F(u) + u`                                                                                                                                           |
| `33..=64 B`         |             4 | Quattro vie parallele assorbono 32B inizio/fine (`[ptr, ptr+16, end-32, end-16]`) ottenendo `l_i = F(b_i ^ key_i)`, entrano nel terminatore a 4 vie asimmetrico                                                                                                                                                                                                                      |
| `65..=128 B`        |             4 | Prima round: quattro vie assorbono i primi 64B `head[0..4]`; seconda round: la via `i` usa slot simmetrico `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) come input per una round di assorbimento `F`, zero round AES aggiuntive eliminano coppie di differenze sparse e sovrapposte di byte                                                                                       |
| `129..=512 B`       |             4 | `129..=192 B` percorso veloce a 3 strisce; le restanti assorbiti a strisce di 64B alternando ordine crescente e swap semi-larghezza `i ^ 2`, tail segment su `end - 128` e `end - 64` poi fuso                                                                                                                                                                                       |
| `513..=2048 B`      |             8 | Passo di 128B, assorbimento semi-gruppo alternato di 64B, tail segment su `end - 128` swap 32B `i ^ 2`, fuso su 4 vie con `p_i = F(A_i) ^ A_{i+4}` (`A_i` è lo stato post-assorbimento di ogni via)                                                                                                                                                                                  |
| `> 2048 B`          |            16 | Assorbimento a strisce di 256B alternando swap cross-gruppo (`lo`/`hi` scambiati semi-gruppo) e ordine crescente, sempre in ordine di indirizzo crescente; `x86` / `x86_64` su `> 32 KiB` prefetch cache L1 con anticipo 768..1152 B; tail segment `end - 256` swap gruppo assorbito poi folding a due livelli (`m_i = F(A_i) ^ A_{i+8}`, poi `p_i = F(m_i) ^ m_{i+4}`) fino a 4 vie |

### Finalizzazione asimmetrica e derivazione della metà alta

Gli stati a 4 corsie `[l0, l1, l2, l3]` entrano nel finalizzatore asimmetrico per eliminare i cancellatori lineari a colonne isomorfe e i differenziali di troncamento:

1. La corsia 0 esegue l'ultimo round senza miscelazione delle colonne e fa XOR con la corsia 2: `q0 = FL(l0 ^ lk) ^ l2` (su `aarch64` una singola istruzione `aese` evita `aesmc`, su `x86` una singola `aesenclast`).
2. La corsia 1, dopo un round `F`, esegue l'addizione vettoriale a 64 bit con la corsia 3 e poi intreccia per byte le metà alta e bassa: `q1 = zip_u8(F(l1) + l3)`, disgregando l'allineamento a colonne e le cancellazioni per XOR.
3. Fusione dei due rami con feed-forward aritmetico alla Davies-Meyer per produrre i 128 bit bassi: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

La metà alta a 256 bit `hi` è attivata su richiesta tramite la costante generica a compile time `const HI: bool` (con rimozione a costo zero a compile time per `hash32` / `hash64` / `hash128`) ed è derivata da `lo`, dallo stato miscelato `mix` (per la finalizzazione a 4 corsie si usa `q1`, per `0..=16 B` si usa `sv`, per `17..=32 B` si usa l'output `c` della corsia 1), dalla chiave di lunghezza `lk` e dalle costanti finali attraverso 3 round AES in cascata: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Output esteso e cifrario di flusso

`hash_xof` e `Stream` usano i 32 byte dell'output di `hash256` come nodo radice `root`:

- Per gli offset `0..32` si copia direttamente o si fa XOR con la slice corrispondente di `root`, garantendo la coerenza bit per bit del prefisso con `hash32` / `hash64` / `hash128` / `hash256`.
- A partire dal byte 32 vengono eseguiti 3 round di AES-CTR semplificata a blocchi da 16 byte: il numero di blocco `blk = (pos - 32) / 16` costruisce il contatore `(blk, blk.wrapping_mul(M_CTR))`; da `root` e dalle costanti di flusso si derivano 3 gruppi di chiavi di round `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; dopo 2 round di `F` e 1 round di `FL` si chiude con XOR `rk0` in uscita.
- I percorsi hardware operano a 8 vie da 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 vie da 128 bit (`x86` a 32 bit) o 4 vettori larghi (`VAES256` elabora 8 blocchi per iterazione, `VAES512` elabora 16 blocchi per iterazione) in calcolo parallelo, con supporto diretto a salti di offset arbitrari.

### Adattamento hardware e fallback software

- Fusione AES a doppia semantica: a compile time, tramite `AesMode`, si distingue l'ordine di fusione XOR tra `PreXor` (fusione macro nativa `aese + aesmc` su `aarch64` e T-table scalare) e `PostXor` (`aesenc` / `aesenclast` nativi su `x86` / `x86_64`), senza introdurre istruzioni XOR aggiuntive nei loop caldi.
- Inlining statico e dispatch a runtime: con `std` si dispatcha su richiesta a `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` o T-table scalare; su `x86` / `x86_64` con `+aes,+sse2` abilitato a compile time, `0..=128 B` viene inlinato direttamente, mentre per `> 128 B` il rilevamento a runtime esegue l'upgrade automatico a backend più larghi.
- Vettori software puri ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` usa T-table scalari da 4×1 KiB allineate a 64 byte ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` usa suddivisione a bande a 4/8 vie; `> 2048 B` elabora in lotti da 32 gruppi di doppie bande, ruotando e avanzando in loco 16 vie di stato su 4 gruppi di slice di stato da 64 B per eliminare lo spill dei registri; `>= 64 B` l'output in streaming usa 4 blocchi in parallelo con 3 round di SIMD CTR; basato su [fearless_simd](https://docs.rs/fearless_simd) con dispatch a compilazione condizionale zero per piattaforma, i backend a tabella di ricerca a byte ampi (NEON `TBL4`, AVX-512, WASM) usano S-box a tabella completa, AVX2 / SSE4.2 usano lookup a torre sul campo composito `GF((2^4)^2)`, in assenza di shuffling dei byte in hardware il fallback automatico è alla T-table scalare, con risultati identici bit per bit.

### Stato della tabella hash e isolamento del seed

`IHasher` comprime lo stato di flusso in un singolo `u64` da 8 byte: le scritture di interi a lunghezza fissa e di slice `0..=64 B` seguono il percorso veloce con moltiplicazione di folding 64×64->128 bit, mentre le scritture di slice `> 64 B` ripiegano sul percorso AES principale a 64 bit (l'output a 128 bit `finish_u128` esegue un'altra moltiplicazione di folding sullo stato per generare i 64 bit alti).

Quando `std` è abilitato, `IBuildHasher::default()` esegue un passo a proporzione aurea senza lock dal seed slot inizializzato dal `RandomState` thread-locale, e deriva per fold un seed indipendente per ogni tabella, resistendo ad attacchi flood di hash cross-chiave/cross-tabella mantenendo al contempo la dimensione di stato a 8 byte (test comparativi in [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
