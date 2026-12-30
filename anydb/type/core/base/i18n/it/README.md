# anydb_base

Tipi di base condivisi tra tutti i livelli di anydb: identificatori di organizzazione e oggetto, bit di autorizzazione, intervalli di chiavi, timestamp di versione, tipi numerici PostgreSQL, `Datum` zero-copy, microbatch in formato colonna ed errori unificati.

Questo modulo dipende esclusivamente da `anydb_int` e non esegue alcuna operazione di I/O. I moduli di livello superiore lo utilizzano per descrivere l'isolamento organizzativo, i confini dello spazio delle chiavi, i tipi di trasmissione di rete e la semantica dei fallimenti.

`OwnedDatum`, `SqlDecimal` e i tipi di timestamp sono utilizzati contemporaneamente dal motore SQL, dalla codifica delle righe di `core/tuple` e dal percorso di decodifica di `kv/tikv`. Pertanto, le dipendenze relative ai decimali ad alta precisione e al tempo rimangono condivise a livello di crate e non vengono suddivise in funzionalità distinte in base al dialetto SQL.

## Misurazione della CPU su richiesta

`cpu::CpuMeter` legge il clock CPU del thread all'inizio e alla fine dell'esecuzione di un task asincrono. Il tempo trascorso in sospensione in attesa di rete o di un lock non viene addebitato. Il limite di CPU per singola esecuzione del gruppo predefinito del servizio gestito è di 1 secondo.

`UsageSlice` è un record fisso di 128 byte che il worker core passa al collector. `user_id` è l'identificativo stabile dell'utente nel database al momento dell'autenticazione; zero indica non assegnato. `cpu_ns` conserva i nanosecondi CPU del thread, aggregati per utente e successivamente convertiti. Il ruolo di login e i contatori diagnostici in microsecondi non partecipano alla fatturazione.

## Esempio di utilizzo

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // L'organizzazione 0 è riservata al sistema; le organizzazioni di business devono avere un valore non nullo.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalle chiusi a sinistra e aperti a destra [prefix, strinc(prefix)); un prefisso tutto 0xFF può essere esteso fino alla fine dello spazio delle chiavi.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // I tipi numerici di PostgreSQL supportano NaN, l'infinito positivo e l'infinito negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Lo storage a micro-lotti in colonna archivia colonne a larghezza fissa e utilizza bitmap separate per registrare i valori nulli.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaccia

### Identità e autorizzazioni

- `OrgId`: identificatore dell'organizzazione di tipo `u64`; `SYS` corrisponde a 0 ed è riservato al sistema. `check_user` rifiuta le organizzazioni di sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificatori per lo spazio dei nomi a quattro livelli e gli oggetti di catalogo.
- `RoleScope`: ambito di gestione del ruolo — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Questa definizione è univoca in tutto il codice; fornisce i metodi `to_u8` / `from_u8` per la codifica e decodifica dei metadati.
- `StorageEpoch`: epoca di storage. `advance` viene utilizzato per il troncamento in O(1) e per isolare i task scaduti.
- `PrivFlag`: bit di autorizzazione per `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`; supporta operazioni bitwise e la combinazione `ALL`.

### Stratificazione dello storage

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; per la hot path il livello predefinito è `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: policy di stratificazione e scrittura per `Copy`; `HOT_ONLY` è il valore predefinito a costo zero; `is_hot_only` e `allows_write` sono `const fn`; `Cold` o `ReadOnly` rifiutano entrambe le scritture.

### Intervallo di chiavi

- `KeyBound`: tre tipi di estremo — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: intervallo semiaperto `[begin, end)`; fornisce `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: successore diretto di un prefisso; il prefisso vuoto o un prefisso interamente `0xFF` restituisce `None`.

### Versione e keyspace

