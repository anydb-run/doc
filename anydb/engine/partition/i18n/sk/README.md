# anydb_partition

Deklaratívna vrstva partitionovania v anydb.

`RANGE`, `LIST`, `HASH` aj viacúrovňové subpartitiony zdieľajú jediný adresár partitionov. Každá partition má samostatný `phys_table_id` a `DROP PARTITION` musí zničiť iba jeden fyzický interval, pričom čas vykonania nezávisí od počtu historických riadkov.

Orezávanie partitionov sa nespolieha na `TypePartitionTableScan`, ktorý ešte nebol implementovaný v TiKV: plánovač najprv oreže podľa predikátu a potom rozbalí zasiahnuté partitiony na `Append` s ohraničenou súbežnosťou. Smerovanie podľa rozsahu využíva binárne vyhľadávanie na spojitých hraniciach, smerovanie podľa zoznamu jednorazové vyhľadávanie normalizovaného tuple a smerovanie podľa hasha jednorazové vyhľadávanie pomocou modula.

Prí `UPDATE` naprieč partitionami je pri rozdielnych zdrojových a cieľových fyzických tabuľkách zakázané odoslanie v jednej fáze a všetko sa jednotne spracuje ako transakcia Percolator. Aktualizáciu materiálových zobrazení a inkrementálnu údržbu CDC pozri v `anydb_ddl`.

## Použitie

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
  // Pri zasiahnutí jednej partitiony sa spustí iba jeden sken; aj pri zasiahnutí desiatok tisíc partitionov okno neprekročí rozpočet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Rozhrania

### Adresár partitionov

- `SchemeCfg`, `PartitionScheme::new`: deklarujú kľúč, stratégiu a identitu koreňovej tabuľky partitionov; počas vytvárania overujú šírku hraníc, typ a prekryvy.
- `PartitionMeta`: názov partiťonu, číslo logiskej tabuľky, číslo fyzickej tabuľky, voliteľné prekrytie `TierPolicy` a stav životného cyklu.
- `PartitionDirectory::route`: podľa kľúča partiťonu na každej úrovni smeruje do listových partiťonov; používa sa pri `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: oreže podľa `PartPred` a vráti zoznam listových partiťonov usporiadaných podľa rozsahu; `Detached` partiťony sa automaticky vylúčia.
- `PartitionDirectory::attach`, `create_default`: pred pridaním nového partiťonu skenuje existujúce riadky v `DEFAULT` partiťone; ak sa niektorý záznam zhoduje s novou hranicou alebo patrí do explicitného partiťonu, operácia sa odmietne.
- `PartitionDirectory::set_tier_policy`: prekryje tabuľkovú stratégiu podľa partiťonu; u `Hash` partiťonov sa odmieta automatické vrstvenie založené na rozsahu.
- `begin_detach`, `poll_detach`, `drop_partition`: dvojstupňové odpojenie; najprv sa odmietnu nové zápisy a počká sa, kým sa vyprázdnia staré transakcie v tomto partiťone a vo všetkých listových fyzických tabuľkách v jeho podstrome, potom sa tieto fyzické tabuľky zničia. Pri zlyhaní možno operácie opakovane volať.
- `PartitionDirectory::publication_identity`: ak je `publish_via_partition_root` pravdivé, ako číslo logiskej tabuľky sa použije číslo koreňovej tabuľky; číslo fyzickej tabuľky vždy odkazuje na listový partiťon.

### Rozširovanie a usporiadané predčasné zastavenie

- `FanoutBudget`: obal adaptívneho okna z `kv/flow`; `max_in_flight` určuje hornú hranicu súbežnosti v jednom okne.
- `AppendPlan::execute`: odovzdáva skenovanie po oknách; hostiteľ ich vykonáva súbežne v rámci okien, počet okien rastie lineárne s počtom partiťonov a počet súbežne prebiehajúcich skenovaní zostáva ohraničený.
- `AppendPlan::execute_stream`: po dokončení každej stránky ju odovzdá volajúcemu na spracovanie a neuchováva riadky zo starších partiťonov; ak spätné volanie vráti `ControlFlow::Break`, okamžite sa zastaví, neprebieha ďalšie skenovanie partiťonov a na začiatku každého okna sa skontroluje rozpočet príkazu.
- `OrderedAppendPlan`: ak `ORDER BY` začína úplným kľúčom rozsahového partiťonu a neexistujú žiadne zvyškové filtračné predikáty, skenuje sa podľa poradia partiťonov a proces sa predčasne ukončí; pri predvolenom partiťone, nestandardnej stratégii alebo nezarovnanom zoradení sa automaticky prejde na bežný `Append`. Ak sa krátke stránky nevyčerpajú, považuje sa to za porušenie zmluvy zo strany hostiteľa.

### Presun riadkov medzi partiťonmi

- `MovePlan`: zdrojová a cieľová cesta, kľúče partiťonu na dvoch úrovniach, starý a nový riadok vrátane ich indexových položiek a jedinečné obmedzenia, ktoré treba znovu overiť.
- `move_row`: zamkne starý riadok a overí, či sa jeho hodnoty zhodujú so starým riadkom v pláne; odstráni starý riadok a indexy, overí cieľovú hranicu a jedinečné obmedzenia a vloží nový riadok a indexy. Podľa poradia PostgreSQL spustí `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` a `RETURNING`; udalosť `BEFORE UPDATE` zároveň obsahuje hodnoty OLD aj NEW. Ak sa zamknuté hodnoty nezhodujú, vráti sa `40001`, aby sa zabránilo presunu riadkov, ktoré už boli súbežne upravené.
- Ak sa zdrojová a cieľová fyzická tabuľka líšia, `MoveTxnReq::forbid_one_pc` je vždy pravdivé; backend pri jednofázovom potvrdení napriek tomu vráti chybu.
- `MoveHost`: hostiteľský typ `!Send` pre uzamykanie v rámci transakcie, čítanie a zapisovanie riadkov a indexov, detekciu jedinečnosti a spúšťanie spúšťačov.
