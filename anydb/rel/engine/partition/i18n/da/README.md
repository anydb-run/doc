# anydb_partition

Det deklarative partitioneringslag i anydb.

`RANGE`, `LIST`, `HASH` og flerniveausubpartitionering deler ét partitioneringskatalog. Hver partition har sin egen `phys_table_id`, og `DROP PARTITION` kræver kun sletning af ét fysisk interval; den tid, det tager, er uafhængig af antallet af historiske rækker.

Partitioneringstilskæring er ikke afhængig af `TypePartitionTableScan`, som endnu ikke er implementeret i TiKV: Planlæggeren tilskærer først baseret på predikater og udvider derefter de ramte partitioner til `Append` med begrænset parallelisme. Rutebestemmelse efter interval udføres som en binærsøgning ved sammenhængende grænser, rutebestemmelse efter liste som én normaliseret tupelsøgning, og rutebestemmelse efter hash som én modulo-søgning.

Ved `UPDATE` på tværs af partitioner er én-fase-indsendelse forbudt, når de fysiske kilde- og måltabeller er forskellige; operationen gennemføres i stedet som én Percolator-transaktion. Opdatering af materialiserede visninger og inkrementel vedligeholdelse af CDC ses i `anydb_ddl`.

## Brug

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
  // Ved ramning af én partition udføres kun én scanning; selv ved ramning af titusindvis af partitioner overstiger vinduet ikke budgettet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Grænseflader

### Partitioneringskatalog

- `SchemeCfg`, `PartitionScheme::new`: Deklarerer partitioneringsnøgle, strategi og rodetabellens identitet; validerer grænsebredden, typen og overlappene under konstruktion.
- `PartitionMeta`: Partitionens navn, logiske tabellnummer, fysiske tabellnummer, en valgfri overskrivning af `TierPolicy` samt livscyklusstatus.
- `PartitionDirectory::route`: Ruter via partitioneringsnøglen på hvert niveau til bladpartitionerne; bruges af `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: Tilskærer baseret på `PartPred` og returnerer en liste over bladpartitioner sorteret efter interval; `Detached`-partitioner udelades automatisk.
- `PartitionDirectory::attach`, `create_default`: Før en ny partition tilføjes, scannes de eksisterende rækker i `DEFAULT`-partitionen; operationen afvises, hvis en række rammer den nye grænse eller en eksplicit partition.
- `PartitionDirectory::set_tier_policy`: Overskriver tabellens strategi for en bestemt partition; `Hash`-partitioner afviser automatisk niveaudannelse baseret på intervaller.
- `begin_detach`, `poll_detach`, `drop_partition`: To-fasefrakobling; først afvises nye indskrivninger, og der ventes, indtil alle gamle transaktioner i partitionen og i hver fysisk bladtabel i dens undertræ er afsluttet. Derefter slettes de fysiske tabeller, og ved fejl kan operationen gentages.
- `PartitionDirectory::publication_identity`: Når `publish_via_partition_root` er sandt, anvendes rodetabellens logiske tabellnummer, mens det fysiske tabellnummer altid peger på bladpartitionen.

### Fordeling og ordnet tidlig afbrydelse

- `FanoutBudget`: Indhyller det adaptive vindue fra `kv/flow`; `max_in_flight` fastlægger den maksimale parallelisme pr. vindue.
- `AppendPlan::execute`: Indsender scanninger pr. vindue, mens værten udfører dem parallelt inden for vinduet. Antallet af vinduer vokser lineært med antallet af partitioner, mens antallet af scanninger under udførelse forbliver begrænset.
- `AppendPlan::execute_stream`: Overdrager hver færdig side til kalderen til forbrug, uden at bevare historiske partitionsrækker; hvis callback'en returnerer `ControlFlow::Break`, stoppes straks, og efterfølgende partitioner scannes ikke. Udtalelsens budget kontrolleres ved begyndelsen af hvert vindue.
- `OrderedAppendPlan`: Hvis `ORDER BY` begynder med den fulde partitioneringsnøgle for et interval og der ikke er resterende filterpredikater, scannes partitionerne i rækkefølge, og udførelsen afbrydes tidligt. Standardpartitioner, ikke-intervalbaserede strategier eller sortering, der ikke er justeret, falder automatisk tilbage til almindelig `Append`. Hvis korte sider ikke udnyttes fuldt ud, betragtes det som en overtrædelse fra værten.

### Flytning af rækker på tværs af partitioner

- `MovePlan`: Kilde- og målbaner, partitioneringsnøgler på to niveauer, den gamle og nye række samt deres indeksposter og eventuelle unikke begrænsninger, der skal genkontrolleres.
- `move_row`: Låser den gamle række og validerer, at dens værdier stemmer overens med de angivne gamle værdier i planen. Derefter slettes den gamle række og dens indeksposter, målgrænsen og den unikke begrænsning valideres, og den nye række og dens indeksposter indsættes. `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` og `RETURNING`-triggere udløses i PostgreSQL-rækkefølge; `BEFORE UPDATE`-hændelsen bærer både OLD- og NEW-værdier. Hvis de låste værdier ikke stemmer overens, returneres `40001`, så rækker, der allerede er blevet ændret parallelt, ikke flyttes.
- Når de fysiske kilde- og måltabeller er forskellige, er `MoveTxnReq::forbid_one_pc` altid sandt; backenden returnerer fortsat en fejl ved forsøg på én-fase-indsendelse.
- `MoveHost`: En `!Send`-vært, der håndterer låsning inden for en transaktion, læsning og skrivning af rækker og indeks, unikhedstjek og udløsning af triggere.
