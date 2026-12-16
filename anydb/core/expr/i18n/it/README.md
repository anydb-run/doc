# anydb_expr

Il kernel per espressioni scalari a calcolo puro di anydb.

Le espressioni vengono compilate in una sezione piatta di `ExprIr`; lo stesso IR gestisce sia la valutazione su una singola riga senza allocazioni sia la valutazione in micro-lotti columnari basata su `fearless_simd`. Le funzioni integrate coprono le comuni espressioni scalari di PostgreSQL 19, gli interi estesi e JSONB.

Non dipende da alcun parser, catalogo o motore di archiviazione e può essere eseguito offline, senza connessione a un database.

## Utilizzo

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Espressione costante: 2 + 3, risiede direttamente nel segmento di sola lettura.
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

// La riduzione delle costanti viene completata in fase di compilazione.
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

// Valutazione columnare: lo stesso IR filtra un micro-lotto e aggiorna il vettore di selezione.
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

Vedere `examples/expr.rs` per un esempio completo.

## Funzionalità

Per impostazione predefinita non sono abilitate funzionalità legate a specifici dialect; vengono compilati solo il kernel scalare indipendente dal dialect e la semantica di PostgreSQL.

- `pg`: semantica di PostgreSQL e determinazione del pushdown.
- `mariadb`: aritmetica di MariaDB, `ENUM`/`SET`, `YEAR`, conversione di testo vettoriale, JSON e il modulo `MATCH AGAINST`.
- `oracle`: funzioni specifiche di Oracle, tra cui `NVL`, `DECODE`, `TO_CHAR`, nonché le branche per date ed espressioni regolari.

Ogni crate a monte abilita solo i dialetti che effettivamente valuta; di conseguenza, le build di Valkey e del piano di controllo non compilano le espressioni dei dialetti SQL.

## Interfacce

- `ExprIr`, `ExprId`, `ExprNode`: un albero di espressioni piatto in cui nodi e argomenti sono memorizzati in due slice distinte, che supporta costanti `'static const` e la riduzione a tempo di compilazione.
- `EvalCtx`, `eval_row`: valutazione su una singola riga eseguita in modo iterativo su un frame dello stack fisso; le operazioni aritmetiche e i confronti non effettuano alcuna allocazione.
- `eval_batch`, `eval_batch_project`: valutazione a micro-lotti per colonne; il filtraggio e le proiezioni aritmetiche su `int4` utilizzano SIMD, aggiornano `SelVec` e producono risultati coerenti con la valutazione su singola riga.
- `can_cast`, `type_class`: una matrice di cast a tempo di compilazione che distingue tra cast impliciti, di assegnazione ed espliciti.
- `FuncId`, `FUNC_BY_NAME`: un registro di funzioni integrate che utilizza l'hashing perfetto `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinazione della semantica di pushdown per TiKV, memoizzata sulle sottoespressioni comuni in `ExprIr` con complessità `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipo statico, precisione `numeric` e collazione del testo per colonne e parametri.

## Funzioni integrate

- Stringhe: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la ricerca di sottostringhe è supportata da `memchr::memmem`.
- Espressioni regolari: solo gli operatori regex definiti dall'utente e le funzioni `regexp_*` utilizzano `regex` e `fancy-regex`.
- Tempo e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, oltre a `uuidv4` e `uuidv7`.
- JSONB: funzioni corrispondenti a `->`, `->>`, `#>`, `#>>`, `@>` e `?`, supportate da `sonic-rs`.
- Matematica e hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` e altro.
- Vettori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; il microkernel è coerente con `VectorFloat32` di TiKV.
- I controlli di overflow e divisione per zero per gli interi estesi (da `i8` a `u128`) sono delegati a `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: operatori la cui semantica è completamente equivalente a quella di TiKV, inclusa la logica a tre valori, `IS NULL`, i confronti su interi e binari a lunghezza fissa, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: spingibile solo dopo che lo strato di esecuzione ha dimostrato le condizioni richieste. Gli operatori in virgola mobile richiedono che operandi e risultati siano finiti; la divisione tra interi richiede un divisore non nullo e un quoziente che non vada in overflow; gli operatori di distanza vettoriale richiedono che l'accumulo `f32` non vada in overflow; la distanza del coseno richiede inoltre vettori non nulli; `numeric` richiede una precisione che non superi i 38 cifre.
- `LocalOnly`: operatori che non possono essere mantenuti coerenti con TiKV, come la conversione da float a intero, valori `numeric` illimitati o con più di 38 cifre, le espressioni regolari `~`/`~*`, le collazioni non-C, `JSONB` e `INET`, nonché i letterali `Int128`/`Uint128`/`Uuid` e i parametri non sostituiti che il compilatore TiPB non può emettere.

## Semantica

- Logica a tre valori: `AND` e `OR` effettuano lo short-circuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` e `NULLIF` seguono la semantica di PostgreSQL.
- L'overflow restituisce `22003`; la divisione per zero restituisce `22012`.
- Il filtraggio batch conserva solo le righe il cui risultato è `TRUE`; un vettore di selezione esistente viene intersecato bit a bit.
