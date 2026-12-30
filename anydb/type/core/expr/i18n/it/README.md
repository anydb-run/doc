# anydb_expr

Il kernel per espressioni scalari a calcolo puro di anydb.

Le espressioni vengono compilate in una slice piatta di `ExprIr`; la stessa rappresentazione intermedia guida sia la valutazione riga-per-riga senza allocazioni, sia la valutazione a microbatch in colonna basata su `fearless_simd`. Le funzioni integrate coprono le comuni funzioni scalari di PostgreSQL 19, gli interi estesi e il JSONB.

Non dipende da parser, cataloghi o motori di archiviazione e può essere eseguito offline senza connessione al database.

## Utilizzo

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Espressione costante: 2 + 3, risiede direttamente nella sezione di sola lettura.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// La riduzione delle costanti avviene in fase di compilazione.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Valutazione su una singola riga: i valori delle colonne sono forniti dal contesto di valutazione.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// Valutazione in colonna: la stessa rappresentazione intermedia filtra i microbatch e aggiorna il vettore di selezione.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

Per un esempio completo, consultare `examples/expr.rs`.

## Funzionalità

Per impostazione predefinita non viene abilitata alcuna funzionalità di dialetto; vengono compilati solo i kernel scalari indipendenti dal dialetto e la semantica di PostgreSQL.

- `pg`: semantica di PostgreSQL e determinazione del pushdown.
- `mariadb`: aritmetica di MariaDB, `ENUM`/`SET`, `YEAR`, conversioni testuali vettoriali, JSON e modulo `MATCH AGAINST`.
- `oracle`: funzioni specifiche di Oracle, tra cui `NVL`, `DECODE`, `TO_CHAR`, gestione delle date e rami per espressioni regolari.

Ciascun crate di livello superiore abilita solo i dialetti effettivamente utilizzati per la valutazione; di conseguenza, le build di Valkey e del piano di controllo non compilano espressioni SQL specifiche per un dialetto.

## Interfacce

- `ExprIr`, `ExprId`, `ExprNode`: un albero di espressioni piatto in cui nodi e parametri sono memorizzati in due slice separate, con supporto per costanti `'static const` e riduzione in fase di compilazione.
- `EvalCtx`, `eval_row`: valutazione riga-per-riga eseguita iterativamente su uno stack frame fisso; le operazioni aritmetiche e di confronto non effettuano allocazioni di memoria.
- `eval_batch`, `eval_batch_project`: valutazione a microbatch in colonna; il filtraggio e le proiezioni aritmetiche `int4` utilizzano la SIMD, aggiornano `SelVec` e producono risultati coerenti con la valutazione riga-per-riga.
- `can_cast`, `type_class`: una matrice di conversione a tempo di compilazione per distinguere tra conversioni implicite, di assegnazione ed esplicite.
- `FuncId`, `FUNC_BY_NAME`: registro delle funzioni integrate che utilizza l'hash perfetto di `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinatori della semantica di pushdown di TiKV che memorizzano in cache le sottoespressioni comuni in `ExprIr`, con complessità `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipi statici di colonne e parametri, precisione `numeric` e regole di ordinamento testuale.

## Funzioni integrate

- Stringhe: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la ricerca di sottostringhe è supportata da `memchr::memmem`.
- Espressioni regolari: solo gli operatori regex definiti dall'utente e le funzioni `regexp_*` utilizzano `regex` e `fancy-regex`.
- Tempo e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, oltre a `uuidv4` e `uuidv7`.
- JSONB: funzioni corrispondenti a `->`, `->>`, `#>`, `#>>`, `@>` e `?`, supportate da `sonic-rs`.
- Matematica e hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` e altre.
- Vettori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; il microkernel è coerente con `VectorFloat32` di TiKV.
- La gestione del overflow e della divisione per zero per gli interi estesi (da `i8` a `u128`) è delegata a `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: operatori semanticamente del tutto equivalenti a TiKV, tra cui la logica a tre valori, `IS NULL`, confronti tra interi e binari a lunghezza fissa, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: possono essere spinti verso il basso solo dopo che il livello di esecuzione ha dimostrato il soddisfacimento delle condizioni richieste. Gli operatori in virgola mobile richiedono che operandi e risultato siano valori finiti; la divisione intera richiede che il divisore sia diverso da zero e che il quoziente non vada in overflow; gli operatori di distanza vettoriale richiedono che l'accumulo di `f32` non vada in overflow; la distanza del coseno richiede inoltre che i vettori non siano nulli; `numeric` richiede che la precisione non superi 38 cifre.
- `LocalOnly`: operatori la cui semantica non può essere mantenuta coerente con TiKV, come la conversione da virgola mobile a intero, valori `numeric` illimitati o superiori a 38 cifre, operatori di espressioni regolari `~`/`~*`, regole di ordinamento non C, `JSONB` e `INET`, nonché letterali `Int128`/`Uint128`/`Uuid` e parametri non sostituiti che il compilatore TiPB non può generare.

## Semantica

- Logica a tre valori: `AND` e `OR` supportano la valutazione cortocircuitata; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` e `NULLIF` seguono la semantica di PostgreSQL.
- Il overflow restituisce `22003`; la divisione per zero restituisce `22012`.
- Il filtraggio in batch conserva solo le righe il cui risultato è `TRUE`; il vettore di selezione esistente viene sottoposto a un'operazione AND bit a bit.
