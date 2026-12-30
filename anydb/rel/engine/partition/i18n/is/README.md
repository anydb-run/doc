# anydb_partition

Skýrilega skiptingarslaga anydb.

`RANGE`, `LIST`, `HASH` og fjölraðaðar undirskiptingar deila einni skiptingasrá. Hver skipting hefur eigin `phys_table_id`; `DROP PARTITION` eyðir aðeins einu efnahverfi og tími er óháður fjölda sögulína.

Skiptingarskerð notar ekki `TypePartitionTableScan` í TiKV, sem ekki er kannað enn: áætlunari skera fyrst samkvæmt fyrirspurnum og opna síðan trofnar skiptingar sem takmarkað samhæfis `Append`. Bíllráðun er tvíliðaleitun á samfelldum mörkum, listaráðun er ein staðlað talsleitun, hátturáðun er ein módulaleitun.

Þverskiptings `UPDATE` bannar einfas skila þegar uppspreta og markmið efnatöflur eru ólíkar og notar í stað eitt Percolator málflutning. Uppfærsla efnastafna og CDC vaxandi viðhald séð í `anydb_ddl`.

## Notkun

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
  // Þegar ein skipting er trofin er aðeins ein leitin send; þegar tíusþúsund skiptingar eru trofnar er glugginn samt innan fjárhags.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Mál

### Skiptingasrá

- `SchemeCfg`, `PartitionScheme::new`: Skýra skiptingarmunn, stefnu og stofntöflu identitét; við gerð skatta mörk breidd, gerð og þverskurð.
- `PartitionMeta`: Skiptingarnafn, stafrænn töflunúmer, efnatöflunúmer, valfrjáls `TierPolicy` ofurstíma og líftímaástand.
- `PartitionDirectory::route`: Raða til blöðskiptinga samkvæmt skiptingarmuni hverrar lags, til notkunar í `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: Skerja samkvæmt `PartPred` og skila lista af blöðum raðaðum eftir bílröð; `Detached` skiptingar eru sjálfkrafa útlokaðar.
- `PartitionDirectory::attach`, `create_default`: Fyrir að bæta við skiptingu, leita í línur í `DEFAULT` skiptingu; neita ef ný mörk eða skýr skipting er trofin.
- `PartitionDirectory::set_tier_policy`: Yfirstíma töfni stefnu eftir skipting; `Hash` skiptingar neita sjálfvirkri bílstigskiptingu.
- `begin_detach`, `poll_detach`, `drop_partition`: Tveggja fasar aðskilnaður; fyrst neita nýjum skráningum og bíða eftir því að gömul málflutningar í hverri efnatöflu í undirtimbrunum skiptingarinnar séu útrýmdir, síðan eyða þessum efnatöflum, hægt að endurtaka kall eftir árangursleysi.
- `PartitionDirectory::publication_identity`: Þegar `publish_via_partition_root` er satt tekur stafrænn töflunúmer frá stofntöflu, en efnatöflunúmer vísa alltaf til blaðskiptinga.

### Útspreiðsla og raðað snemmlokun

- `FanoutBudget`: Pökkunar sjálfstillandi gluggi í `kv/flow`; `max_in_flight` ákvarðar hámark samhæfis í einum glugga.
- `AppendPlan::execute`: Sendar leitir eftir glugga, virkið framkvæmir samhliða innan gluggans, fjöldi glugga vex línulega með skiptingafjöldum, en fjöldi leita í gangi er alltaf takmarkaður.
- `AppendPlan::execute_stream`: Fjöldi hverrar síðar er sendur til kallar til neitningar án þess að geyma gömlu skiptingalínur; ef tilbækklun skilar `ControlFlow::Break` stöðvum strax, leita ekki í eftirfylgjandi skiptingum og skoðum skipunarfjárhags hverju gluggaslagi.
- `OrderedAppendPlan`: Þegar `ORDER BY` byrjar á fullu bílskiptingarmunum og engin eftirstandandi sögnspurning er til staðar, leita í skiptingaraðraðnum og loka framanundan; sjálfgefn skipting, onn bílstefna eða ósamræmd röðun fer sjálfkrafa yfir í venjulega `Append`. Ónotuð stutt síða er talin brot gegn virka.

### Línuhreyfing á milli skiptinga

- `MovePlan`: Uppspreta/mörk miðað, tveirra laga skiptingarmunnur, gömul og ný línu samt og vistunaratriði, eiginlegir skilmál sem þarfta að endurskoða.
- `move_row`: Læsa gömlu línunni og staðfesta að gildi hennar séu sá og ætlunin, eyða gömlu línunni og vistunum, staðfesta markmörk og eiginlegar takmarkanir, setja inn nýja línu og vistun, virkja `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` og `RETURNING` samkvæmt PostgreSQL raðfærslu; `BEFORE UPDATE` atburður ber bæði OLD og NEW gildi. Ef lása gildi passa ekki, skila `40001`, til að koma í veg fyrir að færa línu sem samstundarskipt hefur verið gerð.
- Þegar uppspreta og markmið efnatöflur eru ólíkar er `MoveTxnReq::forbid_one_pc` alltaf satt; bakvælin skilar villu þegar einfas skila er tilkallað.
- `MoveHost`: `!Send` virkjuról fyrir málflutninga: lög, lína- og vistunalesi/skrif, eiginleguskönnun, vísa.