- `Tso`: oracle di timestamp a 64 bit monotonicamente crescente, assegnato dal PD di TiKV (46 bit MSB in millisecondi fisici + 18 bit LSB come contatore logico); fornisce `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida l'ID del cluster dello spazio chiavi a 24 bit dell'API v2 di TiKV (limite superiore `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` produce 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` restituisce il limite superiore esclusivo, e per l'ultimo spazio chiavi restituisce `[b'y']` per rispettare la regola di TiKV di `end_key` non vuoto.
- `KeyPrefix`: prefisso fisico della chiave allocato nello stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); fornisce `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: ambito di isolamento a livello di cluster TiKV, che include `Default` (`"anydb"`), `Named` (costruito tramite `named`; valida che non sia vuoto e non contenga `'/'`) e `Id(KeyspaceId)`.

### Numerici e tipi

- `PgNumeric`: numeri decimali finiti, `NaN`, `Infinity`, `-Infinity`; l'ordinamento segue PostgreSQL; supporta parsing, formattazione e arrotondamento a metà lontano da zero.
- `SqlType`: tipi built-in di PostgreSQL 19, tipi unsigned e tipi estesi di ampio raggio (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), oltre a `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` di MariaDB e Oracle; `oid` / `from_oid` per conversione bidirezionale, i tipi estesi portano anche la mappatura OID array in avanti/all'indietro.
- `OidMap`: OID nativi di PostgreSQL e l'intervallo fisso di estensione `EXT_BASE`.

### Modello dati

- `Datum<'a>`: consente la decodifica zero-copy di testi, byte string e valori numerici; include inoltre `Date` (giorni dall'era Unix), `Time` / `TimeTz` (microsecondi), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: possiede testi, byte string e vettori; può essere nuovamente preso in prestito come `Datum`.
- Tipo `interval` di PostgreSQL rappresentato da tre componenti: mesi, giorni e microsecondi, in cui mesi e giorni sono quantità temporali basate sul calendario e non valori a durata fissa.
- Struttura a riga che include direttamente 16 valori in un `SmallVec`.
- Contiene buffer per colonne a larghezza fissa, un bitmap per i valori nulli e un `SelVec` per la selezione delle righe attive; `SelVec` supporta la selezione completa e le maschere di bit.

### Timeout

- Cinque categorie di timeout: istruzione, transazione, inattività all'interno della transazione, attesa di lock e inattività della sessione. `sqlstate` e `message` corrispondono rispettivamente a SQLSTATE e al testo del messaggio originale di PostgreSQL 19; `is_fatal` serve a distinguere `ERROR` da `FATAL`.
- Limiti massimi applicati a livello di organizzazione, database o ruolo. `strict_multi_org` fornisce il valore predefinito per l'isolamento multi-organizzazione; `0` indica che a quel livello non sono presenti limiti. `validate_child` rifiuta le impostazioni dei figli meno restrittive di quelle del genitore; `validate_explicit_set` rifiuta i valori fuori intervallo e i `0` impostati esplicitamente quando il genitore ha un valore diverso da zero (per ereditare, utilizzare `RESET`); `clamp_to` restringe durante l'esecuzione le impostazioni esistenti affinché rispettino il limite del genitore.
- Valore di timeout richiesto dalla sessione; `0` indica che non è stato richiesto e non è possibile aggirare alcun limite diverso da zero.
- `resolve` seleziona il valore non nullo più piccolo tra i quattro livelli: richiesta della sessione, organizzazione, database e ruolo; `lock_ttl_cap_ms` è determinato solo dagli ultimi tre livelli e non prevede un limite globale a livello di processo.
- `resolve_conn_limit`: seleziona il limite minimo valido per il numero di connessioni tra i livelli di organizzazione, database e ruolo; `0` o un valore negativo indicano che a quel livello non è presente alcun limite o che si eredita dal livello superiore. Se nessuno dei tre livelli ha un limite impostato, restituisce `0`.
- Contiene tre gruppi di scadenze `Instant` per istruzioni, transazioni e lock, e fornisce `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`. In caso di simultaneità, il timeout del lock ha la priorità; il timeout della transazione si attiva per primo, poiché il suo livello è `FATAL`.

### Errori e utility

- Errore classificato. `sqlstate` corrisponde a SQLSTATE di PostgreSQL, `is_retryable` contrassegna i conflitti che possono essere riprovati e `to_pg_diag` li converte in informazioni di diagnostica per la trasmissione in rete.
- Mappa i campi `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` dell'`ErrorResponse` v3 di PostgreSQL; fornisce `with_detail`, `with_hint`, `with_position`, `with_object` e costruttori per scenari di errore comuni.
- `pg_err`: 269 costanti SQLSTATE e 3.603 modelli di messaggio di errore generati da `tool/pgErrSync.js` a partire da PostgreSQL 19; `lookup_errmsg_sqlstate` restituisce lo SQLSTATE tramite la corrispondenza di frammenti letterali nel messaggio.
- `Result<T>`: un alias per un risultato che utilizza sempre `Error`.
- `crc32`, `now_us`: registrano rispettivamente la checksum e un clock a grana grossa con precisione al microsecondo.
