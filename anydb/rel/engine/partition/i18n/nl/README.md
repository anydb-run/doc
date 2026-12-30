# anydb_partition

De declaratieve partitieslaag van anydb.

`RANGE`, `LIST`, `HASH` en meervoudige subpartities delen één partitiecatalus. Elke partitie beschikt over een eigen `phys_table_id`; `DROP PARTITION` vernietigt slechts één fysiek interval, onafhankelijk van het aantal historische rijen.

Partitietrimming is niet afhankelijk van de nog niet geïmplementeerde `TypePartitionTableScan` in TiKV: de planner trimt eerst op predicaten en ontvouwt de geraakte partities daarna tot een `Append` met beperkte concurrentie. Scope-routing is een binair zoeken over continue grenzen, lijst-routing is één genormaliseerde tupelzoeking en hash-routing is één modulo-zoeking.

Een cross-partitie `UPDATE` verbiedt eenfase-commits wanneer de bron- en doel-fysieke tabellen verschillen; alles verloopt via één Percolator-transactie. Voor de verfrissing van gematerialiseerde weergaven en het incrementele CDC-onderhoud, zie `anydb_ddl`.

## Gebruik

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
  // Raakt één partitie, dan wordt slechts één scan afgegeven; raken er tienduizenden partities, dan blijft het venster binnen het budget.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interface

### Partitiecatalus

- `SchemeCfg`, `PartitionScheme::new`: declareert de partitiesleutel, strategie en worteltabel-identiteit; bij constructie worden grensbreedte, type en overlapping gevalideerd.
- `PartitionMeta`: partitienaam, logisch tabelnummer, fysiek tabelnummer, optionele `TierPolicy`-overschrijving en levenscyclusstatus.
- `PartitionDirectory::route`: routeert via de partitiesleutel van elke laag naar de bladerpartities, bedoeld voor `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: trimit op `PartPred`, geeft een lijst van bladerpartities in scopereeks terug; `Detached`-partities worden automatisch uitgesloten.
- `PartitionDirectory::attach`, `create_default`: scant vóór het toevoegen van een partitie de bestaande rijen in de `DEFAULT`-partitie; geraakt er een nieuwe grens of een expliciete partitie, dan wordt het geweigerd.
- `PartitionDirectory::set_tier_policy`: overschrijft de tabelniveau-strategie per partitie; `Hash`-partities wijzen automatisch scopegebaseerde tiering af.
- `begin_detach`, `poll_detach`, `drop_partition`: tweefase-ontkoppeling; eerst worden nieuwe schrijfwerrcties geweigerd en wordt gewacht tot de oude transacties van elk bladerfysiek tabel onder de partitie en zijn subtboom zijn afgevoerd, daarna worden deze fysieke tabellen vernietigd; bij een mislukking kan de oproep herhaald worden.
- `PartitionDirectory::publication_identity`: wanneer `publish_via_partition_root` waar is, komt het logische tabelnummer van de worteltabel; het fysieke tabelnummer wijst altijd naar de bladerpartitie.

### Fan-out en geordende vroegtijdige stop

- `FanoutBudget`: verpakt het adaptieve venster van `kv/flow`; `max_in_flight` bepaalt het concurrentieplafond per venster.
- `AppendPlan::execute`: stuurt scans per venster; de host voert ze concurrent uit binnen het venster. Het aantal vensters groeit lineair met het aantal partities, terwijl het aantal tegelijk lopende scans begrensd blijft.
- `AppendPlan::execute_stream`: zodra een pagina is voltooid, wordt deze aan de aanroeper overgedragen; historische partitierijen worden niet bewaard. Wanneer de callback `ControlFlow::Break` retourneert, stopt de uitvoering onmiddellijk, worden latere partities niet meer gescand en wordt bij het begin van elk venster de statement-budget gecontroleerd.
- `OrderedAppendPlan`: wanneer `ORDER BY` begint met de volledige scope-partitiesleutel en er geen residu filterpredicaat overblijft, scant het in partitievolgorde en stopt vroegtijdig; een standaardpartitie, niet-scope-strategie of niet-gealigneerde sortering valt automatisch terug op een gewone `Append`. Een onvolledig geconsumeerde korte pagina wordt als overtreding door de host beschouwd.

### Cross-partitie rijverplaatsing

- `MovePlan`: bron/doel-pad, partitiesleutels voor twee lagen, de oude en nieuwe rij met bijbehorende indexitems, en unieke constraints die moeten worden gehercontroleerd.
- `move_row`: vergrendelt de oude rij en valideert dat de waarden overeenkomen met de oude rij in het plan, verwijdert de oude rij en index, valideert de doeltgrenzen en unieke constraints, voert de nieuwe rij en index in, en activeert in de PostgreSQL-sequentie `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` en `RETURNING`; het `BEFORE UPDATE`-gebeurtenis draagt zowel OLD- als NEW-waarden mee. Bij een mismatch van de vergrendelde waarden wordt `40001` geretourneerd, om het verplaatsen van rijen die concurrent zijn gewijzigd te voorkomen.
- Wanneer de bron- en doel-fysieke tabellen verschillen, is `MoveTxnReq::forbid_one_pc` altijd waar; de backend geeft een fout terug wanneer alsnog een eenfase-commit wordt geprobeerd.
- `MoveHost`: de `!Send`-hostrol voor vergrendelen binnen een transactie, lezen en schrijven van rijen en indexen, uniciteitsdetectie en triggers.
