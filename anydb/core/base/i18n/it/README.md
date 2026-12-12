# anydb_base

Tipi di base condivisi tra tutti i livelli di anydb: identificatori di tenant e oggetti, flag di autorizzazione, intervalli di chiavi, timestamp di versione, valori numerici PostgreSQL, `Datum` zero-copy, microbatch columnari ed errori unificati.

Dipende unicamente da `anydb_int` e non esegue alcuna operazione di IO. I livelli superiori lo utilizzano per descrivere l'isolamento tra tenant, i confini dello spazio delle chiavi, i tipi online e la semantica dei fallimenti.

`OwnedDatum`, `SqlDecimal` e i tipi di timestamp sono utilizzati contemporaneamente dal motore SQL, dalla codifica delle righe in `core/tuple` e dal percorso di decodifica di `kv/tikv`; pertanto i decimali ad alta precisione e le dipendenze temporali rimangono condivisi a livello di crate, senza suddividere le funzionalità in base al dialetto SQL.

## Utilizzo

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Il tenant con ID 0 è riservato alle directory di sistema; i tenant applicativi devono avere un ID diverso da zero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Intervallo semichiuso [prefix, strinc(prefix)); il prefisso composto interamente da 0xFF si estende fino alla fine dello spazio delle chiavi.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Il tipo numeric di PostgreSQL supporta NaN, infinito positivo e infinito negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // I microbatch columnari conservano colonne a larghezza fissa e utilizzano un bitmap separato per registrare i valori null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfacce

### Identificatori e autorizzazioni

- `TenantId`: identificatore del tenant come `u64`; `SYS` ha valore 0 ed è riservato alle directory di sistema; `check_user` rifiuta i tenant di sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificatori per i quattro livelli di namespace e per gli oggetti di directory (`ScopeId` è utilizzato per l'isolamento iniziale dei template condivisi in Mode A, mentre `ColId` funge anche da Fory Tag ID).
- `RoleScope`: ambito amministrativo di un ruolo, con valori `ClusterSuperuser`, `TenantAdmin` e `DatabaseScoped`; definito in modo univoco nell'intero repository; `to_u8` / `from_u8` sono forniti per la codifica e la decodifica dei metadati.
- `StorageEpoch`: generazione dello storage; `advance` è utilizzato per il troncamento e l'isolamento delle vecchie operazioni in O(1).
- `PrivFlag`: flag di autorizzazione `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`; supporta operazioni bitwise e la combinazione `ALL`.

### Stratificazione dello storage

- `StorageTier`: `Hot`, `Hybrid` e `Cold`; il percorso hot utilizza di default `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` e `ReadOnly`.
- `TierPolicy`: strategia di stratificazione e di scrittura per `Copy`; `HOT_ONLY` è il valore predefinito a costo zero, mentre `is_hot_only` e `allows_write` sono `const fn`; sia `Cold` che `ReadOnly` rifiutano le scritture.

### Intervalli di chiavi

- `KeyBound`: tre tipi di estremi: `Unbounded`, `Included` ed `Excluded`.
- `KeyRange`: intervallo semichiuso `[begin, end)`; fornisce `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: successore immediato di un prefisso; restituisce `None` per il prefisso vuoto o per un prefisso composto interamente da `0xFF`.

### Versioni e spazio delle chiavi

- `Tso`: Timestamp Oracle monotono a 64 bit assegnato da TiKV PD (46 bit superiori per i millisecondi fisici + 18 bit inferiori per il contatore logico); fornisce `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID a 24 bit del keyspace del cluster per la validazione dell'API v2 di TiKV (limite massimo `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` restituisce 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` fornisce il limite superiore esclusivo, mentre l'ultimo keyspace restituisce `[b'y']` per conformarsi alla regola di TiKV secondo cui `end_key` non può essere vuoto.
- `KeyPrefix`: prefisso fisico della chiave memorizzato in uno stack inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); fornisce `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: dominio di isolamento a livello di cluster TiKV, che include `Default` (`"anydb"`), `Named` (costruito tramite `named` e verificato come non vuoto e privo di `'/'`) e `Id(KeyspaceId)`.

### Numeri e tipi

- `PgNumeric`: decimali finiti con supporto per `NaN`, `Infinity` e `-Infinity`; l'ordinamento segue quello di PostgreSQL; supporta analisi, formattazione e arrotondamento semi-lontano da zero.
- `SqlType`: tipi integrati di PostgreSQL 19, tipi estensioni non firmati e ad alta precisione (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), oltre a `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob` di MariaDB e Oracle; `oid` / `from_oid` consentono la mappatura bidirezionale, mentre i tipi estesi forniscono anche la mappatura diretta e inversa degli OID degli array.
- `OidMap`: OID nativi di PostgreSQL e intervallo fisso delle estensioni `EXT_BASE`.

### Modello dei dati

- `Datum<'a>`: decodifica zero-copy tramite borrow di testo, slice di byte e valori numerici; include inoltre `Date` (giorni dall'epoca Unix), `Time` / `TimeTz` (microsecondi), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: possiede testo, slice di byte e vettori; può essere nuovamente prestato come `Datum`.
- `PgInterval`: rappresentazione a tre componenti (mesi, giorni e microsecondi) dell'`interval` di PostgreSQL; mesi e giorni sono quantità calendariali, non durate fisse.
- `RowSlice<'a>`: una riga che incapsula 16 valori in `SmallVec`.
- `BatchChunk`: buffer per colonne a larghezza fissa, bitmap per i valori null e `SelVec` per la selezione delle righe attive; `SelVec` supporta la selezione completa e le maschere di bit.

