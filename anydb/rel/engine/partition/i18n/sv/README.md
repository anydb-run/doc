# anydb_partition

`anydb` deklarativa partitionslager.

`RANGE`, `LIST`, `HASH` och flernivåsubpartitioner delar en gemensam partitionskatalog. Varje partition har ett eget `phys_table_id`; `DROP PARTITION` kräver bara att ett fysiskt intervall raderas, och tidsåtgången är oberoende av historisk radantal.

Partitionskärning bygger inte på TiKVs ännu oimplementerade `TypePartitionTableScan`: planeraren kårar först enligt predikatet och expanderar sedan träffade partitioner till en `Append` med begränsad konkorrens. Intervallrutning är binär sökning längs kontinuerliga gränser, listrutning är en normaliserad tupelsökning och hashrutning är en modulosökning.

Interpartitionella `UPDATE`-operationer förbjuder enfascommit när käll- och målfysiska tabeller skiljer sig; allt kanaleras via en enda Percolator-transaktion. Uppdatering av materialiserade vyer och inkrementell CDC-vård – se `anydb_ddl`.

## Användning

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
  // Vid en enda träffad partition skickas en sökning; vid tiotusentals träffade partitioner överstiger fönstret aldrig budgeten.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Gränssnitt

### Partitionskatalog

- `SchemeCfg`, `PartitionScheme::new`: deklarerar partitionsnyckel, policy och rottabellidentitet; vid konstruktion verifieras gränsernas bredd, typ och överlappning.
- `PartitionMeta`: partitionsnamn, logiskt tabellnummer, fysiskt tabellnummer, valfri `TierPolicy`-åtgång och livscykelstatus.
- `PartitionDirectory::route`: ruttrar till leafpartition via partitionsnyckeln på varje nivå, avsedd för `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: kårar enligt `PartPred` och returnerar leafpartitioner sorterade i intervallordning; `Detached`-partitioner utesluts automatiskt.
- `PartitionDirectory::attach`, `create_default`: innan en ny partition läggs till skannas befintliga rader i `DEFAULT`-partitionen; kollision med nya gränser eller explicita partitioner avvisas.
- `PartitionDirectory::set_tier_policy`: åsidosätter tabellnivåspolitik per partition; `Hash`-partitioner avvisar automatisk lagdelning baserad på intervall.
- `begin_detach`, `poll_detach`, `drop_partition`: tvåfasfriskoppling; nya skrifter avvisas först och väntar tills befintliga transaktioner i partitionens fysiska leaftabeller och dess undertext är tömda, varefter dessa fysiska tabeller raderas. Åkall kan upprepas vid fel.
- `PartitionDirectory::publication_identity`: när `publish_via_partition_root` är sant, hämtas logiskt tabellnummer från rottabellen, medan fysiskt tabellnummer alltid pekar på leafpartitionen.

### Fan-out och ordnad tidig avslutning

- `FanoutBudget`: kapslar `kv/flow` adaptiva fönster; `max_in_flight` bestämmer maximal konkorrens per fönster.
- `AppendPlan::execute`: skickar sökningar per fönster; värdprocessen exekverar parallellt inom fönstret, antal fönster växer linjärt med partitionsantal medan antalet löpande sökningar förblir begränsat.
- `AppendPlan::execute_stream`: varje slutförd sida levereras direkt till anroparen; historiska partitionsrader sparas inte. När callbacken returnerar `ControlFlow::Break` stoppas omedelbart, inga ytterligare partitioner skannas, och statementsbudget kontrolleras vid varje fönsterinledning.
- `OrderedAppendPlan`: när `ORDER BY` börjar med fullständigt intervallpartitionsnyckel och inga återstående filtreringspredikat finns, skannas i partitionsordning med tidig avslutning. Defaultpartitioner, icke-intervallpolicy eller sortering utan koppling till partitionsnyckeln återspeglas automatiskt till vanlig `Append`. Kort sida som inte är uttömd betraktas som ett värdeavtalsbrott.

### Interpartitionell radflytt

- `MovePlan`: källa/mål-sparst, två nivåer av partitionsnycklar, gamla och nya rader samt deras indexposter, unika villkor som behöver verifieras.
- `move_row`: låser den gamla raden och verifierar att dess värde stämmer överens med den planerade gamla raden, tar bort den gamla raden och dess index, verifierar målgrensar och unika villkor, infogar den nya raden och dess index, utlöser `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` och `RETURNING` i PostgreSQL:s ordning; `BEFORE UPDATE`-händelsen bär både OLD- och NEW-värde. Vid värdebrist returneras `40001` för att undvika flytt av rad som redan ändrats konkurrent.
- När käll- och målfysiska tabeller skiljer sig är `MoveTxnReq::forbid_one_pc` alltid sant; backenden ger fortfarande fel vid enfascommit.
- `MoveHost`: `!Send`-värdtrait. Inom transaktionen: låsning, rad- och indexläsning/skrivning, unikhetsdetektering och triggers.
