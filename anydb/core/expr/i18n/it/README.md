# anydb_expr

Nucleo per espressioni scalari puramente computazionali di anydb.

Le espressioni vengono compilate in una slice piatta `ExprIr`; lo stesso IR guida sia la valutazione singola riga senza allocazioni sia la valutazione a microbatch per colonne basata su `fearless_simd`. Le funzioni integrate coprono le funzioni scalari comuni di PostgreSQL 19, gli interi estesi e JSONB.

Non dipende da parser, cataloghi né motore di archiviazione; può essere eseguito offline senza connessione al database.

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

// Valutazione singola riga: i valori delle colonne sono forniti dal contesto di valutazione.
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

// Valutazione per colonne: lo stesso IR filtra i microbatch e aggiorna il vettore di selezione.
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

## Caratteristiche

Per impostazione predefinita non viene abilitata alcuna caratteristica dialettale; vengono compilati solo il nucleo scalare indipendente dal dialetto e la semantica di PostgreSQL.

- `pg`: semantica di PostgreSQL e determinazione del pushdown.
- `mariadb`: aritmetica di MariaDB, `ENUM`/`SET`, `YEAR`, conversioni testuali vettoriali, JSON e modulo `MATCH AGAINST`.
- `oracle`: funzioni specifiche di Oracle, tra cui `NVL`, `DECODE`, `TO_CHAR`, gestione delle date e rami per espressioni regolari.

Ciascun crate di livello superiore attiva solo i dialetti effettivamente necessari per la propria valutazione; per questo Valkey e la build del piano di controllo non compilano espressioni dialettali SQL.

## Interfacce

- `ExprIr`, `ExprId`, `ExprNode`: albero di espressioni piatto, con nodi e parametri archiviati in due slice separate; supporta costanti `'static const` e riduzione in fase di compilazione.
- `EvalCtx`, `eval_row`: valutazione singola riga, eseguita iterativamente con frame dello stack fissi; aritmetica e confronti non effettuano allocazioni.
- `eval_batch`, `eval_batch_project`: valutazione a microbatch per colonne; i filtri e le proiezioni aritmetiche su `int4` utilizzano SIMD e aggiornano `SelVec`, con risultati coerenti con la valutazione singola riga.
- `can_cast`, `type_class`: matrice di conversione in fase di compilazione, che distingue tra conversioni implicite, di assegnazione ed esplicite.
- `FuncId`, `FUNC_BY_NAME`: registro di funzioni integrate basato su hashing perfetto `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinazione della semantica di pushdown per TiKV, con memoizzazione delle sottoespressioni comuni in `ExprIr` e complessità `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipi statici, precisione `numeric` e regole di ordinamento testuale per colonne e parametri.

## Funzioni integrate

- Stringhe: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la ricerca di sottostringhe si basa su `memchr::memmem`.
- Espressioni regolari: solo gli operatori regolari definiti dall'utente e le funzioni `regexp_*` utilizzano `regex` e `fancy-regex`.
- Tempo e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, oltre a `uuidv4` e `uuidv7`.
- JSONB: funzioni corrispondenti a `->`, `->>`, `#>`, `#>>`, `@>`, `?`, basate su `sonic-rs`.
- Matematica e hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` e altre.
- Vettori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; i microkernel sono coerenti con `VectorFloat32` di TiKV.
- I controlli per overflow e divisione per zero sugli interi estesi da `i8` a `u128` sono delegati a `anydb_int`.

## Pushdown per TiKV

- `ExactPushable`: operatori semanticamente del tutto equivalenti, tra cui logica a tre valori, `IS NULL`, confronti tra interi e binari a lunghezza fissa, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: possono essere spinti solo dopo che il livello di esecuzione ne ha verificato le condizioni. Per gli operatori in virgola mobile, operandi e risultato devono essere finiti; per la divisione intera, il divisore non deve essere zero e il quoziente non deve andare in overflow; per le distanze vettoriali, l'accumulo di `f32` non deve andare in overflow; per la distanza del coseno, i vettori devono essere non nulli; per `numeric`, la precisione non deve superare 38.
- `LocalOnly`: operatori che non possono mantenere la coerenza con TiKV, come la conversione da virgola mobile a intero, `numeric` illimitati o con più di 38 cifre, operatori regolari `~`/`~*`, regole di ordinamento non C, `JSONB` e `INET`, nonché letterali `Int128`/`Uint128`/`Uuid` e parametri non sostituiti non gestibili dal compilatore TiPB.

## Semantica

- Logica a tre valori: `AND` e `OR` effettuano lo short-circuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` sono coerenti con PostgreSQL.
- L'overflow restituisce `22003`, la divisione per zero restituisce `22012`.
- Il filtro in batch conserva solo le righe con risultato `TRUE`; i vettori di selezione esistenti vengono intersecati bit a bit.
