# anydb_partition

Deklarativní vrstva partitoningu v anydb.

`RANGE`, `LIST`, `HASH` i vícestupňové subpartice sdílejí jeden katalog partitoningu. Každá partice má vlastní `phys_table_id`, `DROP PARTITION` zničí jen jeden fyzikální interval; doba trvání nezávisí na počtu dosavadních řádků.

Ořez partitonu nezávisí na `TypePartitionTableScan`, který v TiKV ještě není implementován: plánování nejprve podle predikátu ořízne a poté zasažené partie rozvine do `Append` s omezenou konkurencí. Routování rozsahu je binární vyhledávání na průběžných mezích, routování seznamu jedno normalizované vyhledávání uspořádání a routování hashe jedno vyhledávání podle zbytku po dělení.

Příkazy `UPDATE` přes partie jsou při odlišných fyzikálních tabulkách zdroj a cíl zakázány pro jednofázový commit; vše jedná jednotně přes jednu Percolator transakci. Obnova materializovaných pohledů a inkrementální údržba CDC viz `anydb_ddl`.

## Použití

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Při zásahu do jednoho partitonu se odešle jen jeden scan; při zásahu do desítek tisíc partitonů okno rozpočet nepřesáhne.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Rozhraní

### Katalog partitoningu

- `SchemeCfg`, `PartitionScheme::new`: deklaruje klíč partitoningu, strategii a identitu kořenové tabulky; při konstrukci ověřuje šířku mezí, typy a překryv.
- `PartitionMeta`: název partitonu, logické číslo tabulky, fyzikální číslo tabulky, volitelné přepsání `TierPolicy` a stav životního cyklu.
- `PartitionDirectory::route`: routuje podle klíče partitoningu na každé úrovni k listové partici, slouží pro `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: podle `PartPred` ořízne a vrací seznam listových partitonů seřazených podle rozsahu; partie ve stavu `Detached` jsou automaticky vyloučeny.
- `PartitionDirectory::attach`, `create_default`: před přidáním partitonu prohledává existující řádky partitonu `DEFAULT`; narazí-li na novou mezi nebo explicitní partici, operaci zamítne.
- `PartitionDirectory::set_tier_policy`: na úrovni partitonu přepíše tabulkovou strategii; partie `Hash` odmítají automatické vrstvené rozvržení založené na rozsahu.
- `begin_detach`, `poll_detach`, `drop_partition`: dvoustupňové odpojení; nejprve se odmítají nové zápisy a čeká se, dokud se staré transakce ve všech listových fyzických tabulkách dané partition a jejího podstromu nevyčerpají, potom se tyto fyzické tabulky zničí, po selhání lze volání opakovat.
- `PartitionDirectory::publication_identity`: když `publish_via_partition_root` je pravdivé, logické číslo tabulky se bere z kořene, fyzické číslo tabulky vždy ukazuje na listovou partici.

### Fanout a uspořádané předčasné zastavení

- `FanoutBudget`: obaluje adaptivní okno `kv/flow`, `max_in_flight` určuje horní mez souběžnosti pro jedno okno.
- `AppendPlan::execute`: skenování se odesílá podle oken, host provádí souběžnou exekuci v rámci okna, počet oken roste lineárně s počtem partií, počet souběžných skenů zůstává omezen.
- `AppendPlan::execute_stream`: Každou dokončenou stránku se předá volajícímu ke spotřebě; historické řádky partičí se nezachovávají. Když zpětné volání vrátí `ControlFlow::Break`, proces se okamžitě zastaví, další partičí se již neskenují a na začátku každého kola okna se kontroluje rozpočet dotazů.
- `OrderedAppendPlan`: Pokud `ORDER BY` začíná kompletním rozsahovým klíčem partiče a nezbývá žádný filtrující predikát, provede se skenování v pořadí partičí s předčasným ukončením; výchozí partice, nerozsahová strategie nebo nezrovnané řazení automaticky přepnou na běžný `Append`. Nevyčerpání krátké strany se považuje za porušení smlouvy hosta.

### Přesun řádků mezi partičkami

- `MovePlan`: zdrojová/cílová cesta, dvouúrovňové partitionovací klíče, starý a nový řádek s položkami indexů, jedinečná omezení vyžadující překontrolování.
- `move_row`: Zablokování starého řádku a validace, že jeho hodnoty odpovídají starému řádku v plánu, smazání starého řádku a indexů, validace cílových hranic a jedinečných omezení, vložení nového řádku a indexů, spuštění triggerů v pořadí PostgreSQL: `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` a `RETURNING`; událost `BEFORE UPDATE` současně nese hodnoty OLD i NEW. Při neshodě zablokované
- Když se zdrojová a cílová fyzická tabulka liší, `MoveTxnReq::forbid_one_pc` je vždy pravdivý; pokud backend stále vrátí jednofázové commit, dojde k chybě.
- `MoveHost`: role `!Send` hostitele pro zamykání v rámci transakce, čtení a zápis řádků a indexů, detekci jedinečnosti a triggery.
