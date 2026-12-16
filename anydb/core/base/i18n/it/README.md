# anydb_base

Tipi fondamentali condivisi in tutti i livelli di anydb: identificatori di org e di oggetti, bit di privilegio, intervalli di chiavi, timbri di versione, numerici PostgreSQL, `Datum` zero-copy, micro-lotti a colonne ed errori unificati.

Dipende solo da `anydb_int` e non esegue alcuna I/O. I livelli superiori lo utilizzano per descrivere l'isolamento degli org, i confini dello keyspace, i tipi di wire e la semantica degli errori.

`OwnedDatum`, `SqlDecimal` e i tipi di timestamp sono utilizzati in modo concorrente dal motore SQL, dalla codifica delle righe di `core/tuple` e dal percorso di decodifica di `kv/tikv`. Le dipendenze per decimali ad alta precisione e per i tempi restano quindi condivise a livello di crate e non vengono suddivise in feature per dialetto SQL.

## Utilizzo

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // L'org 0 è riservato al catalogo di sistema; gli org di business devono essere diversi da zero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervallo semi-aperto [prefix, strinc(prefix)); un prefisso tutto 0xFF estende fino alla fine dello keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Il numerico PostgreSQL supporta NaN e infinito positivo/negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // I micro-lotti a colonne memorizzano colonne a larghezza fissa e utilizzano un bitmap separato per registrare i valori null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaccia

### Identità e privilegi

- `OrgId`: identificatore di org su `u64`; `SYS` è 0 ed è riservato al catalogo di sistema. `check_user` rifiuta l'org di sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificatori di oggetti di catalogo e namespace a quattro livelli (`ScopeId` fornisce isolamento di testa per i template condivisi di Mode A; `ColId` funge anche come Fory Tag ID).
- `RoleScope`: la portata amministrativa di un ruolo — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. È l'unica definizione per l'intero repository; `to_u8` / `from_u8` sono forniti per la codifica e decodifica dei metadati.
- `StorageEpoch`: la generazione dello storage. `advance` è utilizzata per la troncatura in O(1) e per isolare i task obsoleti.
- `PrivFlag`: bit di privilegio per `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`, con supporto per operazioni bit a bit e per la combinazione `ALL`.

### Stratificazione dello storage

- StorageTier: `Hot`, `Hybrid`, `Cold`; il percorso a caldo ha `Hot` come valore predefinito.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: stratificazione e politica di scrittura per `Copy`; `HOT_ONLY` è il valore predefinito a sovraccarico zero; `is_hot_only` e `allows_write` sono `const fn`; sia `Cold` che `ReadOnly` rifiutano le scritture.

### Intervalli di chiavi

- `KeyBound`: tre tipi di estremità — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: intervallo semi-aperto `[begin, end)`; fornisce `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: successore immediato di un prefisso; restituisce `None` per un prefisso vuoto o un prefisso interamente `0xFF`.

### Versione e keyspace

- `Tso`: orologio monotono a 64 bit (Timestamp Oracle) allocato da TiKV PD (46 bit ad alta priorità di millisecondi fisici + 18 bit a bassa priorità del contatore logico); fornisce `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida l'ID del keyspace di cluster a 24 bit per l'API v2 di TiKV (limite superiore `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` restituisce 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` fornisce il limite superiore esclusivo, restituendo `[b'y']` per l'ultimo keyspace per soddisfare la regola di `end_key` non vuota di TiKV.
- `KeyPrefix`: prefisso fisico della chiave in uno stack inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); fornisce `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: ambito di isolamento radice a livello di cluster TiKV, contenente `Default` (`"anydb"`), `Named` (costruito tramite `named`; validato non vuoto e privo di `'/'`) e `Id(KeyspaceId)`.

### Numerici e tipi

- `PgNumeric`: decimali finiti più `NaN`, `Infinity`, `-Infinity`; l'ordinamento segue PostgreSQL; supporta parsing, formattazione e arrotondamento half-away-from-zero.
- `SqlType`: tipi integrati di PostgreSQL 19, tipi estesi unsigned e ampi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), oltre a `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` di MariaDB e Oracle; `oid` / `from_oid` sono bidirezionali e i tipi estesi includono anche mapping array-OID diretti e inversi.
- `OidMap`: OID nativo di PostgreSQL e intervallo di estensione fisso `EXT_BASE`.