### Timeout

- `TimeoutKind`: cinque tipi di timeout: per istruzioni, transazioni, inattività all'interno delle transazioni, attesa di lock e inattività della sessione; `sqlstate` e `message` corrispondono rispettivamente a SQLSTATE e al messaggio originale di PostgreSQL 19, mentre `is_fatal` distingue tra `ERROR` e `FATAL`.
- `TimeoutCeiling`: limite massimo assoluto applicabile a livello di tenant, database o ruolo; `strict_multi_tenant` fornisce il valore predefinito per l'isolamento multi-tenant; `0` indica che a quel livello non è imposto alcun limite. `validate_child` rifiuta le configurazioni dei livelli figlio meno restrittive di quelle del livello padre; `validate_explicit_set`, quando il livello padre ha un valore diverso da zero, rifiuta sia i valori fuori intervallo sia lo `0` esplicito (utilizzando invece `RESET` per ereditare la configurazione); `clamp_to` restringe in runtime le configurazioni esistenti in base al livello padre.
- `TimeoutCfg`: i valori di timeout richiesti dalla sessione; `0` indica che non è stata effettuata alcuna richiesta e non può eludere alcun limite diverso da zero.
- `EffectiveTimeout`: `resolve` restituisce il valore minimo non nullo tra la richiesta della sessione e i quattro livelli di tenant, database e ruolo; `lock_ttl_cap_ms` è determinato esclusivamente dagli ultimi tre livelli e non esiste un limite massimo globale a livello di processo.
- `resolve_conn_limit`: restituisce il limite massimo di connessioni effettivo più basso tra i tre livelli di tenant, database e ruolo; `0` e i valori negativi indicano che quel livello non impone limiti o eredita la configurazione; se nessuno dei tre livelli ne imposta uno, restituisce `0`.
- `TimeoutBudget`: tre gruppi di scadenze `Instant` per istruzioni, transazioni e lock; fornisce `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`; in caso di parità i lock hanno la priorità, mentre il timeout della transazione viene segnalato per primo in quanto `FATAL`.

### Errori e strumenti

- `Error`: errori classificati; `sqlstate` mappa lo SQLSTATE di PostgreSQL, `is_retryable` contrassegna i conflitti che possono essere riprovati e `to_pg_diag` li converte in diagnosi online.
- `PgDiag`: mappa i campi `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` della `ErrorResponse` di PostgreSQL v3 e fornisce `with_detail`, `with_hint`, `with_position`, `with_object` e costruttori per gli errori più frequenti.
- `pg_err`: 269 costanti SQLSTATE e 3603 modelli di messaggio di errore generati da `tool/pgErrSync.js` a partire da PostgreSQL 19; `lookup_errmsg_sqlstate` restituisce lo SQLSTATE abbinando frammenti letterali del messaggio.
- `Result<T>`: alias per un risultato che utilizza sempre `Error`.
- `crc32`, `now_us`: rispettivamente per la verifica di integrità e per un clock a granularità approssimativa di microsecondi.