### Modello dati

- `Datum<'a>`: Prende in prestito testo, stringhe di byte e valori numerici per decodifica senza copia; include anche `Date` (giorni dall'epoca Unix), `Time` / `TimeTz` (microsecondi), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: Possiede testo, stringhe di byte e vettori, e può essere ripreso in prestito come `Datum`.
- `PgInterval`: Rappresentazione a tre componenti dell'`interval` di PostgreSQL in mesi, giorni e microsecondi, dove mesi e giorni sono quantità basate sul calendario anziché durate fisse.
- `RowSlice<'a>`: Una riga che inserisce inline 16 valori all'interno di una `SmallVec`.
- `BatchChunk`: Un buffer di colonna a larghezza fissa, un bitmap di nullità e una `SelVec` per la selezione delle righe attive; `SelVec` supporta la selezione di tutte le righe e le maschere di bit.

### Timeout

- `TimeoutKind`: Cinque categorie di timeout: istruzione, transazione, inattività nella transazione, attesa di lock e inattività della sessione. `sqlstate` e `message` mappano rispettivamente a SQLSTATE e al testo del messaggio originale di PostgreSQL 19; `is_fatal` distingue tra `ERROR` e `FATAL`.
- `TimeoutCeiling`: Un limite massimo rigido imposto a livello di organizzazione, database o ruolo. `strict_multi_org` fornisce il valore predefinito per l'isolamento multi-organizzazione; `0` indica assenza di limite a quel livello. `validate_child` rifiuta un'impostazione a livello figlio più permissiva rispetto al genitore; `validate_explicit_set` rifiuta sia i valori fuori intervallo sia un `0` esplicito quando il genitore è diverso da zero (usare `RESET` per ereditare al suo posto); `clamp_to` restringe al runtime le impostazioni esistenti fino al limite del genitore.
- `TimeoutCfg`: Il valore di timeout richiesto dalla sessione; `0` indica che non è stato richiesto e non può superare alcun limite non nullo.
- `EffectiveTimeout`: `resolve` sceglie il valore non nullo più piccolo tra i quattro livelli: richiesta della sessione, organizzazione, database e ruolo; `lock_ttl_cap_ms` è determinato esclusivamente dagli ultimi tre livelli, senza alcun limite globale a livello di processo.
- `resolve_conn_limit`: Sceglie il limite effettivo più piccolo per le connessioni tra i livelli di organizzazione, database e ruolo; `0` o un valore negativo indicano assenza di limite o eredità a quel livello. Se nessuno dei tre livelli imposta un limite, restituisce `0`.
- `TimeoutBudget`: Tre insiemi di scadenze `Instant` per istruzioni, transazioni e lock, che espongono `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`. In caso di parità, i timeout dei lock hanno la precedenza; i timeout delle transazioni vengono segnalati per primi perché sono `FATAL`.

### Errori e utility

- `Error`: Errori categorizzati. `sqlstate` mappa a SQLSTATE di PostgreSQL, `is_retryable` contrassegna i conflitti riproponibili e `to_pg_diag` converte in un diagnostico da trasmettere in rete.
- `PgDiag`: Mappa i campi `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` dell'`ErrorResponse` di PostgreSQL v3; fornisce `with_detail`, `with_hint`, `with_position`, `with_object` e costruttori per i casi di errore comuni.
- `pg_err`: 269 costanti SQLSTATE e 3.603 modelli di messaggi di errore generati da PostgreSQL 19 tramite `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` associa i messaggi tramite frammenti letterali e restituisce lo SQLSTATE.
- `Result<T>`: Un alias per i risultati che utilizza sempre `Error`.
- `crc32`, `now_us`: Registra i checksum dei record e un orologio a grana grossa con risoluzione al microsecondo.
